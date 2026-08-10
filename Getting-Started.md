# Getting Started

## Installation

```bash
npm install image-in-browser
```

No native compilation, no WASM, no post-install scripts.

```json
{
  "dependencies": {
    "image-in-browser": "^3.6.0"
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
const png = encodePng({ image: img, level: 9 }); // max compression
```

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

All filters operate in-place on a `MemoryImage` and return the same image for chaining.

```typescript
import { Filter } from 'image-in-browser';

Filter.grayscale({ image });
Filter.gaussianBlur({ image, radius: 5 });
Filter.invert({ image });
Filter.sepia({ image, amount: 0.8 });
```

### Common Filter Parameters

| Filter | Key Parameter | Type | Description |
|--------|---------------|------|-------------|
| `grayscale` | `image` | `MemoryImage` | Image to convert (no other options) |
| `gaussianBlur` | `radius` | `number` | Blur radius in pixels — larger = more blur |
| `invert` | `image` | `MemoryImage` | Inverts all color channels |
| `sepia` | `amount` | `number` | Effect strength 0.0-1.0 (default: 1.0) |
| `adjustColor` | `brightness`, `contrast`, `saturation` | `number` | Adjustments around 1.0 (1.0 = no change) |
| `noise` | `sigma`, `type` | `number`, `NoiseType` | Noise strength and distribution |
| `pixelate` | `size` | `number` | Pixel block size in pixels |
| `vignette` | `start`, `end`, `amount` | `number` | Vignette radius and strength |
| `dropShadow` | `hShadow`, `vShadow`, `blur` | `number` | Shadow offset and blur |

All filters accept optional `mask` and `maskChannel` for selective application. See [[Filters|Filters]] for the full 35+ filter API.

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
| Resize | `Transform.copyResize()` | `width`, `height`, `interpolation`, `maintainAspect` | Returns new image |
| Crop | `Transform.copyCrop()` | `rect`, `radius?` | Returns new image |
| Rotate | `Transform.copyRotate()` | `angle` (degrees), `interpolation` | Returns new image |
| Circle crop | `Transform.copyCropCircle()` | `radius?`, `center?` | Returns new image |
| Trim | `Transform.trim()` | `mode?`, `sides?` | Trims transparent/solid edges |
| Expand canvas | `Transform.copyExpandCanvas()` | `newWidth?`, `newHeight?`, `padding?`, `position?` | Returns new image |

See [[Transform|Transform]] for the full API.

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
| Rectangle outline | `drawRect()` | `rect: Rectangle` | `thickness`, `radius` (rounded corners), `antialias` |
| Polygon outline | `drawPolygon()` | `vertices: Point[]` | `antialias` |
| Fill | `fill()` | (entire image) | None |
| Fill circle | `fillCircle()` | `center`, `radius` | `antialias` |
| Fill rectangle | `fillRect()` | `rect` | `radius`, `antialias` |
| Fill polygon | `fillPolygon()` | `vertices` | None |
| Flood fill | `fillFlood()` | `pos: Point` | `threshold`, `compareAlpha` |
| Composite | `compositeImage()` | `composite: MemoryImage`, `pos: Point` | None |

All drawing methods accept optional `blend` ([[Enums Reference|Enums-Reference#BlendMode]]), `mask`, and `maskChannel` parameters for advanced compositing. See [[Drawing|Drawing]] for the full API.

## Next Steps

- [[Architecture & Concepts|Architecture-and-Concepts]] -- Understand the design
- [[MemoryImage|MemoryImage]] -- Learn the central image class
- [[Examples & Cookbook|Examples-and-Cookbook]] -- Production-ready recipes

---

[[Home]] | [[Architecture & Concepts|Architecture-and-Concepts]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
