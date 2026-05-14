# 004-overlay-primitive 技术实施计划 (plan.md)

> 项目: DC-SDK v5.0.0
> 模块: overlay/primitive
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应规格: [spec.md](./spec.md)
> 对应顶层文档: [overall-plan.md](../overall-plan.md), [overall-data-model.md](../overall-data-model.md), [overall-api.md](../overall-api.md)

---

## 1. 技术上下文 (Technical Context)

### 1.1 运行时环境

- **平台**: 浏览器 (WebGL 1.0/2.0)
- **渲染引擎**: Cesium `^1.137.0` WebGL 引擎
- **模块系统**: ES Module
- **依赖**: `Overlay` 基类、`Transform` 坐标转换、`Parse` 数据解析、`Util` 工具、`State` 枚举、`OverlayEvent` 事件

### 1.2 Primitive 与 Entity 的核心差异

| 维度 | Entity (003-overlay-vector) | Primitive (004-overlay-primitive) |
|------|---------------------------|---------------------------------|
| 抽象层级 | 高层 (Cesium.Entity) | 低层 (Cesium.Primitive / 原生对象) |
| 性能 | 一般 (每个 Entity 独立渲染) | 高 (批量几何体、共享顶点缓冲) |
| 材质控制 | Cesium Material 有限 | 自定义 Shader Material 灵活 |
| 逐帧动画 | 依赖 Cesium Property 系统 | 直接实现 `update(frameState)` |
| 使用复杂度 | 低 (声明式) | 中 (需手动管理几何体与外观) |
| 适用场景 | 常规标绘、数据展示 | 视觉效果、高性能渲染、动态 Shader |

### 1.3 Cesium Primitive 体系在本模块中的映射

```
Cesium.Primitive
  ├── FlowLinePrimitive      (PolylineGeometry + PolylineFlow Material)
  ├── TrailLinePrimitive     (PolylineGeometry + PolylineTrail Material)
  ├── ElecEllipsoidPrimitive (EllipsoidGeometry + EllipsoidElectric Material)
  └── DiffuseWallPrimitive   (WallGeometry + WallDiffuse Material, 异步: false)

Cesium.GroundPrimitive
  ├── WaterPrimitive         (PolygonGeometry + Water Material)
  ├── VideoPrimitive         (PolygonGeometry + Image Material)
  └── ScanCirclePrimitive    (EllipseGeometry + CircleScan Material)

Cesium.PrimitiveCollection
  └── LightCylinderPrimitive (Ring + RotateCircle + FadeCylinder + Particles)

Cesium.ModelInstanceCollection
  └── ModelCollectionPrimitive (批量实例化)

Cesium.Model.fromGltfAsync() [Promise]
  └── ModelPrimitive

Layer Collection 托管的 Plain Object
  ├── BillboardPrimitive     (this._layer.billboards)
  ├── BounceBillboardPrimitive (同上 + update/destroy)
  ├── LabelPrimitive         (this._layer.labels)
  ├── BounceLabelPrimitive   (同上 + update/destroy)
  ├── PointPrimitive         (this._layer.points)
  ├── PolylinePrimitive      (this._layer.polylines)
  └── CloudPrimitive         (this._layer.clouds)
```

---

## 2. 项目章程合规性检查 (Constitution Compliance)

| 原则 | 状态 | 证据 |
|------|------|------|
| 委托而非继承 (Delegation Over Inheritance) | ✅ | 所有 Primitive 通过 `this._delegate` 持有 Cesium 原生对象而非继承；Overlay 基类提供统一接口 |
| 集中式模块导出 (Centralized Module Exports) | ✅ | `src/modules/overlay/index.js` 显式 `export` 所有 17 个已实现 Primitive |
| ES Module 架构 (ES Module Architecture) | ✅ | 每个 Primitive 文件使用 `export default ClassName` 导出 |
| 统一生命周期 (Unified Lifecycle) | ✅ | 所有子类实现 `_mountedHook()`，由基类 `_onAdd()` 统一调度 |
| 全局参数系统 (Global Parameter System) | — | 本模块未使用 `setParam/getParam`，坐标转换直接使用 `Transform` 工具类 |

---

## 3. 数据模型 (Data Model)

### 3.1 Primitive 渲染状态机

