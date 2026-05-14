# 013 — Widget UI Module Specification (spec.md)

> Module: 013-widget-ui
> Project: DC-SDK v5.0.0
> Status: Implemented
> Generated: 2026-05-14
> Template: spec.md v1.0

---

## 1. Module Overview

### 1.1 Purpose

Widget UI 模块是 DC-SDK 的**预置交互控件集合**。它为三维地球场景提供一组开箱即用的 DOM 覆盖层（overlay）控件，涵盖场景导航、状态信息、空间数据提示、底图切换、加载反馈等常见交互需求。所有 Widget 均注册到 Viewer 实例的生命周期中，通过统一的 `enable` 开关控制显隐。

### 1.2 Problems Solved

- **场景导航控件缺失**：Cesium 原生不提供可视化罗盘、缩放按钮等导航 UI；Compass 和 ZoomController 填补了这一空白。
- **运行时状态可视化**：开发者需要实时查看鼠标坐标、相机高度、FPS 等运行信息；LocationBar 和 DistanceLegend 提供了零配置的状态显示。
- **空间数据交互反馈**：点击/悬停地图要素时需要弹出信息框、右键菜单、悬浮提示；Popup、Tooltip、ContextMenu 提供了标准化的交互反馈机制。
- **多底图视觉对比**：在切换或对比不同底图/瓦片集时需要分屏效果；MapSplit、TilesetSplit、SceneSplit 提供了可拖拽的对比滑块。
- **加载状态与初始化引导**：场景加载期间需要 LoadingMask 防止用户误操作，HawkeyeMap 提供鹰眼全局定位，MapSwitch 让用户自由切换底图。

### 1.3 Scope

本模块涵盖以下预置控件：

| 控件 | 英文 Key | 分类 |
|------|----------|------|
| 导航罗盘 | compass | 场景导航 |
| 缩放控制器 | zoom_controller | 场景导航 |
| 位置信息栏 | location_bar | 状态信息 |
| 比例尺 | distance_legend | 状态信息 |
| 鹰眼图 | hawkeye_map | 导航辅助 |
| 弹出信息框 | popup | 要素交互 |
| 悬浮提示 | tooltip | 要素交互 |
| 右键菜单 | contextmenu | 要素交互 |
| 底图切换器 | map_switch | 底图控制 |
| 底图分屏 | map_split | 底图对比 |
| 瓦片集分屏 | tileset_split | 数据对比 |
| 场景分屏 | scene_split | 数据对比 |
| 加载遮罩 | loading_mask | 状态反馈 |

本模块**不涵盖**：测量工具、绘图工具（属于 011-interaction-tools）；动画/特效控件（属于 010-animation-effect）；Overlay HTML 容器（属于 006-overlay-dynamic）。

---

## 2. User Stories

### US-013-01: 使用罗盘旋转场景
As a developer, I can 在页面中显示一个导航罗盘，通过拖拽罗盘外环可以旋转场景视角、拖拽内圈可以倾斜相机、双击罗盘可以复位到当前聚焦点，MUST 在 Scene3D 模式下正常工作。

### US-013-02: 使用缩放控件
As a developer, I can 通过点击缩放按钮放大或缩小场景视角，并通过刷新按钮复位到默认视角，MUST 在 Scene3D、Scene2D 和 ColumbusView 模式下均正常工作。

### US-013-03: 查看鼠标位置和相机状态
As a developer, I can 在页面底部实时查看鼠标所在位置的经纬度、海拔、当前相机的俯仰角/视高、以及场景的 FPS 和帧耗时，SHOULD 以 300ms 为间隔节流更新。

### US-013-04: 查看比例尺
As a developer, I can 在场景中看到一个自动适配当前缩放级别的比例尺，SHOULD 在相机移动时以 250ms 间隔更新，MUST 基于椭球面距离计算。

### US-013-05: 使用鹰眼图
As a developer, I can 在页面角落看到一个 2D 缩略地图（鹰眼图），该图同步主相机的视角中心位置，SHOULD 支持添加自定义底图图层。

