# Getting Started

## Installation

```bash
npm install image-in-browser
```

No native compilation, no WASM, no post-install scripts.

```json
{
  "dependencies": {
    "image-in-browser": "^3.9.1"
  }
}
```

## Requirements

- **ES6+** JavaScript runtime (modern browsers, Node.js 14+, Deno, Bun)
- **TypeScript 5.x** for type definitions (bundled `.d.ts` files included)

ES module only (`"type": "module"` in package.json). Import with ESM syntax:

```typescript
import { decodePng, encodeJpg, MemoryImage } from 'image-in-browser';
```

## Your First Decode

```typescript
import { decodeImageByMimeType } from 'image-in-browser';

// You have raw image bytes (e.g., from fetch or FileReader)
const response = await fetch('/photo.png');
const buffer = await response.arrayBuffer();
const data = new Uint8Array(buffer);

// Decode to a MemoryImage
const image = decodeImageByMimeType({
  data,
  mimeType: 'image/png',
});

if (image) {
  console.log(`Decoded ${image.width}x${image.height} image`);
  console.log(`Format: ${image.format}, channels: ${image.numChannels}`);
}
```

## Auto-Detect Format

If you don't know the image type, use `decodeImage`:

```typescript
import { decodeImage } from 'image-in-browser';

const image = decodeImage({ data: fileBytes });
// Automatically detects JPEG, PNG, GIF, WebP, TIFF, BMP, ICO, TGA, PNM, PSD, PVR
```

> [!WARNING]
> `decodeImage` tests the data against all known decoders sequentially. For production, use `decodeImageByMimeType` or the format-specific functions (`decodePng`, `decodeJpg`, etc.) for better performance.

## Your First Encode

```typescript
import { encodeImageByMimeType } from 'image-in-browser';

const encoded = encodeImageByMimeType({
  image: myImage,
  mimeType: 'image/jpeg',
});

if (encoded) {
  // Use the bytes: upload, save to file, create a Blob, etc.
  const blob = new Blob([encoded], { type: 'image/jpeg' });
  const url = URL.createObjectURL(blob);
}
```

## Format-Specific Encode/Decode

```typescript
import { decodeJpg, decodePng, encodeJpg, encodePng } from 'image-in-browser';

const img = decodeJpg({ data: jpgBytes });
if (!img) throw new Error('Decode failed');
const png = encodePng({ image: img, level: 9 }); // max compression
```

### Scaled JPEG decode and size limits

JPEG can be decoded at 1/2, 1/4 or 1/8 scale without decoding the full image first. The result is the image size divided by `scale`, rounded up.

```typescript
import { decodeJpg } from 'image-in-browser';

const thumbnail = decodeJpg({ data: jpgBytes, scale: 8 });

// Refuse images above this many pixels instead of allocating them
const limited = decodeJpg({ data: jpgBytes, maxPixels: 40_000_000 });
```

Every decoder has a pixel budget. Images that declare more than `defaultMaxPixels`
(2^28, i.e. 16384 x 16384) pixels throw a `LibError` before pixel data is
allocated. Change the global default with `setDefaultMaxPixels`, or override the
limit per decoder. Most decoders accept `maxPixels` in the constructor
(`BmpDecoder` as its second argument); `GifDecoder` and `WebPDecoder` expose a
mutable `maxPixels` property instead. A value `<= 0` disables the limit.

```typescript
import { setDefaultMaxPixels, PngDecoder } from 'image-in-browser';

setDefaultMaxPixels(1 << 26);            // global default
const decoder = new PngDecoder(1 << 24); // this decoder only
```

> [!WARNING]
> Oversized or structurally malformed data throws `LibError`, but invalid or
> unrecognized headers may return `undefined` depending on the decoder.
> Corrupt/truncated PNG pixel data and inflation failures also return `undefined`
> from `PngDecoder.decode`. See [[Decoding Limits & Errors|Decoding-Limits]] for
> the full contract.

## WebP Encoding

