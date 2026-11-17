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
  frameIndex?: number;      // Frame to decode; omit to decode all frames
}
```

`decode` decodes every frame of an animated image into a `MemoryImage` whose
frames are all the size of the whole image. Pass `frameIndex` to decode only one
frame. `startDecode` parses the headers, and `decodeFrame` then decodes frames
one at a time.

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

### Errors

Decoders wrap unexpected exceptions in `LibError`, so malformed data only throws
a library error. Invalid or oversized images throw `LibError`; a file of the
wrong format makes `isValidFile` return `false` and `startDecode` return
`undefined`. Corrupt or truncated PNG pixel data returns `undefined` from
`PngDecoder.decode`. See [[Decoding Limits & Errors|Decoding-Limits]] for the
complete contract.

---

## Decoding Limits

Every decoder has a maximum pixel count, checked before pixel buffers are
allocated. The shared default is `defaultMaxPixels` (`1 << 28`, i.e. 16384 x
16384). An animated decode is limited to that many pixels across all frames,
tracked by `PixelBudget`. A value `<= 0` disables the limit.

```typescript
import { setDefaultMaxPixels, PngDecoder } from 'image-in-browser';

setDefaultMaxPixels(1 << 26);       // change the shared default
const decoder = new PngDecoder(1 << 24); // per-decoder override
```

Most decoders take `maxPixels` as their first constructor argument:

| Decoder | Constructor |
|---------|-------------|
| `BmpDecoder` | `constructor(forceRgba = false, maxPixels?: number)` |
| `IcoDecoder` | `constructor(maxPixels?: number)` |
| `JpegDecoder` | `constructor(maxPixels?: number, scale = 1)` |
| `PngDecoder` | `constructor(maxPixels?: number)` |
| `PnmDecoder` | `constructor(maxPixels?: number)` |
| `PsdDecoder` | `constructor(maxPixels?: number)` |
| `PvrDecoder` | `constructor(maxPixels?: number)` |
| `TgaDecoder` | `constructor(maxPixels?: number)` |
| `TiffDecoder` | `constructor(maxPixels?: number)` |

`GifDecoder` and `WebPDecoder` take optional bytes instead, and expose a
mutable `maxPixels` property:

```typescript
const decoder = new GifDecoder();
decoder.maxPixels = 1 << 24;
```

See [[Decoding Limits & Errors|Decoding-Limits]] for the complete error contract
and the `PixelBudget` API.

### `PixelBudget`

Tracks the pixels of animation frames and throws once they exceed `maxPixels`.

```typescript
class PixelBudget {
  readonly maxPixels: number;
  readonly what: string;
  constructor(maxPixels: number, opt?: { what?: string });
  add(width: number, height: number, count?: number): void;
}
```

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

Encoding an empty image throws `LibError`. `skipExif` is honored by the encoders
that support EXIF; `WebPEncoder` currently always writes the image's EXIF.

---

## Decoder Implementations

### `BmpDecoder`

Decodes BMP (Windows Bitmap) images.

- **Format:** `ImageFormat.bmp`
- **Bit depths:** 1, 4, 8, 16, 24, 32 bpp
- **Compression:** RGB, RLE4, RLE8, bitfields
- **Constructor:** `new BmpDecoder(forceRgba = false, maxPixels?)`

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
- **Limit:** mutable `maxPixels` property

```typescript
import { GifDecoder } from 'image-in-browser';

const decoder = new GifDecoder();
decoder.startDecode(bytes);
for (let i = 0; i < decoder.numFrames; i++) {
  const frame = decoder.decodeFrame(i);
  console.log(`Frame ${i}: ${frame.width}x${frame.height}`);
}
```

### `IcoDecoder`

Decodes ICO (Windows Icon) files. CUR files are not decoded: `IcoInfo.read`
rejects `IcoType.cur`.

- **Format:** `ImageFormat.ico`
- **Additional method:** `decodeImageLargest(bytes: Uint8Array): MemoryImage | undefined`
- **Constructor:** `new IcoDecoder(maxPixels?)`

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
- **Constructor:** `new JpegDecoder(maxPixels?, scale = 1)`
- **Properties:** `maxPixels`, `scale`

`scale` may be 1, 2, 4 or 8 and decodes the image at a reduced size while
reading the DCT coefficients. The decoded size is the JPEG size divided by
`scale`, rounded up.

```typescript
import { JpegDecoder } from 'image-in-browser';

