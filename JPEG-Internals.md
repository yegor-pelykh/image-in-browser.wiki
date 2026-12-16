# JPEG Internals

Complete internal JPEG codec API: marker enumeration, color mode detection, frame structure, component decoding, huffman tables, quantization tables, JFIF/Adobe metadata, ICC profiles (see [[ICC Profiles|ICC-Profiles]]), EXIF metadata (see [[EXIF Metadata|EXIF]]), scan decoding, scaled decoding, chroma upsampling, and the inverse DCT pipeline.

---

## `JpegMarker` Enum

All JPEG segment markers with their standard byte values.

```typescript
enum JpegMarker {
  tem = 0x01,     // Temporary marker for arithmetic coding

  sof0 = 0xc0,    // Start of Frame 0: Baseline DCT (most common)
  sof1 = 0xc1,    // Start of Frame 1: Extended sequential DCT
  sof2 = 0xc2,    // Start of Frame 2: Progressive DCT
  sof3 = 0xc3,    // Start of Frame 3: Lossless (sequential)
  dht = 0xc4,     // Define Huffman Table
  sof5 = 0xc5,    // Start of Frame 5: Differential sequential DCT
  sof6 = 0xc6,    // Start of Frame 6: Differential progressive DCT
  sof7 = 0xc7,    // Start of Frame 7: Differential lossless
  jpg = 0xc8,     // JPEG extension
  sof9 = 0xc9,    // Start of Frame 9: Extended sequential DCT
  sof10 = 0xca,   // Start of Frame 10: Progressive DCT
  sof11 = 0xcb,   // Start of Frame 11: Lossless
  dac = 0xcc,     // Define Arithmetic Coding
  sof13 = 0xcd,   // Start of Frame 13: Differential sequential
  sof14 = 0xce,   // Start of Frame 14: Differential progressive
  sof15 = 0xcf,   // Start of Frame 15: Differential lossless

  rst0 = 0xd0,    // Restart marker 0
  rst1 = 0xd1,    // Restart marker 1
  rst2 = 0xd2,    // Restart marker 2
  rst3 = 0xd3,    // Restart marker 3
  rst4 = 0xd4,    // Restart marker 4
  rst5 = 0xd5,    // Restart marker 5
  rst6 = 0xd6,    // Restart marker 6
  rst7 = 0xd7,    // Restart marker 7
  soi = 0xd8,     // Start of Image
  eoi = 0xd9,     // End of Image
  sos = 0xda,     // Start of Scan
  dqt = 0xdb,     // Define Quantization Table
  dnl = 0xdc,     // Define Number of Lines
  dri = 0xdd,     // Define Restart Interval
  dhp = 0xde,     // Define Hierarchical Progression
  exp = 0xdf,     // Expand reference components

  app0 = 0xe0,    // Application segment 0 (JFIF)
  app1 = 0xe1,    // Application segment 1 (EXIF)
  app2 = 0xe2,    // Application segment 2 (ICC profile, FPXR)
  app3 = 0xe3,    // Application segment 3
  app4 = 0xe4,    // Application segment 4
  app5 = 0xe5,    // Application segment 5
  app6 = 0xe6,    // Application segment 6
  app7 = 0xe7,    // Application segment 7
  app8 = 0xe8,    // Application segment 8
  app9 = 0xe9,    // Application segment 9
  app10 = 0xea,   // Application segment 10
  app11 = 0xeb,   // Application segment 11
  app12 = 0xec,   // Application segment 12
  app13 = 0xed,   // Application segment 13 (Photoshop IRB)
  app14 = 0xee,   // Application segment 14 (Adobe)
  app15 = 0xef,   // Application segment 15

  jpg0 = 0xf0,    // JPEG extension 0
  jpg13 = 0xfd,   // JPEG extension 13
  com = 0xfe,     // Comment
  error = 0x100,  // Sentinel: parse error marker
}
```

---

## `JpegData`

The parsed in-memory representation of a complete JPEG file. This is the top-level container.