WebP is encoded losslessly by default. Pass `lossless: false` to use lossy VP8 encoding; `quality`, `method` and `alphaQuality` only apply to the lossy path.

```typescript
import { encodeWebP } from 'image-in-browser';

const lossless = encodeWebP({ image });                       // exact, usually larger

const lossy = encodeWebP({
  image,
  lossless: false,   // required for the options below to matter
  quality: 75,       // 0-100, how much may be discarded
  method: 4,         // 0-6, encoding effort
});
```

> [!NOTE]
> `quality` at 75 is visually close to a JPEG at 75, but the scales are not
> identical. Compare output size and fidelity instead of copying JPEG settings.

## Working with Pixel Data

```typescript
import { decodeImage, Pixel } from 'image-in-browser';

const image = decodeImage({ data: bytes });
if (!image) return;

// Iterate over all pixels
for (const pixel of image) {
  // pixel.r, pixel.g, pixel.b, pixel.a are numbers
  const grayscale = (pixel.r + pixel.g + pixel.b) / 3;
  pixel.setRgb(grayscale, grayscale, grayscale);
}

// Access specific pixel
const pixel = image.getPixel(10, 10);
console.log(`Pixel at (10,10): R=${pixel.r} G=${pixel.g} B=${pixel.b} A=${pixel.a}`);
```

## Applying Filters

Most filters operate in-place on a `MemoryImage` and return the same image for chaining on non-palette inputs. The dither/quantize filters, `dropShadow`, `bumpToNormal`/`hdrToLdr`, histogram filters for palette/float/low-channel inputs, and filters applied to palette-indexed images may return a new image.

```typescript
import { Filter } from 'image-in-browser';

Filter.grayscale({ image });
Filter.gaussianBlur({ image, radius: 5 });
Filter.invert({ image });
Filter.sepia({ image, amount: 0.8 });

// Returns a new palette-indexed image
const indexed = Filter.quantize({ image, numberOfColors: 64 });
```

### Common Filter Parameters

| Filter | Key Parameter | Type | Description |
|--------|---------------|------|-------------|
| `grayscale` | `image` | `MemoryImage` | Converts to grayscale using luminance weights (`amount`, `maskChannel`, `mask` optional) |
| `gaussianBlur` | `radius` | `number` | Blur radius in pixels — larger = more blur |
| `invert` | `image` | `MemoryImage` | Inverts all color channels (`maskChannel`, `mask` optional) |
| `sepia` | `amount` | `number` | Effect strength 0.0-1.0 (default: 1.0) |
| `adjustColor` | `brightness`, `contrast`, `saturation` | `number` | Adjustments around 1.0 (1.0 = no change) |
| `noise` | `sigma`, `type` | `number`, `NoiseType` | Noise strength and distribution |
| `pixelate` | `size` | `number` | Pixel block size in pixels |
| `vignette` | `start`, `end`, `amount` | `number` | Vignette radius and strength |
| `dropShadow` | `hShadow`, `vShadow`, `blur` | `number` | Shadow offset and blur |

All filters accept optional `mask` and `maskChannel` for selective application (except the few whose options do not declare them; see [[Filters|Filters]] for the full 40+ filter API).

---

## Transforms

Geometric operations: crop, resize, rotate, flip, and trim.

```typescript
import { Transform, Filter } from 'image-in-browser';
import { FlipDirection, Interpolation, Rectangle } from 'image-in-browser';

const flipped = Transform.flip({ image, direction: FlipDirection.horizontal });
const resized = Transform.copyResize({ image, width: 800, height: 600, interpolation: Interpolation.cubic });
const cropped = Transform.copyCrop({ image, rect: new Rectangle(50, 50, 250, 200) });
```

