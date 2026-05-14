# 001 — Core Viewer Module Specification (spec.md)

> Module: 001-core-viewer
> Project: DC-SDK v5.0.0
> Status: Implemented
> Generated: 2026-05-14
> Template: spec.md v1.0

---

## 1. Module Overview

### 1.1 Purpose

Core Viewer 模块是 DC-SDK 的**核心入口与运行时容器**。它封装了三维地球场景的初始化、生命周期管理和高层编排能力，为上层所有 Layer、Overlay、Widget、Tool、Effect 等子系统提供统一的宿主环境。开发者只需提供一个 DOM 容器和配置项，即可在页面中创建完整的 WebGIS 应用。

### 1.2 Problems Solved

- **Cesium API 的复杂性屏蔽**：Cesium 原生 API 需要开发者手动协调 CesiumWidget、Scene、Camera、DataSourceCollection 等多个底层对象；Viewer 将其统一封装在一个对象中。
- **事件系统的统一入口**：鼠标交互、场景生命周期、相机变化等事件在 Cesium 中分散在不同对象上；Viewer 将其归集为一致的 Event publish/subscribe 机制。
- **组件生命周期编排**：Widget、Tool、Layer、Effect 等子系统的创建、注册、销毁时序需要在运行时统一管理。
- **坐标数据的通用表示**：三维 GIS 开发中坐标格式繁多（WGS84、GCJ02、BD09、Cartesian、Cartographic、Window 坐标），Position 实体提供统一的抽象层。
- **跨模块配置共享**：全局参数（如 Cesium 静态资源 baseUrl）需要一种跨模块的只读/读写机制。

### 1.3 Scope

本模块涵盖以下功能领域：

| 领域 | 范围 |
|------|------|
| Viewer 初始化与销毁 | 容器校验、CesiumWidget 实例化、默认参数注入 |
| 场景配置（Option） | 地球/大气/相机/阴影/抗锯齿等场景参数的设置 |
| 相机控制 | 俯仰角范围限制、鼠标交互模式切换（左中/左右） |
| 事件系统 | 鼠标事件、Viewer 事件、Scene 事件、Layer 事件、Overlay 事件 |
| 坐标系统 | Position 实体、坐标系转换、坐标解析 |
| 图层注册 | LayerGroup / Layer 的添加、移除、查找、遍历 |
| 相机飞行/缩放 | 飞到指定位置、飞到指定包围盒 |
| 基图切换 | 底图图层选择器 |
| 场景导出 | 导出当前场景为 PNG 图片 |
| 插件注册 | 通过 `_use()` 安装 Widget 和 Tool 插件 |

---

## 2. User Stories

### US-001: 初始化三维场景
As a developer, I can 通过传入一个 DOM 容器 ID 和可选的配置项来初始化一个三维地球场景，MUST 在页面中立即渲染出交互式 3D 地球。

### US-002: 配置场景参数
As a developer, I can 在初始化时或运行时设置场景参数（如大气、阴影、抗锯齿、垂直夸张等），SHOULD 通过统一的 `setOptions` API 完成配置。

### US-003: 切换鼠标交互模式
As a developer, I can 切换相机的鼠标交互模式（左中模式、左右模式），以适配不同用户的操作习惯。

### US-004: 限制相机俯仰角
As a developer, I can 设置相机的俯仰角范围（最小/最大角度），以防止相机翻转至地底或超出合理视角。

### US-005: 订阅鼠标交互事件
As a developer, I can 订阅鼠标点击、移动、滚轮等事件，MUST 能够获取事件目标（Overlay / Layer / Feature）的完整信息。

### US-006: 订阅场景生命周期事件
As a developer, I can 订阅相机移动结束、场景渲染前后、时钟滴答等场景事件，以在特定时机执行自定义逻辑。

### US-007: 使用统一的坐标实体
As a developer, I can 使用 Position 实体统一表示经纬度/高度/姿态信息，MUST 支持从字符串、数组、对象等格式解析。

### US-008: 坐标系统转换
As a developer, I can 在 WGS84、Cartesian3、Cartographic、Web Mercator、Window 坐标之间自由转换，SHOULD 支持中国区域坐标偏移（GCJ-02、BD-09）。

### US-009: 添加/移除图层
As a developer, I can 向 Viewer 添加图层或图层组，MUST 支持通过 ID 查找、遍历、检查图层是否存在。

