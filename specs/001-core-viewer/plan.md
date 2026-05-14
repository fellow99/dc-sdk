# 001 — Core Viewer Module Implementation Plan (plan.md)

> Module: 001-core-viewer
> Project: DC-SDK v5.0.0
> Status: Implemented
> Generated: 2026-05-14
> Template: plan.md v1.0

---

## 1. Technical Context

### 1.1 Runtime Environment

| 属性 | 值 |
|------|-----|
| 运行平台 | 浏览器（Chrome / Firefox / Safari / Edge，最新两个主版本） |
| 模块格式 | ES Module（`"type": "module"` in package.json） |
| 构建工具 | Gulp + esbuild（custom build pipeline） |
| ES 标准 | ES2020+（通过 @babel/preset-env 转译） |
| 包名 | `@dvgis/dc-sdk` |

### 1.2 External Dependencies

| 依赖 | 版本 | 用途 | 引入方式 |
|------|------|------|----------|
| cesium | ^1.137.0 | 3D 地球渲染引擎（CesiumWidget、Scene、Camera、Event 等） | 外部依赖，esbuild 配置 `external: ['cesium']` |
| supercluster | ^8.0.1 | 点聚合（非本模块直接使用，属于 layer 模块） | npm dependency |

### 1.3 Source File Mapping

Core Viewer 模块的物理代码分布在 7 个子目录中，通过 `src/modules/index.js` 和 `src/index.js` 统一导出：

```
src/index.js                        → 根入口，export 所有模块
src/modules/index.js                → 模块聚合出口
src/modules/viewer/Viewer.js        → Viewer 主类
src/modules/event/                  → 事件系统
src/modules/state/State.js          → 状态常量
src/modules/option/                 → 配置管理
src/modules/position/Position.js    → 坐标实体
src/modules/transform/              → 坐标转换
src/modules/parse/Parse.js          → 坐标解析
src/global-api/                     → 全局参数/库注册
```

---

## 2. Constitution Compliance

根据 `constitution.md` 的 10 条原则逐条校验本模块的合规性：

### Principle 1: Delegation Over Inheritance

**✅ 完全合规**

`Viewer` 类不继承 `Cesium.CesiumWidget`，而是通过 `this._delegate` 持有其引用：

```js
// src/modules/viewer/Viewer.js:48-54
this._delegate = new Cesium.CesiumWidget(container, { ...DEF_OPTS, ...options })
```

所有对底层功能的访问均通过 getter 委派：

| Viewer Getter | 委派目标 |
|---------------|----------|
| `viewer.scene` | `this._delegate.scene` |
| `viewer.camera` | `this._delegate.camera` |
| `viewer.canvas` | `this._delegate.scene.canvas` |
| `viewer.clock` | `this._delegate.clock` |
| `viewer.entities` | `this._delegate.entities` |
| `viewer.dataSources` | `this._delegate.dataSources` |
| `viewer.imageryLayers` | `this._delegate.imageryLayers` |

### Principle 2: Centralized Module Exports

**✅ 完全合规**

```
src/modules/event/index.js      → exports Event, MouseEvent, ViewerEvent, SceneEvent, etc.
src/modules/option/index.js     → exports ViewerOption, CameraOption, MouseMode
src/modules/transform/index.js  → exports Transform, CoordTransform
src/modules/index.js            → exports Viewer, event/*, Position, Transform, Parse, etc.
src/index.js                    → exports config + all from modules
```

### Principle 3: Factory Pattern for UI Components

**✅ 完全合规**

Viewer 构造函数中通过工厂函数创建 Widget 和 Tool：

```js
// Viewer.js:97-108
let widgets = createWidgets()
Object.keys(widgets).forEach((key) => { this._use(widgets[key]) })
let tools = createTools()
Object.keys(tools).forEach((key) => { this._use(tools[key]) })
```

### Principle 4: Global Parameter System

**✅ 完全合规**

