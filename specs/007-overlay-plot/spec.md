# 007-overlay-plot 规格说明 (spec.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应源码: `src/modules/overlay/plot/`

---

## 1. 模块概述 (Module Overview)

007-overlay-plot 模块是 DC-SDK 中负责 **军事标绘 (Military Plotting)** 的核心子模块。它提供在二维/三维地球场景中绘制标准化战术标号的能力，涵盖多种攻击箭头和集结地符号。这些符号采用 **NATO-style 战术标图 (Tactical Graphics)** 的视觉规范，常用于指挥控制 (C2)、作战规划、态势推演等军事 GIS 场景。

本模块基于 `Overlay` 基类实现，所有标号以 `Cesium.Entity` Polygon 形式渲染，遵循统一的叠加层生命周期管理（初始化 → 挂载 → 位置更新 → 样式设置 → 事件响应）。

### 1.1 模块定位

- **所属领域**: Overlay (叠加层) —— 可视化图层中的数据元素
- **上级模块**: `src/modules/overlay/` —— Overlay 系统，与 vector (矢量)、primitive (图元)、model (模型)、dynamic (动态) 并列
- **使用场景**: 作战态势标绘、军事推演、应急指挥调度、区域安全监控
- **标号体系**: 基于平面几何算法（非预置图标），通过控制点动态计算多边形轮廓

### 1.2 注册类型

本模块注册了五种 overlay 类型，通过 `Overlay.registerType()` 在框架全局类型系统中可用：

| 注册类型 | 对应类 | 描述 | 控制点数 |
|---------|--------|------|---------|
| `attack_arrow` | `AttackArrow` | 标准攻击箭头 (Standard Attack Arrow) | 3+ |
| `tailed_attack_arrow` | `TailedAttackArrow` | 带燕尾缺口的攻击箭头 (Tailed Attack Arrow) | 3+ |
| `double_arrow` | `DoubleArrow` | 双箭头的钳形攻势箭头 (Double Arrow / Pincer Arrow) | 3~5 |
| `fine_arrow` | `FineArrow` | 细长直箭头 (Fine/Directional Arrow) | 2 |
| `gathering_place` | `GatheringPlace` | 部队集结地域标记 (Gathering/Assembly Area Marker) | 2~3 |

### 1.3 设计共性

所有 Plot overlay 共享以下设计特征：

- **委托模式 (Delegation)**: 每个类将 Cesium Polygon Entity 封装为 `this._delegate = new Cesium.Entity({ polygon: {} })`，不继承 Cesium 类层次结构
- **平面几何计算**: 箭头轮廓在 WGS84 经纬度平面坐标系中计算，最终通过 `Transform.transformWGS84ArrayToCartesianArray()` 转换为 ECEF Cartesian3 坐标
- **控制点驱动**: 用户通过 2~5 个地理控制点定义符号位置与朝向，系统自动计算完整多边形
- **样条平滑**: 大量使用 QBSpline (Quadratic B-Spline) 和 Bezier 曲线对箭身轮廓进行平滑插值，消除折角
- **参数化配置**: 箭头各部位比例通过可调 factor 参数暴露（头部高度/宽度、颈部高度/宽度、尾部宽度等）
- **类型注册**: 每个类在文件末尾调用 `Overlay.registerType(typeName)` 完成框架注册
- **状态管理**: 继承 `Overlay._state`（`State.INITIALIZED` 初始状态），通过生命周期事件 `ADD` / `REMOVE` 驱动

### 1.4 代码偏离说明

> **注意**: 本模块代码仓库中实际包含 5 个类，与初步设计时的预期类型列表存在差异：
> - **StraightArrow / PincerArrow** —— 未在源码中发现对应实现。`DoubleArrow` 承担了类似"双箭头/钳形箭"的角色。
> - 额外包含 `GatheringPlace`（集结地域）和 `TailedAttackArrow`（燕尾攻击箭），这两者未在最初的设计清单中。
> 以下文档以源码实际内容为准。

---

## 2. 用户故事 (User Stories)

### US-007-01: 标准攻击箭头

> 作为军事标图员，我可以通过 3 个以上控制点绘制一个标准攻击箭头 (Attack Arrow)，箭头的朝向和形状由控制点序列自动推导，以便在态势图上标注部队的进攻方向。

### US-007-02: 燕尾攻击箭头

