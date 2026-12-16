# Image Formats

All supported image formats decoded/encoded by `image-in-browser`, the `ImageFormat` enum, format capability matrix, MIME types, file extensions, and compression mode details.

---

## `ImageFormat` Enum

```typescript
enum ImageFormat {
  bmp = 0,
  gif = 1,
  ico = 2,
  jpg = 3,
  png = 4,
  pnm = 5,
  psd = 6,
  pvr = 7,
  tga = 8,
  tiff = 9,
  webp = 10,
  custom = 11,
  invalid = 12,
}
```

---

## Format Capabilities

| Format | Decode | Encode | Animation | Alpha | Max Depth |
|--------|--------|--------|-----------|-------|-----------|
| **BMP** | Yes | Yes | No | 32-bit RGBA | 32 bpp |
| **GIF** | Yes | Yes | Yes | 1-bit binary | 8-bit indexed |
| **ICO** | Yes | Yes | No | Full 32-bit | 32 bpp |
| **CUR** | No | Yes | No | Full 32-bit | 32 bpp |
| **JPEG** | Yes | Yes | No | RGBA / grayscale+alpha (decode only) | 8-bit |
| **PNG** | Yes | Yes | Yes (APNG) | 8/16-bit | 16-bit/channel |
| **PNM** | Yes | No | No | No | 16-bit (PGM/PPM; 1-bit PBM) |
| **PSD** | Yes | No | No | RGB/RGBA alpha | 8-bit/channel |
| **PVR** | Yes | Yes | No | Per format | Varies |
| **TGA** | Yes | Yes | No | 1-bit (16 bpp), 8-bit (32 bpp) | 32 bpp |
| **TIFF** | Yes | Yes | Multi-page (decode + encode) | Full alpha | 64-bit/channel (float); 32-bit int/uint |
| **WebP** | Yes | Yes (lossless + lossy) | Yes | 8-bit | 8-bit |

---

## MIME Types

| Format | MIME Types |
|--------|------------|
| BMP | `image/bmp`, `image/x-bmp` |
| GIF | `image/gif` |
| ICO | `image/x-icon`, `image/vnd.microsoft.icon` |
| JPEG | `image/jpeg` |
| PNG | `image/png` |
| PNM | `image/x-portable-bitmap`, `image/x-portable-pixmap`, `image/x-portable-anymap` |
| PSD | `application/photoshop`, `application/psd`, `application/x-photoshop`, `image/psd`, `image/vnd.adobe.photoshop` |
| PVR | `image/x-pvr` |
| TGA | `image/x-targa`, `image/x-tga` |
| TIFF | `image/tiff`, `image/tiff-fx` |
| WebP | `image/webp` |

---

## File Extensions

| Format | Extensions |
|--------|------------|
| BMP | `.bmp` |
| GIF | `.gif` |
| ICO | `.ico` |
| CUR | `.cur` (encode-only) |
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| PNM | `.pnm`, `.pbm`, `.pgm`, `.ppm` |
| PSD | `.psd` |
| PVR | `.pvr` |
| TGA | `.tga` |
| TIFF | `.tif`, `.tiff` |
| WebP | `.webp` |

> [!NOTE]
> `.cur` is recognized only by `findEncoderForNamedImage`, which returns
> `CurEncoder`. `findDecoderForNamedImage` returns `undefined` for `.cur`;
> CUR decoding is unsupported, and `IcoInfo.read` rejects `IcoType.cur`.

---

## Format-Specific Feature Details

### BMP (Windows Bitmap)

**Decoder:** `BmpDecoder` (embedded DIB payloads in ICO files use the internal `DibDecoder` helper)
**Encoder:** `BmpEncoder`
**Compression modes (enum):** `none`, `rle8`, `rle4`, `bitfields`, `jpeg`, `png`, `alphaBitfields`, `cmyk`, `cmykRle8`, `cmykRle4`

