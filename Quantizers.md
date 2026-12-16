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
if (!image) throw new Error('Decode failed');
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
| `numberOfColors` | `number` | `256` | Target palette size (clamped to a minimum of 4 colors) |
| `samplingFactor` | `number` | `10` | Sampling factor (higher = faster/coarser); training visits `floor(width * height / samplingFactor)` samples |

The generated `palette` is an 8-bit RGB `PaletteUint8`. `numColors` reports the
trained network size, and `addImage(image)` adds another image to the training
and rebuilds the palette and lookup structures.

### Algorithm

Trains a self-organizing neural network on the image's color distribution. The network's weights converge to a set of representative colors. The palette lookup uses the same internal channel ordering as the generated palette, so returned color indices match `palette` entries. The `samplingFactor` divides the number of training samples: `floor(width * height / samplingFactor)` pixels are visited, spaced with a prime stride (`499`, `491`, `487` or `503`) rather than every Nth pixel. Images smaller than 1509 pixels use a stride of 1. Higher values are faster but less accurate; the default is `10`.

```typescript
import { NeuralQuantizer, decodeJpg } from 'image-in-browser';

const image = decodeJpg({ data: jpgBytes });
if (!image) throw new Error('Decode failed');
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
if (!image) throw new Error('Decode failed');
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

GIF encoding uses quantizers (`NeuralQuantizer`, `OctreeQuantizer` or `BinaryQuantizer`) and dithering for non-paletted frames. PNG uses a `NeuralQuantizer` only for animated images that already have a palette, to build a shared palette across frames; BMP encoding does not use quantizers.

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
  constructor(childIndex: number, depth: number, parent?: OctreeNode);

  r: number;                 // sum of red values (get/set)
  g: number;                 // sum of green values (get/set)
  b: number;                 // sum of blue values (get/set)
  count: number;             // number of colors (get/set)
  heapIndex: number;         // get/set
  paletteIndex: number;      // get/set
  childCount: number;        // get/set
  flags: number;             // get/set
  readonly childIndex: number;
  readonly children: Array<OctreeNode | undefined>;
  readonly depth: number;
  readonly parent: OctreeNode | undefined;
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

Geometry helpers (`circleTest`, `clipLine`) used by drawing and transforms. It
is exported; see [[Common Utilities|Common-Utilities]].

## Related Pages

- [[Palette|Palette]] -- Palette construction and indexed color.
- [[Packer (Deflate/Inflate)|Packer]] -- Deflate/inflate and binary I/O internals.
- [[Filters|Filters]] -- `Filter.quantize` and dithering.
- [[Core Classes|Core-Classes]] -- The `Quantizer` interface.

---

[[Home]] | [[Core Classes|Core-Classes]] | [[Palette|Palette]] | [[Packer (Deflate/Inflate)|Packer]]
