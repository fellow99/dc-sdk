# DC-SDK 项目宪法（constitution.md）

> 项目：DC-SDK v5.0.0
> 批准日期：2026-05-14（基于代码库分析推导）
> 最后修订：2026-05-14
> 版本：1.0.0

## 序言

本文档记录了 DC-SDK 代码库中遵循的隐含治理原则和编码约定。这些原则**提取自实际代码模式**，而非预先规定——它们描述了代码库已有的实践。

---

## 原则 1：委托优于继承

**代码库通过委托而非继承来封装 Cesium 类。**

- `Viewer` 类将 Cesium 的 `CesiumWidget` 封装为 `this._delegate`，通过 getter 暴露属性。
- Overlay 类封装 Cesium Entity/Primitive 对象，而非扩展它们。
- Layer 类委托给 Cesium 的图层 primitive。

**理由**：避免与 Cesium 的类层级结构紧密耦合，允许在不使用子类化的情况下拦截和扩展行为，将 DC-SDK 与 Cesium API 变更隔离开来。

**证据**：`src/modules/viewer/Viewer.js` — `this._delegate = new Cesium.CesiumWidget(...)`；所有属性通过 getter 暴露。

---

## 原则 2：集中化模块导出

**所有公开 API 通过每个模块的单一 `index.js` 和一个根 `src/modules/index.js` 统一重新导出。**

- 每个模块目录都有各自的 `index.js`，仅导出公开 API。
- `src/modules/index.js` 从所有子模块的 `index.js` 导入并重新导出。
- `src/index.js` 是根入口，进一步重新导出 `config` 和所有模块。

**理由**：为"什么是公开的"提供单一事实来源，简化消费者的导入（`import { Viewer } from '@dvgis/dc-sdk'`），使 API 变更可审计。

**证据**：`src/modules/index.js` — 每个模块的显式 `export` 语句；`src/index.js` — `export * from './modules'`。

---

## 原则 3：UI 组件的工厂模式

**控件和工具通过工厂函数而非直接构造函数来实例化。**

- `createWidgets()` 返回 Viewer 通过 `_use()` 注册的所有默认控件实例。
- `createTools()` 类似地返回所有默认工具实例。
- 此模式将组件创建与 Viewer 生命周期解耦。

**证据**：`src/modules/viewer/Viewer.js` 第 97-108 行：`let widgets = createWidgets()` → `this._use(widgets[key])`。

---

## 原则 4：全局参数系统

**跨模块配置使用 `setParam`/`getParam`，而非共享可变状态或单例。**

- `setParam(key, value)` 全局存储参数。
- `getParam(key)` 从任意模块中检索它。
- 用于 `baseUrl`（Cesium 静态资源路径）及其他配置。

**证据**：`src/global-api/parameter.js`；`src/index.js` — `setParam('baseUrl', DEF_BASE_URL)`；`src/modules/viewer/Viewer.js` — `const baseUrl = getParam('baseUrl')`。

---

## 原则 5：外部库注册

**第三方库在运行时注册，而非硬编码为依赖。**

- `registerLib(name, lib)` 使外部库对 DC-SDK 模块可用。
- `getLib(name)` 检索已注册的库。
- 用于可选集成（ECharts、Turf.js、mapv）。

**证据**：`src/global-api/lib-utils.js` — `registerLib`/`getLib` 函数。

---

## 原则 6：ES Module 架构

**整个代码库使用 ES Modules（`import`/`export`）——无 CommonJS。**

- `package.json` 声明 `"type": "module"`。
- 所有源文件使用 `import`/`export` 语法。
- 构建输出包含 ESM（`dist/index.js`）作为主要分发格式。

**证据**：`package.json` 第 18 行：`"type": "module"`；所有源文件使用 ESM 语法。

---

## 原则 7：构建时配置注入

**版本、作者和时间戳信息在构建时注入，而非硬编码。**

- Gulp 构建通过组合 `src/index.js` 与 `copyright/cmdOut.js` 生成 `src/DC.js`。
- 占位符（`{{__VERSION__}}`、`{{__TIME__}}`、`{{__AUTHOR__}}` 等）在构建时被替换。
- `__cmdOut` 函数输出包含构建信息的控制台横幅。

**证据**：`gulpfile.js` 第 77-106 行 — 构建管线中的模板替换。

---

## 原则 8：Cesium 作为外部 Peer 依赖

**Cesium 被视为外部依赖，不参与打包。**

- `esbuild` 外部配置：`external: ['cesium']`。
- 消费者必须提供 Cesium 运行时（通过 CDN 或 NPM 配合 copy-webpack-plugin）。
- Cesium 静态资源的基础 URL 可通过 `config.baseUrl` 配置。

**证据**：`gulpfile.js` 第 43 行：`external: ['cesium']`；`src/index.js` — `config.baseUrl`。

---

## 原则 9：基于 SCSS 的主题化

**所有控件和 UI 样式定义在 `src/themes/` 下的 SCSS 模块中。**

- 13 个 SCSS 文件，每个控件/UI 组件一个文件。
- 构建时编译为单一 `dc.min.css`。
- 无内联样式或 CSS-in-JS。

**证据**：`src/themes/` 目录包含 `.scss` 文件；`gulpfile.js` — `entryPoints: ['src/themes/index.scss']`。

---

## 原则 10：GLSL 着色器分离

**自定义材质着色器定义在独立的 `.glsl` 文件中，不内嵌于 JavaScript。**

- GLSL 文件在构建时通过 `esbuild-plugin-glsl` 导入。
- 每种材质都有各自的 `.glsl` 源文件。
- Properties 类管理传递给着色器的 uniform 值。

**证据**：`gulpfile.js` 第 16 行：`import { glsl } from 'esbuild-plugin-glsl'`；材质目录包含 `.glsl` 文件。

---

## 治理

### 修订流程

1. 对本宪法的变更必须基于代码库中可观察到的模式。
2. 提议的修订必须引用具体的文件路径和行号作为证据。
3. 版本递增遵循语义化版本控制（MAJOR 用于原则删除/重定义，MINOR 用于新增原则，PATCH 用于澄清说明）。

### 合规性审查

- 架构决策应引用适用的原则。
- 代码审查应验证是否遵循这些模式。
- 新模块必须遵循既定的模块结构（index.js 导出中心、委托模式）。

### 与代码库的关系

本宪法是**描述性**的（记录现状），而非**规定性**的（指示应如何）。如果代码库演进为使用不同的模式，本文档应更新以反映实际情况。
