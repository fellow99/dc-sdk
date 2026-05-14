# 010-animation-effect — 实现计划 (plan.md)

> 模块编号: 010-animation-effect
> 项目: DC-SDK v5.0.0
> 状态: Implemented (As-Built)
> 生成日期: 2026-05-14
> 对应 spec: [spec.md](./spec.md)

---

## 1. 技术上下文 (Technical Context)

### 1.1 运行时环境

| 属性 | 值 |
|------|-----|
| 运行平台 | 浏览器（Chrome / Firefox / Safari / Edge，WebGL 1.0/2.0） |
| 模块格式 | ES Module（`"type": "module"` in package.json） |
| 构建工具 | Gulp + esbuild（custom build pipeline，含 GLSL 插件） |
| ES 标准 | ES2020+（通过 @babel/preset-env 转译） |
| 包名 | `@dvgis/dc-sdk` |

### 1.2 外部依赖

| 依赖 | 版本 | 用途 | 引入方式 |
|------|------|------|----------|
| cesium | ^1.137.0 | 3D 地球渲染引擎（Camera/Scene/PostProcessStage/Primitive/Clock/ICRF） | 外部依赖，esbuild 配置 `external: ['cesium']` |
| esbuild-plugin-glsl | ^1.2.1 | 内联 GLSL 着色器文件（`*.glsl` → JS string） | 构建时插件 |

### 1.3 内部依赖

| 模块 | 用途 |
|------|------|
| 001-core-viewer (Viewer) | 提供 `viewer.scene`、`viewer.camera`、`viewer.clock` 等运行时宿主 |
| 001-core-viewer (Parse) | `Parse.parsePosition()` / `Parse.parsePositions()` 解析坐标 |
| 001-core-viewer (Transform) | `Transform.transformWGS84ToCartesian()` 坐标系转换 |
| 009-material-system | `CircleScanShader.glsl` / `RadarScanShader.glsl`（动画模块复用） |
| 014-utils-infra (Util) | `Util.uuid()` 生成唯一 ID |
| State 常量 | `State.INITIALIZED` / `State.ENABLED` / `State.DISABLED` |

### 1.4 总体架构关系

```
Viewer (001-core-viewer)
  +-- scene
  |     +-- postProcessStages     <-- Effect / Weather (Rain/Snow/Fog) 注册 PostProcessStage
  |     +-- primitives             <-- Cloud 注册 Cesium.Primitive
  |     +-- postUpdate             <-- GlobeRotate / Cloud 注册事件监听
  +-- camera                       <-- Flying / AroundPoint / AroundView 操作
  |     +-- flyTo()               <-- Flying
  |     +-- lookAt()              <-- AroundPoint
  |     +-- setView()             <-- AroundView
  |     +-- lookAtTransform()     <-- AroundPoint / GlobeRotate
  +-- clock
        +-- shouldAnimate         <-- Animation.start()
        +-- multiplier            <-- GlobeRotate
        +-- onTick                 <-- AroundPoint / AroundView
```

---

## 2. 合规性检查 (Constitution Compliance)

根据 `constitution.md` 的 10 条原则逐条校验本模块的合规性：

### Principle 1: Delegation Over Inheritance

**✅ 完全合规**

本模块通过 `_delegate` 属性持有 Cesium 原生对象：

| 类 | `_delegate` 类型 |
|----|-----------------|
| CircleScan | `Cesium.PostProcessStage` |
| RadarScan | `Cesium.PostProcessStage` |
| Bloom | `Cesium.PostProcessStage` (built-in bloom) |
| BlackAndWhite | `Cesium.PostProcessStage` (from Library) |
| Brightness | `Cesium.PostProcessStage` (from Library) |
| DepthOfField | `Cesium.PostProcessStage` (from Library) |
| LensFlare | `Cesium.PostProcessStage` (from Library) |
| NightVision | `Cesium.PostProcessStage` (from Library) |
| Silhouette | `Cesium.PostProcessStage` (from Library) |
| SkyLine | `Cesium.PostProcessStageComposite` |
| Fog/Rain/Snow | `Cesium.PostProcessStage` (custom shader) |
| Cloud | `Cesium.Primitive` |

