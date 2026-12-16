# Common Utilities

Utility classes and types for binary I/O, geometry, math, checksums, and bit manipulation.

---

## Geometric Primitives

### `Point`

A 2D coordinate used throughout the library for drawing, transforms, and pixel positioning. Instances are immutable — methods return new `Point` instances rather than mutating.

| Constructor | |
|---|---|
| `new Point(x: number, y: number)` | Creates a point at `(x, y)` |

| Property | Type | Description |
|----------|------|-------------|
| `x` | `number` | X-coordinate |
| `y` | `number` | Y-coordinate |
| `xt` | `number` | Truncated x-coordinate (`Math.trunc(x)`) |
| `yt` | `number` | Truncated y-coordinate (`Math.trunc(y)`) |

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `from(other: Point)` | `Point` | Copy constructor |

| Instance Method | Returns | Description |
|-----------------|---------|-------------|
| `move(x: number, y: number)` | `Point` | Returns a new point at `(x, y)` |
| `offset(dx: number, dy: number)` | `Point` | Returns a new point offset by `(dx, dy)` |
| `mul(n: number)` | `Point` | Returns a new point with coordinates multiplied by `n` |
| `add(p: Point)` | `Point` | Returns a new point adding `p`'s coordinates |
| `equals(other: Point)` | `boolean` | Returns `true` if coordinates match |
| `toString()` | `string` | Human-readable representation |

**Code Example:**

```typescript
import { Point } from 'image-in-browser';

const p1 = new Point(50, 100);
const p2 = p1.offset(10, -20);      // new Point(60, 80)
const p3 = p1.add(new Point(5, 5)); // new Point(55, 105)
const p4 = p1.mul(2);              // new Point(100, 200)
```

> [!TIP]
> `Point` is used extensively by `Draw` methods (center of a circle, polygon vertices) and `Transform` methods (rectify corners). Use `Point.from(other)` to clone points for independent manipulation.

---

### `Rectangle`

Axis-aligned rectangle, defined by top-left and bottom-right corners. All properties are computed read-only values.

| Constructor | |
|---|---|
| `new Rectangle(x1: number, y1: number, x2: number, y2: number)` | Corners are normalized from the two coordinate pairs |

| Property | Type | Description |
|----------|------|-------------|
| `left` | `number` | `min(x1, x2)` |
| `top` | `number` | `min(y1, y2)` |
| `right` | `number` | `max(x1, x2)` |
| `bottom` | `number` | `max(y1, y2)` |
| `width` | `number` | `right - left` |
| `height` | `number` | `bottom - top` |
| `topLeft` | `Point` | Corner at `(left, top)` |
| `topRight` | `Point` | Corner at `(right, top)` |
| `bottomLeft` | `Point` | Corner at `(left, bottom)` |
| `bottomRight` | `Point` | Corner at `(right, bottom)` |

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `fromXYWH(x, y, width, height)` | `Rectangle` | Construct from origin + size (most common usage) |
| `from(other: Rectangle)` | `Rectangle` | Copy constructor |

| Instance Method | Returns | Description |
|-----------------|---------|-------------|
| `toString()` | `string` | Human-readable representation |

**Code Example:**

```typescript
import { Rectangle } from 'image-in-browser';

// From top-left corner + dimensions
const rect = Rectangle.fromXYWH(10, 20, 200, 100);
console.log(rect.width);   // 200
console.log(rect.height);  // 100
console.log(rect.right);   // 210

// From explicit corners
const rect2 = new Rectangle(0, 0, 400, 300);
console.log(rect2.bottomRight.x); // 400
console.log(rect2.bottomRight.y); // 300
```

> [!TIP]
> `Rectangle.fromXYWH()` is the preferred constructor when you have the top-left corner and dimensions. Use the `(x1,y1,x2,y2)` form with opposite corners; the constructor normalizes their order.

---

### `Line`

A line segment between two points. Provides methods to modify endpoints and perform geometric transformations.

| Constructor | |
|---|---|
| `new Line(x1: number, y1: number, x2: number, y2: number)` | Line from `(x1, y1)` to `(x2, y2)` |

| Property | Type | Description |
|----------|------|-------------|
| `x1` | `number` | Start point x |
| `y1` | `number` | Start point y |
| `x2` | `number` | End point x |
| `y2` | `number` | End point y |
| `dx` | `number` | Horizontal delta `x2 - x1` |
| `dy` | `number` | Vertical delta `y2 - y1` |

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `from(other: Line)` | `Line` | Copy constructor |

