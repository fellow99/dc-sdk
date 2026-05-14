# DC-SDK 项目结构

> 生成日期：2026-05-14
> 项目：DC-SDK v5.0.0
> 仓库：https://github.com/dvgis/dc-sdk

## 目录树

```
dc-sdk/
├── .babelrc                     # Babel 转译配置（ES2019+, IE10+）
├── .browserslistrc              # 转译的浏览器目标
├── .editorconfig                # 编辑器格式化规则
├── .eslintignore                # ESLint 忽略模式
├── .eslintrc                    # ESLint 配置（eslint:recommended + prettier）
├── .gitignore
├── .markdownlint.json           # Markdown 检查规则
├── .npmrc                       # NPM 配置
├── .prettierrc                  # Prettier 格式化规则
├── CHANGES_en.md                # 更新日志（英文）
├── CHANGES_zh.md                # 更新日志（中文）
├── LICENSE.MD                   # Apache 2.0 许可证
├── README.md                    # 项目 README（英文）
├── README_zh.md                 # 项目 README（中文）
├── gulpfile.js                  # 构建系统（Gulp + esbuild）
├── package.json                 # 包清单（v5.0.0）
├── server.js                    # 开发服务器（Express）
│
├── docs/                        # VitePress 文档
│   ├── .vitepress/
│   │   ├── config.js            # VitePress 主配置
│   │   └── locales/
│   │       ├── en.config.js     # 英文区域配置
│   │       └── zh.config.js     # 中文区域配置
│   ├── en/
│   │   └── index.md             # 英文首页
│   ├── zh/
│   │   ├── index.md             # 中文首页
│   │   ├── guide/
│   │   │   ├── introduction.md  # 项目介绍
│   │   │   ├── get-start.md     # 快速入门指南
│   │   │   ├── run-env.md       # 运行时环境设置
│   │   │   ├── framework-chart.md # 框架架构图
│   │   │   ├── tec-ext.md       # 技术扩展指南
│   │   │   └── from-old-version.md # 迁移指南
│   │   ├── api/
│   │   │   ├── base.md          # 基础 API（Viewer、初始化）
│   │   │   ├── global.md        # 全局 API 函数
│   │   │   ├── layer.md         # 图层 API
│   │   │   ├── overlay-vector.md    # 矢量覆盖物 API
│   │   │   ├── overlay-primitive.md # Primitive 覆盖物 API
│   │   │   ├── overlay-plot.md      # 标绘覆盖物 API
│   │   │   ├── material.md      # 材质系统 API
│   │   │   ├── effect-animation.md  # 效果与动画 API
│   │   │   ├── effect-scene.md  # 场景效果 API
│   │   │   ├── tile.md          # 瓦片/地形/影像 API
│   │   │   ├── tools.md         # 工具 API（测量、地理工具、标绘）
│   │   │   └── origin.md        # 原始 Cesium API 参考
│   │   └── donation/
│   │       └── index.md         # 捐赠页面
│   └── public/
│       └── assets/
│           ├── doc.gif
│           ├── favicon.png
│           └── logo.svg
│
├── examples/                    # 按功能组织的 HTML 示例
│   ├── animation/               # 动画示例（9 个文件）
│   ├── chart/                   # 图表覆盖物示例
│   ├── effect/                  # 场景效果示例
│   ├── heatmap/                 # 热力图示例
│   ├── imagery/                 # 影像提供者示例
│   ├── layer/                   # 图层类型示例
│   ├── material/                # 材质系统示例
│   ├── measure/                 # 测量工具示例
│   ├── misc/                    # 杂项示例
│   ├── model/                   # 3D 模型示例
│   ├── overlay/                 # 所有覆盖物类型示例
│   ├── plot/                    # 军事标绘示例
│   ├── primitive/               # Primitive 覆盖物示例
│   ├── roaming/                 # 漫游/轨迹示例
│   ├── terrain/                 # 地形提供者示例
│   ├── vector/                  # 矢量覆盖物示例
│   ├── weather/                 # 天气效果示例
│   ├── widget/                  # 控件组件示例
│   └── wind/                    # 风场示例
│
├── specs/                       # 已有规格文档
│   └── SPECS_CHECKLIST.md       # 之前的检查清单（参考）
│
├── specs/                # 生成的按现状规格文档
│   ├── SPECS_CHECKLIST.md       # 本检查清单
│   ├── STRUCTURE.md             # 本文件
│   └── ...                      # （其他进行中的文档）
│
└── src/                         # 源代码
    ├── index.js                 # 主入口（config + 重新导出）
    ├── DC.js                    # 构建入口（由 gulp 生成）
    │
    ├── copyright/               # 构建时版权横幅
    │   └── cmdOut.js            # 控制台输出模板
    │
    ├── global-api/              # 全局 API 工具
    │   ├── index.js             # 重新导出
    │   ├── lib-utils.js         # 库注册（registerLib, getLib）
    │   └── parameter.js         # 参数管理（setParam, getParam）
    │
    ├── libs/                    # 外部库封装
    │   └── index.js             # Cesium 导入/统一导出
    │
    ├── themes/                  # SCSS 主题样式表（13 个文件）
    │   ├── index.scss           # 主题主入口
    │   ├── viewer.scss          # Viewer 容器样式
    │   ├── compass.scss         # 指南针控件样式
    │   ├── contextmenu.scss     # 右键菜单样式
    │   ├── distancelegend.scss  # 距离图例样式
    │   ├── hawkeyemap.scss      # 鹰眼图（概览）样式
    │   ├── loading-mask.scss    # 加载指示器样式
    │   ├── locationbar.scss     # 位置栏样式
    │   ├── map-switch.scss      # 2D/3D 切换样式
    │   ├── popup.scss           # 弹窗样式
    │   ├── slider.scss          # 时间轴滑块样式
    │   ├── tooltip.scss         # 提示框样式
    │   └── zoom-controller.scss # 缩放控制样式
    │
    └── modules/                 # 功能模块（31 个子目录）
        ├── index.js             # 中央模块导出
        ├── animation/           # 相机动画（飞行、环绕、旋转、轨迹）
        ├── chart/               # ECharts 集成图层
        ├── effect/              # 后处理效果（Bloom、亮度等）
        ├── event/               # 事件系统（鼠标、Viewer、场景、图层事件）
        ├── exts/                # 扩展（底图选择器等）
        ├── geo-tools/           # GIS 分析工具
        ├── heat-map/            # 热力图可视化图层
        ├── history-track/       # 历史轨迹回放
        ├── icons/               # 图标资源
        ├── imagery/             # 影像提供者、投影、切片方案
        ├── images/              # 图片资源
        ├── layer/               # 图层管理系统（17+ 种图层类型）
        ├── material/            # 自定义 GLSL 材质系统
        ├── math/                # 数学工具
        ├── measure/             # 距离/面积/高度测量工具
        ├── option/              # Viewer 和相机配置选项
        ├── overlay/             # 覆盖物系统（矢量、Primitive、模型等）
        ├── parse/               # 数据格式解析（GeoJSON、KML、CZML 等）
        ├── plot/                # 军事标绘（攻击箭头等）
        ├── position/            # 相机位置状态管理
        ├── roaming/             # 自动漫游控制器
        ├── state/               # 应用状态管理
        ├── terrain/             # 地形提供者
        ├── third-part/          # 第三方库集成
        ├── tools/               # 交互工具（绘制、编辑、拾取）
        ├── transform/           # 坐标变换工具
        ├── utils/               # 通用工具（DOM、颜色等）
        ├── viewer/              # 核心 Viewer 类（扩展 CesiumWidget）
        ├── weather/             # 天气效果（雨、雪、雾）
        ├── widget/              # UI 控件组件（10 种类型）
        └── wind/                # 风场可视化图层
```

