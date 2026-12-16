# Drawing

The `Draw` abstract class provides static methods for drawing 2D primitives on `MemoryImage` instances. Most operations support configurable blend modes, alpha channels, optional linear-light blending, and masking (exceptions are noted below). Drawing methods modify the destination image in place and return it, except `maskFlood`, which returns a `Uint8Array` mask. `compositeImage` returns a new, non-indexed image when `dst` has a palette and `blend !== BlendMode.direct` (leaving the original `dst` unchanged); with `direct` blend it writes into the paletted destination.

---

## BlendMode Enum

```typescript
enum BlendMode {
  direct = 0,
  alpha = 1,
  lighten = 2,
  screen = 3,
  dodge = 4,
  addition = 5,
  darken = 6,
  multiply = 7,
  burn = 8,
  overlay = 9,
  softLight = 10,
  hardLight = 11,
  difference = 12,
  subtract = 13,
  divide = 14,
}
```

| Blend Mode | Description |
|------------|-------------|
| `direct` | Direct replacement (no blending) |
| `alpha` | Standard alpha blending |
| `lighten` | `max(src, dst)` per channel |
| `screen` | `1 - (1-a)*(1-b)` |
| `dodge` | Brightens base color |
| `addition` | Additive blending |
| `darken` | `min(src, dst)` per channel |
| `multiply` | Multiplicative blending |
| `burn` | Darkens base color |
| `overlay` | Combines multiply and screen |
| `softLight` | Softer version of overlay |
| `hardLight` | Harder version of overlay |
| `difference` | Absolute difference |
| `subtract` | Subtractive blending |
| `divide` | Divisive blending |

Default blend mode for most operations is `alpha`.

---

## CircleQuadrant Enum

```typescript
enum CircleQuadrant {
  topLeft = 1,
  topRight = 2,
  bottomLeft = 4,
  bottomRight = 8,
  all = 15,
}
```

Bitmask flags for selecting which quadrants of a circle to draw. The enum is
exported, but the public `Draw.drawCircle`/`fillCircle` options do not currently
expose it; it is used internally by the antialiased circle routine.

---

## Draw Methods

All methods return `MemoryImage` (usually the same image, for chaining;
`compositeImage` may return a new image as noted above), except `maskFlood`,
which returns a `Uint8Array`.

### `drawLine(opt: DrawLineOptions): MemoryImage`

Draws a line segment.

```typescript
interface DrawLineOptions {
  image: MemoryImage;
  line: Line;
  color: Color;
  antialias?: boolean;
  thickness?: number;
  blend?: BlendMode;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

#### Example

```typescript
import { Draw, Line, ColorRgba8 } from 'image-in-browser';

