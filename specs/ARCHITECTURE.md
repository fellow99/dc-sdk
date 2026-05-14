# DC-SDK 架构设计（ARCHITECTURE.md）

> 项目：DC-SDK v5.0.0
> 生成日期：2026-05-14
> 基础：基于 /src/ 源代码分析

## 系统概览

DC-SDK 是一个**WebGIS 应用框架**，基于 Cesium 进行二次开发构建。它提供统一的 2D/3D GIS 可视化平台，具有图层管理、覆盖物渲染、材质系统、动画、天气效果和 UI 控件等扩展能力。

## 架构分层

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层 (Application Layer)                 │
│  (使用 DC.* API 的用户应用程序代码)                            │
├─────────────────────────────────────────────────────────────┤
│                     控件层 (Widget Layer, 013)                │
│  指南针、弹窗、提示框、右键菜单、鹰眼图、                         │
│  距离图例、位置栏、缩放控制器、滑块、                             │
│  加载遮罩、地图切换                                            │
├─────────────────────────────────────────────────────────────┤
│                   交互层 (Interaction Layer, 011)             │
│  标绘（军事）、测量（距离/面积/高度）、                            │
│  地理工具（GIS 分析）                                          │
├───────────────┬───────────────────┬─────────────────────────┤
│ 覆盖物层       │ 材质与效果层       │ 动画与天气层               │
│ (003-007)     │ (009/010)         │ (010/012)                 │
│ ───────────── │ ───────────────── │ ──────────────────────── │
│ 矢量           │ CircleWave        │ 飞行/环绕/旋转             │
│ Primitive     │ EllipsoidTrail    │ 绕点/绕视角               │
│ 模型           │ PolylineTrail     │ 地球自转                  │
│ 动态           │ RadarScan/Shader  │ 轨迹（路径/键盘）          │
│ 自定义/HTML    │ WallTrail         │ 雨/雪/雾                  │
│ 标绘（箭头）    │ CylinderTrail     │ Bloom/亮度/等             │
│               │ 第三方材质          │                          │
├───────────────┴───────────────────┴─────────────────────────┤
│                   图层系统 (Layer System, 002)                 │
│  LayerGroup → 图层层级管理                                     │
│  17+ 种图层类型：矢量、Tileset、Primitive、热力图、                │
│  风场、图表、影像提供者、地形提供者等                               │
├─────────────────────────────────────────────────────────────┤
│                 核心 Viewer (Core Viewer, 001)                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │ Viewer   │ │ 事件系统  │ │ 状态管理  │ │ 坐标变换       │  │
│  │ (Cesium  │ │          │ │          │ │               │  │
│  │ Widget)  │ │          │ │          │ │               │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │ Position │ │ Parse    │ │ Option   │ │ 影像/          │  │
│  │ (相机)    │ │ (数据)    │ │ (配置)    │ │ 地形           │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘  │
├─────────────────────────────────────────────────────────────┤
│               基础设施 (Infrastructure, 014)                  │
│  工具（DOM、颜色等）、数学、工具（绘制/编辑/拾取）、             │
│  扩展（底图选择器）、第三方、图标、图片                           │
├─────────────────────────────────────────────────────────────┤
│                  Cesium 引擎                                  │
│  (CesiumWidget, Scene, Globe, Camera, ImageryLayers,         │
│   Entities, DataSources, PostProcessStages)                  │
└─────────────────────────────────────────────────────────────┘
```

## 核心架构模式

### 1. Viewer 中心化架构

`Viewer` 类（001）是核心协调器。它：
- 将 Cesium 的 `CesiumWidget` 封装为其 `_delegate`
- 初始化事件系统（Mouse、Viewer、Scene、Layer 事件）
- 创建控件和图层 DOM 容器
- 通过工厂函数注册默认控件和工具
- 作为门面暴露 Cesium 内部对象（scene、camera、entities 等）

```
new DC.Viewer('container-id', options)
  → CesiumWidget (delegate)
  → MouseEvent, ViewerEvent, SceneEvent
  → ViewerOption, CameraOption
  → WidgetContainer, LayerContainer
  → 默认控件 + 工具
```

### 2. 事件驱动通信

多层事件系统：
- **MouseEvent**：全局鼠标交互（点击、移动、滚轮）→ 分派给已注册的处理器
- **ViewerEvent**：Viewer 生命周期事件（渲染、调整大小等）
- **SceneEvent**：场景级事件（渲染前、渲染后等）
- **LayerEvent**：图层特定事件（添加、移除、可见性变更）
- **LayerGroupEvent**：图层组级联事件

### 3. 图层层级结构

```
LayerGroup
  ├── Layer (基类)
  │     ├── VectorLayer         (GeoJSON, KML, CZML, TopoJSON)
  │     ├── TilesetLayer        (3D Tiles)
  │     ├── PrimitiveLayer      (几何 Primitive)
  │     ├── HeatMapLayer        (热力图可视化)
  │     ├── WindLayer           (风场)
  │     ├── ChartLayer          (ECharts 叠加)
  │     ├── ImageryLayer        (影像提供者)
  │     └── ... (10+ 种更多类型)
  └── LayerGroup (嵌套分组)
