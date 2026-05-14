# DC-SDK 技术清单（TECH.md）

> 项目：DC-SDK v5.0.0
> 生成日期：2026-05-14
> 来源：package.json、gulpfile.js、.babelrc、.eslintrc

## 核心运行时依赖

| 类别           | 技术          | 版本      | 用途                               |
| -------------- | ------------- | --------- | ---------------------------------- |
| 3D 引擎        | Cesium        | ^1.137.0  | 3D 地球渲染、WebGL 引擎、GIS 核心   |
| 空间索引       | supercluster  | ^8.0.1    | 大数据集的点聚合                    |

## 开发依赖

### 构建系统

| 类别           | 技术                     | 版本      | 用途                               |
| -------------- | ------------------------ | --------- | ---------------------------------- |
| 打包器         | esbuild                  | ^0.20.1   | 快速 JavaScript/CSS 打包           |
| 任务执行器     | gulp                     | ^4.0.2    | 构建管线编排                       |
| CSS 处理       | sass                     | ^1.62.1   | 主题 SCSS 编译                     |
| CSS 插件       | esbuild-sass-plugin      | ^3.1.0    | esbuild SCSS 集成                  |
| GLSL 插件      | esbuild-plugin-glsl      | ^1.2.1    | GLSL 着色器文件导入                |
| 图片插件       | esbuild-plugin-inline-image | ^0.0.9 | 内联图片导入                       |
| 全局变量插件   | esbuild-plugin-globals   | ^0.2.0    | 全局变量注入                       |
| 文件合并       | gulp-concat              | ^2.6.1    | 文件合并                           |
| 清理           | gulp-clean / rimraf      | ^0.4.0 / ^5.0.0 | 构建输出清理                |
| 文件系统       | fs-extra                 | ^11.1.1   | 增强的文件系统操作                  |

### 转译

| 类别           | 技术                                    | 版本      | 用途                       |
| -------------- | --------------------------------------- | --------- | -------------------------- |
| 转译器         | @babel/core                             | ^7.21.4   | JavaScript 转译            |
| 预设           | @babel/preset-env                       | ^7.21.5   | ES2019+ → 浏览器兼容       |
| 插件           | @babel/plugin-transform-runtime         | ^7.21.4   | 运行时辅助函数（async 等）  |
| 插件           | @babel/plugin-proposal-class-properties | ^7.18.6   | 类属性语法                 |
| ESLint 解析器  | @babel/eslint-parser                    | ^7.21.8   | Babel 的 ESLint 解析器     |

### 代码质量

| 类别           | 技术                     | 版本      | 用途                               |
| -------------- | ------------------------ | --------- | ---------------------------------- |
| 检查器         | eslint                   | ^8.40.0   | JavaScript 检查                    |
| 格式化器       | prettier                 | ^2.8.8    | 代码格式化                          |
| ESLint 插件    | eslint-plugin-prettier   | ^4.2.1    | Prettier 与 ESLint 集成            |
| ESLint 配置    | eslint-config-prettier   | ^8.8.0    | 禁用冲突的 ESLint 规则             |
| ESLint 插件    | eslint-plugin-import     | ^2.27.5   | 导入/导出验证                      |
| ESLint 插件    | eslint-plugin-node       | ^11.1.0   | Node.js 特定检查                   |
| ESLint 插件    | eslint-plugin-promise    | ^6.1.1    | Promise 最佳实践                   |

### 开发服务器与文档

| 类别           | 技术         | 版本      | 用途                               |
| -------------- | ------------ | --------- | ---------------------------------- |
| 开发服务器     | express      | ^4.18.2   | 示例静态文件服务器                  |
| 端口查找       | portfinder   | ^1.0.32   | 自动查找可用端口                    |
| 文档框架       | vitepress    | ^1.6.4    | 文档站点生成器                      |

### 构建工具

| 类别           | 技术         | 版本      | 用途                               |
| -------------- | ------------ | --------- | ---------------------------------- |
| 终端输出       | chalk        | ^5.2.0    | 彩色终端输出                        |
| Shell 命令     | shelljs      | ^0.8.5    | 可移植 Unix Shell 命令             |
| Source Map     | vinyl-sourcemaps-apply | ^0.2.1 | Source Map 应用                   |

## 浏览器目标

```
> 1%
last 2 versions
ie >= 10
```

以 ES2019 为目标，具有广泛的浏览器兼容性（包括 Internet Explorer 10+）。

## 构建架构

```
src/index.js ──► src/DC.js (生成) ──► esbuild ──► dist/
                                                      ├── dc.min.js   (IIFE, CDN)
                                                      ├── dc.min.css  (SCSS 包)
                                                      ├── index.js    (ESM)
                                                      └── resources/  (Cesium 静态资源)
```

**构建管线（gulpfile.js）：**
1. 从 `src/index.js` + `copyright/cmdOut.js` + 版本信息生成 `src/DC.js`
2. esbuild 使用外部依赖（`cesium`）打包 `src/DC.js`
3. 插件：inline-image、GLSL 着色器、SASS、全局变量
4. 输出：ESM（`dist/index.js`）、IIFE（`dist/dc.min.js`）、CSS（`dist/dc.min.css`）

**关键构建配置：**
- `target: es2019` — 现代 JavaScript 目标
- `external: ['cesium']` — Cesium 作为外部依赖（单独加载）
- `bundle: true` — 所有内部模块打包在一起
- 源文件：`src/DC.js`（自动生成入口）

## 包分发

| 字段           | 值                             |
| -------------- | ------------------------------ |
| 名称           | @dvgis/dc-sdk                  |
| 版本           | 5.0.0                          |
| 许可证         | MIT                            |
| 类型           | module (ESM)                   |
| 主入口         | dist/index.js                  |
| 文件           | dist/                          |
| 关键词         | 3D, webGL, map, globe, cesium, heatmap, turf |

## 模块系统

- **源码**：ES Modules（`import`/`export`）
- **输出格式**：ESM（NPM）+ IIFE（CDN）
- **外部依赖**：`cesium` 标记为外部依赖；消费者必须提供 Cesium 运行时
- **CSS**：SCSS 源码编译为 `dc.min.css`

## 编码规范（来自 .eslintrc）

- 解析器：`@babel/eslint-parser`，配置 `sourceType: "module"`
- 扩展：`eslint:recommended` + `plugin:prettier/recommended`
- 环境：ES6、Node.js、浏览器
- 全局外部变量：`Cesium`、`DC`、`echarts`、`mapv`
- 宽松规则：no-unused-vars 关闭、camelcase 关闭、缩进由 prettier 处理

## 关键技术决策

1. **Cesium 作为基础**：Cesium 提供 3D 渲染引擎、地球、相机、影像图层、地形和 Entity 系统。DC-SDK 封装并扩展这些功能。
2. **esbuild 追求速度**：替代 Webpack/Rollup，显著加快构建速度（基于 Go 的打包器）。
3. **Gulp 编排**：Gulp 协调多步骤构建过程（生成入口 → 打包 → 复制资源）。
4. **SCSS 主题化**：所有控件/UI 样式使用 SCSS，编译为单一 `dc.min.css`。
5. **GLSL 着色器支持**：自定义材质使用 GLSL 着色器，通过 esbuild 插件导入。
6. **supercluster**：客户端点聚合，用于大型矢量数据集。
7. **Cesium 外部依赖**：Cesium 不参与打包；用户必须单独提供（CDN 或 NPM peer 依赖）。
