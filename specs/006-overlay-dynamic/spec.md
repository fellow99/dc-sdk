# 006-overlay-dynamic 规格说明 (spec.md)

> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应源码: `src/modules/overlay/dynamic/`, `src/modules/overlay/custom/`, `src/modules/overlay/html/`

---

## 1. 模块概述 (Module Overview)

006-overlay-dynamic 模块是 DC-SDK 中负责 **动态/时变叠加层 (Dynamic/Time-Varying Overlays)**、**自定义叠加层 (Custom Overlays)** 和 **HTML 叠加层 (HTML Overlays)** 的三个子模块集合。它们共享 `Overlay` 基类，但针对不同的可视化需求提供了三种差异化的实现路径：

### 1.1 三个子领域

| 子领域 | 源码目录 | 核心能力 |
|--------|---------|---------|
| **Dynamic (动态)** | `dynamic/` | 基于 `Cesium.SampledPositionProperty` 的时间序列位置插值，支持随时间移动的 Billboard 和 3D Model，含位置缓存与自动去除过期样本的机制 |
| **Custom (自定义)** | `custom/` | 在 Entity-Billboard 和 Entity-Label 基础上扩展了垂直线 (VLine) 和底部圆环 (BottomCircle) 装饰元素，适用于标注场景 |
| **HTML (HTML)** | `html/` | 纯 DOM 实现的 `DivIcon`，脱离 Cesium Entity 体系，通过 CSS transform 实现屏幕坐标定位，支持距离缩放和可见性控制，适用于富文本/复杂交互内容 |

### 1.2 模块定位

- **所属领域**: Overlay (叠加层) —— 可视化图层中的数据元素
- **上级模块**: `src/modules/overlay/` —— Overlay 系统，与 vector (矢量)、primitive (图元)、model (模型)、plot (标绘) 并列
- **使用场景**: 实时目标跟踪 (动态)、POI 标注增强 (自定义)、自定义信息窗口/弹窗 (HTML)

### 1.3 注册类型

本模块注册了五种 overlay 类型，通过 `Overlay.registerType()` 在框架全局类型系统中可用：

| 注册类型 | 对应类 | 底层对象 | 所属子领域 |
|---------|--------|---------|-----------|
| `dynamic_billboard` | `DynamicBillboard` | `Cesium.Entity` (billboard 属性) | dynamic |
| `dynamic_model` | `DynamicModel` | `Cesium.Entity` (model 属性) | dynamic |
| `custom_billboard` | `CustomBillboard` | `Cesium.Entity` (billboard 属性) | custom |
| `custom_label` | `CustomLabel` | `Cesium.Entity` (label 属性) | custom |
| `div_icon` | `DivIcon` | `HTMLElement` (div) | html |

### 1.4 设计共性

三个子领域共享以下 Overlay 基类特征：

- **委托模式 (Delegation)**: 每个类将 Cesium 原生对象或 HTMLElement 封装为 `this._delegate`，不继承 Cesium 类层次结构
- **类型注册**: 每个类在文件末尾调用 `Overlay.registerType(typeName)` 完成框架注册
- **状态管理**: 继承 `Overlay._state`（`State.INITIALIZED` 初始状态），通过生命周期事件 `ADD` / `REMOVE` 驱动
- **链式调用**: `setStyle()` 等方法统一返回 `this` 以支持链式调用
- **事件系统**: 通过 `_overlayEvent` (OverlayEvent) 支持 `on` / `off` / `fire` 订阅发布模式

---

## 2. 用户故事 (User Stories)

### US-006-01: 动态目标位置随时间变化

> 作为开发者，我可以向 `DynamicBillboard` 或 `DynamicModel` 不断添加带时间戳的位置样本，使其在地球上沿轨迹移动，从而模拟实时目标跟踪。

### US-006-02: 动态位置缓存与自动清理

> 作为开发者，我可以通过 `maxCacheSize` 控制动态 overlay 的位置缓存上限，当缓存超过上限时系统自动移除最旧位置样本以释放内存，从而避免无限增长导致的性能下降。

### US-006-03: 动态模型朝向自动跟随

> 作为开发者，当我使用 `DynamicModel` 时，系统自动根据速度方向计算模型朝向 (VelocityOrientationProperty)，使模型始终面向运动方向，以呈现逼真的移动效果。

