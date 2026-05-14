# 004-overlay-primitive 模块规格说明 (spec.md)

> 项目: DC-SDK v5.0.0
> 模块: overlay/primitive — 低层级 Primitive 覆盖物
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应顶层文档: [overall-spec.md](../overall-spec.md)

---

## 1. 模块概述 (Module Overview)

### 1.1 定位与目的

004-overlay-primitive 模块是 DC-SDK 覆盖物体系的 **低层级渲染层**。与 003-overlay-vector（基于 Cesium Entity 的高层抽象）不同，本模块直接操作 Cesium Primitive API，提供对 **GPU 着色器材质、逐帧动画、复杂几何体组合** 的精细控制能力。

本模块面向需要 **高性能渲染** 或 **视觉效果定制** 的高级场景，例如：
- 动态扫描圈、尾迹线、流光线等带 Shader 动画的可视化元素
- 水面、视频纹理等需要特殊 Material 的地面覆盖
- 扩散墙、电力椭球体、灯光圆柱体等复合几何体
- 弹跳标签、弹跳图标等需要逐帧位置更新的 UI 元素

### 1.2 与其他模块的关系

```
003-overlay-vector (Entity 层 — 高层抽象，适合静态/简单标绘)
        |
        | (补充：Entity 无法实现的 Shader 效果)
        v
004-overlay-primitive (Primitive 层 — 低层控制，适合动态/效果渲染)
        |
        | (提供几何实例)
        v
005-overlay-model (3D 模型 — 独立子体系)
```

- **002-layer-system** 中的 `PrimitiveLayer` 是承载本模块所有 Primitive 的容器
- **009-material-system** 提供自定义 Material（`PolylineFlow`、`CircleScan`、`WallDiffuse` 等），本模块是其核心消费方
- **010-animation-effect** 中的效果类与本模块的 `update(frameState)` 机制协同工作

### 1.3 核心价值

> "在 Cesium Entity API 无法满足性能或视觉效果需求时，提供基于 Primitive 的替代方案，支持 GPU 级动画与自定义着色器。"

---

## 2. 用户场景 (User Stories)

### US-004-01: 高性能点/图标/标签渲染
作为前端 GIS 开发者，我希望使用 Primitive 级别的 Point、Billboard、Label 渲染大量空间点，以获得比 Entity 更高的帧率。

### US-004-02: 动态尾迹线与流光线
作为数据可视化工程师，我希望能创建带有流动动画的轨迹线（TrailLine）和流体线（FlowLine），用于展示路径、管道、河流等动态数据。

### US-004-03: 扫描圈与雷达效果
作为系统集成商，我希望能在地面添加带有扫描动画的圆形覆盖（ScanCircle），用于雷达范围、监控区域等可视化场景。

### US-004-04: 水面与视频地面覆盖
作为数字孪生开发者，我希望能在地面叠加带真实水面材质（Water）或视频流（Video）的多边形覆盖，用于水域模拟或实时监控。

### US-004-05: 弹跳动画标签/图标
作为地图应用开发者，我希望能创建带有 Y 轴弹跳动画的 Billboard 和 Label，用于 POI 高亮或告警点位标识。

### US-004-06: 电力椭球与灯光圆柱
作为智慧城市开发者，我希望能创建半椭球电力效果（ElecEllipsoid）和带光晕的圆柱灯光效果（LightCylinder），用于变电站、信号塔等基础设施的可视化。

### US-004-07: 扩散墙效果
作为安防应急开发者，我希望能创建持续向外扩散的环形墙体（DiffuseWall），用于预警区域、安全围栏等动态边界标识。

### US-004-08: 模型单体与批量渲染
作为 GIS 开发者，我希望能加载单个 3D 模型（ModelPrimitive）或以实例化方式批量渲染大量同一模型（ModelCollectionPrimitive），用于建筑、设备等要素展示。

### US-004-09: 云层装饰
作为场景设计师，我希望能在地图上叠加云纹装饰（CloudPrimitive），增强 3D 场景的视觉表现力。

---

## 3. 功能需求 (Functional Requirements)

> 遵循 RFC 2119 关键字：MUST / SHOULD / MAY

### FR-004-001: Overlay 基类继承
- 所有 Primitive 覆盖物 **MUST** 继承自 `Overlay` 基类
- 每个子类 **MUST** 在模块顶层调用 `Overlay.registerType('<type_name>')` 注册类型标识
- 每个子类 **MUST** 提供 `type` getter 返回注册的类型字符串

