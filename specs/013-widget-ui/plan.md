# 013 — Widget UI Module Implementation Plan (plan.md)

> Module: 013-widget-ui
> Project: DC-SDK v5.0.0
> Status: Implemented (As-Built)
> Generated: 2026-05-14
> Template: plan.md v1.0
> Corresponding spec: [spec.md](./spec.md)

---

## 1. Technical Context

### 1.1 Runtime Environment

| 属性 | 值 |
|------|-----|
| 运行平台 | 浏览器（Chrome / Firefox / Safari / Edge，最新两个主版本） |
| 渲染引擎 | Cesium WebGL（通过 Viewer 的 `widgetContainer` DOM 容器） |
| 模块格式 | ES Module |
| DOM 操作 | 原生 DOM API（`DomUtil` 工具集封装） |
| SVG 图标 | 内联 SVG 字符串（`Icons` 模块） |

### 1.2 External Dependencies

| 依赖 | 版本 | 用途 | 引入方式 |
|------|------|------|----------|
| cesium | ^1.137.0 | `SceneTransforms`（坐标转换）、`ScreenSpaceEventHandler`（输入事件）、`EllipsoidGeodesic`（距离计算）、`CesiumWidget`（鹰眼图） | ES module import |
| 无其他外部依赖 | — | 所有 Widget 使用原生 DOM API + Cesium API | — |

### 1.3 Architecture Constraints

- **DOM 覆盖层模型**：所有 Widget 均渲染为 Viewer 的 `widgetContainer` 内的 DOM 元素，位于 `<canvas>` 之上，通过 CSS `z-index` 控制层级。不涉及 WebGL 渲染管线。
- **事件监听通过 Cesium 事件系统转发**：Widget 通过 Viewer 的 event publish/subscribe 机制（`MouseEvent`、`SceneEvent`）监听场景事件，而非直接绑定全局 DOM 事件。
- **坐标转换依赖 Cesium SceneTransforms**：Popup、Tooltip、ContextMenu 的世界坐标→屏幕坐标转换均通过 `Cesium.SceneTransforms.worldToWindowCoordinates` 实现。
- **分屏机制基于 Cesium Scene.splitPosition**：MapSplit、TilesetSplit、SceneSplit 均操作 Cesium 的 `scene.splitPosition` 属性，该属性控制 ImageryLayer / 3D Tiles 的裁剪位置。

---

## 2. Constitution Compliance

根据 `constitution.md` 的 10 条原则逐条校验本模块的合规性：

### Principle 1: Delegation Over Inheritance

**✅ 完全合规**

Widget 基类不继承 Cesium 任何类，而是通过 `_viewer` 持有对 Viewer 实例的引用。所有 Cesium 交互（坐标转换、事件监听、场景控制）均通过 Viewer 委派：

```js
// Widget._enableHook() 委托 Viewer 的 widgetContainer
this._viewer.widgetContainer.appendChild(this._wrapper)

// Compass._postRenderHandler() 委托 Viewer 的 camera
let heading = this._viewer.camera.heading
```

### Principle 2: Centralized Module Exports

**✅ 完全合规**

```js
// src/modules/widget/index.js — 单一出口
export default function createWidgets() { ... }
```

所有 13 个 Widget 类从 `type/` 子目录导入，通过 `createWidgets()` 工厂函数统一暴露。Viewer 通过 `import createWidgets from '../widget'` 引用。

### Principle 3: Factory Pattern for UI Components

**✅ 完全合规**

Widget 实例的创建完全遵循工厂模式：

```js
// Viewer.js
import createWidgets from '../widget'
let widgets = createWidgets()
Object.keys(widgets).forEach((key) => {
  this._use(widgets[key])
})
```

### Principle 4: Global Parameter System

**✅ 不适用**（Widget 模块未使用全局参数）

Widget 模块不依赖 `setParam`/`getParam`。所有配置通过 Widget 的实例属性（`this._config`、`this._position` 等）传递。

### Principle 5: External Library Registration

**✅ 不适用**（Widget 模块不注册外部库）

### Principle 6: ES Module Architecture

**✅ 完全合规**

每个 Widget 类是一个独立的 ES module（`export default class XXX extends Widget`），通过 `index.js` 聚合导出。

### Principle 7: Build-time Configuration Injection