### US-010: 相机飞行与缩放
As a developer, I can 控制相机飞到指定位置或包围盒，SHOULD 支持设置飞行时长、朝向角和完成回调。

### US-011: 导出场景截图
As a developer, I can 将当前场景导出为 PNG 图片，SHOULD 支持自定义文件名。

### US-012: 销毁场景
As a developer, I can 销毁 Viewer 实例以释放资源，MUST 清理所有图层、Widget 和 DOM 容器。

### US-013: 配置 Cesium 静态资源路径
As a developer, I can 在应用启动时配置 Cesium 静态资源（Workers/Assets/ThirdParty）的 base URL，以确保 CDN 或自定义部署路径正确。

---

## 3. Functional Requirements

### FR-001: Viewer 初始化

- **FR-001-001** — Viewer 初始化时 MUST 校验容器参数，若为空或无效 DOM ID 则抛出异常。
- **FR-001-002** — Viewer 初始化时 MUST 为字符串容器 ID 自动拼接 Cesium 的 `buildModuleUrl` base URL（通过全局参数 `baseUrl`）。
- **FR-001-003** — Viewer 初始化时 MUST 创建 `CesiumWidget` 实例作为底层委托对象（delegate），并设置默认选项（禁用默认底图、启用动画、创建独立的 credit 容器）。
- **FR-001-004** — Viewer 初始化后 MUST 自动注册全局鼠标事件系统、Viewer 事件系统和 Scene 事件系统。
- **FR-001-005** — Viewer 初始化后 MUST 自动创建 viewer-option 和 camera-option 管理器。
- **FR-001-006** — Viewer 初始化后 MUST 自动创建 Widget 容器和 Layer 容器 DOM 节点。
- **FR-001-007** — Viewer 初始化后 MUST 自动实例化默认 Widget 和 Tool 插件并注册。

### FR-002: 配置管理

- **FR-002-001** — Viewer MUST 暴露 `setOptions(options)` 方法，可设置以下类别的配置：
  - Viewer 全局（shadows、resolutionScale）
  - Canvas（tabIndex）
  - Scene（skyAtmosphere、sun、moon、fxaa、msaaSamples、verticalExaggeration）
  - SkyBox（show、sources、offsetAngle）
  - Globe（show、baseColor、tileCacheSize、preloadSiblings、translucency、filterColor）
  - CameraController（enableInputs、enableRotate、enableTilt、enableZoom、minimumZoomDistance、maximumZoomDistance）
- **FR-002-002** — 配置设置 MUST 支持链式调用，返回 Viewer 实例。
- **FR-002-003** — 配置项 MUST 与原值进行合并（merge），而非完全替换。

### FR-003: 相机控制

- **FR-003-001** — Viewer MUST 暴露 `setPitchRange(min, max)` 方法，限制相机的俯仰角范围。该方法 SHOULD 仅在 SCENE3D 模式下生效。
- **FR-003-002** — Viewer MUST 暴露 `changeMouseMode(mouseMode)` 方法，支持两种模式：
  - `0`（LEFT_MIDDLE）：左键拖动平移，中键倾斜，右键缩放
  - `1`（LEFT_RIGHT）：左键拖动平移，右键倾斜，滚轮缩放
- **FR-003-003** — 鼠标模式切换 MUST 同步更新 `screenSpaceCameraController` 的 `tiltEventTypes` 和 `zoomEventTypes`。

### FR-004: 事件系统