### US-013-06: 显示弹出信息框
As a developer, I can 在指定三维坐标位置显示一个带有自定义内容的信息弹出框，SHOULD 支持配置弹出框的锚点方向（topleft / topright / bottomleft / bottomright）和自定义 CSS 类名。

### US-013-07: 显示悬浮提示
As a developer, I can 跟随鼠标位置显示一个轻量级的悬浮提示，MUST 支持通过 `showAt(position, content)` 方法动态更新位置和内容。

### US-013-08: 使用右键上下文菜单
As a developer, I can 在地图上右键调出上下文菜单，MUST 包含"飞到默认位置"和"取消飞行"两个默认项，SHOULD 支持 Overlay 对象注册自定义菜单项，MUST 在右键点击时提供点击位置的三维坐标和场景拾取结果。

### US-013-09: 切换底图
As a developer, I can 通过一个缩略图切换器在多个底图之间切换，SHOULD 支持鼠标悬停展开显示所有可选底图，MUST 点击后调用 Viewer 的 `changeBaseLayer` 方法切换。

### US-013-10: 底图分屏对比
As a developer, I can 通过一个可拖拽的垂直滑块将两个底图左右分屏显示，MUST 支持为滑块左右两侧设置不同的底图图层及 splitDirection。

### US-013-11: 3D 瓦片集分屏对比
As a developer, I can 通过一个可拖拽的垂直滑块对比同一场景中 3D Tileset 的左右分屏效果，MUST 支持通过 `addTileset()` 方式添加多个瓦片集。

### US-013-12: 场景分屏
As a developer, I can 通过一个可拖拽的垂直滑块同时对比底图和 3D 瓦片集的分屏效果，SHOULD 支持分别设置左侧底图和右侧 3D Tileset。

### US-013-13: 显示/隐藏加载遮罩
As a developer, I can 在场景加载期间显示一个全屏加载遮罩动画，通过切换 `enable` 属性控制显示与隐藏，MUST 在启用时阻止用户对场景的误操作。

---

## 3. Functional Requirements

### FR-013-01: Widget 生命周期

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-01-01 | Widget MUST 通过 `install(viewer)` 注册到 Viewer 实例，安装后状态变为 `INSTALLED` | P0 |
| FR-013-01-02 | Widget MUST 通过 `enable` 属性的 `true`/`false` 切换创建/销毁 DOM 和绑定/解绑事件 | P0 |
| FR-013-01-03 | 启用 Widget 时，其 `_wrapper` 元素 MUST 被添加到 `viewer.widgetContainer` 中 | P0 |
| FR-013-01-04 | 每个 Widget 的 `type` 属性 MUST 返回注册的类型标识符 | P0 |
| FR-013-01-05 | Widget 的 `_installHook()` 方法 MUST 将自身暴露为 `viewer.<widgetKey>` 的只读属性 | P0 |
| FR-013-01-06 | Widget 的 `_enableHook()` 方法 MUST 在启用时调用 `_mountContent()` 和 `_bindEvent()`，禁用时调用 `_unbindEvent()` 并从 DOM 中移除 `_wrapper` | P0 |
| FR-013-01-07 | Widget 的 `_mountContent()` SHOULD 仅在首次启用时执行一次（通过 `_ready` 标志控制） | P1 |
| FR-013-01-08 | 所有 Widget 实例 SHOULD 通过 `createWidgets()` 工厂函数统一创建，并由 Viewer 自动注册 | P1 |

### FR-013-02: Compass（导航罗盘）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-02-01 | Compass MUST 在 DOM 中渲染外环（out-ring）、内圈（gyro）和旋转标记（rotation-marker）三个 SVG 元素 | P0 |
| FR-013-02-02 | Compass MUST 监听 `SceneEventType.POST_RENDER` 事件，将外环旋转角度与相机 heading 保持同步 | P0 |
| FR-013-02-03 | Compass MUST 支持鼠标拖拽外环进行场景旋转（orbit）和拖拽内圈进行倾斜（rotate），通过距中心点的距离阈值区分两种操作 | P0 |
| FR-013-02-04 | Compass MUST 支持双击复位到当前聚焦点的最佳视角，MUST 考虑 `trackedEntity` 的存在 | P0 |
| FR-013-02-05 | Compass MUST 在 `SceneMode.MORPHING` 时忽略鼠标操作 | P0 |

