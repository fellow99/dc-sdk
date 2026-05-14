# DC-SDK 图层系统模块技术方案 (plan.md)

> 模块编号: 002-layer-system
> 项目: DC-SDK v5.0.0
> 状态: Implemented (As-Built)
> 生成日期: 2026-05-14
> 对应规格: [spec.md](./spec.md)
> 对应实现: `src/modules/layer/`

---

## 1. 技术背景 (Technical Context)

### 1.1 运行时环境

- **平台**: 浏览器 (WebGL 必需)
- **JS 目标**: ES2019 (Babel 转译)
- **模块系统**: ES Modules (源码和分发)
- **3D 引擎**: Cesium ^1.137.0 (Peer Dependency)

### 1.2 关键依赖

| 依赖           | 版本    | 角色                        |
| -------------- | ------- | --------------------------- |
| Cesium         | ^1.137.0 | 3D 地球引擎，WebGL 渲染核心 |
| supercluster   | ^8.0.1  | 客户端点聚合算法 (仅 ClusterLayer 使用) |

### 1.3 设计约定

- **委托模式**: 所有图层通过 `this._delegate` 持有 Cesium 原生对象，非继承
- **单例注册表**: `LayerType` 是全局单例对象，通过 `Layer.registerType()` 写入
- **事件驱动**: Layer/Viewer 之间通过 `LayerEvent`/`LayerGroupEvent` 事件通信，无直接耦合
- **状态枚举**: 所有状态常量定义在 `src/modules/state/State.js` 中

---

## 2. 规程一致性检查 (Constitution Compliance)

| 原则                          | 状态 | 证据                                                                 |
| ----------------------------- | ---- | -------------------------------------------------------------------- |
| 委托优于继承 (Principle 1)     | ✅   | 所有 Layer 子类通过 `_delegate` 持有 Cesium 原生对象，不继承 Cesium 类  |
| 集中式模块导出 (Principle 2)   | ✅   | `src/modules/layer/index.js` 统一导出所有图层类型                      |
| 全局参数系统 (Principle 4)     | ✅   | LayerType 注册表通过静态方法访问，不依赖全局变量                        |
| ES Module 架构 (Principle 6)   | ✅   | 所有源文件使用 `import/export`                                        |
| 状态管理 (Principle 5)         | ✅   | `State` 枚举常量统一管理所有图层状态                                   |

---

## 3. 数据模型 (Data Model)

### 3.1 Layer 内部状态

```
LayerInstance {
  // 标识
  _id: string          // 内部唯一标识 (UUID)
  _bid: string         // 业务标识 (构造参数 id || UUID)

  // 核心委托
  _delegate: Cesium.PrimitiveCollection | Cesium.ImageryLayer |
             Cesium.CustomDataSource | Promise | HTMLElement  // 底层对象

  // 生命周期
  _viewer: Viewer      // 所属 Viewer 实例
  _state: string       // 状态: 'initialized' | 'added' | 'removed' | 'cleared'
  _show: boolean       // 可见性 (默认 true)
  _isGround: boolean   // 是否为地面图元 (默认 false)

  // 数据存储
  _cache: { [overlayId: string]: Overlay }  // 叠加物缓存 (O(1) 访问)
  _attr: { [key: string]: any }             // 业务属性扩展

  // 事件
  _layerEvent: LayerEvent  // 事件管理器
}
```

### 3.2 LayerGroup 内部状态

```
LayerGroupInstance {
  _id: string                // 唯一标识
  _cache: { [layerId: string]: Layer }  // 子图层字典
  _show: boolean             // 可见性 (级联)
  _viewer: Viewer            // 所属 Viewer
  _layerGroupEvent: LayerGroupEvent  // 事件管理器
  _state: string             // 状态
}
```

### 3.3 LayerType 注册表

```
LayerType: {
  [typeUpper: string]: string  // 如 'VECTOR' → 'vector', 'TILESET' → 'tileset'
}
```

### 3.4 Viewer 图层缓存

Viewer 通过两个私有字段维护图层的注册状态：

```
ViewerInstance {
  _layerCache: { [type: string]: { [id: string]: Layer } }
  _layerGroupCache: { [id: string]: LayerGroup }
}
```

- `_layerCache` 按 `type` 分组存储，便于按类型批量查询
- `_layerGroupCache` 按 `id` 存储，Flat 结构

