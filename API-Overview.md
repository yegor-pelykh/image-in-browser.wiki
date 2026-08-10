# API Overview

Complete categorized index of all public exports.

---

## Top-Level Convenience Functions

| Function | Description |
|----------|-------------|
| `decodeImage(opt)` | Auto-detect format and decode |
| `decodeImageByMimeType(opt)` | Decode by MIME type |
| `decodeNamedImage(opt)` | Decode by filename extension |
| `encodeImageByMimeType(opt)` | Encode to MIME type |
| `encodeNamedImage(opt)` | Encode by filename extension |
| `findDecoderForData(data)` | Find decoder for raw bytes |
| `findDecoderForFormat(format)` | Find decoder by `ImageFormat` |
| `findDecoderForMimeType(mime)` | Find decoder by MIME type |
| `findDecoderForNamedImage(name)` | Find decoder by filename |
| `findEncoderForData(data)` | Find encoder for raw bytes |
| `findEncoderForMimeType(mime)` | Find encoder by MIME type |
| `findEncoderForNamedImage(name)` | Find encoder by filename |
| `findFormatForData(data)` | Identify format from bytes |

Format-specific:
`decodeJpg` / `encodeJpg`, `decodePng` / `encodePng`, `decodeGif` / `encodeGif`, `decodeWebP` / `encodeWebP`, `decodeTiff` / `encodeTiff`, `decodeBmp` / `encodeBmp`, `decodeIco` / `encodeIco` / `encodeIcoImages`, `decodeTga` / `encodeTga`, `decodePnm`, `decodePsd`, `decodePvr` / `encodePvr`, `decodeJpgExif`, `injectJpgExif`

→ [[Top-Level Functions|Top-Level-Functions]]

---

## Image & Pixel Types

| Class / Interface | Description |
|-------------------|-------------|
| `MemoryImage` | Central image object, holds data + metadata + frames |
| `MemoryImageData` | Interface for pixel buffer + format info |
| `Pixel` | Interface for iteratable pixel access |
| `UndefinedPixel` | Constant singleton for invalid pixels |
| `Palette` | Interface for indexed color palettes |
| `Color` | Interface for abstract color access |
| `Quantizer` | Interface for color quantization |

→ [[MemoryImage|MemoryImage]], [[Pixel|Pixel]], [[Palette|Palette]], [[Color|Color]], [[Quantizers|Quantizers]]

---

## Color Types (12 format-specific classes)

All implement `Color`:

`ColorUint1`, `ColorUint2`, `ColorUint4`, `ColorUint8`, `ColorUint16`, `ColorUint32`, `ColorInt8`, `ColorInt16`, `ColorInt32`, `ColorFloat16`, `ColorFloat32`, `ColorFloat64`, `ColorRgb8`, `ColorRgba8`

---

## Pixel Types (13 format-specific classes)

`PixelUint1`, `PixelUint2`, `PixelUint4`, `PixelUint8`, `PixelUint16`, `PixelUint32`, `PixelInt8`, `PixelInt16`, `PixelInt32`, `PixelFloat16`, `PixelFloat32`, `PixelFloat64`, `PixelUndefined`

---

## Image Data Types (12 format-specific classes)

`MemoryImageDataUint1` through `MemoryImageDataFloat64`

---

## Palette Types (9 format-specific classes)

`PaletteUint8`, `PaletteUint16`, `PaletteUint32`, `PaletteInt8`, `PaletteInt16`, `PaletteInt32`, `PaletteFloat16`, `PaletteFloat32`, `PaletteFloat64`

---

## Drawing Classes & Interfaces

| Name | Description |
|------|-------------|
| `Draw` | Abstract class with static drawing methods |
| `BlendMode` | 15 compositing blend modes |
| `CircleQuadrant` | Bitmask for circle quadrant selection |

Option interfaces: `DrawLineOptions`, `DrawCircleOptions`, `DrawPixelOptions`, `DrawPolygonOptions`, `DrawRectOptions`, `FillOptions`, `FillCircleOptions`, `FillFloodOptions`, `FillPolygonOptions`, `FillRectOptions`, `CompositeImageOptions`, `MaskFloodOptions`

→ [[Drawing|Drawing]]

---

## Filter Classes & Enums

