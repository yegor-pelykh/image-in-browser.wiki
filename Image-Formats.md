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
| **JPEG** | Yes | Yes | No | No | 8-bit (12-bit extended) |
| **PNG** | Yes | Yes | Yes (APNG) | 8/16-bit | 16-bit/channel |
| **PNM** | Yes | No | No | No | 16-bit/channel |
| **PSD** | Yes | No | No | Full alpha | 32-bit/channel |
| **PVR** | Yes | Yes | No | Per format | Varies |
| **TGA** | Yes | Yes | No | 8-bit | 32 bpp |
| **TIFF** | Yes | Yes | Multi-page | Full alpha | 32-bit/channel |
| **WebP** | Yes | Yes (lossless) | Yes | 8-bit | 8-bit |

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
| ICO | `.ico`, `.cur` |
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| PNM | `.pnm`, `.pbm`, `.pgm`, `.ppm` |
| PSD | `.psd` |
| PVR | `.pvr` |
| TGA | `.tga` |
| TIFF | `.tif`, `.tiff` |
| WebP | `.webp` |

---

## Format-Specific Feature Details

### BMP (Windows Bitmap)

**Decoder:** `BmpDecoder` / `DibDecoder`
**Encoder:** `BmpEncoder`
**Compression modes:** `none`, `rle8`, `rle4`, `bitfields`, `jpeg`, `png`, `alphaBitfields`, `cmyk`, `cmykRle8`, `cmykRle4`

- Supports all standard BMP bit depths: 1, 4, 8, 16, 24, 32 bpp
- Reads bottom-up and top-down scanline order
- RLE4/RLE8 compression decompression
- Bitfield masks (`BmpInfo.redMask`, `greenMask`, `blueMask`, `alphaMask`) for 16/32 bpp
- Can read JPEG/PNG compressed BMPs (BI_JPEG, BI_PNG)
- Encoder produces uncompressed 24/32 bpp BMPs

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

### ICO (Windows Icon / Cursor)

**Decoder:** `IcoDecoder` 
**Encoder:** `IcoEncoder`
**Additional methods:** `decodeImageLargest()` on `IcoDecoder`, `encodeImages()` on `IcoEncoder`
**Key types:** `IcoType.ico` (1), `IcoType.cur` (2), `IcoInfo`, `IcoInfoImage`, `IcoBmpInfo`

- Multiple images in one file (16x16, 32x32, 48x48, 256x256)
- CUR cursor files with hotspot support
- BMP and PNG payload support
- `IcoBmpInfo extends BmpInfo` with corrected height (ICO BMP stores doubled height)

### JPEG

**Decoder:** `JpegDecoder`
**Encoder:** `JpegEncoder`
**Chroma:** `JpegChroma.yuv444` (4:4:4) or `JpegChroma.yuv420` (4:2:0)

- Baseline and progressive JPEG decoding
- 4:4:4, 4:2:2, 4:2:0 chroma subsampling
- YCbCr, RGB, CMYK, and grayscale color spaces
- 8-bit and 12-bit precision
- EXIF extraction via `JpegUtils.decodeExif`
- EXIF injection via `JpegUtils.injectExif`

→ See [[JPEG Internals|JPEG-Internals]] for codec internals.

### PNG (Portable Network Graphics)

**Decoder:** `PngDecoder`
**Encoder:** `PngEncoder`
**Encoder options:** `level` (0-9), `filter` (none/sub/up/average/paeth), `pixelDimensions`, `cicpData`

- All PNG color types: grayscale, RGB, indexed, grayscale+alpha, RGBA
- Bit depths 1, 2, 4, 8, 16
- Interlaced (Adam7) decoding
- Full APNG (animated PNG) support with frame blending and disposal
- tEXt/zTXt/iTXt metadata text chunks
- ICC profile embedding (iCCP chunk)
- CICP color data (cICP chunk) for HDR/wide-gamut
- Physical pixel dimensions (pHYs chunk)

→ See [[PNG Internals|PNG-Internals]] for chunk-level API.

### PNM (Portable Anymap)

**Decoder:** `PnmDecoder`
**Formats:** `PnmFormat.pbm` (bitmap), `pgm2` (PGM ASCII), `pgm5` (PGM binary), `ppm3` (PPM ASCII), `ppm6` (PPM binary)

- PBM (P1/P4), PGM (P2/P5), PPM (P3/P6) variants
- ASCII and binary PNM reading
- No encoder for PNM

### PSD (Adobe Photoshop)

**Decoder:** `PsdDecoder`
**Key classes:** `PsdImage`, `PsdLayer`, `PsdChannel`, `PsdMask`, `PsdBlendingRanges`, layer effects

- Full PSD structure parsing
- All color modes: `bitmap`, `grayscale`, `indexed`, `rgb`, `cmyk`, `multiChannel`, `duoTone`, `lab`
- Bit depths: 1, 8, 16, 32
- Layer compositing with blend modes, opacity, and masks
- Layer effects: drop shadow, inner shadow, bevel, inner/outer glow, solid fill
- Image resource blocks (8BIM)
- 27 Photoshop blend mode FourCC codes

