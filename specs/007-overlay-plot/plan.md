# 007-overlay-plot 技术方案 (plan.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应 spec: [spec.md](./spec.md)
> 对应源码: `src/modules/overlay/plot/`

---

## 1. 技术背景 (Technical Context)

### 1.1 运行时环境

- **平台**: Browser (WebGL 2.0 推荐, WebGL 1.0 兼容)
- **Cesium 版本**: ^1.137.0 (peer dependency)
- **模块格式**: ES Module
- **坐标系统**: WGS84 (EPSG:4326) 作为输入，ECEF Cartesian3 (EPSG:4978) 作为渲染坐标

### 1.2 依赖关系

| 依赖 | 方向 | 说明 |
|------|------|------|
| `Cesium` | import | 提供 `Entity`, `PolygonHierarchy`, `Cartesian3` 等渲染基础设施 |
| `Overlay` (基类) | extends | 叠加层生命周期、事件、属性基类 (`src/modules/overlay/Overlay.js`) |
| `OverlayType` | register | overlay 类型注册中心 — `Overlay.registerType()` |
| `Parse` | import | 位置解析工具 (`src/modules/parse/Parse.js`)，`parsePositions()` 将多种坐标格式统一解析 |
| `Transform` | import | 坐标系变换工具 (`src/modules/transform/`)，`transformWGS84ArrayToCartesianArray()` 实现 WGS84 ↔ Cartesian3 批量转换 |
| `State` | import | 状态枚举 (`src/modules/state/State.js`)，`INITIALIZED` / `ADDED` / `REMOVED` |
| `PlotUtil` | import | 平面几何计算工具库 (`src/modules/utils/PlotUtil.js`)，提供点距、方位、样条、夹角等全部几何原语 |
| `Util` | import | 通用工具 (`src/modules/utils/`)，含 `Util.merge()` 对象合并 |

### 1.3 与其他模块的关系

```
Layer System (002)
    │
    ▼
Overlay (基类) ←──── plot/ (AttackArrow, DoubleArrow, FineArrow, TailedAttackArrow, GatheringPlace)
               ←──── vector/, primitive/, model/, dynamic/, custom/, html/
               ←──── Parse / Transform / State (014-utils-infra)
               ←──── PlotUtil (014-utils-infra)
               ────→ 在 PlotLayer 中通过 addOverlay() 统一挂载
```

- **002-layer-system**: Layer（如 `PlotLayer`）通过 `addOverlay(arrow)` 接收 Plot overlay 实例，将其 `_delegate` 添加到 Cesium 场景的 entity collection
- **014-utils-infra**: Parse 将多种位置输入格式规范化；Transform 处理 WGS84 ↔ Cartesian 坐标换算；PlotUtil 提供所有平面几何计算函数
- **同级 modules**: Plot overlay 与 Vector/Primitive/Model/Dynamic overlay 共享 Overlay 基类、Layer 挂载机制、事件系统

### 1.4 渲染模型

所有 Plot overlay 使用 **Cesium Entity Polygon** 作为渲染原语：

```
Cesium.Entity {
  polygon: {
    hierarchy: Cesium.PolygonHierarchy  // 由箭头几何计算得出
    material: Color / ImageMaterial     // 通过 setStyle() 配置
    outline: boolean
    outlineColor: Color
    outlineWidth: number
    fill: boolean
  }
}
```

这意味着所有箭头符号本质上都是**平面多边形**，通过精心设计的顶点序列在视觉上呈现"箭头"形状。这种方案的优势是无需加载外部图标文件，多边形可自适应屏幕分辨率，且支持 Cesium Polygon 的全部样式能力。

### 1.5 几何计算范式

这是一个关键的技术决策：**所有几何计算在 2D 经纬度平面中完成，最后一次性转换到 3D 笛卡尔空间**。

```
WGS84 [lng, lat] 平面几何计算
        │
        ▼
Parse.parsePositions() → [[lng,lat], [lng,lat], ...]
        │
        ▼
箭头类 _getHierarchy() → 2D 轮廓点数组
        │
        ▼
Transform.transformWGS84ArrayToCartesianArray()
        │
        ▼
new Cesium.PolygonHierarchy(cartesianArray)
```

