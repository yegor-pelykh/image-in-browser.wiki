# WebP Internals

VP8, VP8L, and Huffman codec internals for the WebP decoder and encoder. Complete API for WebP format detection, frame decoding, and metadata inspection.

---

## `WebPFormat` Enum

```typescript
enum WebPFormat {
  undefined = 0,   // Not yet determined or unknown
  lossy = 1,       // VP8 lossy compression
  lossless = 2,    // VP8L lossless compression
  animated = 3,    // Animated WebP (ANIM/ANMF chunks)
}
```

---

## `WebPInfo`

Top-level container metadata. Implements `DecodeInfo`.

```typescript
class WebPInfo implements DecodeInfo {
  constructor();

  width: number;                    // get/set
  height: number;                   // get/set
  backgroundColor: Color | undefined; // get/set
  hasAlpha: boolean;                // get/set
  format: WebPFormat;               // get/set
  hasAnimation: boolean;            // get/set
  iccpData: Uint8Array | undefined; // get/set
  exifData: string;                 // get/set
  xmpData: string;                  // get/set
  animLoopCount: number;            // get/set
  readonly frames: WebPFrame[];     // get
  readonly numFrames: number;       // get (frames.length)
}
```

| Property | Type | R/W | Description |
|----------|------|-----|-------------|
| `width` | `number` | get/set | Image width |
| `height` | `number` | get/set | Image height |
| `backgroundColor` | `Color \| undefined` | get/set | Background color from ANIM chunk |
| `hasAlpha` | `boolean` | get/set | Whether image has transparency |
| `format` | `WebPFormat` | get/set | Lossy, lossless, or animated |
| `hasAnimation` | `boolean` | get/set | Whether animated (ANIM chunk present) |
| `iccpData` | `Uint8Array \| undefined` | get/set | ICC profile data |
| `exifData` | `string` | get/set | EXIF metadata |
| `xmpData` | `string` | get/set | XMP metadata |
| `animLoopCount` | `number` | get/set | Animation loop count (0 = infinite) |
| `frames` | `WebPFrame[]` | get | Animation frames |
| `numFrames` | `number` | get | Number of frames |

---

## `WebPInfoInternal`

Internal format detection helper.

```typescript
class WebPInfoInternal {
  // Determines WebPFormat from RIFF chunk bytes
}
```

---

## `WebPFrame`

Represents a single frame in an animated WebP (ANMF chunk). Parsed from the input buffer during construction.

```typescript
class WebPFrame {
  constructor(input: InputBuffer<Uint8Array>, size: number);
}
```

| Property | Type | Description |
|----------|------|-------------|
| `x` | `number` | X coordinate of upper-left corner |
| `y` | `number` | Y coordinate of upper-left corner |
| `width` | `number` | Frame width in pixels |
| `height` | `number` | Frame height in pixels |
| `duration` | `number` | Display duration in milliseconds |
| `framePosition` | `number` | Position in the input buffer |
| `frameSize` | `number` | Size of frame data in bytes |
| `clearFrame` | `boolean` | Whether to clear to background before next frame |
| `isValid` | `boolean` | Frame validity flag |

---

## `VP8LImageTransformType` Enum

Types of image transforms used in the VP8L (lossless) bitstream.

```typescript
enum VP8LImageTransformType {
  predictor = 0,        // Predictor transform (spatial prediction)
  crossColor = 1,       // Cross-color transform (de-correlate RGB)
  subtractGreen = 2,    // Subtract green transform
  colorIndexing = 3,    // Color indexing (palette reduction)
}
```

| Transform | Description |
|-----------|-------------|
| `predictor` | Uses neighboring pixels to predict the current pixel. Reduces spatial redundancy. |
| `crossColor` | Transforms RGB to a color space where channels are decorrelated. Reduces correlation between color channels. |
| `subtractGreen` | Subtracts the green channel value from red and blue. Exploits the fact that green often correlates with R and B in natural images. |
| `colorIndexing` | Builds a palette of unique colors and replaces pixels with palette indices. Ideal for images with few distinct colors (graphics, icons). |

---

## VP8 (Lossy) Structural Classes

### `VP8`

Main VP8 decoder. Handles intra-frame prediction, macroblock decoding, dequantization, and inverse DCT (iDCT/Walsh-Hadamard transform).

```typescript
class VP8 {
  // Core VP8 decoding pipeline
}
```

### `VP8PictureHeader`

```typescript
class VP8PictureHeader {
  width = 0;
  height = 0;
  xscale = 0;         // Horizontal scale
  yscale = 0;         // Vertical scale
  colorspace = 0;     // 0 = YCbCr
  clampType = 0;      // Clamping type for reconstruction
}
```

### `VP8FrameHeader`

```typescript
class VP8FrameHeader {
  keyFrame = false;       // True for keyframes (I-frames)
  profile = 0;            // 0-3: profile complexity
  show = 0;               // Display frame flag
  partitionLength = 0;    // Length of the first partition
}
```

### `VP8SegmentHeader`

```typescript
class VP8SegmentHeader {
  // Segmentation map: 4 segments with independent quantization/filter parameters
}
```

### `VP8FilterHeader`