### US-006-04: 动态 Billboard 图标与尺寸

> 作为开发者，我可以为 `DynamicBillboard` 设置图标 URL 和尺寸 (width/height)，使其随时间轴移动时保持视觉一致性。

### US-006-05: 动态 Overlay 样式定制

> 作为开发者，我可以通过 `setStyle(style)` 方法为动态 overlay 设置 Cesium Billboard/Model 样式属性，以控制透明度、颜色、缩放等视觉参数。

### US-006-06: 自定义 Billboard 创建

> 作为开发者，我可以使用 `CustomBillboard` 在指定地理位置放置带图标的标注点，并为其设置图标、尺寸、位置，从而构建 POI 标注系统。

### US-006-07: 自定义 Label 文本标注

> 作为开发者，我可以使用 `CustomLabel` 在指定地理位置显示文本标签，并为其设置字体、颜色、字号等样式，从而构建文字标注系统。

### US-006-08: 自定义标注垂直线

> 作为开发者，我可以为 `CustomBillboard` 或 `CustomLabel` 添加一条从标注点到地面的垂直线 (VLine)，以增强标注与地理位置的关联性。

### US-006-09: 自定义标注底部圆环

> 作为开发者，我可以为 `CustomBillboard` 或 `CustomLabel` 添加一个底部旋转圆环 (BottomCircle)，通过半透明椭圆在地面位置周期性旋转，增强标注的视觉动感。

### US-006-10: HTML DivIcon 创建

> 作为开发者，我可以通过 `DivIcon` 在地球上指定位置放置一个 HTML DOM 元素 (div)，以便渲染富文本内容、自定义样式或复杂交互组件。

### US-006-11: DivIcon 屏幕坐标定位

> 作为开发者，我创建 `DivIcon` 后，系统每帧自动将 3D 地理坐标转换为屏幕 2D 坐标，并通过 CSS transform 定位 div，实现 "贴地" 效果。

### US-006-12: DivIcon 距离缩放与可见性

> 作为开发者，我可以为 `DivIcon` 配置 `scaleByDistance` 和 `distanceDisplayCondition`，使图标随相机距离自动缩放，并在超出设定范围时自动隐藏。

### US-006-13: DivIcon 停靠位置偏移

> 作为开发者，我可以为 `DivIcon` 设置 `position` 样式 (topleft / topright / bottomleft / bottomright / center)，控制 div 相对于地理坐标点的偏移方向。

### US-006-14: DivIcon 鼠标事件交互

> 作为开发者，当我点击或悬停 `DivIcon` 时，系统触发 click / mouseover / mouseout 事件并传递 overlay 引用和位置信息，以便实现交互式信息窗口。

### US-006-15: 从 Cesium Entity 恢复 DivIcon

> 作为开发者，我可以通过静态工厂 `DivIcon.fromEntity(entity, content)` 从现有的 Cesium Entity 对象反解析出位置和属性，构造一个新的 `DivIcon` 实例。

---

## 3. 功能需求 (Functional Requirements)

> 关键词: MUST (必须), SHOULD (应该), MAY (可以) 遵循 RFC 2119 规范。

### FR-006-001: DynamicOverlay 基类位置采样

- **描述**: 系统 MUST 提供 `DynamicOverlay` 基类，内部使用 `Cesium.SampledPositionProperty` 管理时间序列位置数据。
- **核心属性**: `_startTime` (起始时间), `_lastTime` (最后时间), `_sampledPosition` (采样位置属性), `_cache` (时间戳数组), `_maxCacheSize` (最大缓存数，默认 10)。
- **输出**: `position` getter 返回当前时刻的 WGS84 坐标（通过 `Transform.transformCartesianToWGS84` 转换）。

### FR-006-002: 添加位置样本

- **描述**: 系统 MUST 提供 `addPosition(position, interval)` 方法，将位置坐标与相对当前时刻的时间偏移量 (interval，单位秒) 组合为时间样本添加到 `_sampledPosition`。
- **行为**: 每次添加前自动调用 `_removePosition()` 检查缓存上限。
- **返回值**: `addPosition` MUST 返回 `this` 以支持链式调用。

### FR-006-003: 位置缓存自动裁剪

