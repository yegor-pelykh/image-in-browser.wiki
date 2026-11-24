# TIFF Internals

TIFF format internals: full entry parsing, compression enumeration, image sub-file metadata, fax decoding (1D, 2D, T6), LZW decompression, bit reading, and photometric interpretation.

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

Deflate streams are decompressed into buffers bounded by the expected tile size,
and a JPEG-compressed tile is decoded with `maxPixels` set to the tile size, so a
small tile cannot declare a huge image. See
[[Decoding Limits & Errors|Decoding-Limits]] for the shared limit and budgets.
The `exifData` property is described in [[EXIF Metadata|EXIF]].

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
| `tileSize` | `number \| undefined` | Bytes per tile |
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
| `readByte()` | Reads 8 bits, aligned to byte boundary |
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

> [!NOTE]
> `LzwDecoder.decode()` throws `LibError` if the input data is corrupt or invalid;
> the full decoder error contract is in [[Decoding Limits & Errors|Decoding-Limits]].

---

## Usage Example: Multi-Page TIFF

```typescript
import { TiffDecoder, TiffCompression } from 'image-in-browser';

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
```

## Related Pages

- [[Image Formats|Image-Formats]] -- TIFF capabilities and encoder limits.
- [[Decoders & Encoders|Decoders-and-Encoders]] -- `TiffDecoder` and `TiffEncoder`.
- [[PNG Internals|PNG-Internals]] -- PNG chunks, filters and APNG frames.
- [[Common Utilities|Common-Utilities]] -- `InputBuffer` and bounded `inflate`.

---

[[Home]] | [[PNG Internals|PNG-Internals]] | [[Common Utilities|Common-Utilities]] | [[Decoders & Encoders|Decoders-and-Encoders]]