Loop filter configuration.

```typescript
class VP8FilterHeader {
  // Loop filter: level, sharpness, filter type per segment
}
```

### `VP8Filter`

Loop filter implementation for deblocking across macroblock boundaries.

### `VP8QuantMatrix`

```typescript
class VP8QuantMatrix {
  // Two quantization matrices (Y and UV)
}
```

### `VP8FInfo`

```typescript
class VP8FInfo {
  // F-level information (loop filter strength per block edge)
}
```

### `VP8BandProbas`

```typescript
class VP8BandProbas {
  // Probability tables for coefficient bands in the DCT domain
}
```

### `VP8Proba`

```typescript
class VP8Proba {
  // Combined probability tables for all block types
}
```

---

## VP8 Macroblock Classes

### `VP8MB`

```typescript
class VP8MB {
  // Macroblock: 16x16 pixels, mode (intra/inter), skip flag,
  // segment ID, UV mode, transform size
}
```

### `VP8MBData`

```typescript
class VP8MBData {
  // Per-macroblock decoded data: DCT coefficients,
  // intra prediction mode (DC, horizontal, vertical, TM, etc.),
  // context for coefficient decoding
}
```

### `VP8TopSamples`

```typescript
class VP8TopSamples {
  // Top-row reference samples for intra-prediction of the current macroblock row
}
```

---

## VP8L (Lossless) Classes

### `VP8L`

```typescript
class VP8L {
  // Lossless decoding: LZ77 backward references, color cache,
  // inverse transforms, Huffman-coded symbols
}
```

### `VP8LBitReader`

```typescript
class VP8LBitReader {
  // Bit-level reader for the VP8L bitstream
}
```

### `VP8LColorCache`

```typescript
class VP8LColorCache {
  // Color cache: stores recently used colors for back-reference lookup
}
```

### `VP8LTransform`

```typescript
class VP8LTransform {
  // Image transform data (predictor, subtract green, color indexing, cross color)
}
```

### `VP8LInternal`

```typescript
class VP8LInternal {
  // Internal decoder state management
}
```

### `VP8LMultipliers`

```typescript
class VP8LMultipliers {
  // Multipliers for color cache hash computation
}
```

---

## Alpha Channel

### `WebPAlpha`

```typescript
class WebPAlpha {
  // Handles alpha channel data (compressed with VP8L lossless or uncompressed)
}
```

---

## Huffman Coding (WebP-specific)

### `HuffmanCode`

```typescript
class HuffmanCode {
  // Single Huffman code entry (value + bits)
}
```

### `HuffmanCode32`

```typescript
class HuffmanCode32 {
  // 32-bit expanded Huffman code
}
```

### `HuffmanCodeList`

```typescript
class HuffmanCodeList {
  // Ordered list of Huffman codes
}
```

### `HuffmanTables`

```typescript
class HuffmanTables {
  // Collection of Huffman tables (multiple symbols)
}
```

### `HuffmanTablesSegment`

```typescript
class HuffmanTablesSegment {
  // Segment within Huffman tables
}
```

### `HuffmanTreeGroup`

```typescript
class HuffmanTreeGroup {
  // Group of Huffman trees (one per color component or region)
}
```

---

## Encoder Utilities

### `WebPBitWriter`

```typescript
class WebPBitWriter {
  // Bit writer for VP8L encoding
}
```

### `WebPClSymbol`

```typescript
class WebPClSymbol {
  // Symbol for WebP color-cache encoding
}
```

### `WebPFilters`

```typescript
class WebPFilters {
  // Predictor selection filters for lossless encoding
}
```

---

## Bit & Random Utilities

### `VP8BitReader`

```typescript
class VP8BitReader {
  // Bit reader for the main VP8 bitstream
}
```

### `VP8Random`

```typescript
class VP8Random {
  // VP8-specific pseudo-random number generator (for dithering/error diffusion)
}
```

---

## Usage with Decoder

```typescript
import { WebPDecoder, WebPFormat } from 'image-in-browser';

const decoder = new WebPDecoder();
const info = decoder.startDecode(bytes);

if (info) {
  console.log(`Format: ${WebPFormat[info.format]}`);
  console.log(`Alpha: ${info.hasAlpha}`);
  console.log(`Animated: ${info.hasAnimation}`);
  console.log(`ICC Profile: ${info.iccpData ? 'Yes' : 'No'}`);
  console.log(`EXIF: ${info.exifData ? 'Yes' : 'No'}`);
  console.log(`Size: ${info.width}x${info.height}`);

  if (info.hasAnimation) {
    console.log(`Frames: ${info.numFrames}, Loop: ${info.animLoopCount}`);
    for (let i = 0; i < decoder.numFrames; i++) {
      const frame = decoder.decodeFrame(i);
      console.log(`Frame ${i}: ${frame.width}x${frame.height}`);
    }
  } else {
    const image = decoder.decode({ bytes });
    console.log(`Decoded: ${image?.width}x${image?.height}`);
  }
}
```

---

[[Home]] | [[PSD Format Internals|PSD-Format]] | [[JPEG Internals|JPEG-Internals]] | [[PNG Internals|PNG-Internals]]
