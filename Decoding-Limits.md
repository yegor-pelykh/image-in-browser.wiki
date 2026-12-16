# Decoding Limits & Errors

How `image-in-browser` protects against oversized or malformed images: the pixel
budget, scaled JPEG decoding, and the error contract of the decoders and
top-level helpers.

---

## `defaultMaxPixels`

Every decoder has a maximum pixel count (`maxPixels`). An image that declares
more throws a `LibError` **before** pixel buffers are allocated, so a small
malicious file cannot request an enormous allocation. The codec classes are
listed in [[Decoders & Encoders|Decoders-and-Encoders]].

```typescript
import { defaultMaxPixels } from 'image-in-browser';

console.log(defaultMaxPixels); // 268435456 (1 << 28)
```

The default is `1 << 28`, i.e. **16384 x 16384**, or 268,435,456 pixels. A value
`<= 0` disables the limit.

### `setDefaultMaxPixels(value)`

Changes the shared default used by decoders created **after** the call. Decoders
already constructed keep the limit they captured at construction.

```typescript
import { setDefaultMaxPixels, PngDecoder } from 'image-in-browser';

setDefaultMaxPixels(1 << 26);         // new default: 8192 x 8192
const decoder = new PngDecoder();     // uses 1 << 26
const smaller = new PngDecoder(1 << 24); // per-decoder override
```

> [!NOTE]
> `defaultMaxPixels` is a live binding. `GifDecoder` and `WebPDecoder` expose a
> mutable `maxPixels` property, so an existing instance can be adjusted before
> decoding.

```typescript
const decoder = new GifDecoder();
decoder.maxPixels = 1 << 24;
```

---

## Per-Decoder Limits

Most decoders take `maxPixels` as a constructor argument:

| Decoder | Constructor |
|---------|-------------|
| `BmpDecoder` | `constructor(forceRgba = false, maxPixels?: number)` |
| `IcoDecoder` | `constructor(maxPixels?: number)` |
| `JpegDecoder` | `constructor(maxPixels?: number, scale = 1, fancyUpsampling = true)` |
| `PngDecoder` | `constructor(maxPixels?: number)` |
| `PnmDecoder` | `constructor(maxPixels?: number)` |
| `PsdDecoder` | `constructor(maxPixels?: number)` |
| `PvrDecoder` | `constructor(maxPixels?: number)` |
| `TgaDecoder` | `constructor(maxPixels?: number)` |
| `TiffDecoder` | `constructor(maxPixels?: number)` |

`GifDecoder` and `WebPDecoder` instead start decoding from optional bytes and
expose the mutable property shown above.

```typescript
const image = new PngDecoder(40_000_000).decode({ bytes: pngBytes });
```

`JpegDecoder.defaultMaxPixels` is a deprecated static alias of the shared
default; use `defaultMaxPixels` / `setDefaultMaxPixels` instead.

> [!IMPORTANT]
> The general-purpose `decodeImage` / `decodeImageByMimeType` /
> `decodeNamedImage` helpers (documented in
> [[Top-Level Functions|Top-Level-Functions]]) construct decoders internally
> and do not accept `maxPixels`. Change `defaultMaxPixels` if you need a
> different limit through them, or use an explicit decoder.

---

## PixelBudget

`PixelBudget` tracks the pixels decoded for a multi-frame file. It is used by
GIF, APNG, animated WebP, TIFF pages, ICO images and PSD layers, and throws a
`LibError` as soon as the total exceeds the limit.

```typescript
class PixelBudget {
  readonly maxPixels: number;
  readonly what: string;
  constructor(maxPixels: number, opt?: { what?: string });
  add(width: number, height: number, count?: number): void;
}
```

The default `what` is `'Animation frames'`; TIFF passes `'TIFF pages'`. TIFF
also counts each pixel according to its samples per pixel, so an image with more
than four samples counts as several 4-sample pixels and the limit bounds memory
rather than just the declared width and height.

---

## Scaled JPEG Decoding

JPEG can be decoded at 1/2, 1/4 or 1/8 scale while reading the DCT coefficients.
The result is the JPEG size divided by `scale`, rounded up. This is much faster
and uses far less memory than decoding the full image and then resizing. The
coefficient-level details are in [[JPEG Internals|JPEG-Internals]].

