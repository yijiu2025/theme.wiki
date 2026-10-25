# 路线图（Roadmap）

换主题的诉求按「改动多大」分三档， skinsuite 的能力沿这三层演进。

## 三层模型

| 档 | 诉求 | 状态 | 靠什么 |
| --- | --- | --- | --- |
| **L1** | 换几个色值 / 圆角（不改结构） | ✅ 已支持 | 后端下发 token 覆写（`VITE_THEME_ENDPOINT` + `tokens` 字段，逐条过白名单） |
| **L2** | 在**已登记**的配色之间切换 | ✅ 已支持 | 后端下发 `theme` id（只能是构建期扫出来的配色）；或父 iframe URL 参数 / `THEME_CHANGE` postMessage |
| **L3** | 换一整套设计（新配色 + 新结构 + 新版式），**不发前端版** | 🗺️ 设计中 | 部署方把新主题包作为独立产物发 CDN，前端运行时拉 manifest 热更注册表（优先级高于内置注册表） |

## 已定方向

- **L3 主题包热更**：独立 env（规划为 `VITE_THEME_MANIFEST_URL`）+ 热更注册表层；设计草案见 CoreFlow 仓 `oauth21/docs/theme-hot-update.md`。核心约束：版式组件是构建产物，热更的是「注册表 + 配色数据」，不运行时执行远程代码。
- **作用域 / 部件层继续深化**：P1a（钉死配色 `<ThemeProvider>`）与 P1b（部件 `<ThemePart>`）已落地，后续按宿主实际需求补部件生态。
- **纯 JS 宿主体验**：定义文件已支持 `index.js`；后续考虑补 JS 模板仓。

## 版本节奏

0.x 阶段次要版本允许重命名导出（显式具名导出，改名即 semver-minor）——升级前必读 [CHANGELOG](https://github.com/yijiu2025/theme/blob/main/CHANGELOG.md)，版本政策详见 [[Versioning]]。

## 提案流程

想推动某个方向？开 [Discussion · 想法](https://github.com/yijiu2025/theme/discussions/categories/想法)——讨论清形态与边界（尤其「不碰 DOM / 构建器 / 路由」这条内核红线是否守得住），达成共识后转 issue 排期。见 [[Community]]。
