# DC-SDK 矢量覆盖物模块规范 (spec.md)

> 模块编号: 003-overlay-vector
> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应源码: `src/modules/overlay/vector/`

---

## 1. 模块概述

矢量覆盖物模块（003-overlay-vector）是 DC-SDK 中负责将**几何图形**渲染到 Cesium 三维地球上的核心模块。它基于 Cesium Entity API 封装了 16 种矢量图形覆盖物，提供统一的构造、样式设置、事件绑定、生命周期管理接口。所有矢量覆盖物均继承自基底类 `Overlay`，遵循**委托模式（Delegation Pattern）**，将实际的 Cesium Entity 实例保存在 `_delegate` 属性中，实现 DC-SDK 层与 Cesium 层的解耦。

### 1.1 覆盖物类型一览

| #  | 类型标识           | 类名           | Cesium 几何实体    | 空间特征                         |
| -- | ------------------ | -------------- | ------------------ | -------------------------------- |
| 1  | `point`            | Point          | Entity.point       | 单点，像素大小可配               |
| 2  | `polyline`         | Polyline       | Entity.polyline    | 多点连线，支持 Label             |
| 3  | `polygon`          | Polygon        | Entity.polygon     | 闭合面，支持孔洞（holes）        |
| 4  | `circle`           | Circle         | Entity.ellipse     | 由圆心+半径定义，支持旋转动画    |
| 5  | `rect`             | Rect           | Entity.rectangle   | 由对角顶点定义                   |
| 6  | `billboard`        | Billboard      | Entity.billboard   | 图标标注，支持图片、尺寸         |
| 7  | `label`            | Label          | Entity.label       | 文本标注                         |
| 8  | `ellipse`          | Ellipse        | Entity.ellipse     | 由中心+半长轴+半短轴定义，支持朝向 |
| 9  | `corridor`         | Corridor       | Entity.corridor    | 走廊/管道，由路径+宽度定义       |
| 10 | `wall`             | Wall           | Entity.wall        | 立面墙体，由路径+高度定义        |
| 11 | `cylinder`         | Cylinder       | Entity.cylinder    | 圆柱体，支持顶底半径不同         |
| 12 | `box`              | Box            | Entity.box         | 六面体，由长宽高+朝向定义        |
| 13 | `sphere`           | Sphere         | Entity.ellipsoid   | 球体/椭球体，由三轴半径定义      |
| 14 | `plane`            | Plane          | Entity.plane       | 平面，支持法线方向+距离定义      |
| 15 | `polyline_volume`  | PolylineVolume | Entity.polylineVolume| 沿线挤出体，由路径+截面形状定义 |
| 16 | `bezier_curve`     | BezierCurve    | Entity.polyline    | 贝塞尔曲线/样条曲线，可配解析度  |

### 1.2 关联覆盖物（同属 overlay 模块，但不属于 vector 子模块）

这些覆盖物在 `src/modules/overlay/index.js` 统一导出，但其源码位于其他子目录：

| 类型          | 类名              | 源码位置                             |
| ------------- | ----------------- | ------------------------------------ |
| `custom_billboard` | CustomBillboard  | `overlay/custom/CustomBillboard.js`  |
| `custom_label`     | CustomLabel      | `overlay/custom/CustomLabel.js`      |
| `div_icon`         | DivIcon          | `overlay/html/DivIcon.js`            |
| `dynamic_billboard`| DynamicBillboard | `overlay/dynamic/DynamicBillboard.js`|
| `dynamic_model`    | DynamicModel     | `overlay/dynamic/DynamicModel.js`    |
| `model`            | Model            | `overlay/model/Model.js`             |
| `i3s`              | I3S              | `overlay/model/I3S.js`               |
| `tileset`          | Tileset          | `overlay/model/Tileset.js`           |

### 1.3 外部依赖

| 依赖              | 版本      | 用途                               |
| ----------------- | --------- | ---------------------------------- |
| Cesium            | ^1.137.0  | Entity API, 坐标变换, WebGL 渲染    |

---

## 2. 用户故事 (User Stories)

### US-VECTOR-01: 创建几何覆盖物
> 作为一名开发者，我希望以最少的代码在三维地球上的指定位置添加点、线、面、体等几何图形，以便可视化空间数据。