```typescript
class JpegData {
  // Static constants
  static readonly dctZigZag: number[];          // 80 elements: 64 zigzag entries + 16 trailing 63 safety entries
  static readonly dctSize = 8;                  // DCT block size
  static readonly dctSize2 = 64;                // DCT block element count
  static readonly numQuantizationTables = 4;    // Max quantization tables
  static readonly numHuffmanTables = 4;         // Max Huffman tables
  static readonly numArithTables = 16;          // Max arithmetic coding tables
  static readonly maxCompsInScan = 4;           // Max components per scan
  static readonly maxSamplingFactor = 4;        // Max horizontal/vertical sampling factor

  // Properties
  readonly input: InputBuffer<Uint8Array>;
  readonly jfif: JpegJfif | undefined;
  readonly adobe: JpegAdobe | undefined;
  readonly frame: JpegFrame | undefined;
  readonly resetInterval: number | undefined;
  readonly comment: string | undefined;
  readonly iccProfile: IccProfile | undefined;
  readonly exifData: ExifData;
  readonly quantizationTables: Array<Int16Array | undefined>;
  readonly frames: Array<JpegFrame | undefined>;
  readonly huffmanTablesAC: Array<Array<HuffmanNode | undefined> | undefined>;
  readonly huffmanTablesDC: Array<Array<HuffmanNode | undefined> | undefined>;
  readonly components: Array<JpegComponentData>;
  readonly width: number;
  readonly height: number;
  readonly scaledWidth: number;
  readonly scaledHeight: number;
  maxPixels: number;
  scale: number;
  fancyUpsampling: boolean;

  // Methods
  static toFix(val: number): number;
  validate(bytes: Uint8Array): boolean;
  readInfo(bytes: Uint8Array): JpegInfo | undefined;
  read(bytes: Uint8Array): void;
  decodeImage(bytes: Uint8Array): MemoryImage;
  getImage(): MemoryImage;
}
```

| Method | Description |
|--------|-------------|
| `validate(bytes)` | Checks that `bytes` starts with SOI and contains a supported SOF0/SOF1/SOF2 marker and an SOS marker |
| `readInfo(bytes)` | Parses header-only metadata without decoding pixels |
| `read(bytes)` | Full decode: parses all segments, builds huffman trees, reads scans |
| `decodeImage(bytes)` | Reads and renders in one step; honors `maxPixels`, `scale` and `fancyUpsampling` |
| `getImage()` | Renders already-decoded DCT coefficients into a MemoryImage |
| `toFix(val)` | Conversion helper for fixed-point arithmetic |

| Property | Description |
|----------|-------------|
| `maxPixels` | Maximum `width * height`; larger images throw `LibError` |
| `scale` | Downscale factor 1, 2, 4 or 8 applied while decoding |
| `fancyUpsampling` | Whether subsampled chroma is upsampled with libjpeg's triangle filter (default `true`); set `false` for sample replication in boxes. Box upsampling is always used when `scale === 8`. |
| `scaledWidth` / `scaledHeight` | Output size after `scale` |

See [[Decoding Limits & Errors|Decoding-Limits]] for scaled decoding and the
pixel budget.

---

## JPEG Color Modes

### `JpegColorMode` Enum

Identifies how the components in a JPEG frame are stored. Exported from `src/index.ts`.

```typescript
enum JpegColorMode {
  grayscale = 0,       // Single grayscale component
  grayscaleAlpha = 1,  // Grayscale and alpha components
  rgb = 2,             // RGB components stored directly
  yCbCr = 3,           // YCbCr components converted to RGB
  rgba = 4,            // RGBA components stored directly
  cmyk = 5,            // CMYK components without an Adobe marker
  adobeCmyk = 6,       // Adobe CMYK components (transform code 0)
  adobeYcck = 7,       // Adobe YCCK components (non-zero transform code)
}
```

