# PNG Internals

PNG chunk-level metadata classes: frames, filters, color types, CICP data, blend/dispose modes, and physical pixel dimensions. Full API surface for the APNG (animated PNG) frame model.

---

## `PngDecoder`

```typescript
class PngDecoder implements Decoder {
  constructor(maxPixels?: number);
  readonly input: InputBuffer<Uint8Array> | undefined;  // get
  readonly info: PngInfo;                               // get
  readonly maxPixels: number;                           // get
  readonly progressY: number;                           // get
  isValidFile(bytes: Uint8Array): boolean;
  startDecode(bytes: Uint8Array): PngInfo | undefined;
  decode(opt: DecoderDecodeOptions): MemoryImage | undefined;
  decodeFrame(frameIndex: number): MemoryImage | undefined;
}
```

- `maxPixels` defaults to `defaultMaxPixels` and is checked before allocation.
- `decode`/`decodeFrame` return `undefined` if inflation fails, the decompressed
  pixel data ends before the last row, or a row has an unknown filter type. The
  internal `InvalidPngData` error marks the last two cases; other malformed data
  throws `LibError`. See [[Decoding Limits & Errors|Decoding-Limits]] for the
  full contract.

---

## `PngInfo`

Top-level PNG metadata container. Implements `DecodeInfo` for use with the decoder interface.

### Constructor

```typescript
class PngInfo implements DecodeInfo {
  constructor(opt?: PngInfoInitOptions);
}
```

### `PngInfoInitOptions`

| Property | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `width` | `number` | No | `0` | Image width in pixels |
| `height` | `number` | No | `0` | Image height in pixels |
| `bits` | `number` | No | `0` | Bit depth (1, 2, 4, 8, 16) |
| `colorType` | `number` | No | -- | Raw color type number (see `PngColorType`) |
| `compressionMethod` | `number` | No | `0` | Compression method (always 0 for deflate) |
| `filterMethod` | `number` | No | `0` | Filter method (always 0 for adaptive) |
| `interlaceMethod` | `number` | No | `0` | Interlace method (0 = none, 1 = Adam7) |

### Properties

| Property | Type | R/W | Description |
|----------|------|-----|-------------|
| `width` | `number` | get/set | Image width |
| `height` | `number` | get/set | Image height |
| `backgroundColor` | `Color \| undefined` | get/set | Background color from bKGD chunk |
| `numFrames` | `number` | get/set | Number of frames |
| `bits` | `number` | get/set | Bit depth |
| `colorType` | `PngColorType \| undefined` | get/set | PNG color type |
| `compressionMethod` | `number` | get/set | Compression method |
| `filterMethod` | `number` | get/set | Filter method |
| `interlaceMethod` | `number` | get/set | Interlace method |
| `palette` | `Uint8Array \| undefined` | get/set | Palette data from PLTE chunk |
| `transparency` | `Uint8Array \| undefined` | get/set | Transparency data from tRNS chunk |
| `gamma` | `number \| undefined` | get/set | Gamma value from gAMA chunk |
| `iccpName` | `string` | get/set | ICC profile name |
| `iccpCompression` | `number` | get/set | ICC profile compression method |
| `iccpData` | `Uint8Array \| undefined` | get/set | ICC profile data (deflate-compressed; see [[ICC Profiles|ICC-Profiles]]) |
| `textData` | `Map<string, string>` | get | Text metadata from tEXt chunks |
| `pixelDimensions` | `PngPhysicalPixelDimensions \| undefined` | get/set | Physical pixel dimensions from pHYs chunk |
| `cicpData` | `PngCicpData \| undefined` | get/set | CICP data from cICP chunk |
| `repeat` | `number` | get/set | Animation repeat count |
| `idat` | `number[]` | get | List of IDAT chunk data offsets |
| `frames` | `PngFrame[]` | get | Animation frames (APNG) |
| `isAnimated` | `boolean` | get | True if frames array is non-empty |

---

## `PngColorType` Enum

