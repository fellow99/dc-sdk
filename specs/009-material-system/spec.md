# 009 — Material System Module Specification (spec.md)

> Module: 009-material-system
> Project: DC-SDK v5.0.0
> Status: Implemented
> Generated: 2026-05-14
> Template: spec.md v1.0

---

## 1. Module Overview

### 1.1 Purpose

Material System 模块是 DC-SDK 的**自定义着色器材质系统**。它通过封装 Cesium `Material` API 和 GLSL shader 注册机制，为 Overlay（矢量、Primitive）提供丰富的视觉效果材质——包括脉冲波、扫描线、拖尾轨迹、雷达扫描、水体仿真和程序化纹理等 40+ 种材质。开发者无需编写 GLSL 即可通过统一的 Property 接口控制材质外观。

### 1.2 Problems Solved

- **Cesium 原生材质局限性**：Cesium 内置材质种类有限（仅 Color、Image、PolylineGlow 等 10 余种），无法满足军事态势、智慧城市、气象可视化等领域的复杂视觉效果需求。
- **GLSL 编写门槛**：WebGL 着色器编程需要图形学专业知识；MaterialProperty 类封装了 GLSL source、uniform 定义和缓存注册，开发者只需配置 JavaScript 属性。
- **时间驱动动画的标准化**：材质动画依赖 `czm_frameNumber` 统一时钟，所有 Trail、Wave、Sweep 材质共享一致的 `speed` 参数范式。
- **材质与几何体的解耦**：MaterialProperty 实现 Cesium 的 `Property` 接口，可与 Entity、Primitive 的任何 material 属性绑定，将材质与几何体渲染分离。

### 1.3 Scope

本模块涵盖以下功能领域：

| 领域 | 范围 |
|------|------|
| 圆形平面材质 | 模糊、漫反射、渐隐、脉冲、环状、旋转、扫描、螺旋、渐变波、涟漪波 |
| 椭球体材质 | 电流脉冲、拖尾轨迹 |
| 圆柱体材质 | 渐隐、粒子效果 |
| 折线材质 | 闪烁、流动、图像拖尾、发光、发光拖尾、基本拖尾、围栏、多箭头、虚线箭头、方向线、自定义端点 |
| 雷达效果材质 | 射线、扫描、波状、外圈环状 |
| 墙体材质 | 漫反射、图像拖尾、线段拖尾、基础拖尾 |
| 程序化纹理材质 | 沥青、斑点、砖墙、水泥、侵蚀、刻面、菲涅尔、草地、反射、折射、扎染、木纹 |
| 水体仿真材质 | 水面波纹（baseWaterColor / blendColor / normalMap / specularMap） |
| 内置 GLSL 函数 | czm_cellular（Worley 噪声）、czm_snoise（Simplex 噪声） |
| 后处理着色器 | ScanShader（圆扫描）、RadarScanShader（雷达扫描）、SkyLineShader、FogShader、RainShader、SnowShader |

### 1.4 Exclusions

以下功能不在本模块范围内，由其他模块处理：

| 排除功能 | 所属模块 |
|----------|----------|
| 材质渲染的几何体载体（Circle、Ellipsoid、Polyline、Wall 等 Overlay） | overlay-vector, overlay-primitive, overlay-dynamic |
| 场景级后处理特效（Bloom、LensFlare 等） | animation-effect |
| 材质实例化与生命周期管理（Cesium Material Cache） | Cesium 引擎内置 |

---

## 2. User Stories

### US-009-001: 使用圆形涟漪波材质
As a developer, I can 为圆形 Overlay 设置 CircleWaveMaterialProperty，MUST 产生向外扩散的涟漪波效果，SHOULD 支持配置波的数量（count）和渐变梯度（gradient）。

### US-009-002: 使用圆形脉冲材质
As a developer, I can 为圆形 Overlay 设置 CirclePulseMaterialProperty，MUST 产生由中心向外周期性放缩的脉冲动画。

### US-009-003: 使用圆形扫描材质
As a developer, I can 为圆形 Overlay 设置 CircleScanMaterialProperty，MUST 产生旋转扫描线效果，类似雷达扫描。

