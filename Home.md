# image-in-browser v3.9.1

**image-in-browser** is a zero-dependency, pure TypeScript image processing library for the browser and client-side JavaScript runtimes. It provides encoding, decoding, transformation, filtering, and drawing capabilities for 11 image formats (plus CUR cursor output) -- no native addons, no WASM, no server-side Node.js required.

---

## Table of Contents

- **[[Getting Started|Getting-Started]]** -- Installation, prerequisites, and your first decode
- **[[Architecture & Concepts|Architecture-and-Concepts]]** -- High-level design, pixel formats, color spaces
- **[[Linear Light|Linear-Light]]** -- `linearBlend`, sRGB averaging, alpha-weighted sampling
- **[[API Overview|API-Overview]]** -- Categorized index of all public exports
- **[[Core Classes|Core-Classes]]** -- `MemoryImage`, `Pixel`, `Palette`, `Color`, `Quantizer`
- **[[MemoryImage|MemoryImage]]** -- The central image class
- **[[Pixel|Pixel]]** -- Pixel interface and implementations
- **[[Palette|Palette]]** -- Indexed color palettes
- **[[Color|Color]]** -- Color types and utilities
- **[[Drawing|Drawing]]** -- 2D primitives: lines, circles, rects, polygons, fills, compositing
- **[[Filters|Filters]]** -- 40+ image filters (blur, invert, sepia, pixelate, ...; no dedicated sharpen filter — use `smooth` or `convolution`)
- **[[Transform|Transform]]** -- Crop, resize, rotate, flip, trim, expand canvas, rectify
- **[[Decoders & Encoders|Decoders-and-Encoders]]** -- Format-specific decoders and encoders
- **[[Decoding Limits & Errors|Decoding-Limits]]** -- `maxPixels`, `PixelBudget`, scaled JPEG, error contract
- **[[Image Formats|Image-Formats]]** -- Supported format list and capabilities
- **[[EXIF Metadata|EXIF]]** -- Reading, writing, and injecting EXIF data
- **[[ICC Profiles|ICC-Profiles]]** -- Color profiles for JPEG, PNG and WebP
- **[[PSD Format Internals|PSD-Format]]** -- PSD metadata classes and layer effects
- **[[WebP Internals|WebP-Internals]]** -- VP8/VP8L decoding and encoding internals
- **[[JPEG Internals|JPEG-Internals]]** -- JPEG markers, color modes, frames, Huffman, ICC, scaled decoding, chroma upsampling
- **[[PNG Internals|PNG-Internals]]** -- PNG frames, filters, CICP data, decoder limits
- **[[TIFF Internals|TIFF-Internals]]** -- TIFF entries, compression, JPEGTables and planar JPEG, fax decoding
- **[[Common Utilities|Common-Utilities]]** -- Points, rectangles, buffers, CRC32, zlib, math
- **[[Types & Interfaces|Types-and-Interfaces]]** -- Complete interface reference
- **[[Enums Reference|Enums-Reference]]** -- All enums and their values
- **[[Examples & Cookbook|Examples-and-Cookbook]]** -- Real-world code snippets and recipes
- **[[Top-Level Functions|Top-Level-Functions]]** -- Convenience `decode*` / `encode*` / `find*` functions
- **[[Quantizers|Quantizers]]** -- Octree, neural, and binary color quantization
- **[[Packer (Deflate/Inflate)|Packer]]** -- Deflate/inflate and binary I/O (mostly internal)

---

## Supported Image Formats

| Format | Decode | Encode | Animation | Alpha |
|--------|--------|--------|-----------|-------|
| JPEG   | Yes | Yes | No | Yes (decode only) |
| PNG    | Yes | Yes | Yes (APNG) | Yes |
| GIF    | Yes | Yes | Yes | Yes (binary) |
| WebP   | Yes | Yes (lossless + lossy) | Yes | Yes |
| TIFF   | Yes | Yes | Multi-page (decode + encode) | Yes |
| BMP    | Yes | Yes | No | Yes (32-bit) |
| ICO    | Yes | Yes | No | Yes |
| CUR    | No | Yes (hot spots) | No | Yes |
| TGA    | Yes | Yes | No | Yes |
| PNM    | Yes | No | No | No |
| PSD    | Yes | No | No | Yes |
| PVR    | Yes | Yes | No | Yes |

CUR is an ICO-family container: it is written by `CurEncoder` and cannot be decoded (see [[Image Formats|Image-Formats]]).

---

## Key Features

- **Zero dependencies** -- Fully self-contained TypeScript
- **11 image formats** -- Full encode/decode pipeline, plus CUR cursor output
- **12 pixel formats** -- uint1 through float64, HDR and LDR
- **40+ image filters** -- Blur, smoothing/sharpening via `smooth` or `convolution`, dither, color adjustments, artistic effects
- **15 geometric transforms** -- Crop, resize, rotate, flip, trim, expand canvas, rectify
- **2D drawing primitives** -- Lines, circles, rects, polygons, flood fill, compositing (15 blend modes)
- **Linear-light blending** -- Optional `linearBlend` averaging/blending in physical light instead of sRGB
- **Multi-page TIFF** -- Decode pages, JPEGTables/planar JPEG compression, and encode every frame as a page
- **JPEG color modes** -- Grayscale, grayscale+alpha, YCbCr, RGB, RGBA, CMYK, and Adobe YCCK decoding
- **EXIF metadata** -- Full read/write/inject support
- **Color quantization** -- Octree, neural net, and binary quantizers
- **Decode guards** -- `maxPixels` limits, scaled JPEG decoding, and `LibError` on malformed data
- **Hand-rolled codecs** -- No native bins, fully debuggable

---

## Quick Example

```typescript
import { decodePng, encodeJpg, Filter, JpegChroma } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
if (!image) throw new Error('Decode failed');
Filter.grayscale({ image });
const jpgBytes = encodeJpg({ image, quality: 85, chroma: JpegChroma.yuv420 });
```

---

[[Getting Started|Getting-Started]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