### FR-004-002: 位置与坐标输入
- 所有基于位置的 Primitive **MUST** 支持 `Position`（WGS84 经纬度高程 + heading/pitch/roll）作为构造参数
- 在 `_mountedHook()` 中 **MUST** 调用坐标转换 `Transform.transformWGS84ToCartesian()` 或 `Transform.transformWGS84ArrayToCartesianArray()`
- 位置属性 **MUST** 通过 getter/setter 暴露，setter 内自动更新 `_delegate`

### FR-004-003: Cesium Primitive 委托模式
- 每个 Primitive 子类 **MUST** 使用 `this._delegate` 持有对应的 Cesium 原生 Primitive 实例
- 委托对象类型可以是：
  - `Cesium.Primitive`（FlowLine, TrailLine, ElecEllipsoid, DiffuseWall）
  - `Cesium.GroundPrimitive`（Water, Video, ScanCircle）
  - `Cesium.PrimitiveCollection`（LightCylinder）
  - `Cesium.ModelInstanceCollection`（ModelCollection）
  - 普通 JS 对象（Billboard, Label, Point, Polyline, Cloud — 由 Layer 的 Cesium 集合托管）
- `_delegate` **SHOULD** 在构造时即初始化，状态设为 `State.INITIALIZED`

### FR-004-004: 材质与外观系统
- 支持自定义 Material 的 Primitive **MUST** 在 `_setAppearance()` 中配置 `Cesium.MaterialAppearance` 或 `Cesium.PolylineMaterialAppearance`
- 支持的材质类型包括但不限于：
  - `Water` — 水面材质
  - `PolylineTrail` — 尾迹线材质
  - `PolylineFlow` — 流光线材质
  - `CircleScan` — 扫描圈材质
  - `EllipsoidElectric` — 电力椭球材质
  - `WallDiffuse` — 扩散墙材质
  - `Image` — 视频/图片材质
  - `CircleRing` / `CircleRotate` / `CylinderFade` / `CylinderParticles` — 灯光圆柱复合材质

### FR-004-005: 逐帧动画生命周期
- 需要逐帧更新的 Primitive（BounceBillboard, BounceLabel, DiffuseWall, LightCylinder）**MUST** 实现 `update(frameState)` 方法
- 实现 `update()` 的 Primitive **MUST** 同时实现 `destroy()` 方法
- Layer **MUST** 在场景渲染循环中自动调用实现了 `update` 和 `destroy` 的 Primitive

### FR-004-006: 样式链式调用
- 所有 Primitive **MUST** 提供 `setStyle(style)` 方法
- `setStyle()` **MUST** 返回 `this` 以支持链式调用
- `setStyle()` **MUST** 使用 `Util.merge()` 合并样式，并过滤不可覆盖的内部属性（如 `position`、`image`、`url` 等）

### FR-004-007: 生命周期事件
- 每个 Primitive **MUST** 支持 `on()` / `off()` / `fire()` 事件订阅接口（由 `Overlay` 基类提供）
- 添加到 Layer 时 **MUST** 触发 `ADD` 事件，移除时触发 `REMOVE` 事件
- Layer ID 和 Overlay ID **MUST** 在 `_addedHook()` 中注入到 `_delegate`

### FR-004-008: 地面几何体分类
- `GroundPrimitive` 子类（Water, Video, ScanCircle）**SHOULD** 支持 `classificationType` 属性
- `Cesium.EllipsoidSurfaceAppearance` **SHOULD** 作为 GroundPrimitive 的默认外观

### FR-004-009: 弹跳动画行为
- `BounceBillboardPrimitive` 和 `BounceLabelPrimitive` **MUST** 在 Y 轴方向执行周期性弹跳
- 弹跳参数（`maxOffsetY`、`offsetAmount`）**SHOULD** 可通过样式配置

### FR-004-010: 3D 模型加载
- `ModelPrimitive` **MUST** 使用 `Cesium.Model.fromGltfAsync()` 异步加载 glTF/glb 模型
- 加载完成后 **MUST** 通过 `HeadingPitchRoll` 构建 `modelMatrix` 定位
- `ModelCollectionPrimitive` **MUST** 使用 `Cesium.ModelInstanceCollection` 实现批量实例化渲染

### FR-004-011: 复合几何体组合
- `LightCylinderPrimitive` **MUST** 使用 `Cesium.PrimitiveCollection` 组合环圈、旋转圆、渐隐圆柱、粒子柱等多个 Primitive 子元素
- 复合几何体 **MUST** 区分地面模式（`_center.alt === 0`）与空中模式，分别使用 `GroundPrimitive` 和 `Primitive`