```
[INITIALIZED] ── addTo(layer) ──→ [_mountedHook executed]
                                       │
                                       v
                                  [_onAdd called]
                                       │
                          ┌────────────┼────────────┐
                          v            v            v
                  Entity Layer   Primitive Layer  Self-update
                  (delegate.     (delegate.add)   (layer.add(this))
                   entities.add)
                                       │
                                       v
                                  [_addedHook]
                                       │
                                       v
                                  [ADDED]
                                       │
                                  remove()
                                       │
                                       v
                                  [REMOVED]
```

### 3.2 覆盖物类型注册表 (OverlayType Registry)

所有 Primitive 类型通过 `Overlay.registerType()` 注册到 `OverlayType` 小写映射表：

| 注册类型键 | 类名 | 注册字符串 |
|-----------|------|-----------|
| `BILLBOARD_PRIMITIVE` | BillboardPrimitive | `billboard_primitive` |
| `BOUNCE_BILLBOARD_PRIMITIVE` | BounceBillboardPrimitive | `bounce_billboard_primitive` |
| `BOUNCE_LABEL_PRIMITIVE` | BounceLabelPrimitive | `bounce_label_primitive` |
| `CLOUD_PRIMITIVE` | CloudPrimitive | `cloud_primitive` |
| `DIFFUSE_WALL_PRIMITIVE` | DiffuseWallPrimitive | `diffuse_wall_primitive` |
| `ELEC_ELLIPSOID_PRIMITIVE` | ElecEllipsoidPrimitive | `elec_ellipsoid_primitive` |
| `FLOW_LINE_PRIMITIVE` | FlowLinePrimitive | `flow_line_primitive` |
| `LABEL_PRIMITIVE` | LabelPrimitive | `label_primitive` |
| `LIGHT_CYLINDER_PRIMITIVE` | LightCylinderPrimitive | `light-cylinder-primitive` |
| `MODEL_COLLECTION_PRIMITIVE` | ModelCollectionPrimitive | `model_collection_primitive` |
| `MODEL_PRIMITIVE` | ModelPrimitive | `model_primitive` |
| `POINT_PRIMITIVE` | PointPrimitive | `point_primitive` |
| `POLYLINE_PRIMITIVE` | PolylinePrimitive | `polyline_primitive` |
| `SCAN_CIRCLE_PRIMITIVE` | ScanCirclePrimitive | `scan_circle_primitive` |
| `TRAIL_LINE_PRIMITIVE` | TrailLinePrimitive | `trail_line_primitive` |
| `VIDEO_PRIMITIVE` | VideoPrimitive | `video_primitive` |
| `WATER_PRIMITIVE` | WaterPrimitive | `water_primitive` |

> 注: `GroundPolygonPrimitive` 和 `GroundPolylinePrimitive` 未调用 `registerType()`，当前为空存根。

---

## 4. 接口契约 (Interface Contracts)

### 4.1 公共构造签名

```javascript
// 点/图标/标签类
new PointPrimitive(position: Position)                          // FR-004-002
new BillboardPrimitive(position: Position, icon: String)        // FR-004-002
new BounceBillboardPrimitive(position: Position, icon: String)  // FR-004-002, FR-004-009
new LabelPrimitive(position: Position, text: String)            // FR-004-002
new BounceLabelPrimitive(position: Position, text: String)      // FR-004-002, FR-004-009
new CloudPrimitive(position: Position)                          // FR-004-002

// 线型类
new PolylinePrimitive(positions: Position[])                    // FR-004-002
new FlowLinePrimitive(positions: Position[], width?: Number)    // FR-004-002, FR-004-004
new TrailLinePrimitive(positions: Position[], width?: Number)   // FR-004-002, FR-004-004

// 地面面型类
new WaterPrimitive(positions: Position[], holes?: Position[][]) // FR-004-002, FR-004-004, FR-004-008
new VideoPrimitive(positions: Position[], video: HTMLVideoElement|String) // FR-004-002, FR-004-004
new ScanCirclePrimitive(position: Position, radius: Number)     // FR-004-002, FR-004-004

// 3D 几何体类
new ElecEllipsoidPrimitive(position: Position, radius?: {x,y,z}) // FR-004-002, FR-004-004
new DiffuseWallPrimitive(center: Position, radius: Number, height: Number) // FR-004-005, FR-004-012
new LightCylinderPrimitive(center: Position, length: Number, topRadius: Number, bottomRadius: Number) // FR-004-011

// 模型类
new ModelPrimitive(position: Position, modelUrl: String)        // FR-004-010
new ModelCollectionPrimitive(positions: Position[], modelUrl: String) // FR-004-010
```

### 4.2 统一实例接口

