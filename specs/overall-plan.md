# DC-SDK 整体技术方案（overall-plan.md）

> 项目：DC-SDK v5.0.0
> 状态：已实现（按现状）
> 生成日期：2026-05-14
> 对应规格：[overall-spec.md](./overall-spec.md)

## 1. 技术上下文

### 1.1 运行时环境

- **平台**：浏览器（需要 WebGL）
- **JavaScript 目标**：ES2019（通过 Babel 转译）
- **浏览器目标**：全球使用率 >1%，最近 2 个版本，IE 10+
- **模块系统**：ES Modules（源码和分发版本）
- **渲染器**：Cesium WebGL 引擎（CesiumWidget）

### 1.2 关键依赖

| 依赖            | 版本      | 角色                             |
| --------------- | --------- | -------------------------------- |
| Cesium          | ^1.137.0  | 3D 地球引擎、WebGL 渲染器、GIS 核心 |
| supercluster    | ^8.0.1    | 客户端点聚合                      |
| esbuild         | ^0.20.1   | 构建打包器（基于 Go，速度快）      |
| Gulp            | ^4.0.2    | 构建管线编排器                    |
| Sass            | ^1.62.1   | SCSS → CSS 编译                   |
| Babel           | ^7.21.4   | JavaScript 转译                   |
| ESLint/Prettier | ^8.40.0 / ^2.8.8 | 代码质量强制检查           |

### 1.3 构建配置

- **打包器**：esbuild 配合插件（内联图片、GLSL、SASS、全局变量）
- **外部依赖**：`cesium`（不参与打包——peer 依赖）
- **输出格式**：ESM（`dist/index.js`）、IIFE（`dist/dc.min.js`）、CSS（`dist/dc.min.css`）
- **入口生成**：`src/DC.js` 由 `src/index.js` + `copyright/cmdOut.js` + 版本占位符自动生成
- **资源复制**：Cesium Assets/Workers/ThirdParty → `dist/resources/`

---

## 2. 宪法合规性检查

| 原则                                | 状态 | 证据                                               |
| ----------------------------------- | ---- | -------------------------------------------------- |
| 委托优于继承                        | ✅   | Viewer._delegate 模式；所有覆盖物都使用委托         |
| 集中化模块导出                      | ✅   | `src/modules/index.js` 重新导出所有公开 API         |
| UI 组件的工厂模式                   | ✅   | `createWidgets()`、`createTools()` 工厂调用         |
| 全局参数系统                        | ✅   | `global-api/parameter.js` 中的 `setParam`/`getParam` |
| 外部库注册                          | ✅   | `global-api/lib-utils.js` 中的 `registerLib`/`getLib`|
| ES Module 架构                      | ✅   | package.json 中的 `"type": "module"`               |
| 构建时配置注入                      | ✅   | gulpfile.js 模板替换                               |
| Cesium 作为外部 Peer 依赖           | ✅   | esbuild `external: ['cesium']`                     |
| 基于 SCSS 的主题化                  | ✅   | `src/themes/` 中的 13 个 SCSS 文件                  |
| GLSL 着色器分离                     | ✅   | `.glsl` 文件 + `esbuild-plugin-glsl`                |

**结果**：全部 10 条原则完全合规，无违规项。

---

## 3. 实现策略概览

### 3.1 架构模式：基于委托的门面模式

核心架构决策是**委托模式**：DC-SDK 类封装 Cesium 对象而非扩展它们。这提供了：

- **松耦合**：DC-SDK 与 Cesium API 变更隔离
- **拦截能力**：DC-SDK 可在 Cesium 操作前后添加行为
- **清晰的 API**：DC-SDK 暴露简化、面向领域的 API

### 3.2 模块组织

模块按功能领域组织，每个模块都有各自的 `index.js` 导出中心：

```
src/modules/
  ├── viewer/      — 核心 Viewer（CesiumWidget 封装）
  ├── event/       — 事件系统（mouse、viewer、scene、layer）
  ├── layer/       — 图层类型和管理
  ├── overlay/     — 覆盖物系统（vector、primitive、model、dynamic、plot）
  ├── material/    — 自定义 GLSL 材质
  ├── animation/   — 相机动画
  ├── effect/      — 后处理效果
  ├── weather/     — 天气模拟
  ├── widget/      — UI 组件
  ├── tools/       — 交互工具
  ├── measure/     — 测量工具
  ├── geo-tools/   — GIS 分析
  ├── plot/        — 军事标绘
  ├── roaming/     — 自动漫游
  ├── history-track/ — 轨迹回放
  ├── imagery/     — 影像提供者
  ├── terrain/     — 地形提供者
  ├── transform/   — 坐标变换
  ├── parse/       — 数据格式解析
  ├── state/       — 应用状态
  ├── option/      — 配置选项
  ├── position/    — 相机位置管理
  ├── utils/       — 通用工具
  ├── math/        — 数学函数
  ├── exts/        — 扩展
  ├── chart/       — 图表集成
  ├── heat-map/    — 热力图
  ├── wind/        — 风场
  ├── third-part/  — 第三方集成
  ├── icons/       — 图标资源
  └── images/      — 图片资源
```

