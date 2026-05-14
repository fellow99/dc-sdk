# 006-overlay-dynamic 技术方案 (plan.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应 spec: [spec.md](./spec.md)
> 对应源码: `src/modules/overlay/dynamic/`, `src/modules/overlay/custom/`, `src/modules/overlay/html/`

---

## 1. 技术背景 (Technical Context)

### 1.1 运行时环境

- **平台**: Browser (WebGL 2.0 推荐, WebGL 1.0 兼容)
- **Cesium 版本**: ^1.137.0 (peer dependency)
- **模块格式**: ES Module

### 1.2 依赖关系

| 依赖 | 方向 | 说明 |
|------|------|------|
| `Cesium` | import | 提供 `SampledPositionProperty`, `VelocityOrientationProperty`, `Entity`, `ExtrapolationType`, `JulianDate`, `SceneTransforms` 等底层 3D/时间 API |
| `Overlay` (基类) | extends | 叠加层生命周期、事件、属性基类 (`src/modules/overlay/Overlay.js`) |
| `OverlayType` | register | overlay 类型注册中心 (`src/modules/overlay/OverlayType.js`) |
| `Parse` | import | 位置解析工具 (`src/modules/parse/Parse.js`)，将坐标输入解析为规范化 Position |
| `Transform` | import | 坐标系变换工具 (`src/modules/transform/`)，WGS84 ↔ Cartesian 互转 |
| `State` | import | 状态枚举 (`src/modules/state/State.js`) |
| `Util` / `DomUtil` | import | 工具函数，含 `Util.merge`, `Util.uuid`, `DomUtil.create`, `DomUtil.addClass` |
| `isBetween` | import | 数学判断函数 (`src/modules/math/`) |
| `MouseEventType` | import | 鼠标事件类型枚举 (`src/modules/event/`) |
| `DynamicLayer` | addOverlay | 承载 DynamicBillboard/DynamicModel 的 Layer 类型 (`src/modules/layer/type/DynamicLayer.js`) |
| `HtmlLayer` | addOverlay | 承载 DivIcon 的 Layer 类型 (`src/modules/layer/type/HtmlLayer.js`) |
| `VectorLayer` | addOverlay | 承载 CustomBillboard/CustomLabel 的 Layer 类型 (`src/modules/layer/type/VectorLayer.js`) |

### 1.3 与其他模块的关系

```
Layer System (002)
    │
    ├── DynamicLayer ──── addOverlay() ──── DynamicBillboard / DynamicModel
    ├── VectorLayer  ──── addOverlay() ──── CustomBillboard / CustomLabel
    └── HtmlLayer    ──── addOverlay() ──── DivIcon
                            │
                            ▼
                      Overlay (基类)
                            │
              ┌─────────────┼─────────────┐
              │             │             │
          dynamic/       custom/       html/
              │             │             │
       Parse ─┴── Transform ─┴── State ───┘
```

- **002-layer-system**: `DynamicLayer` (Cesium.CustomDataSource) 承载 Entity 类型的 Dynamic overlay；`VectorLayer` (Cesium.CustomDataSource) 承载 Entity 类型的 Custom overlay；`HtmlLayer` (div container) 以 DOM 操作方式承载 DivIcon
- **014-utils-infra**: Parse 模块将多种位置输入格式规范化，Transform 模块处理 WGS84 ↔ Cartesian 坐标换算，DomUtil 负责 DOM 创建
- **同级 modules**: Dynamic/Custom/HTML overlay 与 Vector/Primitive/Model/Plot overlay 共享 Overlay 基类和 Layer 挂载机制

### 1.4 两种渲染路径

本模块包含两种完全不同的渲染路径：

**路径 A — Cesium Entity 渲染** (Dynamic / Custom):
- `_delegate` = `Cesium.Entity` 实例
- 挂载时由 Layer 将 Entity 添加到 `Cesium.CustomDataSource.entities`
- Cesium 引擎负责每帧渲染和坐标转换
- 适用于 DynamicBillboard / DynamicModel / CustomBillboard / CustomLabel

