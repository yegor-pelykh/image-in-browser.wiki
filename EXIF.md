# EXIF Metadata

The EXIF module provides full read/write support for EXIF metadata, including GPS, thumbnail, interop, and custom IFD directories. It supports JPEG EXIF injection/extraction, and the JPEG, TIFF and WebP decoders attach decoded EXIF data to `MemoryImage.exifData`.

> [!NOTE]
> Parsing is bounded against hostile input: at most 64 top-level IFDs are
> followed in the main chain (each is visited once, so looped offset chains
> stop), each may also carry `exif`/`gps`/`interop` sub-IFDs, and total tag
> value data is capped at 16 MB. Use `decodeJpgExif`, which returns `undefined`
> for malformed JPEG EXIF instead of throwing.

ICC color profiles are separate from EXIF; see [[ICC Profiles|ICC-Profiles]].

---

## `ExifData`

The top-level EXIF container. Extends `IfdContainer`.

```typescript
class ExifData extends IfdContainer {
  readonly thumbnailData: Uint8Array | undefined;
  readonly imageIfd: IfdDirectory;
  readonly thumbnailIfd: IfdDirectory;
  readonly exifIfd: IfdDirectory;
  readonly gpsIfd: IfdDirectory;
  readonly interopIfd: IfdDirectory;
  readonly dataSize: number;
  
  constructor(directories?: Map<string, IfdDirectory>); // inherited from IfdContainer
  static from(other: ExifData): ExifData;
  static fromInputBuffer(input: InputBuffer<Uint8Array>): ExifData;
  
  hasTag(tag: number): boolean;
  getTag(tag: number): IfdValue | undefined;
  getTagName(tag: number): string;
  write(out: OutputBuffer): void;
  read(block: InputBuffer<Uint8Array>): boolean;
  clone(): ExifData;
  toString(): string;
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `thumbnailData` | `Uint8Array \| undefined` | Raw thumbnail bytes |
| `imageIfd` | `IfdDirectory` | Main image IFD directory |
| `thumbnailIfd` | `IfdDirectory` | Thumbnail IFD directory |
| `exifIfd` | `IfdDirectory` | EXIF-specific IFD directory |
| `gpsIfd` | `IfdDirectory` | GPS data IFD directory |
| `interopIfd` | `IfdDirectory` | Interoperability IFD directory |
| `dataSize` | `number` | Size in bytes of the TIFF header plus the `ifd0` directory (including its sub-IFDs); excludes other top-level directories and thumbnail bytes |

### Methods

#### `hasTag(tag: number): boolean`

Checks if a tag exists in any top-level directory (`ifd0`, `ifd1`, ...); nested
`exif`/`gps`/`interop` sub-IFDs are not searched.

#### `getTag(tag: number): IfdValue | undefined`

Returns the value of a tag. Searches only the top-level directories in the
`ExifData` container (`ifd0`, `ifd1`, ...), not the nested
`exif`/`gps`/`interop` sub-IFDs.

#### `getTagName(tag: number): string`

Returns the name from `ExifImageTags`, or `'<unknown>'` for tags not in that
map (including GPS/interop tag IDs).

#### `read(block: InputBuffer<Uint8Array>): boolean`

Parses EXIF data from a binary input buffer.

#### `write(out: OutputBuffer): void`

Writes EXIF data to a binary output buffer as a big-endian TIFF structure.
Nested sub-IFD offsets (`exif`, `gps`, `interop`) are tracked per parent
directory rather than globally, so multiple image directories (for example
the `ifd0`, `ifd1`, ... pages written by `TiffEncoder`) can each carry their
own sub-IFDs without their offsets colliding. The output big-endian flag is
restored after writing.

#### `clone(): ExifData`

Returns a deep copy, including cloned IFD directories. `ExifData.from(other)` also clones the directories rather than sharing them.

---

## Working with EXIF Data

### Reading EXIF from a file

```typescript
import { decodeJpg, decodeJpgExif } from 'image-in-browser';

// Decode just the EXIF (faster than decoding the whole image)
const exif = decodeJpgExif({ data: jpgBytes });
if (exif) {
  // Convenience accessors decode ASCII tags to strings
  console.log(`Camera: ${exif.imageIfd.make ?? 'Unknown'} ${exif.imageIfd.model ?? 'Unknown'}`);

  // Or read an IfdValue directly; ASCII values use toString()
  const make = exif.imageIfd.get(0x010f);  // Make tag
  const model = exif.imageIfd.get(0x0110); // Model tag
  if (make && model) {
    console.log(`Camera: ${make.toString()} ${model.toString()}`);
  }
}

