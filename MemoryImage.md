# MemoryImage

The `MemoryImage` class is the central data structure of the library. It holds pixel data, metadata, frame information for animations, EXIF data (see [[EXIF Metadata|EXIF]]), ICC profiles (see [[ICC Profiles|ICC-Profiles]]), and text data. It implements `Iterable<Pixel>`.

---

## Constructor

```typescript
constructor(opt?: MemoryImageCreateOptions);
```

If `opt` is omitted, an empty `MemoryImage` is created (no pixel data allocated). When `opt` is given, `width` and `height` are required; negative dimensions throw a `RangeError`.

### `MemoryImageCreateOptions`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `width` | `number` | **Yes** | -- | Image width in pixels |
| `height` | `number` | **Yes** | -- | Image height in pixels |
| `format` | `Format` | No | `Format.uint8` | Pixel format |
| `numChannels` | `number` | No | 3 | Number of channels: 1 = grayscale, 2 = grayscale + alpha, 3 = RGB, 4 = RGBA |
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
| `skipPixels` | `boolean` | `false` | Skip copying root-frame pixel data (allocates zero-filled root data); animation subframes are still copied with pixels |

### `fromBytes(opt: MemoryImageFromBytesOptions): MemoryImage`

Creates a `MemoryImage` wrapping raw bytes.

### `MemoryImageFromBytesOptions`

Extends `MemoryImageCreateOptions`:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bytes` | `ArrayBufferLike` | **Yes** | Raw pixel buffer |
| `byteOffset` | `number` | No | Byte offset into buffer |
| `rowStride` | `number` | No | Bytes per row (default: `getRowStride(width, numChannels, format)` — packed bit stride for uint1/uint2/uint4, otherwise `width * numChannels * FormatSize.get(format)`) |
| `channelOrder` | `ChannelOrder` | No | Channel layout of the input buffer; if `numChannels` is omitted, its channel count is used |
| *(all `MemoryImageCreateOptions` fields)* | | | |

When neither `numChannels` nor `channelOrder` is given, the image has 3 channels.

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
| `numChannels` | `number` | get | Number of channels: 1 = gray, 2 = gray + alpha, 3 = RGB, 4 = RGBA |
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
| `data` | `MemoryImageData \| undefined` | get/set | Underlying data object |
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

### `IccProfile`

The `iccProfile` property holds an ICC color profile carried by JPEG, PNG and
WebP files. See [[ICC Profiles|ICC-Profiles]] for how each format stores it.

```typescript
class IccProfile {
  constructor(name: string, compression: IccProfileCompression, data: Uint8Array);
  readonly name: string;
  readonly compression: IccProfileCompression;
  readonly data: Uint8Array;
  static from(other: IccProfile): IccProfile;
  compressed(): Uint8Array;
  decompressed(): Uint8Array;
  clone(): IccProfile;
}
```

`IccProfileCompression` is `none` (0) or `deflate` (1). `compressed`/`decompressed`
convert as needed; codecs call them when writing or reading the profile.

---

## Instance Methods

### `getPixel(x, y, pixel?): Pixel`

Returns a pixel accessor positioned at coordinates `(x, y)`. It does not
perform bounds checks (the returned pixel reports `isValid === false` when out
of range, and currently also for the last row and column because `isValid`
tests `< width - 1` / `< height - 1`); use `getPixelSafe` to get
`UndefinedPixel` for out-of-bounds coordinates, or `getPixelClamped` to clamp
coordinates. If the image has no data, it returns `UndefinedPixel`.

```typescript
const pixel = image.getPixel(10, 20);
console.log(pixel.r, pixel.g, pixel.b, pixel.a);
```

### `getPixelSafe(x, y, pixel?): Pixel`

Like `getPixel`, but returns `UndefinedPixel` for out-of-bounds coordinates instead of reading unsafe memory.

### `getPixelClamped(x, y, pixel?): Pixel`

Clamps coordinates to `[0, width-1]` and `[0, height-1]` and returns that pixel.

### `getPixelIndex(x, y): number`

Returns the palette index at `(x, y)` (for a non-paletted image, `Pixel.index`
returns the first color channel value).

### `getPixelInterpolate(fx: number, fy: number, interpolation = Interpolation.linear): Color`

Returns an interpolated color value at fractional coordinates. It returns a `Color`; with `Interpolation.nearest` it returns the `Pixel` from `getPixelSafe` (which also implements `Color`).

Taps with different alpha are weighted by alpha, so the colors of fully transparent pixels do not bleed into visible edges.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fx` | `number` | **Yes** | Fractional x-coordinate |
| `fy` | `number` | **Yes** | Fractional y-coordinate |
| `interpolation` | `Interpolation` | `Interpolation.linear` | Interpolation mode |

### `getPixelLinear(fx, fy): Color`

Bilinear interpolation at fractional coordinates, alpha-weighted as above.

### `getPixelCubic(fx, fy): Color`

Bicubic interpolation at fractional coordinates, alpha-weighted as above.

### `setPixel(x, y, c: Color | Pixel): void`

Sets the pixel at `(x, y)` to the given color.

### `setPixelIndex(x, y, index: number): void`

Sets the palette index at `(x, y)`.

### `setPixelR(x, y, value: number): void`

Sets the red channel at `(x, y)` (or the palette index for paletted images).

### `setPixelRgb(x, y, r, g, b): void`

Sets RGB channels at `(x, y)`.

### `setPixelRgba(x, y, r, g, b, a): void`

Sets RGBA channels at `(x, y)`.

### `clear(color?: Color): void`

Fills the entire image with the given color. Without a color it zero-fills all
channels (transparent black for images with alpha, black for RGB). The concrete
implementation is currently present only for `uint8` and `float32` data; the
other `MemoryImageData*` formats have no-op `clear` methods. For paletted
images, `clear` writes the color's raw channel values into the index buffer
directly (for example `color.r` for a 1-channel palette image) rather than
resolving palette colors.

### `clone(opt?: MemoryImageCloneOptions): MemoryImage`

Copies pixel data and metadata. Palette backing buffers and extra-channel data
are shared with the original (not a full deep copy).

### `MemoryImageCloneOptions`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `skipAnimation` | `boolean` | `false` | Skip cloning frames |
| `skipPixels` | `boolean` | `false` | Skip copying root-frame pixel data (leaves zero-filled root pixels; animation subframes are still copied) |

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

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `order` | `ChannelOrder` | current layout | Requested channel layout |
| `alpha` | `number` | `maxChannelValue` | Alpha value used when the requested order adds an alpha channel (opaque by default) |

If `order` asks for a different number of channels than the image has (for
example `rgba` for a 3-channel image), the image is converted first; `alpha`
controls the value of the new alpha channel.

### `MemoryImageGetBytesOptions`

```typescript
interface MemoryImageGetBytesOptions {
  order?: ChannelOrder;
  alpha?: number;
}
```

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

Adds a new frame and returns it. If no image is provided, a new frame with the
same dimensions/metadata is created with zero-filled pixels (`MemoryImage.from(this,
true, true)`).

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

## Related Pages

- [[ICC Profiles|ICC-Profiles]] -- The `iccProfile` property and its formats.
- [[Core Classes|Core-Classes]] -- `MemoryImageData`, `Pixel` and related interfaces.
- [[Pixel|Pixel]] -- Pixel iteration and positional access.
- [[Drawing|Drawing]] -- Drawing directly on a `MemoryImage`.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Pixel|Pixel]] | [[Drawing|Drawing]]