- `src/global-api/parameter.js` 提供 `setParam`/`getParam`（Implements **FR-013-001**）
- `src/index.js` 在入口设置 `baseUrl` 默认值（Implements **FR-013-002**）
- `Viewer.js` 在构造函数中通过 `getParam('baseUrl')` 读取并设置 Cesium 的 `buildModuleUrl`

### Principle 5: External Library Registration

**✅ 完全合规**

`src/global-api/lib-utils.js` 提供 `registerLib`/`getLib`（Implements **FR-013-003**）
虽然本模块未直接使用，但为上层模块（如 chart 模块的 ECharts 集成）提供了基础设施。

### Principle 6: ES Module Architecture

**✅ 完全合规**

所有源文件均使用 `import`/`export` 语法，无 CommonJS。

### Principle 7: Build-Time Configuration Injection

**✅ 不直接涉及但兼容**

`Viewer.js` 第 32 行的 `__cmdOut && __cmdOut()` 是构建时注入的控制台 banner 函数。本模块的值类型定义和逻辑不依赖构建注入。

### Principle 8: Cesium as External Peer

**✅ 完全合规**

`src/libs/index.js`（隐式）引用 Cesium。在 `gulpfile.js` 中 Cesium 被配置为外部依赖，Viewer 模块的所有 Cesium 类型引用均通过 `import { Cesium } from '../../libs'`。

### Principle 9: SCSS-Based Theming

**⚠️ 不直接涉及**

本模块不包含 SCSS 样式文件。Widget 容器和 Layer 容器的 DOM 节点类名（`viewer-widgets`、`viewer-layers`）在 Viewer.js 中通过 `DomUtil.create` 设置，具体的样式定义在 `src/themes/` 的 SCSS 文件中。

### Principle 10: GLSL Shader Separation

**⚠️ 不直接涉及**

本模块不包含 GLSL shader 代码。Globe 的 filterColor 功能（ViewerOption.js:126-136）使用内联的字符串替换修改 shader 源码，但这是对 Cesium 内置 shader 的运行时修改，不属于自定义 GLSL 文件。

---

## 3. Research Findings

### 3.1 Key Technical Decisions

#### 3.1.1 使用 CesiumWidget 而非 Cesium.Viewer

DC-SDK 的 Viewer 封装的是 `Cesium.CesiumWidget`（轻量级场景容器），而非 Cesium 原生的 `Cesium.Viewer`（包含完整 UI）。这意味着：
- 不依赖 Cesium 的内置导航控件、时间线、动画控件
- DC-SDK 通过 `createWidgets()` 和 `createTools()` 提供自己的 UI 组件
- 默认参数 `DEF_OPTS` 中设置 `baseLayer: false` 禁用默认底图，`creditContainer` 使用独立的 div 避免覆盖

#### 3.1.2 事件系统的双层设计

事件系统分为两层：
1. **底层（Event 基类）**：封装 Cesium 的 `Cesium.Event`，提供标准的 `on`/`off`/`fire`/`once` 接口
2. **上层（具体 Event 子类）**：
   - `MouseEvent`：通过 `Cesium.ScreenSpaceEventHandler` 注册原生鼠标事件，转换为 DC 自定义事件，并实现 Overlay → Layer → Viewer 的三级冒泡
   - `SceneEvent`：直接绑定到 Cesium Scene/Camera/Clock 的原生事件
   - `ViewerEvent`：标准事件 + 鼠标事件类型，供外部通过 `viewer.on()` 订阅

#### 3.1.3 容器校验的特殊逻辑

Viewer 构造函数的容器参数校验存在特殊行为：
- 空值 → 抛出异常（**FR-001-001**）
- 字符串 ID → 正常初始化 `CesiumWidget`
- HTMLElement → 当前代码会抛出异常（`throw new Error('Viewer: not support the type container')`），但与后续判断路径矛盾

#### 3.1.4 Position 的工厂方法体系

Position 提供 5 种创建方式，形成一个渐进式的反序列化体系：

```
deserialize(str)        ← JSON.parse + fromObject
fromString(str)         ← split(',') + fromArray
fromArray(arr)          ← index mapping + constructor
fromObject(obj)         ← constructor(lng, lat, alt, heading, pitch, roll)
new Position(...)       ← 原始构造函数
```