### US-VECTOR-02: 自定义覆盖物样式
> 作为一名开发者，我希望通过统一的 `setStyle()` 方法调整覆盖物的颜色、透明度、边框、尺寸等视觉属性，以便满足不同数据呈现需求。

### US-VECTOR-03: 覆盖物动态更新
> 作为一名开发者，我希望在运行时修改覆盖物的位置、半径、路径等几何参数，以便响应数据变化。

### US-VECTOR-04: 覆盖物与图层关联
> 作为一名开发者，我希望将覆盖物添加/移除到矢量图层（VectorLayer），以便通过图层统一管理可见性、事件、生命周期。

### US-VECTOR-05: 覆盖物事件交互
> 作为一名开发者，我希望为覆盖物绑定鼠标点击、悬停等事件，以便实现交互式应用。

### US-VECTOR-06: 从 Entity 反序列化
> 作为一名开发者，我希望将已有 Cesium Entity 对象反解析为 DC-SDK 覆盖物对象，以便利用 DC-SDK 的统一 API 进行管理。

### US-VECTOR-07: 文本标注
> 作为一名开发者，我希望为线/面/圆等覆盖物附加文本标签，以便在图形上显示名称或数值。

### US-VECTOR-08: 覆盖物上下文菜单
> 作为一名开发者，我希望为覆盖物配置右键菜单项，以便提供快捷操作入口。

### US-VECTOR-09: 多边形孔洞
> 作为一名开发者，我希望在 Polygon 中定义内环孔洞，以便表示带空洞的区域（如湖泊中的岛屿）。

### US-VECTOR-10: 贝塞尔曲线
> 作为一名开发者，我希望通过控制点定义贝塞尔曲线（二次/三次/样条），并控制曲线解析度，以便用于路径规划或轨迹可视化。

---

## 3. 功能需求 (Functional Requirements)

### FR-003-001: 覆盖物类型注册
- **级别**: MUST
- **描述**: 系统 MUST 提供 `Overlay.registerType(type)` 静态方法，用于注册覆盖物类型标识字符串。每个覆盖物子类 MUST 在模块加载时自动注册其类型。
- **验证**: 调用 `Overlay.getOverlayType('point')` MUST 返回 `'point'`；调用未注册的类型 MUST 返回 `undefined`。

### FR-003-002: 覆盖物基类生命周期
- **级别**: MUST
- **描述**: `Overlay` 基类 MUST 定义四个生命周期阶段：`INITIALIZED`（构造完成）、`ADDED`（已加入图层）、`REMOVED`（已从图层移除）、`CLEARED`（图层清空）。MUST 通过 `_state` 属性跟踪状态。
- **验证**: 覆盖物创建后 `state` 为 `'initialized'`；执行 `layer.addOverlay()` 后 `state` 变为 `'added'`；`layer.removeOverlay()` 后 `state` 变为 `'removed'`。

### FR-003-003: 覆盖物构造
- **级别**: MUST
- **描述**: 每个矢量覆盖物子类 MUST 提供构造函数，接受其几何定义必需的参数（如 Point 接受 `position`，Polyline 接受 `positions`，Cylinder 接受 `position, length, topRadius, bottomRadius` 等）。构造时 MUST 创建对应的 `Cesium.Entity` 和 `_delegate`。
- **验证**: `new Point(position)` MUST 创建一个包含 `Cesium.Entity` 且 `type` 为 `'point'` 的 Point 实例。

### FR-003-004: 位置/坐标属性
- **级别**: MUST
- **描述**: 每个覆盖物 MUST 以 WGS84 坐标系（经度/纬度/高度）对其几何参数提供符合直觉的 getter/setter。setter MUST 调用 `Transform.transformWGS84ToCartesian()` 或 `Transform.transformWGS84ArrayToCartesianArray()` 将 WGS84 坐标实时转为 Cesium Cartesian3 并更新 `_delegate`。
- **验证**: 修改 `point.position = newPosition` 后，`_delegate.position` MUST 反映新的笛卡尔坐标。

### FR-003-005: 统一样式接口
- **级别**: MUST
- **描述**: 所有矢量覆盖物 MUST 提供 `setStyle(style)` 方法。该方法 MUST 过滤掉几何构造参数（如 `positions`、`radius` 等），将剩余样式属性合并到 `_style` 并应用到 `_delegate` 的相应 Cesium 属性上。MUST 返回 `this` 以支持链式调用。
- **验证**: `point.setStyle({ color: Cesium.Color.RED, pixelSize: 12 })` MUST 改变点的颜色和像素尺寸。