**路径 B — 纯 DOM 渲染** (HTML / DivIcon):
- `_delegate` = `HTMLElement` (div)
- `HtmlLayer` 在 `scene.postRender` 回调中每帧手动将 WGS84 坐标 → 屏幕坐标 → CSS transform
- 完全脱离 Cesium Entity 体系
- 适用于 DivIcon（富文本、自定义交互）

---

## 2. 合规性检查 (Constitution Compliance)

| 原则 | 状态 | 证据 |
|------|------|------|
| **委托而非继承** (Delegation Over Inheritance) | ✅ | DynamicBillboard/DynamicModel/CustomBillboard/CustomLabel 的 `_delegate` 均为 `Cesium.Entity`；DivIcon 的 `_delegate` 为 `HTMLElement`；均不继承 Cesium 类 |
| **集中化模块导出** (Centralized Module Exports) | ✅ | `src/modules/overlay/index.js` 中显式导出 DynamicBillboard/DynamicModel/CustomBillboard/CustomLabel/DivIcon |
| **全局参数系统** (Global Parameter System) | ✅ | 本模块不直接使用 setParam/getParam，但 Transform 和 Parse 内部通过全局参数获取 baseUrl 等信息 |
| **ES Module 架构** (ES Module Architecture) | ✅ | 所有源文件使用 `import`/`export` 语法 |
| **状态机** (State Machine) | ✅ | 每个类构造函数末尾设置 `this._state = State.INITIALIZED`，生命周期由 Overlay 基类事件驱动 |
| **工厂方法** (Static Factory) | ✅ | `DivIcon.fromEntity(entity, content)` 为静态工厂方法，从 Cesium Entity 反构 DivIcon 实例 |

---

## 3. 数据模型 (Data Model)

### 3.1 Position（位置数据结构）

所有 Overlay 使用的统一位置数据类型，由 `Parse.parsePosition()` 处理和规范化：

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

### 3.2 DynamicOverlay 内部状态

```
DynamicOverlay (抽象基类) {
  ┌─ _sampledPosition: SampledPositionProperty ──────┐
  │  .addSample(time: JulianDate, position: Cartesian3) │  ← addPosition()
  │  .removeSamples(interval: TimeInterval)              │  ← _removePosition()
  │  .forwardExtrapolationType: ExtrapolationType.HOLD   │  ← _mountedHook()
  │  .getValue(time: JulianDate) → Cartesian3            │  ← position getter
  └──────────────────────────────────────────────────┘
  _startTime: JulianDate          // 首个样本时间
  _lastTime: JulianDate           // 最末样本时间
  _cache: JulianDate[]            // 时间戳缓存
  _maxCacheSize: number = 10      // 缓存上限
}
```

**时间序列数据流**:
```
addPosition(pos, interval)
    │
    ├── _removePosition()  // 检查缓存上限，移除过期样本
    │
    ├── JulianDate.now() → now
    ├── now + interval → sampleTime
    ├── Parse.parsePosition(pos) → Position
    ├── Transform.transformWGS84ToCartesian(Position) → Cartesian3
    ├── _sampledPosition.addSample(sampleTime, Cartesian3)
    └── _cache.push(sampleTime)
```

### 3.3 DynamicBillboard 内部状态

```
DynamicBillboard extends DynamicOverlay {
  ┌─ _delegate: Entity ────────────────────────┐
  │  .position: PositionProperty               │  ← _sampledPosition (赋值)
  │  .billboard: {                             │
  │    image: string,                          │  ← icon setter
  │    width: number,                          │  ← size setter
  │    height: number,                         │  ← size setter
  │    ...style properties                     │  ← setStyle(style) 合并
  │  }                                         │
  └─────────────────────────────────────────────┘
  _position: Position
  _icon: string
  _size: [number, number] = [32, 32]
  _state: State = INITIALIZED
}
```