Parse.parsePosition 在此基础上额外支持 Cesium 原生类型：
```
Parse.parsePosition(input)
  ├── string      → Position.fromString
  ├── Array       → Position.fromArray
  ├── {lng, lat}  → Position.fromObject
  ├── Position    → 直接返回
  ├── Cartesian3  → Transform.transformCartesianToWGS84
  └── Cartographic → Transform.transformCartographicToWGS84
```

### 3.2 Architecture Pattern

本模块采用 **Facade（外观）模式 + Delegate（委派）模式**：
- **Facade**：Viewer 对内部子系统（Event、Option、Layer 管理、Camera 控制）提供统一的高层接口
- **Delegate**：Viewer 对 CesiumWidget 的所有访问通过 getter 委派，避免继承耦合

### 3.3 Error Handling Strategy

| 场景 | 处理方式 |
|------|----------|
| 容器参数为空/无效 | 抛出 `Error` 异常 |
| 坐标解析失败 | 返回 `Position(0,0)` 或空值，不抛异常 |
| Parse.parsePositions 遇到 '#' 分隔符 | 抛出异常 |
| 图层/图层组操作不存在的 ID | 静默忽略（`hasOwnProperty` 检查） |
| 配置项不存在 | 使用空值合并运算符 `??` 回退到默认值 |

---

## 4. Data Model

### 4.1 Entity: Position

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/position/Position.js`

| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_lng` | Number | 0 | 经度（度） |
| `_lat` | Number | 0 | 纬度（度） |
| `_alt` | Number | 0 | 高程（米） |
| `_heading` | Number | 0 | 朝向角（度） |
| `_pitch` | Number | 0 | 俯仰角（度） |
| `_roll` | Number | 0 | 翻滚角（度） |

**工厂方法**:
- `Position.fromArray(arr: number[])` → Position
- `Position.fromString(str: string)` → Position（逗号分隔）
- `Position.fromObject(obj: {lng,lat,alt,heading,pitch,roll})` → Position
- `Position.deserialize(valStr: string)` → Position（JSON）

**实例方法**:
- `serialize()` → JSON string
- `clone()` → Position
- `distance(target: Position)` → number（米，使用 Cesium.Cartesian3.distance）
- `toArray()` → `[lng, lat, alt, heading, pitch, roll]`
- `toString()` → `"lng,lat,alt,heading,pitch,roll"`
- `toObject()` → `{lng, lat, alt, heading, pitch, roll}`

