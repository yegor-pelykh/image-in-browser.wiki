# Pixel

The `Pixel` interface extends `Color` and `Iterator<Pixel>`, enabling both color access and positional information when iterating over image data.

---

## Interface

```typescript
interface Pixel extends Color, Iterator<Pixel> {
  readonly image: MemoryImageData;
  readonly isValid: boolean;
  readonly width: number;
  readonly height: number;
  readonly x: number;
  readonly y: number;
  readonly xNormalized: number;
  readonly yNormalized: number;
  setPosition(x: number, y: number): void;
  setPositionNormalized(x: number, y: number): void;
  equals(other: Pixel | number[]): boolean;
}
```

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `image` | `MemoryImageData` | The image data this pixel belongs to |
| `isValid` | `boolean` | `true` for in-bounds pixels, except that the current implementation also returns `false` for the last row and column (it tests `< width - 1` / `< height - 1`) |
| `width` | `number` | Image width |
| `height` | `number` | Image height |
| `x` | `number` | Pixel x-coordinate (read-only; use `setPosition`) |
| `y` | `number` | Pixel y-coordinate (read-only; use `setPosition`) |
| `xNormalized` | `number` | x-coordinate normalized to 0.0-1.0 |
| `yNormalized` | `number` | y-coordinate normalized to 0.0-1.0 |

### Inherited from `Color`:

All color properties are available: `r`, `g`, `b`, `a`, `rNormalized`, `gNormalized`, `bNormalized`, `aNormalized`, `luminance`, `luminanceNormalized`, `index`, `format`, `length`, `maxChannelValue`, etc.

→ See [[Color|Color]] for the full `Color` interface.

---

## Methods

### `setPosition(x: number, y: number): void`

Sets the pixel position to absolute coordinates.

```typescript
pixel.setPosition(100, 50);
```

### `setPositionNormalized(x: number, y: number): void`

Sets the pixel position using normalized coordinates (0.0-1.0).

```typescript
pixel.setPositionNormalized(0.5, 0.25); // center-x, quarter-height
```

### `equals(other: Pixel | number[]): boolean`

Compares channel values with an array or with another pixel of the same concrete class. A pixel from a different concrete pixel class currently returns `false`.

```typescript
if (pixel1.equals(pixel2)) {
  console.log('Colors are identical');
}
```

---

## `UndefinedPixel`

```typescript
const UndefinedPixel: PixelUndefined;
```

A singleton sentinel pixel returned for invalid accesses such as `getPixelSafe` outside the image bounds (and when an image has no data). It always has `isValid === false` and zero color channels.

```typescript
const pixel = image.getPixelSafe(-1, -1);
if (!pixel.isValid) {
  console.log('Out of bounds!');
}
```

---

## Concrete Pixel Classes

Each pixel format has its own class, all implementing `Pixel`:

| Class | Format |
|-------|--------|
| `PixelUint1` | `uint1` |
| `PixelUint2` | `uint2` |
| `PixelUint4` | `uint4` |
| `PixelUint8` | `uint8` |
| `PixelUint16` | `uint16` |
| `PixelUint32` | `uint32` |
| `PixelInt8` | `int8` |
| `PixelInt16` | `int16` |
| `PixelInt32` | `int32` |
| `PixelFloat16` | `float16` |
| `PixelFloat32` | `float32` |
| `PixelFloat64` | `float64` |
| `PixelUndefined` | (sentinel) |

In a two-channel image, channel 0 is luminance and channel 1 is alpha.
`setRgba(r, g, b, a)` writes `r` and `a`; `p.g` and `p.b` are derived from the
luminance, not stored separately.

---

## `PixelRangeIterator`

```typescript
class PixelRangeIterator {
  constructor(
    pixel: Pixel,
    x: number,
    y: number,
    width: number,
    height: number,
  );
}
```

Iterates over a rectangular range of pixels within image data.

---

## Iterating Pixels

### Full image iteration:

```typescript
import { decodeJpg } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
if (!image) return;

for (const pixel of image) {
  // pixel.x, pixel.y give coordinates
  // pixel.r, pixel.g, pixel.b, pixel.a give colors
  const g = (pixel.r + pixel.g + pixel.b) / 3;
  pixel.setRgb(g, g, g);
}
```

### Random access:

```typescript
const pixel = image.getPixel(25, 50);
if (pixel.isValid) {
  const alpha = pixel.a;
  pixel.setRgba(255, 255, 255, alpha); // make white while preserving alpha
}
```

### Manual iteration with shared pixel object:

```typescript
const pixel = image.getPixel(0, 0); // reuse this object
for (let y = 0; y < image.height; y++) {
  for (let x = 0; x < image.width; x++) {
    image.getPixel(x, y, pixel);
    // pixel now points to (x, y) -- no allocation overhead
  }
}
```

> [!TIP]
> When processing large images, reuse a pixel object with `getPixel(x, y, pixel)` to avoid GC pressure from repeated allocations.

## Related Pages

- [[Color|Color]] -- Channel values inherited by pixels.
- [[Palette|Palette]] -- Indexed color lookup.
- [[Core Classes|Core-Classes]] -- Pixel and image-data interfaces.
- [[MemoryImage|MemoryImage]] -- Pixel iteration and random access.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[MemoryImage|MemoryImage]] | [[Palette|Palette]]
