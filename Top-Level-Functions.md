# Top-Level Functions

Convenience functions exported directly from `image-in-browser`. These wrap the format-specific decoders and encoders with simple option objects.

All these functions are re-exported from `src/index.ts` and are available as direct named imports. They are the recommended entry point for most use cases.

---

## Auto-Detection Functions

Functions that find decoders and encoders by file data, MIME type, or filename extension. Also includes format identification and the general-purpose decode/encode entry points.

Each function is documented below with full parameter tables and code examples.

### `findDecoderForData(data: TypedArray): Decoder | undefined`

Tests the decoders in order and returns the first one that can decode `data`. Each decoder checks its file signature against the binary header; matching stops at the first success.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Raw image file bytes |

| Returns | Description |
|---------|-------------|
| `Decoder \| undefined` | The matching decoder, or `undefined` if no format matches |

> [!WARNING]
> This is slower than using a specific decoder because it constructs and tests decoders in sequence until the first match. Use `findDecoderForMimeType` or `findDecoderForFormat` when you know the format. Checking order: JPEG → PNG → GIF → WebP → TIFF → PSD → BMP → PNM → TGA → ICO → PVR.

```typescript
import { findDecoderForData } from 'image-in-browser';

const decoder = findDecoderForData(fileBytes);
if (decoder) {
  const image = decoder.decode({ bytes: new Uint8Array(fileBytes) });
  console.log(`Decoded: ${decoder.format}`);
}
```

---

### `findDecoderForFormat(format: ImageFormat): Decoder | undefined`

Returns the decoder for a specific `ImageFormat` enum value.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | `ImageFormat` | **Yes** | The format enum value |

| Returns | Description |
|---------|-------------|
| `Decoder \| undefined` | The matching decoder |

```typescript
import { findDecoderForFormat, ImageFormat } from 'image-in-browser';

const decoder = findDecoderForFormat(ImageFormat.png);
const image = decoder?.decode({ bytes: pngBytes });
```

---

### `findDecoderForMimeType(mimeType: string): Decoder | undefined`

Returns the decoder for a MIME type string. Case-insensitive.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mimeType` | `string` | **Yes** | MIME type string (e.g., `'image/jpeg'`) |

| Returns | Description |
|---------|-------------|
| `Decoder \| undefined` | The matching decoder, or `undefined` |

| MIME Type | Returns |
|-----------|---------|
| `image/jpeg` | `JpegDecoder` |
| `image/png` | `PngDecoder` |
| `image/gif` | `GifDecoder` |
| `image/webp` | `WebPDecoder` |
| `image/tiff`, `image/tiff-fx` | `TiffDecoder` |
| `image/bmp`, `image/x-bmp` | `BmpDecoder` |
| `image/x-icon`, `image/vnd.microsoft.icon` | `IcoDecoder` |
| `image/x-targa`, `image/x-tga` | `TgaDecoder` |
| `image/x-portable-bitmap/pixmap/anymap` | `PnmDecoder` |
| `application/photoshop`, `application/psd`, `image/psd`, etc. | `PsdDecoder` |
| `image/x-pvr` | `PvrDecoder` |

```typescript
import { findDecoderForMimeType } from 'image-in-browser';

fetch('/photo.jpg').then(async (resp) => {
  const buffer = await resp.arrayBuffer();
  const decoder = findDecoderForMimeType('image/jpeg');
  const image = decoder.decode({ bytes: new Uint8Array(buffer) });
});
```

---

### `findDecoderForNamedImage(name: string): Decoder | undefined`

Returns the decoder by filename extension. Case-insensitive.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | **Yes** | Filename or path with extension |

| Returns | Description |
|---------|-------------|
| `Decoder \| undefined` | The matching decoder |

| Extension | Decoder |
|-----------|---------|
| `.jpg`, `.jpeg` | `JpegDecoder` |
| `.png` | `PngDecoder` |
| `.gif` | `GifDecoder` |
| `.webp` | `WebPDecoder` |
| `.tif`, `.tiff` | `TiffDecoder` |
| `.bmp` | `BmpDecoder` |
| `.ico` | `IcoDecoder` |
| `.tga` | `TgaDecoder` |
| `.psd` | `PsdDecoder` |
| `.pnm`, `.pbm`, `.pgm`, `.ppm` | `PnmDecoder` |
| `.pvr` | `PvrDecoder` |

```typescript
import { findDecoderForNamedImage } from 'image-in-browser';

