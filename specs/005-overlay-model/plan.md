# 005-overlay-model 技术方案 (plan.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应 spec: [spec.md](./spec.md)
> 对应源码: `src/modules/overlay/model/`

---

## 1. 技术背景 (Technical Context)

### 1.1 运行时环境

- **平台**: Browser (WebGL 2.0 推荐, WebGL 1.0 兼容)
- **Cesium 版本**: ^1.137.0 (peer dependency)
- **模块格式**: ES Module
- **构建工具**: esbuild + Gulp

### 1.2 依赖关系

| 依赖 | 方向 | 说明 |
|------|------|------|
| `Cesium` | import | 提供 `Entity`, `Cesium3DTileset`, `I3SDataProvider` 等底层 3D 渲染对象 |
| `Overlay` (基类) | extends | 叠加层生命周期、事件、属性基类 (`src/modules/overlay/Overlay.js`) |
| `OverlayType` | register | overlay 类型注册中心 (`src/modules/overlay/OverlayType.js`) |
| `Parse` | import | 位置解析工具 (`src/modules/parse/Parse.js`)，将坐标输入解析为规范化 Position |
| `Transform` | import | 坐标系变换工具 (`src/modules/transform/`)，WGS84 <-> Cartesian 互转 |
| `State` | import | 状态枚举 (`src/modules/state/State.js`) |
| `TilesetEvent` | import | Tileset 专用事件系统 (`src/modules/event/type/TilesetEvent.js`)，转发瓦片级事件 |
| `Util` | import | 工具函数 (`src/modules/utils/`)，含 `Util.merge` 等 |

### 1.3 模块间关系

```
Layer System (002)
    |
    v
Overlay (基类) <----- model/ -----> vector/, primitive/, dynamic/, plot/
               <----- Parse / Transform (014-utils-infra)
               <----- State
               <----- Event
               -----> 在 Layer 中通过 addOverlay() 统一挂载
```

- **002-layer-system**: Layer（如 `ModelLayer`）通过 `addOverlay()` 接收 Model overlay 实例，将其 delegate 添加到 Cesium 场景
- **014-utils-infra**: Parse 模块将多种位置输入格式规范化，Transform 模块处理 WGS84 <-> Cartesian 坐标换算
- **同级 modules**: Model overlay 与 Vector/Primitive/Dynamic/Plot overlay 共享 Overlay 基类和 Layer 挂载机制

### 1.4 异步模式

Tileset 和 I3S 使用 **Promise-based 异步初始化**:

- `Cesium.Cesium3DTileset.fromUrl(url, options)` 返回 `Promise<Cesium3DTileset>`
- `Cesium.I3SDataProvider.fromUrl(url, options)` 返回 `Promise<I3SDataProvider>`
- 因此 `_delegate` 是 Promise 而非直接实例
- `show` setter、`setPosition` 等所有操作都需要 `.then()` 后执行
- `ready(callback)` 提供了统一的链式异步回调入口

与此对比，`Model` 的 `_delegate` 是 `Cesium.Entity` 同步对象，无需等待即可直接操作。

---

## 2. 合规性检查 (Constitution Compliance)

| 原则 | 状态 | 证据 |
|------|------|------|
| **委托而非继承** (Delegation Over Inheritance) | 合规 | 三个类均将 `this._delegate` 设为 Cesium 原生对象（Entity / Cesium3DTileset / I3SDataProvider），不继承 Cesium 类 |
| **集中化模块导出** (Centralized Module Exports) | 合规 | `src/modules/overlay/index.js` 中显式 `export { default as Model } from './model/Model'` 等，三个类均通过 index.js 对外暴露 |
| **全局参数系统** (Global Parameter System) | 合规 | 本模块不直接使用 setParam/getParam，但 Transform 和 Parse 内部通过全局参数获取 baseUrl 等信息 |
| **ES Module 架构** (ES Module Architecture) | 合规 | 所有源文件使用 `import`/`export` 语法 |
| **状态机** (State Machine) | 合规 | 每个类构造函数末尾设置 `this._state = State.INITIALIZED`，生命周期由 Overlay 基类事件驱动 |
| **工厂方法** (Static Factory) | 合规 | `Model.fromEntity(entity, modelUrl)` 为静态工厂方法，从 Cesium Entity 反构 Model 实例 |