### 4.2 Entity: Viewer

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/viewer/Viewer.js`

| 内部属性 | 类型 | 描述 |
|----------|------|------|
| `_delegate` | `Cesium.CesiumWidget` | 底层渲染引擎委托对象 |
| `_mouseEvent` | `MouseEvent` | 鼠标事件管理器 |
| `_viewerEvent` | `ViewerEvent` | Viewer 事件管理器 |
| `_sceneEvent` | `SceneEvent` | 场景事件管理器 |
| `_viewerOption` | `ViewerOption` | Viewer 配置管理器 |
| `_cameraOption` | `CameraOption` | 相机配置管理器 |
| `_widgetContainer` | HTMLElement | Widget 容器 DOM 节点（类名 `viewer-widgets`） |
| `_layerContainer` | HTMLElement | Layer 容器 DOM 节点（类名 `viewer-layers`） |
| `_baseLayerPicker` | `BaseLayerPicker` | 底图选择器 |
| `_layerGroupCache` | `Object` | 图层组缓存（key: group id） |
| `_layerCache` | `Object` | 图层缓存（key: layer type → layer id） |

**公开 Getter**（不包括已列出的委派属性）：

| Getter | 返回值 | 描述 |
|--------|--------|------|
| `delegate` | CesiumWidget | 底层委托对象 |
| `container` | HTMLElement | 容器 DOM |
| `widgetContainer` | HTMLElement | Widget 容器 |
| `layerContainer` | HTMLElement | Layer 容器 |
| `cameraPosition` | Position | 当前相机位置（含朝向角） |
| `resolution` | Number | 当前分辨率 |
| `viewBounds` | Rectangle | 当前视野地理范围 |
| `zoom` | Number | 当前缩放级别（估算值） |

### 4.3 Entity: Event and Subclasses

**基类**: `/root/GitHub/fellow99/dc-sdk/src/modules/event/Event.js`

| 属性/方法 | 描述 |
|-----------|------|
| `_types` | 事件类型映射 |
| `_cache` | `{ [type]: Cesium.Event }` 事件缓存 |
| `on(type, cb, ctx)` | 订阅 → 返回 removeCallback |
| `off(type, cb, ctx)` | 取消订阅 → 返回 boolean |
| `fire(type, params)` | 触发事件 |
| `once(type, cb, ctx)` | 一次性订阅 |
| `getEvent(type)` | 获取 Cesium.Event 实例 |

**子类层级**:

```
Event (基类)
├── MouseEvent     — 屏幕空间鼠标事件，绑定 ScreenSpaceEventHandler
├── ViewerEvent    — Viewer 级别事件（含鼠标事件类型）
├── SceneEvent     — Scene 生命周期事件（相机、渲染、时钟）
├── LayerGroupEvent  — 图层组 ADD/REMOVE
├── LayerEvent     — 图层 ADD/REMOVE + 鼠标事件
├── OverlayEvent   — 覆盖物 ADD/REMOVE + 鼠标 + MOUSE_OVER/OUT
├── ModelEvent     — 3D 模型加载事件（READY、TEX_READY）
├── TilesetEvent   — 3D Tiles 加载事件
├── TrackEvent     — 轨迹动画事件
├── PathEvent      — 路径动画事件
└── PlotEvent      — 标绘事件（DRAW_START/STOP, EDIT_START/STOP 等）
```

### 4.4 Entity: State Constants

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/state/State.js`

```js
const State = {
  INITIALIZED: 'initialized',
  ADDED: 'added',
  REMOVED: 'removed',
  CLEARED: 'cleared',
  INSTALLED: 'installed',
  ENABLED: 'enabled',
  DISABLED: 'disabled',
  PLAY: 'play',
  PAUSE: 'pause',
  RESTORE: 'restore',
}
```

### 4.5 Entity: ViewerOption

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/option/ViewerOption.js`

内部维护 `_options` 对象，通过链式调用的 `setOptions(options)` 方法合并配置并依次调用：

```
setOptions(options)
  ├── _setViewerOption()     — shadows, resolutionScale
  ├── _setCanvasOption()     — tabIndex
  ├── _setSceneOption()      — skyAtmosphere, sun, moon, fxaa, msaaSamples, verticalExaggeration
  ├── _setSkyBoxOption()     — show, sources, offsetAngle
  ├── _setGlobeOption()      — show, baseColor, tileCacheSize, translucency, filterColor
  └── _setCameraController() — enableInputs, enableRotate, enableTilt, enableZoom, min/maxZoomDistance
```

### 4.6 Entity: CameraOption

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/option/CameraOption.js`

- `setPitchRange(min, max)` — 在 SCENE3D 模式下通过监听鼠标中键/右键拖拽动态限制俯仰角
- `changeMouseMode(mouseMode)` — 切换两种鼠标交互模式（LEFT_MIDDLE / LEFT_RIGHT）

### 4.7 Entity: MouseMode Constants

**文件**: `/root/GitHub/fellow99/dc-sdk/src/modules/option/MouseMode.js`

```js
const MouseMode = {
  LEFT_MIDDLE: 0,  // 左键平移，中键倾斜，右键缩放
  LEFT_RIGHT: 1,   // 左键平移，右键倾斜，滚轮缩放
}
```

---

## 5. Interface Contracts

### 5.1 Module Exports

**根入口** `/root/GitHub/fellow99/dc-sdk/src/index.js`:

```js
export const config = { baseUrl: get/set }
export * from './modules'
export { Math } from './modules/math'
export * from './modules/third-part'
export { registerLib, getLib } from './global-api'
```

