# TIFF Internals

TIFF format internals: full entry parsing, compression enumeration, image sub-file metadata, JPEGTables and planar JPEG decoding, fax decoding (1D, 2D, T6), LZW decompression, bit reading, and photometric interpretation.

---

## `TiffDecoder`

```typescript
class TiffDecoder implements Decoder {
  constructor(maxPixels?: number);
  readonly maxPixels: number;                 // get
  readonly info: TiffInfo | undefined;        // get
  readonly exifData: ExifData | undefined;    // get
  readonly numFrames: number;                 // get
  isValidFile(bytes: Uint8Array): boolean;
  startDecode(bytes: Uint8Array): TiffInfo | undefined;
  decode(opt: DecoderDecodeOptions): MemoryImage | undefined;
  decodeFrame(frameIndex: number): MemoryImage | undefined;
}
```

Deflate, PackBits and subsampled-YCbCr streams are decompressed into buffers
bounded by the expected tile/strip size, and a JPEG-compressed tile is decoded
with `maxPixels` set to the tile size, so a small tile cannot declare a huge
image. Header parsing reads at most 1024 IFDs and visits each IFD offset once,
so malformed IFD chains cannot loop forever. See
[[Decoding Limits & Errors|Decoding-Limits]] for the shared limit and budgets.
The `exifData` property is described in [[EXIF Metadata|EXIF]]. New-style JPEG
compression (`Compression = jpeg`) uses triangle-filter chroma upsampling,
while old-style JPEG (`Compression = oldJpeg`) keeps box upsampling for
compatibility.

---

## `TiffInfo`

The top-level metadata container for a TIFF file. Implements `DecodeInfo`.

```typescript
class TiffInfo implements DecodeInfo {
  constructor(opt: TiffInfoInitOptions);

  readonly bigEndian: boolean;
  readonly signature: number;
  readonly ifdOffset: number;
  readonly images: TiffImage[];
  readonly width: number;           // From first image
  readonly height: number;          // From first image
  readonly backgroundColor: Color | undefined;
  readonly numFrames: number;       // images.length
}
```

### `TiffInfoInitOptions`

| Property | Type | Required | Description |
|-----------|------|----------|-------------|
| `bigEndian` | `boolean` | **Yes** | Byte order: true = big-endian (MM), false = little-endian (II) |
| `signature` | `number` | **Yes** | TIFF magic number (42 decimal) |
| `ifdOffset` | `number` | **Yes** | Byte offset to the first Image File Directory |
| `images` | `TiffImage[]` | **Yes** | Array of sub-file images (pages) |

---

## `TiffImage`

Represents a single TIFF sub-file (one IFD). Contains all standard TIFF tag values as properties.

### Constructor

