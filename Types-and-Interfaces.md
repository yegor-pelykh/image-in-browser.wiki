# Types & Interfaces

Complete reference of all exported TypeScript interfaces and type aliases.

---

## Decode/Encode Option Interfaces

### Top-Level Functions

```typescript
interface DecodeOptions {
  data: TypedArray;
}

interface DecodeMultiframeOptions extends DecodeOptions {
  frameIndex?: number;      // Omit to decode all frames
}

interface DecodeImageLargestOptions extends DecodeMultiframeOptions {
  largest?: boolean;
}

interface DecodeImageByMimeTypeOptions extends DecodeImageLargestOptions {
  mimeType: string;
}

interface DecodeNamedImageOptions extends DecodeImageLargestOptions {
  name: string;
}

interface DecodeJpgOptions extends DecodeOptions {
  maxPixels?: number;       // Default: defaultMaxPixels
  scale?: number;           // 1, 2, 4 or 8 (default: 1)
}

interface EncodeOptions {
  image: MemoryImage;
  skipExif?: boolean;
}

interface EncodeImageByMimeTypeOptions extends EncodeOptions {
  mimeType: string;
}

interface EncodeNamedImageOptions extends EncodeOptions {
  name: string;
}

interface EncodeJpgOptions extends EncodeOptions {
  quality?: number;
  chroma?: JpegChroma;
}

interface InjectJpgExifOptions extends DecodeOptions {
  exifData: ExifData;
}

interface EncodeAnimatedOptions extends EncodeOptions {
  singleFrame?: boolean;
}

interface EncodePngOptions extends EncodeAnimatedOptions {
  level?: CompressionLevel;
  filter?: PngFilterType;
  cicpData?: PngCicpData;
}

interface EncodeGifOptions extends EncodeAnimatedOptions {
  repeat?: number;
  numColors?: number;
  samplingFactor?: number;
  dither?: DitherKernel;
  ditherSerpentine?: boolean;
}

interface EncodeWebPOptions extends EncodeOptions {
  singleFrame?: boolean;
  exact?: boolean;          // Default: true
  lossless?: boolean;       // Default: true
  quality?: number;         // Default: 75
  method?: number;          // Default: 4
  alphaQuality?: number;    // Default: 100
}

interface EncodeIcoImagesOptions {
  images: MemoryImage[];
}
```

---

## Codec Interfaces

```typescript
interface DecoderDecodeOptions {
  bytes: Uint8Array;
  frameIndex?: number;
}

interface EncoderEncodeOptions {
  image: MemoryImage;
  singleFrame?: boolean;
  skipExif?: boolean;
}

interface DecodeInfo {
  width: number;
  height: number;
  backgroundColor: Color | undefined;
  numFrames: number;
}
```

---

## Encoder Init Options

```typescript
interface PngEncoderInitOptions {
  filter?: PngFilterType;
  level?: CompressionLevel;
  pixelDimensions?: PngPhysicalPixelDimensions;
  cicpData?: PngCicpData;
}

interface GifEncoderInitOptions {
  delay?: number;
  repeat?: number;
  numColors?: number;
  samplingFactor?: number;
  dither?: DitherKernel;
  ditherSerpentine?: boolean;
  ditherScanOrder?: DitherScanOrder;
  ditherStrength?: number;
  dispose?: number;
}

interface JpegEncoderEncodeOptions extends EncoderEncodeOptions {
  chroma?: JpegChroma;
}

interface VP8ConfigOptions {
  quality?: number;
  method?: number;
  segments?: number;
  snsStrength?: number;
  filterStrength?: number;
  filterSharpness?: number;
  filterType?: number;
  alphaQuality?: number;
  alphaFiltering?: number;
  alphaCompression?: boolean;
  exact?: boolean;
  emulateJpegSize?: boolean;
}
```

---

## Decoding Limits

```typescript
let defaultMaxPixels: number;             // 1 << 28 by default
function setDefaultMaxPixels(value: number): void;

class PixelBudget {
  readonly maxPixels: number;
  readonly what: string;
  constructor(maxPixels: number, opt?: { what?: string });
  add(width: number, height: number, count?: number): void;
}
```

See [[Decoding Limits & Errors|Decoding-Limits]] for the decoder defaults,
per-decoder overrides and error behavior.