Animation 子类则通过事件操作 delegator 而非持有 `_delegate` 对象，符合委派精神。

### Principle 2: Centralized Module Exports

**✅ 完全合规**

```
src/modules/animation/index.js  -> exports Animation, AnimationType, and 6 type classes
src/modules/index.js            -> export * from './animation' + Effect + Weather
```

### Principle 3: Factory Pattern for UI Components

**✅ 不适用**

本模块不涉及 UI 组件，因此不适用 Factory 模式。

### Principle 4: Global Parameter System

**✅ 不适用**

本模块不依赖 `setParam`/`getParam` 全局参数系统。

### Principle 5: External Library Registration

**✅ 不适用**

本模块不注册外部库。

### Principle 6: ES Module Architecture

**✅ 完全合规**

所有源文件均使用 ES Module `import`/`export` 语法，无 CommonJS 引用。

### Principle 7: Build-time Configuration Injection

**✅ 相关**

`esbuild-plugin-glsl` 在构建时将 `*.glsl` 着色器文件内联为 JavaScript 字符串，使动画和天气模块能够在运行时加载 shader。

### Principle 8: Cesium as External Peer

**✅ 完全合规**

Cesium 不在本模块的代码中直接实例化或打包——所有 `new Cesium.PostProcessStage(...)` 等操作通过 `../../../libs` 间接引用 cesium，构建配置中 cesium 标记为外部依赖。

### Principle 9: State Machine Consistency

**✅ 完全合规**

Effect 模块所有类型遵循统一状态机：

```
INITIALIZED  ->  enable=true  ->  ENABLED
             ->  enable=false ->  DISABLED
```

State 枚举值取自 `src/modules/state/State.js`。

### Principle 10: Position as Universal Coordinate Entity

**✅ 部分合规**

`Parse.parsePosition()` 用于 AroundPoint 和 CircleScan/RadarScan 的坐标输入。Flying 使用 `Parse.parsePositions()` 解析途经点序列。Position 实体是本模块与外部数据交换的标准接口。

---

## 3. 数据模型 (Data Model)

### 3.1 Animation 基类

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_viewer` | Viewer | (constructor) | 宿主 Viewer 引用 |
| `_options` | Object | `{}` | 配置项（duration, callback, context 等） |

| 方法 | 返回值 | 描述 |
|------|--------|------|
| `start()` | Animation | 启动动画（设置 shouldAnimate，绑定事件，可选的 duration 定时器） |
| `stop()` | Animation | 停止动画（解绑事件） |
| `_bindEvent()` | void | [抽象] 由子类覆写 |
| `_unbindEvent()` | void | [抽象] 由子类覆写 |

### 3.2 Flying 特有属性

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_positions` | Position[] | `[]` | 途经点序列 |
| `_durations` | number[] | `[3]` | 各途经点飞行时长（秒） |
| `_currentIndex` | number | `0` | 当前途经点索引 |
| `_timer` | number\|undefined | undefined | setTimeout handle |

### 3.3 AroundPoint 特有属性

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_position` | Position | (constructor) | 环绕目标点 |
| `_heading` | number | viewer.camera.heading | 当前朝向角 |
| `_aroundAmount` | number | `0.2` | 每 tick heading 增量（度） |

### 3.4 GlobeRotate 特有属性

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_options.speed` | number | `12000` | clock.multiplier 倍率 |

### 3.5 CircleScan / RadarScan 特有属性

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `_position` | Position | (constructor) | 扫描中心点 |
| `_radius` | number | `100` | 扫描半径 |
| `_color` | Cesium.Color | RED/BLUE | 扫描颜色 |
| `_speed` | number | `2` / `3` | 扫描速度 |
| `_delegate` | Cesium.PostProcessStage | undefined | 后处理阶段对象 |

### 3.6 Effect/Weather 通用属性模式

所有 Effect/Weather 类型共享以下属性模式：