```

图层由 Viewer 管理并组织到分组中。每种图层类型有其自身的渲染策略：
- **矢量图层** → Cesium Entity API
- **Primitive 图层** → Cesium Primitive API
- **Tileset 图层** → Cesium 3D Tiles
- **影像图层** → Cesium ImageryLayer

### 4. 覆盖物系统设计

覆盖物是放置在 3D 场景中的可视化元素：

```
Overlay (基类)
  ├── 矢量覆盖物 (20+ 种类型)
  │     ├── Point, Polyline, Polygon, Circle, Rectangle
  │     ├── Billboard, Label, Ellipse, Corridor
  │     ├── Wall, Ellipsoid, Cylinder, Box, Model
  │     └── DivIcon, CustomBillboard, BillboardPrimitive 等
  ├── Primitive 覆盖物 (16 种类型)
  │     ├── GroundPolylinePrimitive, ClassificationPrimitive
  │     ├── PolylineVolume, ShadowVolume, FrustumPrimitive
  │     └── CloudPrimitive, DiffuseWallPrimitive 等
  ├── 模型覆盖物 (3 种类型)
  ├── 动态覆盖物 (2 种类型: DynamicCircle, DynamicEllipsoid)
  ├── 自定义覆盖物 (2 种类型)
  ├── HTML 覆盖物 (1 种类型)
  └── 标绘覆盖物 (5 种军事箭头类型)
```

### 5. 材质系统

基于自定义 GLSL 的材质，扩展了 Cesium 的材质系统：

```
Material (基类)
  ├── CircleWaveMaterialProperty    (脉冲波)
  ├── EllipsoidTrailMaterialProperty (拖尾效果)
  ├── PolylineTrailMaterialProperty  (线条拖尾)
  ├── RadarScanMaterialProperty      (雷达扫描)
  ├── WallTrailMaterialProperty      (墙体效果)
  ├── CylinderTrailMaterialProperty  (圆柱效果)
  └── 第三方材质集成
```

每种材质包含：GLSL 着色器源文件（.glsl）、TypeScript 属性类和 uniform 管理。

### 6. 坐标变换管线

```
屏幕坐标 (pixels)
  ↕ Transform.transformWindowToWGS84 / transformWGS84ToWindow
WGS84 (lng, lat, alt)
  ↕ Transform.transformWGS84ToCartesian / transformCartesianToWGS84
Cartesian3 (3D 世界坐标)
  ↕ Transform.transformCartesianToCartographic / transformCartographicToCartesian
Cartographic (弧度)
```

`CoordTransform` 提供额外的坐标系统转换（如 Mercator 等）。

### 7. 数据解析系统

`Parse` 类处理外部数据格式的导入：
- GeoJSON → Cesium Entity/DataSource
- KML → Cesium Entity/DataSource
- CZML → Cesium DataSource
- TopoJSON → Cesium Entity/DataSource
- 自定义格式

### 8. 构建与分发

```
源码 (ESM) → gulpfile.js
  ├── 生成 src/DC.js (入口 + 版本信息 + 控制台横幅)
  ├── esbuild 打包 → dist/index.js (ESM, NPM 主入口)
  ├── esbuild IIFE → dist/dc.min.js (CDN 包)
  ├── esbuild SCSS → dist/dc.min.css
  └── 复制 Cesium 资源 → dist/resources/
```

`cesium` 标记为外部依赖——消费者需自行提供 Cesium 运行时。

## 关键设计决策

1. **委托模式**：Viewer 将 CesiumWidget 封装为 `_delegate`，通过 getter 暴露属性。这使 DC-SDK 能够拦截和扩展 Cesium 行为。

2. **通过 index.js 的模块注册**：`src/modules/index.js` 作为中央导出中心，重新导出所有子模块的公开 API。

3. **全局参数系统**：`setParam`/`getParam` 提供跨模块配置（如 Cesium 静态资源的 `baseUrl`）。

4. **库注册**：`registerLib`/`getLib` 允许运行时注册外部库（如 ECharts、Turf.js）。

5. **控件/工具的工厂模式**：`createWidgets()` 和 `createTools()` 实例化默认 UI 组件。

6. **GLSL 着色器集成**：自定义材质使用独立的 `.glsl` 文件，构建时通过 esbuild 插件导入。

7. **SCSS 主题化**：所有控件样式使用 SCSS 模块，编译为单一 CSS 包用于分发。

## 数据流

```
用户输入 → 事件系统 → 处理器逻辑
  ├── 图层操作 → LayerGroup → Cesium ImageryLayers/Entities
  ├── 覆盖物操作 → Cesium Entities/Primitives
  ├── 相机操作 → Cesium Camera
  ├── 材质变更 → GLSL 着色器 → GPU
  └── 控件交互 → DOM 更新
```

## 横切关注点

| 关注点         | 实现方式                                                |
| -------------- | ------------------------------------------------------- |
| 错误处理       | Viewer 构造函数中使用 try/catch；错误事件               |
| 日志           | 通过 cmdOut 输出控制台信息（构建时注入）                 |
| 配置           | setParam/getParam 全局配置；ViewerOption/CameraOption   |
| 国际化         | 双 README（中/英）；文档支持中英文                       |
| 主题化         | SCSS 变量；单一 CSS 包                                  |
| 性能           | Cesium 内置 LOD；supercluster 用于点聚合                |
| 浏览器支持     | ES2019 + IE10+ 通过 Babel 转译                          |