### 3.4 DynamicModel 内部状态

```
DynamicModel extends DynamicOverlay {
  ┌─ _delegate: Entity ────────────────────────┐
  │  .position: PositionProperty               │  ← _sampledPosition (赋值)
  │  .orientation: PositionProperty            │  ← VelocityOrientationProperty
  │  .model: {                                 │
  │    uri: string,                            │  ← modelUrl setter
  │    ...style properties                     │  ← setStyle(style) 合并
  │  }                                         │
  └─────────────────────────────────────────────┘
  _position: Position
  _modelUrl: string
  _state: State = INITIALIZED
}
```

### 3.5 CustomBillboard 内部状态

```
CustomBillboard extends Overlay {
  ┌─ _delegate: Entity ────────────────────────┐
  │  .position: Cartesian3                     │  ← Transform.transformWGS84ToCartesian
  │  .billboard: {                             │
  │    image: string,                          │  ← icon setter
  │    width: number,                          │  ← size setter
  │    height: number,                         │  ← size setter
  │    ...style properties                     │  ← setStyle(style)
  │  }                                         │
  │  .label: LabelGraphics                     │  ← setLabel(text, textStyle)
  │  .polyline: PolylineGraphics              │  ← setVLine(style) [条件: alt>0]
  │  .ellipse: EllipseGraphics                │  ← setBottomCircle(radius, style, rotateAmount)
  └─────────────────────────────────────────────┘
  _position: Position
  _icon: string
  _size: [number, number] = [32, 32]
  _state: State = INITIALIZED
}
```

### 3.6 CustomLabel 内部状态

```
CustomLabel extends Overlay {
  ┌─ _delegate: Entity ────────────────────────┐
  │  .position: Cartesian3                     │  ← Transform.transformWGS84ToCartesian
  │  .label: {                                 │
  │    text: string,                           │  ← text setter
  │    ...style properties                     │  ← setStyle(style)
  │  }                                         │
  │  .polyline: PolylineGraphics              │  ← setVLine(style) [条件: alt>0]
  │  .ellipse: EllipseGraphics                │  ← setBottomCircle(radius, style, rotateAmount)
  └─────────────────────────────────────────────┘
  _position: Position
  _text: string
  _state: State = INITIALIZED
}
```

### 3.7 DivIcon 内部状态

```
DivIcon extends Overlay {
  ┌─ _delegate: HTMLElement (div) ─────────────┐
  │  .id = this._id                            │
  │  .className = 'div-icon'                   │
  │  .style.position = 'absolute'              │
  │  .style.top = '0'                          │
  │  .style.left = '0'                         │
  │  .style.transform = 'translate3d(x, y, 0) scale3d(s,s,1)'  │  ← 每帧更新
  │  .style.visibility = 'visible'|'hidden'    │  ← show / _updateStyle
  │  .innerHTML / childNodes                   │  ← content setter
  │  event listeners: click, mouseover, mouseout│  ← _onAdd 中注册
  └─────────────────────────────────────────────┘
  _position: Position
  _show: boolean = true
  _style: {
    position?: 'center'|'topleft'|'topright'|'bottomleft'|'bottomright',
    scaleByDistance?: { near, nearValue, far, farValue },
    distanceDisplayCondition?: { near, far },
    className?: string
  }
  _state: State = INITIALIZED
}
```

---

## 4. 接口合约 (Interface Contracts)

### 4.1 公开构造 API

