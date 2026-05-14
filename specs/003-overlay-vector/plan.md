# DC-SDK 矢量覆盖物模块技术方案 (plan.md)

> 模块编号: 003-overlay-vector
> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应规范: [spec.md](./spec.md)
> 对应源码: `src/modules/overlay/vector/`

---

## 1. 技术背景 (Technical Context)

### 1.1 运行时环境

- **平台**: 浏览器（需 WebGL 1.0/2.0 支持）
- **JavaScript 目标**: ES2019（通过 Babel 转译）
- **模块系统**: ES Modules（源码及分发）
- **渲染引擎**: Cesium WebGL 引擎（`CesiumWidget`）

### 1.2 关键技术决策

| 决策                    | 选择                           | 理由                                                         |
| ----------------------- | ------------------------------ | ------------------------------------------------------------ |
| 渲染策略                | Cesium Entity API              | Entity 提供高级抽象，自动处理 primitive 创建、更新、销毁，性能足够应对大多数场景 |
| 坐标系统                | WGS84（经度/纬度/高度）        | 与 Cesium 内部坐标系统一致，开发者直觉友好                    |
| 委托模式                | `_delegate` 持有 Cesium 原生对象 | 避免继承 Cesium 类层次，隔离 API 变更，可灵活扩展             |
| 类型注册                | 静态字典 `OverlayType`         | 轻量级、运行时自注册，无需配置文件或枚举                      |
| 样式合并                | `Util.merge` 深度合并           | 支持默认样式、构造样式、运行时样式的三级叠加                  |
| 生命周期 Hook           | `_mountedHook` / `_addedHook` / `_removedHook` | 子类通过覆写 Hook 参与生命周期，无需修改基类逻辑 |

### 1.3 与其他模块的关系

```
Cesium Entity API
       ↑
┌──────────────┐     ┌──────────────────┐
│  Overlay     │◄────│  VectorLayer     │
│  (基类)      │     │  (002-layer)     │
└──────────────┘     └──────────────────┘
       ↑ 继承
┌─────────────────────────────┐
│  Point, Polyline, Polygon,  │
│  Circle, Rect, Billboard,   │
│  Label, Ellipse, Corridor,  │
│  Wall, Cylinder, Box,       │
│  Sphere, Plane, PolylineVolume, │
│  BezierCurve                │
├─────────────────────────────┤
│  vector/ (003- 本模块)       │
└─────────────────────────────┘
       ↑ 依赖
┌─────────────────────────────┐
│  Parse, Transform, State,   │
│  Position, Util, Event      │
│  (001-core)                 │
└─────────────────────────────┘
```

---

## 2. 宪法合规性检查 (Constitution Compliance Check)

| 原则                             | 状态 | 证据                                                         |
| -------------------------------- | ---- | ------------------------------------------------------------ |
| 委托优于继承 (Delegation)        | ✅   | 所有覆盖物以 `this._delegate = new Cesium.Entity({...})` 创建委托实例，不继承 Cesium 类 |
| 集中式模块导出                   | ✅   | `src/modules/overlay/index.js` 集中导出所有 vector 覆盖物    |
| 全局参数系统                     | ✅   | 不直接使用（基类依赖 Parameter 的情况由 001-core 处理）       |
| 内置类型注册                     | ✅   | `Overlay.registerType()` + `OverlayType` 字典实现运行时类型注册 |
| ES Module 架构                   | ✅   | 每个覆盖物一个独立 `.js` 文件，通过 `export default` 导出    |

---

## 3. 数据模型 (Data Model)

### 3.1 类型继承层次

```
Overlay (src/modules/overlay/Overlay.js)
  │
  ├── Point          (vector/Point.js)        → Entity.point
  ├── Polyline       (vector/Polyline.js)     → Entity.polyline
  ├── Polygon        (vector/Polygon.js)      → Entity.polygon
  ├── Circle         (vector/Circle.js)       → Entity.ellipse
  ├── Rect           (vector/Rect.js)         → Entity.rectangle
  ├── Billboard      (vector/Billboard.js)    → Entity.billboard
  ├── Label          (vector/Label.js)        → Entity.label
  ├── Ellipse        (vector/Ellipse.js)      → Entity.ellipse
  ├── Corridor       (vector/Corridor.js)     → Entity.corridor
  ├── Wall           (vector/Wall.js)         → Entity.wall
  ├── Cylinder       (vector/Cylinder.js)     → Entity.cylinder
  ├── Box            (vector/Box.js)          → Entity.box
  ├── Sphere         (vector/Sphere.js)       → Entity.ellipsoid
  ├── Plane          (vector/Plane.js)        → Entity.plane
  ├── PolylineVolume (vector/PolylineVolume.js) → Entity.polylineVolume
  └── BezierCurve    (vector/BezierCurve.js)  → Entity.polyline (动态计算)
```