| Instance Method | Returns | Description |
|-----------------|---------|-------------|
| `movePoint1(x, y)` | `void` | Moves the start point |
| `movePoint2(x, y)` | `void` | Moves the end point |
| `swapXY1()` | `void` | Swaps x/y of start point |
| `swapXY2()` | `void` | Swaps x/y of end point |
| `flipX()` | `void` | Flips the x-coordinates |
| `flipY()` | `void` | Flips the y-coordinates |
| `clone()` | `Line` | Returns a deep copy |
| `toString()` | `string` | Human-readable representation |

**Code Example:**

```typescript
import { Line, Draw, ColorRgba8 } from 'image-in-browser';

const line = new Line(0, 0, 100, 50);
Draw.drawLine({ image, line, color: new ColorRgba8(255, 0, 0, 255) });

line.movePoint2(200, 100); // Extend the endpoint
console.log(line.dx, line.dy); // 200, 100
```

---

## Rational Numbers

### `Rational`

Represents a fractional value as numerator/denominator, used in EXIF and TIFF for exposure time, aperture, shutter speed values, and GPS coordinates.

| Constructor | |
|---|---|
| `new Rational(numerator: number, denominator: number)` | Fractional value |

| Property | Type | Description |
|----------|------|-------------|
| `numerator` | `number` | Numerator of the fraction |
| `denominator` | `number` | Denominator of the fraction |
| `toInt` | `number` | Truncated integer value `Math.trunc(numerator/denominator)`; returns `0` when the denominator is `0` |
| `toDouble` | `number` | Floating-point value `numerator/denominator`; returns `0` when the denominator is `0` |

| Instance Method | Returns | Description |
|-----------------|---------|-------------|
| `simplify()` | `void` | Reduces the fraction to simplest terms |
| `equals(other: Rational)` | `boolean` | Compares numerator and denominator for exact field equality; it does not reduce fractions first |
| `toString()` | `string` | Returns `"numerator/denominator"` |

**Code Example:**

```typescript
import { Rational } from 'image-in-browser';

// 1/125 second shutter speed
const shutter = new Rational(1, 125);
console.log(shutter.toDouble); // 0.008

// GPS coordinate: 40° 42' 51"
const degrees = new Rational(40, 1);
const minutes = new Rational(42, 1);
const seconds = new Rational(5100, 100); // 5100 / 100 = 51
```

---

## Float16

### `Float16`

IEEE 754 half-precision (16-bit) floating point conversion. Used by `Format.float16` pixel data.

| Constructor | |
|---|---|
| `new Float16(f?: number)` | Creates from a standard `number` value |

| Property | Type | Description |
|----------|------|-------------|
| `bits` | `number` | The 16-bit representation (raw bits) |

**Code Example:**

```typescript
import { Float16 } from 'image-in-browser';

const h = new Float16(1.5);
console.log(h.bits); // Raw 16-bit IEEE 754 half-precision representation
```

---

## Binary I/O

### `InputBuffer<T extends TypedArray>`

Generic binary input reader built on typed arrays. Provides cursor-based sequential reading with endian control. All read methods advance the internal position cursor.

| Constructor | |
|---|---|
| `new InputBuffer<T>(opt: InputBufferInitOptions<T>)` | Initializes the reader |

#### `InputBufferInitOptions<T>`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `buffer` | `T` | **Yes** | -- | The typed array to read from |
| `offset` | `number` | No | `0` | Starting offset in the buffer |
| `length` | `number` | No | `buffer.length - offset` | Number of bytes to expose |
| `bigEndian` | `boolean` | No | `false` | Byte order for multi-byte reads |

#### Properties

| Property | Type | Access | Description |
|----------|------|--------|-------------|
| `buffer` | `T` | get/set | The underlying typed array |
| `bigEndian` | `boolean` | get/set | Byte order: `true` = big-endian (network), `false` = little-endian |
| `offset` | `number` | get/set | Current read cursor offset into the underlying buffer |
| `start` | `number` | get (readonly) | Initial start offset |
| `end` | `number` | get (readonly) | End offset of the readable range |
| `position` | `number` | get (readonly) | Current read position relative to `start` (`offset - start`) |
| `length` | `number` | get (readonly) | Remaining bytes from `offset` to `end` |
| `isEOS` | `boolean` | get (readonly) | `true` when cursor has reached the end |