### FR-003-006: 文本标签
- **级别**: SHOULD
- **描述**: 支持文本标签的覆盖物 SHOULD 提供 `setLabel(text, textStyle)` 方法。对于点状覆盖物，标签通过 `_delegate.label` 挂载；对于线/面覆盖物，标签挂载到几何中心的 `_delegate.position` + `_delegate.label`。不支持标签的覆盖物（如 Wall、Corridor、Cylinder、PolylineVolume）SHOULD 提供空实现并返回 `this`。
- **验证**: 调用 `polyline.setLabel('距离: 100m', { font: '14px sans-serif' })` 后，地球上线段的中心点应显示文本。

### FR-003-007: 覆盖物添加/移除
- **级别**: MUST
- **描述**: 每个覆盖物 MUST 提供 `addTo(layer)` 和 `remove()` 方法。`addTo` 委托给 `layer.addOverlay(this)`；`remove` 委托给 `this._layer.removeOverlay(this)`。MUST 返回 `this` 以支持链式调用。
- **验证**: `point.addTo(layer)` MUST 将 point 的 `_delegate` 添加到 `layer.delegate.entities` 中。

### FR-003-008: fromEntity 静态工厂
- **级别**: SHOULD
- **描述**: 支持从 Cesium Entity 反序列化的覆盖物 SHOULD 提供 `static fromEntity(entity)` 方法。该方法 MUST 从 Entity 中读取位置、几何数据，构造对应的 DC-SDK 覆盖物实例，并保持原有属性（`attr`）。
- **验证**: `Point.fromEntity(entity)` MUST 返回一个位置和属性与源 Entity 一致的 Point 实例。

### FR-003-009: 覆盖物事件
- **级别**: MUST
- **描述**: `Overlay` 基类 MUST 提供 `on(type, callback, context)`、`off(type, callback, context)`、`fire(type, params)` 方法，基于 `OverlayEvent` 实现事件订阅/发布。MUST 支持 `OverlayEventType.ADD` 和 `OverlayEventType.REMOVE` 内置事件。
- **验证**: `overlay.on('click', handler)` MUST 在点击覆盖物时触发 `handler`。

### FR-003-010: 上下文菜单
- **级别**: COULD
- **描述**: `Overlay` 基类 MUST 提供 `contextMenu` getter/setter，接受菜单项数组。MUST 由 Viewer 或 Widget 层根据此配置在适当时机弹出右键菜单。
- **验证**: 设置 `overlay.contextMenu = [{ text: '删除', handler: ... }]` 后，右键点击覆盖物时 SHOULD 显示菜单项。

### FR-003-011: Drill Picking 控制
- **级别**: COULD
- **描述**: `Overlay` 基类 MUST 提供 `allowDrillPicking` getter/setter，控制该覆盖物是否参与钻取拾取（drill picking）。
- **验证**: 设置 `overlay.allowDrillPicking = false` 后，点击事件应穿透该覆盖物。

### FR-003-012: 圆形旋转动画
- **级别**: COULD
- **描述**: `Circle` 覆盖物 MUST 提供 `rotateAmount` getter/setter，当设置非零值时，MUST 通过 `CallbackProperty` 动态更新 `stRotation` 实现旋转动画效果。
- **验证**: 设置 `circle.rotateAmount = 1` 后，圆的纹理应按每秒 1 度旋转。

### FR-003-013: 贝塞尔曲线类型与解析度
- **级别**: SHOULD
- **描述**: `BezierCurve` 覆盖物 SHOULD 支持 `curveType` 参数（`'linear'`、`'quadratic'`、`'cubic'`、`'auto'`、`'spline'`）和 `resolution` 参数（分段数）。MUST 提供 `setCurveType(type)`、`setResolution(resolution)`、`setShowControlPoints(show)` 方法。MUST 提供 `getCurveLength()` 和 `getPointAtParameter(t)` 辅助方法。
- **验证**: 设置 `bezier.setCurveType('cubic')` 后，曲线计算 MUST 使用三次贝塞尔算法。

### FR-003-014: 多边形孔洞
- **级别**: SHOULD
- **描述**: `Polygon` 覆盖物 MUST 提供 `holes` getter/setter，接受位置数组的数组。MUST 在 `_computeHierarchy()` 中生成 `Cesium.PolygonHierarchy`，包含外环和所有内环。
- **验证**: `polygon.holes = [[holePos1, holePos2, ...]]` MUST 在地球上渲染带孔洞的多边形。

