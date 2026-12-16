# Palette

The `Palette` interface represents an indexed color table. It maps integer indices to RGBA color values. Primarily used by GIF encoding and paletted image formats.

Palette alpha support varies by codec. PNG preserves per-entry alpha from
`tRNS` and writes 4-channel palettes with `tRNS`; GIF preserves a single fully
transparent palette index in the graphic control extension. BMP, ICO and TIFF
decode and encode RGB-only palettes and drop per-entry alpha.

---

## Interface

```typescript
interface Palette {
  readonly byteLength: number;
  readonly buffer: ArrayBufferLike;
  readonly numColors: number;
  readonly numChannels: number;
  readonly maxChannelValue: number;
  readonly format: Format;
  setRgb(index: number, r: number, g: number, b: number): void;
  setRgba(index: number, r: number, g: number, b: number, a: number): void;
  set(index: number, channel: number, value: number): void;
  get(index: number, channel: number): number;
  getRed(index: number): number;
  setRed(index: number, value: number): void;
  getGreen(index: number): number;
  setGreen(index: number, value: number): void;
  getBlue(index: number): number;
  setBlue(index: number, value: number): void;
  getAlpha(index: number): number;
  setAlpha(index: number, value: number): void;
  toUint8Array(): Uint8Array;
  clone(): Palette;
}
```

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `byteLength` | `number` | Total byte size of the palette buffer |
| `buffer` | `ArrayBufferLike` | Raw palette data buffer |
| `numColors` | `number` | Number of colors in the palette |
| `numChannels` | `number` | Number of channels per color (typically 3 or 4; matches the image's `numChannels` and can be 1-4) |
| `maxChannelValue` | `number` | Maximum value per channel |
| `format` | `Format` | Pixel format of palette entries |

---

## Methods

### `setRgb(index: number, r: number, g: number, b: number): void`

Sets the RGB channels for the color at `index`.

```typescript
palette.setRgb(0, 255, 0, 0);    // index 0 = red
palette.setRgb(1, 0, 255, 0);    // index 1 = green
palette.setRgb(2, 0, 0, 255);    // index 2 = blue
```

### `setRgba(index: number, r: number, g: number, b: number, a: number): void`

Sets the RGBA channels for the color at `index`.

```typescript
palette.setRgba(3, 255, 255, 0, 128); // index 3 = semi-transparent yellow
```

### `getRed(index: number): number`

Returns the red channel value for color at `index`.

### `getGreen(index: number): number`

Returns the green channel value for color at `index`.

### `getBlue(index: number): number`

Returns the blue channel value for color at `index`.

### `getAlpha(index: number): number`

Returns the alpha channel value for color at `index`. Palettes with fewer than
4 channels are opaque (for example `PaletteUint8` returns `255`, and the other
palette classes return their `maxChannelValue`). For 4-channel palettes,
`PaletteUint8.getAlpha` returns `0` for an out-of-range index; the other
palette classes do not bounds-check and return `undefined`.

### `clone(): Palette`

Returns a new `Palette` wrapper sharing the same backing buffer (not a deep
copy); mutating one mutates the other.

---

## Concrete Palette Classes

| Class | Format | maxChannelValue |
|-------|--------|-----------------|
| `PaletteUint8` | `uint8` | 255 |
| `PaletteUint16` | `uint16` | 65535 |
| `PaletteUint32` | `uint32` | 4294967295 |
| `PaletteInt8` | `int8` | 127 |
| `PaletteInt16` | `int16` | 32767 |
| `PaletteInt32` | `int32` | 2147483647 |
| `PaletteFloat16` | `float16` | 1 |
| `PaletteFloat32` | `float32` | 1 |
| `PaletteFloat64` | `float64` | 1 |

---

## Using Palettes with MemoryImage

```typescript
import { MemoryImage, Format, PaletteUint8 } from 'image-in-browser';

// Create a paletted image
const image = new MemoryImage({
  width: 100,
  height: 100,
  format: Format.uint8,
  numChannels: 4,
  withPalette: true,
  paletteFormat: Format.uint8,
});

const palette = image.palette!;
// Build a 4-color palette
palette.setRgba(0, 0, 0, 0, 255);        // black
palette.setRgba(1, 255, 255, 255, 255);  // white
palette.setRgba(2, 255, 0, 0, 255);      // red
palette.setRgba(3, 0, 0, 255, 255);      // blue

// Set pixels by palette index
image.setPixelIndex(10, 10, 2);  // red at (10, 10)
image.setPixelIndex(20, 20, 3);  // blue at (20, 20)

// Read back
const index = image.getPixelIndex(10, 10); // 2
const color = palette.getRed(index); // 255
```

---

## Quantizer Palette Interaction

Quantizers produce palettes; see [[Quantizers|Quantizers]] for the available
implementations and their trade-offs:

```typescript
import { OctreeQuantizer, decodePng } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
if (!image) throw new Error('Decode failed');
const quantizer = new OctreeQuantizer(image, 256);
const palette = quantizer.palette; // at most 256-color palette derived from image

for (let i = 0; i < palette.numColors; i++) {
  console.log(
    `Color ${i}: R=${palette.getRed(i)} G=${palette.getGreen(i)} B=${palette.getBlue(i)}`
  );
}
```

## Related Pages

- [[Color|Color]] -- Color values stored in palette entries.
- [[Pixel|Pixel]] -- Palette-indexed pixel access.
- [[Core Classes|Core-Classes]] -- The `Palette` interface.
- [[Quantizers|Quantizers]] -- Creating palettes from images.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Pixel|Pixel]] | [[Color|Color]]
