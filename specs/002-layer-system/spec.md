# DC-SDK 图层系统模块规格说明书 (spec.md)

> 模块编号: 002-layer-system
> 项目: DC-SDK v5.0.0
> 状态: Implemented (As-Built)
> 生成日期: 2026-05-14
> 对应实现: `src/modules/layer/`

---

## 1. 模块概述

图层系统是 DC-SDK 的核心数据组织模块，负责管理所有可视化数据在 3D 场景中的生命周期。它提供**统一的图层抽象层**，屏蔽了 Cesium 底层多种数据源类型（`DataSource`、`PrimitiveCollection`、`ImageryLayer`、DOM 容器等）的差异，使开发者可以通过一致的 API 操作任何类型的 GIS 数据。

### 1.1 本模块范围

- **Layer 基类**：所有图层的抽象基类，定义生命周期、事件、叠加物管理
- **17 个图层类型**：覆盖向量、栅格、3D Tiles、标绘、聚合、格网等场景
- **LayerGroup**：图层分组容器，支持层级化管理
- **LayerType 注册表**：静态类型注册与查询机制
- **Viewer 集成**：`addLayer`/`removeLayer` 等与 Core Viewer 的对接契约

### 1.2 模块边界

| 包含                              | 不包含                                    |
| --------------------------------- | ----------------------------------------- |
| Layer 基类与生命周期管理           | 具体 overlay 精灵/图元的渲染实现            |
| 17 种内置图层类型的创建与销毁       | HeatMapLayer、WindLayer、ChartLayer        |
| LayerGroup 层级容器                | (这些是独立模块，但继承自本模块的 Layer)    |
| LayerType 注册机制                 | ImageryLayerFactory (属于模块 008)         |
| 叠加物(overlay)的增删查遍历         | TerrainFactory (属于模块 008)              |
| 图层与 Viewer 的集成契约            |                                           |

---

## 2. 用户故事 (User Stories)

### 2.1 图层生命周期管理

- **US-LAYER-01**: 作为一名开发者，我可以创建任意类型的图层并添加到 Viewer 中，无需关心底层 Cesium 数据源类型的差异。
- **US-LAYER-02**: 作为一名开发者，我可以通过 `layer.show = true/false` 切换图层的可见性，而无需操作 Cesium 原生对象。
- **US-LAYER-03**: 作为一名开发者，我可以通过 `layer.remove()` 从场景中移除图层并清理所有资源。
- **US-LAYER-04**: 作为一名开发者，我可以监听图层的 `add`/`remove` 事件，以便在图层添加或移除时执行自定义逻辑。

### 2.2 叠加物管理

- **US-LAYER-05**: 作为一名开发者，我可以向图层添加一个或多个 Overlay 对象（点、线、面、标注等）。
- **US-LAYER-06**: 作为一名开发者，我可以通过 `getOverlay(id)` 或 `getOverlayById(bid)` 按 ID 查找叠加物。
- **US-LAYER-07**: 作为一名开发者，我可以按业务属性 (`getOverlaysByAttr`) 批量查询叠加物。
- **US-LAYER-08**: 作为一名开发者，我可以遍历图层中的所有叠加物并执行批量操作。
- **US-LAYER-09**: 作为一名开发者，我可以一次性清除图层中的所有叠加物。

### 2.3 图层分组

- **US-LAYER-10**: 作为一名开发者，我可以将多个图层组织到一个 LayerGroup 中。
- **US-LAYER-11**: 作为一名开发者，我可以切换整个 LayerGroup 的可见性，影响组内所有图层。
- **US-LAYER-12**: 作为一名开发者，我可以向 LayerGroup 动态添加或移除图层。

### 2.4 多类型覆盖

- **US-LAYER-13**: 作为一名开发者，我可以在同一场景中混合使用 VectorLayer、TilesetLayer、PrimitiveLayer 等不同类型的图层。
- **US-LAYER-14**: 作为一名开发者，我可以使用 GeoJsonLayer 加载 GeoJSON 文件，并将其转换为 VectorLayer 以便进一步操作。
- **US-LAYER-15**: 作为一名开发者，我可以使用 ClusterLayer 对大量点数据进行聚合显示，提升渲染性能。

---

## 3. 功能需求 (Functional Requirements)

所有需求遵循 RFC 2119 的关键词约定：**MUST**（必须）、**SHOULD**（应该）、**MAY**（可以）。

### FR-002-001: Layer 基类生命周期

