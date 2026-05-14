# 010 — Animation & Effect Module Specification (spec.md)

> 模块编号: 010-animation-effect
> 项目: DC-SDK v5.0.0
> 状态: Implemented (As-Built)
> 生成日期: 2026-05-14
> 对应实现: `src/modules/animation/`, `src/modules/effect/`, `src/modules/weather/`

---

## 1. 模块概述

Animation & Effect 模块是 DC-SDK 的**视觉增强与相机控制模块**，涵盖三大功能领域：相机动画（Camera Animation）、后处理特效（Post-Processing Effect）、天气模拟（Weather Simulation）。本模块使开发者能够以声明式 API 控制三维场景的视觉呈现，而无需直接操作 Cesium 底层渲染管线。

### 1.1 本模块范围

| 领域 | 子模块 | 文件位置 | 类型数 |
|------|--------|----------|--------|
| 相机动画 | Camera Animation | `src/modules/animation/` | 6 种 |
| 后处理特效 | Post-Processing Effect | `src/modules/effect/` | 8 种 |
| 天气模拟 | Weather Simulation | `src/modules/weather/` | 4 种 |

### 1.2 解决的问题

- **相机动画的高层封装**：Cesium 原生相机 API（`camera.flyTo`、`camera.lookAt`、`camera.setView`、ICRF 变换）分散且参数复杂；Animation 基类提供统一的 `start()` / `stop()` 生命周期，子类封装具体的动画逻辑。
- **后处理管线的简化访问**：Cesium 的 `PostProcessStage` / `PostProcessStageComposite` 创建和配置需要模板代码；Effect 模块将每个效果封装为独立的 class，通过 `enable` 属性开关，参数通过 setter 实时更新。
- **天气特效的集成**：雨、雪、雾等天气效果需要自定义 GLSL shader 和 PostProcessStage；Weather 模块内置了完整的 shader 和参数系统，开发者无需编写 GLSL。
- **类型注册与可扩展性**：AnimationType 提供静态注册表，允许框架内部按名称查找动画类型。

### 1.3 模块边界

| 包含 | 不包含 |
|------|--------|
| 相机飞越（Flying）—— 沿路径点序列飞行 | 轨迹播放（Track）—— 属于模块 012-roaming-track |
| 环绕点/环绕视图（AroundPoint/AroundView） | 漫游控制器（RoamingController）—— 属于模块 012 |
| 地球自转（GlobeRotate）—— ICRF 帧旋转 | 历史轨迹回放（HistoryTrack）—— 属于模块 012 |
| 圆形扫描/雷达扫描（CircleScan/RadarScan）—— 后处理扫描效果 | 标绘（Plot）—— 属于模块 007 |
| 8 种后处理特效（Bloom/Brightness/BlackAndWhite 等） | 材质系统（Material）—— 属于模块 009（但 CircleScan/RadarScan 复用其中的 GLSL shader） |
| 4 种天气效果（Rain/Snow/Fog/Cloud） | 场景配置（Scene Option）—— 属于模块 001 |

---

## 2. 用户故事 (User Stories)

### 2.1 相机动画

- **US-010-ANIM-01**: 作为一名开发者，我可以控制相机沿一组预定义的途经点飞行，以实现场景导览功能。
- **US-010-ANIM-02**: 作为一名开发者，我可以设置飞行路径是否循环播放、每个途经点的停留时间和飞行时长。
- **US-010-ANIM-03**: 作为一名开发者，我可以暂停和恢复飞行动画。
- **US-010-ANIM-04**: 作为一名开发者，我可以让相机围绕一个指定的经纬度点旋转，并控制旋转速度、俯仰角和视距。
- **US-010-ANIM-05**: 作为一名开发者，我可以让相机在当前视角位置原地旋转，无需指定目标点。
- **US-010-ANIM-06**: 作为一名开发者，我可以启动地球自转动画，以展示全球全貌。
- **US-010-ANIM-07**: 作为一名开发者，我可以控制地球自转速度。
- **US-010-ANIM-08**: 作为一名开发者，我可以启动圆形扫描和雷达扫描效果，以突出显示指定区域。

