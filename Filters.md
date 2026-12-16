# Filters

The `Filter` abstract class provides 40+ static image filter methods. Most
filters modify the image in place and return the same `MemoryImage` for
chaining. Most filters that do work on a paletted image first expand it to a
new, non-indexed image and leave the input unchanged, but `reinhardToneMap`
edits the input directly, and no-op early returns (for example `amount: 0` or
`contrast: 100`) return the original image before palette expansion.
These groups return a **new** image instead:

| Filter | Result |
|--------|--------|
| `ditherImage`, `ditherImageBayer`, `quantize` | A new palette-indexed `MemoryImage` (1 channel + palette); the input is not modified |
| `dropShadow` | A new image (RGBA) with the original composited over the generated shadow |
| `bumpToNormal` | A new image holding the normal map |
| `hdrToLdr` | A new 8-bit image holding the tone-mapped result |

---

## Common Option Pattern

Most filter option objects include these fields (there is no single shared
exported base interface):

```typescript
interface CommonFilterOptions {
  image: MemoryImage;
  maskChannel?: Channel;    // Channel to use as mask (default: Channel.luminance)
  mask?: MemoryImage;       // Mask image
}
```

When a `mask` is provided, its `maskChannel` value normally acts as a
normalized blend weight (0 leaves the pixel unchanged, 1 applies the full
effect), not a binary on/off switch. (`bleachBypass` currently blends with
`amount` rather than the mask-weighted amount in its masked branch.)

Several filters that average or blend colors also accept:

```typescript
linearBlend?: boolean;      // Average/blend in linear light instead of sRGB
```

This is slower because it works on a float32 copy, but it keeps soft edges from
looking dark. It is available on `gaussianBlur`, `smooth`, `pixelate`,
`bulgeDistortion`, `stretchDistortion`, `vignette` and `separableConvolution`.
The dither, quantize, contrast and tone-mapping filters always work on the
stored values. See [[Linear Light|Linear-Light]] for the rationale and trade-offs.

---

## Color Adjustment Filters

### `adjustColor(opt: AdjustColorOptions): MemoryImage`

Adjusts color balance, brightness, contrast, saturation and more, all in one pass.

```typescript
interface AdjustColorOptions {
  image: MemoryImage;
  blacks?: Color;         // Black level adjustment
  whites?: Color;         // White level adjustment
  mids?: Color;           // Midtone adjustment
  contrast?: number;      // Contrast multiplier, 0-2 (default: 1)
  saturation?: number;    // Saturation multiplier (default: 1)
  brightness?: number;    // Brightness multiplier (default: 1)
  gamma?: number;         // Gamma exponent (default: 1)
  exposure?: number;      // Exposure adjustment in stops, clamped to 0-1000 before 2 ** exposure (0 = no change)
  hue?: number;           // Hue shift in degrees (default: 0)
  amount?: number;        // Blend with the original, clamped to 0-1000 (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter } from 'image-in-browser';
Filter.adjustColor({ image, brightness: 1.1, contrast: 1.2, saturation: 1.5 });
```

### `contrast(opt: ContrastOptions): MemoryImage`

Adjusts image contrast. `100` is the neutral value and returns the image
unchanged; values above 100 increase contrast (proportional mode scales by
`(contrast / 100)^2`) and values below 100 decrease it. The input is not
clamped to 0-100.

```typescript
interface ContrastOptions {
  image: MemoryImage;
  contrast: number;         // 100 = no change; no 0-100 clamp
  mode?: ContrastMode;      // proportional (default) or scurve
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
Filter.contrast({ image, contrast: 150 });
```

### `gamma(opt: GammaOptions): MemoryImage`

Applies gamma correction.

