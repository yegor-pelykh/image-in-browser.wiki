# ICC Profiles

How `image-in-browser` carries ICC color profiles on `MemoryImage`: the
`IccProfile` class, the compression modes, and how JPEG, PNG and WebP store the
profile.

---

## `IccProfile`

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

| Member | Description |
|--------|-------------|
| `name` | Profile name (PNG keyword, or `ICC_PROFILE` for JPEG/WebP) |
| `compression` | `IccProfileCompression.none` or `.deflate` |
| `data` | Profile bytes in the form indicated by `compression` |
| `compressed()` | Returns deflate-compressed bytes, compressing if needed |
| `decompressed()` | Returns raw profile bytes, inflating if needed |
| `clone()` | Deep copy |

Decompression stops at 16 MB and silently truncates larger profiles (storing
the truncated result as uncompressed), so a malformed compressed profile cannot
expand without limit.

### `IccProfileCompression`

```typescript
enum IccProfileCompression {
  none = 0,
  deflate = 1,
}
```

---

## On `MemoryImage`

`MemoryImage` has an optional `iccProfile` property (see
[[MemoryImage|MemoryImage]]). Each frame is itself a `MemoryImage`, so an
animated image can carry a profile per frame; decoders normally set the same
profile on the frames they produce.

```typescript
import { decodeJpg, encodePng } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
if (!image) {
  throw new Error('Decode failed');
}
if (image.iccProfile) {
  console.log(image.iccProfile.name);
  console.log(image.iccProfile.compression);
}

// The profile is embedded automatically when the encoder supports it
const pngBytes = encodePng({ image });
```

Set or replace it before encoding:

```typescript
import { IccProfile, IccProfileCompression } from 'image-in-browser';

image.iccProfile = new IccProfile(
  'sRGB',
  IccProfileCompression.none,
  srgbProfileBytes
);
```

---

## Where Profiles Are Read and Written

| Format | Read | Write | Storage |
|--------|------|-------|---------|
| JPEG | Yes | Yes | APP2 segments prefixed with `ICC_PROFILE\0` |
| PNG | Yes | Yes | `iCCP` chunk, always deflate-compressed |
| WebP | Yes | Yes | `ICCP` chunk in the extended (VP8X) container |

### JPEG

A profile is split across one or more APP2 segments. Each segment carries the
12-byte `ICC_PROFILE\0` signature, a **1-based sequence number** and the total
number of segments. `JpegIccProfileReader` collects the parts by sequence number
and exposes the joined profile as `profile`; see [[JPEG Internals|JPEG-Internals]]
for the reader and the marker set.

The encoder writes the profile decompressed, splitting at the 16-bit segment
limit (up to 255 parts). A profile too large for JPEG throws `LibError`.

```typescript
import { decodeJpg, JpegIccProfileReader } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
const profile = image?.iccProfile?.decompressed();
```

### PNG

PNG stores the profile in an `iCCP` chunk: a keyword (profile name), the
compression method byte (`0` = deflate), and compressed profile data. The decoder
creates an `IccProfile` with `IccProfileCompression.deflate`. The encoder writes
`iccProfile.compressed()` when `image.iccProfile` is set. Chunk handling is in
[[PNG Internals|PNG-Internals]].

### WebP

WebP uses an uncompressed `ICCP` chunk. It forces the extended (VP8X) container,
which is also used for animation, alpha and EXIF. The decoder reports the profile
as `IccProfileCompression.none`; the encoder decompresses a stored profile if
necessary. Container details are in [[WebP Internals|WebP-Internals]].

---

## Metadata vs. Color Management

An ICC profile is metadata; the library does not transform pixels between color
spaces based on it. It reads, preserves and writes the profile so a downstream
viewer or encoder can interpret the pixels correctly.

For converting sRGB values to linear light for blending/resampling, use
`ColorUtils.srgbToLinear` and `ColorUtils.linearToSrgb` (see
[[Linear Light|Linear-Light]]). CICP color metadata for PNG is separate and is
documented in [[PNG Internals|PNG-Internals]].

## Related Pages

- [[EXIF Metadata|EXIF]] -- The other metadata payload carried by images.
- [[Image Formats|Image-Formats]] -- Which codecs read and write ICC profiles.
- [[JPEG Internals|JPEG-Internals]] -- APP2 segments and `JpegIccProfileReader`.
- [[MemoryImage|MemoryImage]] -- The `iccProfile` property.

---

[[Home]] | [[EXIF Metadata|EXIF]] | [[Image Formats|Image-Formats]] | [[JPEG Internals|JPEG-Internals]]