### 2.2 后处理特效

- **US-010-EFF-01**: 作为一名开发者，我可以通过设置 `enable = true/false` 开关任意后处理特效。
- **US-010-EFF-02**: 作为一名开发者，我可以在运行时调整特效参数（如 Bloom 的对比度/亮度/模糊半径），并获得实时视觉反馈。
- **US-010-EFF-03**: 作为一名开发者，我可以限制特效仅作用于指定的 Cesium 对象（通过 `selected` 属性）。
- **US-010-EFF-04**: 作为一名开发者，我可以为场景添加辉光（Bloom）效果，并控制亮度阈值、模糊 sigma 值和步长。
- **US-010-EFF-05**: 作为一名开发者，我可以为场景添加亮度（Brightness）调整，支持负值变暗、正值变亮。
- **US-010-EFF-06**: 作为一名开发者，我可以为场景添加黑白（BlackAndWhite）效果，并控制灰度等级。
- **US-010-EFF-07**: 作为一名开发者，我可以为场景添加景深（DepthOfField）效果，模拟相机对焦。
- **US-010-EFF-08**: 作为一名开发者，我可以为场景添加镜头光晕（LensFlare）效果，模拟强光源。
- **US-010-EFF-09**: 作为一名开发者，我可以为场景添加夜视（NightVision）效果。
- **US-010-EFF-10**: 作为一名开发者，我可以为场景添加轮廓线（Silhouette）效果，高亮选中对象的边缘。
- **US-010-EFF-11**: 作为一名开发者，我可以为场景添加天际线（SkyLine）效果，显示地形/建筑物的轮廓线。

### 2.3 天气模拟

- **US-010-WTH-01**: 作为一名开发者，我可以通过 `enable` 属性在场景中开关雨、雪、雾、云天气效果。
- **US-010-WTH-02**: 作为一名开发者，我可以控制雨/雪的降落速度。
- **US-010-WTH-03**: 作为一名开发者，我可以控制降雨的混合强度（mixNum）。
- **US-010-WTH-04**: 作为一名开发者，我可以控制雾的距离参数（近/远边界和对应浓度）和颜色。
- **US-010-WTH-05**: 作为一名开发者，我可以控制云层的旋转速度。

---

## 3. 功能需求 (Functional Requirements)

所有需求遵循 RFC 2119 的关键词约定：**MUST**（必须）、**SHOULD**（应该）、**MAY**（可以）。

### FR-010-ANIM-001: Animation 基类生命周期

- **FR-010-ANIM-001.1**: Animation 基类 **MUST** 提供 `start()` 和 `stop()` 两个公共方法，分别用于启动和停止动画。
- **FR-010-ANIM-001.2**: Animation 基类 **MUST** 在 `start()` 中设置 `viewer.clock.shouldAnimate = true`。
- **FR-010-ANIM-001.3**: Animation 基类 **MUST** 支持通过 `_options.duration` 设置自动停止时间（秒），到期后调用 `_options.callback`。
- **FR-010-ANIM-001.4**: 子类 **MUST** 覆写 `_bindEvent()` 和 `_unbindEvent()` 来实现具体的动画逻辑。
- **FR-010-ANIM-001.5**: `stop()` **MUST** 调用 `_unbindEvent()` 以解除所有事件监听。

### FR-010-ANIM-002: Flying 飞越动画