> 作为军事标图员，我需要绘制带有燕尾缺口的攻击箭头 (Tailed Attack Arrow)，其尾部呈 V 形开口，以区分不同类型的攻击编队或表达钳形攻势中的"开口"态势。

### US-007-03: 双箭头钳形攻势

> 作为军事标图员，我可以通过 3~5 个控制点绘制双箭头 (Double Arrow)，形成左右两个箭头的钳形攻势符号，以便标注分进合击的战术意图。

### US-007-04: 细长方向箭头

> 作为军事标图员，我可以通过起点和终点两个控制点绘制细长箭头 (Fine Arrow)，用于标注精确的行军路线、飞行航线或指向性标注。

### US-007-05: 集结地域标记

> 作为军事标图员，我可以通过 2~3 个控制点绘制集结地域标记 (Gathering Place)，以不规则椭圆/豆形表示部队的集合或待命区域。

### US-007-06: 控制点动态更新

> 作为开发者，我可以在箭头创建后更新其控制点位置（通过 `positions` setter），箭头多边形会自动重新计算，以便实现标号的拖拽编辑或动画效果。

### US-007-07: 视觉样式定制

> 作为开发者，我可以通过 `setStyle(style)` 方法设置箭头的填充颜色、透明度、边框等 Cesium Polygon 样式属性，以适配不同作战阶段的配色方案。

### US-007-08: 文本标签标注

> 作为开发者，我可以通过 `setLabel(text, textStyle)` 方法为箭头添加文本标签，以标注部队番号、时间信息或其他战术属性。

---

## 3. 功能需求 (Functional Requirements)

> 关键词: MUST (必须), SHOULD (应该), MAY (可以) 遵循 RFC 2119 规范。

### FR-007-001: 攻击箭头创建 (AttackArrow Creation)

- **描述**: 系统 MUST 支持通过 `new AttackArrow(positions)` 构造函数创建标准攻击箭头 overlay。
- **输入**: `positions` —— 数组或字符串形式的地理坐标列表，至少包含 3 个点。前 2 个点定义箭尾左右端点，后续点定义箭身/箭头的控制点序列。
- **输出**: 一个已初始化的 `AttackArrow` 实例，`_state` 为 `State.INITIALIZED`，`_delegate.polygon` 已被正确配置。
- **几何算法**: 系统 MUST 按以下流程计算多边形：
  1. `_getArrowHeadPoints()` —— 根据最终线段计算箭头头部 5 个关键点（颈部左右、头部左右、尖端）
  2. `_getArrowBodyPoints()` —— 沿箭身轴线逐段计算左右轮廓点
  3. 左右轮廓分别经过 QBSpline 平滑
  4. 合并头、身、尾为闭合多边形
- **可配置参数**: 系统 MUST 支持通过实例属性调整头部高度因子 (`headHeightFactor`, 默认 0.18)、头部宽度因子 (`headWidthFactor`, 默认 0.3)、颈部高度因子 (`neckHeightFactor`, 默认 0.85)、颈部宽度因子 (`neckWidthFactor`, 默认 0.15)、头尾比例因子 (`headTailFactor`, 默认 0.8)。

### FR-007-002: 燕尾攻击箭头创建 (TailedAttackArrow Creation)

- **描述**: 系统 MUST 支持通过 `new TailedAttackArrow(positions)` 创建带燕尾缺口的攻击箭头。
- **继承关系**: `TailedAttackArrow` MUST 继承 `AttackArrow`，复用其头部和箭身计算逻辑。
- **燕尾缺口**: 系统 MUST 在箭尾中央添加一个 V 形凹陷（燕尾），通过 `swallowTailFactor` 参数（默认 1.0）控制缺口深度，通过 `tailWidthFactor` 参数（默认 0.1）控制尾部宽度。
- **闭合路径**: 几何计算 MUST 在最后将燕尾端点 (swallowTailPnt) 与左侧轮廓起点连接，形成闭合带缺口的路径。

### FR-007-003: 双箭头创建 (DoubleArrow Creation)

- **描述**: 系统 MUST 支持通过 `new DoubleArrow(positions)` 创建双箭头（钳形攻势符号）。
- **控制点数量**: `positions` 支持 3 到 5 个控制点。3 点时，系统 MUST 自动合成第 4 个控制点 (`_getTempPoint4`)；第 5 点作为连接点 (connPoint)。
- **双分支计算**: 系统 MUST 根据顺时针/逆时针方向分别计算左右两个箭头分支：
  - 每个分支独立调用 `_getArrowPoints()` 计算其头部和箭身
  - 左右分支箭身之间通过 `PlotUtil.getBezierPoints()` 贝塞尔曲线平滑连接
  - 左右分支的箭头头部之间通过 `bodyPnts` 贝塞尔曲线形成中部连接区域
