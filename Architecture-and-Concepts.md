# Architecture & Concepts

## Overview

**image-in-browser** follows a layered architecture:

```
┌─────────────────────────────────────────────┐
│  Top-Level Convenience Functions            │
│  (decodeImage, encodeJpg, grayscale, ...)   │
├─────────────────────────────────────────────┤
│  Decoders / Encoders    │  Draw / Filter /  │
│  (per-format I/O)       │  Transform        │
├─────────────────────────────────────────────┤
│           MemoryImage                       │
│  (unified in-memory image representation)   │
├─────────────────────────────────────────────┤
│  Pixel / Color / Palette / MemoryImageData  │
│  (12 pixel formats, indexed color support)  │
├─────────────────────────────────────────────┤
│  Common Utilities (InputBuffer, Point, ...) │
├─────────────────────────────────────────────┤
│  Packer (deflate/inflate, binary I/O)       │
└─────────────────────────────────────────────┘
```

## Core Concept: Format-Agnostic Images

The central design principle is **format independence**. Once an image is decoded from any format (JPEG, PNG, GIF, etc.), it becomes a `MemoryImage` -- a unified representation. All operations (filters, transforms, drawing) work on `MemoryImage` without any format-specific knowledge. The encoder then translates `MemoryImage` back into format bytes.

```typescript
import { decodeJpg, Filter, Transform, Interpolation, encodePng } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
if (!image) throw new Error('Decode failed');
Filter.grayscale({ image });
const thumb = Transform.copyResize({ image, width: 200, interpolation: Interpolation.cubic });
const pngBytes = encodePng({ image: thumb, level: 9 });
```

## Pixel Formats

The library supports **12 pixel formats** organized into three families:

| Family | Formats | Bits/Channel | HDR |
|--------|---------|--------------|-----|
| Unsigned integer | `uint1`, `uint2`, `uint4`, `uint8`, `uint16`, `uint32` | 1-32 | uint16+ |
| Signed integer | `int8`, `int16`, `int32` | 8-32 | All |
| Floating point | `float16`, `float32`, `float64` | 16-64 | All |

LDR (Low Dynamic Range) formats: `uint1`-`uint8`
HDR (High Dynamic Range) formats: `uint16`+, `int*`, `float*`

Each format has corresponding `Color*`, `Pixel*`, `MemoryImageData*`, and optionally `Palette*` classes.

A `numChannels` of 2 means **grayscale + alpha**: channel 0 is luminance and channel 1 is alpha. 1, 3 and 4 channels mean grayscale, RGB and RGBA.

```typescript
import { MemoryImage, Format } from 'image-in-browser';

// Create images in different formats
const ldr = new MemoryImage({ width: 100, height: 100, format: Format.uint8 });
const hdr = new MemoryImage({ width: 100, height: 100, format: Format.float32 });

// Convert between formats
const asFloat = ldr.convert({ format: Format.float32 });  // uint8 → float32
const asUint8 = hdr.convert({ format: Format.uint8 });    // float32 → uint8

// Check format properties
console.log(ldr.isLdrFormat);  // true
console.log(hdr.isHdrFormat);  // true
console.log(ldr.maxChannelValue); // 255
console.log(hdr.maxChannelValue); // 1.0
```

## Image Data Model

```
MemoryImage
  ├── MemoryImageData (pixel buffer + metadata)
  │     ├── width, height, numChannels
  │     ├── format (uint8, float32, etc.)
  │     ├── palette (optional, for indexed color)
  │     └── buffer (raw ArrayBuffer)
  ├── frames[] (for animated images: GIF, APNG, WebP)
  ├── exifData: ExifData
  ├── iccProfile: IccProfile | undefined
  └── textData: Map<string,string> | undefined
```

`exifData` is always available (created lazily); use `hasExif` to test whether
metadata actually exists. EXIF is documented in [[EXIF Metadata|EXIF]], and ICC
color profiles in [[ICC Profiles|ICC-Profiles]].

## Color Model

All colors are stored as **multichannel values** (typically RGBA). The `Color` interface abstracts over all 12 pixel formats, providing:

- **Integer access**: `r`, `g`, `b`, `a` (in native range, e.g. 0-255 for uint8)
- **Normalized access**: `rNormalized`, `gNormalized`, `bNormalized`, `aNormalized` (0.0-1.0)
- **Channel access**: `getChannel(channel)`, `setChannel(channel, value)`
- **Conversion**: `convert({ format: Format.float32 })`

```typescript
import { ColorUint8, Format, Channel } from 'image-in-browser';

// Create a uint8 color (range 0-255)
const color = ColorUint8.rgba(128, 64, 32, 255);

// Normalized access (0.0-1.0)
console.log(color.rNormalized); // ~0.502

// Convert to float32 HDR
const floatColor = color.convert({ format: Format.float32 });
console.log(floatColor.r); // ~0.502

// Channel-based access
const alpha = color.getChannel(Channel.alpha);
color.setChannel(Channel.red, 255);
```

## Channel Models

The library supports various channel layouts via `ChannelOrder`:

| Order | Layout | Channels |
|-------|--------|----------|
| `rgba` | Red, Green, Blue, Alpha | 4 |
| `bgra` | Blue, Green, Red, Alpha | 4 |
| `abgr` | Alpha, Blue, Green, Red | 4 |
| `argb` | Alpha, Red, Green, Blue | 4 |
| `rgb` | Red, Green, Blue | 3 |
| `bgr` | Blue, Green, Red | 3 |
| `grayAlpha` | Gray, Alpha | 2 |
| `red` | Single channel | 1 |