| 构造函数 | 参数 | 返回类型 | 对应 FR |
|---------|------|---------|---------|
| `new DynamicBillboard(position, icon)` | `position: Position\|Array\|Object`, `icon: string` | `DynamicBillboard` | FR-006-004 |
| `new DynamicModel(position, modelUrl)` | `position: Position\|Array\|Object`, `modelUrl: string` | `DynamicModel` | FR-006-007 |
| `new CustomBillboard(position, icon)` | `position: Position\|Array\|Object`, `icon: string` | `CustomBillboard` | FR-006-011 |
| `new CustomLabel(position, text)` | `position: Position\|Array\|Object`, `text: string` | `CustomLabel` | FR-006-016 |
| `new DivIcon(position, content)` | `position: Position\|Array\|Object`, `content: string\|Element` | `DivIcon` | FR-006-018 |

### 4.2 DynamicOverlay 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `maxCacheSize` (set) | `maxCacheSize = number` | `void` | FR-006-001 |
| `maxCacheSize` (get) | - | `number` | FR-006-001 |
| `position` (get) | - | `Position` | FR-006-001 |
| `addPosition(position, interval)` | `(position: Position\|Array\|Object, interval: number)` | `DynamicOverlay` (this) | FR-006-002 |
| `bindDom(content)` | `(content: string)` | `DynamicOverlay` (this) | FR-006-001 |

### 4.3 DynamicBillboard 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `icon` (set) | `icon = string` | `void` | FR-006-005 |
| `icon` (get) | - | `string` | FR-006-005 |
| `size` (set) | `size = [number, number]` | `void` | FR-006-005 |
| `size` (get) | - | `[number, number]` | FR-006-005 |
| `setStyle(style)` | `style: object` | `DynamicBillboard` (this) | FR-006-010 |

### 4.4 DynamicModel 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `modelUrl` (set) | `modelUrl = string` | `void` | FR-006-009 |
| `modelUrl` (get) | - | `string` | FR-006-009 |
| `setStyle(style)` | `style: object` | `DynamicModel` (this) | FR-006-010 |

### 4.5 CustomBillboard 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `position` (set) | `position = Position\|Array\|Object` | `void` | FR-006-012 |
| `position` (get) | - | `Position` | FR-006-012 |
| `icon` (set) | `icon = string` | `void` | FR-006-012 |
| `icon` (get) | - | `string` | FR-006-012 |
| `size` (set) | `size = [number, number]` | `void` | FR-006-012 |
| `size` (get) | - | `[number, number]` | FR-006-012 |
| `setLabel(text, textStyle)` | `(text: string, textStyle?: object)` | `CustomBillboard` (this) | FR-006-013 |
| `setVLine(style)` | `(style?: object)` | `CustomBillboard` (this) | FR-006-014 |
| `setBottomCircle(radius, style, rotateAmount)` | `(radius: number, style?: object, rotateAmount?: number)` | `CustomBillboard` (this) | FR-006-015 |
| `setStyle(style)` | `style: object` | `CustomBillboard` (this) | FR-006-010 |

### 4.6 CustomLabel 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `position` (set) | `position = Position\|Array\|Object` | `void` | FR-006-012 |
| `position` (get) | - | `Position` | FR-006-012 |
| `text` (set) | `text = string` | `void` | FR-006-017 |
| `text` (get) | - | `string` | FR-006-017 |
| `setVLine(style)` | `(style?: object)` | `CustomLabel` (this) | FR-006-014 |
| `setBottomCircle(radius, style, rotateAmount)` | `(radius: number, style?: object, rotateAmount?: number)` | `CustomLabel` (this) | FR-006-015 |
| `setStyle(style)` | `style: object` | `CustomLabel` (this) | FR-006-017 |

### 4.7 DivIcon 公开方法合约

| 方法/属性 | 签名 | 返回值 | 对应 FR |
|-----------|------|--------|---------|
| `show` (set) | `show = boolean` | `void` | FR-006-020 |
| `show` (get) | - | `boolean` | FR-006-020 |
| `position` (set) | `position = Position\|Array\|Object` | `void` | FR-006-018 |
| `position` (get) | - | `Position` | FR-006-018 |
| `content` (set) | `content = string\|Element` | `void` | FR-006-019 |
| `content` (get) | - | `NodeList` | FR-006-019 |
| `setStyle(style)` | `style: object` | `DivIcon` (this) | FR-006-021 |
| `setLabel(text, textStyle)` | `(text: string, textStyle?: object)` | `DivIcon` (this) | FR-006-018 |
| `DivIcon.fromEntity(entity, content)` | `(entity: Cesium.Entity, content: string\|Element)` | `DivIcon` | FR-006-024 |