### 3.2 基类 Overlay 属性

| 属性                  | 类型               | 默认值                  | 说明                                     |
| --------------------- | ------------------ | ----------------------- | ---------------------------------------- |
| `_id`                 | String (UUID)      | `Util.uuid()`           | 全局唯一覆盖物标识符                      |
| `_bid`                | String (UUID)      | `Util.uuid()`           | 业务 ID，可通过 `id` setter 修改          |
| `_delegate`           | Cesium.Entity / Primitive / Promise | `undefined` | 底层 Cesium 对象                          |
| `_layer`              | Layer              | `undefined`             | 所属图层引用                             |
| `_state`              | String             | `undefined`             | 生命周期状态                             |
| `_show`               | Boolean            | `true`                  | 可见性                                   |
| `_style`              | Object             | `{}`                    | 样式配置对象                             |
| `_attr`               | Object             | `{}`                    | 业务属性（如数据源属性）                 |
| `_allowDrillPicking`  | Boolean            | `false`                 | 是否参与钻取拾取                         |
| `_contextMenu`        | Array              | `[]`                    | 右键菜单配置                             |
| `_overlayEvent`       | OverlayEvent       | `new OverlayEvent()`    | 事件管理实例                             |

### 3.3 各覆盖物特有属性

| 类名           | 几何属性                                       | 默认样式                                                   |
| -------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| Point          | `position: Position`                           | `{ pixelSize: 8, outlineColor: BLUE, outlineWidth: 2 }`   |
| Polyline       | `positions: Position[]`                        | 无（由 setStyle 传入）                                     |
| Polygon        | `positions: Position[]`, `holes: Position[][]` | 无                                                        |
| Circle         | `center: Position`, `radius: Number`, `rotateAmount: Number` | 无                                        |
| Rect           | `positions: Position[]`                        | 无                                                        |
| Billboard      | `position: Position`, `icon: String`, `size: [Number, Number]` | `size: [32, 32]`                               |
| Label          | `position: Position`, `text: String`           | 无                                                        |
| Ellipse        | `position: Position`, `semiMajorAxis: Number`, `semiMinorAxis: Number` | 无                                    |
| Corridor       | `positions: Position[]`                        | 无                                                        |
| Wall           | `positions: Position[]`                        | 无                                                        |
| Cylinder       | `position: Position`, `length: Number`, `topRadius: Number`, `bottomRadius: Number` | 无                          |
| Box            | `position: Position`, `length: Number`, `width: Number`, `height: Number` | `dimensions: { x, y, z }`           |
| Sphere         | `position: Position`, `radius: {x,y,z}`        | `radius: { x:10, y:10, z:10 }`                            |
| Plane          | `position: Position`, `width: Number`, `height: Number`, `normal: Cartesian3`, `distance: Number` | `normal: Z, distance: 0` |
| PolylineVolume | `positions: Position[]`, `shape: Cartesian2[]` | 无                                                        |
| BezierCurve    | `positions: Position[]`, `resolution: Number`, `curveType: String` | `resolution: 100, curveType: 'spline'` |

### 3.4 状态机

```
        构造函数
           │
           ▼
    ┌──────────────┐
    │ INITIALIZED  │
    └──────┬───────┘
           │ addOverlay()
           ▼
    ┌──────────────┐
    │    ADDED     │
    └──────┬───────┘
           │ removeOverlay()
           ▼
    ┌──────────────┐
    │   REMOVED    │
    └──────────────┘
```

---

## 4. 接口合约 (Interface Contracts)

### 4.1 导出接口

所有矢量覆盖物通过以下路径导出：

