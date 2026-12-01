# 网点里的城市

以复古套色网点观察建筑、泳池与街道形状。

[简体中文](README.zh-CN.md)

![Collection preview](./incoming/%E5%A4%A9%E5%8F%B0%E6%A5%BC%E6%A2%AF.png)

This repository contains 10 artworks. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. Artwork is not licensed for reuse. Please get permission from the rights holder before redistribution.