每个 Primitive 实例提供以下公共接口（继承自 `Overlay` 基类 + 子类实现）：

| 接口 | 签名 | 需求 |
|------|------|------|
| `addTo` | `(layer: Layer) → this` | FR-004-001, FR-004-007 |
| `remove` | `() → this` | FR-004-007 |
| `setStyle` | `(style: Object) → this` | FR-004-006 |
| `on` | `(type: String, cb: Function, ctx?: Object) → this` | FR-004-007 |
| `off` | `(type: String, cb: Function, ctx?: Object) → this` | FR-004-007 |
| `fire` | `(type: String, params?: Object) → this` | FR-004-007 |
| `show` | `get/set: Boolean` | — |
| `type` | `get: String` | FR-004-001 |
| `delegate` | `get: Object` | FR-004-003 |
| `state` | `get: State` | — |

### 4.3 可选生命周期接口

| 接口 | 适用类型 | 需求 |
|------|---------|------|
| `update(frameState)` | BounceBillboard, BounceLabel, DiffuseWall, LightCylinder | FR-004-005 |
| `destroy()` | 同上 | FR-004-005, NFR-004-04 |

### 4.4 与 PrimitiveLayer 的协作契约

当 Primitive 添加到 `PrimitiveLayer` 时：

1. Layer 调用 `overlay._overlayEvent.fire(ADD, layer)` → 触发 `Overlay._onAdd()`
2. `_onAdd()` 调用 `_mountedHook()`（子类在此完成坐标转换和外观配置）
3. 根据类型分派：
   - 若 `Overlay._getLayerCollection(type)` 返回集合 → 通过 `collection.add()` 注册到 Cesium 集合
   - 对于 `update()/destroy()` 类型的 Primitive → 直接添加到 Layer 的 PrimitiveCollection
   - 否则 → `layer.delegate.add(delegate)` 添加到 Cesium 场景
4. `_addedHook()` 注入 `layerId` 和 `overlayId`
5. `_state = State.ADDED`

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 架构决策: 为什么用 Primitive 而非 Entity

本模块的存在源于 Cesium 两种渲染路径的根本差异：

```
Entity (003-overlay-vector)
  ├── 自动管理 Geometry + Appearance
  ├── 适合: 声明式标绘、少量要素、快速原型
  └── 限制: 无法精细控制 Shader、材质选项有限

Primitive (004-overlay-primitive)
  ├── 手动管理 GeometryInstance + Appearance + Material
  ├── 适合: 批量要素、自定义 Shader 动画、视觉效果
  └── 优势: 直接访问 GPU 管线、可组合多几何体
```

**决策**: 本模块走 Primitive 路径，每个覆盖物类封装 `Cesium.Primitive` / `Cesium.GroundPrimitive` 等底层对象，通过 DC-SDK 的 `Overlay` 基类提供统一的上层接口。

### 5.2 三种委托模式

根据 Cesium 委托对象的不同，本模块采用了三种处理模式：

**模式 A: Layer 集合托管**（Billboard, BounceBillboard, Label, BounceLabel, Point, Polyline, Cloud）
- `_delegate` 为普通 JS 对象（含 `position`, `image`, `text` 等属性）
- `Overlay._getLayerCollection(type)` 根据类型返回 `this._layer.points/billboards/labels/polylines/clouds`
- 上述集合是 Cesium 的 `BillboardCollection` / `LabelCollection` / `PointCollection` 等
- 这些集合提供 GPU 实例化批量渲染

**模式 B: 场景直接添加**（FlowLine, TrailLine, ElecEllipsoid, ScanCircle, Water, Video, ModelCollection）
- `_delegate` 为 `Cesium.Primitive` / `GroundPrimitive` / `ModelInstanceCollection` 等
- 直接通过 `this._layer.delegate.add(this._delegate)` 添加到 Cesium 场景
- 每个实例独立绘制

**模式 C: 自更新对象**（BounceBillboard, BounceLabel, DiffuseWall, LightCylinder）
- 兼具模式 A 或 B 的特征
- 额外实现 `update(frameState)` 和 `destroy()` 方法
- Layer 会识别这些方法并将 Overlay 本身注册到场景的更新循环

### 5.3 材质动画机制

自定义材质通过 `Cesium.Material.fromType(type, uniforms)` 创建，材质类型名称在 Cesium 的 Material 系统中预注册（由 009-material-system 模块完成）：

