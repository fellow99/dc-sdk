# 005-overlay-model 规格说明 (spec.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应源码: `src/modules/overlay/model/`

---

## 1. 模块概述 (Module Overview)

### 1.1 定位与目的

005-overlay-model 模块是 DC-SDK Overlay 体系中的 **3D 模型叠加子模块**，负责将三维模型数据加载并渲染到地球场景中。本模块覆盖三种主流 3D 数据格式：glTF/GLB 单体模型、3D Tiles (B3DM/I3DM/PNTS) 瓦片集、以及 ArcGIS I3S (Indexed 3D Scene Layer) 标准。所有类均继承自 `Overlay` 基类，遵循统一的叠加层生命周期（初始化 -> 挂载 -> 操作 -> 事件响应 -> 移除），使开发者能够以一致的 API 将各类 3D 资产集成到 WebGIS 应用中。

### 1.2 模块定位

- **所属领域**: Overlay (叠加层) -- 可视化图层中的数据元素
- **上级模块**: `src/modules/overlay/` -- Overlay 系统，与 vector (矢量)、primitive (图元)、dynamic (动态)、plot (标绘) 并列
- **模块编号**: 005 (Architecture 中的 Model 层)
- **使用场景**: 城市级 BIM 模型展示、倾斜摄影模型加载、工业设备单体模型放置、地下管线 3D Tiles 可视化、ArcGIS 场景服务集成

### 1.3 注册类型

本模块通过 `Overlay.registerType()` 在框架全局类型系统中注册了三种 overlay 类型:

| 注册类型 | 对应类 | 底层 Cesium 对象 | 数据格式 |
|---------|--------|-----------------|---------|
| `model` | `Model` | `Cesium.Entity` (model 属性) | glTF / GLB |
| `tileset` | `Tileset` | `Cesium.Cesium3DTileset` (Promise) | 3D Tiles (B3DM, I3DM, PNTS) |
| `i3s` | `I3S` | `Cesium.I3SDataProvider` (Promise) | ArcGIS I3S Scene Layer |

### 1.4 设计共性

所有 Model overlay 共享以下设计特征:

- **委托模式 (Delegation)**: 每个类将 Cesium 原生对象封装为 `this._delegate`，不继承 Cesium 类层次结构
- **Promise 异步模式**: `Tileset` 和 `I3S` 的 `_delegate` 为 Promise 类型，提供 `ready(callback)` 方法确保在数据就绪后操作
- **类型注册**: 每个类在文件末尾调用 `Overlay.registerType(typeName)` 完成框架注册
- **状态管理**: 继承 `Overlay._state`，初始状态为 `State.INITIALIZED`，通过生命周期事件 ADD / REMOVE 驱动状态流转
- **链式调用**: 所有配置方法返回 `this`，支持链式编程风格

---

## 2. 用户故事 (User Stories)

### US-005-01: 单体 3D 模型加载

> 作为开发者，我可以在指定地理位置放置一个 glTF/GLB 格式的 3D 模型，以便在场景中展示单个物体（如建筑物、设备、人物）。

### US-005-02: 模型姿态与位置控制

> 作为开发者，我可以设置 3D 模型的经度、纬度、高度、朝向 (heading)、俯仰 (pitch) 和翻滚 (roll) 角度，以便精确控制模型在三维空间中的位姿。

### US-005-03: 模型自动旋转

> 作为开发者，我可以为单体模型设置一个旋转角速度，使其持续绕垂直轴旋转，以便展示模型的各个侧面（如产品展示、设备演示）。

### US-005-04: 模型样式定制

> 作为开发者，我可以为单体模型设置材质属性、颜色、缩放等 Cesium Model 样式参数，以改变模型的视觉表现。

### US-005-05: 3D Tiles 瓦片集加载

> 作为开发者，我可以通过 URL 加载一个 3D Tiles 数据集的 tileset.json 入口文件，以便在场景中渲染大规模三维瓦片数据（如倾斜摄影、BIM、点云）。

### US-005-06: Tileset 地理定位