#### Static Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `from<T>(other, offset?, length?)` | `InputBuffer<T>` | Creates a view into another `InputBuffer` |

#### Instance Methods: Navigation

| Method | Returns | Description |
|--------|---------|-------------|
| `rewind()` | `void` | Resets position to the start |
| `skip(count: number)` | `void` | Advances position by `count` bytes |

#### Instance Methods: Direct Access

| Method | Returns | Description |
|--------|---------|-------------|
| `get(index: number)` | `number` | Reads a byte at `offset + index` without moving cursor |
| `set(index, value)` | `number` | Writes a byte at `offset + index` without moving cursor and returns the written value |
| `peek(count, offset?)` | `InputBuffer<T>` | Returns a sub-buffer view ahead of cursor without moving it |
| `subarray(count, position?, offset?)` | `InputBuffer<T>` | Returns a sub-array of `count` elements starting at position |
| `indexOf(value, offset?)` | `number` | Searches for a value; returns offset relative to `start` or `-1` |
| `readRange(count)` | `InputBuffer<T>` | Reads `count` bytes as a new `InputBuffer` view and advances cursor |

#### Instance Methods: Sequential Reads

| Method | Returns | Bytes Read | Description |
|--------|---------|------------|-------------|
| `read()` | `number` | 1 | Reads a single unsigned byte |
| `readInt8()` | `number` | 1 | Reads a signed 8-bit integer |
| `readUint16()` | `number` | 2 | Reads an unsigned 16-bit integer |
| `readInt16()` | `number` | 2 | Reads a signed 16-bit integer |
| `readUint24()` | `number` | 3 | Reads an unsigned 24-bit integer |
| `readUint32()` | `number` | 4 | Reads an unsigned 32-bit integer |
| `readInt32()` | `number` | 4 | Reads a signed 32-bit integer |
| `readFloat32()` | `number` | 4 | Reads a 32-bit IEEE float |
| `readFloat64()` | `number` | 8 | Reads a 64-bit IEEE float (current implementation builds it from `readUint64`, whose 32-bit shifts decode most doubles incorrectly) |
| `readUint64()` | `bigint` | 8 | Reads 8 bytes as `BigInt`; bytes are combined with 32-bit JS shifts first, so full 64-bit values are not decoded correctly |
| `readString(length?)` | `string` | `length` or until NUL | With `length`, reads exactly `length` bytes as Latin-1; without `length`, reads a null-terminated string (consuming the terminator) and throws `LibError` at EOF without a terminator |
| `readStringLine(length?)` | `string` | variable | Reads a line (stops at `\n`) |
| `readStringUtf8()` | `string` | variable | Reads a UTF-8 string (stops at null byte) |

#### Instance Methods: Memory & Conversion

| Method | Returns | Description |
|--------|---------|-------------|
| `memcpy(start, length, other, offset?)` | `void` | Copies `length` elements from `other` into this buffer starting at `start` (`other` may be an `InputBuffer` or typed array) |
| `memset(start, length, value)` | `void` | Fills a range with a byte value |
| `toUint8Array(offset?, length?)` | `Uint8Array` | Converts to a `Uint8Array` |
| `toUint32Array(offset?)` | `Uint32Array` | Converts to a `Uint32Array` |

**Code Example:**

```typescript
import { InputBuffer } from 'image-in-browser';

// Parse a binary header: [width:u16, height:u16, flag:u8]
const data = new Uint8Array([0x01, 0x90, 0x00, 0xC8, 0xFF]);
const buf = new InputBuffer({ buffer: data, bigEndian: true });

const width = buf.readUint16();  // 0x0190 = 400
const height = buf.readUint16(); // 0x00C8 = 200
const flag = buf.read();         // 0xFF
console.log(buf.isEOS);          // true
```

> [!TIP]
> Set `bigEndian = true` for big-endian data such as network formats, PNG/JPEG/PSD, or TIFF `MM`; TIFF `II` and formats such as BMP/GIF/TGA use little-endian (the `InputBuffer` default). The `offset` property allows skipping file headers without creating new arrays.

---

### `OutputBuffer`

Binary output writer that grows its internal `Uint8Array` buffer automatically. Supports typed writes with configurable endianness.