- Supports the standard BMP bit depths: 1, 4, 8, 16, 24, 32 bpp
- Reads bottom-up and top-down scanline order
- Decodes uncompressed data and bitfields (16-bit masks and 32-bit `bitfields`); RLE4/RLE8, embedded JPEG/PNG (BI_JPEG, BI_PNG), CMYK compression and 32-bit `alphaBitfields` are not decoded
- The compression field is not validated on the 1/4/8/16/24-bpp paths: unsupported compression is read as uncompressed and produces incorrect pixels rather than an error
- Bitfield masks (`BmpInfo.redMask`, `greenMask`, `blueMask`, `alphaMask`) for 16/32 bpp
- Encoder produces uncompressed indexed (1/2/4/8 bpp), 16-bit bitfields (4 bits per channel), 24-bit RGB (`BI_RGB`) and 32-bit RGBA (bitfields) BMPs. 24-bit output does not use bitfields, row padding is zero-filled, and 32-bit output preserves alpha; 8-bit grayscale images are written as indexed BMPs with a grayscale palette

### GIF

**Decoder:** `GifDecoder`
**Encoder:** `GifEncoder`
**Key classes:** `GifInfo`, `GifColorMap`, `GifImageDesc`

- Full animated GIF support with frame disposal and delay
- LZW decompression
- 1-bit per-pixel transparency via color map transparency index
- Interlaced GIF decoding
- `GifColorMap` provides `getColor`/`setColor`/`findColor` palette operations
- `GifImageDesc` provides per-frame `x`, `y`, `width`, `height`, `interlaced`, `duration`, `disposal`, `transparent`
- Encoder: frames without a palette are converted to 8-bit before quantization when needed (non-`uint8`/HDR input is accepted); `ditherStrength` affects Bayer kernels only, and `ditherSerpentine` selects the fallback scan order

### ICO (Windows Icon / Cursor)

**Decoder:** `IcoDecoder` 
**Encoders:** `IcoEncoder` (`.ico`), `CurEncoder` (`.cur`)
**Additional methods:** `decodeImageLargest()` on `IcoDecoder`, `encodeImages()` on both encoders
**Key types:** `IcoType.ico` (1), `IcoType.cur` (2), `IcoInfo`, `IcoInfoImage`, `IcoBmpInfo`

- Multiple images in one file (16x16, 32x32, 48x48, 256x256)
- Sizes are limited to 256x256
- Encoders store each image as a PNG payload
- `CurEncoder` writes CUR containers with per-image hot spots
- CUR files are **encode-only**: `IcoInfo.read` rejects `IcoType.cur`
- `IcoBmpInfo extends BmpInfo` with corrected height (ICO BMP stores doubled height)

### JPEG

**Decoder:** `JpegDecoder`
**Encoder:** `JpegEncoder`
**Chroma:** `JpegChroma.yuv444` (4:4:4) or `JpegChroma.yuv420` (4:2:0)

- Baseline and progressive JPEG decoding
- 4:4:4, 4:2:2, 4:2:0 chroma subsampling
- Color modes: grayscale, grayscale+alpha, YCbCr, RGB, RGBA, CMYK (plain `C`/`M`/`Y`/`K` components or Adobe transform 0), and Adobe YCCK; grayscale decodes to 3-channel RGB, while grayscale+alpha and RGBA decode to 4-channel RGBA
- Subsampled chroma is upsampled with libjpeg's triangle filter by default; sample-replication box upsampling is available via `new JpegDecoder(..., 1, false)` or `JpegData.fancyUpsampling = false`, and is always used at 1/8 scale
- 8-bit sample precision; 12-bit (extended) frames are parsed but output as 8-bit data
- Progressive AC refinement handles correction bits for negative coefficients like baseline decoding
- Scaled decoding at 1/2, 1/4 or 1/8 size via `decodeJpg({ scale })` or `JpegDecoder`
- Encoder accepts grayscale, grayscale+alpha, RGB, RGBA and palette images in any pixel format; it always writes a 3-component 8-bit YCbCr JPEG, flattening alpha over `image.backgroundColor` (default white)
- ICC profile reading and writing (APP2 segments; see [[ICC Profiles|ICC-Profiles]])
- EXIF extraction via `JpegUtils.decodeExif` (see [[EXIF Metadata|EXIF]])
- EXIF injection via `JpegUtils.injectExif`

