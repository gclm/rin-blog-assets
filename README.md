# rin-blog-assets

`https://rin-blog.gclm.workers.dev` 使用的静态资源：文章封面、文章内图片、站点图标。图片本体存在本仓库，线上通过 jsDelivr 引用。

## 目录

- `covers/<文章ID>.jpg` — 文章封面，1200×750（16:10），来源 picsum.photos（Unsplash 授权图片），按文章 ID 取种子、已去重。
- `images/<语雀文档ID>-<序号>.<扩展名>` — 文章内图片，文件名沿用本地知识库存档。
- `site/` — 站点图标等。

## 引用地址

```
https://cdn.jsdelivr.net/gh/gclm/rin-blog-assets@main/<路径>
```

jsDelivr 缓存约 12 小时；国内访问不稳时可换 `https://fastly.jsdelivr.net/gh/gclm/rin-blog-assets@main/<路径>` 或 GitHub 原始地址 `https://raw.githubusercontent.com/gclm/rin-blog-assets/main/<路径>`。

## 新增图片

把文件放进对应目录后提交到 `main`，然后在文章里使用上面的地址格式。批量迁移用 `~/Documents/darkTime/_meta/tools/build-assets.mjs`。