```javascript
// 单个覆盖物
import { Point, Polyline, Polygon, Circle, Rect, Billboard, Label,
         Ellipse, Corridor, Wall, Cylinder, Box, Sphere, Plane,
         PolylineVolume, BezierCurve } from '@dvgis/dc-sdk'
```

实际导出链：

1. `src/modules/overlay/vector/*.js` → `export default ClassName`
2. `src/modules/overlay/index.js` → `export { default as Point } from './vector/Point'`
3. `src/modules/index.js` → `export * from './overlay'`
4. `src/index.js` → `export * from './modules'`

### 4.2 公有 API 契约

#### Overlay 基类

```javascript
class Overlay {
  // 属性
  get overlayId(): string
  get type(): string
  get/set id(): string          // 业务 ID
  get/set show(): boolean
  get/set attr(): Object
  get/set allowDrillPicking(): boolean
  get/set contextMenu(): Array
  get delegate(): Cesium.Entity | Primitive | Promise
  get state(): string

  // 方法
  addTo(layer): this
  remove(): this
  setStyle(style: Object): this
  setLabel(text: string, textStyle?: Object): this

  // 事件
  on(type: string, callback: Function, context?: Object): this
  off(type: string, callback: Function, context?: Object): this
  fire(type: string, params?: any): this

  // 静态方法
  static registerType(type: string): void
  static getOverlayType(type: string): string | undefined
}
```

#### 子类特有 API

```javascript
class Point extends Overlay {
  constructor(position: Position | Array | Object | String)
  get/set position: Position
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Point | undefined
}

class Polyline extends Overlay {
  constructor(positions: Position[] | String)
  get/set positions: Position[]
  get center: Position
  get distance: Number
  setLabel(text: string, textStyle?: Object): this
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Polyline | undefined
}

class Polygon extends Overlay {
  constructor(positions: Position[] | String)
  get/set positions: Position[]
  get/set holes: Position[][]
  get center: Position
  get area: Number
  setLabel(text: string, textStyle?: Object): this
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Polygon | undefined
}

class Circle extends Overlay {
  constructor(center: Position | Array | Object | String, radius: Number)
  get/set center: Position
  get/set radius: Number
  get/set rotateAmount: Number
  setLabel(text: string, textStyle?: Object): this
  setStyle(style: Object): this
}

class Rect extends Overlay {
  constructor(positions: Position[] | String)
  get/set positions: Position[]
  setLabel(text: string, textStyle?: Object): this
  setStyle(style: Object): this
}

class Billboard extends Overlay {
  constructor(position: Position | Array | Object | String, icon: String)
  get/set position: Position
  get/set icon: String
  get/set size: [Number, Number]
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Billboard | undefined
}

class Label extends Overlay {
  constructor(position: Position | Array | Object | String, text: String)
  get/set position: Position
  get/set text: String
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Label | undefined
}

class Ellipse extends Overlay {
  constructor(position: Position | Array | Object | String, semiMajorAxis: Number, semiMinorAxis: Number)
  get/set position: Position
  get/set semiMajorAxis: Number
  get/set semiMinorAxis: Number
  setStyle(style: Object): this
}

class Corridor extends Overlay {
  constructor(positions: Position[] | String)
  get/set positions: Position[]
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Corridor | undefined
}

class Wall extends Overlay {
  constructor(positions: Position[] | String)
  get/set positions: Position[]
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity): Wall | undefined
}

class Cylinder extends Overlay {
  constructor(position: Position | Array | Object | String, length: Number, topRadius: Number, bottomRadius: Number)
  get/set position: Position
  get/set length: Number
  get/set topRadius: Number
  get/set bottomRadius: Number
  setStyle(style: Object): this
}

class Box extends Overlay {
  constructor(position: Position | Array | Object | String, length: Number, width: Number, height: Number)
  get/set position: Position
  get/set length: Number
  get/set width: Number
  get/set height: Number
  setStyle(style: Object): this
}

class Sphere extends Overlay {
  constructor(position: Position | Array | Object | String, radius: Object)
  get/set position: Position
  get/set radius: { x: Number, y: Number, z: Number }
  setStyle(style: Object): this
}

class Plane extends Overlay {
  constructor(position: Position | Array | Object | String, width: Number, height: Number, plane: Object)
  get/set position: Position
  get/set width: Number
  get/set height: Number
  get/set distance: Number
  setStyle(style: Object): this
}

class PolylineVolume extends Overlay {
  constructor(positions: Position[] | String, shape: Cartesian2[])
  get/set positions: Position[]
  get/set shape: Cartesian2[]
  setStyle(style: Object): this
  static fromEntity(entity: Cesium.Entity, shape: Cartesian2[]): PolylineVolume | undefined
}

class BezierCurve extends Overlay {
  constructor(positions: Position[] | String, options?: {
    resolution?: Number,
    curveType?: 'linear' | 'quadratic' | 'cubic' | 'auto' | 'spline',
    showControlPoints?: Boolean,
    controlPointStyle?: Object
  })
  get/set positions: Position[]
  setCurveType(type: String): this
  setResolution(resolution: Number): this
  setShowControlPoints(show: Boolean): this
  setStyle(style: Object): this
  setLabel(text: String, textStyle?: Object): this
  getCurveLength(): Number
  getPointAtParameter(t: Number): Cartesian3
  destroy(): void
}
```

