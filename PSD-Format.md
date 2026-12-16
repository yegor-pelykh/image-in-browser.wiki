# PSD Format Internals

Complete API for Adobe Photoshop PSD file structure, layers, channels, blend modes, masks, blending ranges, layer effects, and layer group/section data.

---

## `PsdImage`

The main PSD file representation. Implements `DecodeInfo`.

```typescript
class PsdImage implements DecodeInfo {
  static readonly psdSignature = 0x38425053;      // '8BPS'
  static readonly resourceBlockSignature = 0x3842494d; // '8BIM'

  constructor(bytes: Uint8Array, maxPixels?: number);
}
```

The constructor parses the header and slices out the image resource,
layer/mask and image data blocks, validating the signature, version and
padding. Channel count (1-56), dimensions and the pixel limit are checked in
`decode()`; `readLayerAndMaskData` rejects data too small for its declared
planes. A value `<= 0` disables the pixel limit; see
[[Decoding Limits & Errors|Decoding-Limits]] for the shared default and
per-decoder limits. `createImageFromChannels` accepts 8- and 16-bit input but
always creates an 8-bit/channel `MemoryImage`, so 16-bit samples are truncated
to their high byte; 16-bit RLE data is not decoded correctly. 1-bit (bitmap) and
32-bit data cannot be rendered.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `input` | `InputBuffer<Uint8Array> \| undefined` | Raw input buffer |
| `width` | `number` | Image width in pixels |
| `height` | `number` | Image height in pixels |
| `backgroundColor` | `Color \| undefined` | Background color |
| `numFrames` | `number` | Always 1 for PSD |
| `maxPixels` | `number` | Pixel limit for the image and its layers |
| `signature` | `number \| undefined` | File signature ('8BPS') |
| `version` | `number \| undefined` | PSD version (1 = Photoshop) |
| `channels` | `number` | Total channel count |
| `depth` | `number` | Header bit depth (1, 8, 16, 32; output is always 8-bit/channel and 16-bit input is truncated) |
| `colorMode` | `PsdColorMode \| undefined` | Color mode |
| `layers` | `PsdLayer[]` | All layers (top-to-bottom) |
| `mergeImageChannels` | `PsdChannel[]` | Merged composite image channels |
| `mergedImage` | `MemoryImage \| undefined` | Pre-composited flat image, populated eagerly during `decode()` |
| `imageResources` | `Map<number, PsdImageResource>` | Image resources by ID |
| `hasAlpha` | `boolean` | True if the file contains transparency information |
| `isValid` | `boolean` | True if signature matches `psdSignature` |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `decode` | `decode(): boolean` | Parses the PSD structure and builds the stored merged composite; returns success |
| `decodeImage` | `decodeImage(): MemoryImage \| undefined` | Decodes and returns the stored merged composite |
| `renderImage` | `renderImage(): MemoryImage` | Returns the stored merged composite when `decode()` populated it; otherwise creates an image and blends visible layers |
| `createImageFromChannels` | `static createImageFromChannels(width, height, channelList, colorMode?, bitDepth?): MemoryImage` | Creates a MemoryImage from raw channel data |

---

## `PsdBlendMode`

Photoshop layer blend modes. Values are four-character codes (FourCC) stored as `number` literals.