- **描述**: `_removePosition()` 方法在 `_cache` 长度超过 `_maxCacheSize` 时 MUST 自动移除最旧的时间样本。移除时使用 `Cesium.SampledPositionProperty.removeSamples()` 按 `TimeInterval` 批量删除，并从 `_cache` 数组中同步截断。

### FR-006-004: DynamicBillboard 创建

- **描述**: 系统 MUST 支持通过 `new DynamicBillboard(position, icon)` 构造函数创建动态 Billboard overlay。
- **输入**: `position` (可被 `Parse.parsePosition` 处理的坐标格式)、`icon` (string，图标 URL)。
- **底层**: 初始化 `this._delegate = new Cesium.Entity({ billboard: {} })`。

### FR-006-005: DynamicBillboard 图标与尺寸

- **描述**: 系统 MUST 支持通过 `icon` setter 更新图标 URL（写入 `_delegate.billboard.image`），通过 `size` setter 设置宽度和高度（写入 `_delegate.billboard.width`/`height`）。
- **约束**: `size` 必须为数组 `[width, height]`，否则 SHOULD 抛出错误。

### FR-006-006: DynamicBillboard 挂载逻辑

- **描述**: `_mountedHook()` 中 MUST 设置前向外推类型为 `Cesium.ExtrapolationType.HOLD`（保持最近值），将初始位置作为第一个时间样本加入 `_sampledPosition`，并将 `_sampledPosition` 赋值给 `_delegate.position`。

### FR-006-007: DynamicModel 创建

- **描述**: 系统 MUST 支持通过 `new DynamicModel(position, modelUrl)` 构造函数创建动态 3D 模型 overlay。
- **输入**: `position` (可被 `Parse.parsePosition` 处理的坐标格式)、`modelUrl` (string，glTF/GLB 资源路径)。
- **底层**: 初始化 `this._delegate = new Cesium.Entity({ model: {} })`。

### FR-006-008: DynamicModel 速度方向自动朝向

- **描述**: `_mountedHook()` 中 MUST 将 `Cesium.VelocityOrientationProperty` 赋值给 `_delegate.orientation`，使模型朝向自动跟随运动速度方向。

### FR-006-009: DynamicModel 模型 URI 设置

- **描述**: 系统 MUST 支持通过 `modelUrl` setter 设置模型资源的 URI，setter MUST 同步更新 `_delegate.model.uri`。

### FR-006-010: 动态 Overlay 样式设置

- **描述**: 系统 MUST 支持通过 `setStyle(style)` 方法为 `DynamicBillboard` 和 `DynamicModel` 应用样式参数。
- **过滤**: `DynamicBillboard.setStyle` MUST 排除 `image`、`width`、`height`；`DynamicModel.setStyle` MUST 排除 `uri`。
- **返回值**: `setStyle` MUST 返回 `this`。

### FR-006-011: CustomBillboard 创建

- **描述**: 系统 MUST 支持通过 `new CustomBillboard(position, icon)` 构造函数创建自定义 Billboard overlay。
- **底层**: 初始化 `this._delegate = new Cesium.Entity({ billboard: {} })`，默认尺寸 `[32, 32]`。

### FR-006-012: CustomBillboard 位置、图标、尺寸

- **描述**: 系统 MUST 提供 `position`、`icon`、`size` 三个属性 getter/setter。`position` setter 中 MUST 通过 `Transform.transformWGS84ToCartesian` 转换并更新 `_delegate.position`。

### FR-006-013: CustomBillboard 标签设置

- **描述**: 系统 MUST 支持通过 `setLabel(text, textStyle)` 方法为 CustomBillboard 添加关联文本标签。该方法将 text 和 textStyle 合并为 `Cesium.LabelGraphics` 选项写入 `_delegate.label`。

### FR-006-014: CustomBillboard 垂直线

- **描述**: 系统 MUST 支持通过 `setVLine(style)` 方法为 CustomBillboard 添加从标注点到地面的垂直线 (polyline)。
- **条件**: 仅在 `_position.alt > 0` 且未设置 polyline 时生效。垂直线从 `[lng, lat, 0]` 延伸到 `[lng, lat, alt]`。

### FR-006-015: CustomBillboard 底部圆环