| Constructor | |
|---|---|
| `new OutputBuffer(opt?: OutputBufferInitOptions)` | Initializes the writer |

#### `OutputBufferInitOptions`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `bigEndian` | `boolean` | No | `false` | Byte order for multi-byte writes |
| `size` | `number` | No | `0x2000` (8192) | Initial buffer size in bytes; grows automatically as needed |

#### Properties

| Property | Type | Access | Description |
|----------|------|--------|-------------|
| `buffer` | `Uint8Array` | get (readonly) | The internal buffer |
| `bigEndian` | `boolean` | get/set | Byte order |
| `length` | `number` | get/set | Number of bytes written so far |

#### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `rewind()` | `void` | Resets length to 0 (doesn't free memory) |
| `clear()` | `void` | Resets length and releases buffer |
| `getBytes()` | `Uint8Array` | Returns a `Uint8Array` view of the written bytes (`0..length`, sharing the internal buffer) |
| `writeByte(value: number)` | `void` | Writes a single unsigned byte |
| `writeBytes(bytes: Uint8Array, length?: number)` | `void` | Writes raw bytes |
| `writeBuffer(bytes: InputBuffer<Uint8Array>)` | `void` | Writes the content of an `InputBuffer` |
| `writeUint16(value: number)` | `void` | Writes a 16-bit unsigned integer |
| `writeUint32(value: number)` | `void` | Writes a 32-bit unsigned integer |
| `writeFloat32(value: number)` | `void` | Writes a 32-bit IEEE float |
| `writeFloat64(value: number)` | `void` | Writes a 64-bit IEEE float |
| `subarray(start: number, end?: number)` | `Uint8Array` | Returns a view into the internal buffer |

**Code Example:**

```typescript
import { OutputBuffer, InputBuffer } from 'image-in-browser';

const out = new OutputBuffer({ bigEndian: false });
out.writeUint16(640);     // 2 bytes
out.writeUint16(480);     // 2 bytes
out.writeByte(0xFF);      // 1 byte
out.writeBytes(new Uint8Array([0x00, 0x01, 0x02])); // 3 bytes

const result = out.getBytes(); // Uint8Array of 8 bytes
console.log(result.length);    // 8
```

---

## Math Utilities

### `MathUtils` (Abstract Class)

Static math helper functions used internally by filters, transforms, and drawing algorithms. All are pure functions with no side effects.

| Method | Returns | Description |
|--------|---------|-------------|
| `fract(x)` | `number` | Fractional part: `x - Math.floor(x)` |
| `smoothStep(edge0, edge1, x)` | `number` | Hermite interpolation: 0 at `edge0`, 1 at `edge1`, smoothly |
| `mix(x, y, a)` | `number` | Linear blend: `x * (1-a) + y * a` |
| `sign(x)` | `number` | -1, 0, or +1 |
| `step(edge, x)` | `number` | 0 if `x < edge`, 1 otherwise |
| `clamp(x, min, max)` | `number` | Clamps `x` to `[min, max]` |
| `clampInt(x, min, max)` | `number` | Clamps `x` to `[min, max]` and truncates to integer |
| `clampInt255(x)` | `number` | Clamps to `[0, 255]` and truncates to integer |
| `length3(x, y, z)` | `number` | Euclidean length of a 3D vector |
| `gcd(x, y)` | `number` | Greatest common divisor |
| `isEven(num)` | `boolean` | Whether the number is even |
| `cmp(a, b)` | `number` | Comparison: `-1` if `a < b`, `1` if `a > b`, `0` if equal |

**Code Example:**

```typescript
import { MathUtils } from 'image-in-browser';

MathUtils.clamp(300, 0, 255);          // 255
MathUtils.clampInt255(256.7);          // 255
MathUtils.mix(10, 20, 0.3);            // 13
MathUtils.smoothStep(0, 1, 0.5);      // 0.5
MathUtils.smoothStep(0, 1, 0.25);     // ~0.156
MathUtils.mix(0, 100, 0.25);          // 25
MathUtils.fract(3.14);                // 0.14
```

---

## Bit Manipulation

### `BitUtils` (Abstract Class)

Type-punning and byte-reversal utilities for interpreting the same bit pattern as different numerical types. Essential for format conversion and binary protocol parsing.