const file = fileInput.files[0];
const decoder = findDecoderForNamedImage(file.name);
if (decoder) {
  const buffer = await file.arrayBuffer();
  const image = decoder.decode({ bytes: new Uint8Array(buffer) });
}
```

---

### `findFormatForData(data: TypedArray): ImageFormat`

Identifies the format by constructing decoders in sequence and returning the format of the first decoder whose `isValidFile` succeeds; returns `ImageFormat.invalid` if none matches. It stops at the first match.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Raw image file bytes |

| Returns | Description |
|---------|-------------|
| `ImageFormat` | The identified format, or `ImageFormat.invalid` if unknown |

```typescript
import { findFormatForData, ImageFormat } from 'image-in-browser';

const format = findFormatForData(bytes);
if (format !== ImageFormat.invalid) {
  console.log(`Format is: ${ImageFormat[format]}`);
}
```

---

### `findEncoderForData(data: TypedArray): Encoder | undefined`

Finds an encoder matching the format of `data`. First identifies the format, then returns the corresponding encoder.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Image file bytes to identify format |

| Returns | Description |
|---------|-------------|
| `Encoder \| undefined` | The matching encoder, or `undefined` if unknown or unencodable |

```typescript
import { findEncoderForData } from 'image-in-browser';

const encoder = findEncoderForData(jpgBytes);
// Returns a JpegEncoder
```

---

### `findEncoderForMimeType(mimeType: string): Encoder | undefined`

Returns the encoder for a MIME type.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mimeType` | `string` | **Yes** | MIME type string |

| Returns | Description |
|---------|-------------|
| `Encoder \| undefined` | Encoder for the format |

Supported: `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/tiff`, `image/tiff-fx`, `image/bmp`, `image/x-bmp`, `image/x-icon`, `image/vnd.microsoft.icon`, `image/x-targa`, `image/x-tga`, `image/x-pvr`.

---

### `findEncoderForNamedImage(name: string): Encoder | undefined`

Returns the encoder by filename extension.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | **Yes** | Filename with extension |

| Returns | Description |
|---------|-------------|
| `Encoder \| undefined` | Encoder for the format |

Supports: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.tif`, `.tiff`, `.bmp`, `.ico`, `.cur`, `.tga`, `.pvr`. A `.cur` filename returns a `CurEncoder`, which writes the same container as ICO but with a `type` of 2 and hot spots.

```typescript
import { findEncoderForNamedImage } from 'image-in-browser';

const outputFile = 'output.webp';
const encoder = findEncoderForNamedImage(outputFile);
const bytes = encoder.encode({ image });
```

---

## Generic Decode/Encode

Convenience functions that auto-detect formats and perform one-step decode/encode.

### `decodeImage(opt: DecodeImageLargestOptions): MemoryImage | undefined`

Auto-detect format and decode. Uses `findDecoderForData` internally.

All frames of an animated image are decoded by default, each the size of the whole image. Pass `frameIndex` to decode only one frame and save time and memory.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `frameIndex` | `number` | No | all frames | Which frame to decode (for animations) |
| `largest` | `boolean` | No | `false` | For ICO: decode largest image in the file |

| Returns | Description |
|---------|-------------|
| `MemoryImage \| undefined` | Decoded image, or `undefined` if no decoder found |

```typescript
import { decodeImage } from 'image-in-browser';

const image = decodeImage({ data: fileBytes });
if (image) {
  console.log(`Decoded: ${image.width}x${image.height}, format: ${image.format}`);
}
```

---

### `decodeImageByMimeType(opt: DecodeImageByMimeTypeOptions): MemoryImage | undefined`

Decode by MIME type. Falls back to `decodeImage` if MIME type is unknown. Like `decodeImage`, all animation frames are decoded unless `frameIndex` is given.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `mimeType` | `string` | **Yes** | -- | MIME type |
| `frameIndex` | `number` | No | all frames | Frame to decode |
| `largest` | `boolean` | No | `false` | Decode largest ICO image |

```typescript
import { decodeImageByMimeType } from 'image-in-browser';