```typescript
class PsdBlendMode {
  constructor(value: number);
  readonly value: number;

  static readonly passThrough = 0x70617373;   // 'pass'
  static readonly normal = 0x6e6f726d;        // 'norm'
  static readonly dissolve = 0x64697373;      // 'diss'
  static readonly darken = 0x6461726b;        // 'dark'
  static readonly multiply = 0x6d756c20;      // 'mul '
  static readonly colorBurn = 0x69646976;     // 'idiv'
  static readonly linearBurn = 0x6c62726e;    // 'lbrn'
  static readonly darkenColor = 0x646b436c;   // 'dkCl'
  static readonly lighten = 0x6c697465;       // 'lite'
  static readonly screen = 0x7363726e;        // 'scrn'
  static readonly colorDodge = 0x64697620;    // 'div '
  static readonly linearDodge = 0x6c646467;   // 'lddg'
  static readonly lighterColor = 0x6c67436c;  // 'lgCl'
  static readonly overlay = 0x6f766572;       // 'over'
  static readonly softLight = 0x734c6974;     // 'sLit'
  static readonly hardLight = 0x684c6974;     // 'hLit'
  static readonly vividLight = 0x764c6974;    // 'vLit'
  static readonly linearLight = 0x6c4c6974;   // 'lLit'
  static readonly pinLight = 0x704c6974;      // 'pLit'
  static readonly hardMix = 0x684d6978;       // 'hMix'
  static readonly difference = 0x64696666;    // 'diff'
  static readonly exclusion = 0x736d7564;     // 'smud'
  static readonly subtract = 0x66737562;      // 'fsub'
  static readonly divide = 0x66646976;        // 'fdiv'
  static readonly hue = 0x68756520;           // 'hue '
  static readonly saturation = 0x73617420;    // 'sat '
  static readonly color = 0x636f6c72;         // 'colr'
  static readonly luminosity = 0x6c756d20;    // 'lum '
}
```

---

## `PsdColorMode` Enum

```typescript
enum PsdColorMode {
  bitmap = 0,        // Bilevel
  grayscale = 1,     // Grayscale
  indexed = 2,       // Indexed color
  rgb = 3,           // RGB
  cmyk = 4,          // CMYK
  multiChannel = 5,  // Multichannel
  duoTone = 6,       // Duotone
  lab = 7,           // CIE L*a*b*
}
```

> [!IMPORTANT]
> This enum uses the library's own numbering, which does not match the PSD
> specification. The spec uses 7 = multichannel, 8 = duotone and 9 = Lab; the
> library uses 5 = multichannel, 6 = duotone and 7 = Lab. As a result, standard
> Lab PSDs (mode 9) are rejected and multichannel PSDs (mode 7) are interpreted
> as Lab.

---

## `PsdFlag`

Layer flag bitmask values.

```typescript
class PsdFlag {
  constructor(value: number);
  readonly value: number;

  static readonly transparencyProtected = 1;          // Layer transparency is locked
  static readonly hidden = 2;                         // Layer is not visible
  static readonly obsolete = 4;                       // Obsolete flag
  static readonly photoshop5 = 8;                     // Photoshop 5.0+ layer info bit
  static readonly pixelDataIrrelevantToAppearance = 16; // Pixel data does not affect appearance
}
```

---

## `PsdLayer`

A single PSD layer with its channels, mask, effects, and group hierarchy.

```typescript
class PsdLayer {
  static readonly signature = 0x3842494d; // '8BIM'
  constructor(input: InputBuffer<Uint8Array>);
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `top` | `number \| undefined` | Top edge coordinate |
| `left` | `number \| undefined` | Left edge coordinate |
| `bottom` | `number` | Bottom edge coordinate |
| `right` | `number` | Right edge coordinate |
| `width` | `number` | Layer width (right - left) |
| `height` | `number` | Layer height (bottom - top) |
| `blendMode` | `number` | Blend mode key (FourCC as number) |
| `opacity` | `number` | Layer opacity (0-255) |
| `clipping` | `number \| undefined` | Clipping group ID |
| `flags` | `number` | Layer flags bitmask |
| `compression` | `number \| undefined` | Always `undefined`; layer parsing never sets it (channel compression is read in `PsdChannel.readPlane`) |
| `name` | `string \| undefined` | Layer name |
| `channels` | `PsdChannel[]` | Layer channels (RGB + alpha + masks) |
| `mask` | `PsdMask \| undefined` | Parsed layer mask data (not applied during decoding) |
| `blendingRanges` | `PsdBlendingRanges \| undefined` | Parsed blending range data (not applied during decoding) |
| `additionalData` | `Map<string, PsdLayerData>` | Additional layer metadata keyed by tag |
| `children` | `PsdLayer[]` | Always empty; the group hierarchy is not built |
| `parent` | `PsdLayer \| undefined` | Always undefined; the group hierarchy is not built |
| `layerImage` | `MemoryImage \| undefined` | Decoded pixel data of this layer |
| `effects` | `PsdEffect[]` | Parsed layer effects (drop shadow, bevel, glow, etc.; not applied during decoding) |
| `isVisible` | `boolean` | True if the `hidden` flag is not set |
| `type` | `number` | Section type: 0 = normal, 1 = open folder, 2 = closed folder, 3 = divider |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `getChannel` | `getChannel(id: number): PsdChannel \| undefined` | Returns a channel by its ID |
| `readImageData` | `readImageData(input: InputBuffer<Uint8Array>, psd: PsdImage): void` | Reads and decodes layer pixel data |

---

## `PsdChannel`

A single channel in a PSD layer.

```typescript
class PsdChannel {
  constructor(id: number, dataLength?: number);