- **FR-002-001.1**: Layer 基类 **MUST** 在构造时生成唯一 `_id`（UUID）和业务 `_bid`。
- **FR-002-001.2**: Layer **MUST** 维护状态机：`initialized → added ↔ removed → cleared`。
- **FR-002-001.3**: Layer 在 `_onAdd` 时 **MUST** 根据 `_delegate` 的实际类型自动路由到正确的 Cesium 容器（`primitives`、`groundPrimitives`、`imageryLayers`、`dataSources`）。
- **FR-002-001.4**: Layer 在 `_onRemove` 时 **MUST** 清理 `_cache`、从 Cesium 容器中移除 `_delegate` 并清空子元素。
- **FR-002-001.5**: Layer **SHOULD** 提供 `_addedHook` / `_removedHook` 空方法，供子类重写以实现自定义的添加/移除行为。

### FR-002-002: 图层可见性

- **FR-002-002.1**: 每个 Layer **MUST** 具有 `show` 属性，控制 `_delegate.show`。
- **FR-002-002.2**: 对于 `_delegate` 为 Promise 的图层（如 GeoJsonLayer、KmlLayer），`show` 的 setter **MUST** 在 Promise resolve 后设置 `dataSource.show`。

### FR-002-003: 叠加物管理

- **FR-002-003.1**: Layer **MUST** 提供 `addOverlay(overlay)` 和 `addOverlays(overlays)` 方法。
- **FR-002-003.2**: Layer **MUST** 使用 `_cache` 以 `overlay.overlayId` 为 key 缓存所有叠加物。
- **FR-002-003.3**: Layer **MUST** 提供 `removeOverlay(overlay)`、`getOverlay(overlayId)`、`getOverlayById(id)` 方法。
- **FR-002-003.4**: Layer **MUST** 提供 `getOverlaysByAttr(attrName, attrVal)` 按业务属性查询叠加物。
- **FR-002-003.5**: Layer **MUST** 提供 `eachOverlay(method, context)` 遍历方法。
- **FR-002-003.6**: Layer **MUST** 提供 `getOverlays()` 返回所有叠加物数组。
- **FR-002-003.7**: 添加/移除叠加物时 **SHOULD** 触发对应的 `OverlayEventType.ADD` / `OverlayEventType.REMOVE` 事件。

### FR-002-004: LayerGroup

- **FR-002-004.1**: LayerGroup **MUST** 维护一个 `_cache` 字典存储子 Layer。
- **FR-002-004.2**: LayerGroup **MUST** 提供 `addLayer(layer)`、`removeLayer(layer)`、`getLayer(id)`、`getLayers()` 方法。
- **FR-002-004.3**: LayerGroup 的 `show` 属性 **MUST** 级联应用到组内所有 Layer。
- **FR-002-004.4**: LayerGroup 添加到 Viewer 时 **MUST** 将组内所有 Layer 逐个添加到 Viewer。

### FR-002-005: 图层类型注册

- **FR-002-005.1**: `Layer.registerType(type)` **MUST** 将一个字符串类型注册到全局 `LayerType` 注册表。
- **FR-002-005.2**: `Layer.getLayerType(type)` **MUST** 从注册表中查询类型字符串。
- **FR-002-005.3**: 每个图层子类 **MUST** 在模块加载时自注册其类型。

### FR-002-006: 事件系统

- **FR-002-006.1**: Layer **MUST** 支持 `on()` / `off()` / `fire()` 三件套事件接口。
- **FR-002-006.2**: LayerEvent **MUST** 支持的事件类型包括：`add`、`remove` 以及 Cesium 鼠标事件（`leftDown`、`leftUp`、`click`、`rightDown`、`rightUp`、`rightClick`、`dbClick`）。
- **FR-002-006.3**: LayerGroupEvent **MUST** 支持 `add` 和 `remove` 事件。

### FR-002-007: 图层类型 (17 种)

系统 **MUST** 提供以下 17 种图层类型的实现：