| Mode | Output | Conversion |
|------|--------|------------|
| `grayscale` | 3-channel RGB | Replicates the single component to R, G and B |
| `grayscaleAlpha` | 4-channel RGBA | Replicates component 0 to R, G and B; alpha is component 1 |
| `rgb` | 3-channel RGB | Copies the three components directly |
| `yCbCr` | 3-channel RGB | Converts Y, Cb, Cr to RGB |
| `rgba` | 4-channel RGBA | Copies the four components directly |
| `cmyk` | 3-channel RGB | Converts non-Adobe CMYK (`r = round((255 - c) * (255 - k) / 255)`, and likewise for G and B) |
| `adobeCmyk` | 3-channel RGB | Adobe CMYK convention: `r = (c * k) >> 8`, likewise for G and B (channels are stored inverted) |
| `adobeYcck` | 3-channel RGB | Converts Y, Cb, Cr to inverted RGB, then multiplies by the K component like Adobe CMYK |

### `getJpegColorMode()`

```typescript
function getJpegColorMode(
  componentsOrder: Array<number> | undefined,
  adobe: JpegAdobe | undefined
): JpegColorMode | undefined;
```

Determines the color mode from the frame's component identifiers and optional
Adobe APP14 marker. Returns `undefined` when the component order is missing or
the component count/layout is unsupported. `JpegData.readSOS` rejects such
frames with `LibError`, and `JpegImageWriter` rejects them with `LibError`.

| Components | Marker / identifiers | Result |
|------------|----------------------|--------|
| 1 | — | `grayscale` |
| 2 | — | `grayscaleAlpha` |
| 3 | Adobe, `transformCode === 1` | `yCbCr` |
| 3 | Adobe, other `transformCode` | `rgb` |
| 3 | No Adobe, identifiers `'R'`, `'G'`, `'B'` (0x52, 0x47, 0x42) | `rgb` |
| 3 | No Adobe, any other identifiers | `yCbCr` |
| 4 | Adobe, `transformCode === 0` | `adobeCmyk` |
| 4 | Adobe, non-zero `transformCode` | `adobeYcck` |
| 4 | No Adobe, identifiers `'C'`, `'M'`, `'Y'`, `'K'` (0x43, 0x4d, 0x59, 0x4b) | `cmyk` |
| 4 | No Adobe, identifiers `0`, `1`, `2`, `3` | `rgba` |
| 4 | No Adobe, any other identifiers | `undefined` |
| 0 or > 4 | — | `undefined` |

---

## `JpegFrame`

Represents a JPEG frame header (SOF0, SOF1 or SOF2; other SOF markers are rejected).

```typescript
class JpegFrame {
  constructor(
    components: Map<number, JpegComponent>,
    componentsOrder: Array<number>,
    extended: boolean,
    progressive: boolean,
    precision: number,
    scanLines: number,
    samplesPerLine: number
  );

  readonly components: Map<number, JpegComponent>;
  readonly componentsOrder: Array<number>;
  readonly extended: boolean;
  readonly progressive: boolean;
  readonly precision: number;
  readonly scanLines: number;
  readonly samplesPerLine: number;
  readonly maxHSamples: number;
  readonly maxVSamples: number;
  readonly mcusPerLine: number;
  readonly mcusPerColumn: number;

  prepare(opts?: { dcOnly?: boolean; band?: boolean }): void;
}
```

`prepare()` computes sampling/MCU counts and allocates the component coefficient
buffers; `dcOnly` keeps only each block's DC coefficient and `band` keeps one
row of MCUs for row-at-a-time decoding.

| Property | Description |
|----------|-------------|
| `components` | Map of component ID to JpegComponent |
| `componentsOrder` | Component IDs in frame-header (SOF) order |
| `extended` | True for an extended sequential (SOF1) frame |
| `progressive` | True for progressive JPEG (multiple scans) |
| `precision` | Sample precision (8 or 12) |
| `scanLines` | Number of scan lines (image height) |
| `samplesPerLine` | Samples per line (image width) |
| `maxHSamples` | Maximum horizontal sampling factor |
| `maxVSamples` | Maximum vertical sampling factor |
| `mcusPerLine` | MCUs (Minimum Coded Units) per row |
| `mcusPerColumn` | MCUs per column |