### FR-003-015: 覆盖物 ID 系统
- **级别**: MUST
- **描述**: 每个覆盖物在构造时 MUST 生成全局唯一 ID（`_id`，通过 `Util.uuid()`）和业务 ID（`_bid`，也通过 `Util.uuid()`）。`overlayId` getter 返回 `_id`，`id` getter/setter 返回/设置 `_bid`。
- **验证**: 两个不同 Point 实例 MUST 拥有不同的 `overlayId`。

### FR-003-016: 可见性控制
- **级别**: MUST
- **描述**: `Overlay` 基类 MUST 提供 `show` getter/setter。setter MUST 将值同步到 `_delegate.show`。当 `_delegate` 是 Promise 时（如 Model/Tileset），MUST 等 Promise resolve 后再设置。
- **验证**: 设置 `overlay.show = false` MUST 使覆盖物在地球上隐藏。

---

## 4. 关键实体 (Key Entities)

### 4.1 Overlay（基类，抽象实体）
- **角色**: 所有覆盖物的抽象基类，定义公共属性和生命周期。
- **关键属性**: `_id`、`_bid`、`_delegate`、`_layer`、`_state`、`_show`、`_style`、`_attr`、`_allowDrillPicking`、`_contextMenu`、`_overlayEvent`
- **关键方法**: `addTo()`、`remove()`、`setStyle()`、`setLabel()`、`on()`、`off()`、`fire()`、`static registerType()`、`static getOverlayType()`
- **生命周期 Hooks**: `_mountedHook()`、`_addedHook()`、`_removedHook()`

### 4.2 Point（点覆盖物）
- **几何参数**: `position`（WGS84 坐标）
- **Cesium 委托**: `Entity.point`
- **默认样式**: `pixelSize: 8`, `outlineColor: BLUE`, `outlineWidth: 2`
- **特殊方法**: `fromEntity(entity)` 静态工厂

### 4.3 Polyline（线覆盖物）
- **几何参数**: `positions`（WGS84 坐标数组）
- **Cesium 委托**: `Entity.polyline`，坐标通过 `CallbackProperty` 动态更新
- **计算属性**: `center`（中心点）、`distance`（总长度）
- **特殊方法**: `setLabel()`、`fromEntity()`

### 4.4 Polygon（面覆盖物）
- **几何参数**: `positions`（外环）、`holes`（内环数组，可选）
- **Cesium 委托**: `Entity.polygon.hierarchy`（`PolygonHierarchy`）
- **计算属性**: `center`、`area`
- **特殊方法**: `setLabel()`、`fromEntity()`

### 4.5 Circle（圆覆盖物）
- **几何参数**: `center`（圆心 WGS84）、`radius`（半径，米）
- **Cesium 委托**: `Entity.ellipse`（`semiMajorAxis = semiMinorAxis = radius`）
- **特殊属性**: `rotateAmount`（旋转速度驱动 `stRotation` 的 `CallbackProperty`）
- **特殊方法**: `setLabel()`

### 4.6 Rect（矩形覆盖物）
- **几何参数**: `positions`（两个对角点）
- **Cesium 委托**: `Entity.rectangle.coordinates`（由 `Rectangle.fromCartesianArray` 计算）
- **特殊方法**: `setLabel()`（标签定位到矩形中心）

### 4.7 Billboard（图标覆盖物）
- **几何参数**: `position`、`icon`（图片 URL）、`size`（[宽度, 高度]，默认 [32, 32]）
- **Cesium 委托**: `Entity.billboard`
- **特殊方法**: `fromEntity(entity)` 静态工厂

### 4.8 Label（文本覆盖物）
- **几何参数**: `position`、`text`
- **Cesium 委托**: `Entity.label`
- **特殊**: `setLabel()` 为空操作（自身即为 Label）

### 4.9 Ellipse（椭圆覆盖物）
- **几何参数**: `position`（中心）、`semiMajorAxis`、`semiMinorAxis`
- **Cesium 委托**: `Entity.ellipse`
- **特殊**: 设置 `position` 时同时设置 `orientation`（支持 heading/pitch/roll 朝向）