→ See [[JPEG Internals|JPEG-Internals]] for codec internals.

### PNG (Portable Network Graphics)

**Decoder:** `PngDecoder`
**Encoder:** `PngEncoder`
**Encoder options:** `level` (0-9), `filter` (none/sub/up/average/paeth), `pixelDimensions`, `cicpData`

- All PNG color types: grayscale, RGB, indexed, grayscale+alpha, RGBA
- Bit depths 1, 2, 4, 8, 16
- Interlaced (Adam7) decoding
- Full APNG (animated PNG) support with frame blending and disposal: the decoder reads `acTL` repeat into `PngInfo.repeat` (but does not copy it to decoded `MemoryImage.loopCount`), and supports 3 disposal and 2 blend modes. The encoder writes `image.loopCount` and always writes dispose=background (1), blend=source (0)
- tEXt metadata text chunks
- ICC profile embedding (iCCP chunk; see [[ICC Profiles|ICC-Profiles]])
- CICP color data (cICP chunk) for HDR/wide-gamut
- Physical pixel dimensions (pHYs chunk)

→ See [[PNG Internals|PNG-Internals]] for chunk-level API.

### PNM (Portable Anymap)

**Decoder:** `PnmDecoder`
**Formats:** `PnmFormat.pbm` (PBM P1), `pbm4` (PBM P4), `pgm2` (PGM ASCII), `pgm5` (PGM binary), `ppm3` (PPM ASCII), `ppm6` (PPM binary)

- PBM P1/P4, PGM (P2/P5) and PPM (P3/P6) variants are recognized
- Header tokens are separated by any PNM whitespace and `#` comments run to the end of the line; adjacent P1 bit digits without spaces are accepted
- PBM uses 1 = black and 0 = white; binary P4 rows are packed most-significant bit first and padded to whole bytes
- ASCII P2/P3 parse decimal samples; binary P5/P6 read 8-bit samples for `maxval <= 255` and big-endian 16-bit samples for `maxval > 255`. Values are clamped to `0..maxval` and scaled to the selected output format's full range
- Output format is selected from `maxval` (`Format.uint1` through `Format.uint16`); `maxval` must be between 1 and 65535
- Binary data starts after a single whitespace byte (which need not be a newline), and its length is checked up front; truncated data throws `LibError`
- No encoder for PNM

### PSD (Adobe Photoshop)

**Decoder:** `PsdDecoder`
**Key classes:** `PsdImage`, `PsdLayer`, `PsdChannel`, `PsdMask`, `PsdBlendingRanges`, layer effects

- Parses the PSD header, layers, channels, masks, blend modes, image resources and layer effects
- Color modes: `rgb`, `grayscale`, `cmyk` and `lab` are rendered; `bitmap`, `indexed` and `duoTone` are rejected. The exported `PsdColorMode` numbering does not match the PSD spec (`5/6/7` instead of `7/8/9`), so standard Lab files (mode 9) are rejected and the spec's multichannel mode 7 is treated as Lab
- Input bit depths: 8 and 16 bpp; output is always 8-bit/channel, so 16-bit samples are truncated to their high byte. 16-bit RLE data is not decoded correctly
- Alpha: RGB/RGBA alpha channels decode; grayscale+alpha and CMYK+alpha merged images are not decoded correctly
- Decoding returns the stored merged composite; layer blending, masks and effects are parsed but not applied
- Image resource blocks (8BIM)
- 28 Photoshop blend mode FourCC codes
- `PsdDecoder(maxPixels)` limits the image and every layer (see
  [[Decoding Limits & Errors|Decoding-Limits]]); malformed data claiming more
  than its bytes can hold is rejected

→ See [[PSD Format Internals|PSD-Format]] for full PSD API.

### PVR (PowerVR Texture)