```typescript
constructor(p: InputBuffer<Uint8Array>)
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `tags` | `Map<number, TiffEntry>` | Raw parsed IFD entries by tag number |
| `width` | `number` | Image width in pixels |
| `height` | `number` | Image height in pixels |
| `photometricType` | `TiffPhotometricType` | Color interpretation |
| `compression` | `TiffCompression` | Compression algorithm used |
| `bitsPerSample` | `number` | Bits per channel |
| `samplesPerPixel` | `number` | Number of component samples per pixel |
| `channelsPerPixel` | `number` | Number of output channels |
| `planarConfiguration` | `number` | Planar layout tag: `1` = contiguous (default), `2` = separate component planes |
| `sampleFormat` | `TiffFormat` | Sample data format (uint, int, float) |
| `imageType` | `TiffImageType` | Categorized image type |
| `isWhiteZero` | `boolean` | True if white is encoded as 0 |
| `predictor` | `number` | Horizontal differencing predictor |
| `chromaSubH` | `number` | YCbCr horizontal chroma subsampling |
| `chromaSubV` | `number` | YCbCr vertical chroma subsampling |
| `tiled` | `boolean` | True if tiled (vs. stripped) |
| `tileWidth` | `number` | Tile width (for tiled images) |
| `tileHeight` | `number` | Tile height (for tiled images) |
| `tileOffsets` | `number[] \| undefined` | Tile data offsets |
| `tileByteCounts` | `number[] \| undefined` | Tile data byte counts |
| `tilesX` | `number` | Number of tiles horizontally |
| `tilesY` | `number` | Number of tiles vertically |
| `tileSize` | `number \| undefined` | Samples per tile (`tileWidth * tileHeight * samplesPerPixel`); equals bytes per tile only for 8-bit samples |
| `fillOrder` | `number` | Bit fill order (1 = MSB first, 2 = LSB first) |
| `t4Options` | `number` | CCITT T4 options |
| `t6Options` | `number` | CCITT T6 options |
| `extraSamples` | `number \| undefined` | Extra samples type (0 = unspecified, 1 = associated alpha, 2 = unassociated alpha); parsed for metadata but not applied to decoding |
| `colorMapSamples` | `number` | Number of palette color map samples |
| `colorMap` | `Uint16Array \| undefined` | 16-bit per channel color palette |
| `isValid` | `boolean` | True if width and height are non-zero |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `hasTag` | `hasTag(tag: number): boolean` | Checks if a tag exists |
| `decode` | `decode(p: InputBuffer<Uint8Array>): MemoryImage` | Decodes the TIFF sub-image into a MemoryImage |

### Decoding behavior

- **YCbCr:** `TiffImageType.yCbCrSub` covers 8-bit, 3-sample YCbCr with
  horizontal and vertical subsampling of 1, 2 or 4 and compression `none`,
  `lzw`, `packBits`, `zip` or `deflate`. Data units are decoded as
  `chromaSubH * chromaSubV` luma samples followed by Cb and Cr; chroma is
  upsampled and converted to RGB. `ReferenceBlackWhite` (default
  `[0, 255, 128, 255, 128, 255]`) and `YCbCrCoefficients` (default Rec. 601
  `[0.299, 0.587, 0.114]`) are honored when present. JPEG or old-style JPEG
  YCbCr with 8 bits and 3 samples is treated as `rgb` and decoded through the
  JPEG decoder; other YCbCr layouts stay generic/raw.
- **PackBits:** the last strip may contain fewer rows than `RowsPerStrip`;
  `rowsInTile()` computes the stored row count so partial final strips decode
  without treating missing rows as data. Literal and repeat runs are bounded
  by the destination and source lengths.
- **LZW:** in addition to standard TIFF LZW (MSB-first codes with delayed code
  width changes), the decoder recognizes the pre-libtiff-5 compatibility
  layout (LSB-first packing and its code-width change points) from the first
  bytes of the strip and switches to it automatically. Each strip decode is
  limited to the strip's byte count.
- **JPEG (new-style):** JPEG strips and tiles share quantization and Huffman
  tables stored in the `JPEGTables` tag (`0x015b`), a standalone JPEG
  `SOI..EOI` stream of table segments (DQT/DHT/DRI, etc.). Each strip/tile may
  be a complete JPEG stream or omit those tables; `jpegStream()` inserts the
  parsed table segments between the strip's SOI and its remaining markers and
  adds a missing SOI/EOI if needed. `JPEGTables` is read as a full UNDEFINED
  tag value, and a malformed table stream leaves the strip/tile data unchanged.
  Tiles/strips are decoded with `maxPixels` set to `tileWidth * tileHeight` and
  copied with clipping to the tile and image bounds, mapping the decoded
  channels to 1-, 2-, 3- or 4-channel output and inverting `whiteIsZero`
  photometric data.
- **Planar JPEG:** with `PlanarConfiguration = 2` and
  `Compression = jpeg`, each component plane is stored as independent
  single-component JPEG strips or tiles, ordered plane by plane (all tiles of
  plane 0, then plane 1, ...). RGB, 8-bit `blackIsZero`/`whiteIsZero` and
  4-component CMYK (converted to RGB) planes are supported; other planar JPEG
  color modes throw `LibError`. Missing tile offsets/counts or an invalid plane
  index also throw `LibError`. Planar configurations with other compression
  types are not demultiplexed.
- **Old-style JPEG:** when the JPEG header is stored at
  `JPEGInterchangeFormat` and one scan is split across strips (the first strip
  starts with an SOS marker), `oldJpegStream()` joins the header and strips
  into one JPEG stream. If several strips are joined without an existing DRI
  marker, a restart interval is computed from the sampling factors and
  `RowsPerStrip`, DRI is inserted, and RSTn markers are placed between strips
  as libtiff does. Tiled or otherwise laid-out files fall back to the normal
  tile decoder. Old-style JPEG is decoded with box chroma upsampling
  (`fancyUpsampling = false`) for compatibility.
- **Fax:** CCITT Group 3 (1D/2D, including T4 alternating 1D/2D lines) and
  Group 4 decoding; changing-element arrays are sized `width + 2` so line-end
  elements at `width` and beyond do not overwrite adjacent rows.

---

## `TiffEntry`

A single IFD entry (12-byte tag-value record).

### Constructor

```typescript
constructor(opt: TiffEntryInitOptions)
```

### `TiffEntryInitOptions`

| Property | Type | Required | Description |
|-----------|------|----------|-------------|
| `tag` | `number` | **Yes** | Tag ID number |
| `type` | `number` | **Yes** | Data type (mapped to `IfdValueType`) |
| `count` | `number` | **Yes** | Number of values |
| `p` | `InputBuffer<Uint8Array>` | **Yes** | Input buffer (for inline or offset values) |
| `valueOffset` | `number` | **Yes** | Offset to value data (if > 4 bytes) |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `tag` | `number` | Tag ID |
| `type` | `IfdValueType` | Data type |
| `count` | `number` | Number of values |
| `valueOffset` | `number` | Offset to value data |
| `value` | `IfdValue \| undefined` | Parsed value (lazy-loaded via `read()`) |
| `p` | `InputBuffer<Uint8Array>` | Reference to parent buffer |
| `isValid` | `boolean` | True if type is not `IfdValueType.none` |
| `typeSize` | `number` | Byte size per value (0 if invalid) |
| `isString` | `boolean` | True if type is `IfdValueType.ascii` |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `read` | `read(): IfdValue \| undefined` | Parses and caches the entry value |
| `toString` | `toString(): string` | String representation with tag name |

`read()` validates that the tag's declared `count * typeSize` fits in the
remaining input and throws `LibError` otherwise. `BYTE` and `UNDEFINED` values
are returned as an `IfdByteValue` containing all `count` bytes from the start of
the tag data (including full `JPEGTables` payloads).

---

## `TiffCompression` Enum

```typescript
enum TiffCompression {
  none = 1,
  ccittRle = 2,
  ccittFax3 = 3,
  ccittFax4 = 4,
  lzw = 5,
  oldJpeg = 6,
  jpeg = 7,
  zip = 8,
  next = 32766,
  ccittRlew = 32771,
  packBits = 32773,
  thunderScan = 32809,
  it8ctpad = 32895,
  tt8lw = 32896,
  it8mp = 32897,
  it8bl = 32898,
  pixarFilm = 32908,
  pixarLog = 32909,
  deflate = 32946,
  dcs = 32947,
  jbig = 34661,
  sgiLog = 34676,
  sgiLog24 = 34677,
  jp2000 = 34712,
}
```

---

## `TiffPhotometricType` Enum

```typescript
enum TiffPhotometricType {
  whiteIsZero = 0,         // Bilevel: white is 0
  blackIsZero = 1,          // Bilevel: black is 0
  rgb = 2,                  // RGB full color
  palette = 3,              // Indexed/palette color
  transparencyMask = 4,     // Transparency mask
  cmyk = 5,                 // CMYK color
  yCbCr = 6,                // YCbCr (luminance-chrominance)
  reserved7 = 7,            // Reserved
  cieLab = 8,               // CIE L*a*b*
  iccLab = 9,               // ICC L*a*b*
  ituLab = 10,              // ITU L*a*b*
  logL = 11,                // Logarithmic luminance
  logLuv = 12,              // Logarithmic luminance & u'v'
  colorFilterArray = 13,    // Color filter array
  linearRaw = 14,           // Linear raw data
  depth = 15,               // Depth map
  unknown = 16,             // Unknown/unspecified
}