### 4.10 Corridor（走廊覆盖物）
- **几何参数**: `positions`（路径点）
- **Cesium 委托**: `Entity.corridor`
- **特殊**: `fromEntity()` 从 `entity.polyline` 反序列化

### 4.11 Wall（立面覆盖物）
- **几何参数**: `positions`（路径点，定义墙体基线）
- **Cesium 委托**: `Entity.wall`
- **特殊**: `fromEntity()` 从 `entity.polyline` 反序列化

### 4.12 Cylinder（圆柱覆盖物）
- **几何参数**: `position`、`length`（高度）、`topRadius`、`bottomRadius`
- **Cesium 委托**: `Entity.cylinder`
- **特殊**: 设置 `position` 时同时设置 `orientation`（支持 heading/pitch/roll）

### 4.13 Box（六面体覆盖物）
- **几何参数**: `position`、`length`（x 轴）、`width`（y 轴）、`height`（z 轴）
- **Cesium 委托**: `Entity.box.dimensions`
- **特殊**: 设置 `position` 时同时设置 `orientation`

### 4.14 Sphere（球体覆盖物）
- **几何参数**: `position`、`radius`（`{x, y, z}` 三轴半径，默认为 10）
- **Cesium 委托**: `Entity.ellipsoid`
- **特殊**: 注册类型为 `'ellipsoid'`（与实际构造函数名 `Sphere` 不一致）

### 4.15 Plane（平面覆盖物）
- **几何参数**: `position`、`width`、`height`、`plane`（包含 `normal` 和 `distance`）
- **Cesium 委托**: `Entity.plane`（`Cesium.Plane` 对象）
- **特殊**: 支持通过 `'X'`、`'Y'`、`'Z'` 字符串设置法线方向

### 4.16 PolylineVolume（沿线挤出体）
- **几何参数**: `positions`（路径）、`shape`（截面形状，`Cartesian2` 数组）
- **Cesium 委托**: `Entity.polylineVolume`
- **特殊方法**: `fromEntity(entity, shape)` 静态工厂（需额外传入 shape）

### 4.17 BezierCurve（贝塞尔曲线）
- **几何参数**: `positions`（控制点）、`options`（`resolution`、`curveType`、`showControlPoints`、`controlPointStyle`）
- **Cesium 委托**: `Entity.polyline`（点位由内部贝塞尔算法计算）
- **曲线算法**: `_calculateLinear()`、`_calculateQuadraticBezier()`、`_calculateCubicBezier()`、`_calculateCardinalSpline()`、`_calculateContinuousCubicBezier()`
- **特殊方法**: `setCurveType()`、`setResolution()`、`setShowControlPoints()`、`getCurveLength()`、`getPointAtParameter(t)`、`destroy()`（清除控制点）

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-003-001: 创建并显示 Point
```
给定：一个 WGS84 坐标 { lng: 116.39, lat: 39.91, alt: 0 }
当：创建 Point 实例并添加到 VectorLayer
则：地球上的对应位置显示一个蓝色圆点，默认像素尺寸为 8
```

### AS-003-002: 修改 Polyline 样式
```
给定：一个包含 3 个坐标点的 Polyline
当：调用 setStyle({ width: 5, material: Cesium.Color.RED })
则：线的颜色变为红色，宽度变为 5 像素
```

### AS-003-003: 创建带孔洞的 Polygon
```
给定：外环坐标数组和内环坐标数组
当：创建 Polygon 并设置 holes 属性
则：地球上渲染的面中出现空洞
```

### AS-003-004: Circle 旋转动画
```
给定：一个 Circle 实例
当：设置 rotateAmount = 2
则：圆的纹理按每秒 2 度持续旋转
```

### AS-003-005: BezierCurve 多类型曲线
```
给定：4 个控制点
当：依次设置 curveType 为 'quadratic'、'cubic'、'spline'
则：地球上渲染出不同类型的曲线，且形状显著不同
```

### AS-003-006: 覆盖物事件订阅
```
给定：已添加到图层的 Point
当：调用 point.on('click', handler) 并在地球上点击该点
则：handler 被触发，且事件对象包含点击位置信息
```

### AS-003-007: 从 Entity 恢复覆盖物
```
给定：一个已有 Cesium.Entity（包含 point 属性）
当：调用 Point.fromEntity(entity)
则：返回的 Point 实例位置和属性与原 Entity 一致
```

