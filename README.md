<div align="center">
  <img src="./imgs/1.jpg" alt="MarchTri — Motorsport / Racing Division" width="100%">
</div>

<br>

### /// MARCHTRI

`MOTORSPORT` · `RACING DIVISION`

公开仓库以 **Fork** 与实验为主。这里只保留可核对的信息：项目来源、技术栈与源码位置。

---

## /// 精选项目

### LibreTV `FORK`

**免费在线视频聚合搜索与观看平台** · 前后端分离 Monorepo。

- **来源**：Fork 自 [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)。上游项目，非本人原创。
- **本账号副本**：[MarchTri/LibreTV](https://github.com/MarchTri/LibreTV) · `main` · 版本 `4.0.0` · 含本账号提交，见[提交记录](https://github.com/MarchTri/LibreTV/commits/main)
- **许可**：[AGPL-3.0-or-later](https://github.com/MarchTri/LibreTV/blob/main/LICENSE)

上游与本 Fork 的成果、版权归各自作者。本页不把该项目表述为个人独立作品，也不把其功能或技术栈写作个人经历。

### rea `FORK`

- **来源**：Fork 自 [morluto/rea](https://github.com/morluto/rea)，上游为 TypeScript 编写的逆向工程 Agent 工具。
- **本账号副本**：[MarchTri/rea](https://github.com/MarchTri/rea)

---

## /// 技术信息

> 下列技术属于 **LibreTV 项目本身**（依据其 `package.json` 与目录结构），不是对个人能力的声明。

- **语言 / 框架**：TypeScript · React 19 · Next.js 15（App Router）
- **接口层**：Hono（`@hono/node-server`），路由位于 `apps/api/src/routes`
- **样式 / 状态**：Tailwind CSS · framer-motion · Zustand · TanStack Query / Virtual
- **播放内核**：ArtPlayer 5 · hls.js · mpegts.js · mux.js
- **本地数据**：Dexie（IndexedDB）
- **工程**：npm workspaces Monorepo · Vitest · ESLint

---

## /// 项目入口

**LibreTV**

- 项目说明 → [README](https://github.com/MarchTri/LibreTV/blob/main/README.md)
- 设计规范 → [DESIGN.md](https://github.com/MarchTri/LibreTV/blob/main/DESIGN.md)
- 视觉稿索引 → [docs/function/README.md](https://github.com/MarchTri/LibreTV/blob/main/docs/function/README.md)
- 设计稿目录 → [docs/design](https://github.com/MarchTri/LibreTV/tree/main/docs/design)
- 前端源码 → [apps/web/src](https://github.com/MarchTri/LibreTV/tree/main/apps/web/src)
- 后端路由 → [apps/api/src/routes](https://github.com/MarchTri/LibreTV/tree/main/apps/api/src/routes)
- 共享包 → [packages/shared/src](https://github.com/MarchTri/LibreTV/tree/main/packages/shared/src)
- 与上游差异 → [compare](https://github.com/LibreSpark/LibreTV/compare/main...MarchTri:main)

**rea**

- 上游说明 → [morluto/rea](https://github.com/morluto/rea)
- 本账号副本 → [MarchTri/rea](https://github.com/MarchTri/rea)

**本页**

- GitHub → [github.com/MarchTri](https://github.com/MarchTri)

---

<div align="center">

`///` MARCHTRI · MOTORSPORT RACING DIVISION

<sub>项目均标注来源；Fork 的成果归上游与各自贡献者。</sub>

</div>