**理由**: 箭头几何算法（角度、方位、顺时针检测、样条插值）全部基于欧几里得平面几何，在 WGS84 经纬度空间中可以直接使用 `Math.sqrt`、`Math.sin`、`Math.cos` 等标准数学函数。如果在 Cartesian3 中操作，需要处理椭球面上的曲率，复杂度大幅上升。

**局限性**: 当箭头跨越大范围（> 数百公里）时，经纬度平面的欧氏距离与真实椭球距离存在偏差。但在军事标绘的典型使用场景（旅团级战术标图，范围通常在数十公里内）中，这种偏差可忽略。

---

## 2. 合规性检查 (Constitution Compliance)

| 原则 | 状态 | 证据 |
|------|------|------|
| **委托而非继承** (Delegation Over Inheritance) | ✅ | 所有 5 个类均将 `this._delegate` 设为 `Cesium.Entity({ polygon: {} })`，不继承 Cesium 类 |
| **集中化模块导出** (Centralized Module Exports) | ✅ | `src/modules/overlay/index.js` 第 35-39 行显式导出全部 5 个类；`src/modules/index.js` 通过 `overlay/` 间接导出 |
| **工厂模式** (Factory Pattern) | ⬜ N/A | Plot overlay 使用直接 `new` 构造，不使用工厂函数 —— 这与基类 Overlay 的设计一致 |
| **全局参数系统** (Global Parameter System) | ⬜ N/A | 本模块不直接使用 setParam/getParam |
| **ES Module 架构** (ES Module Architecture) | ✅ | 所有源文件使用 `import`/`export` 语法 |
| **状态机** (State Machine) | ✅ | 每个类构造函数末尾设置 `this._state = State.INITIALIZED`；生命周期由 Overlay 基类的 `ADD` / `REMOVE` 事件驱动 |
| **类型注册** (Type Registration) | ✅ | 每个类文件末尾调用 `Overlay.registerType(typeName)`：`attack_arrow`、`tailed_attack_arrow`、`double_arrow`、`fine_arrow`、`gathering_place` |

---

## 3. 数据模型 (Data Model)

### 3.1 核心继承结构

```
Overlay (base)                          # src/modules/overlay/Overlay.js
  │
  ├── AttackArrow                       # 标准攻击箭头
  │     └── TailedAttackArrow           # 燕尾攻击箭头 (extends AttackArrow)
  ├── DoubleArrow                       # 双箭头
  ├── FineArrow                         # 细长箭头
  └── GatheringPlace                    # 集结地域
```

### 3.2 AttackArrow 内部状态

```
AttackArrow {
  ┌─ _delegate: Entity ──────────────────────────────┐
  │  .polygon.hierarchy: Cesium.PolygonHierarchy     │  ← 箭头多边形顶点 (Cartesian3)
  │  .polygon.material / .outline / ...              │  ← setStyle() 合并
  └───────────────────────────────────────────────────┘
  _positions: Position[]                              ← 3+ 控制点
  headHeightFactor: number (0.18)
  headWidthFactor: number  (0.3)
  neckHeightFactor: number  (0.85)
  neckWidthFactor: number   (0.15)
  headTailFactor: number    (0.8)
  _state: State (INITIALIZED)
  _style: {}
}
```

**几何计算流程**:
```
positions → parsePolygonCoordToArray()
         → isClockWise(p0, p1, p2) → 确定 tailLeft / tailRight
         → mid(tailLeft, tailRight) → midTail
         → [midTail, ...pnts.slice(2)] → bonePnts
         → _getArrowHeadPoints(bonePnts, tailLeft, tailRight)
             → getBaseLength(bonePnts) → len
             → headHeight = len * headHeightFactor
             → 计算 neckLeft, headLeft, headPnt, headRight, neckRight
         → _getArrowBodyPoints(bonePnts, neckLeft, neckRight, tailWidthFactor)
             → 逐段计算 leftBodyPnts[], rightBodyPnts[]
         → 拼接 leftPnts = [tailLeft, ...bodyLeft, neckLeft]
         → 拼接 rightPnts = [tailRight, ...bodyRight, neckRight]
         → getQBSplinePoints(leftPnts)  // 二次 B 样条平滑
         → getQBSplinePoints(rightPnts) // 二次 B 样条平滑
         → PolygonHierarchy(leftConcatenated + headPoints + rightReversed)
```

### 3.3 TailedAttackArrow 附加状态 (extends AttackArrow)

```
TailedAttackArrow extends AttackArrow {
  tailWidthFactor: number   (0.1)
  swallowTailFactor: number  (1.0)
}
```