// Full decode with EXIF
const image = decodeJpg({ data: jpgBytes });
if (image?.hasExif) {
  console.log(image.exifData.toString());
}
```

### Writing EXIF to a file

```typescript
import { MemoryImage, IfdAsciiValue, encodeJpg } from 'image-in-browser';

const image = new MemoryImage({ width: 800, height: 600 });
const exif = image.exifData;

// Set EXIF tags with the typed accessors or explicit IfdValue classes
exif.imageIfd.make = 'My Camera';
exif.imageIfd.model = 'Model 1';
exif.imageIfd.orientation = 1;
exif.exifIfd.set('DateTimeOriginal', new IfdAsciiValue('2026:12:16 12:00:00'));
exif.gpsIfd.setGpsLocation(51.5074, -0.1278);

// The EXIF will be embedded automatically during encoding
const jpgBytes = encodeJpg({ image });
```

### Injecting EXIF into an existing JPEG

```typescript
import { injectJpgExif, decodeJpgExif, ExifData } from 'image-in-browser';

// Read existing EXIF
const exif = decodeJpgExif({ data: jpgBytes }) ?? new ExifData();

// Modify some tags
// ... modify exif.imageIfd entries ...

// Inject back into JPEG
const newJpgBytes = injectJpgExif({
  data: jpgBytes,
  exifData: exif,
});
```

### Omitting EXIF during encoding

```typescript
const jpgBytes = encodeJpg({ image, skipExif: true });
```

### Writing EXIF to TIFF

`TiffEncoder` copies each frame's `exifData.imageIfd` into that page's IFD
(cloned, so the source image is not modified) unless `skipExif` is true.
Because the copied tags described the original file, the encoder removes stale
layout and codec tags before writing its own uncompressed strip layout:
`TileWidth`, `TileLength`, `TileOffsets`, `TileByteCounts`, `SubfileType`,
`OldSubfileType`, `PageNumber`, `ExtraSamples`, `ColorMap`, `Predictor`,
`FillOrder`, `T4Options`, `T6Options`, `YCbCrCoefficients`,
`YCbCrSubSampling`, `YCbCrPositioning`, `JPEGProc`,
`JPEGInterchangeFormat`, `JPEGInterchangeFormatLength`, SubIFDs (`0x014a`)
and `JPEGTables` (`0x015b`). The encoder then writes its own `Compression`,
`RowsPerStrip`, `StripOffsets`/`StripByteCounts`, `ExtraSamples` for alpha,
`ColorMap` for palette images, and `SubfileType`/`PageNumber` for multi-page
output. If a frame has 4 bytes or fewer of raw pixel data, the strip payload is
padded to 5 bytes so `StripOffsets` is written out-of-line as an offset;
`StripByteCounts` still records the true pixel byte count.

---

## `IfdContainer`

Holds a collection of named IFD directories.

```typescript
class IfdContainer {
  constructor(directories?: Map<string, IfdDirectory>);
  static from(other: IfdContainer): IfdContainer;
  
  readonly keys: IterableIterator<string>;
  readonly values: IterableIterator<IfdDirectory>;
  readonly entries: IterableIterator<[string, IfdDirectory]>;
  readonly size: number;
  readonly isEmpty: boolean;
  
  has(key: string): boolean;
  get(ifdName: string): IfdDirectory;
  set(ifdName: string, value: IfdDirectory): void;
  clear(): void;
}
```

Top-level directory names include `'ifd0'` (image) and `'ifd1'` (thumbnail);
sub-IFD names stored under `imageIfd.sub` are `'exif'`, `'gps'`, and `'interop'`.

---

## `IfdDirectory`

A single IFD directory, containing tag-value mappings.

```typescript
class IfdDirectory {
  readonly sub: IfdContainer;
  readonly keys: IterableIterator<number>;
  readonly values: IterableIterator<IfdValue>;
  readonly entries: IterableIterator<[number, IfdValue]>;
  readonly size: number;
  readonly isEmpty: boolean;
  