const image = decodeImageByMimeType({
  data: bytes,
  mimeType: 'image/png',
});
```

---

### `decodeNamedImage(opt: DecodeNamedImageOptions): MemoryImage | undefined`

Decode by filename extension. Falls back to `decodeImage` if extension is unknown. All animation frames are decoded unless `frameIndex` is given.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `name` | `string` | **Yes** | -- | Filename with extension |
| `frameIndex` | `number` | No | all frames | Frame to decode |
| `largest` | `boolean` | No | `false` | Decode largest ICO image |

```typescript
import { decodeNamedImage } from 'image-in-browser';

const image = decodeNamedImage({
  data: bytes,
  name: 'photo.jpg',
});
```

---

### `encodeImageByMimeType(opt: EncodeImageByMimeTypeOptions): Uint8Array | undefined`

Encode by MIME type.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `mimeType` | `string` | **Yes** | -- | Target MIME type |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data (ignored when the resolved encoder is `WebPEncoder`) |

```typescript
import { encodeImageByMimeType } from 'image-in-browser';

const webpBytes = encodeImageByMimeType({ image, mimeType: 'image/webp' });
```

---

### `encodeNamedImage(opt: EncodeNamedImageOptions): Uint8Array | undefined`

Encode by filename extension.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `name` | `string` | **Yes** | -- | Target filename (extension used) |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data (ignored when the resolved encoder is `WebPEncoder`) |

```typescript
import { encodeNamedImage } from 'image-in-browser';

const bytes = encodeNamedImage({ image, name: 'output.jpg' });
```

---

## Format-Specific Functions

Each format has dedicated `decode*` / `encode*` functions with format-specific options. All image decode functions return `MemoryImage | undefined` (`decodeJpgExif` returns `ExifData | undefined`). All encode functions return `Uint8Array`.

Decoders throw `LibError` for structurally malformed or oversized data, and most
return `undefined` when the file simply is not the expected format (for example
`JpegDecoder.startDecode`). However `JpegDecoder.decode` / `decodeJpg` throw
`LibError` for non-JPEG data, and some decoders return `undefined` for invalid
or unsupported headers. Encoding an empty image throws `LibError`. Corrupt or
truncated PNG pixel data or failed inflation returns `undefined`. See
[[Decoding Limits & Errors|Decoding-Limits]] for the full contract and limits.

### JPEG

#### `decodeJpg(opt: DecodeJpgOptions): MemoryImage | undefined`

Decodes a JPEG image.

```typescript
interface DecodeJpgOptions extends DecodeOptions {
  maxPixels?: number;  // Pixel limit; defaults to defaultMaxPixels
  scale?: number;      // Must be 1, 2, 4 or 8 (default: 1); other values throw LibError in JpegDecoder
}
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | JPEG file bytes |
| `maxPixels` | `number` | No | `defaultMaxPixels` | Maximum `width * height`; larger images throw `LibError` |
| `scale` | `number` | No | `1` | Downscale factor while decoding: 1, 2, 4 or 8 |

Scaled decoding reads the DCT coefficients at reduced resolution, so it is much
faster and uses less memory than decoding and resizing. The decoded size is the
JPEG size divided by `scale`, rounded up.

`decodeJpg` recognizes grayscale, grayscale+alpha, YCbCr, RGB, RGBA, CMYK and
Adobe YCCK color modes, using libjpeg's triangle filter for subsampled chroma.
At `scale: 8` box upsampling is always used; to request box replication at
other scales, use `new JpegDecoder(undefined, 1, false)`.

```typescript
import { decodeJpg } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
const thumb = decodeJpg({ data: jpgBytes, scale: 8 });
```

> [!NOTE]
> `scale` must be 1, 2, 4 or 8; any other value makes the `JpegDecoder`
> constructor throw `LibError`. See [[Decoding Limits & Errors|Decoding-Limits]]
> for `defaultMaxPixels`, `PixelBudget` and the error contract.

#### `encodeJpg(opt: EncodeJpgOptions): Uint8Array`

Encodes to JPEG format.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `quality` | `number` | No | `100` | Quality 1-100 (values clamped) |
| `chroma` | `JpegChroma` | No | `yuv444` | Chroma subsampling |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

```typescript
import { encodeJpg, JpegChroma } from 'image-in-browser';

const bytes = encodeJpg({ image, quality: 85, chroma: JpegChroma.yuv420 });
```