---

## MemoryImage Options

```typescript
interface MemoryImageCreateOptions {
  width: number;
  height: number;
  format?: Format;
  numChannels?: number;       // 1 = gray, 2 = gray+alpha, 3 = RGB, 4 = RGBA
  withPalette?: boolean;
  paletteFormat?: Format;
  palette?: Palette;
  exifData?: ExifData;
  iccProfile?: IccProfile;
  loopCount?: number;
  frameType?: FrameType;
  frameDuration?: number;
  frameIndex?: number;
  backgroundColor?: Color;
  textData?: Map<string, string>;
}

interface MemoryImageFromBytesOptions extends MemoryImageCreateOptions {
  bytes: ArrayBufferLike;
  byteOffset?: number;
  rowStride?: number;
  channelOrder?: ChannelOrder;
}

interface MemoryImageCloneOptions {
  skipAnimation?: boolean;
  skipPixels?: boolean;
}

interface MemoryImageConvertOptions {
  format?: Format;
  numChannels?: number;
  alpha?: number;
  withPalette?: boolean;
  skipAnimation?: boolean;
}

interface MemoryImageColorExtremes {
  min: number;
  max: number;
}

interface MemoryImageGetBytesOptions {
  order?: ChannelOrder;
  alpha?: number;
}
```

`iccProfile` values are described in [[ICC Profiles|ICC-Profiles]], and EXIF
values in [[EXIF Metadata|EXIF]].

---

## Image Data Options

```typescript
interface MemoryImageDataGetBytesOptions {
  order?: ChannelOrder;
  inPlace?: boolean;
}
```

---

## Color Options

```typescript
interface ColorConvertOptions {
  format?: Format;
  numChannels?: number;
  alpha?: number;
}

interface ConvertColorOptions {
  from: Color;
  to?: Color;
  format?: Format;
  numChannels?: number;
  alpha?: number;
}
```

---

## Binary I/O Options

```typescript
interface InputBufferInitOptions<T extends TypedArray> {
  buffer: T;
  offset?: number;
  length?: number;
  bigEndian?: boolean;
}

interface OutputBufferInitOptions {
  bigEndian?: boolean;
  size?: number;
}
```

---

## CRC32 Options

```typescript
interface Crc32Options {
  buffer: Uint8Array;
  baseCrc?: number;
  position?: number;
  length?: number;
}
```

---

## Filter Options Interfaces

All 40+ filter option interfaces. The common `mask`/`maskChannel` pattern is
shown in [[Filters|Filters]]; option objects that support `linearBlend` include
that field, and its meaning is explained in [[Linear Light|Linear-Light]].