  has(tag: number): boolean;
  get(tag: number | string): IfdValue | undefined;
  set(
    tag: number | string,
    value: IfdValue | number | number[] | Rational | Rational[] | TypedArray | undefined
  ): void;
  setGpsLocation(latitude: number, longitude: number): void;
  copyFrom(other: IfdDirectory): void;
  clone(): IfdDirectory;
}
```

### Convenience getters

`IfdDirectory` exposes typed accessors for the most common tags. Each getter has a
matching `has*` predicate and, where meaningful, a setter:

| Getter | Type | Tag |
|--------|------|-----|
| `userComment` | `string \| undefined` | 0x9286 |
| `imageDescription` | `string \| undefined` | 0x010e |
| `make` | `string \| undefined` | 0x010f |
| `model` | `string \| undefined` | 0x0110 |
| `orientation` | `number \| undefined` | 0x0112 |
| `resolutionX` / `resolutionY` | `Rational \| undefined` | 0x011a / 0x011b |
| `resolutionUnit` | `number \| undefined` | 0x0128 |
| `imageWidth` / `imageHeight` | `number \| undefined` | 0x0100 / 0x0101 |
| `software` | `string \| undefined` | 0x0131 |
| `copyright` | `string \| undefined` | 0x8298 |
| `gpsLatitudeRef` / `gpsLatitude` | `string \| undefined` / `number \| undefined` | GPS IFD (0x0001 / 0x0002) |
| `gpsLongitudeRef` / `gpsLongitude` | `string \| undefined` / `number \| undefined` | GPS IFD (0x0003 / 0x0004) |
| `gpsDate` | `string \| undefined` | GPS IFD (0x001d) |

```typescript
const exif = decodeJpgExif({ data: jpgBytes });
if (exif) {
  console.log(exif.imageIfd.make, exif.imageIfd.model);
  console.log(exif.imageIfd.orientation);
  exif.gpsIfd.setGpsLocation(51.5074, -0.1278);
}
```

---

## `IfdValue` Class

Base class for all typed IFD values. Methods with default implementations (not abstract — subclasses override them). Parameters with `_` prefix indicate they are not used in the base class.

```typescript
abstract class IfdValue {
  get type(): IfdValueType;           // default: IfdValueType.none
  get length(): number;                // default: 0
  get dataSize(): number;
  get typeString(): string;

  toBool(_index?: number): boolean;    // default: false
  toInt(_index?: number): number;      // default: 0
  toDouble(_index?: number): number;   // default: 0
  toData(): Uint8Array;                // default: empty
  toRational(_index?: number): Rational; // default: 0/1

  write(_out: OutputBuffer): void;     // default: no-op
  setBool(_v: boolean, _index?: number): void;   // default: no-op
  setInt(_v: number, _index?: number): void;     // default: no-op
  setDouble(_v: number, _index?: number): void;  // default: no-op
  setRational(_numerator: number, _denominator: number, _index?: number): void;
  setString(_v: string): void;         // default: no-op

  equals(_other: IfdValue): boolean;   // default: false
  clone(): IfdValue;                   // throws LibError if not overridden
  toString(): string;                  // default: ""
}
```

> [!NOTE]
> `setInt` and `toInt` include an optional `_index` parameter used by array-type values (`IfdShortValue`, `IfdLongValue`, etc.) to address individual elements. Single-element values generally ignore the index; `IfdIfdValue` throws `LibError` if a non-zero index is passed.

### Concrete IfdValue Classes

| Class | `IfdValueType` | Description |
|-------|---------------|-------------|
| `IfdByteValue` | `byte` (1) | Unsigned byte |
| `IfdAsciiValue` | `ascii` (2) | ASCII string |
| `IfdShortValue` | `short` (3) | Unsigned 16-bit integer |
| `IfdLongValue` | `long` (4) | Unsigned 32-bit integer |
| `IfdRationalValue` | `rational` (5) | Two unsigned 32-bit integers (numerator/denominator) |
| `IfdSByteValue` | `sByte` (6) | Signed byte |
| `IfdUndefinedValue` | `undefined` (7) | Raw byte array |
| `IfdSShortValue` | `sShort` (8) | Signed 16-bit integer |
| `IfdSLongValue` | `sLong` (9) | Signed 32-bit integer |
| `IfdSRationalValue` | `sRational` (10) | Two signed 32-bit integers |
| `IfdSingleValue` | `single` (11) | 32-bit IEEE float |
| `IfdDoubleValue` | `double` (12) | 64-bit IEEE float |
| `IfdIfdValue` | `ifd` (13) | Nested IFD offset |

---

## `IfdValueType` Enum

```typescript
enum IfdValueType {
  none = 0,
  byte = 1,
  ascii = 2,
  short = 3,
  long = 4,
  rational = 5,
  sByte = 6,
  undefined = 7,
  sShort = 8,
  sLong = 9,
  sRational = 10,
  single = 11,
  double = 12,
  ifd = 13,
}
```

### Utility Functions

```typescript
function getIfdValueTypeString(type: IfdValueType): string;
function getIfdValueTypeSize(type: IfdValueType, length?: number): number;
```

### `IfdValueTypeSize` Constant

```typescript
const IfdValueTypeSize: number[];
// [0, 1, 1, 2, 4, 8, 1, 1, 2, 4, 8, 4, 8, 4]
```

---

## `ExifEntry`

Represents a single EXIF tag with its typed value.

```typescript
class ExifEntry {
  constructor(tag: number, value?: IfdValue);
  
