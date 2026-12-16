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
| `IccProfile` | ICC color profile (`name`, `compression`, `data`) |

→ [[MemoryImage|MemoryImage]], [[Pixel|Pixel]], [[Palette|Palette]], [[Color|Color]], [[Quantizers|Quantizers]], [[ICC Profiles|ICC-Profiles]]

---

## Color Types (12 format classes + RGB/RGBA helpers)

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
| `Filter` | Abstract class with 40+ static filter methods |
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

Option interfaces: `AdjustColorOptions`, `BillboardOptions`, `BleachBypassOptions`, `BulgeDistortionOptions`, `BumpToNormalOptions`, `ChromaticAberrationOptions`, `ColorHalftone`, `ColorOffsetOptions`, `ContrastOptions`, `ConvolutionOptions`, `CopyImageChannelsOptions`, `DitherImageBayerOptions`, `DitherImageOptions`, `DotScreenOptions`, `DropShadowOptions`, `EdgeGlowOptions`, `EmbossOptions`, `GammaOptions`, `GaussianBlurOptions`, `GrayscaleOptions`, `HdrToLdrOptions`, `HexagonPixelateOptions`, `HistogramEqualizationOptions`, `HistogramStretchOptions`, `InvertOptions`, `LuminanceThresholdOptions`, `MonochromeOptions`, `NoiseOptions`, `NormalizeOptions`, `PixelateOptions`, `QuantizeOptions`, `ReinhardToneMapOptions`, `RemapColorsOptions`, `ScaleRgbaOptions`, `SeparableConvolutionOptions`, `SepiaOptions`, `SketchOptions`, `SmoothOptions`, `SobelOptions`, `SolarizeOptions`, `StretchDistortionOptions`, `VignetteOptions`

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
| `AlphaBlockSums` | Alpha-weighted block sums for downscaling (internal helper) |
| `CubicRows` | Reusable cubic-filter row buffers (internal helper) |
| `OrientedSource` | Oriented width/height helper used by resize fast paths |

→ [[Transform|Transform]], [[Linear Light|Linear-Light]]

---

## Decoders & Encoders

### Decoders (implement `Decoder` interface):
`BmpDecoder`, `GifDecoder`, `IcoDecoder`, `JpegDecoder`, `PngDecoder`, `PnmDecoder`, `PsdDecoder`, `PvrDecoder`, `TgaDecoder`, `TiffDecoder`, `WebPDecoder`, `DibDecoder`

### Encoders (implement `Encoder` interface):
`BmpEncoder`, `GifEncoder`, `IcoEncoder`, `CurEncoder`, `JpegEncoder`, `PngEncoder`, `PvrEncoder`, `TgaEncoder`, `TiffEncoder`, `WebPEncoder`, `WinEncoder`

`WinEncoder` is the exported abstract base class of `IcoEncoder` and `CurEncoder`.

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
`JpegChroma`, `HuffmanNode`, `HuffmanParent`, `HuffmanTable`, `HuffmanValue`, `JpegAdobe`, `JpegColorMode`, `JpegComponent`, `JpegComponentData`, `JpegData`, `JpegFrame`, `JpegHuffman`, `JpegIccProfileReader`, `JpegImageWriter`, `JpegInfo`, `JpegJfif`, `JpegMarker`, `JpegQuantize`, `JpegScan`, `RestartDecode`, `getJpegColorMode`

→ [[JPEG Internals|JPEG-Internals]]

### PNG:
`PngBlendMode`, `PngCicpData`, `PngColorType`, `PngDisposeMode`, `PngFilterType`, `PngFrame`, `PngInfo`, `PngPhysicalPixelDimensions`, `InvalidPngData`

→ [[PNG Internals|PNG-Internals]]

### PNM:
`PnmFormat`, `PnmInfo`

### PSD:
`PsdBlendMode`, `PsdBlendingRanges`, `PsdChannel`, `PsdColorMode`, `PsdFlag`, `PsdImage`, `PsdImageResource`, `PsdLayer`, `PsdMask`, `PsdBevelEffect`, `PsdDropShadowEffect`, `PsdEffect`, `PsdInnerGlowEffect`, `PsdInnerShadowEffect`, `PsdOuterGlowEffect`, `PsdSolidFillEffect`, `PsdLayerData`, `PsdLayerAdditionalData`, `PsdLayerDataFactory`, `PsdLayerSectionDivider`

→ [[PSD Format Internals|PSD-Format]]

### PVR:
`PvrAppleInfo`, `PvrBitUtility`, `PvrColor`, `PvrColorBoundingBox`, `PvrColorRgb`, `PvrColorRgbCore`, `PvrColorRgba`, `PvrFormat`, `PvrPacket`, `Pvr2Info`, `Pvr3Info`

### TGA:
`TgaImageType`, `TgaImageTypeLength`, `TgaInfo`, `TgaInfoInitOptions`

### TIFF:
`TiffBitReader`, `TiffCompression`, `TiffEntry`, `TiffFaxDecoder`, `TiffFormat`, `TiffImageType`, `TiffImage`, `TiffInfo`, `LzwDecoder`, `TiffPhotometricType`

→ [[TIFF Internals|TIFF-Internals]]