```typescript
interface AdjustColorOptions {
  image: MemoryImage;
  blacks?: Color;
  whites?: Color;
  mids?: Color;
  contrast?: number;
  brightness?: number;
  saturation?: number;
  gamma?: number;
  exposure?: number;
  hue?: number;
  amount?: number;
  maskChannel?: Channel;
  mask?: MemoryImage;
}

interface BillboardOptions { image: MemoryImage; grid?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface BleachBypassOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface BulgeDistortionOptions { image: MemoryImage; centerX?: number; centerY?: number; radius?: number; scale?: number; interpolation?: Interpolation; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface BumpToNormalOptions { image: MemoryImage; strength?: number; }
interface ChromaticAberrationOptions { image: MemoryImage; shift?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ColorHalftone { image: MemoryImage; amount?: number; centerX?: number; centerY?: number; angle?: number; size?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ColorOffsetOptions { image: MemoryImage; red?: number; green?: number; blue?: number; alpha?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ContrastOptions { image: MemoryImage; contrast: number; mode?: ContrastMode; maskChannel?: Channel; mask?: MemoryImage; }
interface ConvolutionOptions { image: MemoryImage; filter: number[]; div?: number; offset?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface CopyImageChannelsOptions { image: MemoryImage; from: MemoryImage; red?: Channel; green?: Channel; blue?: Channel; alpha?: Channel; scaled?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface DitherImageBayerOptions { image: MemoryImage; quantizer?: Quantizer; kernel?: DitherKernel; strength?: number; }
interface DitherImageOptions extends DitherImageBayerOptions { serpentine?: boolean; scanOrder?: DitherScanOrder; }
interface DotScreenOptions { image: MemoryImage; angle?: number; size?: number; centerX?: number; centerY?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface DropShadowOptions { image: MemoryImage; hShadow: number; vShadow: number; blur: number; shadowColor?: Color; }
interface EdgeGlowOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface EmbossOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface GammaOptions { image: MemoryImage; gamma: number; maskChannel?: Channel; mask?: MemoryImage; }
interface GaussianBlurOptions { image: MemoryImage; radius: number; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface GrayscaleOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HdrToLdrOptions { image: MemoryImage; exposure?: number; }
interface HexagonPixelateOptions { image: MemoryImage; centerX?: number; centerY?: number; size?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HistogramEqualizationOptions { image: MemoryImage; mode?: HistogramEqualizeMode; outputRangeMin?: number; outputRangeMax?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HistogramStretchOptions { image: MemoryImage; mode?: HistogramEqualizeMode; outputRangeMin?: number; outputRangeMax?: number; stretchClipRatio?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface InvertOptions { image: MemoryImage; maskChannel?: Channel; mask?: MemoryImage; }
interface LuminanceThresholdOptions { image: MemoryImage; threshold?: number; outputColor?: boolean; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface MonochromeOptions { image: MemoryImage; color?: Color; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface NoiseOptions { image: MemoryImage; sigma: number; type?: NoiseType; maskChannel?: Channel; mask?: MemoryImage; }
interface NormalizeOptions { image: MemoryImage; min: number; max: number; maskChannel?: Channel; mask?: MemoryImage; }
interface PixelateOptions { image: MemoryImage; size: number; mode?: PixelateMode; amount?: number; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface QuantizeOptions { image: MemoryImage; numberOfColors?: number; method?: QuantizeMethod; dither?: DitherKernel; ditherSerpentine?: boolean; ditherScanOrder?: DitherScanOrder; ditherStrength?: number; }
interface ReinhardToneMapOptions { image: MemoryImage; maskChannel?: Channel; mask?: MemoryImage; }
interface RemapColorsOptions { image: MemoryImage; red?: Channel; green?: Channel; blue?: Channel; alpha?: Channel; }
interface ScaleRgbaOptions { image: MemoryImage; scale: Color; maskChannel?: Channel; mask?: MemoryImage; }
interface SeparableConvolutionOptions { image: MemoryImage; kernel: SeparableKernel; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface SepiaOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SketchOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SmoothOptions { image: MemoryImage; weight: number; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface SobelOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SolarizeOptions { image: MemoryImage; threshold: number; mode?: SolarizeMode; }
interface StretchDistortionOptions { image: MemoryImage; centerX?: number; centerY?: number; interpolation?: Interpolation; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface VignetteOptions { image: MemoryImage; start?: number; end?: number; amount?: number; color?: Color; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
```

---

## Draw Option Interfaces

```typescript
interface DrawLineOptions { image: MemoryImage; line: Line; color: Color; antialias?: boolean; thickness?: number; blend?: BlendMode; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface DrawCircleOptions { image: MemoryImage; center: Point; radius: number; color: Color; antialias?: boolean; blend?: BlendMode; linearBlend?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface DrawPixelOptions { image: MemoryImage; pos: Point; color: Color; filter?: Color; alpha?: number; blend?: BlendMode; linearBlend?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface DrawPolygonOptions { image: MemoryImage; vertices: Point[]; color: Color; antialias?: boolean; thickness?: number; blend?: BlendMode; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface DrawRectOptions { image: MemoryImage; rect: Rectangle; color: Color; thickness?: number; radius?: number; blend?: BlendMode; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface FillOptions { image: MemoryImage; color: Color; maskChannel?: Channel.luminance; mask?: MemoryImage; }
interface FillCircleOptions { image: MemoryImage; center: Point; radius: number; color: Color; antialias?: boolean; blend?: BlendMode; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface FillFloodOptions { image: MemoryImage; start: Point; color: Color; threshold?: number; compareAlpha?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface FillPolygonOptions { image: MemoryImage; vertices: Point[]; color: Color; blend?: BlendMode; linearBlend?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface FillRectOptions { image: MemoryImage; rect: Rectangle; color: Color; radius?: number; alphaBlend?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface CompositeImageOptions { dst: MemoryImage; src: MemoryImage; dstX?: number; dstY?: number; dstW?: number; dstH?: number; srcX?: number; srcY?: number; srcW?: number; srcH?: number; blend?: BlendMode; linearBlend?: boolean; center?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface MaskFloodOptions { image: MemoryImage; start: Point; threshold?: number; compareAlpha?: boolean; fillValue?: number; }
```