`encodeJpg` accepts grayscale, grayscale+alpha, RGB, RGBA and palette images
in any pixel format. It writes a 3-component YCbCr JPEG; grayscale is
replicated across RGB, palette channels are converted from the palette's
format, and alpha is composited over `image.backgroundColor` (white when the
image has no background color).

#### `decodeJpgExif(opt: DecodeOptions): ExifData | undefined`

Extracts only EXIF metadata from a JPEG without decoding the full image. Returns `undefined` if the EXIF data is missing or malformed; it does not throw for bad input.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | JPEG file bytes |

```typescript
import { decodeJpgExif } from 'image-in-browser';

const exif = decodeJpgExif({ data: jpgBytes });
if (exif) {
  console.log(`Camera: ${exif.imageIfd.get(0x010f)}`);
}
```

#### `injectJpgExif(opt: InjectJpgExifOptions): Uint8Array | undefined`

Injects EXIF data into an existing JPEG, replacing any existing EXIF. Returns `undefined` if the data cannot be injected (for example, it is not a JPEG), rather than throwing.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Original JPEG bytes |
| `exifData` | `ExifData` | **Yes** | New EXIF data to embed |

```typescript
import { injectJpgExif, ExifData } from 'image-in-browser';

const exif = new ExifData();
exif.imageIfd.make = 'My Camera';
exif.imageIfd.orientation = 1;
const newJpg = injectJpgExif({ data: originalJpg, exifData: exif });
```

### PNG

#### `decodePng(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | PNG file bytes |
| `frameIndex` | `number` | No | all frames | Frame to decode (for APNG) |

#### `encodePng(opt: EncodePngOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `singleFrame` | `boolean` | No | `false` | Encode only first frame of animation |
| `level` | `CompressionLevel` | No | `6` | Deflate compression level (0-9; `-1` is not supported by the deflate implementation) |
| `filter` | `PngFilterType` | No | `paeth` | PNG row filter type |
| `cicpData` | `PngCicpData` | No | -- | CICP color metadata |

```typescript
import { encodePng, PngFilterType } from 'image-in-browser';

const bytes = encodePng({ image, level: 9, filter: PngFilterType.paeth });
```

### GIF

#### `decodeGif(opt: DecodeMultiframeOptions): MemoryImage | undefined`

Decodes GIF images including animated GIFs. Pass `frameIndex` to decode one frame. With `frameIndex` omitted, every frame is decoded and attached to the main image through `image.frames` (each frame is canvas-sized).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | GIF file bytes |
| `frameIndex` | `number` | No | all frames | Frame to decode; omit to decode all frames |

#### `encodeGif(opt: EncodeGifOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode (can have frames; non-`uint8` frames without a palette are converted to 8-bit before quantization) |
| `singleFrame` | `boolean` | No | `false` | Encode only first frame |
| `repeat` | `number` | No | `0` | Loop count for non-animated/single-frame output; ignored for animated images, which use `image.loopCount` |
| `numColors` | `number` | No | `256` | Number of colors in the generated palette |
| `samplingFactor` | `number` | No | `10` | Quantization sampling rate |
| `dither` | `DitherKernel` | No | `floydSteinberg` | Dithering algorithm |
| `ditherSerpentine` | `boolean` | No | `false` | Serpentine dither scan |

```typescript
import { encodeGif, DitherKernel } from 'image-in-browser';

animatedImage.loopCount = 3; // animated encodes use image.loopCount
const gifBytes = encodeGif({
  image: animatedImage,
  numColors: 128,
  samplingFactor: 10,
  dither: DitherKernel.floydSteinberg,
});
```

### WebP

#### `decodeWebP(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | WebP file bytes |
| `frameIndex` | `number` | No | Frame to decode; omit to decode all frames |

> [!NOTE]
> For multiframe decoders (`decodePng`, `decodeGif`, `decodeWebP`,
> `decodeTiff`), omitting `frameIndex` decodes all frames.

#### `encodeWebP(opt: EncodeWebPOptions): Uint8Array`

Encodes a WebP image. **Lossless by default**; set `lossless: false` for lossy VP8 encoding.