- **FR-004-001** — 事件系统 MUST 提供 `on(type, callback, context)` 方法用于订阅事件，返回值 SHOULD 是一个可用于取消订阅的移除函数。
- **FR-004-002** — 事件系统 MUST 提供 `once(type, callback, context)` 方法用于一次性订阅，触发后自动取消订阅。
- **FR-004-003** — 事件系统 MUST 提供 `off(type, callback, context)` 方法用于取消订阅，返回布尔值表示是否成功。
- **FR-004-004** — 事件系统 MUST 提供 `fire(type, params)` 方法用于触发事件。
- **FR-004-005** — 鼠标事件 MUST 支持以下类型：`LEFT_DOWN`、`LEFT_UP`、`CLICK`、`RIGHT_DOWN`、`RIGHT_UP`、`RIGHT_CLICK`、`DB_CLICK`、`MOUSE_MOVE`、`WHEEL`、`MOUSE_OVER`、`MOUSE_OUT`。
- **FR-004-006** — Scene 事件 MUST 支持以下类型：`CAMERA_MOVE_END`、`CAMERA_CHANGED`、`PRE_UPDATE`、`POST_UPDATE`、`PRE_RENDER`、`POST_RENDER`、`MORPH_COMPLETE`、`CLOCK_TICK`、`RENDER_ERROR`。
- **FR-004-007** — Viewer 事件 MUST 除鼠标事件外还支持：`ADD_LAYER`、`REMOVE_LAYER`、`ADD_EFFECT`、`REMOVE_EFFECT`。
- **FR-004-008** — Layer 事件 MUST 支持：`ADD`、`REMOVE`、`LEFT_DOWN`、`LEFT_UP`、`CLICK` 等。
- **FR-004-009** — Overlay 事件 MUST 支持：`ADD`、`REMOVE`、鼠标事件、`MOUSE_OVER`、`MOUSE_OUT`、`POSITION_UPDATE`。
- **FR-004-010** — 鼠标事件的事件对象 MUST 包含：`windowPosition`、`position`（Cartesian3）、`wgs84Position`、`surfacePosition`、`wgs84SurfacePosition`、`target`（场景拾取对象）。
- **FR-004-011** — 鼠标事件处理 MUST 支持事件冒泡层级：Overlay → Layer → Viewer。若下层事件已被处理且未启用 `enableEventPropagation`，则停止冒泡。
- **FR-004-012** — 鼠标事件 MUST 支持 Drill Pick（穿透拾取），对开启了 `allowDrillPicking` 的 Overlay 自动向上冒泡。

### FR-005: 坐标系统

- **FR-005-001** — `Position` 实体 MUST 包含 6 个属性：`lng`（经度）、`lat`（纬度）、`alt`（高度）、`heading`（朝向）、`pitch`（俯仰）、`roll`（翻滚）。
- **FR-005-002** — `Position` MUST 支持以下创建方式：
  - `new Position(lng, lat, alt, heading, pitch, roll)` — 构造函数
  - `Position.fromArray(arr)` — 从数组创建
  - `Position.fromString(str)` — 从逗号分隔字符串创建
  - `Position.fromObject(obj)` — 从对象创建
  - `Position.deserialize(valStr)` — 从 JSON 字符串反序列化
- **FR-005-003** — `Position` MUST 支持以下实例方法：`serialize()`、`clone()`、`distance(target)`、`toArray()`、`toString()`、`toObject()`。
- **FR-005-004** — `distance()` 方法 MUST 返回两个 Position 之间的空间直线距离（单位为米）。
- **FR-005-005** — `Parse.parsePosition(position)` MUST 支持从 string、Array、Object、Position、Cartesian3、Cartographic 六种输入格式自动解析为 Position 实体。
- **FR-005-006** — `Parse.parsePositions(positions)` MUST 支持分号分隔的字符串和数组输入，解析为 Position 数组。

### FR-006: 坐标转换

- **FR-006-001** — `Transform` MUST 支持以下坐标系之间的转换：
  - Cartesian3 ↔ WGS84（Position）
  - Cartographic ↔ WGS84（Position）
  - WGS84 ↔ Web Mercator
  - Window（屏幕坐标） ↔ WGS84
  - Cartesian 数组 ↔ WGS84 数组
- **FR-006-002** — `CoordTransform` MUST 支持中国区域坐标偏移转换：
  - WGS-84 ↔ GCJ-02（火星坐标系）
  - GCJ-02 ↔ BD-09（百度坐标系）
  - BD-09 ↔ GCJ-02
- **FR-006-003** — `CoordTransform` 的转换函数 MUST 对中国境外坐标（经度 < 73.66 或 > 135.05，纬度 < 3.86 或 > 53.55）不做偏移处理。

### FR-007: 场景模式切换

- **FR-007-001** — Viewer MUST 支持三种场景模式的切换：2D（2）、2.5D（2.5，Columbus View）、3D（3）。
- **FR-007-002** — 场景模式切换 MUST 支持指定渐变时长（duration）。

### FR-008: 图层管理

- **FR-008-001** — Viewer MUST 提供 `addLayer(layer)`、`removeLayer(layer)`、`hasLayer(layer)`、`getLayer(id)`、`getLayers()`、`eachLayer(method, context)` 方法管理图层。
- **FR-008-002** — Viewer MUST 提供 `addLayerGroup(layerGroup)`、`removeLayerGroup(layerGroup)`、`getLayerGroup(id)` 方法管理图层组。
- **FR-008-003** — 添加图层时 MUST 触发 `LayerEventType.ADD` 事件；移除时 MUST 触发 `LayerEventType.REMOVE` 事件。
- **FR-008-004** — 添加 / 移除图层组时 MUST 触发 `LayerGroupEventType.ADD` / `REMOVE` 事件。