| 属性 | 类型 | 描述 |
|------|------|------|
| `_viewer` | Viewer | 宿主 Viewer 引用 |
| `_delegate` | Cesium.PostProcessStage \| Cesium.PostProcessStageComposite \| Cesium.Primitive | Cesium 原生委托对象 |
| `_enable` | boolean | 是否启用 |
| `_state` | string (State) | 状态：INITIALIZED / ENABLED / DISABLED |
| `_selected` | Cesium.Entity[] | 效果作用范围（空数组 = 全局） |

### 3.7 Weather 自定义 shader 映射

| 类 | Shader 文件 | 自定义 Uniforms |
|----|------------|-----------------|
| Rain | `src/modules/material/shader/weather/RainShader.glsl` | speed, mixNum |
| Snow | `src/modules/material/shader/weather/SnowShader.glsl` | speed |
| Fog | `src/modules/material/shader/weather/FogShader.glsl` | fogByDistance (Cartesian4), fogColor |
| Cloud | （使用 Image 材质） | 无 uniforms |

---

## 4. 接口契约 (Interface Contracts)

### 4.1 Animation 模块导出 API

```javascript
import {
  Animation,
  AnimationType,
  AroundView,
  AroundPoint,
  CircleScan,
  Flying,
  GlobeRotate,
  RadarScan
} from '@dvgis/dc-sdk'
```

| 导出名 | 类型 | 构造函数签名 |
|--------|------|-------------|
| Animation | class (abstract) | `new Animation(viewer)` |
| Flying | class | `new Flying(viewer, options?)` |
| AroundPoint | class | `new AroundPoint(viewer, position, options?)` |
| AroundView | class | `new AroundView(viewer, options?)` |
| GlobeRotate | class | `new GlobeRotate(viewer, options?)` |
| CircleScan | class | `new CircleScan(viewer, position, radius, options?)` |
| RadarScan | class | `new RadarScan(viewer, position, radius, options?)` |
| AnimationType | object (registry) | 静态对象，值为 `'around_point'` 等 |

#### Flying Options

| 选项 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `dwellTime` | number | `1` | 途经点停留时间（秒） |
| `loop` | boolean | `false` | 是否循环 |
| `callback` | function | `undefined` | 到达途经点回调 `(index) => void` |

#### AroundPoint Options

| 选项 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `pitch` | number | `0` | 俯仰角（度） |
| `range` | number | `1000` | 视距（米） |

#### GlobeRotate Options

| 选项 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `speed` | number | `12000` | clock.multiplier 倍率 |

### 4.2 Effect 模块导出 API

```javascript
import { Effect } from '@dvgis/dc-sdk'

const effect = new Effect(viewer)
```

| Getter | 返回类型 | 描述 |
|--------|----------|------|
| `effect.blackAndWhite` | BlackAndWhite | 黑白效果 |
| `effect.bloom` | Bloom | 辉光效果 |
| `effect.brightness` | Brightness | 亮度调整 |
| `effect.depthOfField` | DepthOfField | 景深效果 |
| `effect.lensFlare` | LensFlare | 镜头光晕 |
| `effect.night` | NightVision | 夜视效果 |
| `effect.silhouette` | Silhouette | 轮廓线 |
| `effect.skyLine` | SkyLine | 天际线 |

#### 通用 Effect 属性接口

| 属性 | 类型 | 读写 | 描述 |
|------|------|------|------|
| `enable` | boolean | r/w | 开关效果（lazy init delegate） |
| `selected` | Cesium.Entity[] | r/w | 限制作用范围 |

#### 各 Effect 专有属性

| Effect 类 | 属性 | 类型 | 默认值 |
|-----------|------|------|--------|
| Bloom | `contrast` | number | 128 |
| Bloom | `brightness` | number | -0.3 |
| Bloom | `glowOnly` | boolean | false |
| Bloom | `delta` | number | 1 |
| Bloom | `sigma` | number | 3.8 |
| Bloom | `stepSize` | number | 5 |
| Brightness | `intensity` | number | 1 |
| BlackAndWhite | `gradations` | number | 1 |
| DepthOfField | `focalDistance` | number | 87 |
| DepthOfField | `delta` | number | 1 |
| DepthOfField | `sigma` | number | 3.8 |
| DepthOfField | `stepSize` | number | 2.5 |
| LensFlare | `intensity` | number | 6 |
| LensFlare | `distortion` | number | 61 |
| LensFlare | `dirtAmount` | number | 0.4 |
| LensFlare | `haloWidth` | number | 0.4 |
| Silhouette | `color` | Cesium.Color | GREEN |
| Silhouette | `length` | number | 0.5 |
| SkyLine | `depthThreshold` | number | 0.00001 |
| SkyLine | `color` | Cesium.Color | RED |