  readonly id: number;
  readonly dataLength: number | undefined;
  readonly data: Uint8Array | undefined;

  static readonly red = 0;
  static readonly green = 1;
  static readonly blue = 2;
  static readonly black = 3;
  static readonly alpha = -1;
  static readonly mask = -2;
  static readonly realMask = -3;

  static readonly compressNone = 0;
  static readonly compressRle = 1;
  static readonly compressZip = 2;
  static readonly compressZipPredictor = 3;
}
```

### Channel ID Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `red` | `0` | Red color channel |
| `green` | `1` | Green color channel |
| `blue` | `2` | Blue color channel |
| `black` | `3` | Black/K channel (CMYK) |
| `alpha` | `-1` | Transparency alpha channel |
| `mask` | `-2` | User layer mask |
| `realMask` | `-3` | Real user-supplied layer mask |

### Compression Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `compressNone` | `0` | Raw uncompressed data |
| `compressRle` | `1` | RLE (PackBits) compression |
| `compressZip` | `2` | ZIP compression (without prediction; constant only — not decoded) |
| `compressZipPredictor` | `3` | ZIP compression with predictor (constant only — not decoded) |

`readPlane` currently decodes `compressNone` and `compressRle`; any other
compression value throws `LibError`.

### Static Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `read` | `static read(opt: ReadOptions): PsdChannel` | Reads a channel from input using the given options |

### Instance Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `readPlane` | `readPlane(opt: ReadPlaneOptions): void` | Reads plane data into the channel |

### `ReadOptions`

| Property | Type | Required | Description |
|-----------|------|----------|-------------|
| `input` | `InputBuffer<Uint8Array>` | **Yes** | Input buffer |
| `id` | `number` | **Yes** | Channel ID |
| `width` | `number` | **Yes** | Image width |
| `height` | `number` | **Yes** | Image height |
| `bitDepth` | `number` | **Yes** | Bit depth |
| `compression` | `number` | **Yes** | Compression type |
| `planeNumber` | `number` | **Yes** | Plane number |
| `lineLengths` | `Uint16Array` | No | Line lengths array |

### `ReadPlaneOptions`

| Property | Type | Required | Description |
|-----------|------|----------|-------------|
| `input` | `InputBuffer<Uint8Array>` | **Yes** | Input buffer |
| `width` | `number` | **Yes** | Width |
| `height` | `number` | **Yes** | Height |
| `bitDepth` | `number` | **Yes** | Bit depth |
| `compression` | `number` | No | Compression type |
| `lineLengths` | `Uint16Array` | No | Line lengths |
| `planeNumber` | `number` | No | Plane number |

---

## `PsdMask`

Layer mask data.

```typescript
class PsdMask {
  constructor(input: InputBuffer<Uint8Array>);
  
  readonly top: number;
  readonly left: number;
  readonly right: number;
  readonly bottom: number;
  readonly defaultColor: number;
  readonly flags: number;
  readonly params: number;
  readonly relative: boolean;    // true if (flags & 1) !== 0
  readonly disabled: boolean;    // true if (flags & 2) !== 0
  readonly invert: boolean;      // true if (flags & 4) !== 0
}
```

---

## `PsdBlendingRanges`

Blending range data for composite channel blending.

```typescript
class PsdBlendingRanges {
  constructor(input: InputBuffer<Uint8Array>);