```
Primitive 类型    材质类型           uniforms
─────────────────────────────────────────────────────
TrailLine         PolylineTrail     { color, speed }
FlowLine          PolylineFlow      { color, speed, percent, gradient }
ScanCircle        CircleScan        { color, speed }
ElecEllipsoid     EllipsoidElectric { color, speed }
DiffuseWall       WallDiffuse       { color }
Water             Water             { baseWaterColor, blendColor, ... }
Video             Image             { image: HTMLVideoElement }
```

材质动画本质上是 GLSL Shader 中的时间变量（`czm_frameNumber` 或自定义 uniform `speed`）驱动的 UV 坐标偏移、透明度变化或颜色混合。

### 5.4 复合几何体策略: LightCylinder

`LightCylinderPrimitive` 是本模块中唯一使用 `Cesium.PrimitiveCollection` 的组合体。其实现策略是：

1. 将目标分解为 4 个子 Primitive：地面环圈 (Ring) + 旋转圆 (RotateCircle) + 渐隐圆柱 (FadeCylinder) + 粒子柱 (Particles)
2. 每个子 Primitive 独立创建 Geometry + Appearance + Material
3. 通过 `PrimitiveCollection.add()` 组合，共享同一个 `modelMatrix`
4. 区分地面模式 (`alt === 0` 使用 `GroundPrimitive`) 与空中模式 (使用 `Primitive`)
5. 整体通过 `update(frameState)` 转发到集合中所有子元素

### 5.5 与源文件 spec.md 的交叉引用

| spec.md 章节 | 对应 plan.md 章节 | 关键实现文件 |
|-------------|------------------|------------|
| FR-004-001 (基类继承) | §3.2, §4.2 | Overlay.js, 所有 *.js |
| FR-004-002 (位置坐标) | §4.1 | 所有含 position 的 Primitive |
| FR-004-003 (委托模式) | §5.2 | 所有 *.js |
| FR-004-004 (材质外观) | §5.3 | FlowLine, TrailLine, ScanCircle, ElecEllipsoid, DiffuseWall, Water, Video |
| FR-004-005 (逐帧动画) | §4.3, §5.2 (模式 C) | BounceBillboard, BounceLabel, DiffuseWall, LightCylinder |
| FR-004-006 (样式链式) | §4.2 | 所有 *.js — `setStyle()` |
| FR-004-007 (生命周期) | §4.4 | Overlay.js |
| FR-004-008 (地面分类) | §5.2 (模式 B) | Water, Video, ScanCircle |
| FR-004-009 (弹跳动画) | §4.3 | BounceBillboard, BounceLabel |
| FR-004-010 (模型加载) | §4.1 | ModelPrimitive, ModelCollectionPrimitive |
| FR-004-011 (复合几何体) | §5.4 | LightCylinderPrimitive |
| FR-004-012 (扩散墙) | §4.3 | DiffuseWallPrimitive |
| FR-004-013 (存根类型) | §6 | GroundPolygon, GroundPolyline |

---

## 6. 文件清单 (File Inventory)

### 6.1 源文件

