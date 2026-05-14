# 009 — Material System Module Implementation Plan (plan.md)

> Module: 009-material-system
> Project: DC-SDK v5.0.0
> Status: Implemented
> Generated: 2026-05-14
> Template: plan.md v1.0
> Corresponding spec: [spec.md](./spec.md)

---

## 1. Technical Context

### 1.1 Runtime Environment

| 属性 | 值 |
|------|-----|
| 运行平台 | 浏览器（WebGL 1.0/2.0 兼容） |
| 模块格式 | ES Module（通过 esbuild 打包） |
| 渲染引擎 | Cesium ^1.137.0（Cesium.Material API） |
| GLSL 版本 | WebGL 1.0 GLSL ES 1.0（`#version 100`），部分 shader 使用 `in`/`out` 语法（后处理） |
| 着色器文件 | `.glsl` 纯文本，通过 esbuild-plugin-glsl 导入为字符串 |

### 1.2 External Dependencies

| 依赖 | 版本 | 用途 | 引入方式 |
|------|------|------|----------|
| cesium | ^1.137.0 | `Material._materialCache.addMaterial()`、`Property` 接口、`createPropertyDescriptor`、`czm_frameNumber`、`czm_material` 等框架内置能力 | 外部依赖，esbuild `external: ['cesium']` |
| esbuild-plugin-glsl | ^1.2.1 | GLSL 文件 → JavaScript 字符串的编译时转换 | 构建插件 |

### 1.3 Build Integration

GLSL shader 文件通过 esbuild-plugin-glsl 在构建时内联为 JavaScript 字符串：

```
src/modules/material/shader/circle/CircleWaveMaterial.glsl
  → esbuild-plugin-glsl
    → JavaScript string export
      → import CircleWaveMaterial from '../shader/circle/CircleWaveMaterial.glsl'
        → Cesium.Material._materialCache.addMaterial(..., { source: CircleWaveMaterial })
```

MaterialProperty 类与 type 注册文件通过标准 ES Module 导入：

```
src/modules/material/index.js
  → export { default as CircleWaveMaterialProperty } from './property/circle/CircleWaveMaterialProperty'
  → export * from './type/circle'  (side-effect: registers material types)
```

### 1.4 Source File Mapping

```
src/modules/material/
├── index.js                              # Module entry, re-exports all public APIs
├── MaterialProperty.js                   # Base class for all material properties
├── type/                                 # Material type registration (side-effect imports)
│   ├── circle.js                         # 10 Circle type registrations
│   ├── cylinder.js                       # 2 Cylinder type registrations
│   ├── ellipsoid.js                      # 2 Ellipsoid type registrations
│   ├── polyline.js                       # 12 Polyline type registrations
│   ├── radar.js                          # 4 Radar type registrations
│   ├── wall.js                           # 4 Wall type registrations
│   └── thirdpart.js                      # 12 ThirdPart types + 2 builtin GLSL functions
├── property/                             # MaterialProperty wrapper classes
│   ├── circle/                           # 8 Circle Property classes
│   │   ├── CircleBlurMaterialProperty.js
│   │   ├── CircleDiffuseMaterialProperty.js
│   │   ├── CircleFadeMaterialProperty.js
│   │   ├── CirclePulseMaterialProperty.js
│   │   ├── CircleScanMaterialProperty.js
│   │   ├── CircleSpiralMaterialProperty.js
│   │   ├── CircleVaryMaterialProperty.js
│   │   └── CircleWaveMaterialProperty.js
│   ├── ellipsoid/                        # 2 Ellipsoid Property classes
│   │   ├── EllipsoidElectricMaterialProperty.js
│   │   └── EllipsoidTrailMaterialProperty.js
│   ├── polyline/                         # 12 Polyline Property classes
│   │   ├── PolylineCustomEndpointMaterialProperty.js
│   │   ├── PolylineDashArrowMaterialProperty.js
│   │   ├── PolylineDirectionMaterialProperty.js
│   │   ├── PolylineEmissionMaterialProperty.js
│   │   ├── PolylineFenceMaterialProperty.js
│   │   ├── PolylineFlickerMaterialProperty.js
│   │   ├── PolylineFlowMaterialProperty.js
│   │   ├── PolylineImageTrailMaterialProperty.js
│   │   ├── PolylineLightingMaterialProperty.js
│   │   ├── PolylineLightingTrailMaterialProperty.js
│   │   ├── PolylineMultiArrowMaterialProperty.js
│   │   └── PolylineTrailMaterialProperty.js
│   ├── radar/                            # 4 Radar Property classes
│   │   ├── RadarLineMaterialProperty.js
│   │   ├── RadarOuterMaterialProperty.js
│   │   ├── RadarSweepMaterialProperty.js
│   │   └── RadarWaveMaterialProperty.js
│   ├── wall/                             # 3 Wall Property classes
│   │   ├── WallImageTrailMaterialProperty.js
│   │   ├── WallLineTrailMaterialProperty.js
│   │   └── WallTrailMaterialProperty.js
│   └── water/                            # 1 Water Property class
│       └── WaterMaterialProperty.js
└── shader/                               # GLSL shader sources
    ├── circle/                           # 11 files (9 materials + 1 post-process + 1 unused)
    ├── cylinder/                         # 2 files
    ├── ellipsoid/                        # 2 files
    ├── polyline/                         # 12 files
    ├── radar/                            # 5 files (4 materials + 1 post-process)
    ├── wall/                             # 5 files (4 materials + 1 unused ripple)
    ├── thirdpart/                        # 14 files (12 materials + 2 builtin noise functions)
    ├── skyline/                          # 2 files (post-process)
    └── weather/                          # 3 files (post-process)
```

