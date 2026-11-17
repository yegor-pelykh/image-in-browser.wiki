# Core Classes

The fundamental abstract interfaces and base classes that power the entire library. Every image operation works through these interfaces, enabling the 12-format abstraction layer.

---

## `Color` Interface

The `Color` interface is the abstract representation of a pixel color value, spanning all 12 pixel formats. It provides uniform access to channels regardless of the underlying storage (Uint8Array, Float32Array, compact number, etc.).

### Signature

```typescript
interface Color {
  readonly format: Format;
  readonly length: number;
  readonly maxChannelValue: number;
  readonly maxIndexValue: number;
  readonly isLdrFormat: boolean;
  readonly isHdrFormat: boolean;
  hasPalette: boolean;
  palette: Palette | undefined;
  index: number;
  r: number;
  g: number;
  b: number;
  a: number;
  rNormalized: number;
  gNormalized: number;
  bNormalized: number;
  aNormalized: number;
  readonly luminance: number;
  readonly luminanceNormalized: number;
  getChannel(channel: Channel): number;
  setChannel(channel: Channel, value: number): void;
  getChannelNormalized(channel: Channel): number;
  set(c: Color): void;
  setRgb(r: number, g: number, b: number): void;
  setRgba(r: number, g: number, b: number, a: number): void;
  toArray(): number[];
  clone(): Color;
  convert(opt?: ColorConvertOptions): Color;
  equals(other: Color | number[]): boolean;
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `format` | `Format` | Pixel data format (e.g. `Format.uint8`) |
| `length` | `number` | Number of channels (1-4) |
| `maxChannelValue` | `number` | Maximum channel value in native range |
| `maxIndexValue` | `number` | Maximum palette index value |
| `isLdrFormat` | `boolean` | True for uint1-uint8 formats |
| `isHdrFormat` | `boolean` | True for uint16+, int*, float* |
| `hasPalette` | `boolean` | Whether a palette is available |
| `palette` | `Palette \| undefined` | The associated palette (get/set) |
| `index` | `number` | Palette index (get/set) |
| `r` | `number` | Red channel (get/set) |
| `g` | `number` | Green channel (get/set) |
| `b` | `number` | Blue channel (get/set) |
| `a` | `number` | Alpha channel (get/set) |
| `rNormalized` | `number` | Red channel normalized to 0-1 (get/set) |
| `gNormalized` | `number` | Green channel normalized to 0-1 (get/set) |
| `bNormalized` | `number` | Blue channel normalized to 0-1 (get/set) |
| `aNormalized` | `number` | Alpha channel normalized to 0-1 (get/set) |
| `luminance` | `number` | Computed luminance (read-only) |
| `luminanceNormalized` | `number` | Normalized luminance (read-only) |

### ColorConvertOptions

```typescript
interface ColorConvertOptions {
  format?: Format;
  numChannels?: number;
  alpha?: number;
}
```

### Working with Colors

```typescript
import {
  ColorUint8, ColorRgba8, ColorFloat32, Format, Channel, ColorUtils
} from 'image-in-browser';

// Create colors
const red = ColorRgba8.rgba(255, 0, 0, 255);
const blue = ColorUint8.fromArray(new Uint8Array([0, 0, 255, 255]));

// Read/write channels
console.log(red.r);                               // 255 (native range)
console.log(red.rNormalized);                     // 1.0 (0.0-1.0 range)
const luminance = red.luminance;                  // Computed weighted value

// Channel access
const alpha = red.getChannel(Channel.alpha);
red.setChannel(Channel.alpha, 128);

// Convert between formats
const floatRed = red.convert({ format: Format.float32 });
console.log(floatRed.r);                          // 1.0 in float32

