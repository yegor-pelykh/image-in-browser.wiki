# Linear Light

Why `linearBlend` exists, what it changes, and which filters, transforms and
drawing operations support it.

---

## The Problem with Averaging sRGB Values

Stored pixel values are usually sRGB-encoded. The encoding is not linear: half
the stored value is only about a fifth of the light. Averaging stored values is
therefore not the same as averaging light. Blurring a bright edge into a dark
one with plain sRGB averages produces a darker edge than a physical mixture
would.

`linearBlend: true` makes operations that average or blend colors:

1. convert the sRGB channels of the working image to linear light,
2. perform the averaging/blending there,
3. convert the result back to sRGB.

Alpha is coverage, not color, so it is copied through unchanged.

```typescript
// sRGB averaging: the bright side is underrepresented
Filter.gaussianBlur({ image, radius: 8 });

// Linear-light averaging: keeps the total light of the mix
Filter.gaussianBlur({ image, radius: 8, linearBlend: true });
```

---

## Transfer Function

The same sRGB transfer function is available directly:

```typescript
import { ColorUtils } from 'image-in-browser';

ColorUtils.srgbToLinear(c: number): number;
ColorUtils.linearToSrgb(c: number): number;

const linear = ColorUtils.srgbToLinear(0.5);  // 0.21404114
const srgb = ColorUtils.linearToSrgb(linear); // 0.5
```

Both take and return **normalized** channel values (0.0-1.0). Values outside the
range are extended and negative values are mirrored. Internally the library uses
a float32 working copy of the image, which is why `linearBlend` is slower and
uses more memory than the default path. The full `ColorUtils` API is documented
in [[Color|Color]].

---

## Alpha-Weighted Sampling

Independently of `linearBlend`, bilinear and bicubic sampling weight their taps
by alpha. Without that, RGB values hidden under fully transparent pixels would
bleed into visible edges and create dark or colored fringes.

This applies to:

- `MemoryImage.getPixelInterpolate`, `getPixelLinear`, `getPixelCubic`
  (see [[MemoryImage|MemoryImage]])
- `Transform.copyResize`, `resize`, `copyRotate`, `copyRectify`,
  `copyResizeCropSquare` and the downscale fast paths
- filters that resample directly via `MemoryImage.getPixelInterpolate`
  (`bulgeDistortion`, `stretchDistortion`)

Alpha weighting is always on; there is no option to disable it.

---

## Filters

These filter options have `linearBlend?: boolean` (the full filter API is in
[[Filters|Filters]]):

| Filter | What is averaged |
|--------|------------------|
| `gaussianBlur` | Blur taps |
| `smooth` | Smoothing taps |
| `pixelate` | Block average (`PixelateMode.average`) |
| `bulgeDistortion` | Interpolated source colors |
| `stretchDistortion` | Interpolated source colors |
| `vignette` | Vignette color blend |
| `separableConvolution` | Kernel taps |

```typescript
Filter.pixelate({
  image,
  size: 16,
  mode: PixelateMode.average,
  linearBlend: true,
});
```

Filters that do not average colors (`ditherImage`, `ditherImageBayer`,
`quantize`, `contrast`, the tone-mapping filters) have no `linearBlend` option.

---

## Transforms

These accept `linearBlend` (see [[Transform|Transform]] for the full option
sets):

- `copyResize` / `resize`
- `copyRotate`
- `copyRectify`
- `copyResizeCropSquare`

```typescript
const resized = Transform.copyResize({
  image,
  width: 1600,
  maintainAspect: true,
  interpolation: Interpolation.cubic,
  linearBlend: true,
});
```

> [!NOTE]
> `linearBlend` has no effect with `Interpolation.nearest`: nearest sampling
> picks one pixel rather than averaging several.

---

## Drawing

Drawing operations that blend partly transparent pixels accept `linearBlend`
(see [[Drawing|Drawing]] for signatures):

- `drawLine`, `drawCircle`, `drawPixel`, `drawPolygon`, `drawRect`
- `fillCircle`, `fillPolygon`
- `compositeImage`

```typescript
Draw.compositeImage({
  dst: background,
  src: overlay,
  blend: BlendMode.alpha,
  linearBlend: true,
});
```

The flat `fill`/`fillRect` operations have no blend mode and no `linearBlend`
option (`fillRect` still has its own `alphaBlend` flag). `maskFlood` does not
draw at all.

---

## Performance and When to Use It

`linearBlend` is slower and uses more memory. Filters and transforms use a
float32 working copy of the image; drawing converts the colors involved per
pixel. Use it when:

- blurring, downscaling or compositing images with strong contrast or
  transparency,
- output fidelity matters more than speed,
- the image is photographic or has soft edges.

Skip it when:

- using `Interpolation.nearest`, pixel art or indexed images,
- doing many small operations in a loop where the conversion cost dominates,
- working on very large images under tight memory limits.

## Related Pages

- [[Filters|Filters]] -- Filters with a `linearBlend` option.
- [[Transform|Transform]] -- Resampling and interpolation options.
- [[Drawing|Drawing]] -- Linear-light compositing.
- [[Color|Color]] -- `ColorUtils.srgbToLinear` and `linearToSrgb`.

---

[[Home]] | [[Filters|Filters]] | [[Transform|Transform]] | [[Drawing|Drawing]]