const image = new JpegDecoder().decode({ bytes });
const thumb = new JpegDecoder(undefined, 8).decode({ bytes });
```

> [!NOTE]
> `JpegDecoder.defaultMaxPixels` is deprecated; use `defaultMaxPixels` and
> `setDefaultMaxPixels` instead.

### `PngDecoder`

Decodes PNG images (including animated APNG).

- **Format:** `ImageFormat.png`
- **Supports:** All color types (grayscale, RGB, indexed, grayscale+alpha, RGBA), bit depths 1-16, interlaced
- **APNG:** Full animated PNG support via `numFrames` / `decodeFrame`
- **Constructor:** `new PngDecoder(maxPixels?)`
- **Corrupt pixels:** `decode` returns `undefined` for truncated rows or an unknown filter type

```typescript
import { PngDecoder } from 'image-in-browser';
const decoder = new PngDecoder();
const image = decoder.decode({ bytes, frameIndex: 0 });
```

### `PnmDecoder`

Decodes PNM (Portable Anymap) images: PBM (P1/P4), PGM (P2/P5), PPM (P3/P6).

- **Format:** `ImageFormat.pnm`
- **Supports:** ASCII and binary PNM variants
- **Constructor:** `new PnmDecoder(maxPixels?)`

### `PsdDecoder`

Decodes Adobe Photoshop PSD files.

- **Format:** `ImageFormat.psd`
- **Supports:** Layers, channels, blending, layer effects
- **Constructor:** `new PsdDecoder(maxPixels?)` — the limit applies to the image and to each layer
- **Properties:** `info: PsdImage | undefined`
- → See [[PSD Format Internals|PSD-Format]] for detailed PSD information

### `PvrDecoder`

Decodes PVR (PowerVR texture) files.

- **Format:** `ImageFormat.pvr`
- **Supports:** PVRTC 2bpp and 4bpp (RGB and RGBA), in PVR2, PVR3 and Apple containers
- **Constructor:** `new PvrDecoder(maxPixels?)`

### `TgaDecoder`

Decodes TGA (Truevision Targa) images.

- **Format:** `ImageFormat.tga`
- **Supports:** Compressed and uncompressed, 8-32 bpp, RLE
- **Constructor:** `new TgaDecoder(maxPixels?)`

### `TiffDecoder`

Decodes TIFF images.

- **Format:** `ImageFormat.tiff`
- **Supports:** Multi-page, various compression (LZW, Deflate, PackBits, CCITT Fax, JPEG)
- **Constructor:** `new TiffDecoder(maxPixels?)`
- **Properties:** `info: TiffInfo | undefined`, `exifData: ExifData | undefined`
- → See [[TIFF Internals|TIFF-Internals]] for detailed TIFF information

### `WebPDecoder`

Decodes WebP images (both lossy VP8 and lossless VP8L).

- **Format:** `ImageFormat.webp`
- **Supports:** Lossy, lossless, animated, alpha, ICC profiles (see [[ICC Profiles|ICC-Profiles]])
- **Limit:** mutable `maxPixels` property
- → See [[WebP Internals|WebP-Internals]] for VP8/VP8L internals

### `DibDecoder`

Decodes DIB (Device Independent Bitmap) data (used internally by BMP and ICO decoders).

---

## Encoder Implementations

### `BmpEncoder`

Encodes to BMP format.

- **Output:** Uncompressed indexed (1/4/8 bpp), 24-bit RGB, or 32-bit RGBA BMP; 24/32-bit output uses bitfields
- **Alpha:** only 32-bit output keeps alpha

```typescript
import { BmpEncoder } from 'image-in-browser';
const bmpBytes = new BmpEncoder().encode({ image });
```

### `CurEncoder`

Encodes Windows CUR cursor files. Extends `WinEncoder`, like `IcoEncoder`, but
sets the container type to `IcoType.cur`.

#### Constructor

```typescript
constructor(hotSpots?: Map<number, Point>);
```

`hotSpots` maps an image index (in the order passed to `encode`/`encodeImages`)
to its `Point` hot spot. Missing entries use `(0, 0)`.

```typescript
import { CurEncoder, Point } from 'image-in-browser';