## 模块复杂度摘要

| #   | 模块              | 子目录数 | 估算文件数 | 复杂度     |
| --- | ----------------- | -------- | ---------- | ---------- |
| 001 | core-viewer       | 7        | ~25        | ⭐⭐⭐⭐   |
| 002 | layer-system      | 1        | ~30        | ⭐⭐⭐⭐⭐ |
| 003 | overlay-vector    | 1        | ~25        | ⭐⭐⭐⭐   |
| 004 | overlay-primitive | 1        | ~18        | ⭐⭐⭐     |
| 005 | overlay-model     | 1        | ~5         | ⭐⭐       |
| 006 | overlay-dynamic   | 3        | ~8         | ⭐⭐       |
| 007 | overlay-plot      | 1        | ~5         | ⭐⭐       |
| 008 | imagery-terrain   | 2        | ~15        | ⭐⭐⭐     |
| 009 | material-system   | 1        | ~20        | ⭐⭐⭐⭐   |
| 010 | animation-effect  | 3        | ~20        | ⭐⭐⭐     |
| 011 | interaction-tools | 3        | ~15        | ⭐⭐⭐     |
| 012 | roaming-track     | 2        | ~10        | ⭐⭐       |
| 013 | widget-ui         | 1        | ~12        | ⭐⭐⭐     |
| 014 | utils-infra       | 10       | ~30        | ⭐⭐⭐     |

## 构建输出

```
dist/
├── dc.min.js         # 压缩 IIFE 包（CDN 使用）
├── dc.min.css        # 压缩 CSS 包
├── index.js          # ESM 模块入口（NPM 使用）
└── resources/        # Cesium 静态资源（Assets、Workers、ThirdParty）
```

## 关键配置文件

| 文件                            | 用途                                       |
| ------------------------------- | ------------------------------------------ |
| `package.json`                  | 包清单、脚本、依赖                          |
| `gulpfile.js`                   | 构建管线（esbuild + Gulp 编排器）           |
| `.babelrc`                      | Babel 目标：ES2019、浏览器 >1%、IE10+      |
| `.eslintrc`                     | ESLint：recommended + prettier             |
| `.prettierrc`                   | 代码格式化规则                              |
| `.editorconfig`                 | 编辑器一致性设置                            |
| `.browserslistrc`               | 浏览器兼容性目标                            |
| `docs/.vitepress/config.js`     | VitePress 文档配置                          |