  readonly tag: number;
  value: IfdValue | undefined;
}
```

---

## `ExifTag`

Descriptor for EXIF tag metadata.

```typescript
class ExifTag {
  constructor(opt: ExifTagInitOptions);
  
  readonly name: string;
  readonly type: IfdValueType;
  readonly count: number | undefined;
}

interface ExifTagInitOptions {
  name: string;
  type?: IfdValueType;
  count?: number;
}
```

### Tag Map Constants

```typescript
const ExifGpsTags: Map<number, ExifTag>;
const ExifImageTags: Map<number, ExifTag>;
const ExifInteropTags: Map<number, ExifTag>;
const ExifTagNameToID: Map<string, number>;
```

Pre-built maps for common EXIF tags (make, model, ISO, aperture, shutter speed, GPS coordinates, etc.).
The TIFF tags `TileByteCounts` (long) and `ExtraSamples` (short) declare their
value types, so `ifd.set('TileByteCounts', [...])` and
`ifd.set('ExtraSamples', 2)` create properly typed IFD values.

```typescript
import { ExifImageTags, ExifTagNameToID } from 'image-in-browser';

// Look up tag by name
const tagId = ExifTagNameToID.get('Make'); // 0x010f
const tagInfo = ExifImageTags.get(0x010f); // ExifTag { name: "Make", type: 2, count: undefined }
```

---

## Setting EXIF Values

`IfdDirectory.set` accepts either an `IfdValue` instance or a plain value
(number, array, `Rational`, etc.) for tags whose type is known in
`ExifImageTags`. The typed accessors on `IfdDirectory` are the shortest path
for common tags:

```typescript
import { ExifData, IfdAsciiValue, Rational } from 'image-in-browser';

const exif = new ExifData();

// Set camera make as ASCII with an explicit IfdValue
exif.imageIfd.set(0x010f, new IfdAsciiValue('Canon'));

// Or use the typed accessor / tag-name form
exif.imageIfd.make = 'Canon';
exif.exifIfd.set('ISOSpeed', 200);
exif.exifIfd.set('ExposureTime', new Rational(1, 125));
```

For ASCII tags, pass an `IfdAsciiValue` or use the string accessors (`make`,
`model`, `software`, `copyright`, etc.); the `set` signature accepts numbers,
arrays, `Rational` values, and `IfdValue` instances (a runtime string is
accepted for ASCII tags but is not part of the TypeScript signature).

---

## JPEG EXIF Utilities

### `JpegUtils`

```typescript
class JpegUtils {
  constructor();
  decodeExif(bytes: Uint8Array): ExifData | undefined;
  injectExif(exifData: ExifData, bytes: Uint8Array): Uint8Array | undefined;
}
```

JPEG segment parsing, including the APP1 EXIF and APP2 ICC segments, is covered
in [[JPEG Internals|JPEG-Internals]]; ICC profiles are described separately in
[[ICC Profiles|ICC-Profiles]].

#### `decodeExif(bytes: Uint8Array): ExifData | undefined`

Extracts EXIF data from a JPEG byte array without decoding the image.

#### `injectExif(exifData: ExifData, bytes: Uint8Array): Uint8Array | undefined`

Injects EXIF data into an existing JPEG, replacing any existing EXIF. Returns the modified JPEG bytes.

```typescript
import { JpegUtils, IfdAsciiValue } from 'image-in-browser';

const utils = new JpegUtils();
const exif = utils.decodeExif(jpegBytes);

if (exif) {
  // Modify copyright (tag 0x8298)
  exif.imageIfd.copyright = 'Copyright 2026';
  // or: exif.imageIfd.set(0x8298, new IfdAsciiValue('Copyright 2026'));

  // Inject back
  const newJpg = utils.injectExif(exif, jpegBytes);
}
```

## Related Pages

- [[ICC Profiles|ICC-Profiles]] -- Color profiles, separate from EXIF.
- [[JPEG Internals|JPEG-Internals]] -- APP segments, including EXIF and ICC.
- [[PSD Format Internals|PSD-Format]] -- Layer and resource metadata.
- [[Decoders & Encoders|Decoders-and-Encoders]] -- Which decoders expose metadata.

---

[[Home]] | [[Decoders & Encoders|Decoders-and-Encoders]] | [[PSD Format Internals|PSD-Format]] | [[API Overview|API-Overview]]
