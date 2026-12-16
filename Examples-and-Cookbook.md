# Examples & Cookbook

Practical recipes for common image processing tasks.

---

## 1. Read an Image from HTML File Input

```typescript
import { decodeImage } from 'image-in-browser';

const input = document.querySelector<HTMLInputElement>('#file-input')!;
input.addEventListener('change', async () => {
  const file = input.files?.[0];
  if (!file) return;
  const buffer = await file.arrayBuffer();
  const image = decodeImage({ data: new Uint8Array(buffer) });
  if (image) {
    console.log(`Loaded ${image.width}x${image.height}`);
  }
});
```

Pass `frameIndex: 0` if you only need the first frame of an animation and want
to skip decoding the rest.

---

## 2. Fetch and Decode from a URL

```typescript
import { decodeImageByMimeType } from 'image-in-browser';

async function loadImage(url, mimeType) {
  const resp = await fetch(url);
  const buf = await resp.arrayBuffer();
  return decodeImageByMimeType({ data: new Uint8Array(buf), mimeType });
}
```

---

## 3. Display Image in Browser Canvas

`ImageData` needs 4-channel RGBA bytes. Ask `getBytes` for that order; it will
convert 1-, 2- or 3-channel images when needed.

```typescript
import { ChannelOrder, Format } from 'image-in-browser';

function imageToCanvas(image, canvas) {
  const ctx = canvas.getContext('2d');
  canvas.width = image.width;
  canvas.height = image.height;
  const uint8 = image.format === Format.uint8
    ? image : image.convert({ format: Format.uint8 });
  const pixels = uint8.getBytes({ order: ChannelOrder.rgba });
  const imgData = new ImageData(
    new Uint8ClampedArray(pixels.buffer, pixels.byteOffset, pixels.byteLength),
    uint8.width, uint8.height
  );
  ctx.putImageData(imgData, 0, 0);
}
```

---

## 4. Create a Thumbnail

`decodeJpg` can decode at 1/8 scale, which is much faster than decoding the full
image and resizing it.

```typescript
import {
  decodeJpg, Transform, encodeJpg, Interpolation
} from 'image-in-browser';

function createThumbnail(bytes, size) {
  const img = decodeJpg({ data: bytes, scale: 8 });
  if (!img) throw new Error('Decode failed');
  const thumb = Transform.copyResizeCropSquare({
    image: img, size, interpolation: Interpolation.cubic
  });
  return encodeJpg({ image: thumb, quality: 80 });
}
```

---

## 5. Apply Instagram-Style Filter

```typescript
import { Filter, ColorRgba8 } from 'image-in-browser';

function applyFilter(image) {
  Filter.sepia({ image, amount: 0.15 });
  Filter.adjustColor({ image, contrast: 1.1, brightness: 1.05, saturation: 1.2 });
  Filter.vignette({
    image, start: 0.5, end: 0.9, amount: 0.4,
    color: new ColorRgba8(0, 0, 0, 255)
  });
}
```

---

## 6. Watermark with Compositing

```typescript
import { Draw, BlendMode } from 'image-in-browser';

function addWatermark(background, watermark) {
  const x = background.width - watermark.width - 10;
  const y = background.height - watermark.height - 10;
  Draw.compositeImage({
    dst: background,
    src: watermark,
    dstX: x,
    dstY: y,
    blend: BlendMode.alpha,
    linearBlend: true,
  });
}
```

`linearBlend: true` keeps thin or soft watermark edges from looking dark; see
[[Linear Light|Linear-Light]] for what changes and where else it applies.

---

## 7. Convert Between Formats

```typescript
import { decodeImage, encodeImageByMimeType } from 'image-in-browser';

function convertImage(inputBytes, outputMime) {
  const image = decodeImage({ data: inputBytes });
  return image ? encodeImageByMimeType({ image, mimeType: outputMime }) : undefined;
}

// PNG to WebP, JPEG to PNG, etc.
```

`encodeImageByMimeType` uses format defaults. For lossy WebP, call `encodeWebP`
directly so you can pass `lossless: false` and `quality`.

---