| # | 文件路径 | 行数 | 类别 | 类型注册 | 核心逻辑 |
|---|---------|------|------|---------|---------|
| 1 | `src/modules/overlay/primitive/BillboardPrimitive.js` | 96 | Billboard 族 | `billboard_primitive` | 图标渲染, size/image setter |
| 2 | `src/modules/overlay/primitive/BounceBillboardPrimitive.js` | 56 | Billboard 族 | `bounce_billboard_primitive` | 弹跳动画 update/destroy |
| 3 | `src/modules/overlay/primitive/LabelPrimitive.js` | 86 | Billboard 族 | `label_primitive` | 文本标签渲染 |
| 4 | `src/modules/overlay/primitive/BounceLabelPrimitive.js` | 56 | Billboard 族 | `bounce_label_primitive` | 标签弹跳动画 update/destroy |
| 5 | `src/modules/overlay/primitive/PointPrimitive.js` | 73 | Billboard 族 | `point_primitive` | 像素点, DEF_STYLE |
| 6 | `src/modules/overlay/primitive/CloudPrimitive.js` | 62 | Billboard 族 | `cloud_primitive` | 云纹装饰, 默认 scale |
| 7 | `src/modules/overlay/primitive/PolylinePrimitive.js` | 70 | 线型族 | `polyline_primitive` | 基础折线, center/distance |
| 8 | `src/modules/overlay/primitive/FlowLinePrimitive.js` | 96 | 线型族 | `flow_line_primitive` | PolylineFlow 材质动画 |
| 9 | `src/modules/overlay/primitive/TrailLinePrimitive.js` | 84 | 线型族 | `trail_line_primitive` | PolylineTrail 材质动画 |
| 10 | `src/modules/overlay/primitive/WaterPrimitive.js` | 109 | 地面面型 | `water_primitive` | Water 材质, holes, GroundPrimitive |
| 11 | `src/modules/overlay/primitive/VideoPrimitive.js` | 100 | 地面面型 | `video_primitive` | 视频纹理, Image 材质 |
| 12 | `src/modules/overlay/primitive/ScanCirclePrimitive.js` | 99 | 地面面型 | `scan_circle_primitive` | CircleScan 材质, EllipseGeometry |
| 13 | `src/modules/overlay/primitive/ElecEllipsoidPrimitive.js` | 113 | 3D 几何体 | `elec_ellipsoid_primitive` | EllipsoidElectric 材质, modelMatrix |
| 14 | `src/modules/overlay/primitive/DiffuseWallPrimitive.js` | 174 | 3D 几何体 | `diffuse_wall_primitive` | WallDiffuse, 循环扩散动画 |
| 15 | `src/modules/overlay/primitive/LightCylinderPrimitive.js` | 326 | 3D 几何体 | `light-cylinder-primitive` | PrimitiveCollection 组合体 |
| 16 | `src/modules/overlay/primitive/ModelPrimitive.js` | 115 | 模型族 | `model_primitive` | 异步 glTF 加载, ModelEvent |
| 17 | `src/modules/overlay/primitive/ModelCollectionPrimitive.js` | 131 | 模型族 | `model_collection_primitive` | 批量实例化, ModelInstanceCollection |
| 18 | `src/modules/overlay/primitive/GroundPolygonPrimitive.js` | 7 | 存根 | 未注册 | 空类（待实现） |
| 19 | `src/modules/overlay/primitive/GroundPolylinePrimitive.js` | 9 | 存根 | 未注册 | 空类/空构造（待实现） |

### 6.2 关联文件

| 文件路径 | 与本模块的关系 |
|---------|--------------|
| `src/modules/overlay/Overlay.js` | 基类，提供 `_onAdd/_onRemove` 调度、`_getLayerCollection` 分派、`registerType`/`getOverlayType` |
| `src/modules/overlay/OverlayType.js` | 类型注册表，运行时由 `registerType()` 动态填充 |
| `src/modules/overlay/index.js` | 模块入口，导出所有 17 个 Primitive 类 |
| `src/modules/event/ModelEvent.js` | ModelPrimitive 专用事件转发 |
| `src/modules/transform/Transform.js` | 坐标转换工具 (`transformWGS84ToCartesian` 等) |
| `src/modules/parse/Parse.js` | 数据解析 (`parsePosition`, `parsePositions`) |
| `src/modules/state/State.js` | 状态枚举 (`INITIALIZED`, `ADDED`, `REMOVED`) |
| `src/modules/images/base64.js` | 粒子图片资源 (`IMG_PARTICLES`) |
| `src/modules/overlay/vector/*.js` | 对等的 Entity 层覆盖物（003-overlay-vector） |

### 6.3 输出与部署

- 所有 19 个文件通过 `src/modules/overlay/index.js` 统一导出
- 最终通过 `src/modules/index.js` → `src/index.js` 对外暴露为 `@dvgis/dc-sdk`
- 打包后 Distributed SDK 中包含全部 Primitive 实现

---

## 7. 未决事项与已知限制 (Open Issues & Known Limitations)

### 7.1 存根类型
- `GroundPolygonPrimitive` 和 `GroundPolylinePrimitive` 仅存骨架，功能尚未实现
- 用户无法实例化这两个类型完成实际渲染

### 7.2 文档中提及但源码中缺失的类型
整体规格 (`overall-api.md`) 提及了 `ClassificationPrimitive`, `PolylineVolume`, `ShadowVolume`, `FrustumPrimitive` 等类型，但在实际 `src/modules/overlay/primitive/` 目录中不存在对应的实现文件。这些类型可能是未来计划添加或已废弃的。

### 7.3 向后兼容性
- `LightCylinderPrimitive` 的类型注册字符串为 `light-cylinder-primitive`（使用连字符），与其他类型使用下划线的命名风格不一致（如 `elec_ellipsoid_primitive`）
- 这可能在 API 一致性和文档自动生成方面造成混淆
