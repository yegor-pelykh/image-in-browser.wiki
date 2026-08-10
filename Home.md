# image-in-browser v3.6.0

**image-in-browser** is a zero-dependency, pure TypeScript image processing library for the browser and client-side JavaScript runtimes. It provides encoding, decoding, transformation, filtering, and drawing capabilities for 11 image formats -- no native addons, no WASM, no server-side Node.js required.

---

## Table of Contents

- **[[Getting Started|Getting-Started]]** -- Installation, prerequisites, and your first decode
- **[[Architecture & Concepts|Architecture-and-Concepts]]** -- High-level design, pixel formats, color spaces
- **[[API Overview|API-Overview]]** -- Categorized index of all public exports
- **[[Core Classes|Core-Classes]]** -- `MemoryImage`, `Pixel`, `Palette`, `Color`, `Quantizer`
- **[[MemoryImage|MemoryImage]]** -- The central image class
- **[[Pixel|Pixel]]** -- Pixel interface and implementations
- **[[Palette|Palette]]** -- Indexed color palettes
- **[[Color|Color]]** -- Color types and utilities
- **[[Drawing|Drawing]]** -- 2D primitives: lines, circles, rects, polygons, fills, compositing
- **[[Filters|Filters]]** -- 35+ image filters (blur, sharpen, invert, sepia, pixelate, ...)
- **[[Transform|Transform]]** -- Crop, resize, rotate, flip, trim, expand canvas
- **[[Decoders & Encoders|Decoders-and-Encoders]]** -- Format-specific decoders and encoders
- **[[Image Formats|Image-Formats]]** -- Supported format list and capabilities
- **[[EXIF Metadata|EXIF]]** -- Reading, writing, and injecting EXIF data
- **[[PSD Format Internals|PSD-Format]]** -- PSD metadata classes and layer effects
- **[[WebP Internals|WebP-Internals]]** -- VP8/VP8L decoding internals
- **[[JPEG Internals|JPEG-Internals]]** -- JPEG structure, huffman, quantization
- **[[PNG Internals|PNG-Internals]]** -- PNG frames, filters, CICP data
- **[[TIFF Internals|TIFF-Internals]]** -- TIFF entries, compression, fax decoding
- **[[Common Utilities|Common-Utilities]]** -- Points, rectangles, buffers, CRC32, math
- **[[Types & Interfaces|Types-and-Interfaces]]** -- Complete interface reference
- **[[Enums Reference|Enums-Reference]]** -- All enums and their values
- **[[Examples & Cookbook|Examples-and-Cookbook]]** -- Real-world code snippets and recipes
- **[[Top-Level Functions|Top-Level-Functions]]** -- Convenience `decode*` / `encode*` / `find*` functions
- **[[Quantizers|Quantizers]]** -- Octree, neural, and binary color quantization
- **[[Packer (Deflate/Inflate)|Packer]]** -- Internal deflate/inflate and binary I/O

---

## Supported Image Formats

| Format | Decode | Encode | Animation | Alpha |
|--------|--------|--------|-----------|-------|
| JPEG   | Yes | Yes | No | No |
| PNG    | Yes | Yes | Yes (APNG) | Yes |
| GIF    | Yes | Yes | Yes | Yes (binary) |
| WebP   | Yes | Yes (lossless) | Yes | Yes |
| TIFF   | Yes | Yes | Yes | Yes |
| BMP    | Yes | Yes | No | Yes (32-bit) |
| ICO    | Yes | Yes | No | Yes |
| TGA    | Yes | Yes | No | Yes |
| PNM    | Yes | No | No | No |
| PSD    | Yes | No | No | Yes |
| PVR    | Yes | Yes | No | Yes |

---

## Key Features

- **Zero dependencies** -- Fully self-contained TypeScript
- **11 image formats** -- Full encode/decode pipeline
- **12 pixel formats** -- uint1 through float64, HDR and LDR
- **35+ image filters** -- Blur, sharpen, dither, color adjustments, artistic effects
- **2D drawing primitives** -- Lines, circles, rects, polygons, flood fill, compositing (15 blend modes)
- **Geometric transforms** -- Crop, resize, rotate, flip, trim, expand canvas
- **EXIF metadata** -- Full read/write/inject support
- **Color quantization** -- Octree, neural net, and binary quantizers
- **Hand-rolled codecs** -- No native bins, fully debuggable

---

## Quick Example

```typescript
import { decodePng, encodeJpg, Filter, JpegChroma } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
Filter.grayscale({ image });
const jpgBytes = encodeJpg({ image, quality: 85, chroma: JpegChroma.yuv420 });
```

---

[[Getting Started|Getting-Started]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