## 8. Process Animated GIF

```typescript
import { decodeGif, encodeGif, Filter } from 'image-in-browser';

function processGif(gifBytes) {
  const image = decodeGif({ data: gifBytes });
  if (!image) throw new Error('Decode failed');

  // GIF frames are palette-indexed; grayscale returns a new non-indexed
  // animation, leaving the original image unchanged.
  const gray = Filter.grayscale({ image });
  return encodeGif({ image: gray, repeat: 0, numColors: 128 });
}
```

---

## 9. Create Spritesheet

```typescript
import { MemoryImage, Draw, Point } from 'image-in-browser';

function createSpritesheet(images, cols) {
  const tileW = Math.max(...images.map(i => i.width));
  const tileH = Math.max(...images.map(i => i.height));
  const rows = Math.ceil(images.length / cols);
  const sheet = new MemoryImage({
    width: cols * tileW,
    height: rows * tileH,
    numChannels: 4,
  });

  images.forEach((img, i) => {
    const col = i % cols;
    const row = Math.floor(i / cols);
    Draw.compositeImage({
      dst: sheet,
      src: img,
      dstX: col * tileW,
      dstY: row * tileH,
    });
  });
  return sheet;
}
```

---

## 10. Edge Detection

```typescript
import { decodeJpg, Filter, encodePng } from 'image-in-browser';

function edgeDetect(jpgBytes) {
  const image = decodeJpg({ data: jpgBytes });
  if (!image) throw new Error('Decode failed');
  Filter.sobel({ image, amount: 1.5 });
  return encodePng({ image });
}
```

---

## 11. Pixelate for Privacy

`MemoryImage.getRange` is an iterator, not an image. Crop the region, pixelate
it, and composite it back.

```typescript
import { Transform, Filter, Draw, Rectangle, PixelateMode } from 'image-in-browser';

function censorRegion(image, x, y, w, h, blockSize) {
  const region = Transform.copyCrop({
    image,
    rect: Rectangle.fromXYWH(x, y, w, h),
  });
  Filter.pixelate({ image: region, size: blockSize, mode: PixelateMode.average });
  Draw.compositeImage({ dst: image, src: region, dstX: x, dstY: y });
}
```

---

## 12. Drop Shadow on Transparent Image

```typescript
import { Filter, ColorRgba8 } from 'image-in-browser';

function addShadow(image) {
  // dropShadow returns a new image; the input is not modified
  return Filter.dropShadow({
    image,
    hShadow: 5,
    vShadow: 5,
    blur: 10,
    shadowColor: new ColorRgba8(0, 0, 0, 128),
  });
}
```

---

## 13. Dithering for GIF

`Filter.ditherImage` returns a new palette-indexed image, so use its result.

```typescript
import { Filter, encodeGif, DitherKernel, DitherScanOrder } from 'image-in-browser';

function prepareForGif(image) {
  const indexed = Filter.ditherImage({
    image,
    kernel: DitherKernel.floydSteinberg,
    scanOrder: DitherScanOrder.zigzag,
  });
  return encodeGif({ image: indexed, numColors: 256 });
}
```

---

## 14. HDR to LDR Tone Mapping

```typescript
import { Filter } from 'image-in-browser';

// Tone map in place
Filter.reinhardToneMap({ image });

// Or produce a new 8-bit image with exposure and gamma
const ldr = Filter.hdrToLdr({ image, exposure: 1.5 });
```

---

## 15. Read EXIF Camera Info

```typescript
import { decodeJpgExif } from 'image-in-browser';

function readCameraInfo(jpgBytes) {
  const exif = decodeJpgExif({ data: jpgBytes });
  if (!exif) return null;

  return {
    make: exif.imageIfd.make ?? 'Unknown',
    model: exif.imageIfd.model ?? 'Unknown',
    orientation: exif.imageIfd.orientation,
    iso: exif.exifIfd.get(0x8827)?.toInt() ?? null,
  };
}
```

See [[EXIF Metadata|EXIF]] for the full tag API and injection utilities.

---

## 16. Trim Transparent Edges