### 3.5 状态枚举 (State)

```javascript
const State = {
  INITIALIZED: 'initialized',  // 构造完成
  ADDED:       'added',        // 已添加到 Viewer
  REMOVED:     'removed',      // 已从 Viewer 移除
  CLEARED:     'cleared',      // 叠加物已清空
  INSTALLED:   'installed',    // 用于其他模块（工具/部件）
  ENABLED:     'enabled',      // 用于其他模块
  DISABLED:    'disabled',     // 用于其他模块
  PLAY:        'play',         // 用于动态轨迹
  PAUSE:       'pause',        // 用于动态轨迹
  RESTORE:     'restore',      // 用于动态轨迹
}
```

---

## 4. 接口契约 (Interface Contracts)

### 4.1 Layer 公开 API

```typescript
// 属性
layerId: string            // 内部唯一 ID (只读)
id: string                 // 业务 ID (只读)
type: string               // 图层类型标识 (只读，子类实现)
delegate: T                // Cesium 原生委托对象 (只读)
state: string              // 当前生命周期状态 (只读)
show: boolean              // 可见性 (读写)
attr: { [key: string]: any }  // 业务属性 (读写)
layerEvent: LayerEvent     // 事件管理器 (只读)

// 叠加物管理
addOverlay(overlay: Overlay): Layer
addOverlays(overlays: Overlay[]): Layer
removeOverlay(overlay: Overlay): Layer
getOverlay(overlayId: string): Overlay | undefined
getOverlayById(id: string): Overlay | undefined
getOverlaysByAttr(attrName: string, attrVal: any): Overlay[]
eachOverlay(method: (overlay) => void, context?: any): Layer
getOverlays(): Overlay[]
clear(): void | Layer

// Viewer 交互
addTo(viewer: Viewer): Layer
remove(): void

// 样式 (子类重写)
setStyle(style: object): void

// 事件
on(type: string, callback: Function, context?: any): Layer
off(type: string, callback: Function, context?: any): Layer
fire(type: string, params?: any): Layer

// 静态方法 (注册表)
static registerType(type: string): void
static getLayerType(type: string): string | undefined
```

### 4.2 LayerGroup 公开 API

```typescript
id: string                    // 唯一标识 (只读)
type: string                  // 固定为 'layer_group' (只读)
state: string                 // 状态 (只读)
show: boolean                 // 可见性，级联到所有子 Layer (读写)
layerGroupEvent: LayerGroupEvent  // 事件管理器

addLayer(layer: Layer): LayerGroup
removeLayer(layer: Layer): LayerGroup
getLayer(id: string): Layer | undefined
getLayers(): Layer[]

addTo(viewer: Viewer): LayerGroup
remove(): void
```

### 4.3 Layer ↔ Viewer 集成契约

```
// Viewer 侧接口
viewer.addLayer(layer: Layer): void       → fires LayerEventType.ADD
viewer.removeLayer(layer: Layer): void    → fires LayerEventType.REMOVE
viewer.hasLayer(layer: Layer): boolean
viewer.addLayerGroup(group: LayerGroup): void   → fires LayerGroupEventType.ADD
viewer.removeLayerGroup(group: LayerGroup): void → fires LayerGroupEventType.REMOVE

// Layer 侧回调
layer.on('add', (viewer) => { ... })      → _onAdd(viewer) 被调用
layer.on('remove', () => { ... })         → _onRemove() 被调用
```

---

## 5. 事件协议 (Event Protocols)

### 5.1 LayerEventType

```javascript
// 来源: src/modules/event/EventType.js
const LayerEventType = {
  ADD:        'add',        // 图层被添加到 Viewer
  REMOVE:     'remove',     // 图层从 Viewer 移除
  LEFT_DOWN:  Cesium.ScreenSpaceEventType.LEFT_DOWN,
  LEFT_UP:    Cesium.ScreenSpaceEventType.LEFT_UP,
  CLICK:      Cesium.ScreenSpaceEventType.LEFT_CLICK,
  RIGHT_DOWN: Cesium.ScreenSpaceEventType.RIGHT_DOWN,
  RIGHT_UP:   Cesium.ScreenSpaceEventType.RIGHT_UP,
  RIGHT_CLICK:Cesium.ScreenSpaceEventType.RIGHT_CLICK,
  DB_CLICK:   Cesium.ScreenSpaceEventType.LEFT_DOUBLE_CLICK,
}
```