---

## 2. Constitution Compliance

根据 `constitution.md` 的 10 条原则逐条校验本模块的合规性：

### Principle 1: Delegation Over Inheritance

**✅ 完全合规**

MaterialProperty 基类不继承 Cesium 的任何类，而是通过属性委派与 Cesium 的 `Property` 接口交互：

```js
// MaterialProperty.js — 独立基类，实现 Cesium.Property 约定的接口
class MaterialProperty {
  get isConstant() { return false }
  get definitionChanged() { return this._definitionChanged }
  getType(time) { return null }
  getValue(time, result) { ... }
  equals(other) { return this === other }
}
```

`WaterMaterialProperty` 更进一步，不继承 `MaterialProperty` 基类，直接实现相同接口。

### Principle 2: Centralized Module Exports

**✅ 完全合规**

```js
// src/modules/material/index.js
export * from './type/thirdpart'     // side-effect: registers types
export * from './type/circle'        // side-effect: registers types
export { default as CircleWaveMaterialProperty } from './property/circle/CircleWaveMaterialProperty'
// ... 全部 public API 集中导出
```

`src/modules/index.js` 进一步聚合：`export * from './material'`。

### Principle 3: Factory Pattern for UI Components

**✅ 不适用**

本模块不包含 UI 组件，无 Widget/Tool 工厂需求。

### Principle 4: Global Parameter System

**✅ 不适用**

本模块不依赖 `setParam`/`getParam`，所有配置通过构造函数参数传递。

### Principle 5: External Library Registration

**✅ 不适用**

本模块不使用 `registerLib`/`getLib` 模式，直接通过 ES Module 导入 Cesium。

### Principle 6: ES Module Architecture

**✅ 完全合规**

所有源文件使用 ES Module 格式 (`import`/`export`)。

### Principle 7: Build-time Configuration Injection

**✅ 部分适用**

GLSL shader 文件通过 `esbuild-plugin-glsl` 在构建时内联为字符串，属于构建时配置注入的变体。

### Principle 8: Cesium as External Peer

**✅ 完全合规**

Cesium 声明为外部依赖，在运行时通过 import 引入。本模块未提供 `registerLib` 回退。

### Principle 9: Event-Driven Communication

**✅ 完全合规**

`MaterialProperty` 通过 `_definitionChanged` (Cesium.Event) 通知属性变化，符合事件驱动模式。

### Principle 10: State Machine Pattern

**✅ 不适用**

材质模块是无状态的 Property 类，不涉及 State 状态机。

---

## 3. Data Model

### 3.1 材质类型注册内部结构

```typescript
interface MaterialFabricDefinition {
  type: string                    // e.g. 'CircleWave'
  uniforms: Record<string, any>   // { color: Color, speed: number, count: number, gradient: number }
  source: string                  // GLSL shader source code (imported from .glsl file)
  materials?: Record<string, { type: string }>  // composite material components (e.g. Fresnel)
}

interface MaterialRegistration {
  fabric: MaterialFabricDefinition
  strict?: boolean                // default false; true for strict material caching
  translucent: (material: any) => boolean
}
```

### 3.2 MaterialProperty 接口契约