- **可配置参数**: 系统 MUST 支持 `headHeightFactor` (默认 0.25)、`headWidthFactor` (默认 0.3)、`neckHeightFactor` (默认 0.85)、`neckWidthFactor` (默认 0.15)。

### FR-007-004: 细长箭头创建 (FineArrow Creation)

- **描述**: 系统 MUST 支持通过 `new FineArrow(positions)` 创建细长箭头。
- **控制点**: `positions` MUST 包含 2 个点（箭尾、箭头尖端），不允许更多或更少。
- **角度几何**: 系统 MUST 使用角度-距离几何而非距离比例几何：
  - 头部角度 `headAngle` = π/8.5，头部宽度因子 `headWidthFactor` = 0.25
  - 颈部角度 `neckAngle` = π/13，颈部宽度因子 `neckWidthFactor` = 0.2
  - 尾部宽度因子 `tailWidthFactor` = 0.15
- **简化多边形**: 系统 MUST 直接生成 7 个控制点（尾左、颈左、头左、尖端、头右、颈右、尾右），不经过样条平滑，直接构造 `PolygonHierarchy`。

### FR-007-005: 集结地域创建 (GatheringPlace Creation)

- **描述**: 系统 MUST 支持通过 `new GatheringPlace(positions)` 创建集结地域标记。
- **控制点**: `positions` 支持 2 个或 3 个控制点。2 点时，系统 MUST 自动生成第 3 个控制点形成三角形控制网格。
- **曲线拟合**: 系统 MUST 使用 `PlotUtil.getBisectorNormals()` 计算角平分线法向量，然后通过 `PlotUtil.getCubicValue()` 进行三次贝塞尔插值（每段 `FITTING_COUNT = 100` 个插值点），生成平滑的闭合曲线。
- **参数**: `t` 参数（默认 0.4）控制曲线张力/紧密程度。

### FR-007-006: 位置实时更新 (Position Setter)

- **描述**: 系统 MUST 为所有 Plot overlay 提供 `positions` setter。调用 setter 时，系统 MUST 自动重新计算多边形 Hierarchy 并更新 `_delegate.polygon.hierarchy`。
- **约束**: 位置更新 MUST 在 `_mountedHook()` 中触发（生命周期钩子）。坐标格式 MUST 支持与构造函数相同的输入类型（数组/字符串/Position 对象）。

### FR-007-007: 样式合并 (setStyle)

- **描述**: 系统 MUST 支持通过 `setStyle(style)` 方法为所有 Plot overlay 应用样式参数。传入的样式对象 MUST 排除 `positions` 属性（避免覆盖位置），并合并到 `_style` 和 `_delegate.polygon` 中。
- **样式属性**: 支持所有 `Cesium.PolygonGraphics` 的样式属性，包括但不限于 `material`、`outline`、`outlineColor`、`outlineWidth`、`fill` 等。
- **返回值**: `setStyle` MUST 返回 `this` 以支持链式调用。

### FR-007-008: 文本标签 (setLabel)

- **描述**: 系统 SHOULD 提供 `setLabel(text, textStyle)` 方法以支持为 Plot overlay 添加文本标签。
- **行为**: 当前实现返回 `this` 但不实际创建标签实体。该接口保留为后续扩展预留。
- **返回值**: `setLabel` MUST 返回 `this` 以支持链式调用。

### FR-007-009: 坐标转换 (Coordinate Transformation)

- **描述**: 系统 MUST 在将控制点坐标设置到 `Cesium.PolygonHierarchy` 之前，通过 `Transform.transformWGS84ArrayToCartesianArray()` 将其从 WGS84 经纬度坐标转换为 ECEF Cartesian3 坐标。
- **解析**: 系统 MUST 使用 `Parse.parsePositions()` 将多种输入格式（数组、字符串、Position 对象）统一解析为 `[lng, lat]` 数值数组。
- **多边形处理**: 系统 MUST 使用 `Parse.parsePolygonCoordToArray()` 从 `_positions` 中提取多边形坐标数组用于几何计算。