| 编号 | 类型标识          | 类名                   | 底层委托类型              | 用途                         |
| ---- | ----------------- | ---------------------- | ------------------------- | ---------------------------- |
| 1    | `vector`          | VectorLayer            | `Cesium.CustomDataSource` | 通用矢量数据图层             |
| 2    | `tileset`         | TilesetLayer           | `Cesium.PrimitiveCollection` | 3D Tiles 数据集           |
| 3    | `primitive`       | PrimitiveLayer         | `Cesium.PrimitiveCollection` | 几何图元图层（点/标注/公告板/折线/云） |
| 4    | `raster-tile`     | RasterTileLayer        | `Cesium.ImageryLayer`     | 栅格瓦片图层                 |
| 5    | `label`           | LabelLayer             | `Cesium.CustomDataSource` | 标注图层（基于 GeoJSON）     |
| 6    | `cluster`         | ClusterLayer           | `Cesium.PrimitiveCollection` | 点聚合图层 (基于 Supercluster) |
| 7    | `dynamic`         | DynamicLayer           | `Cesium.CustomDataSource` | 动态实体图层                 |
| 8    | `geojson`         | GeoJsonLayer           | `Promise<GeoJsonDataSource>` | GeoJSON 数据加载图层      |
| 9    | `kml`             | KmlLayer               | `Promise<KmlDataSource>`  | KML 数据加载图层              |
| 10   | `czml`            | CzmlLayer              | `Promise<CzmlDataSource>` | CZML 数据加载图层             |
| 11   | `gpx`             | GpxLayer               | `Promise<KmlDataSource>`  | GPX 数据加载图层              |
| 12   | `topojson`        | TopoJsonLayer          | `Promise<GeoJsonDataSource>` | TopoJSON 数据加载图层    |
| 13   | `html`            | HtmlLayer              | `HTMLElement` (div)       | HTML DOM 图层（屏幕坐标跟随） |
| 14   | `ground_primitive`| GroundPrimitiveLayer   | `Cesium.PrimitiveCollection` | 地面图元图层              |
| 15   | `graticule`       | GraticuleLayer         | `Cesium.CustomDataSource` | 经纬网网格图层               |
| 16   | `feature_grid`    | FeatureGridLayer       | 自定义 ImageryProvider     | 瓦片级矢量特征网格           |
| 17   | `i3s`             | I3SLayer               | `Cesium.PrimitiveCollection` | I3S (Indexed 3D Scene) 图层 |

### FR-002-008: GeoJsonLayer 高级转换

- **FR-002-008.1**: GeoJsonLayer **MUST** 提供 `toVectorLayer()` 方法，将加载的实体转换为 VectorLayer。
- **FR-002-008.2**: GeoJsonLayer **SHOULD** 提供 `toModelLayer(modelUrl)` 方法，将加载的实体转换为带 3D 模型的 VectorLayer。
- **FR-002-008.3**: GeoJsonLayer **MUST** 提供 `eachOverlay(method, context)` 遍历加载后的实体。

### FR-002-009: ClusterLayer 聚合

- **FR-002-009.1**: ClusterLayer **MUST** 基于 `supercluster` 库进行空间点聚合。
- **FR-002-009.2**: ClusterLayer **MUST** 在相机变化时自动重新计算聚合（通过 `camera.changed` 事件）。
- **FR-002-009.3**: ClusterLayer **MUST** 支持 `setPoints(points)` 方法批量设置点数据。
- **FR-002-009.4**: ClusterLayer **SHOULD** 支持 `circle` 和 `custom` 两种聚合样式，支持渐变色和渐变图标。

### FR-002-010: HtmlLayer 屏幕坐标跟随

- **FR-002-010.1**: HtmlLayer **MUST** 使用 DOM 容器渲染叠加物。
- **FR-002-010.2**: HtmlLayer **MUST** 在每帧 `postRender` 时更新叠加物的屏幕坐标位置。
- **FR-002-010.3**: HtmlLayer **MUST** 处理摄像机朝向：当叠加物位于摄像机背后时隐藏。

### FR-002-011: FeatureGridLayer 瓦片级特征

- **FR-002-011.1**: FeatureGridLayer **MUST** 实现 `ImageryProvider` 接口（`requestImage`、`tileWidth`、`tileHeight`、`maximumLevel`、`tilingScheme`、`rectangle`、`ready`）。
- **FR-002-011.2**: FeatureGridLayer **MUST** 为每个层级维护一个独立的 VectorLayer，按需加载特征数据。
- **FR-002-011.3**: FeatureGridLayer **SHOULD** 在加载新层级时清空更高级别的缓存数据。

---

## 4. 关键实体 (Key Entities)

### 4.1 Layer (抽象基类)

```
Layer
├── 属性: _id, _bid, _delegate, _viewer, _state, _show, _isGround, _cache, _attr, _layerEvent
├── 生命周期: constructor → _onAdd → _addedHook → _onRemove → _removedHook
├── 叠加物管理: addOverlay, addOverlays, removeOverlay, getOverlay, getOverlayById,
│              getOverlaysByAttr, eachOverlay, getOverlays, clear
├── Viewer 交互: addTo, remove
├── 事件: on, off, fire
└── 静态: registerType, getLayerType
```

**状态机**:
```
[INITIALIZED] ──add──> [ADDED] ──remove──> [REMOVED]
     ↑                    │
     │                  clear
     └── addOverlay ──> [CLEARED]
```

