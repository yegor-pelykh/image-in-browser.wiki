# Transform

The `Transform` abstract class provides static methods for geometric image transforms: crop, resize, rotate, flip, trim, canvas expansion and perspective rectification. Methods that say "copy" in the name return a new `MemoryImage`; others operate in-place and return the same image, with the exceptions noted below. Paletted images are expanded to full color where interpolation is needed, so those calls return a new image.

---

## Transform Base Options

```typescript
interface TransformOptions {
  image: MemoryImage;
}
```

Transforms that resample pixels (`copyResize`, `resize`, `copyRotate`,
`copyRectify`, `copyResizeCropSquare`) accept `linearBlend?: boolean` to
interpolate in linear light instead of sRGB. It has no effect with
`Interpolation.nearest`. Bilinear/bicubic sampling also weights taps by alpha,
so transparent pixels do not bleed into visible edges.

`copyResize` and `resize` automatically apply the image's EXIF orientation when
one is present. See [[Linear Light|Linear-Light]] for what `linearBlend` changes.

---

## Crop

### `copyCrop(opt: CopyCropOptions): MemoryImage`

Crops to a rectangular region. Returns a new image.

```typescript
interface CopyCropOptions {
  image: MemoryImage;
  rect: Rectangle;
  radius?: number;         // Rounded corners
  antialias?: boolean;
}
```

```typescript
import { Transform } from 'image-in-browser';
import { Rectangle } from 'image-in-browser';

const cropped = Transform.copyCrop({
  image,
  rect: new Rectangle(50, 50, 250, 200),
});
// cropped is now 200x150
```

### `copyCropCircle(opt: CopyCropCircleOptions): MemoryImage`

Crops to a circular region. Areas outside the circle become transparent.

```typescript
interface CopyCropCircleOptions {
  image: MemoryImage;
  radius?: number;         // Circle radius (centered if no center provided)
  center?: Point;
  antialias?: boolean;
}
```

### `copyResizeCropSquare(opt: CopyResizeCropSquareOptions): MemoryImage`

Center-crops the image to a square, then resizes to the given size.

```typescript
interface CopyResizeCropSquareOptions {
  image: MemoryImage;
  size: number;            // Target width AND height
  interpolation?: Interpolation;
  radius?: number;         // Rounded corners
  antialias?: boolean;
  linearBlend?: boolean;
}
```

```typescript
import { Transform, Interpolation } from 'image-in-browser';

const square = Transform.copyResizeCropSquare({ image, size: 256 });
// square is now exactly 256x256
```

---

## Resize

### `copyResize(opt: CopyResizeOptionsUsingWidth | CopyResizeOptionsUsingHeight): MemoryImage`

Resizes to a specific width and/or height. Returns a new image.

```typescript
interface CopyResizeOptionsUsingWidth {
  image: MemoryImage;
  width: number;
  height?: number;          // Optional - auto-calculated if maintainAspect is true
  interpolation?: Interpolation;
  maintainAspect?: boolean;
  backgroundColor?: Color;   // Padding color if aspect doesn't match
  linearBlend?: boolean;
}

interface CopyResizeOptionsUsingHeight {
  image: MemoryImage;
  height: number;
  width?: number;
  interpolation?: Interpolation;
  maintainAspect?: boolean;
  backgroundColor?: Color;
  linearBlend?: boolean;
}
```

```typescript
import { Transform, Interpolation } from 'image-in-browser';

// Resize to exactly 800x600
const resized = Transform.copyResize({
  image,
  width: 800,
  height: 600,
  interpolation: Interpolation.cubic,
});

// Resize to width 400, maintain aspect ratio
const scaled = Transform.copyResize({
  image,
  width: 400,
  maintainAspect: true,
});
```

### `resize(opt: ResizeOptions): MemoryImage`

Resizes in place. If the image has an EXIF orientation or `linearBlend` is used,
the work happens on a copy and the returned image is that copy.