**Decoder:** `PvrDecoder`
**Encoder:** `PvrEncoder`
**Formats:** `PvrFormat.auto`, `rgb2`, `rgba2`, `rgb4`, `rgba4`

- PVRTC 4bpp (RGB and RGBA) in PVR2, PVR3 and Apple containers
- Uncompressed PVR2 formats: RGBA4444, RGBA5551, RGBA8888, RGB565, RGB555, RGB888, I8 and AI8
- PVRTC 2bpp, ETC and DXT are not decoded
- `Pvr2Info` / `Pvr3Info` / `PvrAppleInfo` container parsing; mipmap and surface counts are parsed, but a single surface is supported and mip levels beyond the first are not decoded
- Encoder uses 4bpp PVRTC for every `PvrFormat`; `rgb2`/`rgba2` files are not readable by `PvrDecoder`

### TGA (Truevision Targa)

**Decoder:** `TgaDecoder`
**Encoder:** `TgaEncoder`

- `TgaImageType`: `none`, `palette`, `rgb`, `gray`, `paletteRle`, `rgbRle`, `grayRle`
- Decodes color-mapped (`palette`, `paletteRle`), true-color (`rgb`, `rgbRle`) and grayscale (`gray`, `grayRle`) images
- 8-bit color-mapped indices and 8-bit grayscale samples; 16, 24 and 32 bpp true-color
- 8-bit grayscale decodes to a single-channel `MemoryImage`; 16-bit grayscale (grayscale+alpha) is not supported and is rejected by `isValidFile`
- `none` and the reserved image types 4-8 are not decodable and are rejected by `isValidFile`
- RLE compression (decode) for every supported image type
- Color maps with up to 256 entries; 24- and 32-bit entries decode correctly, while 16-bit entries are accepted by `isValid` but decode incorrectly
- Rows are assumed bottom-up (the TGA default); the top-down screen-origin flag is parsed but not applied
- Encoder writes only uncompressed 24-bit RGB or 32-bit RGBA (grayscale is widened, palettes are expanded)

### TIFF (Tagged Image File Format)

**Decoder:** `TiffDecoder`
**Encoder:** `TiffEncoder`
**Compression:** `none`, `ccittRle`, `ccittFax3`, `ccittFax4`, `lzw`, `oldJpeg`, `jpeg`, `zip`/`deflate`, `packBits` (the `TiffCompression` enum also lists codes that are not decoded)

- Multi-page/multi-frame TIFF decoding; the encoder writes one uncompressed page per frame (every frame by default, or the first with `singleFrame: true`). Multi-page output marks each IFD with `SubfileType = 2` and `PageNumber = [index, total]`
- Both big-endian (MM) and little-endian (II) byte order
- Tiled and stripped image organization
- Photometric types: grayscale (white/black is zero), RGB, palette, transparency mask, CMYK and YCbCr; 8-bit 3-sample YCbCr with 1/2/4 horizontal and vertical subsampling and `none`/LZW/PackBits/Deflate/ZIP compression is upsampled and converted to RGB using `ReferenceBlackWhite` and `YCbCrCoefficients` (Rec. 601 defaults). JPEG and old-style JPEG YCbCr is decoded by the JPEG decoder; other YCbCr combinations are read as raw/generic samples. Other 8-bit-aligned types are read as generic samples
- Sample formats: unsigned integer, signed integer, float (up to 64 bits)
- CCITT Group 3 (1D/2D, including alternating 1D/2D lines) and Group 4 fax decompression
- LZW decompression, including pre-libtiff-5 LSB-first bit packing and code-width change points
- PackBits decompression handles partial final strips; old-style JPEG strips whose scan is split across strips are joined into one JPEG stream with restart markers when needed (old-style JPEG uses box chroma upsampling)
- JPEG-compressed strips and tiles reuse DQT/DHT/DRI tables from the `JPEGTables` tag (`0x015b`) when present and clip edge tiles/strips to the image; new-style JPEG uses triangle-filter chroma upsampling
- Planar JPEG (`PlanarConfiguration = 2`, `Compression = jpeg`) decodes independent single-component planes for RGB, 8-bit grayscale and CMYK (converted to RGB) layouts
- `ExtraSamples` is parsed but not applied during decoding; alpha values are used as stored, with no associated-alpha unpremultiplication. The encoder writes `ExtraSamples = 2` (unassociated alpha) for 2/4-channel non-palette frames
- Encoder: uncompressed strips, 16-bit palette `ColorMap`, HDR converted to 8-bit, copied source EXIF layout/codec tags stripped so the written strip layout is consistent; frames with 4 bytes or fewer of raw pixels are padded to 5 bytes so `StripOffsets` is written out-of-line
- 16-bit per sample color maps