**几何差异**: 覆盖 `_getHierarchy()`。在 `AttackArrow` 的左右轮廓基础上，额外计算 `swallowTailPnt`：

```
swallowTailPnt = getThirdPoint(bonePnts[1], bonePnts[0], 0, len * tailWidthFactor * swallowTailFactor, true)
// 最终路径:
leftPnts + headPnts + rightPnts.reverse() + [swallowTailPnt, leftPnts[0]]
```

swallowTailPnt 位于箭尾中央后方，使尾部轮廓形成 V 形缺口（燕尾）。

### 3.4 DoubleArrow 内部状态

```
DoubleArrow {
  ┌─ _delegate: Entity ──────────────────────────────┐
  │  .polygon.hierarchy: Cesium.PolygonHierarchy     │
  └───────────────────────────────────────────────────┘
  _positions: Position[]                              ← 3~5 控制点
  headHeightFactor: number (0.25)
  headWidthFactor: number  (0.3)
  neckHeightFactor: number  (0.85)
  neckWidthFactor: number   (0.15)
  _state: State (INITIALIZED)
}
```

**几何计算流程** (比 AttackArrow 复杂约 2 倍):
```
positions → parsePolygonCoordToArray()
         → pnt1, pnt2, pnt3 三个锚点
         → 若 count===3: _getTempPoint4(pnt1,pnt2,pnt3) 合成第4点
         → 若 count===3|4: connPoint = mid(pnt1, pnt2)
         → 否则: connPoint = pnts[4]
         → isClockWise(pnt1,pnt2,pnt3) 确定左右翼锚定
         → leftArrowPnts = _getArrowPoints(左锚, connPoint, 左控点, 逆时针)
         → rightArrowPnts = _getArrowPoints(connPoint, 右锚, 右控点, 顺时针)
         → 分割左右箭头为: 左体 | 头5点 | 右体
         → getBezierPoints(右体)   // 右半身贝塞尔平滑
         → getBezierPoints(左右体连接) // 中间贝塞尔平滑
         → getBezierPoints(左体后半)  // 左半身贝塞尔平滑
         → 合并: rlBodyPnts + rArrowPnts + bodyPnts + lArrowPnts + lrBodyPnts
```

**`_getArrowPoints(pnt1, pnt2, pnt3, clockWise)`** 单分支计算:
```
→ mid(pnt1, pnt2) → midPnt
→ 从 pnt3 沿 midPnt 方向计算 midPnt1, midPnt2 (0.3, 0.5 比例)
→ 垂直偏移: midPnt1 += len/5, midPnt2 += len/4 (方向由 clockWise 决定)
→ 合成 points = [midPnt, midPnt1, midPnt2, pnt3]
→ _getArrowHeadPoints(points) → 5 个头部关键点
→ _getArrowBodyPoints(...)    → 箭身轮廓点
→ 组合: leftBodyPoints + arrowHeadPoints + rightBodyPoints
```

**`_getTempPoint4(linePnt1, linePnt2, point)`**: 当只有 3 个控制点时，自动合成第 4 个对称点，确保双箭头具有对称的视觉外观。算法通过对中点进行多象限角度判断和镜像变换实现。

### 3.5 FineArrow 内部状态

```
FineArrow {
  ┌─ _delegate: Entity ──────────────────────────────┐
  │  .polygon.hierarchy: Cesium.PolygonHierarchy     │  ← 7 个顶点
  └───────────────────────────────────────────────────┘
  _positions: Position[]                              ← 2 控制点: [tail, tip]
  tailWidthFactor: number (0.15)
  neckWidthFactor: number  (0.2)
  headWidthFactor: number   (0.25)
  headAngle: number        (Math.PI / 8.5 ≈ 21.2°)
  neckAngle: number        (Math.PI / 13  ≈ 13.8°)
  _state: State (INITIALIZED)
}
```

