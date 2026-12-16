# Enums Reference

Complete reference of all exported enums with descriptions, value tables, and usage examples. Organized by module.

---

## Color & Channel

### `Channel`

Identifies a specific color channel for operations like `getChannel()`, `setChannel()`, and mask channel selection in drawing/filter operations.

```typescript
enum Channel {
  red,
  green,
  blue,
  alpha,
  luminance,
}
```

| Value | Numeric | Description |
|-------|---------|-------------|
| `red` | `0` | Red channel |
| `green` | `1` | Green channel |
| `blue` | `2` | Blue channel |
| `alpha` | `3` | Alpha (opacity) channel |
| `luminance` | `4` | Computed luminance (weighted sum of RGB) |

**Usage:**

```typescript
import { Channel, ColorUint8, Filter } from 'image-in-browser';

const color = ColorUint8.rgba(255, 128, 64, 200);
const r = color.getChannel(Channel.red);                     // 255
const l = color.getChannel(Channel.luminance);               // computed
color.setChannel(Channel.alpha, 128);

// Used as mask channel in filters
Filter.gaussianBlur({ image, radius: 5, maskChannel: Channel.alpha });
```

---

### `ChannelOrder`

Defines the byte layout of pixel data when reading/writing raw buffers. Used with `MemoryImage.getBytes()` and `MemoryImageFromBytesOptions.channelOrder`.

```typescript
enum ChannelOrder {
  rgba,
  bgra,
  abgr,
  argb,
  rgb,
  bgr,
  grayAlpha,
  red,
}
```

| Value | Layout | Channels | Common Use |
|-------|--------|----------|------------|
| `rgba` | R, G, B, A | 4 | Canvas `ImageData`, PNG |
| `bgra` | B, G, R, A | 4 | BMP, TGA, Windows bitmaps |
| `abgr` | A, B, G, R | 4 | Some OpenGL formats |
| `argb` | A, R, G, B | 4 | Some framebuffer formats |
| `rgb` | R, G, B | 3 | No-alpha images |
| `bgr` | B, G, R | 3 | OpenCV default |
| `grayAlpha` | L, A | 2 | Grayscale with alpha |
| `red` | R | 1 | Single-channel/mask |

**Usage:**

```typescript
import { ChannelOrder, MemoryImage, Format } from 'image-in-browser';

const image = new MemoryImage({ width: 100, height: 100 });
const bytes = image.getBytes({ order: ChannelOrder.bgra }); // BGRA output
```

---

### `Format`

Pixel data format enum. Each value corresponds to a concrete `Color*`, `Pixel*`, `MemoryImageData*`, and optionally `Palette*` class.

```typescript
enum Format {
  uint1,
  uint2,
  uint4,
  uint8,
  uint16,
  uint32,
  int8,
  int16,
  int32,
  float16,
  float32,
  float64,
}
```

| Value | Bits/Channel | Range | HDR | Typical Use |
|-------|-------------|-------|-----|-------------|
| `uint1` | 1 | 0-1 | No | Bilevel masks |
| `uint2` | 2 | 0-3 | No | Low-bit graphics |
| `uint4` | 4 | 0-15 | No | CGA/EGA-style graphics |
| `uint8` | 8 | 0-255 | No | **Default format** — JPG, PNG, GIF, WebP |
| `uint16` | 16 | 0-65535 | Yes | Extended depth, 16-bit PNG |
| `uint32` | 32 | 0-4294967295 | Yes | Scientific imaging |
| `int8` | 8 | -128-127 | Yes | Signed color data |
| `int16` | 16 | -32768-32767 | Yes | Medical imaging |
| `int32` | 32 | -2147483648-2147483647 | Yes | High-precision signed |
| `float16` | 16 | 0-1 (+HDR) | Yes | Half-precision HDR |
| `float32` | 32 | 0-1 (+HDR) | Yes | HDR rendering, OpenEXR |
| `float64` | 64 | 0-1 (+HDR) | Yes | Scientific HDR |

**Usage:**

```typescript
import { Format, MemoryImage } from 'image-in-browser';

const ldr = new MemoryImage({ width: 100, height: 100, format: Format.uint8 });
const hdr = ldr.convert({ format: Format.float32 });

if (hdr.format === Format.float64) {
  console.log('64-bit HDR image detected');
}
```