```typescript
interface MaterialPropertyInterface {
  readonly isConstant: false
  readonly definitionChanged: Cesium.Event

  getType(time: Cesium.JulianDate): string               // → Cesium.Material.<Type>Type
  getValue(time: Cesium.JulianDate, result: object): object  // → uniform values
  equals(other: MaterialPropertyInterface): boolean
}

// Property descriptor pattern:
Object.defineProperties(MyMaterialProperty.prototype, {
  color: Cesium.createPropertyDescriptor('color'),       // auto-generated getter/setter
  speed: Cesium.createPropertyDescriptor('speed'),       // with _definitionChanged event
  // additional uniforms per subclass
})
```

### 3.3 Uniform <-> GLSL 映射约定

| JavaScript Type | GLSL Type | Cesium Helper |
|----------------|-----------|---------------|
| `Cesium.Color` (r,g,b,a) | `uniform vec4 color` | `Cesium.createPropertyDescriptor('color')` |
| `Number` | `uniform float speed` | `Cesium.createPropertyDescriptor('speed')` |
| `Cesium.Cartesian2` (x,y) | `uniform vec2 repeat` | `Cesium.createPropertyDescriptor('repeat')` |
| `string` (Image ID) | `uniform sampler2D image` | `Cesium.createPropertyDescriptor('image')` |
| `string` (CubeMap ID) | `uniform samplerCube cubeMap` | `Cesium.createPropertyDescriptor('cubeMap')` |

---

## 4. Interface Contracts

### 4.1 材质类型注册 API（type/ → Cesium Engine）

```
Input:  type/xxx.js (side-effect only)
Output: Cesium.Material.<Type>Type = '<Type>'  (string constant)
        Cesium.Material._materialCache.addMaterial(constant, registration)
          
Contract:
  - Registration MUST complete before any Cesium.Material.fromType() call
  - String constant MUST be unique across all registered types
  - uniform default values MUST match GLSL uniform type
  - translucent callback MUST accurately report alpha requirements
```

### 4.2 MaterialProperty → Cesium Renderer

```
Input:  MaterialProperty.getValue(time, {} → uniforms)
Output: Cesium Material instance (via Cesium.Material.fromType())
        Per-frame: uniforms → GLSL shader uniforms

Contract:
  - getType() return value MUST match a registered type constant
  - getValue() result keys MUST exactly match fabric uniforms keys
  - getValue() MUST use Cesium.Property.getValueOrUndefined() for time-varying properties
  - Property changes MUST propagate via definitionChanged event
```

### 4.3 External API Surface（通过 index.js 导出）

```typescript
// Exported classes (all implement MaterialPropertyInterface):
export class CircleWaveMaterialProperty extends MaterialProperty { ... }

// Surface area: ~30 MaterialProperty classes total
// Each class accepts constructor options according to its specific uniforms:
//   new CircleWaveMaterialProperty({ color: Color, speed: number, count: number, gradient: number })
```

---

## 5. Implementation Strategy

### 5.1 GLSL Shader Compilation & Registration

**决策：构建时内联 + 运行时注册**

- `.glsl` 文件通过 `esbuild-plugin-glsl` 在构建时转换为 JavaScript 字符串。
- 每个 `type/*.js` 文件在模块加载时（side-effect import）执行 `Cesium.Material._materialCache.addMaterial()`。
- Cesium 引擎在第一次使用材质时（`Cesium.Material.fromType()`）编译 GLSL 为 WebGL program。

**无需自定义编译管线** — 完全依赖 Cesium Material API。

### 5.2 Uniform 管理模式

**决策：两层 Uniform 管理**

1. **Type 层**（`type/*.js`）: 定义 fabric default uniforms，作为材质实例化的初始值。
2. **Property 层**（`property/*.js`）: 通过 `getValue(time)` 返回每帧的 uniform 值，覆盖默认值。

Cesium 运行时工作机制：
```
Cesium.Material.fromType(CircleWaveType, uniforms)
  → 创建 Material 实例
    → 每帧调用 material.update()
      → Callback: 读取 property.getValue(time)
        → GLSL uniform 更新
```

### 5.3 Property 类设计模式

**决策：继承基类 + 差异化扩展**

- 基类 `MaterialProperty` 处理：`color`、`speed`、`_definitionChanged`、`isConstant`
- 子类扩展：额外 uniform 字段（`count`、`gradient`、`repeat`、`image` 等）
- 每个子类仅需实现三件工作：
  1. `constructor(options)` — 初始化子类特有 uniform
  2. `getType(time)` — 返回材质类型常量
  3. `getValue(time, result)` — 装配所有 uniform 值
  4. `equals(other)` — 逐一比较属性值
  5. 尾部 `Object.defineProperties()` — 声明响应式属性描述符