**几何流程** (最简单的实现):
```
getBaseLength([pnt1, pnt2]) → len
tailWidth = len * tailWidthFactor
neckWidth = len * neckWidthFactor
headWidth = len * headWidthFactor

7 个控制点:
  tailLeft   = getThirdPoint(pnt2, pnt1, HALF_PI, tailWidth, true)
  tailRight  = getThirdPoint(pnt2, pnt1, HALF_PI, tailWidth, false)
  headLeft   = getThirdPoint(pnt1, pnt2, headAngle, headWidth, false)
  headRight  = getThirdPoint(pnt1, pnt2, headAngle, headWidth, true)
  neckLeft   = getThirdPoint(pnt1, pnt2, neckAngle, neckWidth, false)
  neckRight  = getThirdPoint(pnt1, pnt2, neckAngle, neckWidth, true)
  尖端       = pnt2

→ PolygonHierarchy([tailLeft, neckLeft, headLeft, pnt2, headRight, neckRight, tailRight])
```

注意 FineArrow 不使用 QBSpline 或 Bezier 平滑——7 个点直接构成多边形。这是因为它使用角度几何而非比例几何，箭身曲线由 `headAngle` 和 `neckAngle` 直接决定。

### 3.6 GatheringPlace 内部状态

```
GatheringPlace {
  ┌─ _delegate: Entity ──────────────────────────────┐
  │  .polygon.hierarchy: Cesium.PolygonHierarchy     │  ← 300+ 插值顶点
  └───────────────────────────────────────────────────┘
  _positions: Position[]                              ← 2~3 控制点
  t: number (0.4)                                     ← 曲线张力
  _state: State (INITIALIZED)
}
```

**几何流程**:
```
→ 若 positions.length === 2:
    mid = mid(p0, p1)
    d = distance(p0, mid) / 0.9
    pnt = getThirdPoint(p0, mid, HALF_PI, d, true)
    pnts = [p0, pnt, p1]  // 构成三角形控制网格
→ 否则直接用 3 点:
    pnts = [p0, p1, p2]
→ mid = mid(p0, p2)
→ pnts.push(mid, p0, p1)  // 添加重复点使曲线闭合
→ 循环: for i=0 to len(pnts)-3
    getBisectorNormals(t, pnts[i], pnts[i+1], pnts[i+2])
→ 对每段: for t=0 to FITTING_COUNT (100)
    getCubicValue(t/100, pnt1, normalLeft, normalRight, pnt2)
→ 得到约 300 个插值点 → PolygonHierarchy
```

### 3.7 坐标系流转

```
                   输入层                         几何计算层                       渲染层
              ┌──────────────┐            ┌──────────────────┐           ┌───────────────────┐
              │ String:      │            │ WGS84 [lng,lat]  │           │ Cartesian3 (ECEF) │
              │ "lng,lat ..."│  Parse     │ 平面几何运算     │ Transform │                    │
              │ Array:       │──────────▶│                   │──────────▶│ PolygonHierarchy   │
              │ [[lng,lat]]  │            │ PlotUtil 函数     │           │ Cesium.Entity      │
              │ Position[]   │            │ 全部在 2D 进行   │           │                    │
              └──────────────┘            └──────────────────┘           └───────────────────┘
```

关键转换函数:
- `Parse.parsePositions(input)` → `Position[]` (规范化坐标对象)
- `Parse.parsePolygonCoordToArray(positions)` → `[[lng,lat], ...]` (提取经纬度数组)
- `Transform.transformWGS84ArrayToCartesianArray(parsed)` → `Cartesian3[]`
- `new Cesium.PolygonHierarchy(cartesianArray)` → 最终渲染结构

---

## 4. 接口契约 (Interface Contracts)

### 4.1 构造接口

| 类 | 构造签名 | 控制点要求 |
|----|---------|-----------|
| `AttackArrow` | `new AttackArrow(positions)` | 3+ 点: [tailLeft, tailRight, ...bonePnts] |
| `TailedAttackArrow` | `new TailedAttackArrow(positions)` | 3+ 点: [tailLeft, tailRight, ...bonePnts] |
| `DoubleArrow` | `new DoubleArrow(positions)` | 3~5 点 |
| `FineArrow` | `new FineArrow(positions)` | 2 点: [tailPnt, tipPnt] |
| `GatheringPlace` | `new GatheringPlace(positions)` | 2~3 点 |

`positions` 参数支持格式: 数组 `[[lng,lat], ...]`、字符串 `"lng,lat; lng,lat"`、`Position` 对象数组。

### 4.2 实例属性/访问器