```typescript
interface GammaOptions {
  image: MemoryImage;
  gamma: number;            // Gamma exponent (e.g. 2.2)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `scaleRgba(opt: ScaleRgbaOptions): MemoryImage`

Scales RGBA channels independently.

```typescript
interface ScaleRgbaOptions {
  image: MemoryImage;
  scale: Color;             // Per-channel multipliers
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter, ColorFloat32 } from 'image-in-browser';
Filter.scaleRgba({ image, scale: ColorFloat32.rgba(1.2, 1.0, 0.8, 1.0) }); // boost red, reduce blue
```

---

## Traditional Image Filters

### `grayscale(opt: GrayscaleOptions): MemoryImage`

Converts to grayscale using luminance weights.

```typescript
interface GrayscaleOptions {
  image: MemoryImage;
  amount?: number;          // Blend amount 0-1 (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `sepia(opt: SepiaOptions): MemoryImage`

Applies sepia tone.

```typescript
interface SepiaOptions {
  image: MemoryImage;
  amount?: number;          // 0.0 - 1.0 (default: 1.0)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `invert(opt: InvertOptions): MemoryImage`

Inverts all color channels.

```typescript
interface InvertOptions {
  image: MemoryImage;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `solarize(opt: SolarizeOptions): MemoryImage`

Solarizes highlights or shadows. `threshold` is on a 0-255 scale. This filter
does not take a mask.

```typescript
interface SolarizeOptions {
  image: MemoryImage;
  threshold: number;        // 0-255
  mode?: SolarizeMode;      // highlights (default) or shadows
}
```

### `monochrome(opt: MonochromeOptions): MemoryImage`

Maps luminance through a black to `color` (midtones) to white gradient. `color`
is the midtone tint color, not the color of white areas (default approximately
`(0.45, 0.6, 0.3)`).

```typescript
interface MonochromeOptions {
  image: MemoryImage;
  color?: Color;            // Midtone color
  amount?: number;          // Blend amount 0-1 (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `normalize(opt: NormalizeOptions): MemoryImage`

Linearly rescales all channel values (including alpha) from the image's global
minimum/maximum channel values to the inclusive `[min, max]` target range; it
does not build a histogram. If `min > max` the endpoints are swapped, and if
all channel values are equal the image is returned unchanged. Both `min` and
`max` are required.

```typescript
interface NormalizeOptions {
  image: MemoryImage;
  min: number;              // Target dark value
  max: number;              // Target bright value
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `luminanceThreshold(opt: LuminanceThresholdOptions): MemoryImage`

Thresholds based on luminance.

```typescript
interface LuminanceThresholdOptions {
  image: MemoryImage;
  threshold?: number;       // 0-1 luminance threshold (default: 0.5)
  outputColor?: boolean;    // Keep the original color in the bright areas (default: false)
  amount?: number;          // Blend amount (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Blur & Sharpen Filters

### `gaussianBlur(opt: GaussianBlurOptions): MemoryImage`

Applies Gaussian blur.

```typescript
interface GaussianBlurOptions {
  image: MemoryImage;
  radius: number;           // Blur radius in pixels
  linearBlend?: boolean;    // Average in linear light
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter } from 'image-in-browser';
Filter.gaussianBlur({ image, radius: 5 });
```

### `smooth(opt: SmoothOptions): MemoryImage`

Applies a simple smoothing/blur filter.

```typescript
interface SmoothOptions {
  image: MemoryImage;
  weight: number;           // Smoothing strength (required)
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `convolution(opt: ConvolutionOptions): MemoryImage`

Applies a custom 3x3 convolution kernel.

```typescript
interface ConvolutionOptions {
  image: MemoryImage;
  filter: number[];         // Flattened 3x3 convolution kernel
  div?: number;             // Divisor (default: 1)
  offset?: number;          // Added to result (default: 0)
  amount?: number;          // Blend amount (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter } from 'image-in-browser';

// Sharpen kernel
Filter.convolution({
  image,
  filter: [0, -1, 0, -1, 5, -1, 0, -1, 0],
});
```

### `emboss(opt: EmbossOptions): MemoryImage`

Applies emboss effect.

```typescript
interface EmbossOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `sobel(opt: SobelOptions): MemoryImage`

Applies Sobel edge detection.

```typescript
interface SobelOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `edgeGlow(opt: EdgeGlowOptions): MemoryImage`

Edge detection with glow effect.

```typescript
interface EdgeGlowOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Distortion Filters

### `bulgeDistortion(opt: BulgeDistortionOptions): MemoryImage`

Bulge/pinch distortion centered on a point.

```typescript
interface BulgeDistortionOptions {
  image: MemoryImage;
  centerX?: number;         // Default: image center
  centerY?: number;
  radius?: number;          // Default: half the smaller dimension
  scale?: number;           // Strength, positive = bulge (default: 0.5)
  interpolation?: Interpolation; // Default: nearest
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `stretchDistortion(opt: StretchDistortionOptions): MemoryImage`

Stretch/shrink distortion.

```typescript
interface StretchDistortionOptions {
  image: MemoryImage;
  centerX?: number;         // Default: image center
  centerY?: number;
  interpolation?: Interpolation; // Default: nearest
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Noise & Dither Filters

### `noise(opt: NoiseOptions): MemoryImage`

Adds noise to the image.

```typescript
interface NoiseOptions {
  image: MemoryImage;
  sigma: number;            // Noise strength
  type?: NoiseType;         // gaussian (default), uniform, saltAndPepper, poisson, rice
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `ditherImage(opt: DitherImageOptions): MemoryImage`

Dithers the image and returns a **new palette-indexed** image. Error-diffusion
kernels propagate quantization error to neighbors; ordered Bayer kernels use a
fixed threshold matrix.

```typescript
interface DitherImageBayerOptions {
  image: MemoryImage;
  quantizer?: Quantizer;    // Default: new NeuralQuantizer(image)
  kernel?: DitherKernel;    // Default: bayer4x4
  strength?: number;        // Bayer threshold strength (default: 1)
}

interface DitherImageOptions extends DitherImageBayerOptions {
  kernel?: DitherKernel;    // Default: floydSteinberg
  serpentine?: boolean;     // Overrides scanOrder with serpentine (default: false)
  scanOrder?: DitherScanOrder; // Default: zigzag
}
```

```typescript
import { Filter, DitherKernel } from 'image-in-browser';

const indexed = Filter.ditherImage({ image, kernel: DitherKernel.floydSteinberg });
```

> [!NOTE]
> `serpentine: true` takes precedence over `scanOrder`. The default scan order
> is `DitherScanOrder.zigzag`, which spreads the error along both axes.

### `ditherImageBayer(opt: DitherImageBayerOptions): MemoryImage`

Dithers with an ordered Bayer matrix and returns a **new palette-indexed**
image. The pattern is position-based, so it is deterministic and does not
propagate error.

```typescript
import { Filter, DitherKernel } from 'image-in-browser';

const indexed = Filter.ditherImageBayer({
  image,
  kernel: DitherKernel.bayer8x8,
  strength: 1,
});
```

→ See [[Enums Reference|Enums-Reference]] for `DitherKernel` and `DitherScanOrder` values.

---

## Special Effects

### `vignette(opt: VignetteOptions): MemoryImage`

Darkens image edges.

```typescript
interface VignetteOptions {
  image: MemoryImage;
  start?: number;           // Start radius 0-1 (default: 0.3)
  end?: number;             // End radius 0-1 (default: 0.85)
  amount?: number;          // Effect strength (default: 0.9)
  color?: Color;            // Vignette color (default: black)
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `dropShadow(opt: DropShadowOptions): MemoryImage`

Adds a drop shadow to non-transparent pixels. Returns a **new** 4-channel image
and does not modify the input. This filter does not take a mask.

```typescript
interface DropShadowOptions {
  image: MemoryImage;
  hShadow: number;          // Horizontal offset
  vShadow: number;          // Vertical offset
  blur: number;             // Shadow blur radius
  shadowColor?: Color;      // Default: 50% black
}
```

### `chromaticAberration(opt: ChromaticAberrationOptions): MemoryImage`

Simulates chromatic aberration by shifting the red and blue channels in
opposite directions.

```typescript
interface ChromaticAberrationOptions {
  image: MemoryImage;
  shift?: number;           // Pixel shift (default: 5)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `sketch(opt: SketchOptions): MemoryImage`

Pencil sketch effect.

```typescript
interface SketchOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Pixelation & Halftone

### `pixelate(opt: PixelateOptions): MemoryImage`

Pixelates the image into blocks.

```typescript
interface PixelateOptions {
  image: MemoryImage;
  size: number;             // Pixel block size
  mode?: PixelateMode;      // upperLeft (default) or average
  amount?: number;          // Blend amount (default: 1)
  linearBlend?: boolean;    // Average blocks in linear light
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter, PixelateMode } from 'image-in-browser';
Filter.pixelate({ image, size: 10, mode: PixelateMode.average });
```

### `hexagonPixelate(opt: HexagonPixelateOptions): MemoryImage`

Pixelates into hexagons.

```typescript
interface HexagonPixelateOptions {
  image: MemoryImage;
  centerX?: number;         // Grid origin in pixels (default: about 0.5)
  centerY?: number;
  size?: number;            // Hexagon size (default: 5)
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `colorHalftone(opt: ColorHalftone): MemoryImage`

CMYK-style halftone effect.

```typescript
interface ColorHalftone {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  centerX?: number;         // Default: image center
  centerY?: number;
  angle?: number;           // Pattern angle (default: 1)
  size?: number;            // Dot size (default: 5)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `dotScreen(opt: DotScreenOptions): MemoryImage`

Dot screen halftone effect.

```typescript
interface DotScreenOptions {
  image: MemoryImage;
  angle?: number;           // Pattern angle in degrees (default: 180)
  size?: number;            // Dot size (default: 5.75)
  centerX?: number;         // Default: image center
  centerY?: number;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Copy/Passthrough Filters

### `copyImageChannels(opt: CopyImageChannelsOptions): MemoryImage`

Copies selected channels of `from` into `image`, optionally scaling between
different sizes.

```typescript
interface CopyImageChannelsOptions {
  image: MemoryImage;       // Destination
  from: MemoryImage;        // Source
  red?: Channel;            // Source channel for destination red; omitted leaves destination red unchanged
  green?: Channel;          // Same omitted-means-unchanged rule
  blue?: Channel;
  alpha?: Channel;
  scaled?: boolean;         // Resample from across destination dimensions (default: false)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Specialized Filters

### `billboard(opt: BillboardOptions): MemoryImage`

Billboard (spherical projection) effect.

```typescript
interface BillboardOptions {
  image: MemoryImage;
  grid?: number;            // Grid size (default: 10)
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `bleachBypass(opt: BleachBypassOptions): MemoryImage`

Bleach bypass film look (desaturated, high contrast).

```typescript
interface BleachBypassOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength (default: 1)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `bumpToNormal(opt: BumpToNormalOptions): MemoryImage`

Converts a heightmap/bump map to a normal map. Returns a **new** image and does
not modify the input.

```typescript
interface BumpToNormalOptions {
  image: MemoryImage;
  strength?: number;        // Default: 2
}
```

### `colorOffset(opt: ColorOffsetOptions): MemoryImage`

Offsets color channels by adding a constant.

```typescript
interface ColorOffsetOptions {
  image: MemoryImage;
  red?: number;             // Offset for red channel
  green?: number;           // Offset for green channel
  blue?: number;            // Offset for blue channel
  alpha?: number;           // Offset for alpha channel
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `hdrToLdr(opt: HdrToLdrOptions): MemoryImage`

Converts an HDR image to an 8-bit image using exposure and gamma. Returns a
**new** image and does not modify the input. This filter does not take a mask.

```typescript
interface HdrToLdrOptions {
  image: MemoryImage;
  exposure?: number;        // Exposure level; omitted means simple clamping
}
```

### `reinhardToneMap(opt: ReinhardToneMapOptions): MemoryImage`

Reinhard tone mapping for HDR images, applied in place.

```typescript
interface ReinhardToneMapOptions {
  image: MemoryImage;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `remapColors(opt: RemapColorsOptions): MemoryImage`

Remaps color channels from other channels of the same pixel. This filter does
not take a mask.

```typescript
interface RemapColorsOptions {
  image: MemoryImage;
  red?: Channel;            // Source channel for red (default: Channel.red)
  green?: Channel;
  blue?: Channel;
  alpha?: Channel;
}
```

### `histogramEqualization(opt: HistogramEqualizationOptions): MemoryImage`

Equalizes the image histogram. Paletted, floating-point, or fewer-than-3-channel
inputs are converted first, in which case a new image is returned.

```typescript
interface HistogramEqualizationOptions {
  image: MemoryImage;
  mode?: HistogramEqualizeMode;  // grayscale (default) or color
  outputRangeMin?: number;       // Default: 0
  outputRangeMax?: number;       // Default: maxChannelValue
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `histogramStretch(opt: HistogramStretchOptions): MemoryImage`

Stretches the histogram, optionally clipping a ratio from both ends. Paletted,
floating-point, or fewer-than-3-channel inputs are converted first, in which
case a new image is returned.

```typescript
interface HistogramStretchOptions {
  image: MemoryImage;
  mode?: HistogramEqualizeMode;  // grayscale (default) or color
  outputRangeMin?: number;       // Default: 0
  outputRangeMax?: number;       // Default: maxChannelValue
  stretchClipRatio?: number;     // Clip ratio from both ends (default: 0.015)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## Quantize

### `quantize(opt: QuantizeOptions): MemoryImage`

Reduces the image to a palette. Returns a **new palette-indexed** image and does
not modify the input.

```typescript
interface QuantizeOptions {
  image: MemoryImage;
  numberOfColors?: number;       // Default: 256
  method?: QuantizeMethod;       // Default: neuralNet
  dither?: DitherKernel;         // Default: none
  ditherSerpentine?: boolean;    // Default: false
  ditherScanOrder?: DitherScanOrder;
  ditherStrength?: number;       // Default: 1
}
```

```typescript
import { Filter, QuantizeMethod, DitherKernel } from 'image-in-browser';

const indexed = Filter.quantize({
  image,
  numberOfColors: 64,
  method: QuantizeMethod.octree,
  dither: DitherKernel.floydSteinberg,
});
```

`quantize` is implemented on top of `ditherImage`. `method: octree` or a color
count below 4 selects `OctreeQuantizer` (the `< 4` condition wins even for
`binary`); otherwise `binary` uses `BinaryQuantizer` and `neuralNet` uses
`NeuralQuantizer`. Its default scan order is `raster` (unlike `ditherImage`'s
`zigzag`), and `ditherScanOrder` takes precedence over `ditherSerpentine`.

---

## Separable Convolution

### `separableConvolution(opt: SeparableConvolutionOptions): MemoryImage`

```typescript
interface SeparableConvolutionOptions {
  image: MemoryImage;
  kernel: SeparableKernel;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

→ See [[Enums Reference|Enums-Reference]] for related enums and [[Quantizers|Quantizers]] for the quantizer implementations.

## Related Pages

- [[Drawing|Drawing]] -- 2D primitives and compositing.
- [[Transform|Transform]] -- Crop, resize, rotate and canvas operations.
- [[Linear Light|Linear-Light]] -- Why `linearBlend` changes averaging.
- [[Quantizers|Quantizers]] -- Quantizer implementations behind `quantize`.

---

[[Home]] | [[Drawing|Drawing]] | [[Transform|Transform]] | [[API Overview|API-Overview]]
