# JPEG Internals

Complete internal JPEG codec API: marker enumeration, frame structure, component decoding, huffman tables, quantization tables, JFIF/Adobe metadata, scan decoding, and the inverse DCT pipeline.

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
  static readonly dctZigZag: number[];          // 64-element zigzag order array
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

  // Methods
  static toFix(val: number): number;
  validate(bytes: Uint8Array): boolean;
  readInfo(bytes: Uint8Array): JpegInfo | undefined;
  read(bytes: Uint8Array): void;
  getImage(): MemoryImage;
}
```

| Method | Description |
|--------|-------------|
| `validate(bytes)` | Checks if `bytes` is a valid JPEG (finds SOI marker) |
| `readInfo(bytes)` | Parses header-only metadata without decoding pixels |
| `read(bytes)` | Full decode: parses all segments, builds huffman trees, reads scans |
| `getImage()` | Renders the decoded DCT coefficients into a MemoryImage |
| `toFix(val)` | Conversion helper for fixed-point arithmetic |

---

## `JpegFrame`

Represents a JPEG frame header (SOF0-SOF15 segment).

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

  prepare(): void;
}
```

| Property | Description |
|----------|-------------|
| `components` | Map of component ID to JpegComponent |
| `componentsOrder` | Component IDs in scan order |
| `extended` | True for 12-bit precision (extended DCT) |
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
  readonly blocks: Array<Array<Int32Array>>;
  readonly blocksPerLine: number;
  readonly blocksPerColumn: number;
  readonly quantizationTable: Int16Array | undefined;
  huffmanTableDC: Array<HuffmanNode | undefined>;    // get/set
  huffmanTableAC: Array<HuffmanNode | undefined>;    // get/set
  pred: number;                                       // get/set

  setBlocks(blocks: Array<Array<Int32Array>>, blocksPerLine: number, blocksPerColumn: number): void;
}
```

| Property | Description |
|----------|-------------|
| `hSamples` | Horizontal sampling factor (1 or 2) |
| `vSamples` | Vertical sampling factor (1 or 2) |
| `blocks` | 2D array of 8x8 DCT coefficient blocks |
| `blocksPerLine` | Number of blocks per row |
| `blocksPerColumn` | Number of blocks per column |
| `quantizationTable` | Reference to the quantization table for this component |
| `huffmanTableDC` | Huffman tree for DC coefficients |
| `huffmanTableAC` | Huffman tree for AC coefficients |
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
type DecodeFunction = (component: JpegComponent, block: Int32Array) => void;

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

---

## Huffman Coding

### `JpegHuffman`

A complete Huffman table definition (DHT segment).

```typescript
class JpegHuffman {
  readonly children: Array<HuffmanNode | undefined>;
  readonly index: number;

  incrementIndex(): void;
}
```

### `HuffmanNode`, `HuffmanParent`, `HuffmanValue`

```typescript
class HuffmanNode {
  readonly children: (HuffmanNode | undefined)[];
  readonly value: number;
}

class HuffmanParent {
  // Internal parent node (branch)
}

class HuffmanValue {
  // Leaf node containing a decoded value
}
```

---

## `JpegQuantize`

Dequantization and inverse DCT.

```typescript
class JpegQuantize {
  static quantizeAndInverse(
    quantizationTable: Int16Array,
    coefBlock: Int32Array,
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
  readonly transformCode: number;   // Color transform: 0 = unknown, 1 = YCbCr, 2 = YCCK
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
import { JpegDecoder, JpegData, JpegMarker, JpegQuantize } from 'image-in-browser';

const decoder = new JpegDecoder();
const image = decoder.decode({ bytes: jpegBytes });

// Or use low-level JpegData directly:
const jpeg = new JpegData();
jpeg.read(jpegBytes);

console.log(`JFIF: ${jpeg.jfif?.majorVersion}.${jpeg.jfif?.minorVersion}`);
console.log(`Adobe transform: ${jpeg.adobe?.transformCode}`);
console.log(`Components: ${jpeg.components.length}`);
console.log(`Progressive: ${jpeg.frame?.progressive}`);
console.log(`MCUs: ${jpeg.frame?.mcusPerLine}x${jpeg.frame?.mcusPerColumn}`);
console.log(`Huffman DC tables: ${jpeg.huffmanTablesDC.filter(t => t !== undefined).length}`);
console.log(`Huffman AC tables: ${jpeg.huffmanTablesAC.filter(t => t !== undefined).length}`);

// Get fully decoded image
const renderedImage = jpeg.getImage();
```

---

[[Home]] | [[WebP Internals|WebP-Internals]] | [[PNG Internals|PNG-Internals]] | [[TIFF Internals|TIFF-Internals]]