| 属性 | 类型 | 读写 | 说明 |
|------|------|------|------|
| `.positions` | `Position[]` | 读/写 | 控制点列表。写时自动触发多边形重建 |
| `.type` | `string` | 只读 | 注册类型名，如 `'attack_arrow'` |
| `.delegate` | `Cesium.Entity` | 只读 | 底层渲染实体 |
| `.state` | `State` | 只读 | 当前生命周期状态 |
| `.show` | `boolean` | 读/写 | 可见性控制 |
| `.id` | `string` | 读/写 | 业务 ID |
| `.attr` | `Object` | 读/写 | 业务属性 |
| `.overlayEvent` | `OverlayEvent` | 只读 | 事件发布/订阅接口 |
| `.allowDrillPicking` | `boolean` | 读/写 | 是否允许穿透拾取 |

### 4.3 方法契约

| 方法 | 签名 | 返回值 | 说明 |
|------|------|--------|------|
| `setStyle` | `(style: Object)` | `this` | 合并样式到 `_delegate.polygon`，排除 `positions` 键 |
| `setLabel` | `(text: string, textStyle?: Object)` | `this` | 设置标签（当前为桩方法，返回 `this`） |

### 4.4 可配置因子总表

| 类 | 参数 | 默认值 | 作用 |
|----|------|--------|------|
| **AttackArrow** | `headHeightFactor` | 0.18 | 箭头头部高度 = baseLen × factor |
| | `headWidthFactor` | 0.3 | 箭头头部宽度 = headHeight × factor |
| | `neckHeightFactor` | 0.85 | 颈部高度 = headHeight × factor |
| | `neckWidthFactor` | 0.15 | 颈部宽度 = headHeight × factor |
| | `headTailFactor` | 0.8 | 头部高度上限 = tailWidth × factor |
| **TailedAttackArrow** | (继承以上全部) | — | — |
| | `tailWidthFactor` | 0.1 | 尾部宽度 = allLen × factor（仅用于燕尾） |
| | `swallowTailFactor` | 1.0 | 燕尾深度倍数 |
| **DoubleArrow** | `headHeightFactor` | 0.25 | 同 AttackArrow 但默认值更大 |
| | `headWidthFactor` | 0.3 | |
| | `neckHeightFactor` | 0.85 | |
| | `neckWidthFactor` | 0.15 | |
| **FineArrow** | `tailWidthFactor` | 0.15 | 尾部宽度 = baseLen × factor |
| | `neckWidthFactor` | 0.2 | 颈部宽度 = baseLen × factor |
| | `headWidthFactor` | 0.25 | 头部宽度 = baseLen × factor |
| | `headAngle` | π/8.5 | 头部张角 |
| | `neckAngle` | π/13 | 颈部张角 |
| **GatheringPlace** | `t` | 0.4 | 曲线张力系数（控制曲线"饱满"程度） |

### 4.5 样式接口 (setStyle 支持属性)

通过 `setStyle()` 可设置所有 `Cesium.PolygonGraphics` 属性:
- `material`: `Color` | `ImageMaterialProperty` | `ColorMaterialProperty`
- `outline`: `boolean`
- `outlineColor`: `Color`
- `outlineWidth`: `number`
- `fill`: `boolean`
- 其他 PolygonGraphics 属性

### 4.6 Overlay 基类生命周期

```
constructor()           → _state = undefined
  ↓
new AttackArrow(...)   → _state = State.INITIALIZED
  ↓
layer.addOverlay(arrow)→ _mountedHook() 触发 → _state = State.ADDED
  ↓ (positions setter)
arrow.positions = [...] → _getHierarchy() 重新计算 → _delegate.polygon.hierarchy 更新
  ↓
layer.removeOverlay()  → _state = State.REMOVED
```

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 模块组织

```
src/modules/overlay/plot/
├── AttackArrow.js          # [核心] 标准攻击箭头，209 行
├── TailedAttackArrow.js    # [变体] 燕尾攻击箭头，92 行，extends AttackArrow
├── DoubleArrow.js          # [核心] 双箭头，280 行（最复杂的实现）
├── FineArrow.js            # [简单] 细长箭头，134 行
└── GatheringPlace.js       #[独立] 集结地域，115 行（非箭头）
```

**实现复杂度排序**: DoubleArrow > AttackArrow > TailedAttackArrow > FineArrow > GatheringPlace

### 5.2 依赖路径

