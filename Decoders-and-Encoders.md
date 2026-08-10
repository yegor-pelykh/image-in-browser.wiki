# Decoders & Encoders

All decoders implement the `Decoder` interface. All encoders implement the `Encoder` interface. These are the low-level format-specific codecs.

---

## Decoder Interface

```typescript
interface Decoder {
  readonly format: ImageFormat;
  readonly numFrames: number;
  isValidFile(bytes: Uint8Array): boolean;
  startDecode(bytes: Uint8Array): DecodeInfo | undefined;
  decode(opt: DecoderDecodeOptions): MemoryImage | undefined;
  decodeFrame(frameIndex: number): MemoryImage | undefined;
}
```

### `DecoderDecodeOptions`

```typescript
interface DecoderDecodeOptions {
  bytes: Uint8Array;        // Raw file bytes
  frameIndex?: number;      // Frame to decode (0-based, default: 0)
}
```

### `DecodeInfo`

```typescript
interface DecodeInfo {
  width: number;
  height: number;
  backgroundColor: Color | undefined;
  numFrames: number;
}
```

Returned by `startDecode()` for metadata-only inspection without fully decoding pixel data.

---

## Encoder Interface

```typescript
interface Encoder {
  readonly supportsAnimation: boolean;
  encode(opt: EncoderEncodeOptions): Uint8Array;
}
```

### `EncoderEncodeOptions`

```typescript
interface EncoderEncodeOptions {
  image: MemoryImage;
  singleFrame?: boolean;    // Encode only first frame (for animations)
  skipExif?: boolean;       // Omit EXIF metadata
}
```

---

## Decoder Implementations

### `BmpDecoder`

Decodes BMP (Windows Bitmap) images.

- **Format:** `ImageFormat.bmp`
- **Bit depths:** 1, 4, 8, 16, 24, 32 bpp
- **Compression:** RGB, RLE4, RLE8, bitfields

```typescript
import { BmpDecoder } from 'image-in-browser';

const decoder = new BmpDecoder();
if (decoder.isValidFile(bytes)) {
  const image = decoder.decode({ bytes });
}
```

### `GifDecoder`

Decodes GIF images (including animated GIFs).

- **Format:** `ImageFormat.gif`
- **Supports:** Animations, transparency, interlacing
- **`numFrames`:** Returns total frame count for animations

```typescript
import { GifDecoder } from 'image-in-browser';

const decoder = new GifDecoder();
for (let i = 0; i < decoder.numFrames; i++) {
  const frame = decoder.decodeFrame(i);
  console.log(`Frame ${i}: ${frame.width}x${frame.height}`);
}
```

### `IcoDecoder`

Decodes ICO (Windows Icon) and CUR (cursor) files.

- **Format:** `ImageFormat.ico`
- **Additional method:** `decodeImageLargest(bytes: Uint8Array): MemoryImage | undefined`

```typescript
import { IcoDecoder } from 'image-in-browser';

const decoder = new IcoDecoder();
const image = decoder.decodeImageLargest(bytes); // Get the largest icon
```

### `JpegDecoder`

Decodes JPEG images.

- **Format:** `ImageFormat.jpg`
- **Supports:** Baseline, progressive, 4:4:4, 4:2:2, 4:2:0 subsampling
- **Color spaces:** YCbCr, RGB, CMYK (limited), grayscale

```typescript
import { JpegDecoder } from 'image-in-browser';
const image = new JpegDecoder().decode({ bytes });
```

### `PngDecoder`

Decodes PNG images (including animated APNG).

- **Format:** `ImageFormat.png`
- **Supports:** All color types (grayscale, RGB, indexed, grayscale+alpha, RGBA), bit depths 1-16, interlaced
- **APNG:** Full animated PNG support via `numFrames` / `decodeFrame`

```typescript
import { PngDecoder } from 'image-in-browser';
const decoder = new PngDecoder();
const image = decoder.decode({ bytes, frameIndex: 0 });
```

### `PnmDecoder`

Decodes PNM (Portable Anymap) images: PBM (P1/P4), PGM (P2/P5), PPM (P3/P6).

- **Format:** `ImageFormat.pnm`
- **Supports:** ASCII and binary PNM variants

### `PsdDecoder`

Decodes Adobe Photoshop PSD files.

- **Format:** `ImageFormat.psd`
- **Supports:** Layers, channels, blending, layer effects
- → See [[PSD Format Internals|PSD-Format]] for detailed PSD information

### `PvrDecoder`

Decodes PVR (PowerVR texture) files.

- **Format:** `ImageFormat.pvr`
- **Supports:** PVRTC, ETC1, ETC2, DXT1-DXT5, RGBA formats

### `TgaDecoder`

Decodes TGA (Truevision Targa) images.

- **Format:** `ImageFormat.tga`
- **Supports:** Compressed and uncompressed, 8-32 bpp, RLE

### `TiffDecoder`

Decodes TIFF images.