### FR-013-03: ZoomController（缩放控制器）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-03-01 | ZoomController MUST 渲染放大、缩小、刷新三个按钮 | P0 |
| FR-013-03-02 | 放大/缩小操作 MUST 计算当前相机聚焦点，沿相机方向移动以模拟缩放效果 | P0 |
| FR-013-03-03 | ZoomController MUST 在 Scene3D、Scene2D 中使用不同的缩放策略（flyTo vs zoomIn/zoomOut） | P0 |
| FR-013-03-04 | 刷新按钮 MUST 调用 `camera.flyHome()` 复位到默认视角 | P0 |

### FR-013-04: LocationBar（位置信息栏）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-04-01 | LocationBar MUST 在页面底部显示四个信息区域：鼠标坐标（经度/纬度/海拔）、相机视角/视高、帧耗时（MS）、帧率（FPS） | P0 |
| FR-013-04-02 | 鼠标坐标更新 MUST 以 300ms 为间隔节流 | P0 |
| FR-013-04-03 | 相机信息更新 MUST 以 300ms 为间隔节流 | P0 |
| FR-013-04-04 | 帧耗时更新 MUST 每 200ms 计算一次平均值 | P0 |
| FR-013-04-05 | 帧率更新 MUST 每 1000ms 计算一次平均值 | P0 |
| FR-013-04-06 | LocationBar MUST 订阅 `MouseEventType.MOUSE_MOVE`、`SceneEventType.CAMERA_CHANGED`、`SceneEventType.POST_UPDATE` 三个事件 | P0 |

### FR-013-05: DistanceLegend（比例尺）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-05-01 | DistanceLegend MUST 在场景中显示当前缩放级别的比例尺，包含数值标签（m/km）和图形标尺 | P0 |
| FR-013-05-02 | 比例尺距离 MUST 基于 `EllipsoidGeodesic.surfaceDistance` 计算屏幕中心底部像素对应的椭球面距离 | P0 |
| FR-013-05-03 | 比例尺数值 MUST 从预定义的离散值集合 [1,2,3,5,10,20,30,50,...,1000000] 中选择最合适的一项 | P0 |
| FR-013-05-04 | 比例尺更新 MUST 以 250ms 为间隔节流 | P0 |
| FR-013-05-05 | 比例尺宽度上限 MUST 为 100px | P0 |

### FR-013-06: HawkeyeMap（鹰眼图）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-06-01 | HawkeyeMap MUST 在启用时创建一个独立的 `CesiumWidget` 实例作为鹰眼图，MUST 以 SCENE2D 模式显示 | P0 |
| FR-013-06-02 | 鹰眼图 MUST 禁用所有用户交互（旋转/平移/缩放/倾斜） | P0 |
| FR-013-06-03 | 鹰眼图 MUST 通过 `CAMERA_CHANGED` 事件同步主相机视角中心，`percentageChanged` MUST 设为 0.01 以触发更新 | P0 |
| FR-013-06-04 | HawkeyeMap MUST 支持通过 `addBaseLayer()` 方法添加底图图层 | P1 |

### FR-013-07: Popup（弹出信息框）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-07-01 | Popup MUST 支持通过 `setPosition(position)` 设置三维空间坐标位置，SHOULD 自动跟随场景相机变换更新屏幕位置 | P0 |
| FR-013-07-02 | Popup MUST 支持通过 `setContent(content)` 设置 HTML 字符串或 DOM 元素内容 | P0 |
| FR-013-07-03 | Popup MUST 支持通过 `showAt(position, content)` 链式调用同时设置位置和内容 | P0 |
| FR-013-07-04 | Popup MUST 支持配置锚点对齐方向：`topleft`、`topright`、`bottomleft`、`bottomright`（默认居上居中） | P1 |
| FR-013-07-05 | Popup MUST 支持 `config.customClass` 自定义 CSS 类名 | P1 |
| FR-013-07-06 | Popup MUST 支持通过 `setWrapper(wrapper)` 替换默认的 DOM 容器元素 | P1 |