### FR-004-012: 扩散墙动画
- `DiffuseWallPrimitive` **MUST** 在每帧更新半径和高度，形成向外扩散的可视化效果
- 扩散到最大半径后 **MUST** 自动重置为初始值，形成循环动画

### FR-004-013: 存根类型声明
- `GroundPolygonPrimitive` 和 `GroundPolylinePrimitive` **MAY** 以空类形式存在，作为未来实现的占位符

---

## 4. 关键实体 (Key Entities)

### 4.1 Overlay (抽象基类)

| 属性 | 类型 | 说明 |
|------|------|------|
| `_id` | string | 唯一标识 (UUID) |
| `_bid` | string | 业务标识 |
| `_delegate` | Object | 绑定的 Cesium 原生实例 |
| `_layer` | Layer | 所属图层引用 |
| `_state` | State | 生命周期状态 |
| `_show` | boolean | 可见性 |
| `_style` | Object | 样式配置 |
| `_overlayEvent` | OverlayEvent | 事件管理器 |

**关键方法**: `setStyle()`, `addTo()`, `remove()`, `on()`, `off()`, `_mountedHook()`, `_addedHook()`, `_removedHook()`

### 4.2 Billboard 族

| 实体 | 委托类型 | 定位输入 | 核心能力 |
|------|---------|---------|---------|
| BillboardPrimitive | Plain Object | Position + icon | 图片图标渲染 |
| BounceBillboardPrimitive | Plain Object | Position + icon | 弹跳动画图标 |
| LabelPrimitive | Plain Object | Position + text | 文字标签 |
| BounceLabelPrimitive | Plain Object | Position + text | 弹跳动画标签 |
| PointPrimitive | Plain Object | Position | 像素点 |
| CloudPrimitive | Plain Object | Position | 云纹装饰 |

### 4.3 线型族

| 实体 | 委托类型 | 定位输入 | 核心能力 |
|------|---------|---------|---------|
| PolylinePrimitive | Plain Object | Position[] | 基础折线 |
| FlowLinePrimitive | Cesium.Primitive | Position[] + width | 流光线 (PolylineFlow 材质) |
| TrailLinePrimitive | Cesium.Primitive | Position[] + width | 尾迹线 (PolylineTrail 材质) |

### 4.4 地面面型族

| 实体 | 委托类型 | 定位输入 | 核心能力 |
|------|---------|---------|---------|
| WaterPrimitive | Cesium.GroundPrimitive | Position[] + holes | 水面 (Water 材质) |
| VideoPrimitive | Cesium.GroundPrimitive | Position[] + video | 视频纹理 |
| ScanCirclePrimitive | Cesium.GroundPrimitive | Position + radius | 扫描圈 (CircleScan 材质) |

### 4.5 3D 几何体族

| 实体 | 委托类型 | 定位输入 | 核心能力 |
|------|---------|---------|---------|
| ElecEllipsoidPrimitive | Cesium.Primitive | Position + radius (x,y,z) | 半椭球电力效果 |
| DiffuseWallPrimitive | Cesium.Primitive | Center + radius + height | 扩散墙动画 |
| LightCylinderPrimitive | Cesium.PrimitiveCollection | Center + length + top/bottomRadius | 灯光圆柱组合体 |

### 4.6 模型族

| 实体 | 委托类型 | 定位输入 | 核心能力 |
|------|---------|---------|---------|
| ModelPrimitive | Promise\<Cesium.Model\> | Position + modelUrl | 单模型异步加载 |
| ModelCollectionPrimitive | Cesium.ModelInstanceCollection | Position[] + modelUrl | 批量实例化渲染 |

### 4.7 存根类型

| 实体 | 状态 | 说明 |
|------|------|------|
| GroundPolygonPrimitive | 空类 | 地面多边形 (待实现) |
| GroundPolylinePrimitive | 空类 | 地面折线 (待实现) |

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-004-01: 基础 Primitive 创建与显示
**Given** 一个已初始化的 Viewer 和 PrimitiveLayer
**When** 创建任意 Primitive 实例并调用 `addOverlay()`
**Then** Primitive 应在 3D 场景中正确渲染
**And** `overlay.state` 应为 `State.ADDED`
**And** 切换 `overlay.show = false` 后应隐藏

### AS-004-02: 样式动态更新
**Given** 一个已添加到场景的 Primitive
**When** 调用 `primitive.setStyle({ color: Color.RED, ... })`
**Then** Primitive 外观应实时更新
**And** 方法应返回同一实例引用 (`return this`)