`Draw.maskFlood` returns a `Uint8Array`, not a `MemoryImage`.

---

## Transform Option Interfaces

```typescript
interface TransformOptions { image: MemoryImage; }
interface CopyCropOptions { image: MemoryImage; rect: Rectangle; radius?: number; antialias?: boolean; }
interface CopyCropCircleOptions { image: MemoryImage; radius?: number; center?: Point; antialias?: boolean; }
interface CopyExpandCanvasOptions { image: MemoryImage; newWidth?: number; newHeight?: number; padding?: number; position?: ExpandCanvasPosition; backgroundColor?: Color; toImage?: MemoryImage; }
interface CopyRectifyOptions { image: MemoryImage; topLeft: Point; topRight: Point; bottomLeft: Point; bottomRight: Point; interpolation?: Interpolation; toImage?: MemoryImage; linearBlend?: boolean; }
interface CopyResizeCropSquareOptions { image: MemoryImage; size: number; interpolation?: Interpolation; radius?: number; antialias?: boolean; linearBlend?: boolean; }
interface CopyResizeOptionsUsingWidth { image: MemoryImage; width: number; height?: number; interpolation?: Interpolation; maintainAspect?: boolean; backgroundColor?: Color; linearBlend?: boolean; }
interface CopyResizeOptionsUsingHeight { image: MemoryImage; height: number; width?: number; interpolation?: Interpolation; maintainAspect?: boolean; backgroundColor?: Color; linearBlend?: boolean; }
interface CopyRotateOptions { image: MemoryImage; angle: number; interpolation?: Interpolation; linearBlend?: boolean; }
interface FlipOptions { image: MemoryImage; direction: FlipDirection; }
interface TrimOptions { image: MemoryImage; mode?: TrimMode; sides?: TrimSide; fuzzy?: number; padding?: number; }
interface ResizeOptions { image: MemoryImage; width?: number; height?: number; maintainAspect?: boolean; backgroundColor?: Color; interpolation?: Interpolation; linearBlend?: boolean; }
```

---

## Separable Kernel

```typescript
interface SeparableKernelApplyOptions {
  src: MemoryImage;
  dst: MemoryImage;
  horizontal?: boolean;
  maskChannel?: Channel;
  mask?: MemoryImage;
}
```

---

## EXIF Interfaces

The EXIF data model and tag lookup are documented in [[EXIF Metadata|EXIF]].

```typescript
interface ExifTagInitOptions {
  name: string;
  type?: IfdValueType;
  count?: number;
}
```

---

## PNG CICP Data

```typescript
interface PngCicpData {
  readonly colorPrimaries: number;
  readonly transferCharacteristics: number;
  readonly matrixCoefficients: number;
  readonly videoFullRangeFlag: number;
}
```

## Format-Specific Init Options

The corresponding codec internals are covered in
[[JPEG Internals|JPEG-Internals]], [[PNG Internals|PNG-Internals]],
[[TIFF Internals|TIFF-Internals]] and [[Image Formats|Image-Formats]].