| Method | Input | Output | Description |
|--------|-------|--------|-------------|
| `uint8ToInt8(v)` | `number` | `number` | Reinterprets unsigned byte as signed |
| `int8ToUint8(v)` | `number` | `number` | Reinterprets signed byte as unsigned |
| `uint16ToInt16(v)` | `number` | `number` | `uint16` → `int16` bitwise |
| `int16ToUint16(v)` | `number` | `number` | `int16` → `uint16` bitwise |
| `uint32ToInt32(v)` | `number` | `number` | `uint32` → `int32` bitwise |
| `int32ToUint32(v)` | `number` | `number` | `int32` → `uint32` bitwise |
| `uint32ToFloat32(v)` | `number` | `number` | Reinterprets 32-bit integer as IEEE 754 float |
| `float32ToUint32(v)` | `number` | `number` | Reinterprets float as 32-bit integer |
| `uint64ToFloat64(v)` | `bigint` | `number` | Reinterprets 64-bit integer as IEEE 754 double |
| `sshR(v, n)` / `ushR(v, n)` | `number` | `number` | Signed / unsigned right shift |
| `sshL(v, n)` / `ushL(v, n)` | `number` | `number` | Signed / unsigned left shift |
| `reverseByte(x)` | `number` | `number` | Reverses the 8 bits of a byte |
| `countTrailingZeroBits(v)` | `number` | `number` | Counts consecutive trailing zero bits in a 32-bit value |
| `bitLength(n)` | `number` | `number` | Number of bits needed to represent `n` |
| `debugBits32(value?)` | `number` | `string` | Formats a value as a debug binary string (currently 33 characters because the loop includes bit index 32; returns `'undefined'` when omitted) |

**Code Example:**

```typescript
import { BitUtils } from 'image-in-browser';

BitUtils.uint8ToInt8(255);   // -1 (two's complement)
BitUtils.int8ToUint8(-1);    // 255

BitUtils.uint32ToFloat32(0x3F800000); // 1.0
BitUtils.float32ToUint32(1.0);        // 0x3F800000

BitUtils.reverseByte(0x01);            // 0x80
BitUtils.countTrailingZeroBits(8);     // 3
```

---

## Array Utilities

### `ArrayUtils` (Abstract Class)

Optimized operations on typed arrays and arrays. Copy methods return a new
typed array; range copying writes into an existing destination.

| Method | Description |
|--------|-------------|
| `copyInt8(from, begin?, end?)` | Returns a new `Int8Array` copy of `from[begin..end)` |
| `copyUint8(from, begin?, end?)` | Returns a new `Uint8Array` copy |
| `copyInt16(from, begin?, end?)` | Returns a new `Int16Array` copy |
| `copyUint16(from, begin?, end?)` | Returns a new `Uint16Array` copy |
| `copyInt32(from, begin?, end?)` | Returns a new `Int32Array` copy |
| `copyUint32(from, begin?, end?)` | Returns a new `Uint32Array` copy |
| `copyFloat32(from, begin?, end?)` | Returns a new `Float32Array` copy |
| `copyFloat64(from, begin?, end?)` | Returns a new `Float64Array` copy |
| `copy(from, begin?, end?)` | Dispatches the appropriate copy method; throws `LibError` for unknown array types |
| `copyRange(from, fromStart, to, toStart, length)` | Copies `length` elements between two arrays of the same type |
| `fill<T>(length, value)` | Returns a new array of `length` filled with `value` |
| `generate<T>(length, func)` | Returns a new array with `func(index)` for each index |
| `equals(a1, a2)` | Recursive equality for arrays/typed arrays |
| `equalsRationalArray(a1, a2)` | Element-wise equality of `Rational[]` |
| `getNumEnumValues(enumObject)` | Returns the numeric enum values |
| `isNumArrayOrTypedArray(obj)` | Tests for a numeric array or typed array |
| `isArrayOfRational(obj)` | Tests for an array of `Rational` objects |

**Code Example:**

```typescript
import { ArrayUtils } from 'image-in-browser';

const src = new Uint8Array([10, 20, 30, 40, 50]);
const dst = ArrayUtils.copyUint8(src, 1, 4); // Uint8Array [20, 30, 40]

const filled = ArrayUtils.fill(5, 0xff); // [255, 255, 255, 255, 255]
const generated = ArrayUtils.generate(5, (i) => i * 10); // [0, 10, 20, 30, 40]

const target = new Uint8Array(5);
ArrayUtils.copyRange(src, 0, target, 0, 5); // target now holds src
```

