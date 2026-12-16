# Color

The `Color` interface abstracts over all 12 pixel formats, providing uniform access to channel values. Each concrete color class wraps a typed array (e.g., `Uint8Array`, `Float32Array`) or primitive `number` for compact formats.

---

## Interface

```typescript
interface Color {
  readonly format: Format;
  readonly length: number;
  readonly maxChannelValue: number;
  readonly maxIndexValue: number;
  readonly isLdrFormat: boolean;
  readonly isHdrFormat: boolean;
  readonly hasPalette: boolean;
  readonly palette: Palette | undefined;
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
  convert(opt: ColorConvertOptions): Color;
  equals(other: Color | number[]): boolean;
}
```

---

## Properties

### Format & Metadata

| Property | Type | Description |
|----------|------|-------------|
| `format` | `Format` | Pixel format enum |
| `length` | `number` | Number of channels |
| `maxChannelValue` | `number` | Maximum value per channel in native range |
| `maxIndexValue` | `number` | Maximum palette index value |
| `isLdrFormat` | `boolean` | `true` for uint1-uint8 |
| `isHdrFormat` | `boolean` | `true` for uint16+, int*, float* (except `ColorFloat64`, which currently reports LDR/`false`) |
| `hasPalette` | `boolean` | Whether palette data is available (read-only) |
| `palette` | `Palette \| undefined` | Palette (read-only) |
| `index` | `number` | Palette index (get/set) |

### Channels (Integer Range)

| Property | Type | Description |
|----------|------|-------------|
| `r` | `number` | Red (get/set) |
| `g` | `number` | Green (get/set) |
| `b` | `number` | Blue (get/set) |
| `a` | `number` | Alpha (get/set) |

Values are in native range (e.g., 0-255 for uint8, 0-1 for float32).

### Channels (Normalized Range)

| Property | Type | Description |
|----------|------|-------------|
| `rNormalized` | `number` | Red 0.0-1.0 (get/set) |
| `gNormalized` | `number` | Green 0.0-1.0 (get/set) |
| `bNormalized` | `number` | Blue 0.0-1.0 (get/set) |
| `aNormalized` | `number` | Alpha 0.0-1.0 (get/set) |

### Computed

| Property | Type | Description |
|----------|------|-------------|
| `luminance` | `number` | Computed luminance in native range |
| `luminanceNormalized` | `number` | Luminance in 0.0-1.0 range |

---

## Methods

### `getChannel(channel: Channel): number`

Returns the value for the specified channel. Returns `0` if the channel is not available.

```typescript
const r = color.getChannel(Channel.red);
const l = color.getChannel(Channel.luminance);
```

### `setChannel(channel: Channel, value: number): void`

Sets the value for the specified channel.

```typescript
color.setChannel(Channel.alpha, 255);
```

### `getChannelNormalized(channel: Channel): number`

Returns the channel value normalized to 0.0-1.0.

### `set(c: Color): void`

Copies all channel values from another `Color`.

### `setRgb(r: number, g: number, b: number): void`

Sets red, green, and blue channels.

### `setRgba(r: number, g: number, b: number, a: number): void`

Sets all four RGBA channels.

### `toArray(): number[]`

Returns channel values as a plain array `[r, g, b, a]` or `[l, a]` depending on layout.

### `clone(): Color`

Returns a new color wrapper; for typed-array-backed colors the underlying array is shared with the original (not a deep copy).

### `convert(opt: ColorConvertOptions): Color`

Converts to a different format. The `Color` interface requires `opt`; concrete color classes also accept an omitted options object (`convert()`).

```typescript
const floatColor = uint8Color.convert({ format: Format.float32 });
```

### `equals(other: Color | number[]): boolean`

Returns `true` if all channel values match another `Color`. Concrete color classes call `getChannel` on the argument, so passing a `number[]` can throw a `TypeError` (arrays are listed in the interface type but are not supported by the concrete implementations).

---

## Concrete Color Classes

### Construction Pattern

All color classes follow this pattern:

```typescript
class ColorUint8 implements Color {
  constructor(data: Uint8Array | number);
  static from(other: ColorUint8): ColorUint8;
  static fromArray(color: Uint8Array): ColorUint8;
  static rgb(r: number, g: number, b: number): ColorUint8;
  static rgba(r: number, g: number, b: number, a: number): ColorUint8;
}
```

### Class Reference

| Class | Data Type | maxChannelValue | HDR |
|-------|-----------|-----------------|-----|
| `ColorUint1` | `number` | 1 | No |
| `ColorUint2` | `number` | 3 | No |
| `ColorUint4` | `Uint8Array` | 15 | No |
| `ColorUint8` | `Uint8Array` | 255 | No |
| `ColorUint16` | `Uint16Array` | 65535 | Yes |
| `ColorUint32` | `Uint32Array` | 4294967295 | Yes |
| `ColorInt8` | `Int8Array` | 127 | Yes |
| `ColorInt16` | `Int16Array` | 32767 | Yes |
| `ColorInt32` | `Int32Array` | 2147483647 | Yes |
| `ColorFloat16` | `Uint16Array` | 1 | Yes |
| `ColorFloat32` | `Float32Array` | 1 | Yes |
| `ColorFloat64` | `Float64Array` | 1 | No (currently reports LDR; `MemoryImageDataFloat64` reports HDR) |
| `ColorRgb8 extends ColorUint8` | `Uint8Array` | 255 | No |
| `ColorRgba8 extends ColorUint8` | `Uint8Array` | 255 | No |