**委托路由逻辑**:
```
_delegate instanceof Cesium.PrimitiveCollection
  ├── _isGround=true  → scene.groundPrimitives.add(delegate)
  └── _isGround=false → scene.primitives.add(delegate)

_delegate instanceof Cesium.ImageryLayer
  └── imageryLayers.add(delegate)

_delegate instanceof Promise (GeoJson/KML/CZML)
  └── dataSources.add(delegate)

_delegate instanceof Cesium.CustomDataSource / DataSource
  └── dataSources.add(delegate)

_delegate instanceof HTMLElement (HtmlLayer)
  └── layerContainer.appendChild(delegate)
```

### 4.2 LayerGroup

```
LayerGroup
├── 属性: _id, _cache, _show, _viewer, _layerGroupEvent, _state
├── 子层管理: addLayer, removeLayer, getLayer, getLayers
├── 可见性: show (级联到所有子 Layer)
└── Viewer 交互: addTo, remove
```

### 4.3 LayerType 注册表

全局唯一对象，由 `Layer.registerType(type)` 填充，键为大写类型名，值为小写类型字符串。

---

## 5. 验收场景 (Acceptance Scenarios)

### ASC-LAYER-001: 创建并添加矢量图层

```
Given: 一个已初始化的 Viewer 实例
When:  创建一个 VectorLayer 并通过 viewer.addLayer(layer) 添加
Then:  layer.state === 'added'
And:   viewer._layerCache['vector'][layer.id] 存在
And:   viewer.dataSources 中包含 layer._delegate
```

### ASC-LAYER-002: 图层可见性切换

```
Given: 一个已添加到 Viewer 的图层
When:  设置 layer.show = false
Then:  layer._delegate.show === false
And:   场景中该图层的数据不可见
```

### ASC-LAYER-003: 叠加物管理

```
Given: 一个已初始化的 VectorLayer
When:  调用 layer.addOverlay(someOverlay)
Then:  layer.getOverlay(someOverlay.overlayId) 返回该叠加物
And:   layer.getOverlays().length === 1
```

### ASC-LAYER-004: LayerGroup 级联可见性

```
Given: 一个 LayerGroup 包含三个 VectorLayer，均已添加到 Viewer
When:  设置 group.show = false
Then:  所有三个子 layer.show === false
```

### ASC-LAYER-005: GeoJson 加载与转换

```
Given: 一个有效的 GeoJSON URL
When:  创建 GeoJsonLayer(id, url) 并添加至 Viewer
Then:  layer.state === 'added'
When:  调用 layer.toVectorLayer()
Then:  返回一个 VectorLayer 实例，包含转换后的 overlay
```

### ASC-LAYER-006: 图层移除与资源清理

```
Given: 一个已添加到 Viewer 的 TilesetLayer
When:  调用 layer.remove()
Then:  layer._cache 为空
And:   viewer._layerCache['tileset'] 中不再包含该图层
And:   viewer.scene.primitives 中不再包含 layer._delegate
```

### ASC-LAYER-007: 类型注册

```
Given: 系统启动后
When:  在任意位置调用 Layer.registerType('my-type')
Then:  Layer.getLayerType('my-type') === 'my-type'
And:   LayerType['MY_TYPE'] === 'my-type'
```

### ASC-LAYER-008: 事件订阅

```
Given: 一个已初始化的 Layer
When:  调用 layer.on('add', handler)
And:   通过 viewer.addLayer(layer) 将图层添加至 Viewer
Then:  handler 被触发
And:   handler 接收到的参数为 viewer 实例
```

### ASC-LAYER-009: ClusterLayer 聚合

```
Given: 一个已添加到 Viewer 的 ClusterLayer
When:  调用 layer.setPoints(points) 传入 1000 个坐标点
Then:  聚合计算结果存入 this._cluster
When:  相机发生移动
Then:  _changeCluster 被调用，聚合显示随视口更新
```

---

## 6. 非功能需求 (NFRs)

### NFR-002-001: 性能

- **NFR-002-001.1**: 单图层支持管理 **10,000+** 个叠加物，`addOverlay` 和 `getOverlay` 为 O(1) 复杂度。
- **NFR-002-001.2**: ClusterLayer 在 100,000 个点数据下的聚合计算应在 **100ms** 内完成。
- **NFR-002-001.3**: HtmlLayer 的 postRender 回调不应阻塞主渲染循环。
- **NFR-002-001.4**: 图层移除时应立即释放 Cesium 资源，避免内存泄漏。

### NFR-002-002: 兼容性