```typescript
interface EncodeWebPOptions extends EncodeOptions {
  singleFrame?: boolean;
  exact?: boolean;        // Keep color under fully transparent pixels (default: true)
  lossless?: boolean;     // Default: true
  quality?: number;       // Lossy quality 0-100 (default: 75)
  method?: number;        // Lossy effort 0-6 (default: 4)
  alphaQuality?: number;  // Lossy alpha quality 0-100 (default: 100)
}
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `singleFrame` | `boolean` | No | `false` | Encode only the first frame of an animation |
| `lossless` | `boolean` | No | `true` | Use VP8L lossless encoding |
| `quality` | `number` | No | `75` | Lossy quality, 0-100 |
| `method` | `number` | No | `4` | Lossy effort, 0-6 |
| `alphaQuality` | `number` | No | `100` | Lossy alpha plane quality, 0-100 |
| `exact` | `boolean` | No | `true` | Preserve the color under fully transparent pixels |

`quality`, `method` and `alphaQuality` only apply when `lossless` is `false`.
Clearing `exact` drops the hidden color under fully transparent pixels, which
can save 15-20% on images with large transparent areas.

An image with multiple frames is written as an animation unless `singleFrame`
is set. A frame larger than the canvas is refused with `LibError`, because
libwebp rejects such a file instead of skipping the frame.

> [!NOTE]
> `encodeWebP` does not honor `skipExif`; if the image has EXIF data it is
> written to the WebP container. Remove it from the image first if it must be
> omitted.

```typescript
import { encodeWebP } from 'image-in-browser';