### 5.2 LayerGroupEventType

```javascript
const LayerGroupEventType = {
  ADD:    'add',
  REMOVE: 'remove',
}
```

### 5.3 事件流时序

```
Viewer.addLayer(layer)
  → layer._layerEvent.fire(LayerEventType.ADD, viewer)
    → layer._onAdd(viewer)
      → delegate routing (PrimitiveCollection / ImageryLayer / DataSource / DOM)
      → layer._addedHook()  [子类可重写]
      → layer._state = 'added'
  → viewer._layerCache[layer.type][layer.id] = layer

Viewer.removeLayer(layer)
  → layer._layerEvent.fire(LayerEventType.REMOVE, viewer)
    → layer._onRemove()
      → delegate cleanup (removeAll + remove from Cesium container)
      → layer._removedHook()  [子类可重写]
      → layer._state = 'removed'
  → delete viewer._layerCache[layer.type][layer.id]
```

---

## 6. 实现策略 (Implementation Strategy)

### 6.1 图层路由策略

`_onAdd` 中使用 `instanceof` 链判断 `_delegate` 类型并路由到正确的 Cesium 容器：

```
优先级:
1. Cesium.PrimitiveCollection → scene.primitives (或 groundPrimitives)
2. Cesium.ImageryLayer → imageryLayers
3. Promise (GeoJson/KML/CZML 加载返回值) → dataSources
4. Cesium.CustomDataSource / DataSource → dataSources
5. HTMLElement (HtmlLayer 特例) → 当类重写整个 _onAdd
```

**为什么不统一用一种委托类型？**
- VectorLayer 等需要 `CustomDataSource` 的 entity 管理能力
- TilesetLayer 等使用 `PrimitiveCollection` 以直接控制 primitive 生命周期
- GeoJsonLayer 等使用 `Promise<DataSource>` 以实现异步加载
- HtmlLayer 使用 DOM 元素以支持任意 HTML 内容

### 6.2 子类化模式

```
Layer (abstract)
  ├── 必须: constructor 中设置 this._delegate 和 this._state
  ├── 必须: 实现 get type()
  ├── 必须: 文件末尾调用 Layer.registerType(type)
  ├── 可选: 重写 clear()
  ├── 可选: 重写 _addedHook() / _removedHook() [如 ClusterLayer, GraticuleLayer]
  ├── 可选: 重写 _onAdd() / _onRemove() [如 HtmlLayer, FeatureGridLayer]
  └── 可选: 重写 show getter/setter [如 GeoJsonLayer, KmlLayer, CzmlLayer, GpxLayer, HtmlLayer]
```

### 6.3 异步加载处理

GeoJsonLayer、KmlLayer、CzmlLayer、GpxLayer 的 `_delegate` 为 `Promise`：

- `_onAdd` 中将 Promise 直接 `dataSources.add(delegate)` — Cesium 内部处理 Promise
- `_onRemove` 中 Promise resolve 后 `dataSources.remove(delegate)` + `entities.removeAll()`
- `show` 的 setter 通过 `.then()` 在异步完成后设置 `dataSource.show`

### 6.4 FeatureGridLayer 双重角色

FeatureGridLayer 同时扮演两个角色：
1. **ImageryProvider**: 向 Cesium 的 `imageryLayers` 注册，提供瓦片请求回调
2. **Layer 容器**: 每个瓦片层级维护一个 `VectorLayer`，在 `requestImage` 时按需填充 overlay

**生命周期差异**:
- `_onAdd`: 先注册自身为 ImageryProvider → 再逐级添加 VectorLayer
- `_onRemove`: 先移除 ImageryLayer → 再逐级移除 VectorLayer

### 6.5 类型注册机制

```javascript
// Layer.js (静态方法)
static registerType(type) {
  if (type) {
    LayerType[type.toLocaleUpperCase()] = type.toLocaleLowerCase()
  }
}

static getLayerType(type) {
  return LayerType[type.toLocaleUpperCase()] || undefined
}
```

每个图层文件在模块加载时执行自注册：
```javascript
// 文件底部
Layer.registerType('vector')   // 注册到 LayerType
```