```typescript
import { ChannelOrder, MemoryImage, Format } from 'image-in-browser';

// Create an image from raw BGRA bytes (e.g., from a BMP file)
const image = MemoryImage.fromBytes({
  width: 100, height: 100,
  bytes: bgraRawData,
  channelOrder: ChannelOrder.bgra,
  format: Format.uint8,
});

// Get bytes in RGBA order (e.g., for Canvas ImageData)
const rgba = image.getBytes({ order: ChannelOrder.rgba });
```

## Quantization

For formats with limited color palettes (like GIF with 256 colors), the library uses **quantizers** to reduce the color space:

- **OctreeQuantizer** -- Fast, good quality for most images
- **NeuralQuantizer** -- Better quality, slower (based on NeuQuant algorithm)
- **BinaryQuantizer** -- For bilevel (black/white) images

See [[Quantizers|Quantizers]] for each implementation's algorithm and trade-offs.

```typescript
import { OctreeQuantizer, encodeGif, DitherKernel } from 'image-in-browser';

const quantizer = new OctreeQuantizer(image, 256);
const palette = quantizer.palette; // 256-color palette

// Quantization happens automatically when encoding
const gifBytes = encodeGif({
  image,
  numColors: 256,
  samplingFactor: 10,
  dither: DitherKernel.floydSteinberg,
});
```

## Dithering

When reducing color depth, dithering can improve perceived quality:

| Kernel | Type | Speed |
|--------|------|-------|
| `floydSteinberg` | Error diffusion | Fast |
| `jarvisJudiceNinke` | Error diffusion | Medium |
| `stucki` | Error diffusion | Medium |
| `atkinson` | Error diffusion | Medium |
| `burkes` | Error diffusion | Medium |
| `bayer2x2`/`4x4`/`8x8` | Ordered dither | Very fast |

Error-diffusion kernels can be visited in raster, serpentine, zigzag or Hilbert
order (`DitherScanOrder`). The default order for `Filter.ditherImage` is
`zigzag`; pass `serpentine: true` to use serpentine instead. Ordered dithering
has a dedicated entry point, `Filter.ditherImageBayer`.

## Decoding Limits and Errors

Untrusted input is guarded in two ways:

- **Size limits.** Every decoder has a maximum pixel count (`maxPixels`). A file
  that declares more throws `LibError` before pixel buffers are allocated. The
  shared default is `defaultMaxPixels` (2^28, or 16384 x 16384); change it with
  `setDefaultMaxPixels`, or configure a per-decoder limit. Most decoders accept
  `maxPixels` as a constructor argument (`BmpDecoder` as its second argument);
  `GifDecoder` and `WebPDecoder` expose a mutable `maxPixels` property instead.
  Animated decodes count all frames against `PixelBudget`. A value `<= 0`
  disables the limit.
- **Error normalization.** Decoders wrap unexpected exceptions in `LibError`, so
  malformed data only ever throws a library error. Invalid or unsupported
  headers may return `undefined` depending on the decoder; corrupt or truncated
  PNG pixel data yields `undefined` from `PngDecoder.decode`, and the EXIF
  reader is bounded against looping IFD chains and oversized tag values.

JPEG additionally supports scaled decoding: `decodeJpg({ data, scale: 2 })` or
`new JpegDecoder(maxPixels, 2)` decodes at 1/2, 1/4 or 1/8 size while reading
the coefficients, which is much cheaper than decoding and then resizing.

See [[Decoding Limits & Errors|Decoding-Limits]] for the full error contract and
per-decoder configuration.

## Linear Light

Image filters and transforms normally average the stored sRGB values. Averaging
stored values darkens soft edges, because a blend of light and dark pixels is
not the light a physical mixture would give. Options that average colors take
`linearBlend: true` to convert the sRGB values to linear light, average there,
and convert back:

- Filters: `gaussianBlur`, `smooth`, `pixelate`, `bulgeDistortion`,
  `stretchDistortion`, `vignette`, `separableConvolution`.
- Transforms: `copyResize`, `resize`, `copyRotate`, `copyRectify`,
  `copyResizeCropSquare`.
- Drawing: line/circle/polygon/rect outlines, circle/polygon fills, `drawPixel`
  and `compositeImage` take `linearBlend`; the flat `fill`/`fillRect` operations
  have no blend mode and no such option.

The conversion is done on a float32 working copy, so it is slower and uses more
memory. `ColorUtils.srgbToLinear` and `ColorUtils.linearToSrgb` expose the same
transfer function directly.

Independently of `linearBlend`, bilinear/bicubic sampling and downscaling weight
their taps by alpha, so colors hidden under fully transparent pixels do not
bleed into visible edges.

See [[Linear Light|Linear-Light]] for the full list of options and trade-offs.

## Draw Blend Modes

Drawing operations that accept `blend` support 15 compositing blend modes (flat `fill`, `fillRect` and `fillFlood` do not accept `blend`):

`direct`, `alpha`, `lighten`, `screen`, `dodge`, `addition`, `darken`, `multiply`, `burn`, `overlay`, `softLight`, `hardLight`, `difference`, `subtract`, `divide`

## Related Pages

- [[Getting Started|Getting-Started]] -- Installation and the first decode/encode.
- [[Linear Light|Linear-Light]] -- Why sRGB averaging darkens edges and when to use `linearBlend`.
- [[Decoding Limits & Errors|Decoding-Limits]] -- Pixel budgets, scaled JPEG and error handling.
- [[Core Classes|Core-Classes]] -- The interfaces behind images, colors and pixels.

---

[[Home]] | [[Getting Started|Getting-Started]] | [[API Overview|API-Overview]] | [[Core Classes|Core-Classes]]
