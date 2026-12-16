# WebP Internals

VP8, VP8L, and Huffman codec internals for the WebP decoder and encoder. Complete API for WebP format detection, frame decoding, metadata inspection, lossy VP8 encoding, lossless VP8L encoding, and RIFF chunk construction.

---

## `WebPDecoder`

```typescript
class WebPDecoder implements Decoder {
  maxPixels: number;   // Default: defaultMaxPixels
  constructor(bytes?: Uint8Array);
  readonly info: WebPInfo | undefined;  // get
  readonly numFrames: number;           // get
  isValidFile(bytes: Uint8Array): boolean;
  startDecode(bytes: Uint8Array): WebPInfo | undefined;
  decode(opt: DecoderDecodeOptions): MemoryImage | undefined;
  decodeFrame(frameIndex: number): MemoryImage | undefined;
}
```

`maxPixels` can be changed on the instance; it is checked for the canvas and
for every animation frame. See [[Decoding Limits & Errors|Decoding-Limits]] for
the shared default and `PixelBudget`.

---

## `WebPEncoder`

```typescript
class WebPEncoder implements Encoder {
  constructor(
    exact?: boolean,        // default true
    lossless?: boolean,     // default true
    quality?: number,       // default 75
    method?: number,        // default 4
    alphaQuality?: number   // default 100
  );
  readonly supportsAnimation: boolean;
  encode(opt: EncoderEncodeOptions): Uint8Array;
}
```

Lossless VP8L is used by default. With `lossless: false`, the encoder uses VP8
with the given `quality` (0-100) and `method` (0-6), and stores the alpha plane
in an `ALPH` chunk when the image has transparency. A frame larger than the
canvas throws `LibError`, because libwebp rejects such animations entirely.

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
| `hasAnimation` | `boolean` | get/set | Whether the VP8X animation flag is set (`format` becomes `animated` when an ANIM chunk is present) |
| `iccpData` | `Uint8Array \| undefined` | get/set | ICC profile data (see [[ICC Profiles|ICC-Profiles]]) |
| `exifData` | `string` | get/set | EXIF metadata |
| `xmpData` | `string` | get/set | XMP metadata |
| `animLoopCount` | `number` | get/set | Animation loop count (0 = infinite) |
| `frames` | `WebPFrame[]` | get | Animation frames |
| `numFrames` | `number` | get | Number of frames |

---

## `WebPInfoInternal`

Internal format detection helper.

```typescript
class WebPInfoInternal extends WebPInfo {
  frameCount: number;                  // get/set
  frame: number;                       // get/set
  alphaData: InputBuffer<Uint8Array> | undefined; // get/set
  // Additional decoded bitstream metadata used internally by the decoder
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
| `blendFrame` | `boolean` | Whether the frame is alpha-blended over the canvas (false replaces pixels outright) |
| `isValid` | `boolean` | Frame validity flag (effectively always `true`: the reserved-bit expression currently masks the wrong bit) |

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
  // Three quantization matrices (y1Mat, y2Mat, uvMat) plus uvQuant and dither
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
  // Per-block non-zero context flags: nz (4 bits luma + 4 bits chroma AC/DC)
  // and nzDc (1 bit DC)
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

## VP8 Encoder (Lossy)

### `VP8Config`

Encoder settings. `VP8ConfigOptions`:

```typescript
interface VP8ConfigOptions {
  quality?: number;          // 0-100 (default: 75)
  method?: number;           // 0-6 (default: 4)
  segments?: number;         // 1-4 (default: 4)
  snsStrength?: number;      // Spatial noise shaping 0-100 (default: 50)
  filterStrength?: number;   // Deblocking strength 0-100 (default: 60)
  filterSharpness?: number;  // 0-7 (default: 0)
  filterType?: number;       // 0 simple, 1 strong (default: 1)
  alphaQuality?: number;     // 0-100 (default: 100)
  alphaFiltering?: number;   // 0 none, 1 fast, 2 best (default: 1)
  alphaCompression?: boolean; // Compress the alpha plane (default: true)
  exact?: boolean;           // Keep color under transparent pixels (default: false)
  emulateJpegSize?: boolean; // Aim for libjpeg's size at this quality
}
```

`quality` is independent of JPEG's scale even though both are 0-100. `method`
enables progressively more expensive rate-distortion work: basic mode search
from 3, coefficient trellis from 5, and a trellis on every candidate at 6.

### `encodeVP8(image: MemoryImage, config: VP8Config): VP8Lossy`

Encodes one picture to a VP8 bitstream plus an optional alpha plane. Dimensions
above `maxDimension` (16383) throw `LibError`.

### `VP8Lossy`

```typescript
class VP8Lossy {
  readonly bitstream: Uint8Array;
  readonly alpha: Uint8Array | undefined;  // ALPH chunk payload, or undefined
}
```

### `VP8Encoder`

The block encoder used by `encodeVP8`. Takes the config and a planar `VP8Yuv`
picture; `encode()` returns the finished VP8 bitstream.

```typescript
class VP8Encoder {
  constructor(config: VP8Config, pic: VP8Yuv, partition0Limit?: number);
  readonly config: VP8Config;
  readonly enc: VP8EncState;
  encode(): Uint8Array;
}
```

### Supporting classes

| Class | Role |
|-------|------|
| `VP8Yuv`, `importYuv` | Planar luma/chroma picture and conversion from `MemoryImage` |
| `VP8BoolEncoder` | Boolean (binary arithmetic) coder used by the bitstream |
| `VP8EncState` | Frame-level encoder state shared across macroblocks |
| `VP8EncIterator` | Macroblock traversal and boundary sample access |
| `VP8EncProba` | Encoder-side probability tables |
| `VP8Quantizers`, `VP8SegmentInfo` | Per-segment quantizers and coding parameters |
| `VP8Matrix`, `VP8QuantMatrix` | Fixed-point quantization matrices |
| `VP8ModeScore`, `VP8Decimate`, `maxCost` | Mode search and rate-distortion scoring |
| `VP8Residual`, `VP8TokenBuffer` | Coefficient coding and token buffering |
| `MBAnalyzer` | Chooses how many quantizer segments the picture uses |
| `VP8SegmentInfo` | Quantizer step sizes and weights for one segment |
| `VP8Lossy` | The resulting bitstream plus alpha plane |
| `absBranchless`, `min2`, `nonZero`, `sar`, `signOf` | Small branchless arithmetic helpers |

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
  // Cross-color transform multipliers (greenToRed, greenToBlue, redToBlue)
  // and color-transform helpers
}
```