### US-009-004: 使用圆形模糊材质
As a developer, I can 为圆形 Overlay 设置 CircleBlurMaterialProperty，MUST 产生边缘模糊的圆形光晕效果。

### US-009-005: 使用圆形漫反射材质
As a developer, I can 为圆形 Overlay 设置 CircleDiffuseMaterialProperty，MUST 产生漫反射渐变填充效果。

### US-009-006: 使用圆形渐隐材质
As a developer, I can 为圆形 Overlay 设置 CircleFadeMaterialProperty，MUST 产生由外向内或由内向外的渐隐动画。

### US-009-007: 使用圆形螺旋材质
As a developer, I can 为圆形 Overlay 设置 CircleSpiralMaterialProperty，MUST 产生螺旋旋转动画效果。

### US-009-008: 使用圆形渐变纹理材质
As a developer, I can 为圆形 Overlay 设置 CircleVaryMaterialProperty，MUST 产生色彩渐变的动态纹理效果。

### US-009-009: 使用椭球电流材质
As a developer, I can 为椭球体 Overlay 设置 EllipsoidElectricMaterialProperty，MUST 产生电流脉冲光效。

### US-009-010: 使用椭球拖尾材质
As a developer, I can 为椭球体 Overlay 设置 EllipsoidTrailMaterialProperty，MUST 产生沿椭球表面的拖尾动画效果。

### US-009-011: 使用圆柱渐隐材质
As a developer, I can 为圆柱体 Overlay 设置 CylinderFade 材质，MUST 产生自上而下的渐隐效果。

### US-009-012: 使用圆柱粒子材质
As a developer, I can 为圆柱体 Overlay 设置 CylinderParticles 材质，MUST 产生粒子飘散效果，SHOULD 支持自定义粒子纹理。

### US-009-013: 使用折线拖尾材质
As a developer, I can 为 Polyline Overlay 设置 PolylineTrailMaterialProperty，MUST 产生沿折线方向流动的拖尾动画，SHOULD 控制速度。

### US-009-014: 使用折线流动材质
As a developer, I can 为 Polyline Overlay 设置 PolylineFlowMaterialProperty，MUST 产生流体流动效果（如管道流），SHOULD 控制 percent 和 gradient。

### US-009-015: 使用折线闪烁材质
As a developer, I can 为 Polyline Overlay 设置 PolylineFlickerMaterialProperty，MUST 产生闪烁效果。

### US-009-016: 使用折线图像拖尾材质
As a developer, I can 为 Polyline Overlay 设置 PolylineImageTrailMaterialProperty，MUST 沿折线方向运动的自定义纹理拖尾，SHOULD 支持 repeat 控制。

### US-009-017: 使用折线发光材质
As a developer, I can 为 Polyline Overlay 设置 PolylineLightingMaterialProperty，MUST 产生发光纹理效果。

### US-009-018: 使用折线发光拖尾材质
As a developer, I can 为 Polyline Overlay 设置 PolylineLightingTrailMaterialProperty，MUST 产生发光纹理的拖尾动画。

### US-009-019: 使用折线围栏材质
As a developer, I can 为 Polyline Overlay 设置 PolylineFenceMaterialProperty，MUST 产生围栏/篱笆效果，SHOULD 控制 outlineColor、outlineWidth、maskLength。

### US-009-020: 使用折线多箭头材质
As a developer, I can 为 Polyline Overlay 设置 PolylineMultiArrowMaterialProperty，MUST 沿折线显示多个方向箭头，SHOULD 控制 repeatFactor 和 antiClockWise。

### US-009-021: 使用折线虚线箭头材质
As a developer, I can 为 Polyline Overlay 设置 PolylineDashArrowMaterialProperty，MUST 显示虚线箭头，SHOULD 控制 dashLength 和 dashPattern。

### US-009-022: 使用折线方向线材质
As a developer, I can 为 Polyline Overlay 设置 PolylineDirectionMaterialProperty，MUST 显示方向指示线，SHOULD 控制 outlineWidth 和 outlineColor。