### 4.8 内部方法（不对外暴露）

| 方法 | 所属类 | 签名 | 说明 |
|------|--------|------|------|
| `_removePosition()` | `DynamicOverlay` | `() → void` | 裁剪过期位置缓存 |
| `_updateStyle(windowCoord, distance, isFront)` | `DivIcon` | `(Cartesian2, number, boolean) → void` | 每帧更新 CSS 定位/缩放/可见性 |
| `_onAdd(layer)` | `DivIcon` | `(Layer) → void` | 将 div 追加到 HtmlLayer 并注册事件 |
| `_onRemove()` | `DivIcon` | `() → void` | 从 HtmlLayer 移除 div |
| `_mountedHook()` | 各子类 | `() → void` | Overlay 挂载时初始化委托对象 |

### 4.9 Layer 接口依赖

| Layer 类型 | 对应的 Cesium/HTML 容器 | 支持的 overlay 类型 |
|-----------|------------------------|-------------------|
| `DynamicLayer` | `Cesium.CustomDataSource` | `dynamic_billboard`, `dynamic_model` |
| `VectorLayer` | `Cesium.CustomDataSource` | `custom_billboard`, `custom_label` |
| `HtmlLayer` | `HTMLElement` (div.html-layer) | `div_icon` |

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 架构模式

```
                    ┌─────────────┐
                    │   Overlay   │  (基类: 生命周期, 事件, 样式)
                    └──────┬──────┘
                           │ extends
              ┌────────────┼────────────────┐
              │            │                │
     ┌────────┴───┐  ┌────┴────┐   ┌───────┴────┐
     │DynamicOver │  │ Overlay │   │  Overlay   │
     │   lay      │  │ (direct)│   │  (direct)  │
     └────────┬───┘  └────┬────┘   └───────┬────┘
              │           │                │
     ┌────────┴───┐  ┌────┴────┐   ┌───────┴────┐
     │DynamicBill │  │CustomBill│   │  DivIcon   │
     │board/Dyna  │  │board/Cus │   │            │
     │micModel    │  │tomLabel  │   │            │
     └────────────┘  └─────────┘   └────────────┘
```

- `DynamicOverlay` 是一个中间抽象基类，封装了 `SampledPositionProperty` 和位置缓存管理逻辑，供 DynamicBillboard 和 DynamicModel 共享
- `CustomBillboard` 和 `CustomLabel` 直接继承 `Overlay`，不使用时间序列，是静态叠加层
- `DivIcon` 直接继承 `Overlay`，但完全使用 DOM 渲染路径

### 5.2 时间序列管理 (Dynamic)

```
addPosition() 调用链:
  1. addPosition(pos, interval)
  2.   └── _removePosition()              // 缓存溢出检测与裁剪
  3.   └── JulianDate.now() + interval    // 计算采样时间
  4.   └── Parse → Transform              // 坐标转换
  5.   └── _sampledPosition.addSample()   // 写入 Cesium 时间序列
  6.   └── _cache.push()                  // 写入时间戳缓存

_mountedHook() 调用链 (DynamicBillboard):
  1. forwardExtrapolationType = HOLD     // 超出时间范围时保持最后位置
  2. _sampledPosition.addSample(startTime, initialPos)
  3. _delegate.position = _sampledPosition
  4. icon = this._icon, size = this._size

_mountedHook() 调用链 (DynamicModel):
  1. forwardExtrapolationType = HOLD
  2. _sampledPosition.addSample(startTime, initialPos)
  3. _delegate.position = _sampledPosition
  4. _delegate.orientation = VelocityOrientationProperty(_sampledPosition)
  5. modelUrl = this._modelUrl
```