**✅ 不适用**（Widget 不涉及构建配置注入）

### Principle 8: Cesium as External Peer

**✅ 完全合规**

Cesium 通过 `import { Cesium } from '../../../libs'` 引入（libs 模块再 proxy 到 `cesium` npm 包），编译时标记为 external。

### Principle 9: State Machine Pattern

**✅ 完全合规**

Widget 继承 `State` 模块的状态常量：`INITIALIZED` → `INSTALLED` → `ENABLED` / `DISABLED`。状态转换严格受控：

```js
// Widget._enableHook()
this._state = this._enable ? State.ENABLED : State.DISABLED
```

### Principle 10: Consistent Naming Conventions

**✅ 完全合规**

- 文件命名：PascalCase（`Compass.js`、`ZoomController.js`）
- 类名：PascalCase（`class Compass extends Widget`）
- 私有方法：`_` 前缀（`_installHook`、`_mountContent`、`_bindEvent`）
- 注册类型：snake_case（`zoom_controller`、`distance_legend`）

---

## 3. Data Model

### 3.1 Widget 类结构

```
Widget (abstract base)
├── Properties:
│   ├── _viewer: Viewer           — 宿主 Viewer 实例（install 时注入）
│   ├── _enable: Boolean          — 启用状态
│   ├── _wrapper: HTMLElement     — DOM 容器元素
│   ├── _ready: Boolean           — 内容是否已挂载
│   ├── _state: Number            — 状态（State 常量）
│   └── [subclass-specific]       — 各 Widget 自有属性
│
├── Lifecycle Methods:
│   ├── install(viewer)           — 安装到 Viewer，触发 _installHook
│   ├── enable (getter/setter)    — 启用/禁用，触发 _enableHook
│   ├── _installHook()            — 子类覆写：暴露 viewer 属性、初始化
│   ├── _enableHook()             — 基类实现：挂载/卸载 DOM + 绑定/解绑事件
│   ├── _mountContent()           — 子类覆写：构建 DOM 内容
│   ├── _bindEvent()              — 子类覆写：绑定场景事件
│   ├── _unbindEvent()            — 子类覆写：解绑场景事件
│   └── _updateWindowCoord(c)     — 子类覆写：更新屏幕坐标位置
│
├── Public API:
│   ├── setContent(content)       — 设置 HTML/DOM 内容
│   ├── setWrapper(wrapper)       — 替换 DOM 容器
│   ├── hide()                    — CSS visibility: hidden
│   └── type (getter)             — 返回注册类型标识
│
└── Static:
    ├── registerType(type)        — 注册类型到 WidgetType 枚举
    └── getWidgetType(type)       — 从 WidgetType 枚举获取类型
```

### 3.2 WidgetType 枚举（运行时构建）

`WidgetType` 是一个空对象，通过 `Widget.registerType(type)` 动态填充。每个子类在模块加载时自动注册：

| 常量名 | 值 | 注册于 |
|--------|-----|--------|
| `COMPASS` | `'compass'` | Compass.js:453 |
| `ZOOM_CONTROLLER` | `'zoom_controller'` | ZoomController.js:190 |
| `LOCATION_BAR` | `'location_bar'` | LocationBar.js:142 |
| `DISTANCE_LEGEND` | `'distance_legend'` | DistanceLegend.js:133 |
| `HAWKEYE_MAP` | `'hawkeye_map'` | HawkeyeMap.js:127 |
| `POPUP` | `'popup'` | Popup.js:152 |
| `TOOLTIP` | `'tooltip'` | Tooltip.js:69 |
| `CONTEXTMENU` | `'contextmenu'` | ContextMenu.js:295 |
| `MAP_SWITCH` | `'map_switch'` | MapSwitch.js:97 |
| `MAP_SPLIT` | `'map_split'` | MapSplit.js:130 |
| `TILESET_SPLIT` | `'tileset_split'` | TilesetSplit.js:130 |
| `SCENE_SPLIT` | `'scene_split'` | SceneSplit.js:144 |
| `LOADING_MASK` | `'loading_mask'` | LoadingMask.js:54 |

### 3.3 各子类独有属性