- **FR-010-ANIM-002.1**: Flying **MUST** 支持一组 Position 对象作为途经点序列。
- **FR-010-ANIM-002.2**: Flying **MUST** 使用 `camera.flyTo()` 依次飞行至每个途经点。
- **FR-010-ANIM-002.3**: Flying **MUST** 支持 `loop` 选项，设置为 `true` 时飞行序列循环播放。
- **FR-010-ANIM-002.4**: Flying **MUST** 支持 `dwellTime` 选项，控制途经点之间的停留时间（秒）。
- **FR-010-ANIM-002.5**: Flying **MUST** 支持 `durations` 数组，为每个途经点指定独立的飞行时长。
- **FR-010-ANIM-002.6**: Flying **MUST** 提供 `pause()` 方法取消当前飞行并清除定时器。
- **FR-010-ANIM-002.7**: Flying **MUST** 提供 `restore()` 方法从暂停处恢复飞行。
- **FR-010-ANIM-002.8**: Flying **SHOULD** 在到达每个途经点时调用 `_options.callback(currentIndex)`。

### FR-010-ANIM-003: AroundPoint 环绕点动画

- **FR-010-ANIM-003.1**: AroundPoint **MUST** 接受一个 `position`（经纬度点）和一个 `options` 对象。
- **FR-010-ANIM-003.2**: AroundPoint **MUST** 在每个时钟 tick 中更新相机 heading，实现围绕该点的水平旋转。
- **FR-010-ANIM-003.3**: AroundPoint **MUST** 使用 `camera.lookAt()` 设置相机位置，并支持 `options.pitch`（俯仰角）和 `options.range`（视距，默认 1000 米）。
- **FR-010-ANIM-003.4**: AroundPoint **MUST** 支持通过 `aroundAmount` setter 动态调整旋转速度（角度增量，默认 0.2 度/tick）。

### FR-010-ANIM-004: AroundView 环绕视图动画

- **FR-010-ANIM-004.1**: AroundView **MUST** 在当前相机位置原地旋转，无需指定目标点。
- **FR-010-ANIM-004.2**: AroundView **MUST** 在每个时钟 tick 中通过 `camera.setView()` 更新 heading。
- **FR-010-ANIM-004.3**: AroundView **MUST** 支持 `options.pitch` 和 `options.roll` 参数覆盖当前相机的俯仰和翻滚角。

### FR-010-ANIM-005: GlobeRotate 地球自转

- **FR-010-ANIM-005.1**: GlobeRotate **MUST** 在 `_bindEvent()` 中将 `viewer.clock.multiplier` 设置为指定的速度值（默认 `12 * 1000`）。
- **FR-010-ANIM-005.2**: GlobeRotate **MUST** 在 `scene.postUpdate` 事件中应用 ICRF 变换矩阵以实现地球自转。
- **FR-010-ANIM-005.3**: GlobeRotate **MUST** 在 `stop()` 中将 clock multiplier 重置为 1。

### FR-010-ANIM-006: CircleScan / RadarScan 扫描效果

- **FR-010-ANIM-006.1**: CircleScan 和 RadarScan **MUST** 作为 PostProcessStage 实现，而非基于事件的动画。
- **FR-010-ANIM-006.2**: 二者 **MUST** 接受 `position`（中心点）、`radius`（扫描半径）、`options.color` 和 `options.speed`。
- **FR-010-ANIM-006.3**: `start()` **MUST** 创建 PostProcessStage 并添加到 `scene.postProcessStages`。
- **FR-010-ANIM-006.4**: `stop()` **MUST** 从 `scene.postProcessStages` 移除并销毁委托对象。
- **FR-010-ANIM-006.5**: CircleScan **MUST** 使用 `CircleScanShader.glsl` 实现圆形光圈扩散效果。
- **FR-010-ANIM-006.6**: RadarScan **MUST** 使用 `RadarScanShader.glsl` 实现旋转扫描线效果，通过 Quaternion 旋转计算 `lineNormalWC`。

### FR-010-ANIM-007: AnimationType 注册表

- **FR-010-ANIM-007.1**: AnimationType **MUST** 是一个静态对象，每个动画子类在模块加载时向其中注册自己的类型字符串。
- **FR-010-ANIM-007.2**: 已注册的类型值 **MUST** 包括：`'around_point'`、`'around_view'`、`'circle_scan'`、`'flying'`、`'globe_rotate'`、`'radar_scan'`。