### US-009-023: 使用折线自定义端点材质
As a developer, I can 为 Polyline Overlay 设置 PolylineCustomEndpointMaterialProperty，MUST 支持起点/终点样式（普通、箭头、圆、竖线），SHOULD 控制 lineWidth 和 outlineShow。

### US-009-024: 使用折线发射材质
As a developer, I can 为 Polyline Overlay 设置 PolylineEmissionMaterialProperty，MUST 产生自发光颜色效果。

### US-009-025: 使用雷达射线材质
As a developer, I can 为圆形 Overlay 设置 RadarLineMaterialProperty，MUST 产生雷达射线扫描效果。

### US-009-026: 使用雷达扫描材质
As a developer, I can 为圆形 Overlay 设置 RadarSweepMaterialProperty，MUST 产生扇形雷达扫描效果。

### US-009-027: 使用雷达波材质
As a developer, I can 为圆形 Overlay 设置 RadarWaveMaterialProperty，MUST 产生雷达波纹扩散效果。

### US-009-028: 使用雷达外圈材质
As a developer, I can 为圆形 Overlay 设置 RadarOuterMaterialProperty，MUST 产生雷达外圈环状指示效果，SHOULD 控制 repeat（圈数）和 thickness（厚度）。

### US-009-029: 使用墙体拖尾材质
As a developer, I can 为 Wall Overlay 设置 WallTrailMaterialProperty，MUST 产生沿墙体方向运动的纹理拖尾。

### US-009-030: 使用墙体图像拖尾材质
As a developer, I can 为 Wall Overlay 设置 WallImageTrailMaterialProperty，MUST 产生自定义图像的墙面拖尾，SHOULD 控制 repeat。

### US-009-031: 使用墙体线段拖尾材质
As a developer, I can 为 Wall Overlay 设置 WallLineTrailMaterialProperty，MUST 产生线段纹理的墙面拖尾，SHOULD 控制 repeat。

### US-009-032: 使用墙体漫反射材质
As a developer, I can 为 Wall Overlay 设置 WallDiffuse 材质，MUST 产生墙体漫反射填充效果。

### US-009-033: 使用程序化纹理材质
As a developer, I can 为任意 Overlay 设置 Asphalt、Blob、Brick、Cement、Erosion、Facet、Fresnel、Grass、Reflection、Refraction、TieDye、Wood 材质，MUST 产生对应的程序化外观纹理。

### US-009-034: 使用水体仿真材质
As a developer, I can 为平面或矩形 Overlay 设置 WaterMaterialProperty，MUST 产生逼真的水面仿真效果，SHOULD 控制 baseWaterColor、blendColor、normalMap、specularMap、frequency、animationSpeed、amplitude、specularIntensity。

### US-009-035: 控制材质公共属性
As a developer, I can 通过所有 MaterialProperty 的公共属性 `color` 和 `speed` 控制材质的颜色（Cesium.Color）和动画速度，MUST `color` 默认值为 `Cesium.Color.fromBytes(0, 255, 255, 255)`（青色），MUST `speed` 默认值为 `1`。

### US-009-036: 材质属性响应式变化
As a developer, I can 在运行时修改 MaterialProperty 的任意属性，MUST 触发 `definitionChanged` 事件并实时反映在场景渲染中。

---

## 3. Functional Requirements (FR)

### 3.1 材质类型注册

**FR-009-001** — 材质类型常量定义
Each material type MUST 在 `Cesium.Material` 上定义一个唯一的字符串常量作为标识符（例如 `Cesium.Material.CircleWaveType = 'CircleWave'`），SHOULD 遵循 `<GeometryCategory><Effect>Type` 命名约定。

**FR-009-002** — GLSL Shader 注册
Each material MUST 通过 `Cesium.Material._materialCache.addMaterial(type, { fabric: { type, uniforms, source }, translucent })` 注册其 GLSL shader source 和默认 uniform 值。