| 类 | 独有属性 | 类型 | 说明 |
|----|----------|------|------|
| Compass | `_compassRectangle`, `_outRing`, `_gyro`, `_rotation_marker`, `_orbitCursorAngle`, `_orbitFrame`, `_rotateFrame`, `_orbitIsLook` | DOM / Number / Frame | 罗盘交互状态 |
| ZoomController | `_zoomInEl`, `_zoomOutEl`, `_refreshEl` | HTMLElement | 三个按钮元素 |
| LocationBar | `_mouseEl`, `_cameraEl`, `_fpsEl`, `_msEl`, `_last*SampleTime`, `_fpsFrameCount`, `_msFrameCount` | HTMLElement / Number | 信息栏 DOM 及节流状态 |
| DistanceLegend | `_labelEl`, `_scaleBarEl`, `_lastUpdate` | HTMLElement / Number | 标签、标尺、节流 |
| HawkeyeMap | `_map` | CesiumWidget | 内嵌的 2D Widget 实例 |
| Popup | `_position`, `_config` (`customClass`, `position`) | Cartesian3 / Object | 三维坐标、配置 |
| Tooltip | — | — | 无额外属性 |
| ContextMenu | `_ulEl`, `_handler`, `_overlay`, `_position`, `_wgs84Position`, `_surfacePosition`, `_windowPosition`, `_instanceId`, `_config`, `_defaultMenu`, `_overlayMenu` | DOM / ScreenSpaceEventHandler / Object / Array | 菜单 DOM、事件处理器、拾取结果 |
| MapSwitch | `_config`, `_cache` | Object / Array | 底图缓存列表 |
| MapSplit | `_baseLayer`, `_moveActive` | ImageryLayer / Boolean | 活动底图、拖拽状态 |
| TilesetSplit | `_tileset`, `_moveActive` | Cesium3DTileset / Boolean | 瓦片集、拖拽状态 |
| SceneSplit | `_tileset`, `_baseLayer`, `_moveActive` | Cesium3DTileset / ImageryLayer / Boolean | 瓦片集、底图、拖拽状态 |
| LoadingMask | — | — | 无额外属性 |

---

## 4. Interface Contracts

### 4.1 Widget → Viewer 注册接口

**`Viewer._use(plugin)` → `void`**

```typescript
interface Plugin {
  install(viewer: Viewer): void
}

// Viewer 调用方式（Viewer.js:251-256）
_use(plugin: Plugin): Viewer {
  if (plugin && plugin.install) {
    plugin.install(this)
  }
  return this
}
```

### 4.2 工厂函数合约

**`createWidgets()` → `Record<string, Widget>`**

```typescript
// src/modules/widget/index.js
function createWidgets(): {
  popup: Popup,
  contextMenu: ContextMenu,
  tooltip: Tooltip,
  mapSwitch: MapSwitch,
  mapSplit: MapSplit,
  locationBar: LocationBar,
  hawkeyeMap: HawkeyeMap,
  compass: Compass,
  distanceLegend: DistanceLegend,
  zoomController: ZoomController,
  loadingMask: LoadingMask,
  tilesetSplit: TilesetSplit,
  sceneSplit: SceneSplit,
}
```

- 所有实例预创建（单例模式），不接收构造参数
- 返回对象中 key 为小驼峰命名，对应 `viewer.<key>` 访问路径

### 4.3 Widget 生命周期接口

```typescript
abstract class Widget {
  // 由 Viewer 调用
  install(viewer: Viewer): void

  // 公开属性
  enable: boolean                          // getter/setter
  readonly type: string                    // getter
  readonly state: number                   // getter

  // 公开方法
  setContent(content: string | Element): this
  setWrapper(wrapper: Element): this
  hide(): void

  // 子类覆写（protected）
  _installHook(): void                     // 暴露 viewer.xxx 属性
  _enableHook(): void                      // DOM 挂载/卸载、事件绑定/解绑
  _mountContent(): void                    // 初始 DOM 构建
  _bindEvent(): void                       // 事件绑定
  _unbindEvent(): void                     // 事件解绑
  _updateWindowCoord(windowCoord: { x: number, y: number }): void

  // 静态
  static registerType(type: string): void
  static getWidgetType(type: string): string | undefined
}
```

### 4.4 Widget → Cesium Scene 交互接口

以下接口为部分 Widget 与 Cesium 底层交互的核心入口：