```typescript
import { decodeJpg, JpegDecoder } from 'image-in-browser';

const thumb = decodeJpg({ data: jpgBytes, scale: 8 });

const decoder = new JpegDecoder(undefined, 4);
const quarter = decoder.decode({ bytes: jpgBytes });
```

`scale` must be `1`, `2`, `4` or `8`; any other value makes the constructor
throw `LibError`. At `scale = 8`, subsampled chroma is always upsampled by
sample replication; at other scales the triangle filter is used by default and
can be disabled with the `JpegDecoder` constructor's third argument
(`fancyUpsampling = false`) or `JpegData.fancyUpsampling`.

---

## Error Contract

All decoders wrap unexpected exceptions in `LibError`, so malformed data only
ever throws a library error.

| Situation | Result |
|-----------|--------|
| Not the expected format | Usually `isValidFile` returns `false` and `startDecode` returns `undefined`; exception: an all-zero buffer is accepted by `IcoDecoder` as an empty ICO (`IcoType.invalid` is not rejected) |
| Oversized dimensions | `LibError` before allocation |
| Malformed headers/structure | `undefined` or `LibError` depending on the decoder and validation (invalid PNG/TGA/JPEG headers return `undefined`; malformed chunk CRCs and similar errors throw `LibError`) |
| Corrupt or truncated PNG pixel rows, unknown PNG filter, or failed inflation | `PngDecoder.decode` returns `undefined` |
| Malformed JPEG EXIF in `decodeJpgExif` | `undefined` |
| Failed `injectJpgExif` | `undefined` |
| Encoding an empty image | `LibError` |
| WebP animation frame larger than the canvas | `LibError` |

```typescript
import { decodePng, LibError } from 'image-in-browser';

try {
  const image = decodePng({ data: pngBytes });
  if (image === undefined) {
    // The pixel data was truncated/corrupt
  }
} catch (e) {
  if (e instanceof LibError) {
    // Malformed or oversized file
  }
}
```

Other bounded parsers:

- **EXIF** ([[EXIF Metadata|EXIF]]) follows at most 64 top-level IFDs in the
  main chain (and their `exif`/`gps`/`interop` sub-IFDs), visits each top-level
  IFD offset once so offset loops stop, and caps total tag value bytes at
  16 MB.
- **PSD** ([[PSD Format Internals|PSD-Format]]) validates its signature,
  version, channel count (1-56), depth and dimensions, rejects data too small
  for its declared planes, and applies the pixel budget to layers.
- **TIFF** ([[TIFF Internals|TIFF-Internals]]) bounds deflate, PackBits and
  subsampled-YCbCr output by the expected tile/strip size, decodes
  JPEG-compressed tiles with `maxPixels` set to the tile size, reads at most
  1024 IFDs, and visits each IFD offset once.

---

## Examples

### Reject huge PNG files

```typescript
import { decodePng, setDefaultMaxPixels, LibError } from 'image-in-browser';

setDefaultMaxPixels(20_000_000);
try {
  const image = decodePng({ data: untrustedPng });
} catch (e) {
  if (e instanceof LibError) {
    console.error('Image rejected:', e.message);
  }
}
```

### Fast thumbnail of a large JPEG

```typescript
import { decodeJpg, Transform, Interpolation } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes, scale: 8 });
if (!image) throw new Error('Decode failed');

const thumb = Transform.copyResize({
  image,
  width: 200,
  maintainAspect: true,
  interpolation: Interpolation.cubic,
});
```

## Related Pages

- [[Decoders & Encoders|Decoders-and-Encoders]] -- Per-decoder constructors and limits.
- [[Top-Level Functions|Top-Level-Functions]] -- Where `maxPixels` and `scale` are exposed.
- [[Image Formats|Image-Formats]] -- Capability matrix and malformed-data behavior.
- [[Architecture & Concepts|Architecture-and-Concepts]] -- How limits fit into the design.

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[Image Formats|Image-Formats]] | [[Top-Level Functions|Top-Level-Functions]]