```typescript
enum PngColorType {
  grayscale = 0,        // Each pixel is a grayscale sample
  rgb = 2,              // Each pixel is R, G, B triple
  indexed = 3,          // Each pixel is a palette index (requires PLTE chunk)
  grayscaleAlpha = 4,   // Each pixel is grayscale + alpha
  rgba = 6,             // Each pixel is R, G, B, A quadruple
}
```

> [!NOTE]
> Values 1 and 5 are intentionally skipped in the PNG specification. The library follows the spec exactly.

---

## `PngFilterType` Enum

PNG row filter algorithms. Applied per scanline to improve compression.

```typescript
enum PngFilterType {
  none = 0,     // No filter: raw bytes
  sub = 1,      // Subtract left neighbor pixel byte
  up = 2,       // Subtract above neighbor pixel byte
  average = 3,  // Average of left and above
  paeth = 4,    // Paeth predictor (adaptive)
}
```

### Filter Descriptions

| Filter | Algorithm | Best For |
|--------|-----------|----------|
| `none` | `Filt(x) = Orig(x)` | Random/noisy data, already-compressed data |
| `sub` | `Filt(x) = Orig(x) - Orig(x-bpp)` | Horizontal gradients |
| `up` | `Filt(x) = Orig(x) - Prior(x)` | Vertical gradients |
| `average` | `Filt(x) = Orig(x) - floor((Orig(x-bpp) + Prior(x)) / 2)` | Smooth areas |
| `paeth` | Paeth predictor: chooses nearest of left, above, or upper-left | General purpose, usually best |

The Paeth predictor is the default for non-palette images and typically yields the best compression; palette images are always encoded with filter `none`.

```typescript
import { PngEncoder, PngFilterType } from 'image-in-browser';

const encoder = new PngEncoder({
  filter: PngFilterType.paeth,
  level: 9,
});
```

---

## `PngBlendMode` Enum

Controls how APNG frames are composited over the previous frame.

```typescript
enum PngBlendMode {
  source = 0,   // Replace: fully overwrites the destination region
  over = 1,     // Alpha blend: composites using the frame's alpha channel
}
```

---

## `PngDisposeMode` Enum

Controls what happens to the output buffer after an APNG frame is rendered, before the next frame.

```typescript
enum PngDisposeMode {
  none = 0,          // Do nothing (leave frame visible)
  background = 1,    // Clear frame region to background color
  previous = 2,      // Restore previous frame content
}
```

---

## `PngFrame`

Represents a single frame in an animated PNG (APNG). Corresponds to the fcTL chunk.

### Constructor

```typescript
class PngFrame {
  constructor(opt: PngFrameInitOptions);
}
```

### `PngFrameInitOptions`