const encoder = new CurEncoder(new Map([[0, new Point(8, 8)]]));
const curBytes = encoder.encode({ image });
```

### `GifEncoder`

Encodes to GIF format, including animations.

#### `GifEncoderInitOptions`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `delay` | `number` | `80` | Frame delay in milliseconds |
| `repeat` | `number` | `0` | Animation repeat count (0=infinite) |
| `numColors` | `number` | `256` | Number of colors in the generated palette |
| `samplingFactor` | `number` | `10` | Quantization sampling |
| `dither` | `DitherKernel` | `floydSteinberg` | Dither algorithm |
| `ditherSerpentine` | `boolean` | `false` | Serpentine dither scan |
| `ditherScanOrder` | `DitherScanOrder` | -- | Scan order |
| `ditherStrength` | `number` | `1` | Dither strength |
| `dispose` | `number` | `2` | Frame disposal mode |

```typescript
import { GifEncoder, DitherKernel } from 'image-in-browser';

const encoder = new GifEncoder({
  repeat: 3,
  numColors: 128,
  dither: DitherKernel.floydSteinberg,
  samplingFactor: 10,
});
const gifBytes = encoder.encode({ image });
```

> [!NOTE]
> `ditherScanOrder` is declared in `GifEncoderInitOptions`, but the constructor
> currently does not apply it. Use `ditherSerpentine` for serpentine scanning.

### `IcoEncoder`

Encodes to ICO format. Extends `WinEncoder`; each image is stored as a PNG
payload, and sizes are limited to 256x256.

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

The image's ICC profile is written as APP2 segments (see
[[ICC Profiles|ICC-Profiles]]). A profile too large for JPEG's 16-bit segment
lengths throws `LibError`.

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

- **Output:** Uncompressed 24-bit RGB or 32-bit RGBA only
- Grayscale and grayscale+alpha images are written as RGB/RGBA; palettes are expanded
- The encoder supports a single image (`supportsAnimation` is `false`)

```typescript
import { TgaEncoder } from 'image-in-browser';
const tgaBytes = new TgaEncoder().encode({ image });
```

### `TiffEncoder`

Encodes to TIFF format.

- **Output:** A single uncompressed page, photometric grayscale, palette or RGB
- Multi-page TIFF is decode-only (`supportsAnimation` is `false`)

```typescript
import { TiffEncoder } from 'image-in-browser';
const tiffBytes = new TiffEncoder().encode({ image });
```

### `WebPEncoder`

Encodes to WebP, lossless by default.

#### Constructor

```typescript
constructor(
  exact: boolean = true,
  lossless: boolean = true,
  quality: number = 75,
  method: number = 4,
  alphaQuality: number = 100
);
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `exact` | `true` | Preserve the color under fully transparent pixels |
| `lossless` | `true` | Use VP8L lossless coding; `false` selects lossy VP8 |
| `quality` | `75` | Lossy quality, 0-100 |
| `method` | `4` | Lossy effort, 0-6 |
| `alphaQuality` | `100` | Lossy alpha plane quality, 0-100 |

`quality`, `method` and `alphaQuality` are ignored when `lossless` is `true`.
Animation, alpha, ICC and EXIF use the extended container when needed. ICC
storage is described in [[ICC Profiles|ICC-Profiles]].

```typescript
import { WebPEncoder } from 'image-in-browser';

const lossless = new WebPEncoder().encode({ image });
const lossy = new WebPEncoder(true, false, 75, 4).encode({ image });
```

### `WinEncoder`

Abstract base class for `IcoEncoder` and `CurEncoder`. It writes the icon/cursor
directory and PNG-encoded payloads, and exposes `encodeImages(images)`.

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

## Related Pages

- [[Image Formats|Image-Formats]] -- Capability matrix, MIME types and extensions.
- [[Decoding Limits & Errors|Decoding-Limits]] -- `maxPixels`, animation budgets and the error contract.
- [[Top-Level Functions|Top-Level-Functions]] -- Convenience `decode*`/`encode*` wrappers.
- [[EXIF Metadata|EXIF]] -- Metadata read, write and injection.

---

[[Home]] | [[Image Formats|Image-Formats]] | [[EXIF Metadata|EXIF]] | [[Top-Level Functions|Top-Level-Functions]]