- **描述**: 系统 MUST 支持通过 `setBottomCircle(radius, style, rotateAmount)` 方法为 CustomBillboard 添加底部旋转椭圆环。使用 `Cesium.CallbackProperty` 驱动 `stRotation` 实现旋转动画，旋转达到 ±360° 时归零。

### FR-006-016: CustomLabel 创建

- **描述**: 系统 MUST 支持通过 `new CustomLabel(position, text)` 构造函数创建自定义文本标签 overlay。
- **底层**: 初始化 `this._delegate = new Cesium.Entity({ label: {} })`。

### FR-006-017: CustomLabel 文本与样式

- **描述**: 系统 MUST 提供 `text` 属性 setter（写入 `_delegate.label.text`）和 `setStyle(style)` 方法（排除 `text` 属性后合并）。

### FR-006-018: DivIcon 创建

- **描述**: 系统 MUST 支持通过 `new DivIcon(position, content)` 构造函数创建 HTML 叠加层 overlay。
- **底层**: `_delegate` 为通过 `DomUtil.create('div', 'div-icon')` 创建的 `HTMLElement`，非 Cesium 对象。

### FR-006-019: DivIcon 内容设置

- **描述**: 系统 MUST 支持通过 `content` setter 设置 div 内容。当传入 `string` 时设置 `innerHTML`；当传入 `Element` 时清空子节点并 `appendChild`。

### FR-006-020: DivIcon 可见性控制

- **描述**: 系统 MUST 支持通过 `show` setter 控制 div 的 CSS `visibility` 属性（`visible` / `hidden`）。

### FR-006-021: DivIcon 样式与距离自适应

- **描述**: 系统 MUST 支持通过 `setStyle(style)` 设置样式参数。支持 `scaleByDistance`（距离缩放，含 `near`/`nearValue`/`far`/`farValue`）和 `distanceDisplayCondition`（距离可见范围，含 `near`/`far`）。样式还支持 `position`（停靠位置：`center`/`topleft`/`topright`/`bottomleft`/`bottomright`）和 `className`。

### FR-006-022: DivIcon 每帧位置更新

- **描述**: `HtmlLayer` 在 `postRender` 回调中每帧遍历所有 `DivIcon`，将 WGS84 坐标转换为屏幕坐标，调用 `DivIcon._updateStyle()` 设置 CSS `transform: translate3d`。该逻辑 MUST 是只读的（不修改 DivIcon 业务状态）。

### FR-006-023: DivIcon 鼠标事件

- **描述**: 系统在 `_onAdd` 中 MUST 为 div 注册 `click`、`mouseover`、`mouseout` 事件监听器，触发时通过 `_overlayEvent.fire(MouseEventType.CLICK/MOUSE_OVER/MOUSE_OUT, params)` 派发事件，事件参数包含 `layer`、`overlay`、`position`。

### FR-006-024: DivIcon 从 Entity 反构

- **描述**: 系统 MUST 提供静态工厂方法 `DivIcon.fromEntity(entity, content)`，从 Cesium Entity 对象反解析出 `position` 和 `properties`，构造新的 `DivIcon` 实例。

### FR-006-025: Custom 与 Dynamic overlay 注册类型

- **描述**: 系统 MUST 在文件末尾注册 overlay 类型：`dynamic_billboard`、`dynamic_model`、`custom_billboard`、`custom_label`、`div_icon`，注册后可通过 `Overlay.getOverlayType()` 查询。

### FR-006-026: DivIcon 的前背面剔除

- **描述**: `_updateStyle()` 中 MUST 根据相机方向与地球表面法向量的点积判断目标是否位于地球背面 (isFront)，当目标在背面时设置 `visibility: hidden` 以模拟地球遮挡效果。

---

## 4. 关键实体 (Key Entities)

### 4.1 DynamicOverlay (抽象基类)

| 属性 | 类型 | 说明 |
|------|------|------|
| `_startTime` | `Cesium.JulianDate` | 首个位置样本的时间戳 |
| `_lastTime` | `Cesium.JulianDate` | 最近一次位置样本的时间戳 |
| `_sampledPosition` | `Cesium.SampledPositionProperty` | Cesium 时间序列位置插值属性 |
| `_cache` | `Array<Cesium.JulianDate>` | 时间戳缓存数组，用于裁剪判断 |
| `_maxCacheSize` | `number` | 位置缓存上限，默认 10 |

