# DC-SDK 整体 API 合约（overall-api.md）

> 项目：DC-SDK v5.0.0
> 状态：已实现（按现状）
> 生成日期：2026-05-14

## 1. 外部 API（DC-SDK 导出内容）

### 1.1 根包入口（`@dvgis/dc-sdk`）

所有公开 API 可通过以下方式访问：

```javascript
import { Viewer, ... } from '@dvgis/dc-sdk'
```

### 1.2 全局配置

```javascript
import { config } from '@dvgis/dc-sdk'

// 设置 Cesium 静态资源基础 URL
config.baseUrl = './libs/dc-sdk/resources/'

// 获取当前基础 URL
const url = config.baseUrl
```

### 1.3 全局 API 函数

```javascript
import { registerLib, getLib, setParam, getParam } from '@dvgis/dc-sdk'

// 注册外部库
registerLib('echarts', echarts)

// 检索已注册的库
const ec = getLib('echarts')

// 设置全局参数
setParam('baseUrl', './resources/')

// 获取全局参数
const base = getParam('baseUrl')
```

---

## 2. 模块公开 API

### 2.1 核心 Viewer（001）

```javascript
import { Viewer, MouseMode } from '@dvgis/dc-sdk'
import { Position } from '@dvgis/dc-sdk'
import { Transform, T, CoordTransform } from '@dvgis/dc-sdk'
import { Util, DomUtil } from '@dvgis/dc-sdk'
import { Parse, P } from '@dvgis/dc-sdk'

// 事件
import { ViewerEventType, SceneEventType, MouseEventType,
         LayerEventType, LayerGroupEventType } from '@dvgis/dc-sdk'
```

| 导出              | 类型       | 说明                                      |
| ----------------- | ---------- | ----------------------------------------- |
| Viewer            | class      | 主 Viewer 类（封装 CesiumWidget）          |
| Position          | class      | 相机位置状态（经度、纬度、海拔、方位角、俯仰角、翻滚角） |
| Transform / T     | class      | 坐标变换工具                               |
| CoordTransform    | class      | 扩展坐标系转换                             |
| Util              | object     | 通用工具函数                               |
| DomUtil           | object     | DOM 操作工具                               |
| Parse / P         | class      | 数据格式解析器（GeoJSON、KML、CZML、TopoJSON） |
| MouseMode         | enum       | 鼠标交互模式                               |

### 2.2 事件系统（001-sub）

```javascript
import {
  MouseEventType, ViewerEventType, SceneEventType,
  LayerEventType, LayerGroupEventType
} from '@dvgis/dc-sdk'
```

| 导出                | 类型   | 事件                                                |
| ------------------- | ------ | --------------------------------------------------- |
| MouseEventType      | enum   | click, dblclick, mousedown, mouseup, mousemove, wheel |
| ViewerEventType     | enum   | render, resize, cameraChange                        |
| SceneEventType      | enum   | preRender, postRender, preUpdate, postUpdate        |
| LayerEventType      | enum   | add, remove, show, hide, zIndexChange               |
| LayerGroupEventType | enum   | addLayer, removeLayer, addGroup, removeGroup        |

### 2.3 图层系统（002）

```javascript
import { LayerGroup, VectorLayer, TilesetLayer, PrimitiveLayer,
         HeatMapLayer, WindLayer, ChartLayer } from '@dvgis/dc-sdk'
```

| 导出           | 类型  | 说明                                      |
| ------------- | ----- | ----------------------------------------- |
| LayerGroup    | class | 图层组容器（支持嵌套）                      |
| VectorLayer   | class | 矢量数据图层（GeoJSON/KML/CZML/TopoJSON）  |
| TilesetLayer  | class | 3D Tiles 图层                              |
| PrimitiveLayer| class | Primitive 几何图层                          |
| HeatMapLayer  | class | 热力图可视化图层                            |
| WindLayer     | class | 风场可视化图层                              |
| ChartLayer    | class | ECharts 集成图层                            |