Draw.drawLine({
  image,
  line: new Line(0, 0, 100, 50),
  color: new ColorRgba8(255, 0, 0, 255),
  thickness: 2,
  antialias: true,
});
```

---

### `drawCircle(opt: DrawCircleOptions): MemoryImage`

Draws the outline of a circle. The outline is one pixel wide; there is no
`thickness` option.

```typescript
interface DrawCircleOptions {
  image: MemoryImage;
  center: Point;
  radius: number;
  color: Color;
  antialias?: boolean;
  blend?: BlendMode;
  linearBlend?: boolean;
  mask?: MemoryImage;
  maskChannel?: Channel;
}
```

```typescript
Draw.drawCircle({
  image,
  center: new Point(100, 100),
  radius: 50,
  color: blue,
  antialias: true,
});
```

---

### `drawPixel(opt: DrawPixelOptions): MemoryImage`

Draws a single pixel with optional blending and masking. Masking and blending are bypassed when `blend` is `BlendMode.direct` or the destination has a palette (the pixel is set directly).

```typescript
interface DrawPixelOptions {
  image: MemoryImage;
  pos: Point;
  color: Color;
  filter?: Color;          // Filter color to apply
  alpha?: number;
  blend?: BlendMode;
  linearBlend?: boolean;
  mask?: MemoryImage;
  maskChannel?: Channel;
}
```

---

### `drawPolygon(opt: DrawPolygonOptions): MemoryImage`

Draws a closed polygon outline.

```typescript
interface DrawPolygonOptions {
  image: MemoryImage;
  vertices: Point[];
  color: Color;
  antialias?: boolean;
  thickness?: number;
  blend?: BlendMode;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
const triangle = [
  new Point(50, 10),
  new Point(10, 90),
  new Point(90, 90),
];
Draw.drawPolygon({ image, vertices: triangle, color: red });
```

---

### `drawRect(opt: DrawRectOptions): MemoryImage`

Draws a rectangle outline. Straight edges (and default square corners) are not
antialiased; rounded corners are drawn with the antialiased circle routine.
`thickness` is ignored when `radius > 0`.

```typescript
interface DrawRectOptions {
  image: MemoryImage;
  rect: Rectangle;
  color: Color;
  thickness?: number;
  radius?: number;         // Rounded corners radius
  blend?: BlendMode;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

```typescript
Draw.drawRect({
  image,
  rect: Rectangle.fromXYWH(10, 10, 200, 100),
  color: green,
  thickness: 3,
  radius: 8,            // rounded corners
});
```

---

### `fill(opt: FillOptions): MemoryImage`

Fills the entire image with a color.

```typescript
interface FillOptions {
  image: MemoryImage;
  color: Color;
  maskChannel?: Channel.luminance;
  mask?: MemoryImage;
}
```

---

### `fillCircle(opt: FillCircleOptions): MemoryImage`

Fills a circle.

```typescript
interface FillCircleOptions {
  image: MemoryImage;
  center: Point;
  radius: number;
  color: Color;
  antialias?: boolean;
  blend?: BlendMode;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

### `fillFlood(opt: FillFloodOptions): MemoryImage`

Flood-fills a contiguous region from a starting point.

```typescript
interface FillFloodOptions {
  image: MemoryImage;
  start: Point;            // Starting point for the flood fill
  color: Color;
  threshold?: number;      // Color distance threshold (default: 0)
  compareAlpha?: boolean;  // Default: false
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

### `fillPolygon(opt: FillPolygonOptions): MemoryImage`

Fills a polygon.

```typescript
interface FillPolygonOptions {
  image: MemoryImage;
  vertices: Point[];
  color: Color;
  blend?: BlendMode;
  linearBlend?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

### `fillRect(opt: FillRectOptions): MemoryImage`

Fills a rectangle. Rounded corners are supported and are always antialiased
(there is no antialias option). `alphaBlend` only affects the non-rounded path
(when `radius` is 0).

```typescript
interface FillRectOptions {
  image: MemoryImage;
  rect: Rectangle;
  color: Color;
  radius?: number;       // Rounded corners radius (default: 0)
  alphaBlend?: boolean;  // Default: true (ignored for rounded corners)
  mask?: MemoryImage;
  maskChannel?: Channel;
}
```

```typescript
Draw.fillRect({
  image,
  rect: new Rectangle(50, 50, 200, 150),
  color: new ColorRgba8(0, 0, 255, 128),  // semi-transparent blue
  radius: 12,
});
```

---

### `compositeImage(opt: CompositeImageOptions): MemoryImage`

Composites one image onto another with full region control. If the source and
destination rectangles differ in size, the source fragment is stretched or
shrunk.

```typescript
interface CompositeImageOptions {
  dst: MemoryImage;          // Destination image
  src: MemoryImage;          // Source image to overlay
  dstX?: number;            // Dest x offset (default: 0)
  dstY?: number;            // Dest y offset (default: 0)
  dstW?: number;            // Dest width
  dstH?: number;            // Dest height
  srcX?: number;            // Source x offset (default: 0)
  srcY?: number;            // Source y offset (default: 0)
  srcW?: number;            // Source width (default: src width)
  srcH?: number;            // Source height (default: src height)
  blend?: BlendMode;
  linearBlend?: boolean;
  center?: boolean;         // Center src in dst
  mask?: MemoryImage;
  maskChannel?: Channel;
}
```

```typescript
Draw.compositeImage({
  dst: background,
  src: overlay,
  dstX: 50,
  dstY: 50,
  blend: BlendMode.alpha,
});
```

---

### `maskFlood(opt: MaskFloodOptions): Uint8Array`

Creates a mask of the 4-connected shape containing `start`. Returns one byte per
pixel: `fillValue` inside the shape and `0` outside. The image is not modified.

```typescript
interface MaskFloodOptions {
  image: MemoryImage;
  start: Point;             // Starting point for the flood fill
  threshold?: number;       // Color distance threshold (default: 0)
  compareAlpha?: boolean;   // Default: false
  fillValue?: number;       // Value inside the mask (default: 255)
}
```

```typescript
const mask = Draw.maskFlood({ image, start: new Point(10, 10) });
```

---

## Common Option Pattern

Most drawing options share these optional parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `blend` | `BlendMode` | `alpha` | Blend mode for compositing |
| `linearBlend` | `boolean` | `false` | Blend partly transparent pixels as linear light |
| `mask` | `MemoryImage` | -- | Image used as a mask |
| `maskChannel` | `Channel` | `luminance` | Channel of the mask to use |

`fill`, `fillRect`, `fillFlood` and `maskFlood` have no `blend`/`linearBlend`
options; `maskFlood` also takes no color or mask options. `fillRect` supports
alpha blending through `alphaBlend` when `radius` is 0. When a `mask` is
provided, its `maskChannel` value normally acts as a normalized blend weight
(0 leaves the pixel unchanged, 1 applies the full effect), rather than a binary
switch. Exceptions: `drawPixel` bypasses masking and blending for paletted
destinations or `BlendMode.direct`, and antialiased `drawLine` with
`thickness: 1` does not forward the mask.
See [[Linear Light|Linear-Light]] for `linearBlend`.

---

## Full Example: Drawing a Scene

```typescript
import {
  Draw,
  MemoryImage,
  Point,
  Line,
  Rectangle,
  ColorRgba8,
  BlendMode,
} from 'image-in-browser';

const image = new MemoryImage({ width: 400, height: 300, numChannels: 4 });
const red = new ColorRgba8(255, 0, 0, 255);
const blue = new ColorRgba8(0, 0, 255, 180);
const green = new ColorRgba8(0, 255, 0, 255);

// Fill background
Draw.fillRect({
  image,
  rect: new Rectangle(0, 0, 400, 300),
  color: new ColorRgba8(240, 240, 240, 255),
});

// Red circle with thick outline
Draw.fillCircle({
  image,
  center: new Point(100, 100),
  radius: 60,
  color: new ColorRgba8(255, 200, 200, 255),
});
Draw.drawCircle({
  image,
  center: new Point(100, 100),
  radius: 60,
  color: red,
});

// Semi-transparent blue rectangle
Draw.fillRect({
  image,
  rect: Rectangle.fromXYWH(200, 50, 150, 150),
  color: blue,
});

// Diagonal line
Draw.drawLine({
  image,
  line: new Line(0, 0, 399, 299),
  color: green,
  thickness: 2,
  antialias: true,
});

// Composite another image
Draw.compositeImage({
  dst: image,
  src: overlay,
  dstX: 100,
  dstY: 200,
  blend: BlendMode.alpha,
});
```

## Related Pages

- [[Filters|Filters]] -- In-place and returning image effects.
- [[Transform|Transform]] -- Crop, resize, rotate, flip and trim.
- [[Linear Light|Linear-Light]] -- What `linearBlend` changes in drawing.
- [[MemoryImage|MemoryImage]] -- Pixel storage and coordinate helpers.

---

[[Home]] | [[API Overview|API-Overview]] | [[Filters|Filters]] | [[Transform|Transform]]
