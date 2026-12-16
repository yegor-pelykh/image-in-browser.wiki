# Packer (Deflate/Inflate)

> [!WARNING]
> **Mostly internal.** The Packer module's raw functions (`deflateRaw`, `inflateRaw`, `readUshort`, `writeUint`, `readUTF8`, etc.) are NOT exported from the public `image-in-browser` barrel. Import them only from internal paths if you control the build. Two zlib helpers **are** public: `deflateZlib`/`inflateZlib` (aliases from `src/index.ts`) and the bounded `inflate` from `common/inflate`.

Internal deflate/inflate compression and binary I/O functions used by the PNG encoder/decoder and TIFF deflate compression. These are hand-rolled TypeScript implementations of the deflate algorithm -- no native zlib dependency.

---

## Public Compression Helpers

### `deflateZlib(data: Uint8Array, opt?: { level: number }): Uint8Array`

Public alias of the Packer `deflate`. Compresses data using deflate with a
standard zlib wrapper (2-byte header + 4-byte Adler-32 checksum). `DeflateOptions`
is an internal (non-exported) interface whose `level` field is required; when
`opt` is omitted, the runtime defaults to level `6`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `Uint8Array` | **Yes** | -- | Uncompressed input bytes |
| `opt.level` | `number` | Conditional | `6` | Required when `opt` is provided; compression level `0` (no compression) to `9` (maximum) |

**Returns:** `Uint8Array` -- Compressed bytes with zlib header and checksum.

### `inflateZlib(file: Uint8Array, out?: Uint8Array): Uint8Array`

Public alias of the Packer `inflate`. Decompresses zlib-wrapped deflate data and
validates the 2-byte zlib header. The Adler-32 checksum is validated when the
whole stream is decompressed; if `out` fills first, the end of the stream is
never seen and the checksum is skipped.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | `Uint8Array` | **Yes** | Compressed input with zlib wrapper |
| `out` | `Uint8Array` | No | Output buffer; decompression stops when full |

**Returns:** `Uint8Array` -- Uncompressed bytes.

### `inflate(data: Uint8Array, maxLength: number): Uint8Array`

The safe public helper from `common/inflate`. Decompresses a zlib stream, stopping
after `maxLength` bytes, and converts any failure into `LibError`. See
[[Decoding Limits & Errors|Decoding-Limits]] for how the decoders use it.

```typescript
import { deflateZlib, inflateZlib, inflate } from 'image-in-browser';

const compressed = deflateZlib(originalData, { level: 9 });
const decompressed = inflateZlib(compressed);

// Bounded decompression of an untrusted stream
const capped = inflate(untrustedZlib, 1024 * 1024);
```

---

## Raw Deflate/Inflate (No Wrapper)

These operate on raw deflate streams without zlib headers or checksums. Used internally when the container format (e.g., TIFF zip/deflate) handles its own framing. **Not exported publicly.**

### `deflateRaw(data: Uint8Array, opt?: { level: number }): Uint8Array`

Raw deflate compression returning a new buffer without zlib headers or
checksum. When `opt` is provided, `level` is required by the TypeScript type;
the runtime default is `6`, and levels `0`-`9` are accepted. The lower-level
`f.ts` helper writes directly into a pre-allocated buffer
(`deflateRaw(data, out, opos, lvl): number`; imported as `f_deflateRaw` inside
`packer.ts`).

### `inflateRaw(file: Uint8Array, buf?: Uint8Array): Uint8Array`

Raw inflate decompression of a deflate stream. `buf` caps the output size.

---

## Compression Levels

| Level | Description | Speed | Ratio |
|-------|-------------|-------|-------|
| `0` | Store (no compression) | Fastest | Worst |
| `1` | Fast | Very fast | Low |
| `6` | Default | Balanced | Good |
| `9` | Maximum | Slow | Best |

The Packer's `deflate` defaults to level `6`.

---

## Binary I/O Functions

Low-level functions for reading and writing integers and strings on `Uint8Array` buffers. All multi-byte integers use **little-endian** byte order. **These are internal and not exported from the package barrel.**

### `readUshort(buff: Uint8Array, p: number): number`

Reads a 16-bit unsigned integer at byte position `p`.

### `writeUshort(buff: Uint8Array, p: number, n: number): void`

Writes a 16-bit unsigned integer at byte position `p`.

### `readUint(buff: Uint8Array, p: number): number`

Reads a 32-bit unsigned integer at byte position `p`.

### `writeUint(buff: Uint8Array, p: number, n: number): void`

Writes a 32-bit unsigned integer at byte position `p`.

### `readUTF8(buff: Uint8Array, p: number, len: number): string`

Reads a UTF-8 encoded string of byte length `len` starting at position `p`.

### `writeUTF8(buff: Uint8Array, p: number, str: string): number`

Writes a string encoded as UTF-8 at position `p` and returns the number of
bytes written. The invalid-code-point throw branch is currently unreachable for
JS strings, and surrogate pairs are encoded as separate 3-byte sequences.

### `sizeUTF8(str: string): number`

Returns the number of bytes required to encode `str` in UTF-8.

---

## Adler-32 Checksum

Used internally by the zlib wrapper. Not exported directly; `deflateZlib` writes
it and `inflateZlib`/`inflate` validate it when the whole stream is available.

---

## Where the Codecs Use Packer and Binary I/O

| Format | Mechanism | Purpose |
|--------|-----------|---------|
| PNG | `deflateZlib` / `inflate` | IDAT chunk compression and bounded inflate |
| TIFF | bounded `inflate` | Deflate/zip tiles (TIFF handles its own framing, compression type `deflate = 32946`) |
| BMP | `InputBuffer.readUint16` / `readUint32` | File and DIB header parsing (file size, image offset) |
| ICO | `InputBuffer.readUint16` / `readUint32` | ICO directory parsing |
| GIF | `InputBuffer.readUint16` | GIF header width/height parsing |
| TGA | `InputBuffer.readUint16` / `readRange` | TGA header and color map parsing |
| JPEG | `InputBuffer.readUint16` | JPEG segment length parsing |
| PNG | `InputBuffer.readUint32` / `OutputBuffer.writeUint32` | CRC and chunk length I/O |
| TIFF | `InputBuffer.readUint16` / `readUint32` | IFD entry reading |
| PSD | `InputBuffer.readUint32` | PSD signature and resource block validation |

---

## Full Example: Manual Compression Pipeline

```typescript
import { deflateZlib, inflateZlib } from 'image-in-browser';

const raw = new Uint8Array([1, 2, 3, 4, 5, 255, 128, 64, 32]);
const compressed = deflateZlib(raw, { level: 9 });
console.log(`Compressed: ${raw.length} -> ${compressed.length} bytes`);

const restored = inflateZlib(compressed);
console.log(`Roundtrip OK: ${restored.every((v, i) => v === raw[i])}`);
```

## Related Pages

- [[Common Utilities|Common-Utilities]] -- The public bounded `inflate` helper.
- [[Quantizers|Quantizers]] -- Palette generation and image quantization.
- [[Image Formats|Image-Formats]] -- Formats that use deflate/zlib.
- [[API Overview|API-Overview]] -- Public zlib exports and the rest of the API.

---

[[Home]] | [[Quantizers|Quantizers]] | [[Common Utilities|Common-Utilities]] | [[API Overview|API-Overview]]
