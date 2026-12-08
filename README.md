# TongCraft 投影素材库（根站）

本仓库把 TongCraft 投影素材库发布到 **https://tongcraft.github.io/**。

前端源文件维护在 [`TongCraft/tongcraft-schematics`](https://github.com/TongCraft/tongcraft-schematics) 的 `web/` 目录；本仓库只保存根路径部署所需的静态外壳和 GitHub Actions workflow。

- 静态页面：GitHub Pages
- API、WASM、预览图：Cloudflare Worker `https://tongcraft-schematics.3159415804.workers.dev`
- API 地址可在仓库变量 `TONGCRAFT_API_BASE` 中覆盖；未设置时使用上面的 Worker。

此前的 TongCraft 社区官网内容已从本仓库移除。