**WaterMaterialProperty 例外**：不继承 `MaterialProperty`，完全独立实现相同接口，因为 water 材质的 uniform 集合（baseWaterColor / blendColor / specularMap / normalMap / frequency / animationSpeed / amplitude / specularIntensity）与基类差异过大。

### 5.4 后处理着色器处理策略

**决策：模块隔离，本模块仅存放**

`shader/circle/CircleScanShader.glsl`、`shader/radar/RadarScanShader.glsl`、`shader/skyline/`、`shader/weather/` 下的后处理 shader 仅在本模块集中存放，实际由以下模块消费：

| Shader 文件 | 消费方 | 用途 |
|-------------|--------|------|
| `CircleScanShader.glsl` | overlay-dynamic | 圆形扫描后处理 |
| `RadarScanShader.glsl` | overlay-primitive | 雷达扫描后处理 |
| `SkyLineShader.glsl` / `SkyLineRedShader.glsl` | widget-ui | 天际线检测 |
| `FogShader.glsl` | animation-effect | 场景雾效 |
| `RainShader.glsl` / `SnowShader.glsl` | animation-effect | 天气效果 |

### 5.5 未配对 Property 与类型的问题记录

以下为代码审查发现的缺口，建议在后续迭代中修复：

| 问题 | 影响 | 建议 |
|------|------|------|
| `PolylineEmissionMaterialProperty` 无对应 `Cesium.Material.PolylineEmissionType` 注册 | 实例化该 Property 并绑定时会抛出运行时错误 | 在 `type/polyline.js` 中补充注册 |
| `CircleRingType` / `CircleRotateType` 无 Property 类 | 不支持 Property 方式的响应式绑定，只能通过 `Material.fromType()` 直接使用 | 视需求决定是否补充 |
| `WallRippleMaterial.glsl` 未被任何文件 import | 文件无效，增加维护成本 | 确认需求后删除或补充注册 |
| `CylinderFadeType` / `CylinderParticlesType` 无 Property 类 | 同 CircleRing，缺少 Property 封装 | 视需求决定是否补充 |

---

## 6. File Inventory

### 6.1 源文件清单

| # | 文件路径 | 角色 | 行数 |
|---|----------|------|------|
| 1 | `src/modules/material/index.js` | 模块入口，聚合导出 | 68 |
| 2 | `src/modules/material/MaterialProperty.js` | 基类 | 40 |

#### type/ — 材质注册（7 文件，副作用模块）

| # | 文件路径 | 注册的材质类型数量 | 行数 |
|---|----------|-------------------|------|
| 3 | `src/modules/material/type/circle.js` | 10 | 206 |
| 4 | `src/modules/material/type/cylinder.js` | 2 | 47 |
| 5 | `src/modules/material/type/ellipsoid.js` | 2 | 48 |
| 6 | `src/modules/material/type/polyline.js` | 11 | 272 |
| 7 | `src/modules/material/type/radar.js` | 4 | 87 |
| 8 | `src/modules/material/type/wall.js` | 4 | 89 |
| 9 | `src/modules/material/type/thirdpart.js` | 12 + 2 builtins | 270 |

#### property/ — Property 类（30 文件）

| # | 文件路径 | 行数 |
|---|----------|------|
| 10-17 | `src/modules/material/property/circle/*.js` (8 files) | 39-57 each |
| 18-19 | `src/modules/material/property/ellipsoid/*.js` (2 files) | 39 each |
| 20-31 | `src/modules/material/property/polyline/*.js` (12 files) | 38-65 each |
| 32-35 | `src/modules/material/property/radar/*.js` (4 files) | 39-54 each |
| 36-38 | `src/modules/material/property/wall/*.js` (3 files) | 47-56 each |
| 39 | `src/modules/material/property/water/WaterMaterialProperty.js` | 86 |

#### shader/ — GLSL 文件（55 文件）