---

## CRC32

### `Crc32` (Abstract Class)

Computes CRC-32 checksums (used by PNG, zlib, and other formats).

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `getChecksum(opt: Crc32Options)` | `number` | 32-bit CRC checksum |

#### `Crc32Options`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `buffer` | `Uint8Array` | **Yes** | -- | Data to checksum |
| `baseCrc` | `number` | No | `0` | Starting CRC (pass the previous finalized CRC for incremental checksums) |
| `position` | `number` | No | `0` | Start position in buffer |
| `length` | `number` | No | `buffer.length` | Number of bytes to include |

**Code Example:**

```typescript
import { Crc32 } from 'image-in-browser';

const data = new Uint8Array([0x49, 0x48, 0x44, 0x52]); // "IHDR"
const crc = Crc32.getChecksum({ buffer: data });
console.log(crc.toString(16)); // CRC32 of "IHDR"

// Incremental checksum across separate buffers
let crc1 = Crc32.getChecksum({ buffer: chunk1 });
let finalCrc = Crc32.getChecksum({ buffer: chunk2, baseCrc: crc1 });
```

---

## Map Utilities

### `MapUtils` (Abstract Class)

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `putIfAbsent(map, key, ifAbsent)` | `V` | Inserts if key doesn't exist; returns existing or new value |

**Code Example:**

```typescript
import { MapUtils } from 'image-in-browser';

const map = new Map<string, number[]>();
MapUtils.putIfAbsent(map, 'red', () => []);
map.get('red')!.push(255);
```

---

## String Utilities

### `StringUtils` (Abstract Class)

| Static Property | Type | Description |
|-----------------|------|-------------|
| `utf8Decoder` | `TextDecoder` | Reusable UTF-8 text decoder |
| `latin1Decoder` | `TextDecoder` | Reusable Latin-1 text decoder |

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `getCodePoints(str)` | `Uint8Array` | Converts string characters to bytes (each code point must be in 0-255; otherwise throws `LibError`) |

**Code Example:**

```typescript
import { StringUtils } from 'image-in-browser';

const bytes = StringUtils.getCodePoints('Hello');
// Uint8Array [72, 101, 108, 108, 111]
```

---

## Random Utilities

### `RandomUtils` (Abstract Class)

| Static Method | Returns | Range | Description |
|---------------|---------|-------|-------------|
| `crand()` | `number` | `[-1, 1]` | Uniform random in `[-1, 1]` |
| `grand()` | `number` | Gaussian | Gaussian (normal) random with mean 0, std 1 |
| `prand(z)` | `number` | Poisson | Poisson-distributed random variable with parameter `z` |
| `intrand(max)` | `number` | `[0, max)` | Non-negative integer less than `max` |

**Code Example:**

```typescript
import { RandomUtils } from 'image-in-browser';

const uniform = RandomUtils.crand(); // e.g. -0.42
const gauss = RandomUtils.grand();   // e.g. 0.83
```

---

## Image Utilities

### `ImageUtils` (Abstract Class)

Geometry helpers used by [[Drawing|Drawing]] and [[Transform|Transform]].

| Static Method | Returns | Description |
|---------------|---------|-------------|
| `circleTest(p, center, radius2, antialias?)` | `number` | Coverage of pixel `p` in a circle with squared radius `radius2`, for antialiasing |
| `clipLine(rect, line)` | `boolean` | Clips a line to a rectangle; returns `false` if it lies completely outside |

```typescript
import { ImageUtils, Point, Rectangle, Line } from 'image-in-browser';

const visible = ImageUtils.clipLine(
  new Rectangle(0, 0, 100, 100),
  new Line(-10, 50, 200, 50)
);
```

---

## Format Helpers

```typescript
function getRowStride(
  width: number,
  numChannels: number,
  format: Format
): number;

function convertFormatValue(
  value: number,
  from: Format,
  to: Format
): number;
```

`getRowStride` returns the byte length of one row. `convertFormatValue`
converts/scales one channel value between formats; float-to-integer conversions
clamp normalized input to `[0, 1]`, while integer conversions use
format-specific scaling/truncation and are not guaranteed to clamp out-of-range
results.

```typescript
import { Format, getRowStride, convertFormatValue } from 'image-in-browser';

const stride = getRowStride(100, 4, Format.uint8); // 400
const v = convertFormatValue(255, Format.uint8, Format.float32); // 1
```

