# Drawing

The `Draw` abstract class provides static methods for drawing 2D primitives on `MemoryImage` instances. All operations support configurable blend modes, alpha channels, and optional masking.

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

Bitmask flags for selecting which quadrants of a circle to draw.

---

## Draw Methods

All methods return `MemoryImage` (the same image, for chaining).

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
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

#### Example

```typescript
import { Draw, Point, Line, ColorRgba8 } from 'image-in-browser';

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

Draws the outline of a circle.

```typescript
interface DrawCircleOptions {
  image: MemoryImage;
  center: Point;
  radius: number;
  color: Color;
  antialias?: boolean;
  blend?: BlendMode;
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

Draws a single pixel with optional blending and masking.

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

Draws a rectangle outline.

```typescript
interface DrawRectOptions {
  image: MemoryImage;
  rect: Rectangle;
  color: Color;
  thickness?: number;
  radius?: number;         // Rounded corners radius
  blend?: BlendMode;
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
  threshold?: number;
  compareAlpha?: boolean;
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
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

### `fillRect(opt: FillRectOptions): MemoryImage`

Fills a rectangle.

```typescript
interface FillRectOptions {
  image: MemoryImage;
  rect: Rectangle;
  color: Color;
  radius?: number;       // Rounded corners radius
  alphaBlend?: boolean;  // Use alpha blending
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
  antialias: true,
});
```

---

### `compositeImage(opt: CompositeImageOptions): MemoryImage`

Composites one image onto another with full region control.

```typescript
interface CompositeImageOptions {
  dst: MemoryImage;          // Destination image
  src: MemoryImage;          // Source image to overlay
  dstX?: number;            // Dest x offset (default: 0)
  dstY?: number;            // Dest y offset (default: 0)
  dstW?: number;            // Dest width (default: src width)
  dstH?: number;            // Dest height (default: src height)
  srcX?: number;            // Source x offset (default: 0)
  srcY?: number;            // Source y offset (default: 0)
  srcW?: number;            // Source width (default: full)
  srcH?: number;            // Source height (default: full)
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

### `maskFlood(opt: MaskFloodOptions): MemoryImage`

Flood-fills a mask channel from a starting point.

```typescript
interface MaskFloodOptions {
  image: MemoryImage;
  start: Point;             // Starting point for the flood fill
  threshold?: number;
  compareAlpha?: boolean;
  fillValue?: number;       // Value to fill the mask with
}
```

---

## Common Option Pattern

All drawing options share these optional parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `blend` | `BlendMode` | `alpha` | Blend mode for compositing |
| `mask` | `MemoryImage` | -- | Image used as a mask |
| `maskChannel` | `Channel` | `luminance` | Channel of the mask to use |

When a `mask` is provided, drawing only affects pixels where the mask channel is non-zero.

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
  thickness: 3,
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

---

[[Home]] | [[API Overview|API-Overview]] | [[Filters|Filters]] | [[Transform|Transform]]