```typescript
interface ResizeOptions {
  image: MemoryImage;
  width?: number;
  height?: number;
  maintainAspect?: boolean;
  backgroundColor?: Color;
  interpolation?: Interpolation;
  linearBlend?: boolean;
}
```

At least one of `width`/`height` is required; with neither, the method throws
`LibError`.

---

## Rotate

### `copyRotate(opt: CopyRotateOptions): MemoryImage`

Rotates by an arbitrary angle. Returns a new image with expanded bounds. New areas are filled transparent.

```typescript
interface CopyRotateOptions {
  image: MemoryImage;
  angle: number;            // Degrees (positive = clockwise)
  interpolation?: Interpolation;
  linearBlend?: boolean;
}
```

```typescript
import { Transform, Interpolation } from 'image-in-browser';

const rotated = Transform.copyRotate({
  image,
  angle: 45,
  interpolation: Interpolation.linear,
});
```

---

## Flip

### `flip(opt: FlipOptions): MemoryImage`

Flips the image horizontally, vertically, or both. Operates in-place, returns the same image.

```typescript
interface FlipOptions {
  image: MemoryImage;
  direction: FlipDirection;
}
```

```typescript
import { Transform, FlipDirection } from 'image-in-browser';

Transform.flip({ image, direction: FlipDirection.horizontal });
Transform.flip({ image, direction: FlipDirection.vertical });
Transform.flip({ image, direction: FlipDirection.both });
```

### `copyFlip(opt: FlipOptions): MemoryImage`

Returns a new image flipped in the given direction; the input is unchanged.

### `flipHorizontal(opt: TransformOptions): MemoryImage`
### `flipVertical(opt: TransformOptions): MemoryImage`
### `flipHorizontalVertical(opt: TransformOptions): MemoryImage`

In-place convenience variants. Each flips all frames and returns the same image.

---

## Orient

### `bakeOrientation(opt: TransformOptions): MemoryImage`

Reads the EXIF orientation tag and returns a new image physically rotated or
flipped to match it. If there is no orientation tag, or it is `1`, the method
returns a copy. Use this before encoding to a format without EXIF support.

```typescript
import { Transform } from 'image-in-browser';

const upright = Transform.bakeOrientation({ image });
```

---

## Expand Canvas

### `copyExpandCanvas(opt: CopyExpandCanvasOptions): MemoryImage`

Expands the canvas around the image with an optional background color. Returns a new image.

```typescript
interface CopyExpandCanvasOptions {
  image: MemoryImage;
  newWidth?: number;
  newHeight?: number;
  padding?: number;                     // Uniform padding on all sides
  position?: ExpandCanvasPosition;       // Where the original image sits
  backgroundColor?: Color;              // Fill color for new area
  toImage?: MemoryImage;                // Existing image to write into
}
```

Provide either `newWidth`/`newHeight` or `padding`, not both. New dimensions
must be at least as large as the source, and `toImage`, if given, must already
have those dimensions; otherwise `LibError` is thrown.

| `ExpandCanvasPosition` | Description |
|------------------------|-------------|
| `topLeft` | Original image in top-left |
| `topCenter` | Original image centered horizontally, top-aligned |
| `topRight` | Original image in top-right |
| `centerLeft` | Original image centered vertically, left-aligned |
| `center` | Original image centered |
| `centerRight` | Original image centered vertically, right-aligned |
| `bottomLeft` | Original image in bottom-left |
| `bottomCenter` | Original image centered horizontally, bottom-aligned |
| `bottomRight` | Original image in bottom-right |

```typescript
import { Transform, ExpandCanvasPosition, ColorRgba8 } from 'image-in-browser';

const expanded = Transform.copyExpandCanvas({
  image,
  padding: 20,
  position: ExpandCanvasPosition.center,
  backgroundColor: new ColorRgba8(255, 255, 255, 255),
});
```

Without a `backgroundColor`, the new area is left zero-filled: transparent for
RGBA images and black for RGB images.

---

## Rectify (Perspective Correction)