### 2.4 影像与地形（008）

```javascript
import { ImageryLayerFactory, ImageryType, TerrainFactory, TerrainType }
  from '@dvgis/dc-sdk'
```

| 导出              | 类型   | 说明                                    |
| ----------------- | ------ | --------------------------------------- |
| ImageryLayerFactory | class | 创建影像图层的工厂类                    |
| ImageryType       | enum   | 影像提供者类型（ArcGIS、Bing、Google、TMS、WMTS、WMS 等） |
| TerrainFactory    | class  | 创建地形提供者的工厂类                  |
| TerrainType       | enum   | 地形提供者类型                          |

### 2.5 覆盖物系统（003-007）

```javascript
// 矢量覆盖物
import { Point, Polyline, Polygon, Circle, Rectangle,
         Billboard, Label, Ellipse, Corridor, Wall,
         Ellipsoid, Cylinder, Box, Model, DivIcon }
  from '@dvgis/dc-sdk'

// Primitive 覆盖物
import { GroundPolylinePrimitive, ClassificationPrimitive,
         PolylineVolume, ShadowVolume, FrustumPrimitive,
         CloudPrimitive, DiffuseWallPrimitive, etc. }
  from '@dvgis/dc-sdk'

// 动态覆盖物
import { DynamicCircle, DynamicEllipsoid } from '@dvgis/dc-sdk'

// 标绘覆盖物
import { AttackArrow, StraightArrow, PincerArrow,
         DoubleArrow, FineArrow } from '@dvgis/dc-sdk'
```

### 2.6 材质系统（009）

```javascript
import { CircleWaveMaterialProperty, EllipsoidTrailMaterialProperty,
         PolylineTrailMaterialProperty, RadarScanMaterialProperty,
         WallTrailMaterialProperty, CylinderTrailMaterialProperty }
  from '@dvgis/dc-sdk'
```

### 2.7 动画与效果（010）

```javascript
import { Flying, Circling, GlobeRotate, AroundPoint,
         AroundView, Track } from '@dvgis/dc-sdk'
import { Effect } from '@dvgis/dc-sdk'       // 后处理效果
import { Weather } from '@dvgis/dc-sdk'      // 雨、雪、雾
```

### 2.8 交互工具（011）

```javascript
import { Plot } from '@dvgis/dc-sdk'
import { DistanceMeasure, AreaMeasure, HeightMeasure } from '@dvgis/dc-sdk'
import { GeoTools } from '@dvgis/dc-sdk'
```

### 2.9 漫游与轨迹（012）

```javascript
import { RoamingController, TrackController } from '@dvgis/dc-sdk'
```

### 2.10 控件 UI（013）

```javascript
import { Compass, ZoomController, LocationBar, DistanceLegend,
         HawkeyeMap, Popup, Tooltip, ContextMenu, Slider,
         LoadingMask, MapSwitch } from '@dvgis/dc-sdk'
```

### 2.11 工具与基础设施（014）

```javascript
import { Math } from '@dvgis/dc-sdk'
import { Tools } from '@dvgis/dc-sdk'
import { BaseLayerPicker } from '@dvgis/dc-sdk'
```

---

## 3. 内部模块合约

### 3.1 Viewer ↔ 模块通信

所有模块接收 Viewer 实例的引用：

```javascript
// 模式：模块通过构造函数注入访问 Viewer
class OverlayType {
  constructor(viewer, options) {
    this._viewer = viewer
    this._delegate = viewer.delegate  // CesiumWidget
  }
}

// 图层通过 viewer 属性访问 Viewer
layer.viewer → Viewer 实例
layer.delegate → CesiumWidget (通过 viewer.delegate)
```

### 3.2 全局 API 合约

```javascript
// setParam(key: string, value: any): void
// getParam(key: string): any

// registerLib(name: string, lib: any): void
// getLib(name: string): any
```

### 3.3 图层 ↔ Viewer 合约