---

## 3. 数据模型 (Data Model)

### 3.1 Position (位置数据结构)

Model overlay 使用的统一位置数据类型，由 `Parse.parsePosition()` 处理和规范化:

```
{
  lng: number,      // 经度 (度)
  lat: number,      // 纬度 (度)
  alt: number,      // 高度 (米)
  heading: number,  // 朝向 (度, 默认 0)
  pitch: number,    // 俯仰 (度, 默认 0)
  roll: number      // 翻滚 (度, 默认 0)
}
```

### 3.2 Model 内部状态

```
Model {
  +-- _delegate: Entity -----------------------------+
  |  .position: Cartesian3                           |  <- Transform.transformWGS84ToCartesian(position)
  |  .orientation: Quaternion                        |  <- headingPitchRollQuaternion(...)
  |  .model: {                                       |
  |    uri: string,                                  |  <- modelUrl
  |    ...style properties                           |  <- setStyle(style) 合并
  |  }                                               |
  +--------------------------------------------------+
  _position: Position
  _modelUrl: string
  _rotateAmount: number
  _state: State (INITIALIZED)
  _style: {}
}
```

**坐标系流转**:

```
WGS84 (lng/lat/alt) --[Transform.transformWGS84ToCartesian]--> Cartesian3 (ECEF)
WGS84 (heading/pitch/roll) --[HeadingPitchRollQuaternion]--> Quaternion

heading 动态更新:
  CallbackProperty --[每帧修改 heading]--> 新 HeadingPitchRoll --> 新 Quaternion
```

### 3.3 Tileset 内部状态

```
Tileset {
  +-- _delegate: Promise<Cesium3DTileset> -----------+
  |  .then(tileset => {                              |
  |    tileset.show = this._show                     |
  |    tileset.root.transform = modelMatrix          |  <- setPosition() / setHeadingPitchRoll()
  |    tileset.modelMatrix = translation             |  <- clampToGround() / setHeight()
  |    tileset.style = style                         |  <- setStyle()
  |    tileset.splitDirection = dir                  |  <- setSplitDirection()
  |    tileset.customShader = shader                 |  <- setCustomShader()
  |    tileset.tileVisible.addEventListener          |  <- _bindVisibleEvent()
  |  })                                              |
  +--------------------------------------------------+
  _tilesetEvent: TilesetEvent
  _tileVisibleCallback: Function
  _properties: [{ key, keyValue, propertyName, propertyValue }]
  _state: State (INITIALIZED)
}
```

**坐标变换流程 (setPosition)**:

```
1. Position -> Cartesian3.fromDegrees(lng, lat, alt)         // 目标点
2. Transforms.eastNorthUpToFixedFrame(目标点)                // ENU 参考矩阵
3. Matrix3.fromHeadingPitchRoll(h, p, r)                     // 旋转矩阵
4. Matrix4.fromRotationTranslation(旋转矩阵)                  // 旋转 -> 4x4
5. Matrix4.multiply(ENU矩阵, 旋转矩阵)                        // 合成模型矩阵
6. tileset.root.transform = 合成矩阵                          // 应用
```

### 3.4 I3S 内部状态

```
I3S {
  +-- _delegate: Promise<I3SDataProvider> ----+
  |  .then(provider => {                     |
  |    // 由 Cesium 内部管理瓦片加载          |
  |  })                                      |
  +-------------------------------------------+
  _state: State (INITIALIZED)
}
```

---

## 4. 接口合约 (Interface Contracts)