### `copyRectify(opt: CopyRectifyOptions): MemoryImage`

Warps a quadrilateral region to a rectangle.

```typescript
interface CopyRectifyOptions {
  image: MemoryImage;
  topLeft: Point;
  topRight: Point;
  bottomLeft: Point;
  bottomRight: Point;
  interpolation?: Interpolation;
  toImage?: MemoryImage;
  linearBlend?: boolean;
}
```

```typescript
import { Transform, Point, Interpolation } from 'image-in-browser';

const rectified = Transform.copyRectify({
  image,
  topLeft: new Point(100, 50),
  topRight: new Point(400, 80),
  bottomLeft: new Point(120, 300),
  bottomRight: new Point(420, 280),
  interpolation: Interpolation.linear,
});
```

---

## Trim

### `trim(opt: TrimOptions): MemoryImage`

Trims transparent or uniformly-colored edges from the image, in place.

```typescript
interface TrimOptions {
  image: MemoryImage;
  mode?: TrimMode;          // transparent, topLeftColor, bottomRightColor
  sides?: TrimSide;         // Bitmask of sides to trim
  fuzzy?: number;           // Color tolerance 0-1 (default: 0)
  padding?: number;         // Pixels left around the content (default: 0)
}
```

| `TrimMode` | Description |
|------------|-------------|
| `transparent` | Trims edges that are fully transparent (default) |
| `topLeftColor` | Trims edges matching the top-left pixel color |
| `bottomRightColor` | Trims edges matching the bottom-right pixel color |

| `TrimSide` | Value | Description |
|------------|-------|-------------|
| `top` | 1 | Trim from top |
| `bottom` | 2 | Trim from bottom |
| `left` | 4 | Trim from left |
| `right` | 8 | Trim from right |
| `all` | 15 | Trim all sides (default) |

```typescript
import { Transform, TrimSide } from 'image-in-browser';

// Trim transparent padding from all sides
Transform.trim({ image });

// Trim only top and bottom transparent areas
Transform.trim({ image, sides: TrimSide.top | TrimSide.bottom });
```

---

## Interpolation

```typescript
enum Interpolation {
  nearest = 0,
  linear = 1,
  cubic = 2,
  average = 3,
}
```

| Mode | Quality | Speed | Use Case |
|------|---------|-------|----------|
| `nearest` | Lowest | Fastest | Pixel art, downscaling |
| `linear` | Good | Fast | General use |
| `cubic` | High | Medium | Enlarging images |
| `average` | Good | Medium | Downscaling with anti-aliasing |

The default for `copyResize`, `resize` and `copyRotate` is `nearest`; pass
`Interpolation.linear` or `Interpolation.cubic` explicitly for smooth output.

---

## Complete Example: Image Pipeline

```typescript
import {
  decodeJpg,
  Transform,
  Filter,
  encodePng,
  Interpolation,
  FlipDirection,
} from 'image-in-browser';

// Decode
let image = decodeJpg({ data: jpgBytes });
if (!image) throw new Error('Decode failed');

// Apply filters
Filter.grayscale({ image });
Filter.gaussianBlur({ image, radius: 2 });

// Crop to square thumbnail
image = Transform.copyResizeCropSquare({ image, size: 128 });

// Flip
Transform.flip({ image, direction: FlipDirection.horizontal });

// Rotate
const final = Transform.copyRotate({
  image,
  angle: 15,
  interpolation: Interpolation.cubic,
});

// Encode
const pngBytes = encodePng({ image: final });
```

## Related Pages

- [[Filters|Filters]] -- Color and effect filters.
- [[Drawing|Drawing]] -- Drawing primitives and compositing.
- [[Linear Light|Linear-Light]] -- Interpolation and `linearBlend`.
- [[Examples & Cookbook|Examples-and-Cookbook]] -- Transform recipes.

---

[[Home]] | [[Filters|Filters]] | [[Drawing|Drawing]] | [[Examples & Cookbook|Examples-and-Cookbook]]