→ See [[TIFF Internals|TIFF-Internals]] for codec internals.

### WebP

**Decoder:** `WebPDecoder`
**Encoder:** `WebPEncoder` (lossless and lossy)

- `WebPFormat`: `undefined`, `lossy`, `lossless`, `animated`
- Lossless VP8L encoding is the default; set `lossless: false` for VP8 lossy encoding with `quality`, `method` and `alphaQuality`
- VP8 lossy: intra prediction, DCT/WHT transform, loop filter, segmentation
- VP8L lossless: LZ77 back-references, Huffman coding, color cache, predictor/subtract-green/cross-color/color-indexing transforms
- Separate alpha channel (VP8L-compressed, lossy ALPH, or uncompressed)
- Animated WebP (ANIM/ANMF chunks)
- ICC profile and EXIF metadata embedded in RIFF chunks (see [[ICC Profiles|ICC-Profiles]] and [[EXIF Metadata|EXIF]]; the reader also exposes XMP)

→ See [[WebP Internals|WebP-Internals]] for full VP8/VP8L API.

---

## Feature Matrix: Compression Methods

| Format | Compression Methods | Notes |
|--------|---------------------|-------|
| BMP | None, Bitfields | RLE4/RLE8 and embedded JPEG/PNG are read as uncompressed (not rejected); 32-bit `alphaBitfields` and CMYK modes are unsupported; encoder: uncompressed, 24-bit uses `BI_RGB`, 16/32-bit use bitfields |
| GIF | LZW | Palette-based, 256 colors max per frame; encoder converts non-uint8 frames before quantizing |
| ICO | BMP or PNG payload | `encodeImages` for multi-resolution |
| JPEG | DCT + Huffman | Quality 1-100 (clamped), chroma 4:4:4 or 4:2:0; encoder flattens alpha and writes 3-component YCbCr; decoder reads grayscale/grayscale+alpha/RGB/YCbCr/RGBA/CMYK/Adobe YCCK and supports triangle or box chroma upsampling |
| PNG | Deflate (zlib) | Level 0-9, 5 filter types |
| PNM | None (raw) or ASCII | Read-only; P1-P6 including binary P4; binary P5/P6 supports 8-bit and 16-bit big-endian samples; samples scaled from `0..maxval` |
| PSD | None or PackBits RLE | Read-only |
| PVR | PVRTC 4bpp, uncompressed PVR2 | PVRTC 2bpp, ETC and DXT are not decoded |
| TGA | None or RLE | Encoder: uncompressed 24/32-bit only |
| TIFF | None, CCITT RLE/Fax3/Fax4, LZW, old JPEG/JPEG (including `JPEGTables` and planar JPEG), Deflate/ZIP, PackBits | Encoder: uncompressed multi-page (frames as pages; `singleFrame` for one page) |
| WebP | VP8 (lossy), VP8L (lossless) | Encoder: both, lossless by default |

---

## Animation Feature Matrix