```typescript
interface GifInfoInitOptions {
  width?: number; height?: number;
  backgroundColor?: Color;
  frames?: GifImageDesc[];
  colorResolution?: number;
  globalColorMap?: GifColorMap;
  isGif89?: boolean;
}

interface IcoInfoImageInitOptions {
  width: number; height: number;
  colorPalette: number;
  bytesSize: number; bytesOffset: number;
  colorPlanes: number; bitsPerPixel: number;
}

interface PngInfoInitOptions {
  width?: number; height?: number;
  bits?: number;
  colorType?: number;
  compressionMethod?: number;
  filterMethod?: number;
  interlaceMethod?: number;
}

interface PngFrameInitOptions {
  sequenceNumber?: number;
  width?: number; height?: number;
  xOffset?: number; yOffset?: number;
  delayNum?: number; delayDen?: number;
  dispose?: number;
  blend?: number;
}

interface TgaInfoInitOptions {
  width?: number; height?: number;
  imageOffset?: number;
  bitsPerPixel?: number;
}

interface TiffInfoInitOptions {
  bigEndian: boolean;
  signature: number;
  ifdOffset: number;
  images: TiffImage[];
}

interface TiffEntryInitOptions {
  tag: number; type: number; count: number;
  p: InputBuffer<Uint8Array>;
  valueOffset: number;
}

interface TiffFaxDecoderInitOptions { fillOrder: number; width: number; height: number; }

interface PvrAppleInfoOptions {
  width: number; height: number; mipCount: number; flags: number;
  texDataSize: number; bitsPerPixel: number;
  redMask: number; greenMask: number; blueMask: number; magic: number;
}

interface Pvr2InfoOptions {
  width: number; height: number; mipCount: number; flags: number;
  texDataSize: number; bitsPerPixel: number;
  redMask: number; greenMask: number; blueMask: number; alphaMask: number;
  magic: number; numTex: number;
}

interface Pvr3InfoOptions {
  width: number; height: number; mipCount: number; flags: number;
  format: number; order: number[];
  colorSpace: number; channelType: number; depth: number;
  numSurfaces: number; numFaces: number; metadataSize: number;
}
```

---

## PSD Effect Interfaces

The layer and effect model is documented in
[[PSD Format Internals|PSD-Format]].

```typescript
interface PsdEffectOptions {
  version: number;
  enabled: boolean;
}

interface PsdBevelEffectOptions extends PsdEffectOptions {
  angle: number;
  strength: number;
  blur: number;
  highlightBlendMode: string;
  shadowBlendMode: string;
  highlightColor: number[];
  shadowColor: number[];
  bevelStyle: number;
  highlightOpacity: number;
  shadowOpacity: number;
  globalAngle: boolean;
  upOrDown: number;
  realHighlightColor?: number[];
  realShadowColor?: number[];
}

interface PsdDropShadowEffectOptions extends PsdEffectOptions {
  blur: number;
  intensity: number;
  angle: number;
  distance: number;
  color: number[];
  blendMode: string;
  globalAngle: boolean;
  opacity: number;
  nativeColor: number[];
}

interface PsdInnerShadowEffectOptions extends PsdEffectOptions {
  blur: number;
  intensity: number;
  angle: number;
  distance: number;
  color: number[];
  blendMode: string;
  globalAngle: boolean;
  opacity: number;
  nativeColor: number[];
}

interface PsdInnerGlowEffectOptions extends PsdEffectOptions {
  blur: number;
  intensity: number;
  color: number[];
  blendMode: string;
  opacity: number;
  invert?: boolean;
  nativeColor?: number[];
}

interface PsdOuterGlowEffectOptions extends PsdEffectOptions {
  blur: number;
  intensity: number;
  color: number[];
  blendMode: string;
  opacity: number;
  nativeColor?: number[];
}

interface PsdSolidFillEffectOptions extends PsdEffectOptions {
  blendMode: string;
  color: number[];
  opacity: number;
  nativeColor: number[];
}
```

---

## PSD Channel Options

```typescript
interface ReadOptions {
  input: InputBuffer<Uint8Array>;
  id: number;
  width: number;
  height: number;
  bitDepth: number;
  compression: number;
  planeNumber: number;
  lineLengths?: Uint16Array;
}

interface ReadPlaneOptions {
  input: InputBuffer<Uint8Array>;
  width: number;
  height: number;
  bitDepth: number;
  compression?: number;
  lineLengths?: Uint16Array;
  planeNumber?: number;
}
```

## Related Pages

- [[API Overview|API-Overview]] -- Categorized public exports.
- [[Common Utilities|Common-Utilities]] -- Utility classes and shared types.
- [[Enums Reference|Enums-Reference]] -- Enum values used by these interfaces.
- [[Filters|Filters]] -- Filter options and their defaults.

---

[[Home]] | [[Common Utilities|Common-Utilities]] | [[Enums Reference|Enums-Reference]] | [[API Overview|API-Overview]]