**模块聚合** `/root/GitHub/fellow99/dc-sdk/src/modules/index.js`:

```js
export { default as Viewer }           from './viewer/Viewer'
export * from './event'                // Event, MouseEvent, ViewerEvent, SceneEvent, LayerGroupEvent, LayerEvent, OverlayEvent, TilesetEvent, ModelEvent, TrackEvent, PathEvent, PlotEvent
export { MouseMode }                   from './option'
export { default as Position }         from './position/Position'
export { Transform, T, CoordTransform } from './transform'
export { default as Parse, default as P } from './parse/Parse'
// ... 其他模块的导出
```

### 5.2 Import Dependencies of Viewer.js

```
import { Cesium } from '../../libs'          // Cesium core
import { getParam } from '../../global-api'  // FR-013-001
import Parse from '../parse/Parse'           // FR-005-005
import { LayerGroupEventType, LayerEventType, MouseEvent, ViewerEvent, SceneEvent } from '../event'
import { ViewerOption, CameraOption } from '../option'
import { Util, DomUtil } from '../utils'
import { Transform } from '../transform'
import createWidgets from '../widget'
import createTools from '../tools'
import { BaseLayerPicker } from '../exts'
```

### 5.3 Event Type Contracts

**MouseEventType** (from `EventType.js`):
```js
LEFT_DOWN, LEFT_UP, CLICK, RIGHT_DOWN, RIGHT_UP, RIGHT_CLICK,
DB_CLICK, MOUSE_MOVE, WHEEL, MOUSE_OVER, MOUSE_OUT
```

**ViewerEventType**:
```js
MouseEventType + ADD_LAYER, REMOVE_LAYER, ADD_EFFECT, REMOVE_EFFECT
```

**SceneEventType**:
```js
CAMERA_MOVE_END, CAMERA_CHANGED, PRE_UPDATE, POST_UPDATE,
PRE_RENDER, POST_RENDER, MORPH_COMPLETE, CLOCK_TICK, RENDER_ERROR
```

**LayerEventType**: `ADD, REMOVE, MouseEventType`

**OverlayEventType**: `ADD, REMOVE, MouseEventType + MOUSE_OVER, MOUSE_OUT, POSITION_UPDATE`

---

## 6. Event Protocols

### 6.1 Publisher/Subscriber Flow

```
┌─────────────────────────────────────────────┐
│  External Consumer                           │
│  viewer.on('click', handler)                  │
└──────────────┬──────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│  Viewer.on(type, callback, context)           │
│  ├── _viewerEvent.on(type, cb, ctx)          │  ← ViewerEvent 事件
│  └── _sceneEvent.on(type, cb, ctx)           │  ← SceneEvent 事件（双路注册）
└─────────────────────────────────────────────┘
```

### 6.2 Mouse Event Bubble Protocol

MouseEvent 实现了三级事件冒泡，优先级从高到低：

```
ScreenSpaceEventHandler detects mouse action
  │
  ▼
MouseEvent._raiseEvent(type, mouseInfo)
  │
  ├── 1. OverlayEvent (target overlay)
  │     └── if handled && !enableEventPropagation → STOP
  │
  ├── 2. LayerEvent (parent layer)
  │     └── if handled && !enableEventPropagation → STOP
  │
  └── 3. ViewerEvent (viewer level)
        └── always fires if enableEventPropagation is true
```

### 6.3 Drill Pick Protocol

当 Overlay 的 `allowDrillPicking` 为 true，MouseEvent 会执行 `scene.drillPick(windowPosition)` 获取所有覆盖的目标，然后逐个冒泡。

### 6.4 Layer/Group Lifecycle Events

```
addLayer(layer)
  → layer.fire(LayerEventType.ADD, this)
  → this._layerCache[layer.type][layer.id] = layer

removeLayer(layer)
  → layer.fire(LayerEventType.REMOVE, this)
  → delete this._layerCache[layer.type][layer.id]
```

---

## 7. Implementation Strategy

