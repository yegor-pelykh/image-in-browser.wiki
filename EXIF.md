# EXIF Metadata

The EXIF module provides full read/write support for EXIF metadata, including GPS, thumbnail, interop, and custom IFD directories. It supports JPEG EXIF injection/extraction, and the JPEG, TIFF and WebP decoders attach decoded EXIF data to `MemoryImage.exifData`.

> [!NOTE]
> Parsing is bounded against hostile input: at most 64 IFDs are read, each IFD
> is visited once (looped offset chains stop), and total tag value data is
> capped. Use `decodeJpgExif`, which returns `undefined` for malformed JPEG
> EXIF instead of throwing.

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
  
  constructor();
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
| `dataSize` | `number` | Total byte size of EXIF data |

### Methods

#### `hasTag(tag: number): boolean`

Checks if a tag exists in any IFD directory.

#### `getTag(tag: number): IfdValue | undefined`

Returns the value of a tag. Searches across all IFD directories.

#### `getTagName(tag: number): string`

Returns the human-readable name for a tag ID.

#### `read(block: InputBuffer<Uint8Array>): boolean`

Parses EXIF data from a binary input buffer.

#### `write(out: OutputBuffer): void`

Writes EXIF data to a binary output buffer.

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
  // Check for specific tags
  const make = exif.imageIfd.get(0x010f);  // Make tag
  const model = exif.imageIfd.get(0x0110); // Model tag
  
  if (make && model) {
    console.log(`Camera: ${make.toInt()} ${model.toInt()}`);
  }
}

// Full decode with EXIF
const image = decodeJpg({ data: jpgBytes });
if (image?.exifData) {
  console.log(image.exifData.toString());
}
```

### Writing EXIF to a file

```typescript
import { MemoryImage, ExifData, encodeJpg } from 'image-in-browser';

const image = new MemoryImage({ width: 800, height: 600 });
const exif = image.exifData;

// Set EXIF tags
const makeEntry = new ExifEntry(0x010f);  // Make
// ... set the value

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

The standard directory names are `'ifd0'`, `'exif'`, `'gps'`, `'interop'`.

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
  clear(): void;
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
| `gpsLatitudeRef` / `gpsLatitude` | `string` / `number` | GPS IFD |
| `gpsLongitudeRef` / `gpsLongitude` | `string` / `number` | GPS IFD |
| `gpsDate` | `string \| undefined` | GPS IFD |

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
> `setInt` and `toInt` include an optional `_index` parameter used by array-type values (`IfdShortValue`, `IfdLongValue`, etc.) to address individual elements. Single-element values ignore the index.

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

```typescript
import { ExifImageTags, ExifTagNameToID } from 'image-in-browser';

// Look up tag by name
const tagId = ExifTagNameToID.get('Make'); // 0x010f
const tagInfo = ExifImageTags.get(0x010f); // ExifTag { name: "Make", type: 2, count: undefined }
```

---

## `ExifEntry` Utility

For setting EXIF values:

```typescript
import {
  ExifEntry,
  ExifData,
  IfdShortValue,
  IfdAsciiValue,
  IfdRationalValue,
  InputBuffer,
} from 'image-in-browser';

const exif = new ExifData();

// Set camera make as ASCII
const makeBuf = new InputBuffer({ buffer: new Uint8Array(6) });
makeBuf.writeString('Canon');
const makeValue = IfdValue.data(makeBuf, 6, IfdValueType.ascii);
exif.imageIfd.set(0x010f, makeValue);
```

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
import { JpegUtils, ExifData } from 'image-in-browser';

const utils = new JpegUtils();
const exif = utils.decodeExif(jpegBytes);

if (exif) {
  // Modify copyright
  const copyrightEntry = new ExifEntry(0x8298); // Copyright tag
  // ... set value ...
  exif.imageIfd.set(0x8298, copyrightEntry);
  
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