---

### `FormatType`

Classifies a `Format` value into its numerical category.

```typescript
enum FormatType {
  uint,
  int,
  float,
}
```

**Usage:**

```typescript
import { Format, FormatType } from 'image-in-browser';

const data = image.data;
if (data.formatType === FormatType.float) {
  // Handle floating-point pixels
}
```

---

## Drawing

### `BlendMode`

Controls how source pixels are composited with destination pixels during drawing operations. Used by all `Draw.*` methods via the `blend` option; see [[Drawing|Drawing]].

```typescript
enum BlendMode {
  direct,
  alpha,
  lighten,
  screen,
  dodge,
  addition,
  darken,
  multiply,
  burn,
  overlay,
  softLight,
  hardLight,
  difference,
  subtract,
  divide,
}
```

| Value | Effect | Formula / Description |
|-------|--------|----------------------|
| `direct` | Direct replacement | Writes source pixel, ignoring destination |
| `alpha` | Standard alpha blend | `src * alpha + dst * (1 - alpha)` — **default for most ops** |
| `lighten` | Lighten only | `max(src, dst)` per channel |
| `screen` | Screen | `1 - (1 - src) * (1 - dst)` — brightens |
| `dodge` | Color dodge | Brightens base using `dst / (1 - src)` |
| `addition` | Additive | `src + dst` (clamped) — glowing light effects |
| `darken` | Darken only | `min(src, dst)` per channel |
| `multiply` | Multiply | `src * dst` — darkens, shadows |
| `burn` | Color burn | Darkens base using `1 - (1 - dst) / src` |
| `overlay` | Overlay | Combines multiply and screen based on dst |
| `softLight` | Soft light | Softer overlay — pegtop formula |
| `hardLight` | Hard light | Harder overlay — same as overlay with src/dst swapped |
| `difference` | Difference | `abs(dst - src)` — trippy effects, alignment check |
| `subtract` | Subtract | `dst - src` (clamped to 0) |
| `divide` | Divide | `dst / src` (when src != 0) |

**Usage:**

```typescript
import { Draw, BlendMode, ColorRgba8 } from 'image-in-browser';

// Glow effect using additive blending
Draw.fillCircle({
  image, center: new Point(100, 100), radius: 30,
  color: new ColorRgba8(255, 200, 100, 50),
  blend: BlendMode.addition,
});

// Drop shadow using multiply
Draw.fillCircle({
  image, center: new Point(60, 60), radius: 20,
  color: new ColorRgba8(0, 0, 0, 128),
  blend: BlendMode.multiply,
});
```

> [!TIP]
> Most drawing operations default to `BlendMode.alpha`. Use `BlendMode.direct` for completely overwriting pixels without blending.

---

### `CircleQuadrant`

Bitmask flags for selecting which quadrants of a circle to draw/fill. Combine with bitwise OR to select multiple quadrants.

```typescript
enum CircleQuadrant {
  topLeft = 1,
  topRight = 2,
  bottomLeft = 4,
  bottomRight = 8,
  all = 15,
}
```

| Value | Bit | Quadrant |
|-------|-----|----------|
| `topLeft` | 1 | Upper-left quadrant |
| `topRight` | 2 | Upper-right quadrant |
| `bottomLeft` | 4 | Lower-left quadrant |
| `bottomRight` | 8 | Lower-right quadrant |
| `all` | 15 | All four quadrants combined |

> [!NOTE]
> The enum is exported, but the public `Draw.drawCircle`/`fillCircle` APIs do
> not currently expose a `quadrants` option. It is used by the internal
> antialiased circle routine.

---

## Transform

### `FlipDirection`

Controls the axis of image flipping.

```typescript
enum FlipDirection {
  horizontal = 0,
  vertical = 1,
  both = 2,
}
```

**Usage:**

```typescript
import { Transform, FlipDirection } from 'image-in-browser';

Transform.flip({ image, direction: FlipDirection.horizontal });
Transform.flip({ image, direction: FlipDirection.vertical });
Transform.flip({ image, direction: FlipDirection.both });
```

---

### `Interpolation`