```
AttackArrow.js  ───import──▶  PlotUtil (QBSpline, distance, getThirdPoint, ...)
                  │            Parse.parsePositions / parsePolygonCoordToArray
                  │            Transform.transformWGS84ArrayToCartesianArray
                  │            Cesium.Entity / PolygonHierarchy
                  │
TailedAttackArrow.js ──extends──▶  AttackArrow (复用 _getArrowHeadPoints, _getArrowBodyPoints)
                  │
DoubleArrow.js   ───import──▶  PlotUtil (Bezier, mid, distance, getThirdPoint, ...)
                  │
FineArrow.js     ───import──▶  PlotUtil (getThirdPoint, distance, getBaseLength)
                  │
GatheringPlace.js───import──▶  PlotUtil (getCubicValue, getBisectorNormals, mid, distance)
```

### 5.3 关键算法说明

#### 5.3.1 箭头头部算法 (`_getArrowHeadPoints`)

所有带箭头的类（AttackArrow、TailedAttackArrow、DoubleArrow）共享相同的头部算法:

1. 基于箭骨长度 (`getBaseLength`) 计算头部高度
2. 沿箭骨末端向后取头部和颈部的末端点
3. 在头部末端点的垂直方向 (±π/2) 取左右两个头部翼点
4. 同样方式取左右两个颈部翼点
5. 返回 5 点序列: `[neckLeft, headLeft, tip, headRight, neckRight]`

这些 5 点确保箭头头部具有"宽头窄颈"的典型攻击箭头轮廓。

#### 5.3.2 箭身算法 (`_getArrowBodyPoints`)

沿箭骨逐段计算左右轮廓点，宽度从尾部到颈部线性渐变:

```
for each segment i:
  angle = 相邻两段夹角 / 2
  w = (tailWidth/2 - (累计距离/总长) × 宽度差) / sin(angle)
  left  = 向左偏移 w
  right = 向右偏移 w
```

#### 5.3.3 燕尾算法 (TailedAttackArrow)

在 `AttackArrow` 的基础上，在尾部中央插入一个向后延伸的燕尾点:

```
swallowTailPnt = getThirdPoint(bonePnts[1], bonePnts[0], 0,
                   allLen * tailWidthFactor * swallowTailFactor, true)
```

该点与左侧轮廓起点连接，形成闭合的 V 形缺口。

#### 5.3.4 双分支算法 (DoubleArrow)

最复杂的实现。核心思路是将双箭头分解为两个独立的单箭头分支，分支之间通过贝塞尔曲线平滑连接:

- 每个分支的 `_getArrowPoints()` 返回 `[左体, 头5点, 右体]` 串联数组
- 左分支的"右体"和右分支的"左体"通过 Bezier 曲线融合为中间连接区域
- 两个箭头头部保持独立（共 10 个头部相关点）
- 当只有 3 个控制点时，`_getTempPoint4()` 自动合成第 4 点

#### 5.3.5 样条平滑策略

| 类 | 平滑方法 | 使用位置 |
|----|---------|---------|
| AttackArrow | `getQBSplinePoints()` | 左箭身轮廓 + 右箭身轮廓 |
| TailedAttackArrow | `getQBSplinePoints()` | 左箭身轮廓 + 右箭身轮廓 |
| DoubleArrow | `getBezierPoints()` | 分支间连接区域 |
| FineArrow | 无 | 7 点直接构成多边形 |
| GatheringPlace | `getCubicValue()` + `getBisectorNormals()` | 每段 100 个插值点 |

QBSpline (二次均匀 B 样条) 用于 AttackArrow 系列，因其计算快速且能消除尖角。
Bezier 曲线用于 DoubleArrow 的过渡区域，因其端点插值特性（经过首尾控制点）适合做区域融合。
三次贝塞尔基函数用于 GatheringPlace，因为需要精细控制曲线形状。

### 5.4 性能考量

- **几何计算复杂度**: 所有几何计算在 `_getHierarchy()` 中完成，仅当 `positions` setter 被调用时触发。每次调用 O(n) 其中 n 是控制点数（通常 2~8），计算量极小。
- **顶点数量**:
  - AttackArrow: ~100 个顶点（含 QBSpline 插值）
  - DoubleArrow: ~200 个顶点（两个分支 + Bezier 连接）
  - FineArrow: 恒定 7 个顶点
  - GatheringPlace: ~300 个顶点（FITTING_COUNT=100 × 3 段）
- **渲染开销**: 所有箭头渲染为单个 Cesium Polygon，对场景性能基本无影响。

### 5.5 限制与边界情况