A two-channel color stores grayscale in the first channel and alpha in the
second; `setRgba` writes the alpha argument there, and `a` is read from it.

### `ColorRgb8`

```typescript
class ColorRgb8 extends ColorUint8 {
  constructor(r: number, g: number, b: number);
}
```

An alpha-less RGB color. When used where alpha is expected, alpha defaults to 255.

### `ColorRgba8`

```typescript
class ColorRgba8 extends ColorUint8 {
  constructor(r: number, g: number, b: number, a: number);
}
```

Full RGBA color.

---

## ColorUtils

Abstract class with static utility methods.

### Color Conversion

```typescript
ColorUtils.uint32ToRed(c: number): number;
ColorUtils.uint32ToGreen(c: number): number;
ColorUtils.uint32ToBlue(c: number): number;
ColorUtils.uint32ToAlpha(c: number): number;
ColorUtils.rgbaToUint32(r: number, g: number, b: number, a: number): number;
ColorUtils.convertColor(opt: ConvertColorOptions): Color;
```

### Color Space Conversions

```typescript
ColorUtils.hslToRgb(hue: number, saturation: number, lightness: number, rgb: number[]): void;
ColorUtils.rgbToHsv(r: number, g: number, b: number, hsv: number[]): void;
ColorUtils.hsvToRgb(h: number, s: number, v: number, rgb: number[]): void;
ColorUtils.rgbToHsl(r: number, g: number, b: number): number[];
ColorUtils.labToXyz(l: number, a: number, b: number): number[];
ColorUtils.xyzToRgb(x: number, y: number, z: number): number[];
ColorUtils.cmykToRgb(c: number, m: number, y: number, k: number, rgb: number[]): void;
ColorUtils.labToRgb(l: number, a: number, b: number): number[];
ColorUtils.rgbToXyz(r: number, g: number, b: number): number[];
ColorUtils.xyzToLab(x: number, y: number, z: number): number[];
ColorUtils.rgbToLab(r: number, g: number, b: number): number[];
```

`hslToRgb` takes `hue` in turns (`0`-`1`), normalized `saturation` and
`lightness`, and writes 0-255 RGB values. `hsvToRgb` takes `hue` in degrees,
normalized `saturation` and `value`, and writes normalized `0`-`1` RGB values.
Its hue is normalized modulo 360: negative hues wrap into `[0, 360)`, `360`,
`720`, etc. wrap to `0`, and non-finite hues (`NaN`, `±Infinity`) are treated
as `0`. With `saturation === 0` it writes the clamped value to all channels.

### ConvertColorOptions

```typescript
interface ConvertColorOptions {
  from: Color;
  to?: Color;         // Optional target (reused if provided)
  format?: Format;
  numChannels?: number;
  alpha?: number;
}
```

### Luminance

```typescript
ColorUtils.getLuminance(c: Color): number;
ColorUtils.getLuminanceNormalized(c: Color): number;
ColorUtils.getLuminanceRgb(r: number, g: number, b: number): number;
```

### sRGB ↔ Linear Light

```typescript
ColorUtils.srgbToLinear(c: number): number;
ColorUtils.linearToSrgb(c: number): number;
```

Both take and return **normalized** channel values (0.0-1.0). Values outside
that range are extended, and negative values are mirrored. These are the
transfer functions used by the `linearBlend` option; see
[[Linear Light|Linear-Light]] for why and where to use it.

---

## ColorConvertOptions

```typescript
interface ColorConvertOptions {
  format?: Format;
  numChannels?: number;
  alpha?: number;
}
```

---

## Usage Examples

```typescript
import {
  ColorUint8,
  ColorRgba8,
  ColorFloat32,
  ColorUtils,
  Format,
  Channel,
} from 'image-in-browser';

// Create colors via factory methods
const red = ColorUint8.rgba(255, 0, 0, 255);
const green = ColorRgba8.from(red);
green.setRgb(0, 255, 0);

// Convert between formats
const floatRed = red.convert({ format: Format.float32 });
console.log(floatRed.r);     // 1.0
console.log(floatRed.g);     // 0.0

// Channel access
const a = red.getChannel(Channel.alpha);

// HSL conversion
const hsl = ColorUtils.rgbToHsl(255, 0, 0);
// [0, 1, 0.5] -- hue=0° (red), sat=100%, light=50%

// Pack to uint32
const packed = ColorUtils.rgbaToUint32(255, 128, 64, 255);
```

## Related Pages

- [[Linear Light|Linear-Light]] -- sRGB-to-linear conversion and `linearBlend`.
- [[Core Classes|Core-Classes]] -- The `Color` interface and its concrete classes.
- [[Pixel|Pixel]] -- Positional colors used while iterating images.
- [[Palette|Palette]] -- Indexed color tables and palette alpha.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Pixel|Pixel]] | [[Palette|Palette]]