### 4.1 公开构造 API

| 构造函数 | 参数 | 返回类型 | 对应 FR |
|---------|------|---------|---------|
| `new Model(position, modelUrl)` | `position: Position|Array|Object`, `modelUrl: string` | `Model` | FR-005-001 |
| `new Tileset(url, options?)` | `url: string`, `options?: object` | `Tileset` | FR-005-007 |
| `new I3S(url, options?)` | `url: string`, `options?: object` | `I3S` | FR-005-020 |

### 4.2 Model 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `position` (set) | `position = Position|Array|Object` | `void` | FR-005-002 |
| `position` (get) | - | `Position` | FR-005-002 |
| `modelUrl` (set) | `modelUrl = string` | `void` | FR-005-003 |
| `modelUrl` (get) | - | `string` | FR-005-003 |
| `rotateAmount` (set) | `rotateAmount = number` | `void` | FR-005-004 |
| `rotateAmount` (get) | - | `number` | FR-005-004 |
| `setStyle(style)` | `style: object` | `Model` (this) | FR-005-005 |
| `Model.fromEntity(entity, modelUrl)` | `entity: Cesium.Entity`, `modelUrl: string` | `Model` | FR-005-006 |

### 4.3 Tileset 公开方法合约

| 方法 | 签名 | 返回值 | 对应 FR |
|------|------|--------|---------|
| `ready(callback)` | `callback: (tileset) => void` | `Tileset` (this) | FR-005-008 |
| `setPosition(position)` | `position: Position|Array|Object` | `Tileset` (this) | FR-005-009 |
| `setHeadingPitchRoll(h, p, r)` | `h: number, p: number, r: number` | `Tileset` (this) | FR-005-010 |
| `clampToGround()` | - | `Tileset` (this) | FR-005-011 |
| `setHeight(height, isAbsolute?)` | `height: number, isAbsolute?: boolean` | `Tileset` (this) | FR-005-012 |
| `setScale(scale)` | `scale: number` | `Tileset` (this) | FR-005-013 |
| `setStyle(style)` | `style: Cesium.Cesium3DTileStyle` | `Tileset` (this) | FR-005-014 |
| `setProperties(properties)` | `properties: Array<{key, keyValue, propertyName, propertyValue}>` | `Tileset` (this) | FR-005-015 |
| `setSplitDirection(dir)` | `dir: number` | `Tileset` (this) | FR-005-016 |
| `setCustomShader(shader)` | `shader: Cesium.CustomShader` | `Tileset` (this) | FR-005-017 |
| `on(type, callback, context?)` | `type: string, callback: Function, context?: object` | `Tileset` (this) | FR-005-018 |
| `off(type, callback, context?)` | `type: string, callback: Function, context?: object` | `Tileset` (this) | FR-005-018 |
| `show` (set) | `show: boolean` | `void` | FR-005-019 |

### 4.4 I3S 公开方法合约

| 方法 | 签名 | 返回值 | 对应 FR |
|------|------|--------|---------|
| `ready(callback)` | `callback: (provider) => void` | `I3S` (this) | FR-005-021 |

### 4.5 覆盖基类合约

| 基类属性/方法 | Model | Tileset | I3S | 说明 |
|--------------|-------|---------|-----|------|
| `_mountedHook()` | 重写: 设置 position + modelUrl | 未重写 | 未重写 | Model 需在挂载时初始化位置 |
| `show` setter | 未重写 (基类同步) | 重写 (Promise then) | 未重写 (基类同步) | Tileset 需异步设置 |
| `on(type, cb, ctx)` | 未重写 | 重写 (组合 overlayEvent + tilesetEvent) | 未重写 | Tileset 额外订阅 tileset 事件 |
| `off(type, cb, ctx)` | 未重写 | 重写 | 未重写 | 同上 |
| `setLabel(text, style)` | 未重写 (基类 Entity 逻辑) | 重写 (输出警告) | 重写 (输出警告) | Tileset/I3S 不支持标签 |