### 4.3 依赖注入

| 外部依赖                             | 使用方式                                | 用途                   |
| ------------------------------------ | --------------------------------------- | ---------------------- |
| `import { Cesium } from '../../libs'` | 全局 Cesium 命名空间                   | Entity 创建、坐标运算 |
| `import Overlay from '../Overlay'`    | 基类继承 + 静态方法调用                 | 基类 + 类型注册       |
| `import State from '../../state/State'` | State 常量引用                       | 生命周期状态           |
| `import Parse from '../../parse/Parse'` | `Parse.parsePosition()` / `Parse.parsePositions()` | 坐标解析 |
| `import { Transform } from '../../transform'` | `Transform.transformWGS84ToCartesian()` 等 | 坐标系转换 |
| `import { Util } from '../../utils'` | `Util.merge()`, `Util.uuid()`           | 样式合并 + ID 生成    |
| `import { center, distance, area } from '../../math'` | 仅 Polyline/Polygon 使用 | 几何计算     |

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 委托模式 (Delegation Pattern)

每个矢量覆盖物类的核心模式：

```javascript
class Point extends Overlay {
  constructor(position) {
    super()
    // 步骤 1: 创建 Cesium Entity 委托
    this._delegate = new Cesium.Entity({ point: {} })
    // 步骤 2: 解析几何参数（WGS84 → Position 对象）
    this._position = Parse.parsePosition(position)
    // 步骤 3: 设置状态
    this._state = State.INITIALIZED
  }

  // 步骤 4: setter 将 WGS84 坐标转为 Cartesian3 并同步到 _delegate
  set position(position) {
    this._position = Parse.parsePosition(position)
    this._delegate.position = Transform.transformWGS84ToCartesian(this._position)
  }

  // 步骤 5: _mountedHook 在添加到图层时触发，初始化位置和样式
  _mountedHook() {
    this.position = this._position
    Util.merge(this._delegate.point, DEF_STYLE, this._style)
  }
}
```

### 5.2 样式合并策略

样式有三层来源，优先级从低到高：

1. **DEF_STYLE**（模块级默认样式常量）— 仅在 `_mountedHook` 中一次性合并
2. **`this._style`**（实例级样式，通过 `setStyle()` 累加）— 始终参与合并
3. **传入 `setStyle()` 的参数** — 实时合并到 `_style` 和 `_delegate`

```javascript
setStyle(style) {
  // 过滤几何参数
  delete style['position']
  // 合并到实例样式缓存
  Util.merge(this._style, style)
  // 合并到 Cesium 委托
  Util.merge(this._delegate.point, DEF_STYLE, this._style)
  return this  // 链式调用
}
```

### 5.3 几何创建策略