const TiffPhotometricTypeLength = 17;
```

---

## `TiffFormat` Enum

```typescript
enum TiffFormat {
  invalid = 0,   // Unknown format
  uint = 1,      // Unsigned integer samples
  int = 2,       // Signed integer samples
  float = 3,     // Floating point samples
}
```

---

## `TiffImageType` Enum

```typescript
enum TiffImageType {
  bilevel = 0,       // 1-bit black and white
  gray4bit = 1,      // 4-bit grayscale
  gray = 2,          // 8+ bit grayscale
  grayAlpha = 3,     // Grayscale with alpha
  palette = 4,       // Indexed/palette
  rgb = 5,           // RGB color
  rgba = 6,          // RGB with alpha
  yCbCrSub = 7,      // YCbCr subsampled
  generic = 8,       // Generic/unknown
  invalid = 9,       // Invalid
}
```

---

## `TiffBitReader`

Low-level bit reader for TIFF compressed data (CCITT fax, LZW).

```typescript
class TiffBitReader {
  constructor(input: InputBuffer<Uint8Array>);

  readBits(numBits: number): number;
  readByte(): number;
  flushByte(): number;
}
```

| Method | Description |
|--------|-------------|
| `readBits(numBits)` | Reads the specified number of bits and returns as an integer |
| `readByte()` | Reads the next 8 bits from the bit stream (not byte-aligned; spans bytes if the bit position is not on a byte boundary) |
| `flushByte()` | Aligns to the next byte boundary (discards remaining bits), always returns 0 |

---

## `TiffFaxDecoder`

CCITT Fax decompression: Group 3 1D, Group 3 2D, and Group 4.

### Constructor

```typescript
constructor(opt: TiffFaxDecoderInitOptions)
```

### `TiffFaxDecoderInitOptions`

| Property | Type | Required | Description |
|-----------|------|----------|-------------|
| `fillOrder` | `number` | **Yes** | Bit fill order |
| `width` | `number` | **Yes** | Image width |
| `height` | `number` | **Yes** | Image height |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `width` | `number` | Image width |
| `height` | `number` | Image height |
| `fillOrder` | `number` | Bit fill order |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `decode1D` | `decode1D(out: InputBuffer<Uint8Array>, compData: InputBuffer<Uint8Array>, startX: number, height: number): void` | Decodes CCITT Group 3 1D (G3 1-Dimensional) |
| `decode2D` | `decode2D(out: InputBuffer<Uint8Array>, compData: InputBuffer<Uint8Array>, startX: number, height: number, tiffT4Options: number): void` | Decodes CCITT Group 3 2D (G3 2-Dimensional) |
| `decodeT6` | `decodeT6(out: InputBuffer<Uint8Array>, compData: InputBuffer<Uint8Array>, startX: number, height: number, tiffT6Options: number): void` | Decodes CCITT Group 4 (T6) |

---

## `LzwDecoder`

LZW (Lempel-Ziv-Welch) decompression for TIFF.

```typescript
class LzwDecoder {
  decode(p: InputBuffer<Uint8Array>, out: Uint8Array): void;
}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `p` | `InputBuffer<Uint8Array>` | Compressed LZW data input |
| `out` | `Uint8Array` | Pre-allocated output buffer for decompressed pixels |