### 4.6 类型注册合约

`Overlay.registerType` 调用发生在每个文件的最后一行（ES module 加载时执行）:

- `Model.js`   -> `Overlay.registerType('model')`
- `Tileset.js` -> `Overlay.registerType('tileset')`
- `I3S.js`     -> `Overlay.registerType('i3s')`

通过这些注册调用，`Overlay.getOverlayType(typeName)` 可返回对应的 type 值字符串。该注册机制使得 overlay 的类型判断（如 `model.type === OverlayType.MODEL`）在框架全局生效。

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 架构模式

本模块采用 **装饰器 + 委托模式 (Decorator + Delegation Pattern)**:

1. **Overlay 基类装饰**: 每个 model overlay 类扩展 `Overlay`，自动获得 overlayId、show、attr、contextMenu、overlayEvent 等基础能力
2. **Cesium 委托**: `_delegate` 持有 Cesium 原生对象，所有 3D 渲染行为通过委托对象触发
3. **Promise 适配器**: 对于异步 delegate（Tileset / I3S），操作方法内部使用 `.then()` 延迟执行，`ready()` 对外暴露统一异步入口

### 5.2 关键实现细节

#### 5.2.1 Model 自动旋转机制

```
rotateAmount setter:
  1. 将 _rotateAmount 转为 number
  2. 创建 CallbackProperty，每帧回调:
     a. _position.heading += _rotateAmount
     b. 如果 heading +/-360 度越界，归零
     c. 计算新 headingPitchRollQuaternion
  3. 将 CallbackProperty 赋给 _delegate.orientation
```

**注意事项**:
- `CallbackProperty` 的第二个参数 `false` 表示不延迟执行（立即回调）
- 当 `rotateAmount > 0` 时，`position` setter 中的 `if (this._rotateAmount === 0)` 条件避免 orientation 被覆盖

#### 5.2.2 Tileset 矩阵变换

所有 Tileset 的位置/姿态/缩放/高度变换最终都归结为对 `tileset.root.transform` 和 `tileset.modelMatrix` 的矩阵操作:

| 操作 | 目标矩阵 | 方法 |
|------|---------|------|
| 设置位置+姿态 | `root.transform` | `Matrix4.multiply(ENU, rotation)` |
| 增量旋转 | `root.transform` | `Matrix4.multiply(existing, rotation)` |
| 缩放 | `root.transform` | `Matrix4.multiplyByUniformScale` |
| 贴地 | `modelMatrix` | `Matrix4.fromTranslation(zeroOffset)` |
| 抬升高度 | `modelMatrix` | `Matrix4.fromTranslation(heightOffset)` |

**注意**: `root.transform` 和 `modelMatrix` 是两条独立的矩阵链。位置/姿态/缩放操作 `root.transform`，贴地/高程操作 `modelMatrix`。两者相乘构成最终模型矩阵。

#### 5.2.3 Tileset 属性注入流程

```
setProperties(properties)
  -> 存储 _properties
  -> 调用 _bindVisibleEvent()

_bindVisibleEvent()
  -> 移除旧的 _tileVisibleCallback（如果存在）
  -> 添加新的 tileVisible 监听:
    _delegate.then(tileset => {
      tileset.tileVisible.addEventListener(this._updateTile, this)
    })

_updateTile(tile)
  -> 遍历 tile.content.featuresLength 个 feature
  -> 对每个 feature:
    if feature.hasProperty(key) && feature.getProperty(key) === keyValue:
      feature.setProperty(propertyName, propertyValue)
```

#### 5.2.4 Tileset 事件系统

Tileset 组合了两种事件通道:

- `_overlayEvent` (基类): 标准 overlay 生命周期事件 (ADD, REMOVE 等)
- `_tilesetEvent` (TilesetEvent): 瓦片级事件，支持类型:
  - `initialTilesLoaded` - 首批瓦片加载完成
  - `allTilesLoaded` - 所有瓦片加载完成
  - `loadProgress` - 加载进度
  - `tileFailed` - 瓦片加载失败
  - `tileLoad` - 瓦片加载
  - `tileUnload` - 瓦片卸载
  - `tileVisible` - 瓦片可见

`on()` / `off()` 同时绑定/解绑两个事件通道。

### 5.3 设计决策记录

| 决策 | 选项 | 选择 | 理由 |
|------|------|------|------|
| Model delegate 类型 | `Cesium.Entity` vs `Cesium.Model` | `Cesium.Entity` (with model property) | 兼容 Cesium 的 Entity API，便于与 DataSource 集成；`fromEntity` 工厂方法直接从 Entity 恢复 |
| Tileset 定位方式 | `root.transform` vs `modelMatrix` | `root.transform` (位置/旋转) + `modelMatrix` (高度) | 分离位置姿态与高度逻辑，避免互相干扰 |
| 属性注入时机 | 一次性 vs 瓦片可见时 | `tileVisible` 事件驱动 | 支持动态加载的瓦片，延迟瓦片（LOD 切换）也能正确注入 |
| 自动旋转实现 | `CallbackProperty` vs 定时器 | `CallbackProperty` | 与 Cesium 渲染帧同步，无需额外定时器，性能更优 |

---

## 6. 文件清单 (File Inventory)

| # | 文件路径 | 类型 | 大小 | 职责 | 对应 FR |
|---|---------|------|------|------|---------|
| 1 | `src/modules/overlay/model/Model.js` | Class | ~125 行 | 单体 glTF/GLB 模型 overlay | FR-005-001 ~ FR-005-006, FR-005-022 |
| 2 | `src/modules/overlay/model/Tileset.js` | Class | ~295 行 | 3D Tiles 瓦片集 overlay | FR-005-007 ~ FR-005-019, FR-005-022 |
| 3 | `src/modules/overlay/model/I3S.js` | Class | ~43 行 | ArcGIS I3S 图层 overlay | FR-005-020 ~ FR-005-023 |
| 4 | `src/modules/overlay/index.js` (部分) | Export | 行 28-30 | 模块公共 API 导出 | - |

### 6.1 文件依赖图

```
Model.js --import--> Cesium, Overlay, Parse, State, Transform, Util
Tileset.js --import--> Cesium, Overlay, Parse, State, TilesetEvent
I3S.js --import--> Cesium, Overlay, State

overlay/index.js --export--> Model, Tileset, I3S
```

### 6.2 导出汇总

通过 `src/modules/overlay/index.js` 对外暴露:

```javascript
export { default as Model } from './model/Model'
export { default as I3S } from './model/I3S'
export { default as Tileset } from './model/Tileset'
```

### 6.3 TilesetEvent 事件类型

`src/modules/event/EventType.js` 中定义 `TileSetEventType`:

| 事件常量 | 事件字符串 | 说明 |
|---------|-----------|------|
| `INITIAL_TILES_LOADED` | `initialTilesLoaded` | 首批瓦片加载完成 |
| `ALL_TILES_LOADED` | `allTilesLoaded` | 所有瓦片加载完成 |
| `LOAD_PROGRESS` | `loadProgress` | 加载进度更新 |
| `TILE_FAILED` | `tileFailed` | 瓦片加载失败 |
| `TILE_LOAD` | `tileLoad` | 单个瓦片加载 |
| `TILE_UNLOAD` | `tileUnload` | 单个瓦片卸载 |
| `TILE_VISIBLE` | `tileVisible` | 瓦片进入可见区域 |

---

> **文档对照**: 本技术方案对应 [spec.md](./spec.md) 中的 FR-005-001 ~ FR-005-023 功能需求。所有接口合约已与源码实现交叉验证。