| # | 目录 | 文件数 | 说明 |
|---|------|--------|------|
| 40-50 | `src/modules/material/shader/circle/` | 11 | 9 材质 + 1 后处理 + 1 unused |
| 51-52 | `src/modules/material/shader/cylinder/` | 2 | 材质 |
| 53-54 | `src/modules/material/shader/ellipsoid/` | 2 | 材质 |
| 55-66 | `src/modules/material/shader/polyline/` | 12 | 材质 |
| 67-71 | `src/modules/material/shader/radar/` | 5 | 4 材质 + 1 后处理 |
| 72-76 | `src/modules/material/shader/wall/` | 5 | 4 材质 + 1 unused |
| 77-90 | `src/modules/material/shader/thirdpart/` | 14 | 12 材质 + 2 builtin |
| 91-92 | `src/modules/material/shader/skyline/` | 2 | 后处理 |
| 93-95 | `src/modules/material/shader/weather/` | 3 | 后处理 |

**总源文件数：95**

---

## 7. Cross-Reference Matrix

| FR ID | Description | Implementation File(s) | Verification |
|-------|-------------|----------------------|--------------|
| FR-009-001 | 材质类型常量定义 | `type/*.js` (7 files) | 检查 `Cesium.Material` 上是否定义了对应字符串常量 |
| FR-009-002 | GLSL Shader 注册 | `type/*.js` → `_materialCache.addMaterial()` | 每项注册的 source 是否来自 `.glsl` 文件 import |
| FR-009-003 | 透明度判定 | `type/*.js` → `translucent` 回调 | 回调返回值是否与实际视觉效果一致 |
| FR-009-004 | Property 接口实现 | `property/*/*.js` (30 files) | 每个文件是否实现了全部 5 个接口方法 |
| FR-009-005 | 基类 MaterialProperty | `MaterialProperty.js` | 是否提供 `color`/`speed` 基类属性与事件机制 |
| FR-009-006 | getType 关联 | `property/*/*.js` → `getType()` | 返回值是否与 `type/*.js` 中定义的常量一致 |
| FR-009-007 | getValue uniform 装配 | `property/*/*.js` → `getValue()` | result 的键是否与对应 type 注册的 uniforms 匹配 |
| FR-009-008 | equals 实现 | `property/*/*.js` → `equals()` | 是否使用 `Cesium.Property.equals()` |
| FR-009-009 | 响应式属性订阅 | `property/*/*.js` → `createPropertyDescriptor` | 每个属性是否都使用了 createPropertyDescriptor |
| FR-009-010 | isConstant | `MaterialProperty.js` | getter 是否固定返回 `false` |
| FR-009-011 | Shader 入口函数 | `shader/**/*.glsl` | 是否定义 `czm_getMaterial` |
| FR-009-012 | Uniform 声明匹配 | `type/*.js` + `shader/**/*.glsl` | GLSL uniform 名是否与 JS fabric uniforms 键名一致 |
| FR-009-013 | 帧计数器动画 | `shader/**/*.glsl` | 是否使用 `czm_frameNumber` |
| FR-009-014 | czm_cellular | `type/thirdpart.js` + `shader/thirdpart/cellular.glsl` | 注册到 `_czmBuiltinsAndUniforms` |
| FR-009-015 | czm_snoise | `type/thirdpart.js` + `shader/thirdpart/snoise.glsl` | 注册到 `_czmBuiltinsAndUniforms` |
| FR-009-016 | 后处理 shader 隔离 | `shader/*/***Shader.glsl` | 是否与材质 shader 分目录存放 |
| FR-009-017 | 公共 API 导出 | `index.js` | 是否按几何类型分类导出 |

---

## 8. Discovery Notes

### 8.1 实现缺口

1. **`PolylineEmissionType` 未注册**：`PolylineEmissionMaterialProperty` 引用 `Cesium.Material.PolylineEmissionType`，但该常量在 `type/polyline.js` 中未定义。使用该 Property 将导致 `TypeError`。
2. **`WallRippleMaterial.glsl` 孤立**：shader 文件存在但无任何 `type/` 文件引用，可能是废弃代码。
3. **后处理 shader 的归属争议**：`CircleScanShader.glsl`、`RadarScanShader.glsl`、`SkyLine*.glsl`、`FogShader.glsl`、`RainShader.glsl`、`SnowShader.glsl` 物理上位于本模块目录，但语义上不属于 MaterialProperty 体系。建议在模块边界文档中明确标注。

### 8.2 架构合理性

本模块的设计高度契合 Cesium 的 Material 扩展机制：
- Factory 模式替代继承（type/ 注册 vs class extends）
- 副作用模块（side-effect import）用于类型注册，是 Cesium 社区的常见实践
- Property 类独立于渲染管线，支持 time-varying 属性更新
- GLSL shader 与 JS Property 代码分离，关注点清晰