| Name | Description |
|------|-------------|
| `Filter` | Abstract class with 35+ static filter methods |
| `DitherKernel` | Dither algorithms (10 types) |
| `DitherScanOrder` | Dither scan patterns |
| `NoiseType` | Noise generation types |
| `PixelateMode` | Pixelation modes |
| `QuantizeMethod` | Quantization methods |
| `SolarizeMode` | Solarization modes |
| `ContrastMode` | Contrast adjustment modes |
| `HistogramEqualizeMode` | Histogram equalization modes |
| `SeparableKernel` | Separable convolution kernel |
| `SeparableKernelApplyOptions` | Options for kernel application |

→ [[Filters|Filters]]

---

## Transform Classes & Enums

| Name | Description |
|------|-------------|
| `Transform` | Abstract class with static transform methods |
| `FlipDirection` | horizontal, vertical, both |
| `Interpolation` | nearest, linear, cubic, average |
| `TrimMode` | transparent, topLeftColor, bottomRightColor |
| `TrimSide` | Bitmask for trim sides |
| `ExpandCanvasPosition` | 9 positions for canvas expansion |

→ [[Transform|Transform]]

---

## Decoders & Encoders

### Decoders (implement `Decoder` interface):
`BmpDecoder`, `GifDecoder`, `IcoDecoder`, `JpegDecoder`, `PngDecoder`, `PnmDecoder`, `PsdDecoder`, `PvrDecoder`, `TgaDecoder`, `TiffDecoder`, `WebPDecoder`, `DibDecoder`

### Encoders (implement `Encoder` interface):
`BmpEncoder`, `GifEncoder`, `IcoEncoder`, `JpegEncoder`, `PngEncoder`, `PvrEncoder`, `TgaEncoder`, `TiffEncoder`, `WebPEncoder`, `WinEncoder`

→ [[Decoders & Encoders|Decoders-and-Encoders]]

---

## EXIF Types

| Class/Interface | Description |
|-----------------|-------------|
| `ExifData` | Container for all EXIF data |
| `ExifEntry` | Single EXIF tag entry |
| `ExifTag` | EXIF tag descriptor |
| `IfdContainer` | Container for IFD directories |
| `IfdDirectory` | Single IFD directory (image, EXIF, GPS, thumbnail, interop) |
| `IfdValue` | Abstract class for typed IFD values |
| 13 concrete `Ifd*Value` classes | `IfdAsciiValue`, `IfdByteValue`, `IfdDoubleValue`, etc. |
| `IfdValueType` | Enum of IFD value types |
| `JpegUtils` | JPEG EXIF utilities |

→ [[EXIF Metadata|EXIF]]

---

## Format-Specific Internal Types

### BMP:
`BmpCompressionMode`, `BmpFileHeader`, `BmpInfo`

### GIF:
`GifColorMap`, `GifImageDesc`, `GifInfo`, `GifInfoInitOptions`

### ICO:
`IcoBmpInfo`, `IcoInfo`, `IcoInfoImage`, `IcoType`

### JPEG:
`JpegChroma`, `HuffmanNode`, `HuffmanParent`, `HuffmanValue`, `JpegAdobe`, `JpegComponent`, `JpegComponentData`, `JpegData`, `JpegFrame`, `JpegHuffman`, `JpegInfo`, `JpegJfif`, `JpegMarker`, `JpegQuantize`, `JpegScan`

→ [[JPEG Internals|JPEG-Internals]]

### PNG:
`PngBlendMode`, `PngCicpData`, `PngColorType`, `PngDisposeMode`, `PngFilterType`, `PngFrame`, `PngInfo`, `PngPhysicalPixelDimensions`

→ [[PNG Internals|PNG-Internals]]

### PNM:
`PnmFormat`, `PnmInfo`

### PSD:
`PsdBlendMode`, `PsdBlendingRanges`, `PsdChannel`, `PsdColorMode`, `PsdFlag`, `PsdImage`, `PsdImageResource`, `PsdLayer`, `PsdMask`, `PsdBevelEffect`, `PsdDropShadowEffect`, `PsdEffect`, `PsdInnerGlowEffect`, `PsdInnerShadowEffect`, `PsdOuterGlowEffect`, `PsdSolidFillEffect`, `PsdLayerData`, `PsdLayerAdditionalData`, `PsdLayerDataFactory`, `PsdLayerSectionDivider`