| 方法 | 签名 | 说明 |
|------|------|------|
| `addPosition(position, interval)` | `(Position, number) → DynamicOverlay` | 添加时间位置样本 |
| `get position` | `→ Position` | 获取当前时刻的位置 |
| `bindDom(content)` | `(string) → DynamicOverlay` | 绑定 DOM（预留方法，空实现） |

### 4.2 DynamicBillboard

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Cesium.Entity` | 含 `billboard` 属性的 Cesium Entity |
| `_position` | `Position` | 初始地理位置 |
| `_icon` | `string` | 图标 URL |
| `_size` | `[number, number]` | 图标宽高，默认 `[32, 32]` |

### 4.3 DynamicModel

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Cesium.Entity` | 含 `model` 属性的 Cesium Entity |
| `_position` | `Position` | 初始地理位置 |
| `_modelUrl` | `string` | glTF/GLB 模型 URL |

### 4.4 CustomBillboard

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Cesium.Entity` | 含 billboard、label、polyline、ellipse 的 Entity |
| `_position` | `Position` | 地理位置 |
| `_icon` | `string` | 图标 URL |
| `_size` | `[number, number]` | 图标宽高，默认 `[32, 32]` |

### 4.5 CustomLabel

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `Cesium.Entity` | 含 label、polyline、ellipse 的 Entity |
| `_position` | `Position` | 地理位置 |
| `_text` | `string` | 标签文本 |

### 4.6 DivIcon

| 属性 | 类型 | 说明 |
|------|------|------|
| `_delegate` | `HTMLElement` | CSS 类为 `div-icon` 的 div 元素 |
| `_position` | `Position` | 地理位置 |
| `_show` | `boolean` | 可见性状态 |

| 方法 | 签名 | 说明 |
|------|------|------|
| `_updateStyle(windowCoord, distance, isFront)` | `(Cartesian2, number, boolean) → void` | 每帧更新 CSS transform 和 visibility |
| `DivIcon.fromEntity(entity, content)` | `(Entity, string\|Element) → DivIcon` | 静态工厂从 Entity 反构 |

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-006-01: 动态 Billboard 跟随时间移动

1. 创建 `DynamicBillboard` 并添加至 `DynamicLayer`
2. 调用 `addPosition(position1, 0)` 和 `addPosition(position2, 5)`
3. 在 Cesium clock 推进 5 秒后，billboard 位置从 position1 移动到 position2
4. 当缓存超过 `maxCacheSize`（默认 10），最旧样本自动被移除

### AS-006-02: 动态 3D 模型带朝向运动

1. 创建 `DynamicModel` 并添加至 `DynamicLayer`
2. 添加多个位置样本
3. 模型朝向自动随运动速度方向旋转（`VelocityOrientationProperty` 生效）

### AS-006-03: 自定义 Billboard 带垂直线和底部圆环

1. 创建 `CustomBillboard` 并设置高度 alt > 0
2. 调用 `setVLine()` 添加垂直线
3. 调用 `setBottomCircle(100, {...}, 0.01)` 添加旋转底部圆环
4. 垂直线从 ground 延伸到 billboard 位置，底部圆环在地面位置旋转

### AS-006-04: 自定义 Label 带底部圆环

1. 创建 `CustomLabel` 并设置 text
2. 调用 `setBottomCircle(50, {...}, 0.02)`
3. 文本标签显示在指定位置，底部椭圆环持续旋转

### AS-006-05: DivIcon 距离缩放和背面隐藏

1. 创建 `DivIcon` 并添加至 `HtmlLayer`
2. 设置 `scaleByDistance = { near: 100, nearValue: 1.0, far: 10000, farValue: 0.1 }`
3. 设置 `distanceDisplayCondition = { near: 0, far: 5000 }`
4. 相机靠近时图标放大，远离时缩小；超过 5000 米自动隐藏；转到地球背面时自动隐藏

### AS-006-06: DivIcon 点击交互

1. 创建 `DivIcon` 并添加至 `HtmlLayer`
2. 监听 `overlayEvent.on('click', callback)`
3. 点击 div 图标时 callback 被触发，参数中包含 `layer`、`overlay`、`position`