### 7.1 Viewer 构造时序

```
1. __cmdOut()                              → 构建 banner（debug）
2. 容器参数校验                            → 空值/无效 ID 抛出异常
3. getParam('baseUrl') + setBaseUrl        → Cesium 资源路径配置
4. new Cesium.CesiumWidget(container, opts) → this._delegate 赋值
5. new MouseEvent(this, opts)              → 注册鼠标事件
6. new ViewerEvent()                       → 注册 Viewer 事件
7. new SceneEvent(this)                    → 注册 Scene 事件
8. new ViewerOption(this)                  → 配置管理器
9. new CameraOption(this)                  → 相机管理器
10. DomUtil.create('div', 'viewer-widgets') → Widget 容器
11. DomUtil.create('div', 'viewer-layers')  → Layer 容器
12. new BaseLayerPicker(...)                → 底图选择器
13. createWidgets() + this._use()           → 默认 Widget 插件
14. createTools() + this._use()             → 默认 Tool 插件
```

### 7.2 setOptions 处理流程

```
setOptions(options)
  │ this._options = { ...this._options, ...options }   ← merge
  │
  ├── _setViewerOption()     → delegate.shadows, delegate.resolutionScale
  ├── _setCanvasOption()     → scene.canvas.setAttribute('tabIndex', ...)
  ├── _setSceneOption()      → scene.skyAtmosphere.show, scene.sun.show, scene.moon.show, fxaa, msaa, verticalExaggeration
  ├── _setSkyBoxOption()     → scene.skyBox.show, .sources, .offsetAngle
  ├── _setGlobeOption()      → Util.merge(globe, {...}), globe.translucency, filterColor shader injection
  └── _setCameraController() → Util.merge(screenSpaceCameraController, {...})
```

### 7.3 坐标转换算法

**Transform.transformWindowToWGS84**:
```
1. Determine scene mode
2. If SCENE3D: camera.getPickRay → globe.pick → cartesian
3. Else: camera.pickEllipsoid → cartesian
4. Transform cartesian → cartographic → Position (degrees)
```

**CoordTransform.WGS84ToGCJ02**:
```
1. Check out_of_china() → if true, return original
2. Calculate delta(lng, lat) using standard GCJ-02 offset algorithm
3. Return [lng + dLng, lat + dLat]
```

### 7.4 相机俯仰角限制算法

```
setPitchRange(min, max):
  - Bind RIGHT_DOWN (or MIDDLE_DOWN based on mouseMode)
  - On MOUSE_MOVE:
    - Calculate movement direction (up/down)
    - Check if pitch exceeds boundary
    - Temporarily disable/enable screenSpaceCameraController.enableTilt
  - On RIGHT_UP (or MIDDLE_UP):
    - Re-enable tilt
    - Remove MOUSE_MOVE handler
```

### 7.5 Zoom Level 估算

Viewer 的 `zoom` getter 使用 sigmoid-like 函数从相机高度估测缩放级别：

```
zoom(height) = D + (A - D) / (1 + (height / C)^B)
where A=40487.57, B=0.00007096758, C=91610.74, D=-40467.74
```

---

## 8. File Inventory