### 5.3 屏幕坐标转换 (DivIcon)

```
HtmlLayer._onAdd():
  scene.postRender 回调 (每帧):
    ├── 遍历每个 DivIcon
    ├── Transform.transformWGS84ToCartesian(divIcon.position) → cartesian3
    ├── globe.ellipsoid.geodeticSurfaceNormal(cartesian3) → up vector
    ├── SceneTransforms.worldToWindowCoordinates(scene, cartesian3) → windowCoord
    ├── Cartesian3.distance(camera.positionWC, cartesian3) → distance
    ├── Cartesian3.dot(camera.direction, up) → dot product (背面检测)
    └── divIcon._updateStyle(windowCoord, distance, isFront)
         ├── 计算 CSS translate3d (x, y) ← 根据 style.position 偏移量
         ├── 计算 CSS scale3d (s) ← 根据 scaleByDistance 线性插值
         ├── 判断距离可见性 ← 根据 distanceDisplayCondition
         └── 设置 delegate.style.transform 和 visibility
```

### 5.4 装饰元素 (Custom)

CustomBillboard / CustomLabel 的 VLine 和 BottomCircle 实现：

**VLine (垂直线)**:
- 当 `_position.alt > 0` 时（即有高度），在 `_delegate` 上设置 `polyline` 属性
- 线段 from `[lng, lat, 0]` to `[lng, lat, alt]`
- 使用 `Transform.transformWGS84ArrayToCartesianArray` 批量坐标转换

**BottomCircle (底部圆环)**:
- 在 `_delegate` 上设置 `ellipse` 属性
- `semiMajorAxis` / `semiMinorAxis` = radius
- `stRotation` 使用 `Cesium.CallbackProperty` 持续递增，达到 ±360° 归零
- `rotateAmount` 控制每帧旋转增量

### 5.5 生命周期集成

所有 overlay 统一通过 Overlay 基类的生命周期钩子工作：

```
Overlay._onAdd(layer):
  1. this._layer = layer
  2. this._mountedHook()          // 子类实现: 初始化委托对象
  3. layer.delegate.entities.add(this._delegate)   // Entity路径
     或 layer.delegate.appendChild(this._delegate) // DOM路径(DivIcon)
  4. this._state = State.ADDED

Overlay._onRemove():
  1. layer.delegate.entities.remove(this._delegate)  // Entity路径
     或 layer.delegate.removeChild(this._delegate)   // DOM路径(DivIcon)
  2. this._state = State.REMOVED
```

### 5.6 DivIcon 事件委派

DivIcon 的交互事件在 `_onAdd` 中注册到原生 DOM 元素：

```
div.addEventListener('click', () => {
  this._overlayEvent.fire(MouseEventType.CLICK, {
    layer: this._layer,
    overlay: this,
    position: Transform.transformWGS84ToCartesian(this._position)
  })
})
// 类似地: mouseover, mouseout
```

---

## 6. 文件清单 (File Inventory)

### 6.1 Dynamic 子模块

| 文件 | 路径 | 职责 | 代码行数 | 核心导出 |
|------|------|------|---------|---------|
| DynamicOverlay.js | `src/modules/overlay/dynamic/DynamicOverlay.js` | 动态 overlay 抽象基类，封装 SampledPositionProperty 与位置缓存管理 | 95 行 | `DynamicOverlay` |
| DynamicBillboard.js | `src/modules/overlay/dynamic/DynamicBillboard.js` | 动态 Billboard overlay，随时间移动的图标 | 86 行 | `DynamicBillboard` |
| DynamicModel.js | `src/modules/overlay/dynamic/DynamicModel.js` | 动态 3D 模型 overlay，随时间移动的 glTF 模型 | 74 行 | `DynamicModel` |