- **NFR-002-002.1**: 所有图层 **MUST** 兼容 Cesium 1.137+。
- **NFR-002-002.2**: 图层系统 **MUST NOT** 依赖外部状态管理器（如 Redux/Vuex），仅通过 `_layerEvent` 内部通信。
- **NFR-002-002.3**: 图层类型注册 **MUST** 在模块加载时完成，无需显式初始化。

### NFR-002-003: 可扩展性

- **NFR-002-003.1**: 第三方开发者 **MAY** 通过继承 `Layer` 并重写 `_onAdd` / `_onRemove` 创建自定义图层类型。
- **NFR-002-003.2**: 自定义图层 **MUST** 调用 `Layer.registerType(type)` 注册类型标识。
- **NFR-002-003.3**: 子类 **MAY** 重写 `_addedHook` / `_removedHook` 实现自定义行为而不影响 core lifecycle。

### NFR-002-004: 错误处理

- **NFR-002-004.1**: 向已存在的 `_cache` key 添加叠加物时 **MUST NOT** 抛出异常（静默忽略）。
- **NFR-002-004.2**: 移除不存在的叠加物时 **MUST NOT** 抛出异常（静默忽略）。
- **NFR-002-004.3**: GeoJsonLayer、KmlLayer、GpxLayer 在 URL 无效时 **MUST** 抛出带有明确信息的 Error。

---

## 7. 假设与约束

### 假设

- **A-001**: Viewer 实例在添加图层之前已完成初始化（CesiumWidget 已创建）。
- **A-002**: 所有图层类型在模块导入时完成自注册，无需手动注册。
- **A-003**: `_delegate` 属性遵循固定的类型判断顺序（PrimitiveCollection → ImageryLayer → Promise → DataSource → HTMLElement），子类不应改变此语义。
- **A-004**: `Overlay` 对象在添加至 Layer 之前已完成自身的初始化。

### 约束

- **C-001**: 图层系统不管理 HeatMapLayer、WindLayer、ChartLayer——这些位于独立模块中，但继承自同一个 `Layer` 基类。
- **C-002**: 图层系统不负责 Overlay 的具体渲染逻辑，仅提供缓存和生命周期管理。
- **C-003**: `FeatureGridLayer` 同时扮演 `ImageryProvider` 角色，其生命周期与其他图层不同（需同时管理 imageryLayer 和 levelLayers）。
- **C-004**: 构建于本模块之上的模块（如 Overlay、Effect）应通过 `LayerEvent` 系统与 Layer 交互，避免直接操作 `_cache`。

---

## 8. 依赖关系

### 模块内依赖

| 被依赖方     | 依赖方       | 关系说明                   |
| ------------ | ------------ | -------------------------- |
| LayerType    | Layer        | Layer 静态方法读写注册表    |
| Layer        | 所有 type/*  | 子类继承 Layer 基类         |
| Layer        | LayerGroup   | LayerGroup 管理 Layer 实例  |

### 模块间依赖

| 模块编号 | 模块名         | 依赖说明                                |
| -------- | -------------- | --------------------------------------- |
| 001      | Core Viewer    | Viewer 提供 `addLayer`/`removeLayer` 集成 |
| 001-sub  | Event System   | LayerEvent / LayerGroupEvent 事件机制    |
| 001-sub  | State          | State 常量定义状态枚举                   |
| 001-sub  | Utils          | Util.uuid() 生成唯一标识                 |
| 003-007  | Overlay 模块   | Layer 管理 Overlay 对象生命周期          |

---

## 9. 待澄清事项 (Needs Clarification)

1. **[NEEDS CLARIFICATION]** `TopoJsonLayer` 使用 `GeoJsonLayer.registerType('topojson')` 而非 `Layer.registerType('topojson')`。虽然由于原型链继承后者也会被调用，但这是否是有意为之——即 TopoJsonLayer 的注册意图是绑定到 GeoJsonLayer 而非 Layer？当前实现两处均会写入 `LayerType`，行为无差异，但应确认设计意图。

2. **[NEEDS CLARIFICATION]** `FeatureGridLayer` 的 `clear()` 方法清空子级 VectorLayers 但不重置自身 `_state` 回调。与基类 `clear()` 的抽象约定（子类应重写）一致，但应确认是否需要同时清理 `_imageryLayer` 和 `_url` 等属性以便重复使用。

3. **[NEEDS CLARIFICATION]** `Layer` 基类中 `_state` 在 `CLEARED` 状态下通过 `addOverlay` 重新变为 `ADDED` 的逆转换是否是有意设计？标准状态机图通常不允许 `CLEARED → ADDED` 的转换，当前代码显式写有 `if (this._state === State.CLEARED) { this._state = State.ADDED }`，应确认此行为是否被下游依赖。