Codes are read MSB-first with the standard TIFF code-width switch points. If
the first bytes match the pre-libtiff-5 compatibility pattern (`0x00` followed
by a byte with bit 0 set), the decoder reads LSB-first codes and uses the
compatibility code-width switch points. Decoding stops when the output buffer
is full or the end code is read. `TiffImage` catches LZW errors in the
8/16/32/64-bit strip path and keeps the data decoded so far. See
[[Decoding Limits & Errors|Decoding-Limits]] for the decoder error contract.

---

## `TiffEncoder`

```typescript
class TiffEncoder implements Encoder {
  readonly supportsAnimation: boolean; // false
  encode(opt: EncoderEncodeOptions): Uint8Array;
}
```

`TiffEncoder` writes a big-endian (MM) TIFF through `ExifData.write`, with one
uncompressed strip per page.

- **Frames:** By default every `frame` in `image.frames` becomes a page in its
  own IFD (`ifd0`, `ifd1`, ...); `singleFrame: true` writes only the image (the
  first frame). An empty image or empty frame throws `LibError`.
- **Page tags:** With more than one page each IFD gets `SubfileType = 2` and
  `PageNumber = [index, totalPages]`. The single-page case omits them.
- **Pixel layout:** `ImageWidth`, `ImageHeight`, `BitsPerSample`,
  `SampleFormat` (`uint`/`int`/`float` from the format family),
  `SamplesPerPixel`, `Compression = none`, `PhotometricInterpretation`
  (grayscale `blackIsZero`, palette, or RGB), `RowsPerStrip = height`,
  `PlanarConfiguration = 1`, `StripByteCounts = frame.byteLength`, and
  `StripOffsets` pointing to the frame's raw pixel bytes in the TIFF data
  area. If the frame's raw pixel bytes are 4 bytes or fewer, the stored strip
  payload is padded to 5 bytes so `StripOffsets` is written out-of-line as a
  real offset (while `StripByteCounts` still records `frame.byteLength`). HDR
  frames (`isHdrFormat`) are converted to `Format.uint8` before writing.