### FR-009: 基图管理

- **FR-009-001** — Viewer MUST 提供 `addBaseLayer(baseLayer, options)` 方法添加底图影像图层。
- **FR-009-002** — Viewer MUST 提供 `changeBaseLayer(index)` 方法切换当前显示的底图。
- **FR-009-003** — Viewer MUST 提供 `getImageryLayerInfo(windowPosition)` 方法获取指定屏幕位置的影像图层信息。

### FR-010: 相机飞行与缩放

- **FR-010-001** — Viewer MUST 提供 `flyTo(target, duration)` 方法，将相机飞行到指定目标（Layer / Overlay 等）。
- **FR-010-002** — Viewer MUST 提供 `zoomTo(target)` 方法，将相机立即缩放到指定目标。
- **FR-010-003** — Viewer MUST 提供 `flyToPosition(position, completeCallback, duration)` 方法，将相机飞行到指定经纬度位置，并设置朝向角。
- **FR-010-004** — Viewer MUST 提供 `zoomToPosition(position, completeCallback)` 方法，立即缩放到指定位置。
- **FR-010-005** — Viewer MUST 提供 `flyToBounds(bounds, {heading, pitch, roll}, completeCallback, duration)` 方法，将相机飞行到指定地理范围。
- **FR-010-006** — Viewer MUST 提供 `zoomToBounds(bounds, ...)` 方法，立即缩放到指定地理范围。

### FR-011: 场景导出与工具

- **FR-011-001** — Viewer MUST 提供 `exportScene(name)` 方法，将当前场景导出为 PNG 图片并自动触发下载。
- **FR-011-002** — Viewer MUST 提供 `getOffset()` 方法，返回 Viewer 容器在页面中的偏移量。
- **FR-011-003** — Viewer MUST 提供 `resize()` 方法，通知底层的 CesiumWidget 进行尺寸调整。

### FR-012: 场景销毁

- **FR-012-001** — `destroy()` 方法 MUST 清理所有已注册的图层、销毁底层的 CesiumWidget、移除 Widget 容器和 Layer 容器的 DOM 节点。

### FR-013: 全局参数系统

- **FR-013-001** — 系统 MUST 提供 `setParam(name, value)` 和 `getParam(name)` 全局函数，用于跨模块共享配置。
- **FR-013-002** — `baseUrl` 作为预定义的全局参数 MUST 在入口初始化时被设置，默认值为 `./libs/dc-sdk/resources/`。
- **FR-013-003** — 外部库注册 MUST 通过 `registerLib(name, lib)` / `getLib(name)` 机制进行。

### FR-014: 状态管理

- **FR-014-001** — 状态常量 SHOULD 定义以下生命周期状态：`INITIALIZED`、`ADDED`、`REMOVED`、`CLEARED`、`INSTALLED`、`ENABLED`、`DISABLED`、`PLAY`、`PAUSE`、`RESTORE`。

---

## 4. Key Entities（抽象描述）

### 4.1 Viewer

核心容器，封装三维地球场景的全部生命周期。它与底层渲染引擎通过**委派模式**（Delegate Pattern）协作——Viewer 内部持有一个底层渲染对象（delegate），所有对渲染引擎的访问都通过 Viewer 的公开属性和方法进行，而非直接操作底层对象。

Viewer 的生命周期分为四个阶段：
1. **构造阶段**：校验容器、初始化 delegate、注册事件系统、创建容器 DOM、安装默认插件
2. **运行阶段**：接受配置、管理图层、处理事件、相机控制
3. **交互阶段**：响应鼠标、场景变化、时钟滴答等事件
4. **销毁阶段**：清理所有资源、移除 DOM 节点

### 4.2 Position

GIS 坐标的统一抽象实体。它封装了经纬度、高程和姿态信息，屏蔽了 Cesium 中 Cartesian3、Cartographic 等多个坐标类型的差异。

Position 支持多种创建方式（构造器、数组、字符串、对象、Cartesian3、Cartographic），并可序列化为 JSON、数组、字符串等格式。

### 4.3 Event

事件系统是一个 publish/subscribe 模式实现，支持类型化事件的注册、订阅、取消订阅和触发。事件类型按领域分为：