### AS-004-03: 弹跳动画
**Given** 一个 `BounceBillboardPrimitive` 添加到场景
**When** 场景持续渲染
**Then** Billboard 应在 Y 轴方向做周期性往复运动
**And** 偏移量应在 `0` 到 `-maxOffsetY` 之间循环

### AS-004-04: 扩散墙循环
**Given** 一个 `DiffuseWallPrimitive` 添加到场景
**When** 场景持续渲染
**Then** 墙体半径应从 `minRadius` 向外扩散至 `radius`
**And** 扩散完成后自动重置并重新开始

### AS-004-05: 模型异步加载
**Given** 一个有效的 glTF/glb 文件 URL
**When** 创建 `ModelPrimitive(url)` 并添加到场景
**Then** 模型应在加载完成后自动定位到指定坐标
**And** `_delegate` 应为解析后的 `Cesium.Model` 实例

### AS-004-06: 批量实例化
**Given** 多个坐标位置和一个模型 URL
**When** 创建 `ModelCollectionPrimitive(positions, url)` 并添加到场景
**Then** 每个位置应渲染一个模型实例
**And** 所有实例共享同一几何体，内存高效

### AS-004-07: 地面分类
**Given** 一个 `WaterPrimitive` 或 `ScanCirclePrimitive`
**When** 设置 `classificationType` 属性
**Then** Primitive 应只对指定类型的几何体进行分类（地形/3D Tiles/两者）

---

## 6. 非功能需求 (Non-Functional Requirements)

### NFR-004-01: 性能
- Primitive 批量渲染性能 **MUST** 显著优于同等的 Entity 方案（在 10,000+ 点/图标场景下，帧率不低于 Entity 方案的 2 倍）
- `update(frameState)` 方法 **MUST** 避免在每帧创建新对象（应重用已有几何体实例）

### NFR-004-02: 兼容性
- 所有 Primitive **MUST** 在 Cesium `^1.137.0` 及可预见的后续版本中正常工作
- 不支持 WebGL 1.0 的环境 **SHOULD** 优雅降级（Cesium 原生行为）

### NFR-004-03: 可维护性
- 每个 Primitive 文件 **SHOULD** 遵循统一的代码骨架：constructor → getters/setters → `_mountedHook()` → `setStyle()` → `registerType()`
- 新增 Primitive 类型 **MUST** 在 `src/modules/overlay/index.js` 中注册导出

### NFR-004-04: 内存管理
- 实现了 `update()` 的 Primitive **MUST** 同时实现 `destroy()` 以防止内存泄漏
- `Cesium.destroyObject()` **SHOULD** 用于手动清理

### NFR-004-05: 坐标系一致性
- 所有空间输入 **MUST** 以 WGS84 经纬度高程为基准
- 内部坐标转换 **MUST** 统一使用 `Transform` 工具类

---

## 7. 需求追溯矩阵 (Requirements Traceability)

| 需求编号 | 用户场景 | 对应实体 | 优先级 |
|---------|---------|---------|--------|
| FR-004-001 | US-004-01 ~ US-004-09 | Overlay 基类 + 所有子类 | MUST |
| FR-004-002 | US-004-01 ~ US-004-09 | 所有位置感知 Primitive | MUST |
| FR-004-003 | US-004-01 ~ US-004-09 | 所有子类 | MUST |
| FR-004-004 | US-004-02, US-004-03, US-004-04 | FlowLine, TrailLine, ScanCircle, ElecEllipsoid 等 | MUST |
| FR-004-005 | US-004-05, US-004-07 | BounceBillboard, BounceLabel, DiffuseWall, LightCylinder | MUST |
| FR-004-006 | US-004-01 ~ US-004-09 | 所有子类 | MUST |
| FR-004-007 | US-004-01 ~ US-004-09 | 所有子类 | MUST |
| FR-004-008 | US-004-04 | Water, Video, ScanCircle | SHOULD |
| FR-004-009 | US-004-05 | BounceBillboard, BounceLabel | MUST |
| FR-004-010 | US-004-08 | ModelPrimitive, ModelCollectionPrimitive | MUST |
| FR-004-011 | US-004-06 | LightCylinderPrimitive | MUST |
| FR-004-012 | US-004-07 | DiffuseWallPrimitive | MUST |
| FR-004-013 | — | GroundPolygonPrimitive, GroundPolylinePrimitive | MAY |