  readonly grayBlackSrc: number;
  readonly grayWhiteSrc: number;
  readonly grayBlackDst: number;
  readonly grayWhiteDst: number;
  readonly blackSrc: Uint16Array | undefined;
  readonly whiteSrc: Uint16Array | undefined;
  readonly blackDst: Uint16Array | undefined;
  readonly whiteDst: Uint16Array | undefined;
}
```

---

## `PsdImageResource`

Image resource blocks (metadata). Corresponds to 8BIM resource blocks in PSD.

```typescript
class PsdImageResource {
  constructor(id: number, name: string, data: InputBuffer<Uint8Array>);

  readonly id: number;
  readonly name: string;
  readonly data: InputBuffer<Uint8Array>;
}
```

---

## Layer Effects

### `PsdEffect` (Base Class)

```typescript
class PsdEffect {
  constructor(opt: PsdEffectOptions);
  readonly version: number;
  readonly enabled: boolean;
}

interface PsdEffectOptions {
  version: number;
  enabled: boolean;
}
```

### `PsdBevelEffect`

Bevel and emboss layer effect.

| Property | Type | Description |
|----------|------|-------------|
| `angle` | `number` | Light angle |
| `strength` | `number` | Bevel strength |
| `blur` | `number` | Blur radius |
| `highlightBlendMode` | `string` | Blend mode for highlight |
| `shadowBlendMode` | `string` | Blend mode for shadow |
| `highlightColor` | `number[]` | Highlight color |
| `shadowColor` | `number[]` | Shadow color |
| `bevelStyle` | `number` | Bevel style |
| `highlightOpacity` | `number` | Highlight opacity |
| `shadowOpacity` | `number` | Shadow opacity |
| `globalAngle` | `boolean` | Whether to use global angle |
| `upOrDown` | `number` | Direction (up or down) |
| `realHighlightColor` | `number[] \| undefined` | Real highlight color (optional) |
| `realShadowColor` | `number[] \| undefined` | Real shadow color (optional) |

### `PsdDropShadowEffect`

Drop shadow layer effect.

| Property | Type | Description |
|----------|------|-------------|
| `blur` | `number` | Blur radius |
| `intensity` | `number` | Shadow intensity |
| `angle` | `number` | Light angle |
| `distance` | `number` | Shadow offset distance |
| `color` | `number[]` | Shadow color array |
| `blendMode` | `string` | Blend mode |
| `globalAngle` | `boolean` | Whether to use global angle |
| `opacity` | `number` | Shadow opacity |
| `nativeColor` | `number[]` | Native shadow color |

### `PsdInnerShadowEffect`

Inner shadow effect. Same properties as `PsdDropShadowEffect`.

| Property | Type | Description |
|----------|------|-------------|
| `blur` | `number` | Blur amount |
| `intensity` | `number` | Shadow intensity |
| `angle` | `number` | Light angle |
| `distance` | `number` | Shadow offset distance |
| `color` | `number[]` | Shadow color array |
| `blendMode` | `string` | Blend mode |
| `globalAngle` | `boolean` | Whether to use global angle |
| `opacity` | `number` | Shadow opacity |
| `nativeColor` | `number[]` | Native shadow color |

### `PsdInnerGlowEffect`

Inner glow layer effect.

| Property | Type | Description |
|----------|------|-------------|
| `blur` | `number` | Blur radius |
| `intensity` | `number` | Glow intensity |
| `color` | `number[]` | Glow color array |
| `blendMode` | `string` | Blend mode |
| `opacity` | `number` | Glow opacity |
| `invert` | `boolean \| undefined` | Whether to invert the glow (optional) |
| `nativeColor` | `number[] \| undefined` | Native glow color (optional) |

### `PsdOuterGlowEffect`

Outer glow layer effect.

| Property | Type | Description |
|----------|------|-------------|
| `blur` | `number` | Blur radius |
| `intensity` | `number` | Glow intensity |
| `color` | `number[]` | Glow color array |
| `blendMode` | `string` | Blend mode |
| `opacity` | `number` | Glow opacity |
| `nativeColor` | `number[] \| undefined` | Native glow color (optional) |

### `PsdSolidFillEffect`

Solid color fill layer effect.

| Property | Type | Description |
|----------|------|-------------|
| `blendMode` | `string` | Blend mode |
| `color` | `number[]` | Fill color array |
| `opacity` | `number` | Fill opacity |
| `nativeColor` | `number[]` | Native color array |

---

## Layer Group Data

### `PsdLayerData`

```typescript
class PsdLayerData {
  constructor(tag: string);
  readonly tag: string;
}
```

### `PsdLayerAdditionalData extends PsdLayerData`

```typescript
class PsdLayerAdditionalData extends PsdLayerData {
  constructor(tag: string, data: InputBuffer<Uint8Array>);
  readonly data: InputBuffer<Uint8Array>;
}
```

### `PsdLayerSectionDivider extends PsdLayerData`

```typescript
class PsdLayerSectionDivider extends PsdLayerData {
  static readonly tagName = 'lsct';