### FR-007-010: 类型注册与工厂方法 (Type Registration)

- **描述**: 每个 Plot overlay 类 MUST 在文件末尾调用 `Overlay.registerType(typeName)` 注册类型名，使其可通过 `OverlayType` 枚举和 `Overlay.getOverlayType(typeName)` 访问。
- **注册列表**: `attack_arrow`、`tailed_attack_arrow`、`double_arrow`、`fine_arrow`、`gathering_place`。

---

## 4. 关键实体 (Key Entities)

### 4.1 AttackArrow 攻击箭头

```
AttackArrow extends Overlay {
  _positions: Position[]          // 3+ 控制点: [tailLeft, tailRight, ...bonePoints]
  _delegate: Cesium.Entity        // Cesium.Entity({ polygon: {} })
  headHeightFactor: number        // 0.18 — 头部高度占基础长度的比例
  headWidthFactor: number         // 0.3  — 头部宽度占头部高度的比例
  neckHeightFactor: number        // 0.85 — 颈部高度占头部高度的比例
  neckWidthFactor: number         // 0.15 — 颈部宽度占头部高度的比例
  headTailFactor: number          // 0.8  — 头部高度与尾部宽度的比例上限
}
```
- **几何流程**: `_getHierarchy()` → `isClockWise()` 确定左右尾 → `mid()` 计算中轴线 → `_getArrowHeadPoints()` 计算 5 个头部关键点 → `_getArrowBodyPoints()` 计算逐段箭身轮廓 → `getQBSplinePoints()` 样条平滑 → 转换为 Cartesian PolygonHierarchy

### 4.2 TailedAttackArrow 燕尾攻击箭头

```
TailedAttackArrow extends AttackArrow {
  tailWidthFactor: number         // 0.1  — 尾部宽度因子
  swallowTailFactor: number       // 1.0  — 燕尾缺口深度因子
}
```
- **几何差异**: 在 `AttackArrow` 基础上增加燕尾缺口。`_getHierarchy()` 在左右尾部轮廓之间插入一个 `swallowTailPnt`，形成闭合路径 `[leftPnts, headPnts, rightPnts.reverse(), swallowTailPnt, leftPnts[0]]`。

### 4.3 DoubleArrow 双箭头

```
DoubleArrow extends Overlay {
  _positions: Position[]          // 3~5 控制点
  _delegate: Cesium.Entity        // Cesium.Entity({ polygon: {} })
  headHeightFactor: number        // 0.25 — 比 AttackArrow 稍大
  headWidthFactor: number         // 0.3
  neckHeightFactor: number        // 0.85
  neckWidthFactor: number         // 0.15
}
```
- **几何流程**: 
  1. 若 `positions.length === 3`，`_getTempPoint4()` 合成第 4 个控制点
  2. 确定连接点 (connPoint) —— 第 5 点或前两点的中点
  3. 按顺时针/逆时针确定左右分支锚点
  4. 各分支独立调用 `_getArrowPoints()` 计算 5 头点 + 箭身
  5. 左右分支头部分离，箭身中部通过 `getBezierPoints()` 贝塞尔曲线连接
  6. 合并为单一闭合多边形

### 4.4 FineArrow 细长箭头

```
FineArrow extends Overlay {
  _positions: Position[]          // 2 控制点: [tail, head/tip]
  _delegate: Cesium.Entity        // Cesium.Entity({ polygon: {} })
  tailWidthFactor: number         // 0.15
  neckWidthFactor: number         // 0.2
  headWidthFactor: number         // 0.25
  headAngle: number               // Math.PI / 8.5 (~21.2°)
  neckAngle: number               // Math.PI / 13  (~13.8°)
}
```
- **几何流程**: 以两点连线和角度参数直接计算 7 个轮廓点（尾左、颈左、头左、尖端、头右、颈右、尾右），无样条平滑。

### 4.5 GatheringPlace 集结地域

```
GatheringPlace extends Overlay {
  _positions: Position[]          // 2~3 控制点
  _delegate: Cesium.Entity        // Cesium.Entity({ polygon: {} })
  t: number                       // 0.4 — 曲线张力系数
}
```
- **几何流程**: 若只有 2 点 → 自动补第 3 点形成三角形 → 使用 `getBisectorNormals()` 计算角平分线法向量 → 使用 `getCubicValue()` 三次贝塞尔插值（每段 100 个插值点） → 生成闭合光滑曲线多边形。