→ [[PSD Format Internals|PSD-Format]]

### PVR:
`PvrAppleInfo`, `PvrBitUtility`, `PvrColorBoundingBox`, `PvrColorRgb`, `PvrColorRgbCore`, `PvrColorRgba`, `PvrFormat`, `PvrPacket`, `Pvr2Info`, `Pvr3Info`

### TGA:
`TgaImageType`, `TgaImageTypeLength`, `TgaInfo`, `TgaInfoInitOptions`

### TIFF:
`TiffBitReader`, `TiffCompression`, `TiffEntry`, `TiffFaxDecoder`, `TiffFormat`, `TiffImageType`, `TiffImage`, `TiffInfo`, `LzwDecoder`, `TiffPhotometricType`

→ [[TIFF Internals|TIFF-Internals]]

### WebP:
`VP8`, `VP8L`, `VP8BandProbas`, `VP8BitReader`, `VP8FInfo`, `VP8Filter`, `VP8FilterHeader`, `VP8FrameHeader`, `VP8LBitReader`, `VP8LColorCache`, `VP8LImageTransformType`, `VP8LInternal`, `VP8LMultipliers`, `VP8LTransform`, `VP8MB`, `VP8MBData`, `VP8PictureHeader`, `VP8Proba`, `VP8QuantMatrix`, `VP8Random`, `VP8SegmentHeader`, `VP8TopSamples`, `WebPAlpha`, `WebPBitWriter`, `WebPClSymbol`, `WebPFilters`, `WebPFormat`, `WebPFrame`, `HuffmanCode`, `HuffmanCode32`, `HuffmanCodeList`, `HuffmanTables`, `HuffmanTablesSegment`, `HuffmanTreeGroup`, `WebPInfo`, `WebPInfoInternal`

→ [[WebP Internals|WebP-Internals]]

---

## Common Utilities

| Name | Type | Description |
|------|------|-------------|
| `Point` | Class | 2D point |
| `Rectangle` | Class | Axis-aligned rectangle |
| `Line` | Class | Line segment |
| `Rational` | Class | Rational number |
| `Float16` | Class | 16-bit float conversion |
| `InputBuffer<T>` | Class | Binary input reader |
| `OutputBuffer` | Class | Binary output writer |
| `Crc32` | Abstract class | CRC32 checksum |
| `ArrayUtils` | Abstract class | Array copy/fill/generate utilities |
| `BitUtils` | Abstract class | Bit/int/float conversion |
| `MathUtils` | Abstract class | Clamp, lerp, fractal, etc. |
| `MapUtils` | Abstract class | Map helper |
| `RandomUtils` | Abstract class | Random number generation |
| `StringUtils` | Abstract class | UTF-8 encoding |
| `Interpolation` | Enum | nearest, linear, cubic, average |
| `TypedArray` | Type | Union of all TypedArray types |
| `BufferEncoding` | Type | Buffer encoding string literals |
| `CompressionLevel` | Type | PNG compression level (-1 to 9) |

→ [[Common Utilities|Common-Utilities]]

---

## Error Types

| Name | Description |
|------|-------------|
| `LibError` | Base error class for the library, extends `Error` |

---

## Quantizer Types

| Name | Type | Description |
|------|------|-------------|
| `OctreeQuantizer` | Class | Octree color quantization |
| `NeuralQuantizer` | Class | Neural network quantization (NeuQuant) |
| `BinaryQuantizer` | Class | Bilevel quantization |
| `QuantizerType` | Enum | octree, neural, binary |

→ [[Quantizers|Quantizers]]

---

## Packer (Internal Deflate/Inflate)

| Name | Description |
|------|-------------|
| `deflate(data, opt?)` | Deflate compression |
| `inflate(data)` | Inflate decompression |
| `deflateRaw(...)` | Raw deflate (no zlib header) |
| `inflate(...)` | Raw inflate |
| `readUshort` / `writeUshort` | Binary I/O |
| `readUint` / `writeUint` | Binary I/O |
| `readUTF8` / `writeUTF8` / `sizeUTF8` | UTF-8 string I/O |

→ [[Packer (Deflate/Inflate)|Packer]]

---

[[Home]] | [[Getting Started|Getting-Started]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[Core Classes|Core-Classes]]