Pixel interpolation method for resizing, rotating, and rectify operations; see
[[Transform|Transform]] for the transforms that accept it.

```typescript
enum Interpolation {
  nearest = 0,
  linear = 1,
  cubic = 2,
  average = 3,
}
```

| Value | Quality | Speed | Best For |
|-------|---------|-------|----------|
| `nearest` | Lowest | Fastest | Pixel art, exact downscaling (2x, 4x, etc.) |
| `linear` | Good | Fast | General-purpose resizing, bilinear interpolation |
| `cubic` | Best | Medium | Enlarging images, high-quality photography |
| `average` | Good | Medium | Downscaling with anti-aliasing, area averaging |

**Usage:**

```typescript
import { Transform, Interpolation } from 'image-in-browser';

Transform.copyResize({
  image, width: 800, height: 600,
  interpolation: Interpolation.cubic,
});
```

> [!NOTE]
> `copyResize`, `resize` and `copyRotate` default to `nearest`. Pass `linear`
> or `cubic` explicitly for smooth output.

---

### `ExpandCanvasPosition`

Positions the original image within an expanded canvas.

```typescript
enum ExpandCanvasPosition {
  topLeft = 0, topCenter = 1, topRight = 2,
  centerLeft = 3, center = 4, centerRight = 5,
  bottomLeft = 6, bottomCenter = 7, bottomRight = 8,
}
```

**Usage:**

```typescript
import { Transform, ExpandCanvasPosition } from 'image-in-browser';

Transform.copyExpandCanvas({
  image, newWidth: 500, newHeight: 500,
  position: ExpandCanvasPosition.center,
  backgroundColor: new ColorRgba8(255, 255, 255, 255),
});
```

---

### `TrimMode`

Specifies what to trim when removing uniform edges; see [[Transform|Transform]]
for `Transform.trim` and its options.

```typescript
enum TrimMode {
  transparent = 0,       // Trim fully transparent pixels (alpha == 0)
  topLeftColor = 1,      // Trim pixels matching the top-left pixel color
  bottomRightColor = 2,  // Trim pixels matching the bottom-right pixel color
}
```

### `TrimSide`

Bitmask for which sides to trim. Combine with bitwise OR.

```typescript
enum TrimSide {
  top = 1,
  bottom = 2,
  left = 4,
  right = 8,
  all = 15,
}
```

**Usage:**

```typescript
import { Transform, TrimSide, TrimMode } from 'image-in-browser';

// trim returns a new image; the default mode is topLeftColor
Transform.trim({ image, mode: TrimMode.transparent }); // Trim transparent edges
Transform.trim({ image, sides: TrimSide.left | TrimSide.right }); // Trim only sides
```

---

## Filters

These enums select behaviour in the filter methods documented in
[[Filters|Filters]].

### `ContrastMode`

Controls the algorithm used for contrast adjustment.

```typescript
enum ContrastMode {
  proportional = 0,
  scurve = 1,
}
```

| Value | Description |
|-------|-------------|
| `proportional` | Scales pixel values linearly around 50% gray |
| `scurve` | Applies a tangent-based S-curve (`tan`) for contrast |

**Usage:**

```typescript
import { Filter, ContrastMode } from 'image-in-browser';
Filter.contrast({ image, contrast: 150, mode: ContrastMode.scurve });
```

---

### `DitherKernel`

Dithering algorithms for reducing color depth while preserving perceived detail;
see [[Filters|Filters]] for the dithering methods and their defaults.

```typescript
enum DitherKernel {
  none = 0,
  floydSteinberg = 1,
  falseFloydSteinberg = 2,
  jarvisJudiceNinke = 3,
  stucki = 4,
  burkes = 5,
  atkinson = 6,
  bayer2x2 = 7,
  bayer4x4 = 8,
  bayer8x8 = 9,
}
```