// Use ColorUtils for color space math
const hsl = ColorUtils.rgbToHsl(255, 0, 0);      // [0, 1, 0.5]
const packed = ColorUtils.rgbaToUint32(255, 128, 64, 255);
```

### Concrete Color Classes

All color classes follow a consistent constructor pattern:

```typescript
class ColorUint8 implements Color {
  constructor(data: Uint8Array | number);
  static from(other: ColorUint8): ColorUint8;
  static fromArray(color: Uint8Array): ColorUint8;
  static rgb(r: number, g: number, b: number): ColorUint8;
  static rgba(r: number, g: number, b: number, a: number): ColorUint8;
  // ... all Color interface members
}
```

| Class | Wrapping | maxChannelValue | HDR |
|-------|----------|-----------------|-----|
| `ColorUint1` | `number` (compact) | 1 | No |
| `ColorUint2` | `number` (compact) | 3 | No |
| `ColorUint4` | `Uint8Array` | 15 | No |
| `ColorUint8` | `Uint8Array` | 255 | No |
| `ColorUint16` | `Uint16Array` | 65535 | Yes |
| `ColorUint32` | `Uint32Array` | 4294967295 | Yes |
| `ColorInt8` | `Int8Array` | 127 | Yes |
| `ColorInt16` | `Int16Array` | 32767 | Yes |
| `ColorInt32` | `Int32Array` | 2147483647 | Yes |
| `ColorFloat16` | `Uint16Array` | 1 | Yes |
| `ColorFloat32` | `Float32Array` | 1 | Yes |
| `ColorFloat64` | `Float64Array` | 1 | Yes |
| `ColorRgb8 extends ColorUint8` | `Uint8Array` | 255 | No |
| `ColorRgba8 extends ColorUint8` | `Uint8Array` | 255 | No |

---

## `MemoryImageData` Interface

Abstracts the raw pixel buffer.

```typescript
interface MemoryImageData extends Iterable<Pixel> {
  readonly width: number;
  readonly height: number;
  readonly numChannels: number;
  readonly format: Format;
  readonly formatType: FormatType;
  readonly isHdrFormat: boolean;
  readonly isLdrFormat: boolean;
  readonly bitsPerChannel: number;
  readonly maxChannelValue: number;
  readonly maxIndexValue: number;
  hasPalette: boolean;
  palette: Palette | undefined;
  readonly byteLength: number;
  readonly rowStride: number;
  readonly buffer: ArrayBufferLike;
  getBytes(opt?: MemoryImageDataGetBytesOptions): Uint8Array;
  getPixel(x: number, y: number, pixel?: Pixel): Pixel;
  getPixelSafe(x: number, y: number, pixel?: Pixel): Pixel;
  getPixelClamped(x: number, y: number, pixel?: Pixel): Pixel;
  setPixel(x: number, y: number, c: Color): void;
  setPixelR(x: number, y: number, v: number): void;
  setPixelRgb(x: number, y: number, r: number, g: number, b: number): void;
  setPixelRgba(x: number, y: number, r: number, g: number, b: number, a: number): void;
  clone(): MemoryImageData;
}
```

### Concrete ImageData Classes

Each of the 12 formats has a concrete `MemoryImageData*` class implementing `MemoryImageData`.

| Class | Format | Bits/Channel |
|-------|--------|-------------|
| `MemoryImageDataUint1` | `uint1` | 1 |
| `MemoryImageDataUint2` | `uint2` | 2 |
| `MemoryImageDataUint4` | `uint4` | 4 |
| `MemoryImageDataUint8` | `uint8` | 8 |
| `MemoryImageDataUint16` | `uint16` | 16 |
| `MemoryImageDataUint32` | `uint32` | 32 |
| `MemoryImageDataInt8` | `int8` | 8 |
| `MemoryImageDataInt16` | `int16` | 16 |
| `MemoryImageDataInt32` | `int32` | 32 |
| `MemoryImageDataFloat16` | `float16` | 16 |
| `MemoryImageDataFloat32` | `float32` | 32 |
| `MemoryImageDataFloat64` | `float64` | 64 |

### `MemoryImageDataGetBytesOptions`

```typescript
interface MemoryImageDataGetBytesOptions {
  order?: ChannelOrder;
  inPlace?: boolean;
}
```

### Working with MemoryImageData

```typescript
import { decodeJpg, ChannelOrder } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
const data = image.data;  // MemoryImageData instance

// Access raw pixel buffer
const rawBytes = data.getBytes({ order: ChannelOrder.rgba });

// Pixel-level access
const pixel = data.getPixel(10, 20);
if (pixel.isValid) {
  data.setPixelRgba(10, 20, 255, 0, 0, 255);  // Set pixel to red
}