- **MouseEvent**：屏幕空间鼠标交互，包含完整的场景拾取信息
- **ViewerEvent**：Viewer 级别的事件（图层增删、效果增删）+ 鼠标事件
- **SceneEvent**：Cesium Scene 生命周期事件（相机、渲染、时钟）
- **LayerEvent / LayerGroupEvent**：图层/图层组的添加和移除
- **OverlayEvent**：覆盖物的鼠标交互和位置更新
- **ModelEvent / TilesetEvent**：3D 模型和 3D Tiles 的加载事件

### 4.4 Options

配置实体，分为 ViewerOption 和 CameraOption：

- **ViewerOption**：管理场景相关配置（大气、太阳、月亮、阴影、抗锯齿、SkyBox、Globe、CameraController）
- **CameraOption**：管理相机行为（俯仰角限制、鼠标交互模式）

### 4.5 Transform

坐标转换工具集，提供 WGS84、Cartesian3、Cartographic、Web Mercator、Window 坐标之间的静态转换方法。

### 4.6 CoordTransform

中国区域专用坐标转换工具集，实现 WGS-84 ←→ GCJ-02 ←→ BD-09 之间的双向转换，使用标准的火星坐标系加密算法。

### 4.7 Parse

坐标解析工具，将多种输入格式（字符串、数组、对象、Cesium 原生类型）统一解析为 Position 实体。

---

## 5. Acceptance Scenarios

### AS-001: 初始化场景（FR-001-001 ~ FR-001-007）

```
Given  一个有效的 DOM 容器 ID
When   创建新的 Viewer 实例
Then   容器内渲染出 3D 地球场景
And    鼠标事件系统、Viewer 事件系统、Scene 事件系统均已初始化
And    默认 Widget 和 Tool 已注册
```

```
Given  一个无效的 DOM 容器 ID
When   创建新的 Viewer 实例
Then   抛出 "Viewer: the container is empty" 异常
```

### AS-002: 订阅鼠标事件（FR-004-005, FR-004-010, FR-004-011）

```
Given  一个已初始化的 Viewer
When   通过 viewer.on('click', handler) 订阅点击事件
And    用户在场景中点击
Then   handler 被调用
And    事件对象包含 windowPosition、wgs84Position、target 等信息
```

### AS-003: 坐标解析（FR-005-005）

```
Given  任意形式的坐标输入（字符串 "116.3,39.9,100"、数组 [116.3,39.9,100]、对象 {lng:116.3, lat:39.9}）
When   调用 Parse.parsePosition(input)
Then   返回包含正确经纬度/高度的 Position 实例
```

### AS-004: 场景模式切换（FR-007-001）

```
Given  一个处于 3D 模式的 Viewer
When   调用 viewer.changeSceneMode(2)
Then   场景切换到 2D 模式
```

### AS-005: 相机飞行（FR-010-003）

```
Given  一个已初始化的 Viewer
When   调用 viewer.flyToPosition(new Position(116.3, 39.9, 1000))
Then   相机平滑飞行到指定位置
```

### AS-006: 场景销毁（FR-012-001）

```
Given  一个已初始化的 Viewer
When   调用 viewer.destroy()
Then   底层 CesiumWidget 被销毁
And    Widget/Layer 容器 DOM 节点被移除
And    所有图层缓存被清空
```

### AS-007: 鼠标模式切换（FR-003-002）

```
Given  一个已初始化的 Viewer
When   调用 viewer.changeMouseMode(1) 切换到左右模式
Then   右键事件被绑定为相机倾斜操作
```

### AS-008: 中国坐标偏移（FR-006-002, FR-006-003）

```
Given  一个中国境内的 WGS-84 坐标 (116.3, 39.9)
When   调用 CoordTransform.WGS84ToGCJ02(lng, lat)
Then   返回偏移后的 GCJ-02 坐标
```

---

## 6. Non-Functional Requirements

### NFR-001: 性能

- **NFR-001-001** — Viewer 初始化时间 SHOULD 不超过 500ms（在网络通畅、Cesium 资源已加载的条件下）。
- **NFR-001-002** — 鼠标事件的响应延迟 MUST 不超过 100ms。
- **NFR-001-003** — `setOptions` 方法 MUST 避免不必要的场景重渲染。

### NFR-002: 浏览器兼容性