| Value | Type | Quality | Speed | Best For |
|-------|------|---------|-------|----------|
| `none` | -- | -- | -- | No dithering |
| `floydSteinberg` | Error diffusion | Good | Fast | **Default** — general purpose |
| `falseFloydSteinberg` | Error diffusion | Good | Fast | Slightly less dotty than Floyd-Steinberg |
| `jarvisJudiceNinke` | Error diffusion | Better | Medium | Photographic images |
| `stucki` | Error diffusion | Better | Medium | Smoother gradients |
| `burkes` | Error diffusion | Good | Fast | Balance of speed and quality |
| `atkinson` | Error diffusion | Good | Medium | Macintosh-style dither |
| `bayer2x2` | Ordered dither | Low | Very fast | Retro/pixel art style |
| `bayer4x4` | Ordered dither | Medium | Very fast | Ordered patterns; default for `ditherImageBayer` |
| `bayer8x8` | Ordered dither | Best ordered | Fast | Large Bayer matrix |

**Usage:**

```typescript
import { Filter, DitherKernel } from 'image-in-browser';

Filter.ditherImage({ image, kernel: DitherKernel.floydSteinberg });
Filter.ditherImageBayer({ image, kernel: DitherKernel.bayer8x8 });
```

> [!NOTE]
> `Filter.ditherImage` defaults to `floydSteinberg`; `Filter.ditherImageBayer`
> defaults to `bayer4x4`; `Filter.quantize` defaults to `none`.

---

### `DitherScanOrder`

Scan pattern for error-diffusion dithering.

```typescript
enum DitherScanOrder {
  raster = 0,       // Left-to-right, top-to-bottom
  serpentine = 1,   // Alternate direction each row (reduces artifacts)
  zigzag = 2,       // Zigzag pattern
  hilbert = 3,      // Hilbert curve (space-filling)
}
```

**Usage:**

```typescript
import { Filter, GifEncoder, DitherScanOrder } from 'image-in-browser';

// Error-diffusion scan order
Filter.ditherImage({ image, scanOrder: DitherScanOrder.hilbert });

new GifEncoder({ ditherSerpentine: true });
```

`Filter.ditherImage` defaults to `zigzag`; `serpentine: true` overrides the scan
order. The Bayer kernels ignore the scan order.

---

### `HistogramEqualizeMode`

```typescript
enum HistogramEqualizeMode {
  grayscale = 0,    // Equalize based on luminance only
  color = 1,        // Equalize lightness via HSL, preserving hue and saturation
}
```

### `NoiseType`

Types of synthetic noise generation.

```typescript
enum NoiseType {
  gaussian = 0,      // Bell-curve distribution (natural sensor noise)
  uniform = 1,       // Flat distribution (digital noise)
  saltAndPepper = 2, // Random black/white pixels
  poisson = 3,       // Shot noise (photon counting)
  rice = 4,          // Rician distribution (MRI noise)
}
```

**Usage:**

```typescript
import { Filter, NoiseType } from 'image-in-browser';

Filter.noise({ image, sigma: 0.1, type: NoiseType.gaussian });
Filter.noise({ image, sigma: 0.3, type: NoiseType.saltAndPepper });
```

---

### `PixelateMode`

```typescript
enum PixelateMode {
  upperLeft = 0,     // Use top-left pixel of each block
  average = 1,       // Average all pixels in each block
}
```

**Usage:**

```typescript
import { Filter, PixelateMode } from 'image-in-browser';

Filter.pixelate({ image, size: 8, mode: PixelateMode.average });
```

---

### `QuantizeMethod`

Color quantization algorithm selection.

```typescript
enum QuantizeMethod {
  neuralNet = 0,     // NeuQuant — best quality, medium speed
  octree = 1,        // Octree — good quality, fast
  binary = 2,        // Bilevel — black/white only
}
```

`Filter.quantize` defaults to `neuralNet`.

**Usage:**

```typescript
import { Filter, QuantizeMethod, DitherKernel } from 'image-in-browser';

Filter.quantize({
  image, numberOfColors: 256,
  method: QuantizeMethod.octree,
  dither: DitherKernel.floydSteinberg,
});
```

---

### `SolarizeMode`

```typescript
enum SolarizeMode {
  highlights = 0,    // Invert pixels above threshold
  shadows = 1,       // Invert pixels below threshold
}
```

**Usage:**

```typescript
import { Filter, SolarizeMode } from 'image-in-browser';

Filter.solarize({ image, threshold: 128, mode: SolarizeMode.highlights });
```

`threshold` is on a 0-255 scale regardless of the image's pixel format.

---

## Image Formats