### FR-013-08: Tooltip（悬浮提示）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-08-01 | Tooltip MUST 在启用时跟随指定的屏幕坐标位置显示提示内容 | P0 |
| FR-013-08-02 | Tooltip MUST 通过 `showAt(position, content)` 方法设置显示位置和内容 | P0 |
| FR-013-08-03 | Tooltip 的偏移量 MUST 为鼠标位置右侧 10px、垂直居中 | P0 |

### FR-013-09: ContextMenu（右键菜单）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-09-01 | ContextMenu MUST 在右键点击时显示自定义菜单列表，MUST 使用 `ScreenSpaceEventHandler` 监听 `RIGHT_CLICK` 事件 | P0 |
| FR-013-09-02 | ContextMenu MUST 默认包含"飞到默认位置"和"取消飞行"两个菜单项 | P0 |
| FR-013-09-03 | ContextMenu MUST 支持 Overlay 对象通过 `overlay.contextMenu` 数组属性注入 Overlay 专属菜单项 | P0 |
| FR-013-09-04 | ContextMenu MUST 在右键点击时解析点击位置的场景拾取对象，支持 Entity、Cesium3DTileFeature、Cesium3DTileset、Primitive 四种类型 | P0 |
| FR-013-09-05 | ContextMenu MUST 在右键点击时提供 `windowPosition`、`position`（Cartesian3）、`wgs84Position`（lng/lat/alt）、`surfacePosition`、`wgs84SurfacePosition` 和 `overlay` 引用给菜单回调 | P0 |
| FR-013-09-06 | ContextMenu MUST 支持通过 `DEFAULT_MENU` setter 替换默认菜单项 | P1 |
| FR-013-09-07 | ContextMenu MUST 支持通过 `config.customClass` 自定义 CSS 类名 | P1 |
| FR-013-09-08 | ContextMenu MUST 在左键点击时自动隐藏 | P0 |

### FR-013-10: MapSwitch（底图切换器）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-10-01 | MapSwitch MUST 在启用时显示当前底图的缩略图，SHOULD 支持鼠标悬停展开显示所有可选底图 | P0 |
| FR-013-10-02 | MapSwitch MUST 通过 `addMap({iconUrl, name})` 方法添加底图项 | P0 |
| FR-013-10-03 | 点击底图缩略图 MUST 调用 `viewer.changeBaseLayer(index)` 切换底图 | P0 |
| FR-013-10-04 | 仅当添加的底图数量 > 1 时，MapSwitch MUST 显示为可见 | P0 |
| FR-013-10-05 | MapSwitch SHOULD 在安装时默认启用 | P1 |

### FR-013-11: MapSplit / TilesetSplit / SceneSplit（分屏滑块）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-11-01 | 分屏控件 MUST 渲染一个可拖拽的垂直滑块，初始位置为 50%（左右等分） | P0 |
| FR-013-11-02 | 分屏控件 MUST 使用 `ScreenSpaceEventHandler` 监听滑块上的鼠标拖拽/触摸拖拽事件 | P0 |
| FR-013-11-03 | 滑块拖拽 MUST 同步更新 `scene.splitPosition` 和滑块 DOM 元素的 `left` 样式 | P0 |
| FR-013-11-04 | MapSplit MUST 支持通过 `addBaseLayer(layer, splitDirection)` 添加分屏底图并设置其 splitDirection | P0 |
| FR-013-11-05 | TilesetSplit MUST 支持通过 `addTileset(tileset)` 添加分屏 3D Tileset | P0 |
| FR-013-11-06 | SceneSplit MUST 同时支持 `addTileset(tileset)` 和 `addBaseLayer(baseLayer)` | P0 |
| FR-013-11-07 | 禁用分屏控件时，MUST 将 `scene.splitPosition` 重置到对应方向的最边缘（0 或 1） | P0 |

### FR-013-12: LoadingMask（加载遮罩）