### FR-010-EFF-001: Effect 容器与效果生命周期

- **FR-010-EFF-001.1**: Effect 容器 **MUST** 在构造时接收 Viewer 实例，并创建所有 8 种后处理效果实例。
- **FR-010-EFF-001.2**: 每种效果 **MUST** 通过 getter 从 Effect 容器访问（如 `effect.bloom`、`effect.night`）。
- **FR-010-EFF-001.3**: 每种效果 **MUST** 维护 `_state` 状态机：`INITIALIZED -> ENABLED / DISABLED`。
- **FR-010-EFF-001.4**: 每种效果 **MUST** 在 `enable` setter 中创建 `_delegate`（PostProcessStage），采用懒加载模式。
- **FR-010-EFF-001.5**: 每种效果 **SHOULD** 支持 `selected` 属性，限制效果仅作用于指定的 Cesium 对象数组。

### FR-010-EFF-002: Bloom 辉光效果

- **FR-010-EFF-002.1**: Bloom **MUST** 使用 `viewer.scene.postProcessStages.bloom`（Cesium 内置 Bloom 阶段）。
- **FR-010-EFF-002.2**: Bloom **MUST** 暴露 `contrast`（默认 128）、`brightness`（默认 -0.3）、`glowOnly`（默认 false）、`delta`（默认 1）、`sigma`（默认 3.8）、`stepSize`（默认 5）六个可调参数。

### FR-010-EFF-003: Brightness 亮度效果

- **FR-010-EFF-003.1**: Brightness **MUST** 使用 `Cesium.PostProcessStageLibrary.createBrightnessStage()` 创建。
- **FR-010-EFF-003.2**: Brightness **MUST** 暴露 `intensity` 参数（默认 1），支持负值。

### FR-010-EFF-004: BlackAndWhite 黑白效果

- **FR-010-EFF-004.1**: BlackAndWhite **MUST** 使用 `Cesium.PostProcessStageLibrary.createBlackAndWhiteStage()` 创建。
- **FR-010-EFF-004.2**: BlackAndWhite **MUST** 暴露 `gradations` 参数（默认 1），控制灰度等级。

### FR-010-EFF-005: DepthOfField 景深效果

- **FR-010-EFF-005.1**: DepthOfField **MUST** 在 `enable` setter 中检查 `Cesium.PostProcessStageLibrary.isDepthOfFieldSupported()`，仅在支持时创建。
- **FR-010-EFF-005.2**: DepthOfField **MUST** 暴露 `focalDistance`（默认 87）、`delta`（默认 1）、`sigma`（默认 3.8）、`stepSize`（默认 2.5）四个参数。

### FR-010-EFF-006: LensFlare 镜头光晕

- **FR-010-EFF-006.1**: LensFlare **MUST** 使用 `Cesium.PostProcessStageLibrary.createLensFlareStage()` 创建。
- **FR-010-EFF-006.2**: LensFlare **MUST** 暴露 `intensity`（默认 6）、`distortion`（默认 61）、`dirtAmount`（默认 0.4）、`haloWidth`（默认 0.4）四个参数。

### FR-010-EFF-007: NightVision 夜视效果

- **FR-010-EFF-007.1**: NightVision **MUST** 使用 `Cesium.PostProcessStageLibrary.createNightVisionStage()` 创建。
- **FR-010-EFF-007.2**: NightVision **MAY** 不暴露额外参数（仅有 `enable` 和 `selected`）。

### FR-010-EFF-008: Silhouette 轮廓线效果

- **FR-010-EFF-008.1**: Silhouette **MUST** 在 `enable` setter 中检查 `Cesium.PostProcessStageLibrary.isSilhouetteSupported()`，仅在支持时创建。
- **FR-010-EFF-008.2**: Silhouette **MUST** 暴露 `color`（默认 GREEN）和 `length`（默认 0.5）参数。

### FR-010-EFF-009: SkyLine 天际线效果