**FR-009-003** — 透明度判定函数
Each material MUST 提供一个 `translucent` 回调函数，该函数接收 material 对象并返回 `boolean`（是否半透明）。对于始终使用透明度的材质（如所有 Circle、Polyline、Wall、Radar 材质），MUST return `true`。对于程序化纹理材质，MAY 根据具体的颜色 uniform 的 alpha 通道值判定。

### 3.2 MaterialProperty 接口契约

**FR-009-004** — Property 接口实现
Each MaterialProperty class MUST 实现 Cesium 的 `Property` 接口，即提供 `isConstant`、`definitionChanged`、`getType(time)`、`getValue(time, result)`、`equals(other)` 方法。

**FR-009-005** — 基类 MaterialProperty
Base class `MaterialProperty` MUST 提供公共属性 `color`（`Cesium.Color`）和 `speed`（`Number`）的存储与事件订阅机制，MUST 通过 `Cesium.createPropertyDescriptor` 生成响应式属性访问器。

**FR-009-006** — getType 与材质常量的关联
`getType(time)` MUST return the corresponding `Cesium.Material.<Type>` constant, 将 Property 实例与注册的材质类型建立关联。

**FR-009-007** — getValue 的 Uniform 装配
`getValue(time, result)` MUST 使用 `Cesium.Property.getValueOrUndefined(this._<prop>, time)` 获取每个 uniform 属性在指定时刻的值，并填充到 result 对象中。Result MUST contain exactly the same keys as the fabric uniforms definition in the type registration.

**FR-009-008** — equals 实现
`equals(other)` MUST 首先检查引用同一性（`this === other`），然后检查 `other` 是否为同类实例，最后使用 `Cesium.Property.equals()` 逐一比较每个属性值。

**FR-009-009** — 响应式属性订阅
每个 MaterialProperty 的每个可配置属性 MUST 使用 `Cesium.createPropertyDescriptor` 生成 getter/setter，setter 中 MUST 触发 `_definitionChanged` 事件。

**FR-009-010** — isConstant 返回 false
所有 MaterialProperty 实例 MUST 将 `isConstant` 固定为 `false`，因为所有材质均包含动画效果。

### 3.3 GLSL Shader 契约

**FR-009-011** — Shader 入口函数
Each GLSL shader file MUST 定义 `czm_material czm_getMaterial(czm_materialInput materialInput)` 函数，返回填充了 `diffuse` 和 `alpha` 字段的 `czm_material` 结构体。

**FR-009-012** — Uniform 声明
Shader 中声明的 `uniform` 变量名 MUST exactly match the keys in the JavaScript fabric uniform definition（例如 `uniform vec4 color` 对应 `uniforms: { color: ... }`）。

**FR-009-013** — 帧计数器动画
All time-based animations MUST 使用 `czm_frameNumber` 作为时间驱动源（`float time = fract(czm_frameNumber * speed / 1000.0)`），SHOULD NOT 使用 JavaScript 侧的时间回调。

### 3.4 内置 GLSL 函数

**FR-009-014** — czm_cellular（Worley 噪声）
Cesium ShaderSource 的 builtins MUST include `czm_cellular(vec2 P) → vec2`（返回 F1/F2 距离），基于 Stefan Gustavson 的 Worley 噪声实现，注入到 `Cesium.ShaderSource._czmBuiltinsAndUniforms.czm_cellular`。

**FR-009-015** — czm_snoise（Simplex 噪声）
Cesium ShaderSource 的 builtins MUST include `czm_snoise(vec2 v) → float`，基于 Ashima Arts 的 WebGL-noise 实现，注入到 `Cesium.ShaderSource._czmBuiltinsAndUniforms.czm_snoise`。

### 3.5 后处理着色器

**FR-009-016** — Post-process Shader 独立存放
后处理着色器文件（如 `CircleScanShader.glsl`、`RadarScanShader.glsl`、`SkyLineShader.glsl`、`FogShader.glsl`、`RainShader.glsl`、`SnowShader.glsl`）MUST 与材质 shader 分开存放，这些 shader 使用 `in vec2 v_textureCoordinates`、`uniform sampler2D colorTexture`、`uniform sampler2D depthTexture` 等后处理约定。它们不属于本模块的 Property 体系，SHOULD 由 animation-effect 或 widget-ui 模块消费。

