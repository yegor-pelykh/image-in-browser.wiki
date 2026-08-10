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

```typescript
import { Format } from 'image-in-browser';

function imageToCanvas(image, canvas) {
  const ctx = canvas.getContext('2d');
  canvas.width = image.width;
  canvas.height = image.height;
  const uint8 = image.format === Format.uint8
    ? image : image.convert({ format: Format.uint8 });
  const pixels = uint8.getBytes();
  const imgData = new ImageData(
    new Uint8ClampedArray(pixels.buffer, pixels.byteOffset, pixels.byteLength),
    uint8.width, uint8.height
  );
  ctx.putImageData(imgData, 0, 0);
}
```

---

## 4. Create a Thumbnail

```typescript
import {
  decodeJpg, Transform, encodeJpg, Interpolation
} from 'image-in-browser';

function createThumbnail(bytes, size) {
  const img = decodeJpg({ data: bytes });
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
  Filter.adjustColor({ image, contrast: 1.1, brightness: 0.05, saturation: 1.2 });
  Filter.vignette({
    image, start: 0.5, end: 0.9, amount: 0.4,
    color: new ColorRgba8(0, 0, 0, 255)
  });
}
```

---

## 6. Watermark with Compositing

```typescript
import { Draw, Point, BlendMode } from 'image-in-browser';

function addWatermark(background, watermark) {
  const x = background.width - watermark.width - 10;
  const y = background.height - watermark.height - 10;
  Draw.compositeImage({
    image: background,
    composite: watermark,
    pos: new Point(x, y),
    blend: BlendMode.alpha,
  });
}
```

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

---

## 8. Process Animated GIF

```typescript
import { decodeGif, encodeGif, Filter } from 'image-in-browser';

function processGif(gifBytes) {
  const image = decodeGif({ data: gifBytes });
  for (const frame of image.frames) {
    Filter.grayscale({ image: frame });
  }
  return encodeGif({ image, repeat: 0, samplingFactor: 10 });
}
```

---

## 9. Create Spritesheet

```typescript
import { MemoryImage, Rectangle, Draw, ColorRgba8 } from 'image-in-browser';

function createSpritesheet(images, cols) {
  const tileW = Math.max(...images.map(i => i.width));
  const tileH = Math.max(...images.map(i => i.height));
  const rows = Math.ceil(images.length / cols);
  const sheet = new MemoryImage({ width: cols * tileW, height: rows * tileH });

  images.forEach((img, i) => {
    const col = i % cols;
    const row = Math.floor(i / cols);
    Draw.compositeImage({
      image: sheet,
      composite: img,
      pos: new Point(col * tileW, row * tileH),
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
  Filter.sobel({ image, amount: 1.5 });
  return encodePng({ image });
}
```

---

## 11. Pixelate for Privacy

```typescript
import { Filter, PixelateMode } from 'image-in-browser';

function censorRegion(image, x, y, w, h, blockSize) {
  const region = image.getRange(x, y, w, h);
  Filter.pixelate({ image: region, size: blockSize, mode: PixelateMode.average });
}
```

---

## 12. Drop Shadow on Transparent Image

```typescript
import { Filter, ColorRgba8 } from 'image-in-browser';

function addShadow(image) {
  Filter.dropShadow({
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

```typescript
import { Filter, DitherKernel } from 'image-in-browser';

function prepareForGif(image) {
  Filter.ditherImage({ image, kernel: DitherKernel.floydSteinberg });
}
```

---

## 14. HDR to LDR Tone Mapping

```typescript
import { Filter } from 'image-in-browser';

// Convert float32/float64 HDR image to viewable LDR
Filter.reinhardToneMap({ image });
```

---

## 15. Read EXIF Camera Info

```typescript
import { decodeJpgExif, ExifImageTags } from 'image-in-browser';

function readCameraInfo(jpgBytes) {
  const exif = decodeJpgExif({ data: jpgBytes });
  if (!exif) return null;

  const getTagValue = (tagId) => {
    const val = exif.imageIfd.get(tagId);
    return val ? val.toInt() : null;
  };

  return {
    make: exif.imageIfd.get(0x010f)?.toString() ?? 'Unknown',
    model: exif.imageIfd.get(0x0110)?.toString() ?? 'Unknown',
    iso: getTagValue(0x8827),
    aperture: getTagValue(0x9202),
    shutterSpeed: getTagValue(0x9201),
  };
}
```

---

## 16. Trim Transparent Edges

```typescript
import { Transform, TrimSide } from 'image-in-browser';

function autoCrop(image) {
  Transform.trim({ image, sides: TrimSide.all });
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
import { Filter, Point } from 'image-in-browser';

function fisheye(image) {
  Filter.bulgeDistortion({
    image,
    center: new Point(image.width / 2, image.height / 2),
    radius: Math.min(image.width, image.height) / 2,
    scale: 0.5,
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
  Filter.adjustColor({ image, brightness: 0.1, saturation: 1.3 });
  Filter.gaussianBlur({ image, radius: 0.5 });
  image = Transform.copyResize({
    image, width: 1200, maintainAspect: true, interpolation: Interpolation.cubic,
  });
  const hdr = image.convert({ format: Format.float32 });
  return encodePng({ image: hdr, level: 9 });
}
```

---

[[Home]] | [[Getting Started|Getting-Started]] | [[Filters|Filters]] | [[Transform|Transform]]