- **跨日期变更线**: 箭头跨越 ±180° 经度时，几何计算可能异常（未特殊处理）
- **零长度箭头**: 当控制点重合时，`getBaseLength()` → 0，可能导致除零或 NaN（未做防护）
- **FineArrow 控制点数量**: 严格需要 2 个点，传入 1 个或 3+ 个点行为未定义
- **GatheringPlace 控制点反转**: 当 t 值过大时曲线可能自交（未做自交检测）

---

## 6. 文件清单 (File Inventory)

| 文件 | 路径 (绝对) | 行数 | 类型 | 职责 |
|------|------------|------|------|------|
| `AttackArrow.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/plot/AttackArrow.js` | 209 | class extends Overlay | 标准攻击箭头: 头部 + 箭身 + QBSpline 平滑 |
| `DoubleArrow.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/plot/DoubleArrow.js` | 280 | class extends Overlay | 双分支箭头: 左右独立计算 + Bezier 连接 |
| `FineArrow.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/plot/FineArrow.js` | 134 | class extends Overlay | 细长箭头: 角度几何, 7 顶点直接构造 |
| `GatheringPlace.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/plot/GatheringPlace.js` | 115 | class extends Overlay | 集结地域: 三次贝塞尔插值封闭曲线 |
| `TailedAttackArrow.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/plot/TailedAttackArrow.js` | 92 | class extends AttackArrow | 燕尾攻击箭头: 继承复用 + 燕尾缺口 |
| `PlotUtil.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/utils/PlotUtil.js` | 495 | utility class (static) | 平面几何计算引擎: 点距/夹角/样条/贝塞尔 |
| `Overlay.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/Overlay.js` | 345 | base class | Overlay 基类: 生命周期/事件/属性 |
| `OverlayType.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/OverlayType.js` | — | registry | 类型注册中心 |
| `overlay/index.js` | `/root/GitHub/fellow99/dc-sdk/src/modules/overlay/index.js` | — | barrel export | 模块统一导出入口 |

**导出名称映射** (通过 `src/modules/overlay/index.js` 对外暴露):

| 导出名 | 源文件 |
|--------|--------|
| `AttackArrow` | `./plot/AttackArrow` |
| `DoubleArrow` | `./plot/DoubleArrow` |
| `FineArrow` | `./plot/FineArrow` |
| `GatheringPlace` | `./plot/GatheringPlace` |
| `TailedAttackArrow` | `./plot/TailedAttackArrow` |

---

## 7. FR 交叉引用矩阵 (FR Cross-Reference)

| 功能需求 | 实现类 | 关键方法/属性 | 源码行数 |
|---------|--------|-------------|---------|
| FR-007-001: 攻击箭头创建 | `AttackArrow` | `constructor`, `_getHierarchy`, `_getArrowHeadPoints`, `_getArrowBodyPoints` | 14-172 |
| FR-007-002: 燕尾攻击箭头 | `TailedAttackArrow` | `constructor`, `_getHierarchy` (overridden), `swallowTailFactor` | 13-87 |
| FR-007-003: 双箭头创建 | `DoubleArrow` | `constructor`, `_getHierarchy`, `_getArrowPoints`, `_getTempPoint4` | 14-243 |
| FR-007-004: 细长箭头创建 | `FineArrow` | `constructor`, `_getHierarchy`, `headAngle`, `neckAngle` | 14-97 |
| FR-007-005: 集结地域创建 | `GatheringPlace` | `constructor`, `_getHierarchy`, `t` parameter | 16-78 |
| FR-007-006: 位置实时更新 | 全部 5 个类 | `positions` setter → `_getHierarchy()` → `_delegate.polygon.hierarchy` = ... | 各类 31-34 行 |
| FR-007-007: 样式合并 | 全部 5 个类 | `setStyle(style)` → `Util.merge(_delegate.polygon, style)` | 各类末尾 |
| FR-007-008: 文本标签 | 全部 5 个类 | `setLabel(text, textStyle)` | 各类 (桩方法) |
| FR-007-009: 坐标转换 | `Transform`, `Parse` | `transformWGS84ArrayToCartesianArray`, `parsePositions`, `parsePolygonCoordToArray` | 各类 `_getHierarchy` 中调用 |
| FR-007-010: 类型注册 | 全部 5 个类 | `Overlay.registerType(typeName)` | 各类末行 |