---

## `JpegComponent`

A single color component (Y, Cb, Cr, etc.) within a frame.

```typescript
class JpegComponent {
  constructor(
    hSamples: number,
    vSamples: number,
    quantizationTableList: Array<Int16Array | undefined>,
    quantizationIndex: number
  );

  readonly hSamples: number;
  readonly vSamples: number;
  readonly blocksPerLine: number;
  readonly blocksPerColumn: number;
  readonly blocksPerLineForMcu: number;
  readonly blocksPerColumnForMcu: number;
  coefficients: Int16Array;                 // Flat DCT coefficient storage
  dcOnly: boolean;                          // Keep only each block's DC coefficient
  bandBlockRows: number;                    // Rows of blocks decoded for the current band
  quantizationTable: Int16Array | undefined;
  huffmanTableDC: Array<HuffmanNode | undefined>;    // get/set
  huffmanTableAC: Array<HuffmanNode | undefined>;    // get/set
  huffmanLookupDC: Uint16Array;                       // get/set
  huffmanLookupAC: Uint16Array;                       // get/set
  pred: number;                                       // get/set

  setBlocks(
    blocksPerLine: number,
    blocksPerColumn: number,
    blocksPerLineForMcu: number,
    blocksPerColumnForMcu: number,
    dcOnly?: boolean,
    band?: boolean
  ): void;
}
```

| Property | Description |
|----------|-------------|
| `hSamples` | Horizontal sampling factor (1-4; `maxSamplingFactor` is 4) |
| `vSamples` | Vertical sampling factor (1-4; `maxSamplingFactor` is 4) |
| `coefficients` | Flat `Int16Array` of 8x8 DCT coefficients |
| `blocksPerLine` / `blocksPerColumn` | Blocks per row/column |
| `blocksPerLineForMcu` / `blocksPerColumnForMcu` | Block counts including MCU padding |
| `dcOnly` | True only for 1/8-scale decoding (`scale === 8`), when each block keeps only its DC coefficient |
| `bandBlockRows` | How many block rows of the current band are available |
| `quantizationTable` | Reference to the quantization table for this component |
| `huffmanTableDC` / `huffmanTableAC` | Huffman trees for DC/AC coefficients |
| `huffmanLookupDC` / `huffmanLookupAC` | Lookahead tables for faster Huffman decoding |
| `pred` | DC prediction value (cumulative for successive blocks) |

---

## `JpegComponentData`

Component data buffer after dequantization and inverse DCT.

```typescript
class JpegComponentData {
  constructor(
    hSamples: number, maxHSamples: number,
    vSamples: number, maxVSamples: number,
    lines: Array<Uint8Array | undefined>
  );

  readonly hSamples: number;
  readonly maxHSamples: number;
  readonly vSamples: number;
  readonly maxVSamples: number;
  readonly lines: Array<Uint8Array | undefined>;
  readonly hScaleShift: number;
  readonly vScaleShift: number;
}
```

---

## `JpegScan`

Represents a JPEG scan (SOS segment). Handles the actual bitstream decoding of DCT coefficients.

```typescript
type DecodeFunction = (
  component: JpegComponent,
  coefficients: Int16Array,
  offset: number
) => void;

class JpegScan {
  constructor(
    input: InputBuffer<Uint8Array>,
    frame: JpegFrame,
    components: Array<JpegComponent>,
    spectralStart: number,
    spectralEnd: number,
    successivePrev: number,
    successive: number,
    resetInterval?: number
  );

  readonly input: InputBuffer<Uint8Array>;
  readonly frame: JpegFrame;
  readonly precision: number;
  readonly samplesPerLine: number;
  readonly scanLines: number;
  readonly mcusPerLine: number;
  readonly progressive: boolean;
  readonly maxH: number;
  readonly maxV: number;
  readonly components: Array<JpegComponent>;
  readonly resetInterval: number | undefined;
  readonly spectralStart: number;
  readonly spectralEnd: number;
  readonly successivePrev: number;
  readonly successive: number;
  readonly bitsData: number;
  readonly bitsCount: number;
  readonly eobrun: number;
  readonly successiveACState: number;
  readonly successiveACNextValue: number;
  onRow: ((row: number) => void) | undefined;  // get/set

  decode(): void;
}
```