---

## 7. 错误处理策略 (Error Handling)

| 场景                           | 行为                                                          | 代码位置                   |
| ------------------------------ | ------------------------------------------------------------- | -------------------------- |
| 重复添加 overlay 到同一图层     | 静默忽略，检查 `!_cache.hasOwnProperty(overlay.overlayId)`    | `Layer._addOverlay()`      |
| 移除不存在的 overlay            | 静默忽略，检查 `_cache.hasOwnProperty`                        | `Layer._removeOverlay()`   |
| GeoJsonLayer/KmlLayer 无 URL   | 抛出 Error("GeoJsonLayer：the url invalid")                    | 构造器                     |
| GpxLayer 无 URL                | 抛出 Error("GpxLayer: the url is empty")                      | 构造器                     |
| FeatureGridLayer 未就绪时读属性 | 抛出 `Cesium.DeveloperError`                                  | getter 守卫                |
| 移除不在此 Viewer 中的 Layer    | 静默忽略 (`viewer._layerCache[layer.type]` 可能 undefined)    | `Viewer._removeLayer()`    |
| 添加已存在的 layer id          | 静默忽略，检查 `!_layerCache[layer.type].hasOwnProperty(layer.id)` | `Viewer._addLayer()`   |

---

## 8. 性能设计 (Performance)

### 8.1 O(1) 叠加物访问

- `_cache` 为 `{ [overlayId]: Overlay }` 字典结构
- `addOverlay`、`removeOverlay`、`getOverlay` 均为 `O(1)` 复杂度

### 8.2 Viewer 双索引缓存

```javascript
// Viewer 持有双层缓存
_layerCache: {
  'vector':   { [id1]: Layer1, [id2]: Layer2, ... },
  'tileset':  { [id3]: Layer3, ... },
  'primitive':{ ... },
  ...
}
```

- 第一层按 `type` 分组索引，便于按类型批量操作
- 第二层按 `id` 索引，确保 O(1) 查找

### 8.3 ClusterLayer 聚合优化

- 使用 `supercluster` 库进行 R-tree 空间索引
- `_changeCluster` 通过 `camera.changed` 事件触发，带 **1000ms 节流** (debounce)
- 聚合前清理全部 billboard/label，避免累积渲染
- 仅对当前视口范围内的点进行聚类，非全量

### 8.4 HtmlLayer 渲染性能

- 每帧 `postRender` 中更新所有叠加物的屏幕位置
- 距离 + 朝向判断：远于距离阈值或位于摄像机背后时隐藏
- 无 WebGL 渲染开销，仅 DOM 重排

### 8.5 FeatureGridLayer 瓦片优化

- 按 `level` 分图层缓存：高等级（近视图）加载精细数据
- 加载新瓦片时清空高 3 级以上的旧数据 (`for i = level+3; i < maxLevel; i++`)
- 仅在可见矩形范围内的瓦片发起请求

---

## 9. 文件清单 (File Inventory)

### 9.1 核心文件

| 文件路径                                      | 类型 | 行数 | 用途                              | FR 交叉引用        |
| --------------------------------------------- | ---- | ---- | --------------------------------- | ------------------ |
| `src/modules/layer/index.js`                  | 导出 | 28   | 模块入口，导出所有公开 API         | -                  |
| `src/modules/layer/Layer.js`                  | 基类 | 351  | Layer 抽象基类，生命周期+叠加物管理 | FR-002-001~003,006 |
| `src/modules/layer/LayerGroup.js`             | 容器 | 147  | 图层分组容器                      | FR-002-004         |
| `src/modules/layer/LayerType.js`              | 注册表 | 7   | 全局类型注册对象                   | FR-002-005         |

### 9.2 图层类型文件

