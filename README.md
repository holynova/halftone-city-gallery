# 网点里的城市

以复古套色网点观察建筑、泳池与街道形状。

[简体中文](README.zh-CN.md) · English

[Live gallery](https://halftone-city-gallery.xiaosang.cc/) · [Source repository](https://github.com/holynova/halftone-city-gallery)

![网点里的城市 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 网点里的城市](./assets/qr.png)

## What's inside

This collection contains 10 artworks. Ten city studies of buildings, pools, and street forms in vintage color halftone. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. Original images are stored in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