### 3.6 模块导出

**FR-009-017** — 公共 API 导出
本模块 MUST 通过 `src/modules/material/index.js` 导出所有 MaterialProperty 类，SHOULD 按几何类型分类组织导出语句。类型注册（`type/` 下的副作用 import）MUST 在模块加载时自动执行。

---

## 4. Key Entities

### 4.1 材质分类清单

#### 圆形（Circle）材质 — 10 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `CircleBlurType` | `CircleBlurMaterialProperty` | `CircleBlurMaterial.glsl` | color, speed |
| `CircleDiffuseType` | `CircleDiffuseMaterialProperty` | `CircleDiffuseMaterial.glsl` | color, speed |
| `CircleFadeType` | `CircleFadeMaterialProperty` | `CircleFadeMaterial.glsl` | color, speed |
| `CirclePulseType` | `CirclePulseMaterialProperty` | `CirclePulseMaterial.glsl` | color, speed |
| `CircleRingType` | — | `CircleRingMaterial.glsl` | color |
| `CircleRotateType` | — | `CircleRotateMaterial.glsl` | color, image |
| `CircleScanType` | `CircleScanMaterialProperty` | `CircleScanMaterial.glsl` | color, speed |
| `CircleSpiralType` | `CircleSpiralMaterialProperty` | `CircleSpiralMaterial.glsl` | color, speed |
| `CircleVaryType` | `CircleVaryMaterialProperty` | `CircleVaryMaterial.glsl` | color, speed |
| `CircleWaveType` | `CircleWaveMaterialProperty` | `CircleWaveMaterial.glsl` | color, speed, count, gradient |

#### 椭球体（Ellipsoid）材质 — 2 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `EllipsoidElectricType` | `EllipsoidElectricMaterialProperty` | `EllipsoidElectricMaterial.glsl` | color, speed |
| `EllipsoidTrailType` | `EllipsoidTrailMaterialProperty` | `EllipsoidTrailMaterial.glsl` | color, speed |

#### 圆柱体（Cylinder）材质 — 2 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `CylinderFadeType` | — | `CylinderFadeMaterial.glsl` | color |
| `CylinderParticlesType` | — | `CylinderParticlesMaterial.glsl` | color, image |

#### 折线（Polyline）材质 — 12 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `PolylineFlickerType` | `PolylineFlickerMaterialProperty` | `PolylineFlickerMaterial.glsl` | color, speed |
| `PolylineFlowType` | `PolylineFlowMaterialProperty` | `PolylineFlowMaterial.glsl` | color, speed, percent, gradient |
| `PolylineImageTrailType` | `PolylineImageTrailMaterialProperty` | `PolylineImageTrailMaterial.glsl` | color, image, speed, repeat |
| `PolylineLightingType` | `PolylineLightingMaterialProperty` | `PolylineLightingMaterial.glsl` | color, image |
| `PolylineLightingTrailType` | `PolylineLightingTrailMaterialProperty` | `PolylineLightingTrailMaterial.glsl` | color, image, speed |
| `PolylineTrailType` | `PolylineTrailMaterialProperty` | `PolylineTrailMaterial.glsl` | color, image, speed, repeat |
| `PolylineFenceType` | `PolylineFenceMaterialProperty` | `PolylineFenceMaterial.glsl` | color, outlineColor, dashLength, dashPattern, outlineWidth, maskLength |
| `PolylineMultiArrowType` | `PolylineMultiArrowMaterialProperty` | `PolylineMultiArrowMaterial.glsl` | color, repeatFactor, antiClockWise |
| `PolylineDashArrowType` | `PolylineDashArrowMaterialProperty` | `PolylineDashArrowMaterial.glsl` | color, gapColor, dashLength, dashPattern |
| `PolylineDirectionType` | `PolylineDirectionMaterialProperty` | `PolylineDirectionMaterial.glsl` | color, directionColor, outlineColor, outlineWidth |
| `PolylineCustomEndpointType` | `PolylineCustomEndpointMaterialProperty` | `PolylineCustomEndpointMaterial.glsl` | color, startType, endType, outlineColor, outlineShow, lineWidth |
| — | `PolylineEmissionMaterialProperty` | — | color |