### 4.3 Weather 模块导出 API

```javascript
import { Weather } from '@dvgis/dc-sdk'

const weather = new Weather(viewer)
```

| Getter | 返回类型 | 描述 |
|--------|----------|------|
| `weather.rain` | Rain | 雨效 |
| `weather.snow` | Snow | 雪效 |
| `weather.fog` | Fog | 雾效 |
| `weather.cloud` | Cloud | 云层 |

#### Weather 专有属性

| Weather 类 | 属性 | 类型 | 默认值 |
|------------|------|------|--------|
| Rain | `speed` | number | 10.0 |
| Rain | `mixNum` | number | 0.5 |
| Snow | `speed` | number | 10.0 |
| Fog | `fogByDistance` | Object | `{near:10, nearValue:0, far:2000, farValue:1.0}` |
| Fog | `color` | Cesium.Color | `Color(0,0,0,1)` |
| Cloud | `rotateAmount` | number | 0 |

---

## 5. 实现策略 (Implementation Strategy)

### 5.1 Animation 动画循环机制

Animation 基类定义了统一的启动/停止协定，但各子类采用不同的底层机制：

**事件驱动型动画**（Flying、AroundPoint、AroundView、GlobeRotate）：

```
start()
  +-> viewer.clock.shouldAnimate = true
  +-> (optional) 设置 duration 定时器
  +-> _bindEvent()
        |
        +-- Flying:      调用 _cameraFly()（直接触发首次飞行，后续通过 camera.flyTo 的 complete 回调串联）
        +-- AroundPoint: viewer.clock.onTick.addEventListener(_onAround)  // 每 tick 更新 heading
        +-- AroundView:  viewer.clock.onTick.addEventListener(_onAround)  // 每 tick 更新 heading
        +-- GlobeRotate: viewer.scene.postUpdate.addEventListener(_icrf)  // 每帧应用 ICRF 矩阵
```

**PostProcessStage 型动画**（CircleScan、RadarScan）：

```
start()
  +-> _mountContent()   -> new Cesium.PostProcessStage({ fragmentShader, uniforms })
  +-> scene.postProcessStages.add(delegate)

stop()
  +-> scene.postProcessStages.remove(delegate)
  +-> delegate = undefined
```

这类动画不依赖 clock tick，而是通过 GLSL shader 内部的 uniform 函数（每次渲染时执行）实现动态效果。

### 5.2 后处理效果管线 (Post-Processing Pipeline)

所有 Effect 类和 Fog/Rain/Snow Weather 类共享同一架构：

```
               +-- PostProcessStageLibrary 工厂方法
               |     (BlackAndWhite, Brightness, DepthOfField, LensFlare, NightVision, Silhouette)
               |
Viewer.scene --+-- scene.postProcessStages.bloom (built-in Bloom)
               |
               +-- new Cesium.PostProcessStage({ fragmentShader, uniforms })
                     (SkyLine 子阶段, Fog, Rain, Snow)
                     |
                     +-- new Cesium.PostProcessStageComposite (SkyLine)
```

**懒加载模式**：
- `enable` setter 首次调用时创建 delegate（`_createPostProcessStage()`）
- 后续开关仅设置 `delegate.enabled`，不重建
- 参数 setter 实时更新 `delegate.uniforms`

**SkyLine 复合管线**：

```
EdgeDetection (Cesium built-in)
     |
     v
RedStage (SkyLineRedShader.glsl)  -- 红色轮廓检测
     |
     v
ColorStage (SkyLineShader.glsl)   -- 最终上色
     |
PostProcessStageComposite { stages: [edgeDetection, redStage, stage] }
```

### 5.3 Cloud 粒子/图元系统