```
Viewer
  ├── addLayer(layer: Layer): void
  ├── removeLayer(layer: Layer): void
  ├── getLayer(id: string): Layer
  ├── addLayerGroup(group: LayerGroup): void
  └── removeLayerGroup(group: LayerGroup): void

Layer
  ├── addTo(viewer: Viewer): void
  ├── remove(): void
  ├── show(): void
  ├── hide(): void
  └── setZIndex(index: number): void
```

### 3.4 控件注册合约

```javascript
// Viewer 与控件之间的内部合约
viewer._use(widgetInstance)

// 控件接口（隐式）
widgetInstance.install(viewer)  // 由 _use() 调用
```

### 3.5 事件订阅合约

```javascript
// 订阅 Viewer 事件
viewer.on(ViewerEventType.render, handler)
viewer.on(MouseEventType.click, handler)

// 订阅图层事件
layer.on(LayerEventType.add, handler)

// 取消订阅
viewer.off(ViewerEventType.render, handler)
```

---

## 4. 构建输出 API 接口

### 4.1 ESM（NPM）

```javascript
// 入口：dist/index.js
export { Viewer, LayerGroup, ... } from './modules'
export { config, registerLib, getLib } from './global-api'
```

### 4.2 IIFE（CDN）

```javascript
// 暴露：window.DC
window.DC = {
  Viewer,
  config,
  registerLib,
  getLib,
  Math,
  // ... 所有公开导出
}
```

### 4.3 CSS

```css
/* dist/dc.min.css — 所有控件/主题样式 */
.viewer-canvas { ... }
.viewer-widgets { ... }
.compass { ... }
.popup { ... }
/* ... 13 个组件样式 */
```

---

## 5. 外部依赖合约

### 5.1 Cesium 运行时合约

DC-SDK 要求 Cesium 在初始化前可用：

```html
<!-- CDN 方式 -->
<script src="cesium.js"></script>
<script src="dc.min.js"></script>
```

```javascript
// NPM 方式
import * as Cesium from 'cesium'
// Cesium 必须在全局作用域中或可导入
import { Viewer } from '@dvgis/dc-sdk'
```

DC-SDK 通过 `src/libs/index.js` 访问 Cesium：
```javascript
import { Cesium } from '../../libs'
```

### 5.2 Cesium 静态资源合约

DC-SDK 期望 Cesium 静态资源位于 `config.baseUrl`：
- `{baseUrl}/Assets/` — 纹理、图标、模型
- `{baseUrl}/Workers/` — Web Workers
- `{baseUrl}/ThirdParty/` — 第三方库

默认路径：`./libs/dc-sdk/resources/`

### 5.3 可选库注册合约

```javascript
// ECharts（用于 ChartLayer）
registerLib('echarts', echarts)

// Turf.js（用于地理工具）
registerLib('turf', turf)

// mapv（用于大数据可视化）
registerLib('mapv', mapv)
```

---

## 6. 事件协议摘要

| 事件源         | 事件类型              | 载荷                          | 方向             |
| -------------- | --------------------- | ----------------------------- | ---------------- |
| 用户鼠标       | click, dblclick 等    | MouseEvent 位置 + 目标         | 浏览器 → SDK     |
| Viewer 生命周期| render, resize        | Viewer 实例                    | SDK → 处理器     |
| 场景渲染       | preRender, postRender | Scene 实例, time               | Cesium → SDK     |
| 图层操作       | add, remove, show     | Layer 实例                     | SDK → 处理器     |
| 相机移动       | cameraChange          | Camera 位置                    | Cesium → SDK     |

---

## 7. 错误合约

| 错误源            | 错误类型   | 行为                           |
| ----------------- | ---------- | ------------------------------ |
| 无效容器          | Error      | 构造函数中立即抛出              |
| 无效 HTMLElement  | Error      | 构造函数中立即抛出              |
| 坐标超出范围      | null       | Transform 返回 null            |
| 缺失库            | undefined  | getLib 返回 undefined          |
| 解析失败          | Error      | 传播给调用方                    |