### 3.3 初始化流程

```
new DC.Viewer(containerId, options)
  │
  ├── 1. 验证容器
  ├── 2. 设置 Cesium 基础 URL（从全局参数获取）
  ├── 3. 创建 CesiumWidget delegate
  ├── 4. 注册事件处理器（MouseEvent、ViewerEvent、SceneEvent）
  ├── 5. 初始化选项（ViewerOption、CameraOption）
  ├── 6. 创建控件容器（DOM）
  ├── 7. 创建图层容器（DOM）
  ├── 8. 初始化底图选择器
  ├── 9. 创建并注册默认控件（通过 createWidgets 工厂函数）
  └── 10. 创建并注册默认工具（通过 createTools 工厂函数）
```

---

## 4. 横切关注点

### 4.1 错误处理策略

- **Viewer 构造函数**：对无效容器抛出 `Error`；尽早失败以阻止进入无效状态。
- **坐标变换**：对超出范围的坐标返回 `null` 或回退值。
- **图层操作**：对不存在的图层静默处理（不执行操作，而非抛出异常）。
- **数据解析**：返回解析后的 Entity 或 DataSource；错误传播给调用方。

### 4.2 日志

- 通过构建注入的 `__cmdOut()` 函数输出控制台横幅信息。
- 包含：版本、构建时间戳、Cesium 版本、作者、主页、仓库。

### 4.3 配置管理

```
全局参数 (setParam/getParam)：
  - baseUrl：Cesium 静态资源基础 URL
  - 其他跨模块配置值

Viewer 级选项 (ViewerOption/CameraOption)：
  - 版权显示
  - 底图可见性
  - 动画默认值
  - 相机约束

构建时配置：
  - 版本、作者、时间戳 → 注入到 cmdOut
```

### 4.4 性能考虑

- **Cesium LOD**：将细节层次（LOD）委托给 Cesium 内置系统。
- **点聚合**：使用 `supercluster` 对大型点数据集进行高效空间索引。
- **着色器编译**：GLSL 着色器在构建时通过 esbuild 插件编译，而非运行时。
- **构建优化**：esbuild 产出压缩输出；Cesium 标记为外部依赖以避免重复。

### 4.5 安全性

- **无服务端组件**：所有代码仅在客户端（浏览器）中运行。
- **无数据存储**：无持久化存储、无 cookie、无 localStorage 使用。
- **WebGL 沙箱**：渲染受限于浏览器 WebGL 沙箱。

---

## 5. 测试方法

### 5.1 可测试单元

- **坐标变换函数**：具有可预测输入/输出的纯函数。
- **数据解析函数**：明确格式 → Entity 映射关系。
- **事件系统**：事件注册、分派和处理器调用。
- **材质属性**：uniform 值管理。

### 5.2 测试挑战

- **WebGL 渲染**：需要浏览器/无头 WebGL 环境。
- **Cesium 依赖**：测试需要 Cesium 运行时可用。
- **可视化控件**：UI 正确性需要人工验证。
- **相机动画**：需要基于帧的测试。

### 5.3 建议的测试类别

1. 单元测试：坐标变换、解析、工具、数学
2. 集成测试：Viewer 初始化、图层添加/移除、覆盖物创建
3. 可视化回归：控件渲染、材质外观
4. 构建验证：输出格式正确性、资源复制

---

## 6. 部署策略

### 6.1 NPM 分发

```
npm install @dvgis/dc-sdk
```
- 入口：`dist/index.js`（ESM）
- CSS：`dist/dc.min.css`
- 消费者通过 copy-webpack-plugin 或类似工具复制 Cesium 资源。

### 6.2 CDN 分发

```html
<script src="dc.min.js"></script>
<link href="dc.min.css" rel="stylesheet" />
```
- IIFE 包暴露 `DC` 全局变量。
- Cesium 必须在 DC-SDK 之前单独加载。

### 6.3 资源需求

- Cesium 静态资源（Assets、Workers、ThirdParty）必须在配置的 `baseUrl` 处可访问。
- 默认路径：`./libs/dc-sdk/resources/`
- 覆盖：`DC.config.baseUrl = '/custom/path/'`

---

## 7. 开发工作流

```
yarn run dev          # 开发构建（监听模式）
yarn run build        # 生产构建
yarn run server       # 启动示例服务器
yarn run lint         # ESLint 修复
yarn run docs:dev     # VitePress 文档开发服务器
yarn run docs:build   # 构建文档站点
```
