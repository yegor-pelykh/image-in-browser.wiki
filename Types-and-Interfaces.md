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
  frameIndex?: number;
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
  samplingFactor?: number;
  dither?: DitherKernel;
  ditherSerpentine?: boolean;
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
  samplingFactor?: number;
  dither?: DitherKernel;
  ditherSerpentine?: boolean;
  ditherScanOrder?: DitherScanOrder;
  ditherStrength?: number;
  dispose?: number;
}
```

---

## MemoryImage Options

```typescript
interface MemoryImageCreateOptions {
  width: number;
  height: number;
  format?: Format;
  numChannels?: number;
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

All 35+ filter option interfaces. Common base pattern shown; see [[Filters|Filters]] for full documentation.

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
interface BulgeDistortionOptions { image: MemoryImage; centerX?: number; centerY?: number; radius?: number; scale?: number; interpolation?: Interpolation; maskChannel?: Channel; mask?: MemoryImage; }
interface BumpToNormalOptions { image: MemoryImage; strength?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ChromaticAberrationOptions { image: MemoryImage; shift?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ColorHalftone { image: MemoryImage; amount?: number; centerX?: number; centerY?: number; angle?: number; size?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ColorOffsetOptions { image: MemoryImage; red?: number; green?: number; blue?: number; alpha?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface ContrastOptions { image: MemoryImage; contrast: number; mode?: ContrastMode; }
interface ConvolutionOptions { image: MemoryImage; filter: number[]; div?: number; offset?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface CopyImageChannelsOptions { image: MemoryImage; from: MemoryImage; red?: Channel; green?: Channel; blue?: Channel; alpha?: Channel; scaled?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface DitherImageOptions { image: MemoryImage; quantizer?: Quantizer; kernel?: DitherKernel; serpentine?: boolean; scanOrder?: DitherScanOrder; strength?: number; }
interface DotScreenOptions { image: MemoryImage; centerX?: number; centerY?: number; angle?: number; size?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface DropShadowOptions { image: MemoryImage; hShadow: number; vShadow: number; blur: number; shadowColor?: Color; maskChannel?: Channel; mask?: MemoryImage; }
interface EdgeGlowOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface EmbossOptions { image: MemoryImage; maskChannel?: Channel; mask?: MemoryImage; }
interface GammaOptions { image: MemoryImage; gamma: number; maskChannel?: Channel; mask?: MemoryImage; }
interface GaussianBlurOptions { image: MemoryImage; radius: number; maskChannel?: Channel; mask?: MemoryImage; }
interface GrayscaleOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HdrToLdrOptions { image: MemoryImage; exposure?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HexagonPixelateOptions { image: MemoryImage; centerX?: number; centerY?: number; size?: number; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HistogramEqualizationOptions { image: MemoryImage; mode?: HistogramEqualizeMode; outputRangeMin?: number; outputRangeMax?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface HistogramStretchOptions { image: MemoryImage; stretchClipRatio?: number; outputRangeMin?: number; outputRangeMax?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface InvertOptions { image: MemoryImage; maskChannel?: Channel; mask?: MemoryImage; }
interface LuminanceThresholdOptions { image: MemoryImage; threshold?: number; outputColor?: boolean; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface MonochromeOptions { image: MemoryImage; color?: Color; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface NoiseOptions { image: MemoryImage; sigma: number; type?: NoiseType; maskChannel?: Channel; mask?: MemoryImage; }
interface NormalizeOptions { image: MemoryImage; min: number; max: number; }
interface PixelateOptions { image: MemoryImage; size: number; mode?: PixelateMode; }
interface QuantizeOptions { image: MemoryImage; numberOfColors?: number; method?: QuantizeMethod; dither?: DitherKernel; ditherSerpentine?: boolean; ditherScanOrder?: DitherScanOrder; ditherStrength?: number; }
interface ReinhardToneMapOptions { image: MemoryImage; maskChannel?: Channel; mask?: MemoryImage; }
interface RemapColorsOptions { image: MemoryImage; red?: Channel; green?: Channel; blue?: Channel; alpha?: Channel; maskChannel?: Channel; mask?: MemoryImage; }
interface ScaleRgbaOptions { image: MemoryImage; scale: Color; maskChannel?: Channel; mask?: MemoryImage; }
interface SeparableConvolutionOptions { image: MemoryImage; kernel: SeparableKernel; }
interface SepiaOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SketchOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SmoothOptions { image: MemoryImage; weight: number; }
interface SobelOptions { image: MemoryImage; amount?: number; maskChannel?: Channel; mask?: MemoryImage; }
interface SolarizeOptions { image: MemoryImage; threshold: number; mode?: SolarizeMode; }
interface StretchDistortionOptions { image: MemoryImage; centerX?: number; centerY?: number; interpolation?: Interpolation; maskChannel?: Channel; mask?: MemoryImage; }
interface VignetteOptions { image: MemoryImage; start?: number; end?: number; amount?: number; color?: Color; maskChannel?: Channel; mask?: MemoryImage; }
```

---

## Draw Option Interfaces

```typescript
interface DrawLineOptions { image: MemoryImage; line: Line; color: Color; antialias?: boolean; thickness?: number; blend?: BlendMode; maskChannel?: Channel; mask?: MemoryImage; }
interface DrawCircleOptions { image: MemoryImage; center: Point; radius: number; color: Color; antialias?: boolean; blend?: BlendMode; mask?: MemoryImage; maskChannel?: Channel; }
interface DrawPixelOptions { image: MemoryImage; pos: Point; color: Color; filter?: Color; alpha?: number; blend?: BlendMode; linearBlend?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface DrawPolygonOptions { image: MemoryImage; vertices: Point[]; color: Color; antialias?: boolean; thickness?: number; blend?: BlendMode; maskChannel?: Channel; mask?: MemoryImage; }
interface DrawRectOptions { image: MemoryImage; rect: Rectangle; color: Color; thickness?: number; radius?: number; blend?: BlendMode; maskChannel?: Channel; mask?: MemoryImage; }
interface FillOptions { image: MemoryImage; color: Color; maskChannel?: Channel.luminance; mask?: MemoryImage; }
interface FillCircleOptions { image: MemoryImage; center: Point; radius: number; color: Color; antialias?: boolean; blend?: BlendMode; maskChannel?: Channel; mask?: MemoryImage; }
interface FillFloodOptions { image: MemoryImage; start: Point; color: Color; threshold?: number; compareAlpha?: boolean; maskChannel?: Channel; mask?: MemoryImage; }
interface FillPolygonOptions { image: MemoryImage; vertices: Point[]; color: Color; blend?: BlendMode; maskChannel?: Channel; mask?: MemoryImage; }
interface FillRectOptions { image: MemoryImage; rect: Rectangle; color: Color; radius?: number; alphaBlend?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface CompositeImageOptions { dst: MemoryImage; src: MemoryImage; dstX?: number; dstY?: number; dstW?: number; dstH?: number; srcX?: number; srcY?: number; srcW?: number; srcH?: number; blend?: BlendMode; linearBlend?: boolean; center?: boolean; mask?: MemoryImage; maskChannel?: Channel; }
interface MaskFloodOptions { image: MemoryImage; start: Point; threshold?: number; compareAlpha?: boolean; fillValue?: number; }
```

---

## Transform Option Interfaces

```typescript
interface TransformOptions { image: MemoryImage; }
interface CopyCropOptions { image: MemoryImage; rect: Rectangle; radius?: number; antialias?: boolean; }
interface CopyCropCircleOptions { image: MemoryImage; radius?: number; center?: Point; antialias?: boolean; }
interface CopyExpandCanvasOptions { image: MemoryImage; newWidth?: number; newHeight?: number; padding?: number; position?: ExpandCanvasPosition; backgroundColor?: Color; toImage?: MemoryImage; }
interface CopyRectifyOptions { image: MemoryImage; topLeft: Point; topRight: Point; bottomLeft: Point; bottomRight: Point; interpolation?: Interpolation; toImage?: MemoryImage; }
interface CopyResizeCropSquareOptions { image: MemoryImage; size: number; interpolation?: Interpolation; radius?: number; antialias?: boolean; }
interface CopyResizeOptionsUsingWidth { image: MemoryImage; width: number; height?: number; interpolation?: Interpolation; maintainAspect?: boolean; backgroundColor?: Color; }
interface CopyResizeOptionsUsingHeight { image: MemoryImage; height: number; width?: number; interpolation?: Interpolation; maintainAspect?: boolean; backgroundColor?: Color; }
interface CopyRotateOptions { image: MemoryImage; angle: number; interpolation?: Interpolation; }
interface FlipOptions { image: MemoryImage; direction: FlipDirection; }
interface TrimOptions { image: MemoryImage; mode?: TrimMode; sides?: TrimSide; fuzzy?: number; padding?: number; }
interface ResizeOptions { image: MemoryImage; width?: number; height?: number; maintainAspect?: boolean; backgroundColor?: Color; interpolation?: Interpolation; }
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

```typescript
interface ExifTagInitOptions {
  name: string;
  type?: IfdValueType;
  count?: number;
}
```

---

## Format-Specific Init Options

```typescript
interface GifInfoInitOptions { }
interface IcoInfoImageInitOptions { }
interface PngInfoInitOptions { }
interface PngFrameInitOptions {
  width?: number; height?: number;
  xOffset?: number; yOffset?: number;
  delayNum?: number; delayDen?: number;
  blendMode?: PngBlendMode;
  disposeMode?: PngDisposeMode;
}
interface TgaInfoInitOptions { }
interface TiffInfoInitOptions { bigEndian?: boolean; }
interface TiffEntryInitOptions { tag?: number; type?: number; count?: number; value?: number | number[]; }
interface TiffFaxDecoderInitOptions { }
interface PvrAppleInfoOptions { }
interface Pvr2InfoOptions { }
interface Pvr3InfoOptions { }
```

---

## PSD Effect Interfaces

```typescript
interface PsdEffectOptions { /* common options */ }
interface PsdBevelEffectOptions extends PsdEffectOptions {
  angle?: number; altitude?: number; depth?: number; size?: number; soften?: number;
  highlightMode?: string; highlightColor?: Color; shadowMode?: string; shadowColor?: Color;
}
interface PsdDropShadowEffectOptions extends PsdEffectOptions {
  angle?: number; distance?: number; spread?: number; size?: number; noise?: number;
  color?: Color; useGlobalLight?: boolean;
}
interface PsdInnerShadowEffectOptions extends PsdEffectOptions {
  angle?: number; distance?: number; choke?: number; size?: number; noise?: number;
  color?: Color; useGlobalLight?: boolean;
}
interface PsdInnerGlowEffectOptions extends PsdEffectOptions {
  color?: Color; size?: number; choke?: number; noise?: number;
  source?: string; range?: number; jitter?: number;
}
interface PsdOuterGlowEffectOptions extends PsdEffectOptions {
  color?: Color; size?: number; spread?: number; noise?: number;
  range?: number; jitter?: number;
}
interface PsdSolidFillEffectOptions extends PsdEffectOptions {
  color?: Color;
}
```

---

## PSD Channel Options

```typescript
interface ReadOptions { }
interface ReadPlaneOptions { }
```

---

[[Home]] | [[Common Utilities|Common-Utilities]] | [[Enums Reference|Enums-Reference]] | [[API Overview|API-Overview]]