// Convert to different channel order
const bgraBytes = data.getBytes({ order: ChannelOrder.bgra });
```

---

## `Pixel` Interface

Extends `Color` and `Iterator<Pixel>`. Used for iterating over image pixels.

```typescript
interface Pixel extends Color, Iterator<Pixel> {
  readonly image: MemoryImageData;
  readonly isValid: boolean;
  readonly width: number;
  readonly height: number;
  x: number;
  y: number;
  readonly xNormalized: number;
  readonly yNormalized: number;
  setPosition(x: number, y: number): void;
  setPositionNormalized(x: number, y: number): void;
  equals(other: Pixel | number[]): boolean;
}
```

### `UndefinedPixel` Constant

```typescript
const UndefinedPixel: PixelUndefined;
```

A sentinel/singleton value representing an invalid or out-of-bounds pixel. Has `isValid === false` and returns zero for all color channels.

```typescript
const pixel = image.getPixel(-1, -1);
if (!pixel.isValid) {
  console.log('Pixel out of bounds');
}
```

### Iterating Pixels

```typescript
import { decodeJpg } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });

// For...of iteration (convenient, slight allocation overhead)
for (const pixel of image) {
  const gray = (pixel.r + pixel.g + pixel.b) / 3;
  pixel.setRgb(gray, gray, gray);
}

// Reuse a pixel object for zero-allocation loops
const p = image.getPixel(0, 0);
for (let y = 0; y < image.height; y++) {
  for (let x = 0; x < image.width; x++) {
    image.getPixel(x, y, p); // Reuses 'p' — no allocation
    p.setRgb(p.r, 0, 0);     // Zero out green and blue
  }
}
```

### Concrete Pixel Classes

`PixelUint1`, `PixelUint2`, `PixelUint4`, `PixelUint8`, `PixelUint16`, `PixelUint32`, `PixelInt8`, `PixelInt16`, `PixelInt32`, `PixelFloat16`, `PixelFloat32`, `PixelFloat64`, `PixelUndefined`

---

## `Palette` Interface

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
  getRed(index: number): number;
  getGreen(index: number): number;
  getBlue(index: number): number;
  getAlpha(index: number): number;
  clone(): Palette;
}
```

### Concrete Palette Classes

`PaletteUint8`, `PaletteUint16`, `PaletteUint32`, `PaletteInt8`, `PaletteInt16`, `PaletteInt32`, `PaletteFloat16`, `PaletteFloat32`, `PaletteFloat64`

### Working with Palettes

```typescript
import { MemoryImage, Format, PaletteUint8 } from 'image-in-browser';

const image = new MemoryImage({
  width: 100, height: 100,
  format: Format.uint8,
  withPalette: true,
  paletteFormat: Format.uint8,
});

const palette = image.palette;
palette.setRgba(0, 255, 0, 0, 255);    // Red
palette.setRgba(1, 0, 255, 0, 255);    // Green
palette.setRgba(2, 0, 0, 255, 255);    // Blue
palette.setRgba(3, 0, 0, 0, 0);        // Transparent

// Set pixels by palette index
image.setPixelIndex(10, 10, 0);  // Red pixel
image.setPixelIndex(20, 20, 1);  // Green pixel

// Read palette colors
const red = palette.getRed(0);   // 255
const green = palette.getGreen(1); // 255
```

---

## `Quantizer` Interface

```typescript
interface Quantizer {
  readonly palette: Palette;
  getColorIndex(c: Color): number;
  getColorIndexRgb(r: number, g: number, b: number): number;
  getQuantizedColor(c: Color): Color;
  getIndexImage(image: MemoryImage): MemoryImage;
}
```

→ [[Quantizers|Quantizers]] for detailed documentation of each implementation.

### Quick Quantization Example

```typescript
import { OctreeQuantizer, decodePng } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
const quantizer = new OctreeQuantizer(image, 256);
const indexed = quantizer.getIndexImage(image); // Palette-indexed version
```

---

## `FrameType` Enum

```typescript
enum FrameType {
  animation = 0,
  page = 1,
  sequence = 2,
}
```

Used to mark the type of frame in multi-frame images (GIF, APNG, WebP, TIFF).

## Related Pages

- [[MemoryImage|MemoryImage]] -- The central image type built on these interfaces.
- [[Pixel|Pixel]] -- Pixel access and iteration.
- [[Palette|Palette]] -- Indexed color tables.
- [[Color|Color]] -- Color values across all pixel formats.

---

[[Home]] | [[API Overview|API-Overview]] | [[MemoryImage|MemoryImage]] | [[Examples & Cookbook|Examples-and-Cookbook]]