| 文件路径 | 职责 | 对应 FR |
|----------|------|---------|
| `/root/GitHub/fellow99/dc-sdk/src/index.js` | 根入口，配置 baseUrl，导出所有模块 | FR-013-001, FR-013-002 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/index.js` | 模块聚合导出，定义 `Viewer`、`Position`、`Event` 等别名 | Principle 2 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/viewer/Viewer.js` (737 lines) | Viewer 主类：构造/销毁/图层管理/相机控制/事件发布 | FR-001-001 ~ FR-001-007, FR-002-001 ~ FR-002-003, FR-003-001 ~ FR-003-003, FR-007-001 ~ FR-007-002, FR-008-001 ~ FR-008-004, FR-009-001 ~ FR-009-003, FR-010-001 ~ FR-010-006, FR-011-001 ~ FR-011-003, FR-012-001, FR-014-001 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/Event.js` (127 lines) | 事件基类：on/off/fire/once/getEvent | FR-004-001 ~ FR-004-004 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/EventType.js` | 所有事件类型常量定义 | FR-004-005 ~ FR-004-009 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/MouseEvent.js` (436 lines) | 鼠标事件：ScreenSpaceEventHandler 封装、事件冒泡、drill pick | FR-004-010 ~ FR-004-012 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/ViewerEvent.js` (15 lines) | Viewer 事件（继承 Event，注册 ViewerEventType） | FR-004-007 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/SceneEvent.js` (158 lines) | Scene 事件：绑定 Cesium Scene/Camera/Clock 原生事件 | FR-004-006 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/LayerEvent.js` (15 lines) | Layer 事件（继承 Event，注册 LayerEventType） | FR-004-008 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/LayerGroupEvent.js` (15 lines) | LayerGroup 事件（继承 Event） | FR-008-003, FR-008-004 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/OverlayEvent.js` (15 lines) | Overlay 事件（继承 Event，注册 OverlayEventType） | FR-004-009 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/ModelEvent.js` (54 lines) | Model 加载事件（READY, TEX_READY） | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/TilesetEvent.js` | 3D Tiles 加载事件 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/TrackEvent.js` (15 lines) | 轨迹动画事件 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/PathEvent.js` (15 lines) | 路径动画事件 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/type/PlotEvent.js` (15 lines) | 标绘事件 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/event/index.js` (33 lines) | Event 模块聚合导出 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/state/State.js` (18 lines) | 生命周期状态常量 | FR-014-001 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/option/ViewerOption.js` (191 lines) | Viewer 配置管理：setOptions 链式调用 | FR-002-001 ~ FR-002-003 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/option/CameraOption.js` (103 lines) | 相机配置：setPitchRange、changeMouseMode | FR-003-001 ~ FR-003-003 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/option/MouseMode.js` (10 lines) | 鼠标模式常量 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/option/index.js` (7 lines) | Option 模块聚合导出 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/position/Position.js` (220 lines) | Position 实体类：构造/序列化/反序列化/距离计算 | FR-005-001 ~ FR-005-004 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/transform/Transform.js` (159 lines) | 坐标转换：WGS84 ↔ Cartesian3 ↔ Cartographic ↔ Mercator ↔ Window | FR-006-001 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/transform/CoordTransform.js` (183 lines) | 中国区坐标偏移：WGS84 ↔ GCJ02 ↔ BD09 | FR-006-002, FR-006-003 |
| `/root/GitHub/fellow99/dc-sdk/src/modules/transform/index.js` (6 lines) | Transform 模块聚合导出 | — |
| `/root/GitHub/fellow99/dc-sdk/src/modules/parse/Parse.js` (99 lines) | 坐标解析器：多格式统一解析为 Position | FR-005-005, FR-005-006 |
| `/root/GitHub/fellow99/dc-sdk/src/global-api/index.js` (6 lines) | Global API 聚合导出 | — |
| `/root/GitHub/fellow99/dc-sdk/src/global-api/parameter.js` (23 lines) | setParam/getParam 实现 | FR-013-001 |
| `/root/GitHub/fellow99/dc-sdk/src/global-api/lib-utils.js` (23 lines) | registerLib/getLib 实现 | FR-013-003 |

---

## 9. Cross-Reference: spec.md ↔ plan.md