| Property | Description |
|----------|-------------|
| `spectralStart` | First DCT coefficient index in this scan (progressive) |
| `spectralEnd` | Last DCT coefficient index in this scan (progressive) |
| `successivePrev` | Previous successive approximation bit position |
| `successive` | Current successive approximation bit position (0 = first scan for this band) |
| `eobrun` | End-of-band run length (progressive AC refinement) |
| `resetInterval` | MCU restart interval (from DRI marker) |

Progressive AC refinement applies the successive-approximation correction bit
away from zero: when the correction bit is set, a positive coefficient adds
`1 << successive` and a negative coefficient subtracts it (`refineAC`), matching
baseline JPEG coefficients.

---

## Huffman Coding

### `JpegHuffman`

Build-time node used while constructing a Huffman lookup tree from DHT code lengths.

```typescript
class JpegHuffman {
  readonly children: Array<HuffmanNode | undefined>;
  readonly index: number;

  incrementIndex(): void;
}
```

### `HuffmanNode`, `HuffmanParent`, `HuffmanValue`

```typescript
abstract class HuffmanNode {}

class HuffmanParent extends HuffmanNode {
  readonly children: (HuffmanNode | undefined)[];
}

class HuffmanValue extends HuffmanNode {
  readonly value: number;
}
```

### `HuffmanTable`

A flat lookup table built from code lengths, used by the encoder.

```typescript
class HuffmanTable {
  readonly code: Int32Array;    // 256 entries
  readonly length: Uint8Array;  // 256 entries
}
```

---

## `JpegImageWriter`

Converts decoded component lines into the output `MemoryImage`, optionally in
bands as rows are decoded. It bakes the EXIF orientation into the image and uses
`getJpegColorMode()` to choose the output layout: 3-channel RGB for grayscale,
YCbCr, RGB, CMYK and Adobe YCCK, and 4-channel RGBA for grayscale-alpha and
RGBA. Subsampled chroma is upsampled with libjpeg's triangle filter when
`jpeg.fancyUpsampling` is true and `jpeg.scale !== 8`; otherwise samples are
replicated in boxes. A row that needs a vertical neighbour line from the next
band is deferred until that band is decoded.

```typescript
class JpegImageWriter {
  constructor(jpeg: JpegData);
  readonly image: MemoryImage;
  writeRows(y0: number, y1: number): void;
}
```

### `JpegIccProfileReader`

Collects the APP2 `ICC_PROFILE` segments, which carry a 1-based sequence number
and the total part count, into one profile. See [[ICC Profiles|ICC-Profiles]] for
the storage details and the public `IccProfile` API.

```typescript
class JpegIccProfileReader {
  readonly profile: Uint8Array | undefined;
  read(block: InputBuffer<Uint8Array>): void;
}
```

### `RestartDecode`

Internal control-flow error class thrown when streaming/band decoding must
fall back to a full decode (for example, when another scan follows
already-converted bands). It extends `Error` and is exported for completeness;
application code should not need it. `RSTn` markers themselves are consumed
directly by the scan decoder.

---

## `JpegQuantize`

Dequantization and inverse DCT.

```typescript
abstract class JpegQuantize {
  static quantizeAndInverse(
    quantizationTable: Int16Array,
    coefficients: Int16Array,
    offset: number,
    dataOut: Uint8Array,
    dataIn: Int32Array
  ): void;

  static getImageFromJpeg(jpeg: JpegData): MemoryImage;
}
```

---