| ID | 描述 | 优先级 |
|----|------|--------|
| FR-013-12-01 | LoadingMask MUST 在启用时显示一个全屏遮罩层，包含 5 个旋转的圆点加载动画 | P0 |
| FR-013-12-02 | LoadingMask MUST 通过切换 `enable` 属性控制显示和隐藏 | P0 |
| FR-013-12-03 | LoadingMask MUST 不绑定任何事件，纯视觉反馈 | P0 |

---

## 4. Key Entities

### 4.1 Widget（抽象基类）

所有 UI 控件的抽象基类，定义控件的生命周期管理接口。控件实例持有对 Viewer 的引用，通过 `_wrapper`（DOM 元素）渲染内容，通过 `enable` 属性控制启停。

- **关键属性**：`_viewer`、`_enable`、`_wrapper`、`_ready`、`_state`
- **关键方法**：`install(viewer)`、`setContent(content)`、`setWrapper(wrapper)`、`hide()`、`_mountContent()`、`_bindEvent()`、`_unbindEvent()`、`_enableHook()`、`_updateWindowCoord(windowCoord)`
- **注册机制**：`Widget.registerType(type)` → `WidgetType` 枚举；`type` getter → `Widget.getWidgetType(type)`

### 4.2 Compass（导航罗盘）

场景视角控制器。将相机的 heading 角度映射为外环旋转角度，支持拖拽旋转和倾斜操作，双击复位相机。

### 4.3 ZoomController（缩放控制器）

缩放功能按钮组。提供放大、缩小、刷新三个按钮，通过计算相机聚焦点沿视线方向移动实现缩放。

### 4.4 LocationBar（位置信息栏）

底部信息栏。实时显示鼠标经纬度/海拔、相机视角/视高、帧率（FPS）和帧耗时（MS）。通过事件驱动更新。

### 4.5 DistanceLegend（比例尺）

动态比例尺。基于椭球面距离计算屏幕底部的可视距离范围，选取最合适的刻度值显示。

### 4.6 HawkeyeMap（鹰眼图）

小地图控件。内嵌独立的 CesiumWidget（2D 模式），跟随主相机视角中心，提供全局方位感知。

### 4.7 Popup（弹出信息框）

可定位的弹出信息容器。绑定三维空间坐标位置，跟随相机变换自动更新屏幕坐标。支持自定义对齐方向和样式。

### 4.8 Tooltip（悬浮提示）

轻量级提示工具。跟随屏幕坐标显示文字或 HTML 内容，通常用于鼠标悬停时的信息展示。

### 4.9 ContextMenu（右键上下文菜单）

场景右键菜单。支持默认菜单项和 Overlay 专属菜单。在右键点击时解析场景拾取结果，向菜单回调提供丰富的上下文信息（坐标、Overlay 引用等）。

### 4.10 MapSwitch（底图切换器）

底图快速切换器。以缩略图形式展示可用底图列表，鼠标悬停展开，点击切换。

### 4.11 MapSplit / TilesetSplit / SceneSplit（分屏滑块组）

三个功能相近的分屏对比控件，共享相同的交互机制（拖拽滑块、Cesium splitPosition），分别针对底图、3D Tileset、以及场景级对比场景。

### 4.12 LoadingMask（加载遮罩）

全屏加载动画遮罩。纯视觉反馈控件，不绑定交互事件。

---

## 5. Acceptance Scenarios

### AS-013-01: 控件默认注册

**Given** 一个通过 DC-SDK 初始化的 Viewer 实例
**When** 实例化完成后
**Then** 所有 13 个 Widget 实例 MUST 已通过 `_use()` 注册到 Viewer
**And** 每个 Widget 的 `install()` 方法 MUST 已被调用，状态为 `INSTALLED`
**And** 每个 Widget MUST 暴露为 `viewer.<widgetKey>` 属性

### AS-013-02: 控件启用/禁用生命周期

**Given** 一个已注册的 Widget
**When** 设置 `widget.enable = true`
**Then** Widget 的 `_wrapper` MUST 被添加到 `viewer.widgetContainer`
**And** 对应事件监听 MUST 已绑定
**And** `widget.state` MUST 为 `ENABLED`
**When** 设置 `widget.enable = false`
**Then** Widget 的 `_wrapper` MUST 从 `viewer.widgetContainer` 中移除
**And** 对应事件监听 MUST 已解绑
**And** `widget.state` MUST 为 `DISABLED`