### WebP:
`VP8`, `VP8L`, `VP8BandProbas`, `VP8BitReader`, `VP8BoolEncoder`, `VP8Config`, `VP8ConfigOptions`, `VP8Decimate`, `VP8EncProba`, `VP8Encoder`, `VP8EncIterator`, `VP8FInfo`, `VP8Filter`, `VP8FilterHeader`, `VP8FrameHeader`, `VP8Lossy`, `VP8Matrix`, `VP8MB`, `VP8MBData`, `VP8ModeScore`, `VP8PictureHeader`, `VP8Proba`, `VP8QuantMatrix`, `VP8Quantizers`, `VP8Random`, `VP8Residual`, `VP8SegmentInfo`, `VP8SegmentHeader`, `VP8EncState`, `VP8TokenBuffer`, `VP8TopSamples`, `VP8Yuv`, `VP8LAnalysis`, `VP8LAnalysisOptions`, `VP8LBackwardRefs`, `VP8LBitReader`, `VP8LBitWriter`, `VP8LClustering`, `VP8LColorCache`, `VP8LColorMultipliers`, `VP8LCostModel`, `VP8LCover`, `VP8LEncoder`, `VP8LHistogram`, `VP8LHuffmanCodes`, `VP8LImageTransformType`, `VP8LInternal`, `VP8LMatches`, `VP8LMetaHuffman`, `VP8LMultipliers`, `VP8LTransform`, `MBAnalyzer`, `WebPAlpha`, `WebPBitWriter`, `WebPChunk`, `WebPClSymbol`, `WebPFilters`, `WebPFormat`, `WebPFrame`, `HuffmanCode`, `HuffmanCode32`, `HuffmanCodeList`, `HuffmanTables`, `HuffmanTablesSegment`, `HuffmanTreeGroup`, `WebPInfo`, `WebPInfoInternal`

Functions and constants: `encodeVP8`, `importYuv`, `computeMatches`, `optimalCover`, `maxDimension`, `maxCost`, `writeHuffmanCode`, `colorCacheKey`, `mul32`, `absBranchless`, `min2`, `nonZero`, `sar`, `signOf`, `matchLengthBits`, `maxMatchDistance`, `maxMatchLength`, `webPTag`, `vp8xFlags`, `vp8xChunkData`, `animChunkData`, `anmfChunkData`, `buildRiff`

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
| `MathUtils` | Abstract class | Clamp, mix, smoothStep, vector math, etc. |
| `MapUtils` | Abstract class | Map helper |
| `RandomUtils` | Abstract class | Random number generation |
| `StringUtils` | Abstract class | String/byte code-point conversion |
| `ImageUtils` | Abstract class | `circleTest`, `clipLine` geometry helpers |
| `inflate` | Function | Bounded zlib decompression |
| `deflateZlib` / `inflateZlib` | Function | Zlib deflate/inflate (exported aliases of the Packer functions) |
| `getRowStride` | Function | Bytes per row for a width/channel count/format |
| `convertFormatValue` | Function | Convert a channel value between pixel formats |
| `Interpolation` | Enum | nearest, linear, cubic, average |
| `TypedArray` | Type | Union of all TypedArray types |
| `BufferEncoding` | Type | Buffer encoding string literals |
| `CompressionLevel` | Type | PNG compression level (0-9; `-1` is in the type but not handled by the deflate implementation) |

→ [[Common Utilities|Common-Utilities]]

---

## Decoding Limits

| Name | Type | Description |
|------|------|-------------|
| `defaultMaxPixels` | `let` | Shared default pixel limit, `1 << 28` (16384 x 16384) |
| `setDefaultMaxPixels(value)` | Function | Changes the shared default; `<= 0` disables the limit |
| `PixelBudget` | Class | Counts pixels across animation frames and throws `LibError` past the limit |

Most decoders also accept `maxPixels` as their first constructor argument; the
GIF and WebP decoders expose a mutable `maxPixels` property instead.

→ [[Decoding Limits & Errors|Decoding-Limits]]

---

## Error Types

| Name | Description |
|------|-------------|
| `LibError` | Base error class for the library, extends `Error` |
| `InvalidPngData` | Internal error thrown by the PNG decoder for truncated rows or unknown filters |
| `RestartDecode` | Internal control-flow error thrown when a band-streamed JPEG scan cannot continue in banded mode; caught by `JpegData.decodeImage` to fall back to full decoding |

---

## Quantizer Types

| Name | Type | Description |
|------|------|-------------|
| `OctreeQuantizer` | Class | Octree color quantization |
| `NeuralQuantizer` | Class | Neural network quantization (NeuQuant) |
| `BinaryQuantizer` | Class | Bilevel quantization |
| `OctreeNode` | Class | Node in the octree (exported helper) |
| `HeapNode` | Class | Min-heap used by the octree quantizer (exported helper) |
| `QuantizerType` | Enum | octree, neural, binary |

→ [[Quantizers|Quantizers]]

---

## Packer (Deflate/Inflate)

`deflateZlib` and `inflateZlib` are public aliases of the Packer functions; the
rest of the Packer module (raw deflate, binary I/O) is internal.

| Name | Description |
|------|-------------|
| `deflateZlib(data, opt?)` | Zlib-wrapped deflate compression |
| `inflateZlib(data, out?)` | Zlib-wrapped inflate decompression |
| `inflate(data, maxLength)` | Bounded zlib inflate from `common/inflate` |
| `deflateRaw` / `inflateRaw` | Raw deflate (internal, not exported) |
| `readUshort` / `writeUshort` / `readUint` / `writeUint` | Binary I/O (internal) |
| `readUTF8` / `writeUTF8` / `sizeUTF8` | UTF-8 string I/O (internal) |

→ [[Packer (Deflate/Inflate)|Packer]]

## Related Pages

- [[Decoding Limits & Errors|Decoding-Limits]] -- `maxPixels`, `PixelBudget`, scaled JPEG and the error contract.
- [[ICC Profiles|ICC-Profiles]] -- `IccProfile` and per-format profile storage.
- [[Linear Light|Linear-Light]] -- `linearBlend`, sRGB averaging and alpha-weighted sampling.
- [[Types & Interfaces|Types-and-Interfaces]] -- Every exported interface and option type.

---

[[Home]] | [[Getting Started|Getting-Started]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[Core Classes|Core-Classes]]
