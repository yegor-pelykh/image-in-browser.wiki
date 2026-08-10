# Top-Level Functions

Convenience functions exported directly from `image-in-browser`. These wrap the format-specific decoders and encoders with simple option objects.

All these functions are re-exported from `src/index.ts` and are available as direct named imports. They are the recommended entry point for most use cases.

---

## Auto-Detection Functions

Functions that find decoders and encoders by file data, MIME type, or filename extension. Also includes format identification and the general-purpose decode/encode entry points.

Each function is documented below with full parameter tables and code examples.

### `findDecoderForData(data: TypedArray): Decoder | undefined`

Scans all 11 decoders to find one that can decode `data`. Each decoder checks its file signature against the binary header.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Raw image file bytes |

| Returns | Description |
|---------|-------------|
| `Decoder \| undefined` | The matching decoder, or `undefined` if no format matches |

> [!WARNING]
> This is slower than using a specific decoder because it tests against every format. Use `findDecoderForMimeType` or `findDecoderForFormat` when you know the format. Checking order: JPEG → PNG → GIF → WebP → TIFF → PSD → BMP → PNM → TGA → ICO → PVR.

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

Identifies the format of raw bytes without creating a full decoder instance.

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

Supported: `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/tiff`, `image/bmp`, `image/x-icon`, `image/x-tga`, `image/x-pvr`.

---

### `findEncoderForNamedImage(name: string): Encoder | undefined`

Returns the encoder by filename extension.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | **Yes** | Filename with extension |

| Returns | Description |
|---------|-------------|
| `Encoder \| undefined` | Encoder for the format |

Supports: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.tif`, `.tiff`, `.bmp`, `.ico`, `.cur`, `.tga`, `.pvr`.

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

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `frameIndex` | `number` | No | `0` | Which frame to decode (for animations) |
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

Decode by MIME type. Falls back to `decodeImage` if MIME type is unknown.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `mimeType` | `string` | **Yes** | -- | MIME type |
| `frameIndex` | `number` | No | `0` | Frame to decode |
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

Decode by filename extension. Falls back to `decodeImage` if extension is unknown.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | Image file bytes |
| `name` | `string` | **Yes** | -- | Filename with extension |
| `frameIndex` | `number` | No | `0` | Frame to decode |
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
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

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
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

```typescript
import { encodeNamedImage } from 'image-in-browser';

const bytes = encodeNamedImage({ image, name: 'output.jpg' });
```

---

## Format-Specific Functions

Each format has dedicated `decode*` / `encode*` functions with format-specific options. All decode functions return `MemoryImage | undefined`. All encode functions return `Uint8Array`.

### JPEG

#### `decodeJpg(opt: DecodeOptions): MemoryImage | undefined`

Decodes a JPEG image.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | JPEG file bytes |

```typescript
import { decodeJpg } from 'image-in-browser';
const image = decodeJpg({ data: jpgBytes });
```

#### `encodeJpg(opt: EncodeJpgOptions): Uint8Array`

Encodes to JPEG format.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `quality` | `number` | No | `100` | Quality 0-100 |
| `chroma` | `JpegChroma` | No | `yuv444` | Chroma subsampling |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

```typescript
import { encodeJpg, JpegChroma } from 'image-in-browser';

const bytes = encodeJpg({ image, quality: 85, chroma: JpegChroma.yuv420 });
```

#### `decodeJpgExif(opt: DecodeOptions): ExifData | undefined`

Extracts only EXIF metadata from a JPEG without decoding the full image.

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

Injects EXIF data into an existing JPEG, replacing any existing EXIF.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | Original JPEG bytes |
| `exifData` | `ExifData` | **Yes** | New EXIF data to embed |

```typescript
import { injectJpgExif, ExifData, ExifEntry } from 'image-in-browser';

const exif = new ExifData();
// ... populate exif ...
const newJpg = injectJpgExif({ data: originalJpg, exifData: exif });
```

### PNG

#### `decodePng(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | PNG file bytes |
| `frameIndex` | `number` | No | `0` | Frame to decode (for APNG) |

#### `encodePng(opt: EncodePngOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `singleFrame` | `boolean` | No | `false` | Encode only first frame of animation |
| `level` | `CompressionLevel` | No | `6` | Deflate compression level (-1 to 9) |
| `filter` | `PngFilterType` | No | `paeth` | PNG row filter type |
| `cicpData` | `PngCicpData` | No | -- | CICP color metadata |

```typescript
import { encodePng, PngFilterType } from 'image-in-browser';

const bytes = encodePng({ image, level: 9, filter: PngFilterType.paeth });
```

### GIF

#### `decodeGif(opt: DecodeMultiframeOptions): MemoryImage | undefined`

Decodes GIF images including animated GIFs. The first frame's image is returned; subsequent frames are accessible via `image.frames`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `TypedArray` | **Yes** | -- | GIF file bytes |
| `frameIndex` | `number` | No | `0` | Frame to decode |

#### `encodeGif(opt: EncodeGifOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode (can have frames) |
| `singleFrame` | `boolean` | No | `false` | Encode only first frame |
| `repeat` | `number` | No | `0` | Animation loop count (0 = infinite) |
| `samplingFactor` | `number` | No | `10` | Quantization sampling rate |
| `dither` | `DitherKernel` | No | `floydSteinberg` | Dithering algorithm |
| `ditherSerpentine` | `boolean` | No | `false` | Serpentine dither scan |

```typescript
import { encodeGif, DitherKernel } from 'image-in-browser';

const gifBytes = encodeGif({
  image: animatedImage,
  repeat: 3,
  samplingFactor: 10,
  dither: DitherKernel.floydSteinberg,
});
```

### WebP

#### `decodeWebP(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | WebP file bytes |
| `frameIndex` | `number` | No | Frame to decode |

#### `encodeWebP(opt: EncodeOptions): Uint8Array`

Encodes lossless WebP.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

### TIFF

#### `decodeTiff(opt: DecodeMultiframeOptions): MemoryImage | undefined`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `TypedArray` | **Yes** | TIFF file bytes |
| `frameIndex` | `number` | No | Page/frame to decode |

#### `encodeTiff(opt: EncodeAnimatedOptions): Uint8Array`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `MemoryImage` | **Yes** | -- | Image to encode |
| `singleFrame` | `boolean` | No | `false` | Encode only first page |
| `skipExif` | `boolean` | No | `false` | Omit EXIF data |

### BMP

#### `decodeBmp(opt: DecodeOptions): MemoryImage | undefined`
#### `encodeBmp(opt: EncodeOptions): Uint8Array`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` / `image` | `TypedArray` / `MemoryImage` | **Yes** | Input |

```typescript
import { decodeBmp, encodeBmp } from 'image-in-browser';
const img = decodeBmp({ data: bmpBytes });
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

### TGA

#### `decodeTga(opt: DecodeMultiframeOptions): MemoryImage | undefined`
#### `encodeTga(opt: EncodeOptions): Uint8Array`

### PNM

#### `decodePnm(opt: DecodeOptions): MemoryImage | undefined`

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

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[API Overview|API-Overview]] | [[Examples & Cookbook|Examples-and-Cookbook]]