- **Format:** `ImageFormat.tiff`
- **Supports:** Multi-page, various compression (LZW, Deflate, PackBits, CCITT Fax, JPEG)
- → See [[TIFF Internals|TIFF-Internals]] for detailed TIFF information

### `WebPDecoder`

Decodes WebP images (both lossy VP8 and lossless VP8L).

- **Format:** `ImageFormat.webp`
- **Supports:** Lossy, lossless, animated, alpha, ICC profiles
- → See [[WebP Internals|WebP-Internals]] for VP8/VP8L internals

### `DibDecoder`

Decodes DIB (Device Independent Bitmap) data (used internally by BMP and ICO decoders).

---

## Encoder Implementations

### `BmpEncoder`

Encodes to BMP format.

- **Output:** Uncompressed 24-bit or 32-bit BMP

```typescript
import { BmpEncoder } from 'image-in-browser';
const bmpBytes = new BmpEncoder().encode({ image });
```

### `GifEncoder`

Encodes to GIF format, including animations.

#### `GifEncoderInitOptions`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `delay` | `number` | `80` | Frame delay in milliseconds |
| `repeat` | `number` | `0` | Animation repeat count (0=infinite) |
| `samplingFactor` | `number` | `10` | Quantization sampling |
| `dither` | `DitherKernel` | `floydSteinberg` | Dither algorithm |
| `ditherSerpentine` | `boolean` | `false` | Serpentine dither scan |
| `ditherScanOrder` | `DitherScanOrder` | -- | Scan order |
| `ditherStrength` | `number` | -- | Dither strength |
| `dispose` | `number` | `2` | Frame disposal mode |

```typescript
import { GifEncoder, DitherKernel } from 'image-in-browser';

const encoder = new GifEncoder({
  repeat: 3,
  dither: DitherKernel.floydSteinberg,
  samplingFactor: 10,
});
const gifBytes = encoder.encode({ image });
```

### `IcoEncoder`

Encodes to ICO format.

```typescript
import { IcoEncoder } from 'image-in-browser';

const encoder = new IcoEncoder();
const icoBytes = encoder.encode({ image });

// Or encode multiple images into one ICO
const icoBytes = encoder.encodeImages([img16, img32, img64]);
```

### `JpegEncoder`

Encodes to JPEG format.

#### Constructor

```typescript
constructor(quality?: number);  // 0-100, default: 100
```

#### `JpegEncoderEncodeOptions`

```typescript
interface JpegEncoderEncodeOptions extends EncoderEncodeOptions {
  chroma?: JpegChroma;  // yuv444 or yuv420
}
```

```typescript
import { JpegEncoder, JpegChroma } from 'image-in-browser';

const encoder = new JpegEncoder(85);
const jpgBytes = encoder.encode({ image, chroma: JpegChroma.yuv420 });
```

### `PngEncoder`

Encodes to PNG format, including animated PNG (APNG).

#### `PngEncoderInitOptions`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `filter` | `PngFilterType` | `paeth` | PNG filter type |
| `level` | `CompressionLevel` | `6` | Deflate compression level |
| `pixelDimensions` | `PngPhysicalPixelDimensions` | -- | Physical pixel dimensions |
| `cicpData` | `PngCicpData` | -- | CICP color data |

```typescript
import { PngEncoder, PngFilterType } from 'image-in-browser';

const encoder = new PngEncoder({
  level: 9,
  filter: PngFilterType.paeth,
});
const pngBytes = encoder.encode({ image });
```

### `PvrEncoder`

Encodes to PVR texture format.

```typescript
import { PvrEncoder } from 'image-in-browser';
const pvrBytes = new PvrEncoder().encode({ image });
```

### `TgaEncoder`

Encodes to TGA format.

```typescript
import { TgaEncoder } from 'image-in-browser';
const tgaBytes = new TgaEncoder().encode({ image });
```

### `TiffEncoder`

Encodes to TIFF format (supports multi-frame).

```typescript
import { TiffEncoder } from 'image-in-browser';
const tiffBytes = new TiffEncoder().encode({ image, singleFrame: false });
```

### `WebPEncoder`

Encodes to WebP lossless format.

```typescript
import { WebPEncoder } from 'image-in-browser';
const webpBytes = new WebPEncoder().encode({ image });
```

### `WinEncoder`

Internal encoder used by ICO format for BMP header encoding within ICO containers.

---

## Validation Pattern

All decoders implement `isValidFile`, allowing format detection without full decoding:

```typescript
import {
  JpegDecoder,
  PngDecoder,
  WebPDecoder,
} from 'image-in-browser';

const decoders = [
  new JpegDecoder(),
  new PngDecoder(),
  new WebPDecoder(),
];

for (const decoder of decoders) {
  if (decoder.isValidFile(bytes)) {
    console.log(`Detected: ${decoder.format}`);
    const image = decoder.decode({ bytes });
    break;
  }
}
```

---

[[Home]] | [[Image Formats|Image-Formats]] | [[EXIF Metadata|EXIF]] | [[Top-Level Functions|Top-Level-Functions]]