## JFIF & Adobe Metadata

### `JpegJfif`

JFIF (JPEG File Interchange Format) APP0 metadata.

```typescript
class JpegJfif {
  constructor(
    thumbWidth: number, thumbHeight: number,
    majorVersion: number, minorVersion: number,
    densityUnits: number, xDensity: number, yDensity: number,
    thumbData: InputBuffer<Uint8Array>
  );

  readonly thumbWidth: number;
  readonly thumbHeight: number;
  readonly majorVersion: number;
  readonly minorVersion: number;
  readonly densityUnits: number;    // 0 = no units, 1 = DPI, 2 = DPCM
  readonly xDensity: number;
  readonly yDensity: number;
  readonly thumbData: InputBuffer<Uint8Array>;
}
```

### `JpegAdobe`

Adobe APP14 metadata (color transform indicator).

```typescript
class JpegAdobe {
  constructor(
    version: number, flags0: number, flags1: number, transformCode: number
  );

  readonly version: number;
  readonly flags0: number;
  readonly flags1: number;
  readonly transformCode: number;   // Color transform: 0 = CMYK/unknown, 1 = YCbCr, 2 = YCCK
}
```

---

## `JpegInfo`

Lightweight metadata-only info. Implements `DecodeInfo`.

```typescript
class JpegInfo implements DecodeInfo {
  readonly width: number;
  readonly height: number;
  readonly numFrames: number;         // Always 1 for JPEG
  readonly backgroundColor: Color | undefined;
  numComponents: number;              // get/set

  setSize(width: number, height: number): void;
}
```

---

## Full Decode Pipeline

```typescript
import {
  JpegColorMode, JpegData, JpegDecoder, getJpegColorMode,
} from 'image-in-browser';

const decoder = new JpegDecoder();
const image = decoder.decode({ bytes: jpegBytes });

// Box chroma upsampling instead of the default triangle filter:
const boxy = new JpegDecoder(undefined, 1, false).decode({ bytes: jpegBytes });

// Or use low-level JpegData directly:
const jpeg = new JpegData();
jpeg.maxPixels = 1 << 26;
jpeg.scale = 2;
jpeg.fancyUpsampling = true;
const renderedImage = jpeg.decodeImage(jpegBytes);

console.log(`JFIF: ${jpeg.jfif?.majorVersion}.${jpeg.jfif?.minorVersion}`);
console.log(`Adobe transform: ${jpeg.adobe?.transformCode}`);
console.log(`Components: ${jpeg.components.length}`);
const mode = getJpegColorMode(jpeg.frame?.componentsOrder, jpeg.adobe);
console.log(`Color mode: ${mode !== undefined ? JpegColorMode[mode] : 'unsupported'}`);
console.log(`Progressive: ${jpeg.frame?.progressive}`);
console.log(`MCUs: ${jpeg.frame?.mcusPerLine}x${jpeg.frame?.mcusPerColumn}`);
console.log(`Scaled size: ${jpeg.scaledWidth}x${jpeg.scaledHeight}`);
console.log(`Huffman DC tables: ${jpeg.huffmanTablesDC.filter(t => t !== undefined).length}`);
console.log(`Huffman AC tables: ${jpeg.huffmanTablesAC.filter(t => t !== undefined).length}`);

// Or decode first and render with getImage()
const jpeg2 = new JpegData();
jpeg2.read(jpegBytes);
const image2 = jpeg2.getImage();
```

## Related Pages

- [[ICC Profiles|ICC-Profiles]] -- APP2 ICC segments and `IccProfile`.
- [[PNG Internals|PNG-Internals]] -- PNG chunks and APNG frames.
- [[TIFF Internals|TIFF-Internals]] -- TIFF entries and compression.
- [[WebP Internals|WebP-Internals]] -- VP8/VP8L codec internals.

---

[[Home]] | [[WebP Internals|WebP-Internals]] | [[PNG Internals|PNG-Internals]] | [[TIFF Internals|TIFF-Internals]]