- **NFR-002-001** — Viewer MUST 支持现代浏览器的最新两个主版本（Chrome、Firefox、Safari、Edge）。
- **NFR-002-002** — Viewer MUST 支持高 DPI（Retina）屏幕的设备像素比例适配。

### NFR-003: 可维护性

- **NFR-003-001** — 所有公开 API MUST 遵循一致的方法签名风格（返回 Viewer 实例以支持链式调用）。
- **NFR-003-002** — 配置项 MUST 采用合并（merge）而非覆写策略，以避免丢失未指定的默认值。

### NFR-004: 错误处理

- **NFR-004-001** — 容器为空的错误 MUST 在构造阶段立即抛出，而非静默失败。
- **NFR-004-002** — 坐标解析失败时 MUST 返回一个默认的 Position（0, 0, 0）而非抛出异常。

---

## 7. Assumptions & Constraints

### Assumptions

1. Cesium 库已在外部加载，Viewer 通过 `import { Cesium } from '../../libs'` 引用。
2. 所有 DOM 操作在浏览器环境中执行（不适用于 Node.js SSR）。
3. Cesium 的静态资源（Workers、Assets、ThirdParty）已部署到可访问的路径。
4. 容器 DOM 元素在 Viewer 构造前已存在于文档中。

### Constraints

1. Viewer 只支持字符串容器 ID 或 HTMLElement（虽然后者会抛出异常），不支持 CSS 选择器。
2. `position` 属性的 setter 是数字隐式转换（`+value`），不会验证数值的有效性。
3. 坐标转换假设地球椭球体为 WGS84（`Cesium.Ellipsoid.WGS84`），不支持自定义椭球体。
4. [NEEDS CLARIFICATION] `Viewer` 的构造函数中，`typeof container === 'string'` 的校验逻辑同时包含了 `container instanceof HTMLElement` 抛出的异常。但在实际代码中，`HTMLElement` 容器直接赋值给 `this._delegate`，且未调用 `CesiumWidget` 构造。此行为是否意味着 Viewer 也能接受一个已创建的 `CesiumWidget` 实例作为容器？建议确认容器参数的完整契约。
5. [NEEDS CLARIFICATION] `ViewerEvent` 的事件类型 `ViewerEventType` 继承自 `BaseMouseEventType`，表明 Viewer 本身支持鼠标事件。但 Viewer 的 `on()` 方法同时委托给 `_viewerEvent.on()` 和 `_sceneEvent.on()`。若用户通过 `viewer.on('click', ...)` 订阅，事件将同时注册到 ViewerEvent 和 SceneEvent 上。建议确认此"双路注册"是否为设计意图。
6. [NEEDS CLARIFICATION] 当前 `Viewer` 的 `container` 参数对非字符串类型的处理路径中，`typeof container !== 'string'` 的 `else` 分支将 `container` 直接作为 `CesiumWidget` 使用。但这与前面的 `HTMLElement` 校验矛盾——如果 container 是 HTMLElement，会先抛出异常。建议确认除了字符串 ID 之外，Viewer 是否预期支持直接传入 `CesiumWidget` 实例。

---

## 8. Dependencies

### Internal Dependencies（本模块依赖的其他模块）

| 模块 | 依赖关系 |
|------|----------|
| event | Viewer 创建 MouseEvent / ViewerEvent / SceneEvent 实例，Layer 和 Overlay 事件系统也构建在 Event 之上 |
| state | 各 Layer、Overlay、Widget 等实体依赖 State 常量标记生命周期 |
| option | Viewer 使用 ViewerOption 和 CameraOption 管理配置 |
| position | 作为坐标抽象实体，被所有涉及地理位置的模块依赖 |
| transform | 被 Position、Viewer、Parse 等多个实体用于坐标转换 |
| parse | 被 Viewer 的 flyToPosition 等方法用于坐标解析 |

### External Dependencies

| 依赖 | 用途 |
|------|------|
| Cesium (^1.137.0) | 底层 3D 地球渲染引擎，Viewer 的 delegate 是 CesiumWidget |

---

## 9. Open Questions

1. `Viewer` 初始化流程中的 `__cmdOut` 函数（构建时注入）在开发环境中是否需提供 mock？
2. `Viewer` 的 `enableEventPropagation` 默认为 `undefined`（falsy），是否应该默认开启事件冒泡？
3. 中国区坐标转换的边界条件（`out_of_china` 函数）使用硬编码的矩形范围，是否有必要支持自定义区域判断？

---

*End of spec.md*