#### 雷达（Radar）材质 — 4 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `RadarLineType` | `RadarLineMaterialProperty` | `RadarLineMaterial.glsl` | color, speed |
| `RadarSweepType` | `RadarSweepMaterialProperty` | `RadarSweepMaterial.glsl` | color, speed |
| `RadarWaveType` | `RadarWaveMaterialProperty` | `RadarWaveMaterial.glsl` | color, speed |
| `RadarOuterType` | `RadarOuterMaterialProperty` | `RadarOuterMaterial.glsl` | color, speed, repeat, thickness |

#### 墙体（Wall）材质 — 4 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `WallDiffuseType` | — | `WallDiffuseMaterial.glsl` | color |
| `WallImageTrailType` | `WallImageTrailMaterialProperty` | `WallImageTrailMaterial.glsl` | color, image, speed, repeat |
| `WallLineTrailType` | `WallLineTrailMaterialProperty` | `WallLineTrailMaterial.glsl` | color, image, repeat, speed |
| `WallTrailType` | `WallTrailMaterialProperty` | `WallTrailMaterial.glsl` | color, image, speed |

#### 程序化纹理（ThirdPart）材质 — 12 种

| Material Type Constant | Property Class | Shader File | Key Uniforms |
|------------------------|----------------|-------------|--------------|
| `AsphaltType` | — | `AsphaltMaterial.glsl` | asphaltColor, bumpSize, roughness |
| `BlobType` | — | `BlobMaterial.glsl` | lightColor, darkColor, frequency |
| `BrickType` | — | `BrickMaterial.glsl` | brickColor, mortarColor, brickSize, brickPct |
| `CementType` | — | `CementMaterial.glsl` | cementColor, grainScale, roughness |
| `ErosionType` | — | `ErosionMaterial.glsl` | color, time |
| `FacetType` | — | `FacetMaterial.glsl` | lightColor, darkColor, frequency |
| `FresnelType` | — | `FresnelMaterial.glsl` | reflection material, refraction material (composite) |
| `GrassType` | — | `GrassMaterial.glsl` | grassColor, dirtColor, patchiness |
| `ReflectionType` | — | `ReflectionMaterial.glsl` | cubeMap, channels |
| `RefractionType` | — | `RefractionMaterial.glsl` | cubeMap, channels, indexOfRefractionRatio |
| `TyeDyeType` | — | `TieDyeMaterial.glsl` | lightColor, darkColor, frequency |
| `WoodType` | — | `WoodMaterial.glsl` | lightWoodColor, darkWoodColor, ringFrequency, noiseScale, grainFrequency |

#### 水体仿真（Water）材质 — 1 种

| Material Type | Property Class | Key Uniforms |
|--------------|----------------|-------------|
| `Cesium.Material.WaterType`（Cesium 内置） | `WaterMaterialProperty` | baseWaterColor, blendColor, specularMap, normalMap, frequency, animationSpeed, amplitude, specularIntensity |

#### 内置 GLSL 函数 — 2 种

| 函数签名 | Source | 用途 |
|----------|--------|------|
| `vec2 czm_cellular(vec2 P)` | `cellular.glsl` | Worley 噪声（F1/F2 距离），用于沥青、斑点等程序化纹理 |
| `float czm_snoise(vec2 v)` | `snoise.glsl` | Simplex 噪声，用于侵蚀、木纹等程序化纹理 |

### 4.2 基类：MaterialProperty