| 文件路径                                           | 类名               | 类型标识           | 委托类型                        | FR 交叉引用 |
| -------------------------------------------------- | ------------------ | ------------------ | ------------------------------- | ----------- |
| `src/modules/layer/type/VectorLayer.js`             | VectorLayer        | `vector`           | `CustomDataSource`              | FR-002-007  |
| `src/modules/layer/type/TilesetLayer.js`            | TilesetLayer       | `tileset`          | `PrimitiveCollection`           | FR-002-007  |
| `src/modules/layer/type/PrimitiveLayer.js`          | PrimitiveLayer     | `primitive`        | `PrimitiveCollection`           | FR-002-007  |
| `src/modules/layer/type/RasterTileLayer.js`         | RasterTileLayer    | `raster-tile`      | `ImageryLayer`                  | FR-002-007  |
| `src/modules/layer/type/LabelLayer.js`              | LabelLayer         | `label`            | `CustomDataSource`              | FR-002-007  |
| `src/modules/layer/type/ClusterLayer.js`            | ClusterLayer       | `cluster`          | `PrimitiveCollection`           | FR-002-007,009 |
| `src/modules/layer/type/DynamicLayer.js`            | DynamicLayer       | `dynamic`          | `CustomDataSource`              | FR-002-007  |
| `src/modules/layer/type/GeoJsonLayer.js`            | GeoJsonLayer       | `geojson`          | `Promise<GeoJsonDataSource>`    | FR-002-007,008 |
| `src/modules/layer/type/KmlLayer.js`                | KmlLayer           | `kml`              | `Promise<KmlDataSource>`        | FR-002-007  |
| `src/modules/layer/type/CzmlLayer.js`               | CzmlLayer          | `czml`             | `Promise<CzmlDataSource>`       | FR-002-007  |
| `src/modules/layer/type/GpxLayer.js`                | GpxLayer           | `gpx`              | `Promise<KmlDataSource>`        | FR-002-007  |
| `src/modules/layer/type/TopoJsonLayer.js`           | TopoJsonLayer      | `topojson`         | `Promise<GeoJsonDataSource>`    | FR-002-007  |
| `src/modules/layer/type/HtmlLayer.js`               | HtmlLayer          | `html`             | `HTMLElement` (div)             | FR-002-007,010 |
| `src/modules/layer/type/GroundPrimitiveLayer.js`    | GroundPrimitiveLayer | `ground_primitive` | `PrimitiveCollection`         | FR-002-007  |
| `src/modules/layer/type/GraticuleLayer.js`          | GraticuleLayer     | `graticule`        | `CustomDataSource`              | FR-002-007  |
| `src/modules/layer/type/FeatureGridLayer.js`        | FeatureGridLayer   | `feature_grid`     | 自定义 ImageryProvider          | FR-002-007,011 |
| `src/modules/layer/type/I3SLayer.js`                | I3SLayer           | `i3s`              | `PrimitiveCollection`           | FR-002-007  |

### 9.3 外部依赖文件 (Layer 子类，不在本模块)

| 文件路径                                        | 类名         | 模块               |
| ----------------------------------------------- | ------------ | ------------------ |
| `src/modules/heat-map/HeatMapLayer.js`           | HeatMapLayer | 010-heat-map       |
| `src/modules/wind/WindLayer.js`                  | WindLayer    | 010-wind           |
| `src/modules/chart/ChartLayer.js`                | ChartLayer   | 010-chart          |

---

## 10. 外部依赖接口

### 10.1 与 Core Viewer (001) 的集成

Viewer 提供以下接口供图层系统使用：

```javascript
// Viewer 方法 (src/modules/viewer/Viewer.js)
viewer.addLayer(layer)        // 添加图层 → fires ADD event
viewer.removeLayer(layer)     // 移除图层 → fires REMOVE event
viewer.hasLayer(layer)        // 检查图层是否存在
viewer.addLayerGroup(group)   // 添加图层组
viewer.removeLayerGroup(group)// 移除图层组
```

### 10.2 与 Cesium 引擎的集成

| Cesium API                              | 使用场景                              |
| --------------------------------------- | ------------------------------------- |
| `Cesium.CustomDataSource`               | VectorLayer, DynamicLayer, LabelLayer, GraticuleLayer |
| `Cesium.PrimitiveCollection`            | TilesetLayer, PrimitiveLayer, ClusterLayer, GroundPrimitiveLayer, I3SLayer |
| `Cesium.ImageryLayer`                   | RasterTileLayer                       |
| `Cesium.GeoJsonDataSource.load(url)`    | GeoJsonLayer, TopoJsonLayer           |
| `Cesium.KmlDataSource.load(url)`        | KmlLayer, GpxLayer                    |
| `Cesium.CzmlDataSource.load(url)`       | CzmlLayer                             |
| `Cesium.Scene.primitives`               | PrimitiveCollection 路由              |
| `Cesium.Scene.groundPrimitives`         | Ground PrimitiveCollection 路由       |
| `Cesium.ImageryLayerCollection`         | ImageryLayer 路由                     |
| `Cesium.DataSourceCollection`           | DataSource / Promise 路由             |
| `Cesium.Event`                          | LayerEvent 底层实现                   |