### AS-003-008: 覆盖物生命周期
```
给定：一个 Point 实例
当：添加到图层后从图层移除
则：Point.state 依次为 'initialized' → 'added' → 'removed'
```

---

## 6. 非功能需求 (Non-Functional Requirements)

### NFR-003-001: 性能
- **级别**: MUST
- **描述**: 在普通硬件上，单层 VectorLayer 中同时加载 10,000 个 Point 覆盖物时，场景帧率不低于 30 FPS。大量几何覆盖物时，SHOULD 使用 Primitive 模式以提升性能。

### NFR-003-002: 兼容性
- **级别**: MUST
- **描述**: 所有矢量覆盖物 MUST 在 Cesium 支持的浏览器（Chrome、Firefox、Edge、Safari 最新两个主版本）上正常工作，基于 WebGL 1.0/2.0。

### NFR-003-003: 可扩展性
- **级别**: SHOULD
- **描述**: 开发者 SHOULD 能够通过继承 `Overlay` 基类并实现 `_mountedHook()`、`type`、构造方法，快速创建新的矢量覆盖物类型。

### NFR-003-004: 错误隔离
- **级别**: SHOULD
- **描述**: 单个覆盖物的 `setStyle()` 或位置更新异常 MUST NOT 导致整个图层崩溃。构造函数 SHOULD 对非法参数进行温和处理（默认值回退而非抛异常）。

### NFR-003-005: 内存管理
- **级别**: SHOULD
- **描述**: 覆盖物从图层移除后，SHOULD 允许被垃圾回收。BezierCurve SHOULD 在 `destroy()` 中清理控制点实体。

---

## 7. 依赖关系 (Dependencies)

| 依赖模块  | 依赖方向 | 说明                             |
| --------- | -------- | -------------------------------- |
| 001-core  | 强依赖   | Overlay 基类依赖 State、Parse、Transform、Util、Position、Event |
| 002-layer | 强依赖   | VectorLayer 负责承载和管理覆盖物生命周期       |
| 009-material | 弱依赖 | setStyle 可接受 Material 属性，但不强制      |
| Cesium    | 外部依赖 | Entity API 是所有覆盖物的渲染基础 |

---

## 8. 类型注册表 (Type Registry)

所有矢量覆盖物在模块加载时通过 `Overlay.registerType(type)` 自注册。注册类型映射如下：

| 注册字符串          | 实际类名       | 注册位置（行号）            |
| ------------------- | -------------- | --------------------------- |
| `point`             | Point          | Point.js:87                 |
| `polyline`          | Polyline       | Polyline.js:105             |
| `polygon`           | Polygon        | Polygon.js:130              |
| `circle`            | Circle         | Circle.js:100               |
| `rect`              | Rect           | Rect.js:75                  |
| `billboard`         | Billboard      | Billboard.js:107            |
| `label`             | Label          | Label.js:102                |
| `ellipse`           | Ellipse        | Ellipse.js:91               |
| `corridor`          | Corridor       | Corridor.js:86              |
| `wall`              | Wall           | Wall.js:87                  |
| `cylinder`          | Cylinder       | Cylinder.js:115             |
| `box`               | Box            | Box.js:115                  |
| `ellipsoid`         | Sphere         | Sphere.js:81                |
| `plane`             | Plane          | Plane.js:123                |
| `polyline_volume`   | PolylineVolume | PolylineVolume.js:102       |
| `bezier_curve`      | BezierCurve    | BezierCurve.js:542          |

> **注意**: `Sphere` 类的注册字符串为 `'ellipsoid'` 而非 `'sphere'`，与其类名不一致。这是源码中既有的事实。

---

## 9. 词汇表 (Glossary)

| 术语           | 英文            | 说明                                     |
| -------------- | --------------- | ---------------------------------------- |
| 覆盖物         | Overlay         | 地球上的可视化元素，可以是点、线、面、体等 |
| 委托           | Delegate        | `_delegate` 属性持有的底层 Cesium 对象    |
| 矢量覆盖物     | Vector Overlay  | 基于 Cesium Entity API 的几何覆盖物       |
| 生命周期状态   | State           | `initialized` → `added` → `removed`       |
| 钻取拾取       | Drill Picking   | 鼠标穿透多个覆盖物依次拾取的能力           |
| 贝塞尔曲线     | Bezier Curve    | 通过控制点定义的参数化曲线                 |
| WGS84          | —               | 世界大地测量系统，经纬度坐标               |