| 成员 | 类型 | 描述 |
|------|------|------|
| `_definitionChanged` | `Cesium.Event` | 属性变化事件对象 |
| `_color` / `_colorSubscription` | `Cesium.Property` / `function` | 颜色属性及其事件订阅句柄 |
| `_speed` / `_speedSubscription` | `Cesium.Property` / `function` | 速度属性及其事件订阅句柄 |
| `isConstant` | `boolean` | 固定返回 `false` |
| `definitionChanged` | `Cesium.Event` | getter，返回 `_definitionChanged` |
| `getType(time)` | `function → string` | 返回材质类型字符串 |
| `getValue(time, result)` | `function → object` | 填充 uniform 值到 result |
| `equals(other)` | `function → boolean` | 引用比较 |

### 4.3 材质类型注册模式

```
Cesium.Material.<Type>Type = '<Type>'
Cesium.Material._materialCache.addMaterial(Cesium.Material.<Type>Type, {
  fabric: {
    type: Cesium.Material.<Type>Type,
    uniforms: { <name>: <defaultValue>, ... },
    source: <importedGLSL>
  },
  translucent: function(material) { return true }
})
```

### 4.4 未配对的 Property 类与类型注册

以下为发现的不匹配项：

| 类型 | 方向 | 问题 |
|------|------|------|
| `CircleRingType` / `CircleRotateType` | 有类型注册，无 Property 类 | 可通过 `Cesium.Material.fromType()` 直接使用 |
| `PolylineEmissionMaterialProperty` | 有 Property 类，无类型注册 | 引用 `Cesium.Material.PolylineEmissionType` 但该常量未定义 |
| `WallRippleMaterial.glsl` | 有 shader 文件，无类型注册 | 未使用，可能是废弃或待完成 |
| `CylinderFadeType` / `CylinderParticlesType` | 有类型注册，无 Property 类 | 可通过 `Cesium.Material.fromType()` 直接使用 |

---

## 5. Acceptance Scenarios

### AS-009-001: CircleWaveMaterialProperty 涟漪波
1. 创建 `CircleWaveMaterialProperty` 实例，传入 `{ color: Color.RED, speed: 2, count: 5, gradient: 0.2 }`。
2. 绑定到 Circle Overlay 的 material 属性。
3. **预期**：圆形表面显示 5 层由中心向外扩散的红色涟漪波，动画速度为默认的 2 倍。

### AS-009-002: PolylineTrailMaterialProperty 拖尾
1. 创建 `PolylineTrailMaterialProperty` 实例，设置 `speed: 3`。
2. 绑定到 Polyline Overlay。
3. **预期**：折线上显示沿路径方向流动的纹理拖尾，速度由 speed 控制。

### AS-009-003: RadarOuterMaterialProperty 雷达外圈
1. 创建 `RadarOuterMaterialProperty` 实例，设置 `repeat: 30, thickness: 0.3`。
2. 绑定到 Circle Overlay。
3. **预期**：圆形上显示 30 圈等间距环状波纹，波纹厚度占比 0.3。

### AS-009-004: WaterMaterialProperty 水体
1. 创建 `WaterMaterialProperty` 实例，设置 `baseWaterColor, blendColor, frequency: 1000, animationSpeed: 0.01, amplitude: 10`。
2. 绑定到 Rectangle Overlay。
3. **预期**：矩形区域显示逼真的动态水面，含 specular 高光和 normal map 法线扰动。

### AS-009-005: 运行时修改属性
1. 创建任意 MaterialProperty 实例并绑定到 Overlay。
2. 运行时修改 `property.color = Color.GREEN`。
3. **预期**：场景中的材质颜色立即更新为绿色，`definitionChanged` 事件被触发。

---

## 6. Data Model

### 6.1 材质类型注册数据流

```
index.js (import)
  → type/circle.js (import GLSL, register on Cesium.Material._materialCache)
    → shader/circle/CircleWaveMaterial.glsl (GLSL source)
  → property/circle/CircleWaveMaterialProperty.js (Property wrapper class)
```

### 6.2 Uniform 数据模型

每个 MaterialProperty 的 uniform 值通过 `getValue(time, result)` 装配，最终由 Cesium 引擎在每帧渲染时传递给 GLSL shader：

```
MaterialProperty.getValue(time, {})
  → { color: Color, speed: Number, count: Number, gradient: Number }
    → GLSL uniforms: vec4 color, float speed, float count, float gradient
```