### `ImageFormat`

```typescript
enum ImageFormat {
  bmp = 0,
  gif = 1,
  ico = 2,
  jpg = 3,
  png = 4,
  pnm = 5,
  psd = 6,
  pvr = 7,
  tga = 8,
  tiff = 9,
  webp = 10,
  custom = 11,
  invalid = 12,
}
```

### `JpegChroma`

```typescript
enum JpegChroma {
  yuv444 = 0,   // 4:4:4 - full color
  yuv420 = 1,   // 4:2:0 - reduced color
}
```

---

## EXIF

### `IfdValueType`

```typescript
enum IfdValueType {
  none = 0,
  byte = 1,
  ascii = 2,
  short = 3,
  long = 4,
  rational = 5,
  sByte = 6,
  undefined = 7,
  sShort = 8,
  sLong = 9,
  sRational = 10,
  single = 11,
  double = 12,
  ifd = 13,
}
```

---

## BMP

### `BmpCompressionMode`

```typescript
enum BmpCompressionMode {
  none = 0,
  rle8 = 1,
  rle4 = 2,
  bitfields = 3,
  jpeg = 4,
  png = 5,
  alphaBitfields = 6,
  reserved7 = 7,
  reserved8 = 8,
  reserved9 = 9,
  reserved10 = 10,
  cmyk = 11,
  cmykRle8 = 12,
  cmykRle4 = 13,
}
```

The decoder reads uncompressed data and bitfields (16-bit masks and 32-bit
`bitfields`). On the 1/4/8/16/24-bpp paths, RLE4/RLE8 and embedded JPEG/PNG are
read as uncompressed rather than rejected, producing incorrect pixels.
Unsupported 32-bit modes such as `alphaBitfields` and CMYK throw.

---

## GIF

*(GIF uses properties, not format-specific enums)*

---

## ICO

### `IcoType`

```typescript
enum IcoType {
  invalid = 0,
  ico = 1,
  cur = 2,
}
```

### `IcoTypeLength`

```typescript
const IcoTypeLength = 3;
```

---

## JPEG

### `JpegMarker`

```typescript
enum JpegMarker {
  tem = 0x01, sof0 = 0xc0, sof1 = 0xc1, sof2 = 0xc2,
  sof3 = 0xc3, dht = 0xc4, sof5 = 0xc5, sof6 = 0xc6,
  sof7 = 0xc7, jpg = 0xc8, sof9 = 0xc9, sof10 = 0xca,
  sof11 = 0xcb, dac = 0xcc, sof13 = 0xcd, sof14 = 0xce,
  sof15 = 0xcf, rst0 = 0xd0, rst1 = 0xd1, rst2 = 0xd2,
  rst3 = 0xd3, rst4 = 0xd4, rst5 = 0xd5, rst6 = 0xd6,
  rst7 = 0xd7, soi = 0xd8, eoi = 0xd9, sos = 0xda,
  dqt = 0xdb, dnl = 0xdc, dri = 0xdd, dhp = 0xde,
  exp = 0xdf, app0 = 0xe0, app1 = 0xe1, app2 = 0xe2,
  app3 = 0xe3, app4 = 0xe4, app5 = 0xe5, app6 = 0xe6,
  app7 = 0xe7, app8 = 0xe8, app9 = 0xe9, app10 = 0xea,
  app11 = 0xeb, app12 = 0xec, app13 = 0xed, app14 = 0xee,
  app15 = 0xef, jpg0 = 0xf0, jpg13 = 0xfd,
  com = 0xfe, error = 0x100,
}
```

### `JpegColorMode`

Color mode of the components in a JPEG frame. Detected by
`getJpegColorMode(componentsOrder, adobe)`; see
[[JPEG Internals|JPEG-Internals]] for the detection rules and conversions.

```typescript
enum JpegColorMode {
  grayscale = 0,
  grayscaleAlpha = 1,
  rgb = 2,
  yCbCr = 3,
  rgba = 4,
  cmyk = 5,
  adobeCmyk = 6,
  adobeYcck = 7,
}
```