---

## VP8L Encoder (Lossless)

### `VP8LEncoder`

Encodes an image into a VP8L bitstream without the RIFF container.

```typescript
class VP8LEncoder {
  constructor(opt?: { exact?: boolean });
  readonly exact: boolean;
  encodeVP8L(image: MemoryImage): Uint8Array;
}
```

`exact` keeps the color under fully transparent pixels (default `false` for
`VP8LEncoder`; `WebPEncoder` passes its own `exact` default `true`); clearing
it flattens those pixels and usually shrinks the file.

`maxDimension` (16383) is the largest image either WebP bitstream can carry.
Huffman code lengths are built deterministically: equal-frequency symbols are
ordered by their symbol index, so the same image always produces the same VP8L
bitstream.

### Supporting classes

| Class | Role |
|-------|------|
| `VP8LBitWriter` | LSB-first bit writer |
| `VP8LAnalysis` | Chooses which transforms the stream should carry |
| `VP8LHistogram` | Symbol statistics and clustering |
| `VP8LHuffmanCodes`, `writeHuffmanCode` | Huffman code construction and serialization |
| `VP8LMetaHuffman`, `VP8LClustering`, `VP8LCover`, `optimalCover` | Meta-Huffman layout and optimal parse |
| `VP8LBackwardRefs`, `computeMatches`, `Lz77`, `VP8LMatches` | LZ77 match search and token stream |
| `VP8LCostModel`, `VP8LHistogram` | Entropy cost estimates for the parse |
| `VP8LColorCache`, `colorCacheKey`, `mul32` | Color cache and its hash |
| `VP8LColorMultipliers`, `VP8LTransform`, `VP8LImageTransformType` | Transforms and their parameters |
| `VP8LInternal`, `VP8LMultipliers` | Decoder-side transform state |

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
  // Standalone LSB-first bit writer (same bit order as VP8L);
  // the VP8L encoder itself uses VP8LBitWriter
}
```

### `WebPClSymbol`

```typescript
class WebPClSymbol {
  // Code-length symbol (symbol, extraBits, extraValue) used for
  // VP8L Huffman code-length encoding
}
```

### `WebPFilters`

```typescript
class WebPFilters {
  // Horizontal, vertical and gradient filters/unfilters for the WebP alpha plane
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

## RIFF Container Helpers

`WebPChunk` and the chunk builders are exported so an extended WebP container
can be assembled directly.

```typescript
class WebPChunk {
  constructor(tag: string, data: Uint8Array);
  readonly tag: string;
  readonly data: Uint8Array;
  readonly diskSize: number;       // 8 + data length + even-byte padding
  writeTo(out: OutputBuffer): void;
}

function webPTag(s: string): Uint8Array;
function vp8xFlags(
  hasIcc: boolean,
  hasAlpha: boolean,
  hasExif: boolean,
  hasXmp: boolean,
  hasAnimation: boolean
): number;
function vp8xChunkData(flags: number, width: number, height: number): Uint8Array;
function animChunkData(
  r: number, g: number, b: number, a: number, loopCount: number
): Uint8Array;
function anmfChunkData(
  x: number, y: number, width: number, height: number,
  duration: number, clearToBackground: boolean, blend: boolean,
  frame: WebPChunk[]
): Uint8Array;
function buildRiff(chunks: WebPChunk[]): Uint8Array;
```

`buildRiff` wraps the chunks in the RIFF/WebP header. `WebPEncoder` uses these
builders for the simple (`VP8 `/`VP8L` only) and extended (VP8X/ICCP/ANIM/ANMF/
EXIF) containers.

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

## Related Pages

- [[ICC Profiles|ICC-Profiles]] -- The `ICCP` chunk and extended container.
- [[JPEG Internals|JPEG-Internals]] -- Another block-based lossy codec.
- [[PNG Internals|PNG-Internals]] -- Another chunk-based lossless codec.
- [[PSD Format Internals|PSD-Format]] -- PSD structure, channel and layer records.

---

[[Home]] | [[PSD Format Internals|PSD-Format]] | [[JPEG Internals|JPEG-Internals]] | [[PNG Internals|PNG-Internals]]