| 几何类型             | Cesium 属性                                         | 坐标转换方式                           |
| -------------------- | --------------------------------------------------- | -------------------------------------- |
| 单点 (Point)         | `Entity.position`                                   | `transformWGS84ToCartesian()`          |
| 多点 (Polyline)      | `Entity.polyline.positions` (CallbackProperty)      | `transformWGS84ArrayToCartesianArray()`|
| 面 (Polygon)         | `Entity.polygon.hierarchy` (PolygonHierarchy)       | 同上，构建层次结构                      |
| 椭圆 (Circle/Ellipse)| `Entity.position` + `Entity.ellipse.semiMajor/MinorAxis` | 位置转换 + 半径直接赋值         |
| 矩形 (Rect)          | `Entity.rectangle.coordinates` (Rectangle)          | `Rectangle.fromCartesianArray()`       |
| 有朝向体 (Box/Cylinder/Ellipse/Sphere/Plane) | `Entity.position` + `Entity.orientation` | 位置转换 + `headingPitchRollQuaternion()` |
| 走廊 (Corridor)      | `Entity.corridor.positions`                         | `transformWGS84ArrayToCartesianArray()`|
| 墙体 (Wall)          | `Entity.wall.positions`                             | 同上                                   |
| 沿线挤出 (PolylineVolume) | `Entity.polylineVolume.positions` + `.shape`  | 同上                                   |
| 贝塞尔曲线           | `Entity.polyline.positions`（动态计算）            | 控制点转换后通过贝塞尔算法生成中间点    |

### 5.4 旋转动画策略 (Circle)

```javascript
// Circle.js
set rotateAmount(amount) {
  this._rotateAmount = +amount
  // 使用 CallbackProperty 实现持续更新
  this._delegate.ellipse.stRotation = new Cesium.CallbackProperty(() => {
    this._stRotation += this._rotateAmount
    if (this._stRotation >= 360 || this._stRotation <= -360) {
      this._stRotation = 0
    }
    return Cesium.Math.toRadians(this._stRotation)
  }, false)  // false = 非恒定，每帧重新计算
}
```

### 5.5 贝塞尔曲线算法

BezierCurve 实现了 5 种曲线算法，通过 `_calculateBezierPoints()` 统一调度：

```
_calculateBezierPoints()
    │
    ├── curveType === 'auto'
    │     ├── 2 点 → _calculateLinear()
    │     ├── 3 点 → _calculateQuadraticBezier()
    │     ├── 4 点 → _calculateCubicBezier()
    │     └── >4 点 → _calculateCardinalSpline()
    │
    ├── curveType === 'quadratic'  → _calculateQuadraticBezier(points.slice(0,3))
    ├── curveType === 'cubic'      → _calculateCubicBezier(points.slice(0,4))
    ├── curveType === 'spline'     → _calculateCardinalSpline()
    └── curveType === 'linear'     → _calculateLinear()
```

### 5.6 类型注册机制

```javascript
// Overlay.js (基类静态方法)
static registerType(type) {
  if (type) {
    OverlayType[type.toLocaleUpperCase()] = type.toLocaleLowerCase()
  }
}

// 使用方式 — 每个覆盖物文件末尾调用
Overlay.registerType('point')
Overlay.registerType('polyline')
// ... etc.

// 查询方式
Overlay.getOverlayType('POINT')  // → 'point'
Overlay.getOverlayType('unknown') // → undefined
```

### 5.7 生命周期流程

```
new Point(position)
  │
  ▼  constructor()
  ├── _id = Util.uuid()                    ──┐
  ├── _bid = Util.uuid()                     │ Overlay 基类
  ├── _delegate = new Cesium.Entity(...)     │
  ├── _state = 'initialized'               ──┘
  └── (子类特有属性初始化)
  
point.addTo(layer)
  │
  ▼  _onAdd(layer)                          ──┐
  ├── this._layer = layer                     │
  ├── _mountedHook()                          │ 子类覆写
  │   ├── this.position = this._position      │
  │   └── Util.merge(delegate, style)         │
  ├── layer.delegate.entities.add(delegate) ──┤ 基类
  ├── _addedHook()                            │
  └── _state = 'added'                      ──┘

point.remove()
  │
  ▼  _onRemove()                            ──┐
  ├── layer.delegate.entities.remove(del)     │ 基类
  ├── _removedHook()                          │
  └── _state = 'removed'                    ──┘
```

---

## 6. 文件清单 (File Inventory)

### 6.1 矢量覆盖物文件