### 4.6 PlotUtil 几何工具库 (Utility Dependency)

```
PlotUtil (static methods, no instantiation)
  // 距离/长度
  static distance(pnt1, pnt2)            // 两点欧氏距离
  static wholeDistance(points)            // 折线总长度
  static getBaseLength(points)            // 总长度^0.99 作为"基础长度"
  
  // 中点/控制点
  static mid(pnt1, pnt2)                  // 中点
  static getThirdPoint(start, end, angle, dist, clockWise)  // 给定角度和距离计算第三点
  static getPointOnLine(t, start, end)    // 线段上按比例取点
  
  // 方向判断
  static isClockWise(p1, p2, p3)          // 三点顺时针方向测试
  static getAngleOfThreePoints(a, b, c)    // 三点夹角
  static getAzimuth(start, end)            // 方位角
  
  // 曲线插值
  static getQBSplinePoints(points)         // 二次均匀 B 样条
  static getBezierPoints(points)           // Bezier 曲线
  static getCurvePoints(t, controlPoints)  // 三次 Bezier 曲线
  static getCubicValue(t, p1, cp1, cp2, p2) // 三次 Bezier 基函数
  static getBisectorNormals(t, p1, p2, p3)  // 角平分线法向量
  
  // 数学工具
  static getFactorial(n)                   // 阶乘
  static getBinomialFactor(n, index)       // 二项式系数
  static getIntersectPoint(a, b, c, d)     // 两线段交点
  static getCircleCenterOfThreePoints(...)  // 三点外接圆圆心
  static getArcPoints(center, radius, ...)  // 圆弧采样点
```

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-007-01: 标准攻击箭头绘制

1. 创建 `new AttackArrow([lng1,lat1], [lng2,lat2], [lng3,lat3], [lng4,lat4])`
2. ✅ 实例 `_state` 为 `State.INITIALIZED`
3. ✅ `_delegate` 是 `Cesium.Entity` 且包含 `polygon` 属性
4. ✅ `positions` getter 返回 4 个控制点
5. ✅ 多边形 hierarchy 包含多个顶点（远多于 4 个——经过 QBSpline 插值）
6. ✅ 将实例添加到 `PlotLayer` 后在地图上渲染出箭头形状

### AS-007-02: 燕尾攻击箭头

1. 创建 `new TailedAttackArrow([lng1,lat1], [lng2,lat2], [lng3,lat3])`
2. ✅ `TailedAttackArrow` 是 `AttackArrow` 的子类实例
3. ✅ 多边形尾部包含 V 形缺口（燕尾）
4. ✅ 修改 `swallowTailFactor = 2` 后缺口深度增加

### AS-007-03: 双箭头

1. 创建 `new DoubleArrow([lng1,lat1], [lng2,lat2], [lng3,lat3])` (3 点)
2. ✅ 自动合成第 4 个控制点，生成双箭头形状
3. 创建 `new DoubleArrow([lng1,lat1], [lng2,lat2], [lng3,lat3], [lng4,lat4], [lng5,lat5])` (5 点)
4. ✅ 第 5 点作为连接点，左右分支形状正确

### AS-007-04: 细长箭头

1. 创建 `new FineArrow([lng1,lat1], [lng2,lat2])`
2. ✅ 生成精确 7 个顶点构成的多边形
3. ✅ 形状为细长三角形 + 细窄箭身的经典箭头

### AS-007-05: 集结地域

1. 创建 `new GatheringPlace([lng1,lat1], [lng2,lat2])` (2 点)
2. ✅ 自动补第 3 点，生成平滑闭合曲线
3. ✅ 修改 `t = 0.8` 后曲线更"饱满"

### AS-007-06: 位置更新与样式

1. 创建任意箭头后调用 `arrow.positions = newPositions`
2. ✅ 多边形随之更新
3. 调用 `arrow.setStyle({ material: Cesium.Color.RED })`
4. ✅ 箭头变为红色
5. ✅ `setStyle()` 返回 `arrow` 自身

### AS-007-07: 类型系统集成

1. ✅ `arrow.type` 返回正确的注册类型字符串
2. ✅ 模块通过 `src/modules/overlay/index.js` 对外导出所有 5 个类
3. ✅ 可通过 `Overlay.getOverlayType('attack_arrow')` 获取类型引用
