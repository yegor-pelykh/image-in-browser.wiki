# Filters

The `Filter` abstract class provides 35+ static image filter methods. All filters operate in-place on a `MemoryImage` and return the same image for chaining.

---

## Common Option Pattern

Most filter options extend a base pattern:

```typescript
interface FilterOptions {
  image: MemoryImage;
  maskChannel?: Channel;    // Channel to use as mask
  mask?: MemoryImage;       // Mask image
}
```

When a `mask` is provided, the filter only affects pixels where the mask channel is non-zero.

---

## Color Adjustment Filters

### `adjustColor(opt: AdjustColorOptions): MemoryImage`

Adjusts color balance, brightness, contrast, and more.

```typescript
interface AdjustColorOptions {
  image: MemoryImage;
  blacks?: Color;         // Black level adjustment
  whites?: Color;         // White level adjustment
  mids?: Color;           // Midtone adjustment
  contrast?: number;       // Contrast multiplier
  brightness?: number;     // Brightness offset
  saturation?: number;     // Saturation multiplier
  gamma?: number;          // Gamma correction
  exposure?: number;       // Exposure adjustment
  hue?: number;            // Hue shift in degrees
  amount?: number;         // Overall effect strength (0-1)
}
```

```typescript
import { Filter } from 'image-in-browser';
Filter.adjustColor({ image, brightness: 0.1, contrast: 1.2, saturation: 1.5 });
```

### `contrast(opt: ContrastOptions): MemoryImage`

Adjusts image contrast.

```typescript
interface ContrastOptions {
  image: MemoryImage;
  contrast: number;         // Contrast multiplier
  mode?: ContrastMode;      // proportional (default) or scurve
}
```

### `gamma(opt: GammaOptions): MemoryImage`

Applies gamma correction.

```typescript
interface GammaOptions {
  image: MemoryImage;
  gamma: number;            // Gamma value (e.g. 2.2)
}
```

### `scaleRgba(opt: ScaleRgbaOptions): MemoryImage`

Scales RGBA channels independently.

```typescript
interface ScaleRgbaOptions {
  image: MemoryImage;
  scale: Color;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
import { Filter, ColorFloat32 } from 'image-in-browser';
Filter.scaleRgba({ image, scale: new ColorFloat32([1.2, 1.0, 0.8, 1.0]) }); // boost red, reduce blue
```

---

## Traditional Image Filters

### `grayscale(opt: GrayscaleOptions): MemoryImage`

Converts to grayscale using luminance weights.

```typescript
interface GrayscaleOptions {
  image: MemoryImage;
}
```

### `sepia(opt: SepiaOptions): MemoryImage`

Applies sepia tone.

```typescript
interface SepiaOptions {
  image: MemoryImage;
  amount?: number;          // 0.0 - 1.0 (default: 1.0)
}
```

### `invert(opt: InvertOptions): MemoryImage`

Inverts all color channels.

```typescript
interface InvertOptions {
  image: MemoryImage;
}
```

### `solarize(opt: SolarizeOptions): MemoryImage`

Solarizes highlights or shadows.

```typescript
interface SolarizeOptions {
  image: MemoryImage;
  threshold?: number;       // Threshold value
  mode?: SolarizeMode;      // highlights or shadows
}
```

### `monochrome(opt: MonochromeOptions): MemoryImage`

Converts to black and white using a threshold.

```typescript
interface MonochromeOptions {
  image: MemoryImage;
  color?: Color;            // Color for "white" areas
  threshold?: number;       // In normalized range (default: 0.5)
  amount?: number;          // Blend amount (0-1)
}
```

### `normalize(opt: NormalizeOptions): MemoryImage`

Normalizes the image histogram to use the full dynamic range.

```typescript
interface NormalizeOptions {
  image: MemoryImage;
  min?: number;             // Target dark value (default: 0)
  max?: number;             // Target bright value (default: maxChannelValue)
}
```

### `luminanceThreshold(opt: LuminanceThresholdOptions): MemoryImage`

Thresholds based on luminance.