| Widget | Cesium API | 用途 |
|--------|-----------|------|
| Compass | `viewer.camera.heading`, `camera.flyToBoundingSphere()` | 读取/控制相机朝向 |
| ZoomController | `camera.flyTo()`, `camera.zoomIn()`, `camera.zoomOut()`, `camera.flyHome()` | 相机缩放与复位 |
| LocationBar | `MouseEventType.MOUSE_MOVE`, `SceneEventType.CAMERA_CHANGED`, `SceneEventType.POST_UPDATE` | 事件订阅 |
| DistanceLegend | `EllipsoidGeodesic.surfaceDistance`, `camera.getPickRay()` | 椭球面距离计算 |
| HawkeyeMap | `CesiumWidget(container, opts)`, `camera.lookAt()` | 独立 2D 渲染上下文 |
| Popup | `SceneTransforms.worldToWindowCoordinates()` | 3D→2D 坐标投影 |
| ContextMenu | `ScreenSpaceEventHandler`, `scene.pick()`, `scene.pickPosition()` | 输入事件 + 场景拾取 |
| MapSplit / TilesetSplit / SceneSplit | `scene.splitPosition`, `ScreenSpaceEventHandler` | 分片渲染控制 |

---

## 5. Implementation Strategy

### 5.1 DOM Overlay 架构

```
Viewer.container (DOM div)
├── <canvas>                        — CesiumWidget 渲染
├── viewer-widgets (div)            — widgetContainer
│   ├── .widget.compass             — compass
│   ├── .widget.zoom-controller     — zoomController
│   ├── .widget.location-bar        — locationBar
│   ├── .widget.distance-legend     — distanceLegend
│   ├── .widget.hawkeye-map         — hawkeyeMap
│   ├── .widget.popup               — popup
│   ├── .widget.tool-tip            — tooltip
│   ├── .widget.context-menu        — contextMenu
│   ├── .widget.map-switch          — mapSwitch
│   ├── .widget.slider              — mapSplit / tilesetSplit / sceneSplit（共用 CSS 类）
│   └── .widget.loading-mask        — loadingMask
└── viewer-layers (div)             — layerContainer
```

所有 Widget 渲染为 `widgetContainer` 的子元素，位于 Canvas 之上，CSS `position` 设置为 `absolute` 或通过 CSS 布局定位（如 `location-bar` 使用 `bottom: 0`）。

### 5.2 生命周期流程

```
Viewer 初始化
  └─ createWidgets()          → 13 个 Widget 实例（状态：INITIALIZED）
      └─ viewer._use(widget)  → widget.install(viewer)
          ├─ widget._installHook()   → Object.defineProperty(viewer, '<key>', ...)
          └─ widget._state = INSTALLED
              └─ widget.enable = true  （默认启用部分 Widget）
                  ├─ !_ready → _mountContent()  构建 DOM
                  ├─ _wrapper 追加到 widgetContainer
                  ├─ _bindEvent()  注册场景事件
                  └─ _state = ENABLED
                      └─ widget.enable = false
                          ├─ _unbindEvent()  解绑事件
                          ├─ _wrapper 从 DOM 移除
                          └─ _state = DISABLED
```

### 5.3 默认启用策略

| Widget | 默认启用 | 说明 |
|--------|---------|------|
| Popup | ✅ | 构造函数末尾 `this.enable = true`（在 `_installHook` 中设置） |
| MapSwitch | ✅ | `_installHook` 中 `this.enable = true` |
| 其他 11 个 | ❌ | 默认 `_enable = false`，由开发者通过 `viewer.<widget>.enable = true` 启用 |

### 5.4 类型注册机制

`Widget.registerType(type)` 将类型字符串写入 `WidgetType` 模块级对象：

```js
// Widget.js
static registerType(type) {
  if (type) {
    WidgetType[type.toLocaleUpperCase()] = type.toLocaleLowerCase()
  }
}
```

结果：`WidgetType['COMPASS'] === 'compass'`，`WidgetType['ZOOM_CONTROLLER'] === 'zoom_controller'`，以此类推。每个子类文件末尾的 `Widget.registerType('xxx')` 在模块加载时自动执行。

### 5.5 坐标感知 Widget 的更新策略

Popup、Tooltip、ContextMenu 三个 Widget 需要将三维坐标或屏幕坐标投射到正确的位置。它们的更新策略采用不同机制：