| Format | Container Mechanism | Frame Disposal | Frame Blend | Loop Count |
|--------|---------------------|----------------|-------------|------------|
| GIF | Image blocks + Graphic Control Extension | Yes (4 modes) | Overwrite only | Yes |
| PNG (APNG) | acTL + fcTL + fdAT chunks | Yes (3 modes decoded; encoder writes background) | Yes (source/over decoded; encoder writes source) | Encoder uses `image.loopCount`; decoder exposes `PngInfo.repeat` only |
| WebP | ANIM + ANMF chunks | Yes | Yes | Yes (loopCount) |
| TIFF | Multiple IFDs (pages), decode and encode | N/A (pages) | N/A | N/A |

---

## Decoding Limits

Every decoder checks dimensions before allocating pixels. The default limit is
`defaultMaxPixels` (`1 << 28`, i.e. 16384 x 16384); change it with
`setDefaultMaxPixels`, or pass `maxPixels` to most decoder constructors (or set
it as a property on `GifDecoder`/`WebPDecoder`). Animated frames share the
budget (`PixelBudget`). A value `<= 0` disables the limit.
JPEG can additionally be decoded at 1/2, 1/4 or 1/8 scale.

```typescript
import { decodeJpg, setDefaultMaxPixels } from 'image-in-browser';

setDefaultMaxPixels(1 << 26);
const thumb = decodeJpg({ data: jpgBytes, scale: 8 });
```

See [[Decoding Limits & Errors|Decoding-Limits]] for the full contract.

---

## Usage: Format Detection & Conversion

```typescript
import {
  decodeImage, encodeImageByMimeType, findFormatForData, ImageFormat
} from 'image-in-browser';

// Auto-detect and decode
const image = decodeImage({ data: fileBytes });
if (!image) throw new Error('Decode failed');

// Convert between formats in two steps
const pngBytes = encodeImageByMimeType({ image, mimeType: 'image/png' });
const webpBytes = encodeImageByMimeType({ image, mimeType: 'image/webp' });

// Check format without decoding
const format = findFormatForData(fileBytes);
if (format === ImageFormat.jpg) {
  console.log('JPEG detected');
}
```

## Quick Reference: Per-Format Decode

```typescript
import {
  decodeJpg, decodePng, decodeGif, decodeWebP, decodeBmp,
  decodeTga, decodeTiff, decodeIco, decodePnm, decodePsd, decodePvr
} from 'image-in-browser';

const jpg = decodeJpg({ data: jpgBytes });
const png = decodePng({ data: pngBytes });
const gif = decodeGif({ data: gifBytes });
const webp = decodeWebP({ data: webpBytes });
const bmp = decodeBmp({ data: bmpBytes });
const tga = decodeTga({ data: tgaBytes });
const tiff = decodeTiff({ data: tiffBytes });
const ico = decodeIco({ data: icoBytes, largest: true });
const pnm = decodePnm({ data: pnmBytes });
const psd = decodePsd({ data: psdBytes });
const pvr = decodePvr({ data: pvrBytes });
```

## Quick Reference: Per-Format Encode

```typescript
import {
  encodeJpg, encodePng, encodeGif, encodeWebP, encodeBmp,
  encodeTga, encodeTiff, encodeIco, encodePvr
} from 'image-in-browser';

const jpgEncoded = encodeJpg({ image, quality: 85 });
const pngEncoded = encodePng({ image, level: 9 });
const gifEncoded = encodeGif({ image, repeat: 0 });
const webpLossless = encodeWebP({ image });
const webpLossy = encodeWebP({ image, lossless: false, quality: 75 });
const bmpEncoded = encodeBmp({ image });
const tgaEncoded = encodeTga({ image });
const tiffEncoded = encodeTiff({ image });
const icoEncoded = encodeIco({ image });
const pvrEncoded = encodePvr({ image });
```

## Related Pages

- [[Decoders & Encoders|Decoders-and-Encoders]] -- Per-format codec classes.
- [[Decoding Limits & Errors|Decoding-Limits]] -- Size limits and malformed-data behavior.
- [[ICC Profiles|ICC-Profiles]] -- ICC storage in JPEG, PNG and WebP.
- [[EXIF Metadata|EXIF]] -- EXIF storage and injection.

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[EXIF Metadata|EXIF]] | [[API Overview|API-Overview]]
