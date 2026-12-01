# 网点里的城市

以复古套色网点观察建筑、泳池与街道形状。

[English](README.md) · 中文

![网点里的城市作品预览](./incoming/%E5%A4%A9%E5%8F%B0%E6%A5%BC%E6%A2%AF.png)

## 内容

共 10 张作品。页面支持响应式图库、筛选、分批加载、灯箱浏览、键盘/触控切换和按需下载。原图保存在 `incoming/`；执行构建后由 Sharp 生成 AVIF、WebP、JPEG 缩略图与详情图。

## 本地预览

```bash
pnpm install
pnpm run build
pnpm run preview
```

更新作品后调整 `content/images.yml`，再运行 `pnpm run ingest` 和 `pnpm run validate`。`public/media/` 与 `src/data/` 是自动生成目录，不要手工编辑。

## GitHub

源码仓库：[holynova/halftone-city-gallery](https://github.com/holynova/halftone-city-gallery)。本仓库只存源码与原图，不配置自动托管或作品集收录。

图库程序源自 [Image Gallery Template](https://github.com/holynova/image-gallery-template)，其 MIT 许可仅适用于复用的程序代码。图片作品不附带开源复用许可；引用或再发布请先取得权利人许可。