- **FR-010-EFF-009.1**: SkyLine **MUST** 实现为一个 `PostProcessStageComposite`，包含三个子阶段：EdgeDetection、RedStage（SkyLineRedShader）、ColorStage（SkyLineShader）。
- **FR-010-EFF-009.2**: SkyLine **MUST** 暴露 `depthThreshold`（默认 0.00001）和 `color`（默认 RED）参数。

### FR-010-WTH-001: Weather 容器与天气效果生命周期

- **FR-010-WTH-001.1**: Weather 容器 **MUST** 在构造时接收 Viewer 实例，并创建所有 4 种天气效果实例。
- **FR-010-WTH-001.2**: 每种天气效果 **MUST** 通过 getter 从 Weather 容器访问（如 `weather.rain`、`weather.fog`）。

### FR-010-WTH-002: Rain 雨效

- **FR-010-WTH-002.1**: Rain **MUST** 使用自定义 PostProcessStage，fragment shader 为 `RainShader.glsl`。
- **FR-010-WTH-002.2**: Rain **MUST** 暴露 `speed`（默认 10.0）和 `mixNum`（默认 0.5）参数。

### FR-010-WTH-003: Snow 雪效

- **FR-010-WTH-003.1**: Snow **MUST** 使用自定义 PostProcessStage，fragment shader 为 `SnowShader.glsl`。
- **FR-010-WTH-003.2**: Snow **MUST** 暴露 `speed`（默认 10.0）参数。

### FR-010-WTH-004: Fog 雾效

- **FR-010-WTH-004.1**: Fog **MUST** 使用自定义 PostProcessStage，fragment shader 为 `FogShader.glsl`。
- **FR-010-WTH-004.2**: Fog **MUST** 暴露 `fogByDistance` 对象（含 `near`/`nearValue`/`far`/`farValue`，默认 `{10, 0, 2000, 1.0}`）和 `color` 参数。

### FR-010-WTH-005: Cloud 云层效果

- **FR-010-WTH-005.1**: Cloud **MUST** 使用 `Cesium.Primitive` + `EllipsoidGeometry` + `EllipsoidSurfaceAppearance` 实现，而非 PostProcessStage。
- **FR-010-WTH-005.2**: Cloud **MUST** 在 `scene.postUpdate` 事件中更新 `modelMatrix` 以实现旋转动画。
- **FR-010-WTH-005.3**: Cloud **MUST** 暴露 `rotateAmount` 参数控制每帧旋转角度增量。
- **FR-010-WTH-005.4**: Cloud **MUST** 仅在 `SCENE3D` 模式下启用。

---

## 4. 关键实体 (Key Entities)

### 4.1 Animation 类体系

```
Animation (abstract base)
 +-- start() -> 启动动画，绑定事件
 +-- stop()  -> 停止动画，解绑事件
 +-- _bindEvent()   -> [abstract] 由子类覆写
 +-- _unbindEvent() -> [abstract] 由子类覆写
      |
      +-- Flying        -- 路径点飞越动画
      +-- AroundPoint   -- 环绕指定点旋转
      +-- AroundView    -- 原地环绕旋转
      +-- GlobeRotate   -- 地球自转（ICRF）
      +-- CircleScan    -- 圆形扫描（PostProcessStage）
      +-- RadarScan     -- 雷达扫描（PostProcessStage）
```

### 4.2 Effect 类体系

```
Effect (facade container)
 +-- blackAndWhite -> BlackAndWhite  -- 黑白效果
 +-- bloom         -> Bloom          -- 辉光效果
 +-- brightness    -> Brightness     -- 亮度调整
 +-- depthOfField  -> DepthOfField   -- 景深效果
 +-- lensFlare     -> LensFlare      -- 镜头光晕
 +-- night         -> NightVision    -- 夜视效果
 +-- silhouette    -> Silhouette     -- 轮廓线
 +-- skyLine       -> SkyLine        -- 天际线
```

### 4.3 Weather 类体系