### 6.2 Custom 子模块

| 文件 | 路径 | 职责 | 代码行数 | 核心导出 |
|------|------|------|---------|---------|
| CustomBillboard.js | `src/modules/overlay/custom/CustomBillboard.js` | 自定义 Billboard，支持 VLine 和 BottomCircle 装饰 | 145 行 | `CustomBillboard` |
| CustomLabel.js | `src/modules/overlay/custom/CustomLabel.js` | 自定义 Label，支持 VLine 和 BottomCircle 装饰 | 117 行 | `CustomLabel` |

### 6.3 HTML 子模块

| 文件 | 路径 | 职责 | 代码行数 | 核心导出 |
|------|------|------|---------|---------|
| DivIcon.js | `src/modules/overlay/html/DivIcon.js` | HTML DOM overlay，CSS transform 定位，支持距离缩放/背面剔除 | 222 行 | `DivIcon` |

### 6.4 关联 Layer 文件

| 文件 | 路径 | 职责 |
|------|------|------|
| DynamicLayer.js | `src/modules/layer/type/DynamicLayer.js` | 承载 dynamic 类型 overlay 的 Layer，基于 Cesium.CustomDataSource |
| HtmlLayer.js | `src/modules/layer/type/HtmlLayer.js` | 承载 DivIcon 的 Layer，基于 div 容器 + postRender 更新 |

### 6.5 模块入口

| 文件 | 路径 | 导出的本模块内容 |
|------|------|-----------------|
| index.js | `src/modules/overlay/index.js` | `DynamicBillboard`, `DynamicModel`, `CustomBillboard`, `CustomLabel`, `DivIcon` |

### 6.6 对照表: 注册类型 ↔ 文件 ↔ FR

| 注册类型 | 文件 | FR |
|---------|------|-----|
| `dynamic_billboard` | `DynamicBillboard.js` (第84行) | FR-006-004 ~ FR-006-006 |
| `dynamic_model` | `DynamicModel.js` (第72行) | FR-006-007 ~ FR-006-009 |
| `custom_billboard` | `CustomBillboard.js` (第143行) | FR-006-011 ~ FR-006-015 |
| `custom_label` | `CustomLabel.js` (第115行) | FR-006-016 ~ FR-006-017 |
| `div_icon` | `DivIcon.js` (第220行) | FR-006-018 ~ FR-006-024, FR-006-026 |

---

## 7. 注意事项 (Notes)

1. **性能考量**: Dynamic 模块的 `_cache` 数组和 `_sampledPosition` 会随时间增长。`maxCacheSize` 默认值为 10，适用于中等频率的位置更新（如 GPS 追踪）。高频更新场景下建议降低 `maxCacheSize` 或在应用层主动控制 `addPosition` 频率。

2. **DivIcon DOM 操作**: DivIcon 使用 `position: absolute` + CSS transform，每帧在 `postRender` 中更新。大量 DivIcon（> 1000 个）可能引起 DOM 重排/重绘性能问题。高密度场景建议改用 Entity-based Billboard。

3. **Cesium 时钟依赖**: Dynamic 模块依赖 Cesium Clock (`JulianDate.now()`) 作为时间基准。如果 Cesium Clock 未运行或暂停，`addPosition` 的时间戳和 `position` getter 的返回值可能不符合预期。

4. **Custom 装饰元素限制**: `setVLine()` 仅在 `_position.alt > 0` 时生效（即标注物必须有高度才会显示垂直线）。`setBottomCircle()` 的旋转动画使用 `CallbackProperty`，不会自动停止——移除 overlay 时需确保 Layer 正确清理 Entity。

5. **无 CZML 支持**: 与 005-overlay-model 不同，本模块的 Dynamic overlay 不使用 CZML 格式定义时间序列，而是通过编程式 API (`addPosition`) 动态注入位置样本。
