# Packer (Deflate/Inflate)

> [!WARNING]
> **Internal module.** The Packer functions (`deflate`, `inflate`, `deflateRaw`, `inflateRaw`, `readUshort`, `writeUint`, etc.) are NOT exported from the public `image-in-browser` API (`src/index.ts`). They are internal implementation details used by the PNG and TIFF encoders/decoders. Importing them directly (`from 'image-in-browser'`) will fail. Use them only if you control the build process and import from internal paths.

Internal deflate/inflate compression and binary I/O functions used by the PNG encoder/decoder and TIFF deflate compression. These are hand-rolled TypeScript implementations of the deflate algorithm -- no native zlib dependency.

---

## Compression Functions

### `deflate(data: Uint8Array, opt?: DeflateOptions): Uint8Array`

Compresses data using deflate with a standard zlib wrapper (2-byte header + 4-byte Adler-32 checksum).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `Uint8Array` | **Yes** | -- | Uncompressed input bytes |
| `opt.level` | `number` | No | `6` | Compression level: `0` (no compression) to `9` (maximum), or `-1` for default |

**Returns:** `Uint8Array` -- Compressed bytes with zlib header and checksum.

```typescript
import { deflate, inflate } from 'image-in-browser';

const compressed = deflate(originalData, { level: 9 });
// compressed.length < originalData.length (usually)
const decompressed = inflate(compressed);
// decompressed equals originalData
```

### `inflate(data: Uint8Array): Uint8Array`

Decompresses zlib-wrapped deflate data. Validates the 2-byte zlib header and 4-byte Adler-32 checksum.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `Uint8Array` | **Yes** | Compressed input with zlib wrapper |

**Returns:** `Uint8Array` -- Uncompressed bytes.

---

## Raw Deflate/Inflate (No Wrapper)

These operate on raw deflate streams without zlib headers or checksums. Used internally when the container format (e.g., TIFF zip/deflate) handles its own framing.

### `deflateRaw(data: Uint8Array, out: Uint8Array, opos: number, lvl: number): number`

Raw deflate compression. Writes directly to a pre-allocated output buffer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `Uint8Array` | **Yes** | Uncompressed input |
| `out` | `Uint8Array` | **Yes** | Pre-allocated output buffer (must be large enough) |
| `opos` | `number` | **Yes** | Starting write position in output buffer |
| `lvl` | `number` | **Yes** | Compression level (0-9) |

**Returns:** `number` -- Number of bytes written to output.

### `inflate(data: Uint8Array, out: Uint8Array, opos: number, dpos: number): number`

Raw inflate decompression of a deflate stream.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | `Uint8Array` | **Yes** | Compressed deflate input |
| `out` | `Uint8Array` | **Yes** | Pre-allocated output buffer |
| `opos` | `number` | **Yes** | Starting write position in output buffer |
| `dpos` | `number` | **Yes** | Starting read position in input data |

**Returns:** `number` -- Number of bytes decompressed.

---

## Compression Levels

| Level | Description | Speed | Ratio |
|-------|-------------|-------|-------|
| `0` | Store (no compression) | Fastest | Worst |
| `1` | Fast | Very fast | Low |
| `6` | Default | Balanced | Good |
| `9` | Maximum | Slow | Best |
| `-1` | Use internal default | Default | Default |

---

## Binary I/O Functions

Low-level functions for reading and writing integers and strings on `Uint8Array` buffers. All multi-byte integers use **big-endian** byte order.

### `readUshort(buff: Uint8Array, p: number): number`

Reads a 16-bit unsigned integer at byte position `p`.

```typescript
const value = readUshort(buffer, 0); // 0..65535
```

### `writeUshort(buff: Uint8Array, p: number, n: number): void`

Writes a 16-bit unsigned integer at byte position `p`.

```typescript
writeUshort(buffer, 4, 0x424D); // "BM" in big-endian
```

### `readUint(buff: Uint8Array, p: number): number`

Reads a 32-bit unsigned integer at byte position `p`.

### `writeUint(buff: Uint8Array, p: number, n: number): void`

Writes a 32-bit unsigned integer at byte position `p`.

### `readUTF8(buff: Uint8Array, p: number, len: number): string`

Reads a UTF-8 encoded string of byte length `len` starting at position `p`.

### `writeUTF8(buff: Uint8Array, p: number, str: string): void`

Writes a string encoded as UTF-8 at position `p`.

### `sizeUTF8(str: string): number`

Returns the number of bytes required to encode `str` in UTF-8.

```typescript
const len = sizeUTF8('Hello'); // 5
const len2 = sizeUTF8('Привет'); // 12
```

---

## Adler-32 Checksum

Used internally by the zlib wrapper. Not exported directly, but used by `deflate`/`inflate` for data integrity validation.

---

## Which Formats Use These Functions

| Format | Function | Purpose |
|--------|----------|---------|
| PNG | `deflate` / `inflate` | IDAT chunk compression (PNG uses zlib wrapping) |
| TIFF | `deflateRaw` / raw `inflate` | Deflate compression (TIFF handles its own framing, compression type `deflate = 32946`) |
| BMP | `readUshort` / `readUint` | File header parsing (file size, image offset) |
| ICO | `readUshort` / `readUint` | ICO directory parsing |
| GIF | `readUshort` | GIF header width/height parsing |
| TGA | `readUshort` / `readUint` | TGA header parsing |
| JPEG | `readUshort` | JPEG segment length parsing |
| PNG | `readUint` / `writeUint` | CRC and chunk length I/O |
| TIFF | `readUshort` / `readUint` | IFD entry reading |
| PSD | `readUint` | PSD signature and resource block validation |

---

## Full Example: Manual Compression Pipeline

```typescript
import {
  deflate, inflate, deflateRaw,
  readUint, writeUint, readUshort, writeUshort,
  readUTF8, writeUTF8, sizeUTF8,
} from 'image-in-browser';

// Compress data with maximum level
const raw = new Uint8Array([1, 2, 3, 4, 5, 255, 128, 64, 32]);
const compressed = deflate(raw, { level: 9 });
console.log(`Compressed: ${raw.length} -> ${compressed.length} bytes`);

// Decompress back
const restored = inflate(compressed);
console.log(`Roundtrip OK: ${restored.every((v, i) => v === raw[i])}`);

// Write a PNG-style CRC32 block
const buf = new Uint8Array(8);
writeUint(buf, 0, 13);        // length = 13 ("IHDR" + data)
writeUTF8(buf, 4, 'IHDR');    // type = "IHDR"
// buf = [0, 0, 0, 13, 0x49, 0x48, 0x44, 0x52]
```

---

[[Home]] | [[Quantizers|Quantizers]] | [[Common Utilities|Common-Utilities]] | [[API Overview|API-Overview]]