| Transform | Function | Key Options | Notes |
|-----------|----------|-------------|-------|
| Flip | `Transform.flip()` | `direction` | In-place, returns same image |
| Flip copy | `Transform.copyFlip()` | `direction` | Returns new image |
| Resize | `Transform.copyResize()` | `width`, `height`, `interpolation`, `maintainAspect` | Returns new image |
| Crop | `Transform.copyCrop()` | `rect`, `radius?` | Returns new image |
| Rotate | `Transform.copyRotate()` | `angle` (degrees), `interpolation` | Returns new image |
| Circle crop | `Transform.copyCropCircle()` | `radius?`, `center?` | Returns new image |
| Trim | `Transform.trim()` | `mode?`, `sides?`, `fuzzy?`, `padding?` | Returns a new trimmed image; default mode is `topLeftColor` |
| Expand canvas | `Transform.copyExpandCanvas()` | `newWidth?`, `newHeight?`, `padding?`, `position?` | Returns new image |
| EXIF orientation | `Transform.bakeOrientation()` | (none) | Returns a new, physically oriented image |

Transform methods that interpolate accept `linearBlend: true` to interpolate in linear light instead of sRGB. See [[Transform|Transform]] and [[Linear Light|Linear-Light]].

---

## Drawing

2D primitives with 15 blend modes.

```typescript
import { Draw, Point, ColorRgba8, Rectangle, Line } from 'image-in-browser';

const color = new ColorRgba8(255, 0, 0, 255); // red, fully opaque

Draw.drawLine({ image, line: new Line(0, 0, 100, 100), color });
Draw.drawRect({ image, rect: Rectangle.fromXYWH(50, 50, 200, 100), color, thickness: 2 });
Draw.fillRect({ image, rect: new Rectangle(10, 10, 60, 60), color, radius: 8 });
Draw.drawCircle({ image, center: new Point(100, 100), radius: 50, color });
```

| Operation | Method | Geometry | Key Options |
|-----------|--------|----------|-------------|
| Line | `drawLine()` | `line: Line` | `thickness`, `antialias` |
| Circle outline | `drawCircle()` | `center: Point`, `radius` | `antialias` |
| Rectangle outline | `drawRect()` | `rect: Rectangle` | `thickness`, `radius` (rounded corners) |
| Polygon outline | `drawPolygon()` | `vertices: Point[]` | `antialias` |
| Fill | `fill()` | (entire image) | `mask`, `maskChannel` |
| Fill circle | `fillCircle()` | `center`, `radius` | `antialias` |
| Fill rectangle | `fillRect()` | `rect` | `radius`, `alphaBlend` |
| Fill polygon | `fillPolygon()` | `vertices` | `blend`, `linearBlend`, `mask`, `maskChannel` |
| Flood fill | `fillFlood()` | `start: Point` | `threshold`, `compareAlpha` |
| Composite | `compositeImage()` | `dst: MemoryImage`, `src: MemoryImage` | `dstX`, `dstY`, `blend`, `linearBlend` |

Most drawing methods accept optional `blend` ([[Enums Reference|Enums-Reference]]), `mask`, and `maskChannel` parameters for advanced compositing. Pass `linearBlend: true` to blend partly transparent pixels as linear light, which keeps soft edges from looking dark. The flat `fill`, `fillRect` and `fillFlood` operations have no `blend` or `linearBlend` option (`fill` accepts a mask, and `fillRect` has `alphaBlend` for radius 0). See [[Drawing|Drawing]] for the full API.

## Next Steps

- [[Architecture & Concepts|Architecture-and-Concepts]] -- Understand the design
- [[MemoryImage|MemoryImage]] -- Learn the central image class
- [[Examples & Cookbook|Examples-and-Cookbook]] -- Production-ready recipes

## Related Pages

- [[Architecture & Concepts|Architecture-and-Concepts]] -- Design and pixel-format model.
- [[Linear Light|Linear-Light]] -- Optional linear-light averaging and blending.
- [[Decoding Limits & Errors|Decoding-Limits]] -- Safe decoding of untrusted images.
- [[Examples & Cookbook|Examples-and-Cookbook]] -- End-to-end recipes.

---

[[Home]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