> 作为开发者，我可以将 3D Tileset 整体平移至指定的 WGS84 坐标位置，并调整其 heading / pitch / roll 朝向，以便将瓦片数据与底图匹配。

### US-005-07: Tileset 高程调整

> 作为开发者，我可以通过相对或绝对高程偏移调整 Tileset 的高度位置，或将其 clamp 到地面，以便纠正数据的高程偏差。

### US-005-08: Tileset 缩放控制

> 作为开发者，我可以对 Tileset 应用统一缩放因子，以便适配不同比例尺的数据。

### US-005-09: Tileset 样式与属性

> 作为开发者，我可以为 Tileset 应用 `Cesium3DTileStyle` 样式表达式，或按瓦片要素属性条件动态注入属性值，以便实现条件化渲染（如按高度着色、高亮特定要素）。

### US-005-10: Tileset 分割方向

> 作为开发者，我可以设置 Tileset 的 splitDirection 参数，以便在场景分割视图中控制瓦片集的可见侧。

### US-005-11: Tileset 自定义着色器

> 作为开发者，我可以为 Tileset 注入 `CustomShader`，以便实现顶点级或片元级的自定义渲染效果。

### US-005-12: Tileset 事件监听

> 作为开发者，我可以订阅 Tileset 的生命周期事件（如瓦片可见、加载完成），以便在特定时机触发自定义逻辑。

### US-005-13: I3S 图层加载

> 作为开发者，我可以通过 URL 加载 ArcGIS I3S (Indexed 3D Scene Layer) 标准的三维场景图层，以便集成 ArcGIS 生态的 3D 数据。

### US-005-14: 异步就绪回调

> 作为开发者，我可以通过 `ready(callback)` 方法在 Tileset 或 I3S 数据异步加载完成后获得实例引用，以便在数据就绪后执行后续操作。

---

## 3. 功能需求 (Functional Requirements)

> 关键词: MUST (必须), SHOULD (应该), MAY (可以) 遵循 RFC 2119 规范。

### FR-005-001: 单体模型创建

- **描述**: 系统 MUST 支持通过 `new Model(position, modelUrl)` 构造函数创建单体 3D 模型 overlay。
- **输入**: `position` (Position 类型，含 lng/lat/alt/heading/pitch/roll)、`modelUrl` (string，glTF/GLB 资源路径)
- **输出**: 一个已初始化的 `Model` 实例，`_state` 为 `State.INITIALIZED`

### FR-005-002: 模型位置设置

- **描述**: 系统 MUST 支持通过 `position` setter 设置或更新模型的地理位置。设置位置时 SHOULD 同时将 WGS84 坐标转换为笛卡尔坐标并设置 entity.position，SHOULD 同步设置 orientation 使其朝向正确。
- **约束**: 位置变更 MUST 触发委托对象的 position 和 orientation 更新。

### FR-005-003: 模型 URI 设置

- **描述**: 系统 MUST 支持通过 `modelUrl` setter 设置 glTF/GLB 资源的 URI。设置 URI 时 MUST 更新 `_delegate.model.uri`。

### FR-005-004: 模型自动旋转

- **描述**: 系统 MUST 支持通过 `rotateAmount` setter 设定每帧旋转增量（角度/帧）。设定后，系统 MUST 使用 `CallbackProperty` 持续更新模型 heading。当累计 heading 达到 +/-360 度时，SHOULD 归零。
- **约束**: 当 `rotateAmount` 不为 0 时，`position` setter SHOULD 不再覆盖 orientation，以避免与自动旋转冲突。

### FR-005-005: 模型样式合并

- **描述**: 系统 MUST 支持通过 `setStyle(style)` 方法为模型应用样式参数。传入的样式对象 MUST 排除 `uri` 属性（避免覆盖模型 URL），并合并到 `_delegate.model` 中。
- **返回值**: `setStyle` MUST 返回 `this` 以支持链式调用。

### FR-005-006: 从 Entity 反构模型