| Value | Description |
|-------|-------------|
| `grayscale` | Single grayscale component (decoded to 3-channel RGB) |
| `grayscaleAlpha` | Grayscale and alpha components (decoded to 4-channel RGBA) |
| `rgb` | RGB components stored directly |
| `yCbCr` | YCbCr components converted to RGB |
| `rgba` | RGBA components stored directly (4-channel output) |
| `cmyk` | CMYK components without an Adobe marker, converted to RGB |
| `adobeCmyk` | Adobe CMYK components with transform code 0, converted to RGB |
| `adobeYcck` | Adobe YCCK components with a non-zero transform code, converted to RGB |

---

## PNG

### `PngBlendMode`

```typescript
enum PngBlendMode {
  source = 0,
  over = 1,
}
```

### `PngColorType`

```typescript
enum PngColorType {
  grayscale = 0,
  rgb = 2,
  indexed = 3,
  grayscaleAlpha = 4,
  rgba = 6,
}
```

### `PngDisposeMode`

```typescript
enum PngDisposeMode {
  none = 0,
  background = 1,
  previous = 2,
}
```

### `PngFilterType`

```typescript
enum PngFilterType {
  none = 0,
  sub = 1,
  up = 2,
  average = 3,
  paeth = 4,
}
```

---

## PNM

### `PnmFormat`

```typescript
enum PnmFormat {
  invalid = 0,
  pbm = 1,      // PBM bitmap (P1 ASCII)
  pgm2 = 2,     // PGM ASCII (P2)
  pgm5 = 3,     // PGM binary (P5)
  ppm3 = 4,     // PPM ASCII (P3)
  ppm6 = 5,     // PPM binary (P6)
  pbm4 = 6,     // PBM bitmap (P4 binary)
}
```

`PnmDecoder` recognizes P1/P2/P3/P4/P5/P6. PBM uses 1 = black and 0 = white;
binary P4 rows are packed MSB-first. Binary P5/P6 reads 16-bit big-endian
samples when `maxval > 255`. Samples are clamped to `0..maxval` and scaled to
the selected output format's range.

---

## PSD

### `PsdBlendMode`

```typescript
class PsdBlendMode {
  constructor(value: number);
  readonly value: number;
  static readonly passThrough = 0x70617373;   // 'pass'
  static readonly normal = 0x6e6f726d;        // 'norm'
  static readonly dissolve = 0x64697373;      // 'diss'
  static readonly darken = 0x6461726b;        // 'dark'
  static readonly multiply = 0x6d756c20;      // 'mul '
  static readonly colorBurn = 0x69646976;     // 'idiv'
  static readonly linearBurn = 0x6c62726e;    // 'lbrn'
  static readonly darkenColor = 0x646b436c;   // 'dkCl'
  static readonly lighten = 0x6c697465;       // 'lite'
  static readonly screen = 0x7363726e;        // 'scrn'
  static readonly colorDodge = 0x64697620;    // 'div '
  static readonly linearDodge = 0x6c646467;   // 'lddg'
  static readonly lighterColor = 0x6c67436c;  // 'lgCl'
  static readonly overlay = 0x6f766572;       // 'over'
  static readonly softLight = 0x734c6974;     // 'sLit'
  static readonly hardLight = 0x684c6974;     // 'hLit'
  static readonly vividLight = 0x764c6974;    // 'vLit'
  static readonly linearLight = 0x6c4c6974;   // 'lLit'
  static readonly pinLight = 0x704c6974;      // 'pLit'
  static readonly hardMix = 0x684d6978;       // 'hMix'
  static readonly difference = 0x64696666;    // 'diff'
  static readonly exclusion = 0x736d7564;     // 'smud'
  static readonly subtract = 0x66737562;      // 'fsub'
  static readonly divide = 0x66646976;        // 'fdiv'
  static readonly hue = 0x68756520;           // 'hue '
  static readonly saturation = 0x73617420;    // 'sat '
  static readonly color = 0x636f6c72;         // 'colr'
  static readonly luminosity = 0x6c756d20;    // 'lum '
}
```

### `PsdColorMode`

```typescript
enum PsdColorMode {
  bitmap = 0,
  grayscale = 1,
  indexed = 2,
  rgb = 3,
  cmyk = 4,
  multiChannel = 5,
  duoTone = 6,
  lab = 7,
}
```

