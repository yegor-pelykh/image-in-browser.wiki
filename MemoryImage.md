# MemoryImage

The `MemoryImage` class is the central data structure of the library. It holds pixel data, metadata, frame information for animations, EXIF data, ICC profiles, and text data. It implements `Iterable<Pixel>`.

---

## Constructor

```typescript
constructor(opt?: MemoryImageCreateOptions);
```

If `opt` is omitted, an empty `MemoryImage` is created (no pixel data allocated).

### `MemoryImageCreateOptions`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `width` | `number` | **Yes** | -- | Image width in pixels |
| `height` | `number` | **Yes** | -- | Image height in pixels |
| `format` | `Format` | No | `Format.uint8` | Pixel format |
| `numChannels` | `number` | No | 3 | Number of channels (3 for RGB, 4 for RGBA) |
| `withPalette` | `boolean` | No | `false` | Create with an indexed palette |
| `paletteFormat` | `Format` | No | `Format.uint8` | Format for palette entries |
| `palette` | `Palette` | No | -- | Pre-existing palette |
| `exifData` | `ExifData` | No | -- | EXIF metadata |
| `iccProfile` | `IccProfile` | No | -- | ICC color profile |
| `loopCount` | `number` | No | 0 | Animation loop count |
| `frameType` | `FrameType` | No | `FrameType.sequence` | Frame type |
| `frameDuration` | `number` | No | 0 | Frame duration in ms |
| `frameIndex` | `number` | No | 0 | Frame index |
| `backgroundColor` | `Color` | No | -- | Background color |
| `textData` | `Map<string, string>` | No | -- | Embedded text metadata |

### Example

```typescript
import { MemoryImage, Format } from 'image-in-browser';

// Create a 100x100 RGBA uint8 image
const image = new MemoryImage({
  width: 100,
  height: 100,
  format: Format.uint8,
  numChannels: 4,
});

// Create a 256x256 RGB float32 HDR image
const hdrImage = new MemoryImage({
  width: 256,
  height: 256,
  format: Format.float32,
  numChannels: 3,
});
```

---

## Static Methods

### `from(other: MemoryImage, skipAnimation = false, skipPixels = false): MemoryImage`

Creates a copy of another `MemoryImage`. Parameters control what is cloned.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `other` | `MemoryImage` | **required** | Source image |
| `skipAnimation` | `boolean` | `false` | Skip cloning animation frames |
| `skipPixels` | `boolean` | `false` | Skip copying pixel data (shares buffer) |

### `fromBytes(opt: MemoryImageFromBytesOptions): MemoryImage`

Creates a `MemoryImage` wrapping raw bytes.

### `MemoryImageFromBytesOptions`

Extends `MemoryImageCreateOptions`:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bytes` | `ArrayBufferLike` | **Yes** | Raw pixel buffer |
| `byteOffset` | `number` | No | Byte offset into buffer |
| `rowStride` | `number` | No | Bytes per row (default: `width * numChannels * bytesPerChannel`) |
| `channelOrder` | `ChannelOrder` | No | Channel layout of the input buffer |
| *(all `MemoryImageCreateOptions` fields)* | | | |

### `fromResized(other: MemoryImage, width: number, height: number, skipAnimation = false): MemoryImage`

Creates a new resized copy of the source image. Does NOT perform interpolation — creates an empty image with the new dimensions, copying metadata from the source.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `other` | `MemoryImage` | **required** | Source image (metadata is copied) |
| `width` | `number` | **required** | New width |
| `height` | `number` | **required** | New height |
| `skipAnimation` | `boolean` | `false` | Skip cloning animation frames |

---

## Instance Properties

| Property | Type | Access | Description |
|----------|------|--------|-------------|
| `width` | `number` | get | Image width in pixels |
| `height` | `number` | get | Image height in pixels |
| `format` | `Format` | get | Pixel format |
| `formatType` | `FormatType` | get | uint, int, or float |
| `numChannels` | `number` | get | Number of channels (1-4) |
| `hasAlpha` | `boolean` | get | Whether the image has an alpha channel |
| `hasPalette` | `boolean` | get | Whether the image uses a palette |
| `supportsPalette` | `boolean` | get | Whether the format supports palettes |
| `palette` | `Palette \| undefined` | get/set | The color palette |
| `maxChannelValue` | `number` | get | Maximum channel value in native range |
| `maxIndexValue` | `number` | get | Maximum palette index value |
| `isValid` | `boolean` | get | Whether the image is valid |
| `isLdrFormat` | `boolean` | get | True for LDR formats |
| `isHdrFormat` | `boolean` | get | True for HDR formats |
| `bitsPerChannel` | `number` | get | Bits per channel |
| `buffer` | `ArrayBufferLike \| undefined` | get | Raw pixel buffer |
| `byteLength` | `number` | get | Total byte length of pixel data |
| `rowStride` | `number` | get | Bytes per row |
| `data` | `MemoryImageData \| undefined` | get | Underlying data object |
| `exifData` | `ExifData` | get/set | EXIF metadata |
| `hasExif` | `boolean` | get | Whether EXIF data exists |
| `iccProfile` | `IccProfile \| undefined` | get/set | ICC color profile |
| `textData` | `Map<string, string> \| undefined` | get | Text data (e.g. PNG tEXt chunks) |
| `backgroundColor` | `Color \| undefined` | get/set | Background color |
| `hasAnimation` | `boolean` | get | Whether image has multiple frames |
| `numFrames` | `number` | get | Number of frames |
| `frames` | `MemoryImage[]` | get | All frames |
| `frameDuration` | `number` | get/set | Current frame duration in ms |
| `frameIndex` | `number` | get/set | Current frame index |
| `frameType` | `FrameType` | get/set | Frame type |
| `loopCount` | `number` | get/set | Animation loop count |

---

## Instance Methods

### `getPixel(x, y, pixel?): Pixel`

Returns the pixel at coordinates `(x, y)`. Out of bounds returns `UndefinedPixel`.

```typescript
const pixel = image.getPixel(10, 20);
console.log(pixel.r, pixel.g, pixel.b, pixel.a);
```

### `getPixelSafe(x, y, pixel?): Pixel`

Same as `getPixel` but clamps coordinates to image bounds.

### `getPixelClamped(x, y, pixel?): Pixel`

Clamps coordinates to `[0, width-1]` and `[0, height-1]`.

### `getPixelIndex(x, y): number`

Returns the palette index at `(x, y)`. For paletted images only.

### `getPixelInterpolate(fx: number, fy: number, interpolation = Interpolation.linear): Color`

Returns an interpolated color value at fractional coordinates. Does NOT return a Pixel, but a Color.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fx` | `number` | **Yes** | Fractional x-coordinate |
| `fy` | `number` | **Yes** | Fractional y-coordinate |
| `interpolation` | `Interpolation` | `Interpolation.linear` | Interpolation mode |

