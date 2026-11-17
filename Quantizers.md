# Quantizers

Color quantization reduces an image to a limited palette (e.g., 256 colors for GIF). The library provides three quantizer implementations, all implementing the `Quantizer` interface.

---

## `Quantizer` Interface

```typescript
interface Quantizer {
  readonly palette: Palette;
  getColorIndex(c: Color): number;
  getColorIndexRgb(r: number, g: number, b: number): number;
  getQuantizedColor(c: Color): Color;
  getIndexImage(image: MemoryImage): MemoryImage;
}
```

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `palette` | `Palette` | The generated color palette |
| `getColorIndex(c)` | `number` | Palette index for a color |
| `getColorIndexRgb(r,g,b)` | `number` | Palette index for RGB values |
| `getQuantizedColor(c)` | `Color` | The closest palette color to `c` |
| `getIndexImage(image)` | `MemoryImage` | An indexed palette image |

---

## `OctreeQuantizer`

Fast, good quality octree-based quantization. Suitable for most images.

### Constructor

```typescript
class OctreeQuantizer implements Quantizer {
  constructor(image: MemoryImage, numberOfColors?: number);
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `image` | `MemoryImage` | **required** | Image to analyze for palette generation |
| `numberOfColors` | `number` | `256` | Maximum number of colors in the palette |

### Algorithm

Builds an octree (8-way tree) by recursively subdividing the RGB color cube. Leaf nodes are merged when the color count exceeds the target. Produces palettes with good color distribution across the image.

```typescript
import { OctreeQuantizer, decodePng } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
const quantizer = new OctreeQuantizer(image, 256);
const palette = quantizer.palette;

// Get the quantized version of the image
const indexedImage = quantizer.getIndexImage(image);
```

---

## `NeuralQuantizer`

Higher quality neural network-based quantization based on the NeuQuant algorithm. Slower but produces better results for photographs.

### Constructor

```typescript
class NeuralQuantizer implements Quantizer {
  constructor(image: MemoryImage, numberOfColors?: number, samplingFactor?: number);
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `image` | `MemoryImage` | **required** | Image to analyze |
| `numberOfColors` | `number` | `256` | Target palette size |
| `samplingFactor` | `number` | `10` | Pixel sampling rate (higher = faster but less accurate) |

### Algorithm

Trains a self-organizing neural network on the image's color distribution. The network's weights converge to a set of representative colors. The `samplingFactor` controls how many pixels are used for training:

- `1`: every pixel is used (slowest, most accurate)
- `10`: every 10th pixel (default, balanced)
- `30`: every 30th pixel (fast, less accurate for small images)

```typescript
import { NeuralQuantizer, decodeJpg } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
const quantizer = new NeuralQuantizer(image, 256, 10);

// Get palette index for a specific color
const index = quantizer.getColorIndexRgb(255, 128, 64);
const quantizedColor = quantizer.getQuantizedColor(image.getPixel(10, 10));
```

---

## `BinaryQuantizer`

Bilevel (1-bit) quantization. Converts images to black and white.

### Constructor

```typescript
class BinaryQuantizer implements Quantizer {
  constructor(threshold?: number);
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `threshold` | `number` | `0.5` | Luminance threshold in the normalized 0-1 range |

### Algorithm

Maps each pixel to black or white using a fixed threshold. The two-color palette
is black and white; there is no image analysis step, so the quantizer can be
created before the image exists (as `Filter.quantize` does).

```typescript
import { BinaryQuantizer, decodePng } from 'image-in-browser';

const image = decodePng({ data: pngBytes });
const quantizer = new BinaryQuantizer(0.5);
const bwImage = quantizer.getIndexImage(image);
// bwImage now has a 2-color palette (black and white)
```

---

## `QuantizerType` Enum

```typescript
enum QuantizerType {
  octree = 0,
  neural = 1,
  binary = 2,
}
```

---

## Using Quantizers with Encoding

Quantizers are used automatically by encoders that require palette reduction (GIF, indexed PNG, BMP with palette).

```typescript
import { encodeGif, DitherKernel } from 'image-in-browser';

const gifBytes = encodeGif({
  image: myImage,
  numColors: 256,
  samplingFactor: 10,
  dither: DitherKernel.floydSteinberg,
});
```

The `Filter.quantize` method (described in [[Filters|Filters]]) also uses
quantizers and returns a new indexed image; it does not modify the input:

```typescript
import { Filter, QuantizeMethod, DitherKernel } from 'image-in-browser';

const indexed = Filter.quantize({
  image,
  numberOfColors: 64,
  method: QuantizeMethod.octree,
  dither: DitherKernel.floydSteinberg,
});
```

---

## Choosing a Quantizer

| Quantizer | Quality | Speed | Best For |
|-----------|---------|-------|----------|
| `OctreeQuantizer` | Good | Fast | General images, UI graphics |
| `NeuralQuantizer` | Best | Medium | Photographs, gradients |
| `BinaryQuantizer` | N/A | Fast | Bilevel (B&W) conversion |

---

## `OctreeNode` (exported helper)

```typescript
class OctreeNode {
  r: number;
  g: number;
  b: number;
  readonly pixels: number;
  readonly childCount: number;
  readonly children: OctreeNode[];
  readonly redIndex: number;
  readonly greenIndex: number;
  readonly blueIndex: number;
  readonly paletteIndex: number;

  addColor(r: number, g: number, b: number, level: number, parent: OctreeNode): OctreeNode;
}
```

Node in the octree structure used by `OctreeQuantizer`.

## `HeapNode` (exported helper)

```typescript
class HeapNode {
  readonly buf: Array<OctreeNode | undefined>;
  readonly n: number;
}
```

Min-heap used by `OctreeQuantizer` for merging least-populated nodes.

---

## Related Functions

### `ImageUtils` (Abstract Class)

Geometry helpers (`circleTest`, `clipLine`) used by drawing and quantizers. It is
exported; see [[Common Utilities|Common-Utilities]].

## Related Pages

- [[Palette|Palette]] -- Palette construction and indexed color.
- [[Packer (Deflate/Inflate)|Packer]] -- Deflate/inflate and binary I/O internals.
- [[Filters|Filters]] -- `Filter.quantize` and dithering.
- [[Core Classes|Core-Classes]] -- The `Quantizer` interface.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Palette|Palette]] | [[Packer (Deflate/Inflate)|Packer]]