```typescript
import { Transform, TrimSide, TrimMode } from 'image-in-browser';

function autoCrop(image) {
  // trim returns a new image; mode defaults to topLeftColor
  return Transform.trim({
    image,
    mode: TrimMode.transparent,
    sides: TrimSide.all,
    fuzzy: 0.05,
    padding: 2,
  });
}
```

---

## 17. Generate Noise Texture

```typescript
import { MemoryImage, Filter, NoiseType } from 'image-in-browser';

function generateNoiseTexture(w, h) {
  const image = new MemoryImage({ width: w, height: h });
  Filter.noise({ image, sigma: 0.5, type: NoiseType.gaussian });
  return image;
}
```

---

## 18. Chromatic Aberration Effect

```typescript
import { Filter } from 'image-in-browser';

function retroLook(image) {
  Filter.chromaticAberration({ image, shift: 3 });
}
```

---

## 19. Bulge Distortion

```typescript
import { Filter, Interpolation } from 'image-in-browser';

function fisheye(image) {
  Filter.bulgeDistortion({
    image,
    centerX: image.width / 2,
    centerY: image.height / 2,
    radius: Math.min(image.width, image.height) / 2,
    scale: 0.5,
    interpolation: Interpolation.linear,
  });
}
```

---

## 20. Full Pipeline: Load, Edit, Save

```typescript
import {
  decodeJpg, Filter, Transform, encodePng, Interpolation, Format,
} from 'image-in-browser';

async function fullPipeline(inputBytes) {
  let image = decodeJpg({ data: inputBytes });
  if (!image) throw new Error('Decode failed');
  Filter.adjustColor({ image, brightness: 1.1, saturation: 1.3 });
  Filter.gaussianBlur({ image, radius: 0.5, linearBlend: true });
  image = Transform.copyResize({
    image, width: 1200, maintainAspect: true, interpolation: Interpolation.cubic,
  });
  const hdr = image.convert({ format: Format.float32 });
  return encodePng({ image: hdr, level: 9 });
}
```

---

## 21. Encode a Windows Cursor

```typescript
import { CurEncoder, Point } from 'image-in-browser';

const encoder = new CurEncoder(new Map([[0, new Point(16, 16)]]));
const curBytes = encoder.encode({ image: cursor });
```

---

## 22. Limit Decoder Memory

```typescript
import { decodePng, setDefaultMaxPixels, LibError, PngDecoder } from 'image-in-browser';

// Global default
setDefaultMaxPixels(1 << 26);

try {
  const image = decodePng({ data: pngBytes });
  // Or with a per-call limit:
  const small = new PngDecoder(1 << 24).decode({ bytes: pngBytes });
} catch (e) {
  if (e instanceof LibError) {
    console.error('Image rejected:', e.message);
  }
}
```

See [[Decoding Limits & Errors|Decoding-Limits]] for per-decoder limits and the
error contract.

---

## 23. Multi-Page TIFF

`encodeTiff` writes every frame of a multi-frame `MemoryImage` as a page in its
own IFD; pass `singleFrame: true` to write only the first page.

```typescript
import { encodeTiff, decodeTiff } from 'image-in-browser';

const document = page1.clone();
document.addFrame(page2);
document.addFrame(page3);

// Every frame becomes a page (SubfileType = 2, PageNumber set)
const tiffBytes = encodeTiff({ image: document });
const decoded = decodeTiff({ data: tiffBytes });
console.log(decoded?.numFrames); // 3

// Only the first page
const firstPageBytes = encodeTiff({ image: document, singleFrame: true });
```

See [[TIFF Internals|TIFF-Internals]] for the page layout and EXIF tag handling.

## Related Pages

- [[Getting Started|Getting-Started]] -- Installation and the first steps.
- [[Filters|Filters]] -- The full filter API used in the recipes.
- [[Transform|Transform]] -- Geometric operations used in the recipes.
- [[Decoding Limits & Errors|Decoding-Limits]] -- Rejecting oversized or malformed input.

---

[[Home]] | [[Getting Started|Getting-Started]] | [[Filters|Filters]] | [[Transform|Transform]]