---

## Zlib Compression

Two levels of zlib helpers are exported.

### `inflate(data: Uint8Array, maxLength: number): Uint8Array`

Decompresses a zlib stream, stopping after `maxLength` bytes so a small stream
cannot expand without bound. Throws `LibError` for invalid data.

```typescript
import { inflate } from 'image-in-browser';

const bytes = inflate(compressed, 1024 * 1024);
```

### `deflateZlib` / `inflateZlib`

The Packer functions exported under unambiguous names:

```typescript
function deflateZlib(data: Uint8Array, opt?: { level: number }): Uint8Array;
function inflateZlib(file: Uint8Array, out?: Uint8Array): Uint8Array;
```

`deflateZlib` writes a zlib header and Adler-32 checksum. The runtime default
level is 6 when `opt` is omitted; when `opt` is provided, its `level` property
is required by the TypeScript type. `inflateZlib` validates the header and
validates the Adler-32 checksum when the whole stream is decompressed. Passing
`out` caps the output; the checksum is skipped only when `out` fills before the
end of the stream, and is still checked when the whole stream fits in `out`.

```typescript
import { deflateZlib, inflateZlib } from 'image-in-browser';

const packed = deflateZlib(data, { level: 9 });
const restored = inflateZlib(packed);
```

→ See [[Packer (Deflate/Inflate)|Packer]] for the internal raw deflate and binary I/O functions.

---

## Core Types

### `TypedArray`

Union of all 8 typed array constructors used as `InputBuffer` generic constraint.

```typescript
type TypedArray =
  | Int8Array
  | Int16Array
  | Int32Array
  | Uint8Array
  | Uint16Array
  | Uint32Array
  | Float32Array
  | Float64Array;
```

### `BufferEncoding`

Exported string-encoding union type; currently not used internally by the implementation.

```typescript
type BufferEncoding =
  | 'ascii' | 'utf8' | 'utf-8' | 'utf16le' | 'ucs2'
  | 'ucs-2' | 'base64' | 'latin1' | 'binary' | 'hex';
```

### `CompressionLevel`

Deflate compression level for `PngEncoder`.

```typescript
type CompressionLevel = -1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | undefined;
```

| Level | Meaning |
|-------|---------|
| `-1` | Accepted by the type but not handled by the deflate implementation (using it can throw); use 0-9 or omit `level` for default 6 |
| `0` | No compression |
| `1-3` | Fastest, lowest compression |
| `4-6` | Balanced |
| `7-9` | Slowest, highest compression |
| `undefined` | Library default |

### `Interpolation` Enum

```typescript
enum Interpolation {
  nearest = 0,   // Nearest neighbor — fastest, pixel-art friendly
  linear = 1,    // Bilinear — good quality, fast
  cubic = 2,     // Bicubic — highest quality for enlargements
  average = 3,   // Average — good for downscaling
}
```

---

## `LibError`

Base error class for the library, extending the standard `Error` class. Most
library errors are `LibError`, but not every thrown value is one (for example,
`new MemoryImage` throws `RangeError` for negative dimensions). The decoding
error contract is described in [[Decoding Limits & Errors|Decoding-Limits]].

| Constructor | |
|---|---|
| `new LibError(message: string)` | Creates an error with `message` |

| Method | Returns | Description |
|--------|---------|-------------|
| `toString()` | `string` | Returns `LibError (message)` (custom format, not `Error.prototype.toString`) |

**Code Example:**

```typescript
import { LibError, decodeJpg } from 'image-in-browser';

try {
  const image = decodeJpg({ data: invalidBytes });
  if (!image) throw new LibError('Failed to decode JPEG');
} catch (err) {
  if (err instanceof LibError) {
    console.error('Image processing error:', err.message);
  }
}
```

## Related Pages

- [[Packer (Deflate/Inflate)|Packer]] -- The mostly internal deflate/inflate implementation.
- [[Types & Interfaces|Types-and-Interfaces]] -- Full interface reference.
- [[API Overview|API-Overview]] -- Categorized index of public exports.
- [[Image Formats|Image-Formats]] -- Format capabilities and codec coverage.

---

[[Home]] | [[API Overview|API-Overview]] | [[Types & Interfaces|Types-and-Interfaces]] | [[Enums Reference|Enums-Reference]]