- **Popup**：在 `_installHook` 中通过 `scene.postRender.addEventListener` 注册每帧回调，判断 `_position` 存在且 `_wrapper` 可见后执行 `worldToWindowCoordinates` 转换→`_updateWindowCoord`
- **Tooltip**：由外部调用者通过 `tooltip.showAt(position, content)` 驱动，被动接收 `position`（屏幕坐标）并更新
- **ContextMenu**：由 `RIGHT_CLICK` 事件驱动，在事件处理器中完成场景拾取和坐标解析后调用 `_updateWindowCoord`

### 5.6 事件节流策略

| Widget | 事件 | 节流间隔 |
|--------|------|----------|
| LocationBar（鼠标） | `MOUSE_MOVE` | 300ms |
| LocationBar（相机） | `CAMERA_CHANGED` | 300ms |
| LocationBar（MS） | `POST_UPDATE` | 200ms |
| LocationBar（FPS） | `POST_UPDATE` | 1000ms |
| DistanceLegend | `POST_RENDER` | 250ms |
| Compass | `POST_RENDER` | 无节流（每帧更新） |
| HawkeyeMap | `CAMERA_CHANGED` | `percentageChanged = 0.01`（1% 变化触发） |

### 5.7 分屏控件实现模式

MapSplit、TilesetSplit、SceneSplit 三个 Widget 共享相同的交互实现：

1. **DOM 结构**：`div.widget.slider` 内包含一个 SVG 滑块手柄（`Icons.splitter`）
2. **事件绑定**：在 `_mountContent()` 中为滑块手柄创建专用的 `ScreenSpaceEventHandler`，监听 `LEFT_DOWN`/`LEFT_UP`/`MOUSE_MOVE`/`PINCH_START`/`PINCH_MOVE`/`PINCH_END`
3. **拖拽更新**：`_moveHandler` 计算相对偏移 → 更新 `wrapper.style.left` → 设置 `scene.splitPosition`
4. **初始化**：`_bindEvent()` 设置 `scene.splitPosition = 0.5`
5. **清理**：`_unbindEvent()` 根据是否有 `_baseLayer`/`_tileset` 重置 `splitPosition` 到 0 或 1

### 5.8 无障碍与国际化注意事项

- **国际化**：LocationBar 的文本（"经度"、"纬度"、"海拔"、"视角"、"视高"）为中文硬编码；ContextMenu 默认项（"飞到默认位置"、"取消飞行"）为中文硬编码。未来可通过 `DEFAULT_MENU` setter 替换。
- **无 ARIA 属性**：当前 Widget 未实现 WAI-ARIA 无障碍属性。

---

## 6. File Inventory