→ See [[PSD Format Internals|PSD-Format]] for full PSD API.

### PVR (PowerVR Texture)

**Decoder:** `PvrDecoder`
**Encoder:** `PvrEncoder`
**Formats:** `PvrFormat.auto`, `rgb2`, `rgba2`, `rgb4`, `rgba4`

- PVRTC 2bpp and 4bpp (RGB and RGBA)
- ETC1, ETC2, DXT1-DXT5 support via decoder
- `Pvr2Info` / `Pvr3Info` / `PvrAppleInfo` container parsing
- Mipmap chain support

### TGA (Truevision Targa)

**Decoder:** `TgaDecoder`
**Encoder:** `TgaEncoder`

- `TgaImageType`: `none`, `palette`, `rgb`, `gray`, `paletteRle`, `rgbRle`, `grayRle`
- Color-mapped (paletted), true-color, and grayscale
- RLE compression
- 8, 16, 24, 32 bpp
- Bottom-up and top-down screen origin
- Color map support

### TIFF (Tagged Image File Format)

**Decoder:** `TiffDecoder`
**Encoder:** `TiffEncoder`
**Compression:** 23 compression types including `none`, `lzw`, `deflate`, `packBits`, `ccittFax3`, `ccittFax4`, `jpeg`, `jp2000`

- Multi-page/multi-frame TIFF
- Both big-endian (MM) and little-endian (II) byte order
- Tiled and stripped image organization
- All photometric interpretations: grayscale, RGB, palette, CMYK, YCbCr, CIE Lab, ICC Lab
- Sample formats: unsigned integer, signed integer, float
- CCITT Group 3 (1D/2D) and Group 4 fax decompression
- LZW decompression
- Separate associated/unassociated alpha channel
- 16-bit per sample color maps

→ See [[TIFF Internals|TIFF-Internals]] for codec internals.

### WebP

**Decoder:** `WebPDecoder`
**Encoder:** `WebPEncoder` (lossless only)

- `WebPFormat`: `undefined`, `lossy`, `lossless`, `animated`
- VP8 lossy: intra prediction, DCT/WHT transform, loop filter, segmentation
- VP8L lossless: LZ77 back-references, Huffman coding, color cache, predictor/subtract-green/cross-color/color-indexing transforms
- Separate alpha channel (VP8L-compressed or uncompressed)
- Animated WebP (ANIM/ANMF chunks)
- ICC profile, EXIF, XMP metadata embedded in RIFF chunks

→ See [[WebP Internals|WebP-Internals]] for full VP8/VP8L API.

---

## Feature Matrix: Compression Methods

| Format | Compression Methods | Notes |
|--------|---------------------|-------|
| BMP | None, RLE4, RLE8, Bitfields, JPEG, PNG | Encoder: uncompressed only |
| GIF | LZW | Palette-based, 256 colors max per frame |
| ICO | BMP or PNG payload | `encodeImages` for multi-resolution |
| JPEG | DCT + Huffman | Quality 0-100, chroma 4:4:4 or 4:2:0 |
| PNG | Deflate (zlib) | Level 0-9, 5 filter types |
| PNM | None (raw) or ASCII | Read-only |
| PSD | None or PackBits RLE | Read-only |
| PVR | PVRTC, ETC, DXT | GPU texture formats |
| TGA | None or RLE | Encoder: both available |
| TIFF | None, LZW, Deflate, PackBits, CCITT Fax 3/4, JPEG, JPEG 2000, +16 more | Encoder: basic |
| WebP | VP8 (lossy), VP8L (lossless) | Encoder: lossless only |

---

## Animation Feature Matrix

| Format | Container Mechanism | Frame Disposal | Frame Blend | Loop Count |
|--------|---------------------|----------------|-------------|------------|
| GIF | Image blocks + Graphic Control Extension | Yes (4 modes) | Overwrite only | Yes |
| PNG (APNG) | acTL + fcTL + fdAT chunks | Yes (3 modes) | Yes (source/over) | Yes (repeat) |
| WebP | ANIM + ANMF chunks | Yes | Yes | Yes (loopCount) |
| TIFF | Multiple IFDs (pages) | N/A (pages) | N/A | N/A |

---

## Usage: Format Detection & Conversion

```typescript
import {
  decodeImage, encodeImageByMimeType, findFormatForData, ImageFormat
} from 'image-in-browser';

// Auto-detect and decode
const image = decodeImage({ data: fileBytes });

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
const webpEncoded = encodeWebP({ image });
const bmpEncoded = encodeBmp({ image });
const tgaEncoded = encodeTga({ image });
const tiffEncoded = encodeTiff({ image });
const icoEncoded = encodeIco({ image });
const pvrEncoded = encodePvr({ image });
```

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[EXIF Metadata|EXIF]] | [[API Overview|API-Overview]]