- **描述**: 系统 MUST 提供静态工厂方法 `Model.fromEntity(entity, modelUrl)`，从 Cesium Entity 对象反解析出地理位置和 properties，构造一个新的 `Model` 实例。
- **用途**: 支持从数据源（如 CZML、GeoJSON）中恢复出 overlay 对象。

### FR-005-007: Tileset 创建

- **描述**: 系统 MUST 支持通过 `new Tileset(url, options)` 构造函数创建 3D Tileset overlay。底层 MUST 使用 `Cesium.Cesium3DTileset.fromUrl(url, options)`，返回 Promise 形式的 delegate。
- **输入**: `url` (string，tileset.json 入口)、`options` (可选 object，Cesium3DTileset 构造选项)

### FR-005-008: Tileset 异步就绪

- **描述**: 系统 MUST 提供 `ready(callback)` 方法。当 `_delegate` Promise resolve 后，MUST 调用 `callback(tileset)`。该方法 MUST 返回 `this` 以支持链式调用。

### FR-005-009: Tileset 位置与姿态

- **描述**: 系统 MUST 支持通过 `setPosition(position)` 将 Tileset 整体移动到指定 WGS84 坐标位置，并通过 heading/pitch/roll 参数进行旋转。系统 MUST 使用 ENU (East-North-Up) 固定坐标系和矩阵变换实现定位。
- **返回值**: `setPosition` MUST 返回 `this`。

### FR-005-010: Tileset 相对旋转

- **描述**: 系统 MUST 支持通过 `setHeadingPitchRoll(heading, pitch, roll)` 在当前变换矩阵基础上叠加旋转，不改变位置。

### FR-005-011: Tileset 贴地

- **描述**: 系统 MUST 支持通过 `clampToGround()` 将 Tileset 整体高度归零（相对于 bounding sphere 底部），实现贴地效果。

### FR-005-012: Tileset 高程调整

- **描述**: 系统 MUST 支持通过 `setHeight(height, isAbsolute)` 调整 Tileset 的高度。`isAbsolute` 为 `false`（默认）时在现有高度基础上增加偏移；为 `true` 时设置为绝对高度。

### FR-005-013: Tileset 缩放

- **描述**: 系统 MUST 支持通过 `setScale(scale)` 对 Tileset 应用统一缩放。`scale` 参数 MUST 大于 0 且不等于 1 时才生效。

### FR-005-014: Tileset 样式

- **描述**: 系统 MUST 支持通过 `setStyle(style)` 传入 `Cesium3DTileStyle` 实例并应用到 Tileset。系统 SHOULD 在 delegate resolve 后执行样式设置。

### FR-005-015: Tileset 属性注入

- **描述**: 系统 MUST 支持通过 `setProperties(properties)` 设置一组属性规则。系统 MUST 监听 `tileVisible` 事件，在每块瓦片可见时遍历其 features，按 `key` + `keyValue` 匹配条件为 feature 注入 `propertyName` / `propertyValue`。

### FR-005-016: Tileset 分割方向

- **描述**: 系统 MUST 支持通过 `setSplitDirection(splitDirection)` 设置 Tileset 在场景分割视图中的可见方向。

### FR-005-017: Tileset 自定义着色器

- **描述**: 系统 MAY 支持通过 `setCustomShader(customShader)` 为 Tileset 应用 `CustomShader`，实现自定义渲染效果。

### FR-005-018: Tileset 事件订阅

- **描述**: 系统 MUST 支持通过 `on(type, callback, context)` 订阅 Tileset 的 overlay 事件和 tileset 事件。`off(type, callback, context)` MUST 支持取消订阅。两个方法 MUST 返回 `this`。

### FR-005-019: Tileset 可见性控制

- **描述**: 系统 MUST 支持通过 `show` setter 控制 Tileset 的可见性。由于 delegate 是异步的，系统 MUST 在 Promise resolve 后设置 `tileset.show`。

### FR-005-020: I3S 图层创建