Cloud 是唯一不使用 PostProcessStage 的天气效果：

```
_createPrimitive()
  +-> new Cesium.Primitive({
        geometryInstances: new Cesium.GeometryInstance({
          geometry: new Cesium.EllipsoidGeometry({ radii: globe.ellipsoid.radii })
        }),
        appearance: new Cesium.EllipsoidSurfaceAppearance({
          material: new Cesium.Material({
            fabric: { type: 'Image', uniforms: { image: cloud.jpg } }
          }),
          translucent: true,
          aboveGround: true
        })
      })

启动时：scene.primitives.add(delegate)
旋转时：delegate.modelMatrix = headingPitchRollToFixedFrame(...)  // scene.postUpdate 中更新
关闭时：delegate.show = false
```

### 5.4 状态管理

- **Animation 模块**：无显式状态管理，通过 `_bindEvent()` / `_unbindEvent()` 隐式维护运行状态
- **Effect 模块**：每个效果实例维护 `_state`，通过 `State.INITIALIZED / ENABLED / DISABLED` 显式管理
- **Weather 模块**：状态通过 `_enable` 布尔值和 `_delegate.enabled` / `_delegate.show` 隐式管理（Cloud 例外）

### 5.5 关键边界情况

1. **重复 start() 调用**：Animation.start() 在每次调用中先 `_unbindEvent()` 再 `_bindEvent()`，安全重置
2. **Duration 定时器冲突**：Animation 基类使用 `setTimeout` 实现 duration 自动停止，没有检查是否已有定时器——多次 start() 可能导致多个定时器
3. **CircleScan/RadarScan 重复 start()**：`_mountContent()` 前检查 `!this._delegate`，防止多次创建
4. **Scene mode 限制**：GlobeRotate 的 `_icrf()` 中检查 `scene.mode !== SCENE3D` 时提前返回；Cloud 在 `enable` setter 中检查 SCENE3D
5. **PostProcessStage 兼容性**：DepthOfField 和 Silhouette 检查 `isDepthOfFieldSupported()` / `isSilhouetteSupported()`，在不支持的 GPU 上静默失败
6. **Cloud heading 溢出**：每帧累加 `_heading` 超过 ±360 时归零

---

## 6. 源文件清单 (File Inventory)

### 6.1 Animation 模块

| 文件 | 类型 | 用途 | FR 交叉引用 |
|------|------|------|-------------|
| `src/modules/animation/Animation.js` | 基类 | Animation 抽象基类（start/stop/_bindEvent/_unbindEvent） | FR-010-ANIM-001 |
| `src/modules/animation/AnimationType.js` | 注册表 | 动画类型静态注册对象 | FR-010-ANIM-007 |
| `src/modules/animation/index.js` | 入口 | 模块统一导出 | 原则 2 |
| `src/modules/animation/type/Flying.js` | 子类 | 路径点飞越动画 | FR-010-ANIM-002 |
| `src/modules/animation/type/AroundPoint.js` | 子类 | 环绕指定点旋转 | FR-010-ANIM-003 |
| `src/modules/animation/type/AroundView.js` | 子类 | 原地环绕旋转 | FR-010-ANIM-004 |
| `src/modules/animation/type/GlobeRotate.js` | 子类 | 地球自转（ICRF） | FR-010-ANIM-005 |
| `src/modules/animation/type/CircleScan.js` | 子类 | 圆形扫描 PostProcessStage | FR-010-ANIM-006 |
| `src/modules/animation/type/RadarScan.js` | 子类 | 雷达扫描 PostProcessStage | FR-010-ANIM-006 |

### 6.2 Effect 模块