`PsdDecoder` renders `rgb`, `grayscale`, `cmyk` and `lab`, always producing an
8-bit/channel image (16-bit input is truncated to its high byte). `bitmap`,
`indexed` and `duoTone` are rejected. The enum's numbering does not match the
PSD spec: the spec uses 7 = multichannel, 8 = duotone and 9 = Lab, while the
library uses 5/6/7. Standard Lab files (mode 9) are therefore rejected, and
the spec's multichannel mode 7 is interpreted as Lab.

### `PsdFlag`

```typescript
class PsdFlag {
  constructor(value: number);
  readonly value: number;
  static readonly transparencyProtected = 1;
  static readonly hidden = 2;
  static readonly obsolete = 4;
  static readonly photoshop5 = 8;
  static readonly pixelDataIrrelevantToAppearance = 16;
}
```

---

## PVR

### `PvrFormat`

```typescript
enum PvrFormat {
  auto = 0,
  rgb2 = 1,    // PVRTC 2bpp RGB
  rgba2 = 2,   // PVRTC 2bpp RGBA
  rgb4 = 3,    // PVRTC 4bpp RGB
  rgba4 = 4,   // PVRTC 4bpp RGBA
}
```

`PvrEncoder` uses the 4bpp PVRTC routines for every `PvrFormat` value; the
header still records the requested format, so `rgb2`/`rgba2` files are not
readable by `PvrDecoder`. `PvrDecoder` decodes PVRTC 4bpp and the uncompressed
PVR2 formats; PVRTC 2bpp, ETC and DXT are not decoded.

---

## TGA

### `TgaImageType`

```typescript
enum TgaImageType {
  none = 0,
  palette = 1,        // Color-mapped (palette-based)
  rgb = 2,            // True-color RGB
  gray = 3,           // Grayscale
  reserved4 = 4,
  reserved5 = 5,
  reserved6 = 6,
  reserved7 = 7,
  reserved8 = 8,
  paletteRle = 9,     // RLE color-mapped
  rgbRle = 10,        // RLE true-color
  grayRle = 11,       // RLE grayscale
}
```

Only `palette`, `rgb`, `gray`, `paletteRle`, `rgbRle` and `grayRle` are
decoded. `none` and `reserved4`-`reserved8` are rejected by `TgaInfo.isValid`
and `TgaDecoder.isValidFile`, and `gray`/`grayRle` must use an 8-bit pixel depth.

### `TgaImageTypeLength`

```typescript
const TgaImageTypeLength = 12;
```

---

## TIFF

### `TiffCompression`

```typescript
enum TiffCompression {
  none = 1,
  ccittRle = 2,       // CCITT RLE (Huffman)
  ccittFax3 = 3,      // CCITT Group 3 fax
  ccittFax4 = 4,      // CCITT Group 4 fax
  lzw = 5,            // LZW
  oldJpeg = 6,        // Old-style JPEG
  jpeg = 7,           // JPEG (TIFF/EP)
  zip = 8,            // Deflate/zip
  next = 32766,       // NeXT 2-bit RLE
  ccittRlew = 32771,  // CCITT RLE Word-aligned
  packBits = 32773,   // Macintosh PackBits
  thunderScan = 32809,
  it8ctpad = 32895,
  tt8lw = 32896,
  it8mp = 32897,
  it8bl = 32898,
  pixarFilm = 32908,
  pixarLog = 32909,
  deflate = 32946,    // Deflate (zlib)
  dcs = 32947,        // Kodak DCS
  jbig = 34661,       // JBIG
  sgiLog = 34676,     // SGI Log
  sgiLog24 = 34677,   // SGI Log 24-bit
  jp2000 = 34712,     // JPEG 2000
}
```

The decoder implements `none`, `ccittRle`, `ccittFax3`, `ccittFax4`, `lzw`
(including pre-libtiff-5 compatibility streams), `oldJpeg` (including strips
split across scans, decoded with box chroma upsampling), `jpeg` (including
`JPEGTables` and planar JPEG with triangle-filter chroma upsampling),
`zip`/`deflate` and `packBits` (including partial final strips). The other
values are listed for metadata but are not decoded.
See [[TIFF Internals|TIFF-Internals]] for details.