  readonly type: number;        // normal=0, openFolder=1, closedFolder=2, sectionDivider=3
  readonly key: string | undefined;
  readonly subType: number;     // normal=0, group=1

  static readonly normal = 0;
  static readonly openFolder = 1;
  static readonly closedFolder = 2;
  static readonly sectionDivider = 3;
  static readonly subTypeNormal = 0;
  static readonly subTypeGroup = 1;
}
```

### `PsdLayerDataFactory`

```typescript
class PsdLayerDataFactory {
  static createLayerData(
    tag: string,
    data: InputBuffer<Uint8Array>
  ): PsdLayerSectionDivider | PsdLayerAdditionalData;
}
```

Returns `PsdLayerSectionDivider` when `tag === 'lsct'`, otherwise `PsdLayerAdditionalData`.

---

## `PsdDecoder`

```typescript
class PsdDecoder implements Decoder {
  constructor(maxPixels?: number);
  readonly info: PsdImage | undefined;  // get
  readonly maxPixels: number;           // get
  decodePsd(bytes: Uint8Array): PsdImage | undefined;
  isValidFile(bytes: Uint8Array): boolean;
  startDecode(bytes: Uint8Array): PsdImage | undefined;
  decode(opt: DecoderDecodeOptions): MemoryImage | undefined;
}
```

`decodePsd` parses the structure and returns the `PsdImage` for metadata access;
`decode` returns the rendered composite image.

---

## Reading PSD Layers

```typescript
import { PsdDecoder } from 'image-in-browser';

const decoder = new PsdDecoder();
const image = decoder.decode({ bytes: psdBytes });

// The PsdDecoder internally uses PsdImage to parse layers
// For direct PSD structure access, use PsdImage:
const psd = new PsdImage(psdBytes);
psd.decode();

for (const layer of psd.layers) {
  console.log(`Layer: ${layer.name}, visible: ${layer.isVisible}, opacity: ${layer.opacity}`);
  console.log(`  Size: ${layer.width}x${layer.height}`);
  console.log(`  Blend: 0x${layer.blendMode.toString(16)}`);
  console.log(`  Channels: ${layer.channels.length}`);
  console.log(`  Effects: ${layer.effects.length}`);
  console.log(`  Children: ${layer.children.length}`);
  if (layer.mask) {
    console.log(`  Mask: (${layer.mask.left},${layer.mask.top})-(${layer.mask.right},${layer.mask.bottom})`);
  }
}
```

## Related Pages

- [[EXIF Metadata|EXIF]] -- EXIF/TIFF metadata structures and typed IFD values.
- [[Image Formats|Image-Formats]] -- PSD capabilities and limits.
- [[WebP Internals|WebP-Internals]] -- VP8/VP8L codec internals.
- [[PNG Internals|PNG-Internals]] -- Chunk-based image metadata.

---

[[Home]] | [[EXIF Metadata|EXIF]] | [[WebP Internals|WebP-Internals]] | [[PNG Internals|PNG-Internals]]