| 文件 | 类型 | 用途 | FR 交叉引用 |
|------|------|------|-------------|
| `src/modules/effect/Effect.js` | 容器 | Effect 门面容器，创建 8 种效果实例 | FR-010-EFF-001 |
| `src/modules/effect/type/Bloom.js` | 效果 | 辉光效果（scene.postProcessStages.bloom） | FR-010-EFF-002 |
| `src/modules/effect/type/Brightness.js` | 效果 | 亮度调整 | FR-010-EFF-003 |
| `src/modules/effect/type/BlackAndWhite.js` | 效果 | 黑白效果 | FR-010-EFF-004 |
| `src/modules/effect/type/DepthOfField.js` | 效果 | 景深效果 | FR-010-EFF-005 |
| `src/modules/effect/type/LensFlare.js` | 效果 | 镜头光晕 | FR-010-EFF-006 |
| `src/modules/effect/type/NightVision.js` | 效果 | 夜视效果 | FR-010-EFF-007 |
| `src/modules/effect/type/Silhouette.js` | 效果 | 轮廓线效果 | FR-010-EFF-008 |
| `src/modules/effect/type/SkyLine.js` | 效果 | 天际线（PostProcessStageComposite） | FR-010-EFF-009 |

### 6.3 Weather 模块

| 文件 | 类型 | 用途 | FR 交叉引用 |
|------|------|------|-------------|
| `src/modules/weather/Weather.js` | 容器 | Weather 门面容器，创建 4 种天气实例 | FR-010-WTH-001 |
| `src/modules/weather/type/Rain.js` | 天气 | 雨效 | FR-010-WTH-002 |
| `src/modules/weather/type/Snow.js` | 天气 | 雪效 | FR-010-WTH-003 |
| `src/modules/weather/type/Fog.js` | 天气 | 雾效 | FR-010-WTH-004 |
| `src/modules/weather/type/Cloud.js` | 天气 | 云层（Cesium Primitive） | FR-010-WTH-005 |

### 6.4 跨模块引用资源

| 文件 | 所属模块 | 用途 |
|------|----------|------|
| `src/modules/material/shader/circle/CircleScanShader.glsl` | 009-material-system | CircleScan 的 fragment shader |
| `src/modules/material/shader/radar/RadarScanShader.glsl` | 009-material-system | RadarScan 的 fragment shader |
| `src/modules/material/shader/weather/FogShader.glsl` | 009-material-system | Fog 的 fragment shader |
| `src/modules/material/shader/weather/RainShader.glsl` | 009-material-system | Rain 的 fragment shader |
| `src/modules/material/shader/weather/SnowShader.glsl` | 009-material-system | Snow 的 fragment shader |
| `src/modules/material/shader/skyline/SkyLineShader.glsl` | 009-material-system | SkyLine 合成 shader |
| `src/modules/material/shader/skyline/SkyLineRedShader.glsl` | 009-material-system | SkyLine 红色检测 shader |
| `src/modules/state/State.js` | 001-core-viewer | 状态常量枚举 |
| `src/modules/parse/Parse.js` | 001-core-viewer | 坐标解析工具 |
| `src/modules/transform/` | 001-core-viewer | 坐标系转换工具 |
| `src/modules/utils/` | 014-utils-infra | Util.uuid() 生成唯一 ID |
| `src/modules/images/cloud.jpg` | 014-utils-infra | Cloud 纹理图片 |

### 6.5 模块导出追踪

```
src/modules/animation/index.js
  +-- exports: Animation, AnimationType (default exports)
  +-- exports: AroundView, AroundPoint, CircleScan, Flying, GlobeRotate, RadarScan (named exports)

src/modules/index.js
  +-- export * from './animation'        -- 转发所有动画导出
  +-- export { default as Effect } from './effect/Effect'
  +-- export { default as Weather } from './weather/Weather'
```

---

## 7. 已知差距与注意事项

1. **AnimationType 无人消费**：`AnimationType` 注册表目前仅被子类写入，框架中未见读取该注册表的代码。可能是为未来工厂模式预留的扩展点。

2. **Timer 安全**：Animation 基类的 `start()` 方法没有清除已有的 duration 定时器，多次调用可能导致多个定时器并发。生产环境建议在 `start()` 入口处增加 `clearTimeout`。

3. **overall-api.md 与实际差异**：`overall-api.md` 中记载的 `Circling`、`Track`、`Contrast`、`Hue`、`Saturation` 导出名在当前代码库中不存在。实际导出名为 `AroundPoint` / `AroundView`（对应 circling 概念），`Track` 属于模块 012，Contrast 是 Bloom 的属性而非独立效果。