| 文件路径                                          | 大小   | 类名           | 注册类型         | 关键特性                            |
| ------------------------------------------------- | ------ | -------------- | ---------------- | ----------------------------------- |
| `src/modules/overlay/vector/Point.js`             | 89 行  | Point          | `point`          | DEF_STYLE, fromEntity               |
| `src/modules/overlay/vector/Polyline.js`          | 107 行 | Polyline       | `polyline`       | CallbackProperty, center, distance  |
| `src/modules/overlay/vector/Polygon.js`           | 132 行 | Polygon        | `polygon`        | holes, PolygonHierarchy, area       |
| `src/modules/overlay/vector/Circle.js`            | 102 行 | Circle         | `circle`         | rotateAmount, stRotation动画        |
| `src/modules/overlay/vector/Rect.js`              | 77 行  | Rect           | `rect`           | Rectangle.fromCartesianArray        |
| `src/modules/overlay/vector/Billboard.js`         | 109 行 | Billboard      | `billboard`      | icon, size, fromEntity              |
| `src/modules/overlay/vector/Label.js`             | 104 行 | Label          | `label`          | text, fromEntity                    |
| `src/modules/overlay/vector/Ellipse.js`           | 93 行  | Ellipse        | `ellipse`        | semiMajorAxis, semiMinorAxis, orientation |
| `src/modules/overlay/vector/Corridor.js`          | 88 行  | Corridor       | `corridor`       | fromEntity (from polyline)          |
| `src/modules/overlay/vector/Wall.js`              | 89 行  | Wall           | `wall`           | fromEntity (from polyline)          |
| `src/modules/overlay/vector/Cylinder.js`          | 117 行 | Cylinder       | `cylinder`       | topRadius, bottomRadius, orientation |
| `src/modules/overlay/vector/Box.js`               | 117 行 | Box            | `box`            | dimensions, orientation             |
| `src/modules/overlay/vector/Sphere.js`            | 83 行  | Sphere         | `ellipsoid`      | 注册名与类名不一致                   |
| `src/modules/overlay/vector/Plane.js`             | 125 行 | Plane          | `plane`          | Cesium.Plane, normal方向字符串      |
| `src/modules/overlay/vector/PolylineVolume.js`    | 104 行 | PolylineVolume | `polyline_volume`| shape, fromEntity(entity, shape)    |
| `src/modules/overlay/vector/BezierCurve.js`       | 544 行 | BezierCurve    | `bezier_curve`   | 5种曲线算法, 控制点, 辅助方法       |

### 6.2 基类与基础设施文件

| 文件路径                                       | 大小   | 说明                              |
| ---------------------------------------------- | ------ | --------------------------------- |
| `src/modules/overlay/Overlay.js`               | 345 行 | 覆盖物基类，生命周期、事件、类型注册 |
| `src/modules/overlay/OverlayType.js`           | 7 行   | 类型注册空字典                    |
| `src/modules/overlay/index.js`                 | 79 行  | overlay 模块统一导出入口          |
| `src/modules/state/State.js`                   | 18 行  | 生命周期状态常量                  |
| `src/modules/parse/Parse.js`                   | ~100行 | 坐标解析工具（`parsePosition` 等） |
| `src/modules/transform/Transform.js`           | 159 行 | WGS84 ↔ Cartesian3 坐标变换       |
| `src/modules/position/Position.js`             | ~80行  | WGS84 坐标数据类                  |
| `src/modules/utils`                            | —      | `Util.merge()`, `Util.uuid()` 等  |
| `src/modules/math`                             | —      | `center()`, `distance()`, `area()` |

### 6.3 关联覆盖物文件（同属 overlay 模块，不同子目录）

| 文件路径                                            | 类名              | 注册类型              | 说明                  |
| --------------------------------------------------- | ----------------- | --------------------- | --------------------- |
| `src/modules/overlay/custom/CustomBillboard.js`     | CustomBillboard   | `custom_billboard`    | 支持 VLine 的自定义标注 |
| `src/modules/overlay/custom/CustomLabel.js`         | CustomLabel       | `custom_label`        | 自定义标签             |
| `src/modules/overlay/html/DivIcon.js`               | DivIcon           | `div_icon`            | HTML DOM 覆盖物        |
| `src/modules/overlay/dynamic/DynamicBillboard.js`   | DynamicBillboard  | `dynamic_billboard`   | 动态 Billboard         |
| `src/modules/overlay/dynamic/DynamicModel.js`       | DynamicModel      | `dynamic_model`       | 动态模型               |
| `src/modules/overlay/model/Model.js`                | Model             | `model`               | 3D 模型覆盖物          |
| `src/modules/overlay/model/I3S.js`                  | I3S               | `i3s`                 | I3S 服务覆盖物         |
| `src/modules/overlay/model/Tileset.js`              | Tileset           | `tileset`             | 3D Tiles 覆盖物        |