- **描述**: 系统 MUST 支持通过 `new I3S(url, options)` 构造函数创建 ArcGIS I3S 图层 overlay。底层 MUST 使用 `Cesium.I3SDataProvider.fromUrl(url, options)`。

### FR-005-021: I3S 就绪回调

- **描述**: 系统 MUST 提供 `ready(callback)` 方法（同 Tileset），在 I3S delegate resolve 后调用回调。

### FR-005-022: 统一 overlay 生命周期集成

- **描述**: 所有 Model overlay 类 MUST 继承 `Overlay` 基类，获得 `show`、`attr`、`allowDrillPicking`、`contextMenu`、`overlayEvent` 等内置属性与方法。`_mountedHook()` 方法 SHOULD 在挂载阶段（ADD 事件触发后）自动执行位置与 URL 初始化。

### FR-005-023: 不可用操作保护

- **描述**: 在 I3S 和 Tileset 上调用 `setLabel(text, textStyle)` 时，系统 SHOULD 输出警告提示 "not support this function" 并返回 `this`，避免静默失败。

---

## 4. 关键实体 (Key Entities)

### 4.1 Model (单体 3D 模型)

单体 3D 模型 overlay，基于 Cesium Entity 的 model 属性实现。

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Cesium.Entity` | 封装的 Cesium Entity 实例，model 属性容纳 glTF 模型 |
| `_position` | `Position` | WGS84 位置（含 lng/lat/alt/heading/pitch/roll） |
| `_modelUrl` | `string` | glTF/GLB 资源 URI |
| `_rotateAmount` | `number` | 每帧自旋角度增量（度/帧） |
| `_state` | `State` | 生命周期状态（初始值: `INITIALIZED`） |
| `_style` | `object` | 累积样式属性 |

**核心方法**: `setStyle(style)`, `Model.fromEntity(entity, modelUrl)`

### 4.2 Tileset (3D Tiles 瓦片集)

3D Tiles 瓦片集 overlay，基于 Cesium3DTileset 实现，采用 Promise 异步模式。

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Promise<Cesium.Cesium3DTileset>` | 异步 Cesium3DTileset 实例 |
| `_tilesetEvent` | `TilesetEvent` | Tileset 专用事件转发器 |
| `_tileVisibleCallback` | `function` | tileVisible 事件回调引用，用于取消监听 |
| `_properties` | `Array<{key, keyValue, propertyName, propertyValue}>` | 属性注入规则集 |
| `_style` | `Cesium.Cesium3DTileStyle` | 瓦片样式 |

**核心方法**: `setPosition`, `setHeadingPitchRoll`, `clampToGround`, `setHeight`, `setScale`, `setStyle`, `setProperties`, `setSplitDirection`, `setCustomShader`, `on`, `off`, `ready`

### 4.3 I3S (ArcGIS I3S 图层)