| spec.md Requirement ID | plan.md Coverage | 关键文件 |
|------------------------|------------------|----------|
| FR-001-001 ~ FR-001-007 | §7.1 Viewer 构造时序 | `Viewer.js` lines 31-109 |
| FR-002-001 ~ FR-002-003 | §7.2 setOptions 处理流程 | `ViewerOption.js` lines 173-188 |
| FR-003-001 ~ FR-003-003 | §7.4 相机俯仰角限制算法 | `CameraOption.js` lines 17-100 |
| FR-004-001 ~ FR-004-004 | §4.3 Event 基类 | `Event.js` lines 7-125 |
| FR-004-005 ~ FR-004-009 | §5.3 Event Type Contracts | `EventType.js` |
| FR-004-010 ~ FR-004-012 | §6.2 Mouse Event Bubble Protocol | `MouseEvent.js` lines 242-280 |
| FR-005-001 ~ FR-005-004 | §4.1 Position 实体 | `Position.js` |
| FR-005-005 ~ FR-005-006 | §3.1.4 Position 解析体系 | `Parse.js` |
| FR-006-001 | §7.3 坐标转换算法 | `Transform.js` |
| FR-006-002 ~ FR-006-003 | §7.3 CoordTransform | `CoordTransform.js` lines 10-180 |
| FR-007-001 ~ FR-007-002 | Viewer.changeSceneMode() | `Viewer.js` lines 342-351 |
| FR-008-001 ~ FR-008-004 | §6.4 Layer/Group Lifecycle | `Viewer.js` lines 263-313 |
| FR-009-001 ~ FR-009-003 | BaseLayerPicker 委托 | `Viewer.js` lines 385-418 |
| FR-010-001 ~ FR-010-006 | flyTo/zoomTo 系列方法 | `Viewer.js` lines 525-626 |
| FR-011-001 ~ FR-011-003 | exportScene/getOffset/resize | `Viewer.js` lines 692-734 |
| FR-012-001 | destroy() 方法 | `Viewer.js` lines 669-685 |
| FR-013-001 ~ FR-013-003 | §5.1 Module Exports | `parameter.js`, `lib-utils.js` |
| FR-014-001 | State 常量 | `State.js` |

---

## 10. As-Built Notes

1. **容器的 `HTMLElement` 支持**: 当前 `Viewer` 构造函数中，`typeof container === 'string'` 的 `else` 分支直接将 `container` 赋值给 `this._delegate`，暗示支持传入 `CesiumWidget` 实例。但前方的 `HTMLElement` 类型检查会抛出异常，两者存在逻辑矛盾。

2. **`__cmdOut` 函数**: 位于 Viewer.js 第 32 行，由构建工具注入。在非构建环境（如裸 ESM 导入）中 `__cmdOut` 可能未定义，但代码使用 `__cmdOut && __cmdOut()` 的短路调用方式，因此不会抛出异常。

3. **`Parse` 与 `P` 别名**: 在 `src/modules/index.js` 中，`Parse` 同时以别名 `P` 导出 (`export { default as Parse, default as P }`)，这是语法错误——一个 `export` 语句中不能有两个相同的 `default as`。Babel/ESBuild 实际会只导出第一个。这是代码中的已存在缺陷。

4. **Viewer 的 `on` 方法双路注册**: `viewer.on(type, callback)` 会同时调用 `this._viewerEvent.on(type, cb, ctx)` 和 `this._sceneEvent.on(type, cb, ctx)`。对于鼠标事件类型，ViewerEvent 会注册成功，SceneEvent 的 `switch` 会走到 `default: break` 从而无操作。对于 Scene 事件类型（如 `CAMERA_MOVE_END`），ViewerEvent 的基类 `_on` 方法会查找 `_cache` 中的对应事件，但 ViewerEventType 中不包含 Scene 事件类型，因此 `getEvent` 返回 `undefined`，`_on` 静默不做任何操作。

5. **`CoordTransform.out_of_china` 硬编码范围**: 中国区域判定使用静态矩形范围 `(lng 73.66~135.05, lat 3.86~53.55)`，这是标准的 GCJ-02 偏移算法约定，不支持运行时配置。

6. **`Position.distance` 代理**: 距离计算实际委托给 `Cesium.Cartesian3.distance`，先将两个 Position 转换为 Cartesian3 再计算直线距离。这计算的是三维空间直线距离，而非地表大圆距离。

7. **ViewerOption Globe filterColor 的实现**: 通过运行时替换 Cesium 内部 shader 源码中的 `out_FragColor = finalColor;` 为 `out_FragColor = finalColor * vec4${color.toString()};`。这是一种侵入式 hack，依赖于 Cesium 内部 shader 结构的稳定性。

---

*End of plan.md*