The encoder always writes `Compression = none` in strips (one page per frame,
or only the first with `singleFrame: true`).

### `TiffFormat`

```typescript
enum TiffFormat {
  invalid = 0,
  uint = 1,     // Unsigned integer
  int = 2,      // Signed integer
  float = 3,    // Floating point
}
```

### `TiffImageType`

```typescript
enum TiffImageType {
  bilevel = 0,
  gray4bit = 1,
  gray = 2,
  grayAlpha = 3,
  palette = 4,
  rgb = 5,
  rgba = 6,
  yCbCrSub = 7,
  generic = 8,
  invalid = 9,
}
```

### `TiffPhotometricType`

```typescript
enum TiffPhotometricType {
  whiteIsZero = 0, blackIsZero = 1, rgb = 2, palette = 3,
  transparencyMask = 4, cmyk = 5, yCbCr = 6, reserved7 = 7,
  cieLab = 8, iccLab = 9, ituLab = 10, logL = 11, logLuv = 12,
  colorFilterArray = 13, linearRaw = 14, depth = 15, unknown = 16,
}
```

### `TiffPhotometricTypeLength`

```typescript
const TiffPhotometricTypeLength = 17;
```

---

## WebP

### `VP8LImageTransformType`

```typescript
enum VP8LImageTransformType {
  predictor = 0,
  crossColor = 1,
  subtractGreen = 2,
  colorIndexing = 3,
}
```

### `WebPFormat`

```typescript
enum WebPFormat {
  undefined = 0,
  lossy = 1,
  lossless = 2,
  animated = 3,
}
```

### `VP8Config` Rate-Distortion Levels

`VP8Config` exposes the `method` thresholds as static constants:

```typescript
VP8Config.rdOptNone = 0;      // method < 3
VP8Config.rdOptBasic = 1;     // method 3-4
VP8Config.rdOptTrellis = 2;   // method 5
VP8Config.rdOptTrellisAll = 3; // method 6
```

---

## Image Core

### `FrameType`

```typescript
enum FrameType {
  animation = 0,
  page = 1,
  sequence = 2,
}
```

### `IccProfileCompression`

Compression of the data stored in an `IccProfile`; see
[[ICC Profiles|ICC-Profiles]] for how each format uses it.

```typescript
enum IccProfileCompression {
  none = 0,
  deflate = 1,
}
```

### `QuantizerType`

```typescript
enum QuantizerType {
  octree = 0,
  neural = 1,
  binary = 2,
}
```

See [[Quantizers|Quantizers]] for the implementations these values select.

---

## Constant Maps (Non-Enum Exports)

### Color/Format Maps

```typescript
const ChannelOrderLength: Map<ChannelOrder, number>;
const FormatToFormatType: Map<Format, FormatType>;
const FormatMaxValue: Map<Format, number>;
const FormatSize: Map<Format, number>;
```

### IFD Maps

```typescript
const IfdValueTypeSize: number[];
// [0, 1, 1, 2, 4, 8, 1, 1, 2, 4, 8, 4, 8, 4]
```

### EXIF Tag Maps

```typescript
const ExifGpsTags: Map<number, ExifTag>;
const ExifImageTags: Map<number, ExifTag>;
const ExifInteropTags: Map<number, ExifTag>;
const ExifTagNameToID: Map<string, number>;
```

### Dither Maps

```typescript
const errorDiffusionKernels: Map<DitherKernel, number[][]>;
const bayerMatrices: Map<DitherKernel, number[][]>;
```

### Pixel Constants

```typescript
const UndefinedPixel: PixelUndefined;
```

### TGA Constants

```typescript
const TgaImageTypeLength: number;
```

### TIFF Constants

```typescript
const TiffPhotometricTypeLength: number;
```

### ICO Constants

```typescript
const IcoTypeLength: number;
```

## Related Pages

- [[Types & Interfaces|Types-and-Interfaces]] -- Interfaces and option objects that use these enums.
- [[Filters|Filters]] -- Filter methods and their enum-valued options.
- [[API Overview|API-Overview]] -- Categorized export index.
- [[Examples & Cookbook|Examples-and-Cookbook]] -- Practical enum usage.

---

[[Home]] | [[Types & Interfaces|Types-and-Interfaces]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