### 6.1 Source Files

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/modules/widget/Widget.js` | 160 | **基类** — 生命周期管理、类型注册 |
| `src/modules/widget/WidgetType.js` | 7 | 类型枚举容器（运行时填充） |
| `src/modules/widget/index.js` | 35 | **工厂函数** `createWidgets()` |
| `src/modules/widget/type/Compass.js` | 455 | 导航罗盘控件 |
| `src/modules/widget/type/ZoomController.js` | 192 | 缩放控制器 |
| `src/modules/widget/type/LocationBar.js` | 144 | 位置信息栏 |
| `src/modules/widget/type/DistanceLegend.js` | 135 | 比例尺控件 |
| `src/modules/widget/type/HawkeyeMap.js` | 129 | 鹰眼图控件 |
| `src/modules/widget/type/Popup.js` | 154 | 信息弹出框 |
| `src/modules/widget/type/Tooltip.js` | 71 | 悬浮提示 |
| `src/modules/widget/type/ContextMenu.js` | 297 | 右键上下文菜单 |
| `src/modules/widget/type/MapSwitch.js` | 99 | 底图切换器 |
| `src/modules/widget/type/MapSplit.js` | 132 | 底图分屏滑块 |
| `src/modules/widget/type/TilesetSplit.js` | 132 | 3D Tileset 分屏滑块 |
| `src/modules/widget/type/SceneSplit.js` | 146 | 场景级分屏滑块 |
| `src/modules/widget/type/LoadingMask.js` | 56 | 加载遮罩 |
| **合计** | **2,344** | |

### 6.2 Related External Files

| 文件 | 关系 |
|------|------|
| `src/modules/viewer/Viewer.js` | 调用 `createWidgets()` 并 `_use()` 注册所有 Widget |
| `src/modules/state/State.js` | Widget 的状态常量（INITIALIZED / INSTALLED / ENABLED / DISABLED） |
| `src/modules/event/` | Widget 订阅的鼠标事件 (`MouseEventType`) 和场景事件 (`SceneEventType`) |
| `src/modules/utils/DomUtil.js` | DOM 创建、CSS 类管理等工具函数 |
| `src/modules/icons/index.js` | SVG 图标字符串（compass outer/inner/rotation-marker, increase/decrease/refresh, splitter, loading 动画等） |

### 6.3 CSS / Style 相关

Widget 的样式由全局 CSS（`src/assets/css/` 或构建产出的 `dc.min.css`）定义，使用 `.widget` 和 `.viewer-widgets` 作为作用域选择器。关键 CSS 类名：

| CSS 选择器 | 对应 Widget |
|-----------|-------------|
| `.widget.compass` | Compass |
| `.widget.zoom-controller` | ZoomController |
| `.widget.location-bar` | LocationBar |
| `.widget.distance-legend` | DistanceLegend |
| `.widget.hawkeye-map` | HawkeyeMap |
| `.widget.popup` | Popup |
| `.widget.tool-tip` | Tooltip |
| `.widget.context-menu` | ContextMenu |
| `.widget.map-switch` | MapSwitch |
| `.widget.slider` | MapSplit / TilesetSplit / SceneSplit |
| `.widget.loading-mask` | LoadingMask |

---

## 7. FR-013 Cross-Reference Matrix

| 功能需求 | 实现文件 | 核心方法 | 验证方式 |
|----------|----------|----------|----------|
| FR-013-01-01 ~ 01-08 | `Widget.js` | `install()`, `enable` setter, `_enableHook()`, `_mountContent()`, `_bindEvent()`, `_unbindEvent()` | 单元测试 / 生命周期断言 |
| FR-013-02-01 ~ 02-05 | `Compass.js` | `_mountContent()`, `_postRenderHandler()`, `_handleMouseDown()`, `_handleDoubleClick()`, `_getCameraFocus()` | 视觉测试 / 交互测试 |
| FR-013-03-01 ~ 03-04 | `ZoomController.js` | `_mountContent()`, `_zoomIn()`, `_zoomOut()`, `_refresh()`, `_getCameraFocus()`, `_getCameraPosition()` | 视觉测试 / 交互测试 |
| FR-013-04-01 ~ 04-06 | `LocationBar.js` | `_mountContent()`, `_onMove()`, `_onCameraChanged()`, `_onPostUpdate()` | 视觉测试 / 数据断言 |
| FR-013-05-01 ~ 05-05 | `DistanceLegend.js` | `_mountContent()`, `_updateContent()` | 视觉测试 / 比例尺数值断言 |
| FR-013-06-01 ~ 06-04 | `HawkeyeMap.js` | `_mountContent()`, `_syncMap()`, `addBaseLayer()` | 视觉测试 / 同步验证 |
| FR-013-07-01 ~ 07-06 | `Popup.js` | `setPosition()`, `setContent()`, `showAt()`, `_updateWindowCoord()`, `setWrapper()` | 单元测试 / 视觉测试 |
| FR-013-08-01 ~ 08-03 | `Tooltip.js` | `showAt()`, `_updateWindowCoord()` | 单元测试 |
| FR-013-09-01 ~ 09-08 | `ContextMenu.js` | `_onRightClick()`, `_onClick()`, `_mountMenu()`, `_addMenuItem()`, `_updateWindowCoord()` | 交互测试 / 场景拾取验证 |
| FR-013-10-01 ~ 10-05 | `MapSwitch.js` | `addMap()`, `_addItem()`, `_installHook()` | 视觉测试 / 交互测试 |
| FR-013-11-01 ~ 11-07 | `MapSplit.js`, `TilesetSplit.js`, `SceneSplit.js` | `_mountContent()`, `_moveHandler()`, `addBaseLayer()`, `addTileset()`, `_bindEvent()`, `_unbindEvent()` | 交互测试 / splitPosition 验证 |
| FR-013-12-01 ~ 12-03 | `LoadingMask.js` | `_mountContent()` | 视觉测试 |