### AS-013-03: 导航控件交互

**Given** 一个启用 Compass 和 ZoomController 的场景
**When** 用户拖拽 Compass 外环
**Then** 场景相机 MUST 围绕聚焦点旋转，外环角度同步更新
**When** 用户双击 Compass
**Then** 相机 MUST 飞行到当前聚焦点的最佳视角位置
**When** 用户点击 ZoomController 的放大/缩小按钮
**Then** 相机 MUST 沿视线方向前进/后退
**When** 用户点击刷新按钮
**Then** 相机 MUST 复位到默认视角（flyHome）

### AS-013-04: 信息展示控件

**Given** 一个启用了 LocationBar 和 DistanceLegend 的场景
**When** 鼠标在场景中移动
**Then** LocationBar 的经纬度/海拔信息 SHOULD 在 300ms 内更新
**When** 相机视角变化
**Then** LocationBar 的视角/视高 SHOULD 在 300ms 内更新
**And** DistanceLegend 的比例尺 SHOULD 在 250ms 内更新
**Then** LocationBar 的 FPS 和 MS 信息 MUST 持续更新

### AS-013-05: 鹰眼图同步

**Given** 一个启用 HawkeyeMap 的场景
**When** 主相机视角发生变化（平移/缩放/旋转）
**Then** 鹰眼图中的 2D 相机 MUST 同步到主相机的视角中心位置
**And** 鹰眼图 MUST 禁止用户交互操作（平移/缩放等）

### AS-013-06: 弹出信息框与提示

**Given** 一个启用了 Popup 和 Tooltip 的场景
**When** 调用 `popup.showAt(cartesianPosition, htmlContent)`
**Then** 页面 MUST 在对应三维位置的屏幕坐标处显示弹出框
**And** 相机移动时弹出框位置 MUST 实时更新
**When** 调用 `tooltip.showAt(windowCoord, content)`
**Then** 页面 MUST 在指定屏幕坐标处显示提示文本

### AS-013-07: 右键上下文菜单

**Given** 一个启用了 ContextMenu 的场景
**When** 用户在地图上右键点击
**Then** ContextMenu MUST 在点击位置显示菜单
**And** 菜单 MUST 包含"飞到默认位置"和"取消飞行"
**And** 如果点击位置有 Overlay，MUST 包含 Overlay 注册的自定义菜单项
**When** 用户点击菜单项
**Then** 对应的回调函数 MUST 被调用，并传递坐标/Overlay 等上下文信息
**And** 菜单 MUST 自动隐藏
**When** 用户左键点击
**Then** 菜单 MUST 自动隐藏

### AS-013-08: 分屏对比

**Given** 一个启用 MapSplit 的场景
**When** 调用 `mapSplit.addBaseLayer(layer, 1)`
**Then** 场景 MUST 被 splitPosition 分割
**And** 右侧显示新添加的底图
**When** 用户拖拽滑块
**Then** `scene.splitPosition` MUST 同步变化
**And** 滑块 DOM 位置 MUST 同步变化
**When** 禁用 MapSplit
**Then** `scene.splitPosition` MUST 根据 `baseLayer.splitDirection` 重置到 0 或 1

### AS-013-09: 加载遮罩

**Given** 一个启用了 LoadingMask 的场景
**When** 设置 `loadingMask.enable = true`
**Then** 全屏遮罩层 MUST 显示在场景上方，包含旋转加载动画
**When** 设置 `loadingMask.enable = false`
**Then** 遮罩层 MUST 从场景中移除

### AS-013-10: 底图切换

**Given** 一个启用了 MapSwitch 的场景
**When** 调用 `mapSwitch.addMap({iconUrl, name})` 添加至少两个底图
**Then** MapSwitch MUST 显示为可见
**And** 每个底图的缩略图 MUST 显示在切换器中
**When** 用户点击某个底图缩略图
**Then** `viewer.changeBaseLayer(index)` MUST 被调用切换到底图