---

## 7. 需求追溯 (Requirements Traceability)

| 规范需求       | 实现文件              | 关键代码位置                           | 验证方式               |
| -------------- | --------------------- | -------------------------------------- | ---------------------- |
| FR-003-001     | Overlay.js            | L329-L342: `registerType()` / `getOverlayType()` | 单元测试 |
| FR-003-002     | Overlay.js, State.js  | State: L5-L16; Overlay: _state 引用     | 状态断言              |
| FR-003-003     | 所有 vector/*.js       | 各文件的 constructor                   | 集成测试              |
| FR-003-004     | 所有 vector/*.js       | position/positions setter 调用 Transform | 集成测试              |
| FR-003-005     | 所有 vector/*.js       | setStyle() 方法                        | 集成测试              |
| FR-003-006     | Polyline/ Polygon/ Circle/ Rect/ Point/ Label/ BezierCurve | setLabel() 方法 | 集成测试              |
| FR-003-007     | Overlay.js            | L271-L288: addTo() / remove()          | 集成测试              |
| FR-003-008     | Point/ Polyline/ Polygon/ Billboard/ Label/ Corridor/ Wall/ PolylineVolume | `static fromEntity()` | 单元测试 |
| FR-003-009     | Overlay.js            | L297-L323: on() / off() / fire()       | 单元测试              |
| FR-003-010     | Overlay.js            | L87-L93: contextMenu getter/setter     | 集成测试              |
| FR-003-011     | Overlay.js            | L67-L73: allowDrillPicking             | 集成测试              |
| FR-003-012     | Circle.js             | L46-L58: rotateAmount / stRotation     | 可视化验证            |
| FR-003-013     | BezierCurve.js        | L423-L530: 曲线类型及辅助方法           | 可视化验证            |
| FR-003-014     | Polygon.js            | L35-L44: holes; L58-L70: _computeHierarchy | 可视化验证        |
| FR-003-015     | Overlay.js            | L13-L14: _id, _bid                     | 单元测试              |
| FR-003-016     | Overlay.js            | L44-L57: show getter/setter            | 集成测试              |

---

## 8. 注意事项与技术债务

### 8.1 已知不一致

1. **Sphere.js 注册名不一致**: `Sphere` 类调用 `Overlay.registerType('ellipsoid')` 而非 `'sphere'`。这意味着通过 `Overlay.getOverlayType('sphere')` 无法查询到它。这是一个潜在 Bug 或设计遗留。

2. **BezierCurve 控制点生命周期**: 控制点实体（`Cesium.Entity`）在 `_updateControlPoints()` 中直接添加到 `this._layer.delegate.entities`（通过 `entity.parent` 隐式管理），但在 `destroy()` 中通过 `entity.parent.entities.remove(entity)` 清理。需要确保图层 EntityCollection 的引用正确度。

3. **Corridor / Wall / PolylineVolume 的 fromEntity**: 这三个类的 `fromEntity()` 均从 `entity.polyline`（而非 `entity.corridor` / `entity.wall` / `entity.polylineVolume`）读取数据。这可能是一个实现简化，但反序列化时可能丢失类型特有的属性。

### 8.2 性能考虑

- **CallbackProperty 在 Polyline 中的使用**: `Polyline` 的 `positions` 在构造时就封装为 `CallbackProperty`，即使位置不需要动态更新也会每帧计算。如果大量使用 Polyline，建议评估性能影响。
- **BezierCurve 的实时计算**: `_calculateBezierPoints()` 在每次位置更新和 `_mountedHook()` 时调用，涉及多个 Cartesian3 运算。对于高解析度（resolution > 500）的曲线，注意帧率影响。

### 8.3 缺失的 TypeScript 类型定义

当前模块为纯 JavaScript（`.js` 文件），没有 TypeScript 类型声明。建议为所有覆盖物类补充 `.d.ts` 类型定义文件，以改善 IDE 智能提示和类型检查。