### 10.3 与 Event System 的集成

| 类                | 基类     | 注册事件类型                     |
| ----------------- | -------- | -------------------------------- |
| LayerEvent        | Event    | `BaseEventType` + `BaseMouseEventType` |
| LayerGroupEvent   | Event    | `BaseEventType` (ADD, REMOVE)    |

Event 基类 (`src/modules/event/Event.js`) 内部使用 `Cesium.Event` 实现发布订阅。

### 10.4 与 State 的集成

```
State.INITIALIZED → 构造完成后
State.ADDED       → layer.fire('add', viewer) 后
State.REMOVED     → layer.fire('remove') 后
State.CLEARED     → layer.clear() 后
```

---

## 11. 测试建议 (Testing Strategy)

### 11.1 单元测试覆盖

| 测试目标        | 关键测试场景                                         |
| --------------- | ---------------------------------------------------- |
| Layer 基类       | 构造、状态机转换、委托路由逻辑、show 切换             |
| 叠加物管理       | addOverlay/removeOverlay 缓存行为、重复添加去重       |
| LayerGroup       | 添加/移除图层、级联 show、addTo/remove 生命周期       |
| 注册表           | registerType/getLayerType 大小写转换                  |
| 事件系统         | on/off/fire 订阅发布、context 绑定                    |

### 11.2 集成测试覆盖

| 测试目标          | 关键测试场景                                   |
| ----------------- | ---------------------------------------------- |
| Viewer ↔ Layer    | addLayer/removeLayer 后 Viewer 缓存状态         |
| GeoJsonLayer 转换  | toVectorLayer/toModelLayer 数据完整性           |
| ClusterLayer 聚合  | setPoints + 相机移动触发重新聚合                |
| HTMLayer 位置更新  | postRender 后叠加物屏幕位置计算                 |
| FeatureGridLayer   | requestImage 回调 + levelLayers 填充            |

### 11.3 边界情况

- Promise-based Layer (GeoJson/KML/CZML) 加载完成前移除
- CLEARED 状态下 addOverlay 的状态逆转换 (CLEARED → ADDED)
- 相同图层重复 addTo 两次
- 空 FeatureGridLayer 的瓦片请求
- ClusterLayer 0 个点输入

---

## 12. 安全考虑 (Security)

- 图层系统本身不处理用户输入
- GeoJsonLayer/KmlLayer/CzmlLayer 从 URL 加载数据，URL 来源应受信任
- HtmlLayer 渲染任意 HTML 内容——使用者需自行防范 XSS
- 无认证/授权逻辑——由上层应用负责

---

## 13. 功能需求交叉引用矩阵

| 需求 ID        | 实现文件                          | 验证方法                     |
| -------------- | -------------------------------- | ---------------------------- |
| FR-002-001.1-5 | `Layer.js`                       | 单元测试: 构造/状态/路由/清理 |
| FR-002-002.1-2 | `Layer.js`, 各子类               | 集成测试: show 切换           |
| FR-002-003.1-7 | `Layer.js`                       | 单元测试: 叠加物增删查        |
| FR-002-004.1-4 | `LayerGroup.js`                  | 集成测试: 分组管理            |
| FR-002-005.1-3 | `Layer.js`, `LayerType.js`       | 单元测试: 注册/查询           |
| FR-002-006.1-3 | `Layer.js`, `EventType.js`       | 集成测试: 事件订阅触发        |
| FR-002-007.1-17| `type/*.js` (17 个文件)          | 集成测试: 类型创建与添加      |
| FR-002-008.1-3 | `type/GeoJsonLayer.js`           | 集成测试: 图层转换            |
| FR-002-009.1-4 | `type/ClusterLayer.js`           | 集成测试: 点聚合              |
| FR-002-010.1-3 | `type/HtmlLayer.js`              | 集成测试: DOM 跟随            |
| FR-002-011.1-3 | `type/FeatureGridLayer.js`       | 集成测试: 瓦片特征            |