### `getPixelLinear(fx, fy): Color`

Bilinear interpolation at fractional coordinates.

### `getPixelCubic(fx, fy): Color`

Bicubic interpolation at fractional coordinates.

### `setPixel(x, y, c: Color | Pixel): void`

Sets the pixel at `(x, y)` to the given color.

### `setPixelIndex(x, y, index: number): void`

Sets the palette index at `(x, y)`.

### `setPixelR(x, y, value: number): void`

Sets the red channel at `(x, y)`.

### `setPixelRgb(x, y, r, g, b): void`

Sets RGB channels at `(x, y)`.

### `setPixelRgba(x, y, r, g, b, a): void`

Sets RGBA channels at `(x, y)`.

### `clear(color?: Color): void`

Fills the entire image with the given color. Defaults to transparent black.

### `clone(opt?: MemoryImageCloneOptions): MemoryImage`

Deep-copies the image.

### `MemoryImageCloneOptions`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `skipAnimation` | `boolean` | `false` | Skip cloning frames |
| `skipPixels` | `boolean` | `false` | Skip copying pixel data |

### `convert(opt: MemoryImageConvertOptions): MemoryImage`

Converts the image to a different format/channel configuration.

### `MemoryImageConvertOptions`

| Parameter | Type | Description |
|-----------|------|-------------|
| `format` | `Format` | Target pixel format |
| `numChannels` | `number` | Target channel count |
| `alpha` | `number` | Alpha value for new alpha channel |
| `withPalette` | `boolean` | Whether to create with palette |
| `skipAnimation` | `boolean` | Skip frame conversion |

### `getBytes(opt?: MemoryImageGetBytesOptions): Uint8Array`

Exports pixel data as a `Uint8Array`.

### `getRange(x: number, y: number, width: number, height: number): Iterator<Pixel>`

Returns an iterator over a rectangular sub-region of the image.

### `toUint8Array(): Uint8Array`

Converts pixel data to `Uint8Array`.

### `isBoundsSafe(x, y): boolean`

Returns `true` if `(x, y)` is within image bounds.

### `getColor(r, g, b, a?): Color`

Returns a `Color` appropriate for this image's format.

### `remapChannels(order: ChannelOrder): void`

Remaps the channel layout of the image.

### `addFrame(image?: MemoryImage): MemoryImage`

Adds a new frame. If no image is provided, a copy of the current frame is used.

### `getFrame(index: number): MemoryImage`

Returns the frame at the given index.

### `addTextData(data: Map<string, string>): void`

Merges text metadata into the image.

### `getColorExtremes(): MemoryImageColorExtremes`

Returns the minimum and maximum color values in the image.

### `MemoryImageColorExtremes`

```typescript
interface MemoryImageColorExtremes {
  min: number;
  max: number;
}
```

### `hasExtraChannel(name: string): boolean`

Checks if a named extra channel exists.

### `getExtraChannel(name: string): MemoryImageData | undefined`

Returns the extra channel with the given name.

### `setExtraChannel(name: string, data?: MemoryImageData): void`

Sets or removes an extra channel.

### `toString(): string`

Returns a human-readable string representation with dimensions, format, and channel count.

---

## Iteration

`MemoryImage` implements `Iterable<Pixel>`, so you can use `for...of`:

```typescript
for (const pixel of image) {
  // pixel.x, pixel.y, pixel.r, pixel.g, pixel.b, pixel.a
  const gray = (pixel.r + pixel.g + pixel.b) / 3;
  pixel.setRgb(gray, gray, gray);
}
```

---

## Complete Example

```typescript
import {
  MemoryImage,
  Format,
  ColorRgba8,
  ChannelOrder,
} from 'image-in-browser';

// Create a red 50x50 image
const image = new MemoryImage({
  width: 50,
  height: 50,
  format: Format.uint8,
  numChannels: 4,
});

const red = new ColorRgba8(255, 0, 0, 255);
image.clear(red);

// Read back a pixel
const pixel = image.getPixel(10, 10);
console.log(`R: ${pixel.r}, G: ${pixel.g}, B: ${pixel.b}, A: ${pixel.a}`);
// Output: R: 255, G: 0, B: 0, A: 255

// Convert to float64 for HDR processing
const hdr = image.convert({ format: Format.float64 });
console.log(hdr.getPixel(10, 10).r); // ~1.0

// Export pixel bytes in BGRA order
const bgraBytes = image.getBytes({ order: ChannelOrder.bgra });
```

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Pixel|Pixel]] | [[Drawing|Drawing]]