| Property | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sequenceNumber` | `number` | No | `0` | Frame sequence number |
| `width` | `number` | No | `0` | Frame width (may differ from image width) |
| `height` | `number` | No | `0` | Frame height |
| `xOffset` | `number` | No | `0` | Horizontal offset from left edge |
| `yOffset` | `number` | No | `0` | Vertical offset from top edge |
| `delayNum` | `number` | No | `0` | Frame delay numerator |
| `delayDen` | `number` | No | `0` | Frame delay denominator |
| `dispose` | `number` | No | `PngDisposeMode.none` | Disposal method |
| `blend` | `number` | No | `PngBlendMode.source` | Blend operation |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `fdat` | `number[]` | fdAT chunk data offsets |
| `sequenceNumber` | `number` | Frame number (sequential) |
| `width` | `number` | Frame pixel width |
| `height` | `number` | Frame pixel height |
| `xOffset` | `number` | Horizontal position |
| `yOffset` | `number` | Vertical position |
| `delayNum` | `number` | Frame delay numerator |
| `delayDen` | `number` | Frame delay denominator |
| `dispose` | `PngDisposeMode` | Disposal method |
| `blend` | `PngBlendMode` | Blend operation |
| `delay` | `number` | Computed: `0` if `delayDen === 0`, otherwise `delayNum / delayDen` |

> [!TIP]
> The `delay` getter provides the frame duration in seconds. Multiply by 1000 for milliseconds.

---

## `PngCicpData`

Coding-Independent Code Points (CICP) data from the cICP chunk. Specifies the color space information for HDR and wide-gamut images.

```typescript
interface PngCicpData {
  readonly colorPrimaries: number;
  readonly transferCharacteristics: number;
  readonly matrixCoefficients: number;
  readonly videoFullRangeFlag: number;
}
```

| Property | Description | Common Values |
|----------|-------------|---------------|
| `colorPrimaries` | Color primary chromaticities | 1 = BT.709, 9 = BT.2020, 12 = Display P3 |
| `transferCharacteristics` | Transfer function (gamma/EOTF) | 1 = BT.709, 13 = sRGB, 16 = PQ (ST 2084), 18 = HLG |
| `matrixCoefficients` | Matrix for deriving luma/chroma | 0 = RGB (identity), 1 = BT.709, 9 = BT.2020 |
| `videoFullRangeFlag` | Range flag | 0 = limited/narrow range, 1 = full range |

---

## `PngPhysicalPixelDimensions`

Physical dimensions from the pHYs chunk.

```typescript
class PngPhysicalPixelDimensions {
  constructor(xPxPerUnit: number, yPxPerUnit: number, unitSpecifier: number);

  readonly xPxPerUnit: number;
  readonly yPxPerUnit: number;
  readonly unitSpecifier: number;

  equals(other: PngPhysicalPixelDimensions): boolean;
  static fromDPI(dpiX: number, dpiY?: number): PngPhysicalPixelDimensions;
}
```

### Static Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `unitUnknown` | `0` | Unit is unknown (aspect ratio only) |
| `unitMeter` | `1` | Unit is pixels per meter |

### `fromDPI(dpiX, dpiY?)`

Converts DPI (dots per inch) to pixels per meter. If `dpiY` is omitted, it defaults to `dpiX`.

```typescript
const dims = PngPhysicalPixelDimensions.fromDPI(300); // 300 DPI
// dims.xPxPerUnit ≈ 11811 (300 * 39.37 inches per meter)
```

---

## `InvalidPngData`

```typescript
class InvalidPngData extends Error {}
```

Internal error thrown when decompressed PNG data ends before the last row or a
row declares an unknown filter type. `PngDecoder` catches it and returns
`undefined`; it is exported for completeness.

---

## Full APNG Decoding Example

```typescript
import {
  PngDecoder,
  PngBlendMode,
  PngDisposeMode,
  PngColorType,
} from 'image-in-browser';

const decoder = new PngDecoder();
const info = decoder.startDecode(bytes);
if (!info) {
  throw new Error('Invalid PNG');
}

console.log(`PNG: ${info.width}x${info.height}`);
console.log(`Color type: ${PngColorType[info.colorType ?? 0]}`);
console.log(`Animated: ${info.isAnimated}`);

if (info.isAnimated) {
  for (const frame of info.frames) {
    console.log(
      `Frame ${frame.sequenceNumber}: ` +
      `${frame.width}x${frame.height} at (${frame.xOffset},${frame.yOffset}), ` +
      `delay=${(frame.delay * 1000).toFixed(0)}ms, ` +
      `blend=${PngBlendMode[frame.blend]}, ` +
      `dispose=${PngDisposeMode[frame.dispose]}`
    );
  }
}
```

## Related Pages

- [[ICC Profiles|ICC-Profiles]] -- The `iCCP` chunk and profile compression.
- [[JPEG Internals|JPEG-Internals]] -- JPEG metadata and scans.
- [[TIFF Internals|TIFF-Internals]] -- TIFF pages and compression.
- [[Decoders & Encoders|Decoders-and-Encoders]] -- PNG decoder limits and errors.

---

[[Home]] | [[JPEG Internals|JPEG-Internals]] | [[TIFF Internals|TIFF-Internals]] | [[Decoders & Encoders|Decoders-and-Encoders]]