```
Weather (facade container)
 +-- rain   -> Rain    -- 雨 (PostProcessStage)
 +-- snow   -> Snow    -- 雪 (PostProcessStage)
 +-- fog    -> Fog     -- 雾 (PostProcessStage)
 +-- cloud  -> Cloud   -- 云 (Cesium.Primitive)
```

### 4.4 支撑实体

| 实体 | 位置 | 用途 |
|------|------|------|
| State (枚举) | `src/modules/state/State.js` | INITIALIZED / ENABLED / DISABLED 状态常量 |
| AnimationType (注册表) | `src/modules/animation/AnimationType.js` | 动画类型的静态注册与查询 |
| Parse | `src/modules/parse/Parse.js` | 从数组/对象解析 Position |
| Transform | `src/modules/transform/` | WGS84 <-> Cartesian3 坐标转换 |

---

## 5. 验收场景 (Acceptance Scenarios)

### AS-010-ANIM-01: Flying 路径飞越

```
Given: 一个包含 3 个途经点的 Position 数组，loop = true
When:  调用 flying.start()
Then:  相机依次飞越每个途经点，到达第三个后从第一个重新开始
And:   每个途经点到达时触发 callback(index)
When:  调用 flying.pause()
Then:  飞行立即停止，清除定时器
When:  调用 flying.restore()
Then:  从当前途经点继续飞行
```

### AS-010-ANIM-02: AroundPoint 环绕旋转

```
Given: 一个经纬度点 (116.39, 39.91)，pitch = -30，range = 5000
When:  调用 aroundPoint.start()
Then:  相机围绕该点以 0.2 度/tick 的速度水平旋转
When:  修改 aroundPoint.aroundAmount = 0.5
Then:  旋转速度增至 0.5 度/tick
When:  调用 aroundPoint.stop()
Then:  相机停止旋转，camera.lookAtTransform 重置为 IDENTITY
```

### AS-010-ANIM-03: GlobeRotate 地球自转

```
Given: 一个已初始化的 Viewer
When:  调用 globeRotate.start()
Then:  地球开始匀速自转
And:   clock.multiplier 设为默认速度 (12000)
When:  调用 globeRotate.stop()
Then:  自转停止，clock.multiplier 重置为 1
```

### AS-010-EFF-01: Bloom 辉光开关与调参

```
Given: 一个已初始化的 Viewer
When:  设置 effect.bloom.enable = true
Then:  场景出现辉光效果
And:   bloom.delegate.enabled === true
When:  设置 effect.bloom.sigma = 5.0
Then:  辉光模糊半径实时增大
When:  设置 effect.bloom.enable = false
Then:  辉光效果消失
And:   bloom.delegate.enabled === false
```

### AS-010-EFF-02: SkyLine 天际线复合效果

```
Given: 一个已初始化的 Viewer，场景中有建筑模型
When:  设置 effect.skyLine.enable = true
Then:  建筑和地形的边缘出现红色轮廓线
And:   scene.postProcessStages 中包含一个 PostProcessStageComposite
When:  设置 effect.skyLine.color = Color.BLUE
Then:  轮廓线变为蓝色
```

### AS-010-WTH-01: Rain 雨效

```
Given: 一个已初始化的 Viewer
When:  设置 weather.rain.enable = true
Then:  场景中出现雨滴效果
And:   scene.postProcessStages 中包含对应的 PostProcessStage
When:  设置 weather.rain.speed = 20.0
Then:  雨速增加
When:  设置 weather.rain.enable = false
Then:  雨效消失
```

### AS-010-WTH-02: Cloud 云层旋转

```
Given: 一个已初始化的 Viewer，场景模式为 SCENE3D
When:  设置 weather.cloud.enable = true
Then:  地球表面覆盖一层云纹理
And:   scene.primitives 中包含对应的 Primitive
When:  设置 weather.cloud.rotateAmount = 0.5
Then:  云层以每帧 0.5 度的速度旋转
When:  设置 weather.cloud.enable = false
Then:  云层隐藏 (delegate.show = false)
```