```typescript
interface LuminanceThresholdOptions {
  image: MemoryImage;
  threshold?: number;       // 0-1 luminance threshold
  outputColor?: boolean;    // Output as black/white or keep original color
  amount?: number;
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
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `convolution(opt: ConvolutionOptions): MemoryImage`

Applies a custom 3x3 or larger convolution kernel.

```typescript
interface ConvolutionOptions {
  image: MemoryImage;
  filter: number[];         // Flattened convolution kernel
  div?: number;             // Divisor (default: sum of filter values)
  offset?: number;          // Added to result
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
}
```

### `sobel(opt: SobelOptions): MemoryImage`

Applies Sobel edge detection.

```typescript
interface SobelOptions {
  image: MemoryImage;
  amount?: number;          // Effect strength
}
```

### `edgeGlow(opt: EdgeGlowOptions): MemoryImage`

Edge detection with glow effect.

```typescript
interface EdgeGlowOptions {
  image: MemoryImage;
  amount?: number;
}
```

---

## Distortion Filters

### `bulgeDistortion(opt: BulgeDistortionOptions): MemoryImage`

Bulge/pinch distortion centered on a point.

```typescript
interface BulgeDistortionOptions {
  image: MemoryImage;
  center?: Point;           // Distortion center (default: image center)
  radius?: number;          // Effect radius
  scale?: number;           // Distortion strength (positive = bulge, negative = pinch)
}
```

### `stretchDistortion(opt: StretchDistortionOptions): MemoryImage`

Stretch/shrink distortion.

```typescript
interface StretchDistortionOptions {
  image: MemoryImage;
  center?: Point;
  amount?: number;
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
  type?: NoiseType;         // gaussian, uniform, saltAndPepper, poisson, rice
  seed?: number;            // Random seed for reproducibility
  channels?: Channel[];     // Channels to affect (default: all)
}
```

### `ditherImage(opt: DitherImageOptions): MemoryImage`

Applies dithering to an image.

```typescript
interface DitherImageOptions {
  image: MemoryImage;
  kernel?: DitherKernel;   // Dither algorithm
  serpentine?: boolean;      // Serpentine scan mode
}
```

→ See [[Enums Reference|Enums-Reference]] for `DitherKernel` values.

---

## Special Effects

### `vignette(opt: VignetteOptions): MemoryImage`

Darkens image edges.

```typescript
interface VignetteOptions {
  image: MemoryImage;
  start?: number;           // Start radius (0-1, where vignette begins)
  end?: number;             // End radius (0-1, where vignette is strongest)
  amount?: number;          // Effect strength
  color?: Color;            // Vignette color (default: black)
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

### `dropShadow(opt: DropShadowOptions): MemoryImage`

Adds a drop shadow to non-transparent pixels.

```typescript
interface DropShadowOptions {
  image: MemoryImage;
  hShadow: number;          // Horizontal offset
  vShadow: number;          // Vertical offset
  blur: number;             // Shadow blur radius
  shadowColor?: Color;      // Shadow color
}
```

### `chromaticAberration(opt: ChromaticAberrationOptions): MemoryImage`

Simulates chromatic aberration.

```typescript
interface ChromaticAberrationOptions {
  image: MemoryImage;
  shift?: number;           // Pixel shift amount
  direction?: number;       // Shift direction
}
```

### `sketch(opt: SketchOptions): MemoryImage`

Pencil sketch effect.

```typescript
interface SketchOptions {
  image: MemoryImage;
  amount?: number;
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
  size?: number;            // Hexagon size
  amount?: number;
  channels?: Channel[];
}
```

### `colorHalftone(opt: ColorHalftone): MemoryImage`

CMYK-style halftone effect.

```typescript
interface ColorHalftone {
  image: MemoryImage;
  amount?: number;
  radius?: number;
  channels?: Channel[];
}
```

### `dotScreen(opt: DotScreenOptions): MemoryImage`

Dot screen halftone effect.

```typescript
interface DotScreenOptions {
  image: MemoryImage;
  angle?: number;
  size?: number;
  center?: Point;
}
```

---

## Copy/Passthrough Filters

### `copyImageChannels(opt: CopyImageChannelsOptions): MemoryImage`

Copies specific channels from source to destination.

```typescript
interface CopyImageChannelsOptions {
  image: MemoryImage;       // Destination
  from: MemoryImage;        // Source
  red?: boolean;
  green?: boolean;
  blue?: boolean;
  alpha?: boolean;
  scaled?: boolean;
}
```

---

## Specialized Filters

### `billboard(opt: BillboardOptions): MemoryImage`

Billboard (spherical projection) effect.

```typescript
interface BillboardOptions {
  image: MemoryImage;
  amount?: number;
}
```

### `bleachBypass(opt: BleachBypassOptions): MemoryImage`

Bleach bypass film look (desaturated, high contrast).

```typescript
interface BleachBypassOptions {
  image: MemoryImage;
  amount?: number;
}
```

### `bumpToNormal(opt: BumpToNormalOptions): MemoryImage`

Converts a heightmap/bump map to a normal map.

```typescript
interface BumpToNormalOptions {
  image: MemoryImage;
  strength?: number;
}
```

### `colorOffset(opt: ColorOffsetOptions): MemoryImage`

Offsets color channels.

```typescript
interface ColorOffsetOptions {
  image: MemoryImage;
  red?: Point;              // Offset for red channel
  green?: Point;            // Offset for green channel
  blue?: Point;             // Offset for blue channel
}
```

### `hdrToLdr(opt: HdrToLdrOptions): MemoryImage`

Converts HDR image to LDR using tone mapping.

```typescript
interface HdrToLdrOptions {
  image: MemoryImage;
  exposure?: number;
  gamma?: number;
}
```

### `reinhardToneMap(opt: ReinhardToneMapOptions): MemoryImage`

Reinhard tone mapping for HDR images.

```typescript
interface ReinhardToneMapOptions {
  image: MemoryImage;
}
```

### `remapColors(opt: RemapColorsOptions): MemoryImage`

Remaps colors through a mapping table.

```typescript
interface RemapColorsOptions {
  image: MemoryImage;
  red?: Map<number, number>;
  green?: Map<number, number>;
  blue?: Map<number, number>;
  alpha?: Map<number, number>;
}
```

### `histogramEqualization(opt: HistogramEqualizationOptions): MemoryImage`

Equalizes the image histogram.

```typescript
interface HistogramEqualizationOptions {
  image: MemoryImage;
  mode?: HistogramEqualizeMode;  // grayscale or color
}
```

### `histogramStretch(opt: HistogramStretchOptions): MemoryImage`

Stretches the histogram.

```typescript
interface HistogramStretchOptions {
  image: MemoryImage;
}
```

---

## Quantize

```typescript
interface QuantizeOptions {
  image: MemoryImage;
  numberOfColors?: number;
  method?: QuantizeMethod;
  dither?: DitherKernel;
  serpentine?: boolean;
}
```

---

## Separable Convolution

```typescript
interface SeparableConvolutionOptions {
  image: MemoryImage;
  kernel: SeparableKernel;
}
```

→ See [[Enums Reference|Enums-Reference]] for related enums.

---

[[Home]] | [[Drawing|Drawing]] | [[Transform|Transform]] | [[API Overview|API-Overview]]
