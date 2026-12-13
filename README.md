<div align="center">
  <img src="./imgs/1.jpg" alt="MarchTri — Motorsport / Racing Division" width="100%">
</div>

<br>

### /// MARCHTRI
<sub>MOTORSPORT · RACING DIVISION</sub>

公开仓库索引。以下按仓库现状整理：来源、技术栈与入口。

---

## /// 01 · 精选项目

### LibreTV `FORK`

**免费在线视频聚合搜索与观看平台** · 前后端分离 Monorepo

- **来源**：Fork 自 [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)，上游项目，非本人原创。
- **副本**：[MarchTri/LibreTV](https://github.com/MarchTri/LibreTV) · `main` · 含本账号提交，见[提交记录](https://github.com/MarchTri/LibreTV/commits/main)。
- **许可**：[AGPL-3.0-or-later](https://github.com/MarchTri/LibreTV/blob/main/LICENSE)。

> 上游与本 Fork 的成果、版权归各自作者；本页不把该项目的功能或技术栈写作个人经历。

**其他 Fork**：[rea](https://github.com/MarchTri/rea) — 面向逆向工程的 Agent 工具（TypeScript），Fork 自 [morluto/rea](https://github.com/morluto/rea)。

---

## /// 02 · 技术信息

> 下列技术属于 **LibreTV 项目本身**，依据其 `package.json` 与目录结构整理，不代表个人能力。

- **前端**：Next.js 15（App Router）· React 19 · TypeScript · Tailwind CSS · framer-motion
- **接口**：Hono（`@hono/node-server`），路由位于 `apps/api/src/routes`
- **状态 / 数据**：Zustand · TanStack Query · Dexie（IndexedDB）
- **播放**：ArtPlayer 5 · hls.js · mpegts.js
- **工程**：npm workspaces Monorepo · Vitest · ESLint

---

## /// 03 · 项目入口

**LibreTV**

- 项目说明 → [README](https://github.com/MarchTri/LibreTV/blob/main/README.md)
- 设计规范 → [DESIGN.md](https://github.com/MarchTri/LibreTV/blob/main/DESIGN.md)
- 视觉稿索引 → [docs/function/README.md](https://github.com/MarchTri/LibreTV/blob/main/docs/function/README.md)
- 设计稿目录 → [docs/design](https://github.com/MarchTri/LibreTV/tree/main/docs/design)
- 前端源码 → [apps/web/src](https://github.com/MarchTri/LibreTV/tree/main/apps/web/src)
- 后端路由 → [apps/api/src/routes](https://github.com/MarchTri/LibreTV/tree/main/apps/api/src/routes)
- 共享包 → [packages/shared/src](https://github.com/MarchTri/LibreTV/tree/main/packages/shared/src)

**其他**

- rea → [MarchTri/rea](https://github.com/MarchTri/rea) · [morluto/rea](https://github.com/morluto/rea)
- 本页 → [github.com/MarchTri](https://github.com/MarchTri)

---

<div align="center">

`///` MARCHTRI · MOTORSPORT RACING DIVISION

<sub>项目均标注来源；Fork 的成果归上游与各自贡献者。</sub>

</div>