ArcGIS I3S (Indexed 3D Scene Layer) 图层 overlay，基于 Cesium.I3SDataProvider 实现。

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Promise<Cesium.I3SDataProvider>` | 异步 I3SDataProvider 实例 |
| `_state` | `State` | 生命周期状态（初始值: `INITIALIZED`） |

**核心方法**: `ready(callback)`

### 4.4 继承关系

```
Overlay (基类)
├── Model    (type: 'model')
├── Tileset  (type: 'tileset')
└── I3S      (type: 'i3s')
```

所有子类共享基类属性和方法：`overlayId`, `id`, `show`, `attr`, `allowDrillPicking`, `contextMenu`, `overlayEvent`, `delegate`, `state`, `_mountedHook`, `setLabel`, `setStyle` (base), `remove`, `addTo`, `on`, `off`, `fire`.

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-005-01: 单体模型加载与展示

```
Given: 开发者创建了 Model(position, "path/to/model.glb") 实例
When:  该 Model 被添加到一个 Layer 中（触发 ADD 事件 -> _mountedHook）
Then:  场景中应在指定位置渲染出 glTF 模型
And:   模型的 heading/pitch/roll 应与 position 参数一致
```

### AS-005-02: 模型自动旋转

```
Given: 开发者设置了 model.rotateAmount = 0.5
When:  场景每帧渲染
Then:  model 的 heading 每帧增加 0.5 度
And:   当 heading >= 360 或 <= -360 时归零
```

### AS-005-03: 模型样式应用

```
Given: 开发者调用 model.setStyle({ color: { rgba: [255, 0, 0, 255] }, scale: 2.0 })
When:  样式设置完成
Then:  模型呈现红色且放大 2 倍
And:   setStyle 返回 model 自身（链式支持）
```

### AS-005-04: Tileset 加载与定位

```
Given: 开发者创建 Tileset("http://example.com/tileset.json")
When:  调用 tileset.setPosition({ lng: 116.39, lat: 39.91, alt: 100, heading: 0, pitch: -45, roll: 0 })
And:   tileset.ready(callback) 中 callback 被调用
Then:  瓦片集应出现在指定坐标位置
And:   姿态符合 heading/pitch/roll 参数
```

### AS-005-05: Tileset 贴地

```
Given: 一个 Tileset 已加载，其 bounding sphere 中心高度为 500m
When:  调用 tileset.clampToGround()
Then:  Tileset 整体下移，使底部贴合地面
```

### AS-005-06: Tileset 属性注入

```
Given: 开发者设置了 tileset.setProperties([{ key: 'building', keyValue: 'school', propertyName: 'color', propertyValue: '#FF0' }])
When:  瓦片进入可见区域
Then:  building="school" 的 feature 被注入 color 属性值为 #FF0
```

### AS-005-07: I3S 图层加载

```
Given: 开发者创建 I3S("http://example.com/SceneServer/layers/0")
When:  调用 i3s.ready(callback)
Then:  callback 在数据加载完成后被调用
And:   I3S 数据在场景中正确渲染
```

### AS-005-08: 从 Entity 恢复 Model

```
Given: 一个 Cesium Entity 具有 position 和 properties
When:  调用 Model.fromEntity(entity, "model.glb")
Then:  返回一个包含相同位置和属性的 Model 实例
```

### AS-005-09: I3S 不支持操作提示

```
Given: 开发者调用 i3s.setLabel("text", {})
When:  方法执行
Then:  控制台输出警告 "not support this function"
And:   返回 this，不抛出异常
```

---

## 6. 非功能需求 (Non-Functional Requirements)

### NFR-005-001: 性能 - 大模型加载

- 单个 Tileset overlay 加载百万级瓦片时，系统 SHOULD 不阻塞主线程。Cesium3DTileset 自身的 LOD (Level of Detail) 机制 SHOULD 保障渲染性能。

### NFR-005-002: 性能 - 自动旋转开销

- `rotateAmount` 使用 `CallbackProperty` 实现，系统 SHOULD 确保非激活状态（无场景渲染帧）下不产生额外计算。

### NFR-005-003: 兼容性

- 系统 MUST 支持 CesiumJS ^1.137.0 版本的所有特性，包括 `Cesium3DTileset.fromUrl` 和 `I3SDataProvider.fromUrl` API。

### NFR-005-004: 错误处理

- 所有异步操作（Tileset/I3S 加载）SHOULD 通过 Promise 链传递错误。开发者 SHOULD 通过 `ready()` 回调或 Promise.catch 捕获加载失败。

### NFR-005-005: 链式调用

- 所有返回 `this` 的方法 MUST 保持链式调用一致性，包括 `setStyle`, `setPosition`, `ready`, `on`, `off`, `clampToGround`, `setHeight`, `setScale`, `setProperties`, `setSplitDirection`, `setCustomShader`, `setHeadingPitchRoll`。

### NFR-005-006: 内存管理

- 当 Model overlay 从 Layer 中移除时（REMOVE 事件），系统 SHOULD 清理 delegate 引用，允许垃圾回收机制回收相关 3D 资源。

---

> **文档对照**: 本规格说明对应 [plan.md](./plan.md) 中的技术方案实现。功能需求索引 FR-005-001 ~ FR-005-023 在 plan.md 中均有对应实现策略。