- **Alpha and palette:** 2- or 4-channel non-palette frames write
  `ExtraSamples = 2` (unassociated alpha). Palette frames write a 16-bit
  RGB `ColorMap` built from palette entries shifted left by 8.
- **EXIF:** Unless `skipExif` is true and the frame has EXIF, its
  `exifData.imageIfd` is cloned into the page IFD. Stale layout/codec tags
  from the source EXIF are removed before writing: `TileWidth`, `TileLength`,
  `TileOffsets`, `TileByteCounts`, `SubfileType`, `OldSubfileType`,
  `PageNumber`, `ExtraSamples`, `ColorMap`, `Predictor`, `FillOrder`,
  `T4Options`, `T6Options`, `YCbCrCoefficients`, `YCbCrSubSampling`,
  `YCbCrPositioning`, `JPEGProc`, `JPEGInterchangeFormat`,
  `JPEGInterchangeFormatLength`, SubIFDs (`0x014a`) and `JPEGTables`
  (`0x015b`). The source `image.exifData` is not mutated.
- `supportsAnimation` is `false`: the output is a multi-page document, not an
  animation timeline. See [[EXIF Metadata|EXIF]] for the multi-IFD offset
  handling used by pages.

---

## Usage Example: Multi-Page TIFF

```typescript
import { TiffDecoder, TiffCompression, encodeTiff, decodeTiff } from 'image-in-browser';

const decoder = new TiffDecoder();
const info = decoder.startDecode(bytes);

if (info) {
  console.log(`TIFF: ${info.width}x${info.height}, ${info.numFrames} pages`);
  console.log(`Byte order: ${info.bigEndian ? 'Big-endian' : 'Little-endian'}`);

  for (let i = 0; i < info.images.length; i++) {
    const img = info.images[i];
    console.log(
      `Page ${i}: ${img.width}x${img.height}, ` +
      `compression=${TiffCompression[img.compression]}, ` +
      `photometric=${img.photometricType}, ` +
      `bits/sample=${img.bitsPerSample}, ` +
      `samples/pixel=${img.samplesPerPixel}`
    );
  }
}

// Encoding: every frame becomes a page, or only the first with singleFrame.
const multiPageBytes = encodeTiff({ image: multiPageImage });
const decodedPages = decodeTiff({ data: multiPageBytes }); // frames hold all pages
const singlePageBytes = encodeTiff({ image: multiPageImage, singleFrame: true });
```

## Related Pages

- [[Image Formats|Image-Formats]] -- TIFF capabilities and encoder limits.
- [[Decoders & Encoders|Decoders-and-Encoders]] -- `TiffDecoder` and `TiffEncoder`.
- [[PNG Internals|PNG-Internals]] -- PNG chunks, filters and APNG frames.
- [[Common Utilities|Common-Utilities]] -- `InputBuffer` and bounded `inflate`.

---

[[Home]] | [[PNG Internals|PNG-Internals]] | [[Common Utilities|Common-Utilities]] | [[Decoders & Encoders|Decoders-and-Encoders]]