const exact = encodeWebP({ image });                  // lossless
const small = encodeWebP({ image, lossless: false, quality: 75 });
```

### TIFF

#### `decodeTiff(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | TIFF file bytes |
| `frameIndex` | `number` | No | Page/frame to decode; omit to decode all pages |

#### `encodeTiff(opt: EncodeAnimatedOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `singleFrame` | `boolean` | No | `false` | When `true`, write only the first frame as one page; when `false`/omitted, every frame in `image.frames` is written as a page |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

> [!NOTE]
> The TIFF encoder writes one uncompressed strip per page. Multi-page images
> produce one IFD per frame with `SubfileType = 2` and `PageNumber` tags; tiny
> frames (`<= 4` bytes of pixel data) are padded so `StripOffsets` is written
> out-of-line. Decoding supports JPEG-compressed strips/tiles with
> `JPEGTables` and planar JPEG. See
> [[Decoders & Encoders|Decoders-and-Encoders]] and [[TIFF Internals|TIFF-Internals]].

### BMP

#### `decodeBmp(opt: DecodeOptions): MemoryImage | undefined`
#### `encodeBmp(opt: EncodeOptions): Uint8Array`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` / `image` | `TypedArray` / `MemoryImage` | **Yes** | Input |

```typescript
import { decodeBmp, encodeBmp } from 'image-in-browser';
const img = decodeBmp({ data: bmpBytes });
if (!img) throw new Error('Decode failed');
const bytes = encodeBmp({ image: img });
```

### ICO

#### `decodeIco(opt: DecodeImageLargestOptions): MemoryImage | undefined`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | ICO file bytes |
| `largest` | `boolean` | No | Decode largest icon (recommended) |
| `frameIndex` | `number` | No | Specific icon index |

#### `encodeIco(opt: EncodeAnimatedOptions): Uint8Array`

#### `encodeIcoImages(opt: EncodeIcoImagesOptions): Uint8Array`

Encodes multiple `MemoryImage` instances into a single `.ico` file.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `images` | `MemoryImage[]` | **Yes** | Array of images (e.g., 16x16, 32x32, 64x64) |

```typescript
import { encodeIcoImages } from 'image-in-browser';

const icoBytes = encodeIcoImages({ images: [icon16, icon32, icon64] });
```

#### CUR (cursors)

There is no `encodeCur` top-level function. Use `CurEncoder` from the codec
classes (or `findEncoderForNamedImage('cursor.cur')`). It writes the same
container as `IcoEncoder` with `IcoType.cur`; pass a map from image index to a
`Point` hot spot.

```typescript
import { CurEncoder, Point } from 'image-in-browser';

const curBytes = new CurEncoder(
  new Map([[0, new Point(16, 16)]])
).encode({ image: cursor });
```

CUR files cannot be decoded: `IcoInfo.read` rejects `IcoType.cur`.

### TGA

#### `decodeTga(opt: DecodeMultiframeOptions): MemoryImage | undefined`
#### `encodeTga(opt: EncodeOptions): Uint8Array`

TGA decoding follows [[Decoders & Encoders|Decoders-and-Encoders]]: uncompressed
and RLE color-mapped, true-color and 8-bit grayscale images are supported, while
16-bit grayscale, `none` and the reserved image types return `undefined`.
`encodeTga` writes uncompressed 24-bit RGB or 32-bit RGBA.

### PNM

#### `decodePnm(opt: DecodeOptions): MemoryImage | undefined`

Decodes PBM (P1/P4), PGM (P2/P5) and PPM (P3/P6). PBM uses 1 = black and 0 =
white, and binary P4 rows are packed MSB-first. Binary P5/P6 files with
`maxval > 255` read two big-endian bytes per sample into a 16-bit image.
Samples are clamped to `0..maxval` and scaled to the selected output format's
range; the header accepts any PNM whitespace and `#` comments. See
[[Decoders & Encoders|Decoders-and-Encoders]].

*(No PNM encoder)*

### PSD

#### `decodePsd(opt: DecodeOptions): MemoryImage | undefined`

*(No PSD encoder)*

### PVR

#### `decodePvr(opt: DecodeOptions): MemoryImage | undefined`
#### `encodePvr(opt: EncodeOptions): Uint8Array`

---

## Complete Function Index

| Function | Returns |
|----------|---------|
| `decodeImage(opt)` | `MemoryImage \| undefined` |
| `decodeImageByMimeType(opt)` | `MemoryImage \| undefined` |
| `decodeNamedImage(opt)` | `MemoryImage \| undefined` |
| `encodeImageByMimeType(opt)` | `Uint8Array \| undefined` |
| `encodeNamedImage(opt)` | `Uint8Array \| undefined` |
| `decodeJpg(opt)` | `MemoryImage \| undefined` |
| `encodeJpg(opt)` | `Uint8Array` |
| `decodeJpgExif(opt)` | `ExifData \| undefined` |
| `injectJpgExif(opt)` | `Uint8Array \| undefined` |
| `decodePng(opt)` | `MemoryImage \| undefined` |
| `encodePng(opt)` | `Uint8Array` |
| `decodeGif(opt)` | `MemoryImage \| undefined` |
| `encodeGif(opt)` | `Uint8Array` |
| `decodeWebP(opt)` | `MemoryImage \| undefined` |
| `encodeWebP(opt)` | `Uint8Array` |
| `decodeTiff(opt)` | `MemoryImage \| undefined` |
| `encodeTiff(opt)` | `Uint8Array` |
| `decodeBmp(opt)` | `MemoryImage \| undefined` |
| `encodeBmp(opt)` | `Uint8Array` |
| `decodeIco(opt)` | `MemoryImage \| undefined` |
| `encodeIco(opt)` | `Uint8Array` |
| `encodeIcoImages(opt)` | `Uint8Array` |
| `decodeTga(opt)` | `MemoryImage \| undefined` |
| `encodeTga(opt)` | `Uint8Array` |
| `decodePnm(opt)` | `MemoryImage \| undefined` |
| `decodePsd(opt)` | `MemoryImage \| undefined` |
| `decodePvr(opt)` | `MemoryImage \| undefined` |
| `encodePvr(opt)` | `Uint8Array` |
| `findDecoderForData(data)` | `Decoder \| undefined` |
| `findDecoderForFormat(format)` | `Decoder \| undefined` |
| `findDecoderForMimeType(mime)` | `Decoder \| undefined` |
| `findDecoderForNamedImage(name)` | `Decoder \| undefined` |
| `findEncoderForData(data)` | `Encoder \| undefined` |
| `findEncoderForMimeType(mime)` | `Encoder \| undefined` |
| `findEncoderForNamedImage(name)` | `Encoder \| undefined` |
| `findFormatForData(data)` | `ImageFormat` |

## Related Pages

- [[Decoders & Encoders|Decoders-and-Encoders]] -- The classes these helpers wrap.
- [[Decoding Limits & Errors|Decoding-Limits]] -- `maxPixels`, `scale` and error behavior.
- [[API Overview|API-Overview]] -- Where each helper sits in the API.
- [[Examples & Cookbook|Examples-and-Cookbook]] -- Usage recipes.

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
