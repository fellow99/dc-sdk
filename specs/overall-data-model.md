# DC-SDK 整体数据模型（overall-data-model.md）

> 项目：DC-SDK v5.0.0
> 状态：已实现（按现状）
> 生成日期：2026-05-14

## 1. 核心实体

### 1.1 Viewer

核心协调器实体。

| 属性              | 类型              | 说明                                         |
| ----------------- | ----------------- | -------------------------------------------- |
| delegate          | CesiumWidget      | 封装的 Cesium 控件实例                        |
| container         | HTMLElement       | Viewer 的根 DOM 容器                         |
| widgetContainer   | HTMLElement       | 控件的 DOM 容器                              |
| layerContainer    | HTMLElement       | 图层 UI 的 DOM 容器                          |
| scene             | Cesium.Scene      | 3D 场景引用                                  |
| camera            | Cesium.Camera     | 相机引用                                     |
| canvas            | HTMLCanvasElement | 渲染画布                                     |
| entities          | Cesium.EntityCollection | 场景中所有 Entity                       |
| imageryLayers     | Cesium.ImageryLayerCollection | 影像图层集合                      |
| terrainProvider   | Cesium.TerrainProvider | 当前地形提供者                             |
| dataSources       | Cesium.DataSourceCollection | 数据源集合                         |
| postProcessStages | Cesium.PostProcessStageCollection | 后处理阶段集合               |
| clock             | Cesium.Clock      | 模拟时钟                                     |
| cameraPosition    | Position          | 当前相机位置（WGS84 + 方位角/俯仰角/翻滚角） |
| resolution        | number            | 当前视图分辨率（度/像素）                     |
| viewBounds        | Rectangle         | 当前可视范围（WGS84）                         |

### 1.2 Position（相机状态）

| 属性    | 类型   | 说明                    |
| ------- | ------ | ----------------------- |
| lng     | number | 经度（度）               |
| lat     | number | 纬度（度）               |
| alt     | number | 海拔（米）               |
| heading | number | 相机方位角（度）          |
| pitch   | number | 相机俯仰角（度）          |
| roll    | number | 相机翻滚角（度）          |

### 1.3 Rectangle（可视范围）

| 属性  | 类型   | 说明       |
| ----- | ------ | ---------- |
| west  | number | 西边界经度  |
| south | number | 南边界纬度  |
| east  | number | 东边界经度  |
| north | number | 北边界纬度  |

---

## 2. 图层实体模型

### 2.1 LayerGroup

图层的层次化容器。

| 属性    | 类型         | 说明                          |
| ------- | ------------ | ----------------------------- |
| id      | string       | 唯一组标识符                   |
| name    | string       | 显示名称                       |
| layers  | Layer[]      | 子图层                         |
| groups  | LayerGroup[] | 子分组（嵌套）                  |
| visible | boolean      | 分组可见性（级联到子元素）       |

**状态转换**：
```
[已创建] → [已添加到 Viewer] ↔ [已从 Viewer 移除]
                        ↕
              [可见] ↔ [隐藏]
```

### 2.2 Layer（基类）

所有图层类型的抽象基类。

| 属性    | 类型    | 说明                        |
| ------- | ------- | --------------------------- |
| id      | string  | 唯一图层标识符               |
| name    | string  | 显示名称                     |
| type    | string  | 图层类型标识符               |
| visible | boolean | 可见性状态                   |
| zIndex  | number  | 叠放顺序                     |
| viewer  | Viewer  | 对父 Viewer 的引用           |

**图层类型层级结构**：
```
Layer
  ├── VectorLayer         (GeoJSON/KML/CZML/TopoJSON 数据)
  ├── TilesetLayer        (3D Tiles 数据集)
  ├── PrimitiveLayer      (几何 Primitive)
  ├── HeatMapLayer        (热力图可视化)
  ├── WindLayer           (风场可视化)
  ├── ChartLayer          (ECharts 集成)
  ├── ImageryLayer        (影像提供者)
  └── ... (特殊类型)
```

---

## 3. 覆盖物实体模型

### 3.1 Overlay（基类）

放置于 3D 场景中的所有覆盖物类型的抽象基类。

| 属性     | 类型     | 说明                               |
| -------- | -------- | ---------------------------------- |
| id       | string   | 唯一覆盖物标识符                    |
| position | Position | 空间位置（WGS84/Cartesian）         |
| visible  | boolean  | 可见性状态                          |
| viewer   | Viewer   | 对父 Viewer 的引用                  |

### 3.2 矢量覆盖物类型

扩展基于 Cesium Entity 的可视化。

| 类型                | 几何图形          | 关键属性                              |
| ------------------- | ----------------- | ------------------------------------- |
| Point               | PointGraphics     | position, color, pixelSize            |
| Polyline            | PolylineGraphics  | positions[], width, material          |
| Polygon             | PolygonGraphics   | positions[], material, outline        |
| Circle              | EllipseGraphics   | center, radius, material              |
| Rectangle           | RectangleGraphics | coordinates, material                 |
| Billboard           | BillboardGraphics | position, image                       |
| Label               | LabelGraphics     | position, text, font, color           |
| Ellipse             | EllipseGraphics   | position, semiMajor, semiMinor        |
| Corridor            | CorridorGraphics  | positions[], width, material          |
| Wall                | WallGraphics      | positions[], heights, material        |
| Ellipsoid           | EllipsoidGraphics | position, radii                       |
| Cylinder            | CylinderGraphics  | position, length, topRadius, bottomRadius |
| Box                 | BoxGraphics       | position, dimensions                  |
| Model               | ModelGraphics     | position, uri (glTF)                  |
| DivIcon             | (HTML DOM)        | position, htmlContent                 |

### 3.3 Primitive 覆盖物类型

用于高级渲染的低级 Primitive。

| 类型                          | 几何图形                            |
| ----------------------------- | ----------------------------------- |
| GroundPolylinePrimitive       | GroundPolylineGeometry              |
| ClassificationPrimitive       | ClassificationGeometry              |
| PolylineVolume                | PolylineVolumeGeometry              |
| ShadowVolume                  | ShadowVolumeGeometry                |
| FrustumPrimitive              | FrustumGeometry                     |
| CloudPrimitive                | CloudGeometry                       |
| DiffuseWallPrimitive          | DiffuseWallGeometry                 |
| ElecEllipsoidPrimitive        | 带材质的自定义 Ellipsoid             |
| TrailLinePrimitive            | TrailLineGeometry                   |
| ScanCirclePrimitive           | ScanCircleGeometry                  |
| WaterPrimitive                | WaterGeometry                       |
| VideoPrimitive                | VideoTexture 几何体                  |
| PixelBoxPrimitive             | PixelBoxGeometry                    |
| BrightLinePrimitive           | BrightLineGeometry                  |

### 3.4 动态覆盖物类型

时变覆盖物。

| 类型              | 说明                                    |
| ----------------- | --------------------------------------- |
| DynamicCircle     | 随时间扩张/脉冲的圆形                     |
| DynamicEllipsoid  | 随时间扩张/脉冲的椭球                     |

### 3.5 标绘覆盖物类型（军事符号）

| 类型              | 说明                          |
| ----------------- | ----------------------------- |
| AttackArrow       | 军事攻击方向箭头               |
| StraightArrow     | 直线战斗箭头                   |
| PincerArrow       | 钳形机动箭头                   |
| DoubleArrow       | 双头战术箭头                   |
| FineArrow         | 精细战术箭头                   |

---

## 4. 材质实体模型

自定义 GLSL 材质系统。

### 4.1 MaterialProperty（基类）

| 属性     | 类型   | 说明                                |
| -------- | ------ | ----------------------------------- |
| color    | Color  | 主色                                |
| speed    | number | 动画速度（因类型而异）               |
| uniforms | object | GLSL uniform 值                      |

### 4.2 材质类型

| 材质                          | 着色器效果          | 特有属性              |
| ----------------------------- | ------------------ | --------------------- |
| CircleWaveMaterialProperty     | 扩张脉冲波          | count, gradient        |
| EllipsoidTrailMaterialProperty | 拖尾椭球            | duration               |
| PolylineTrailMaterialProperty  | 动画折线拖尾        | duration, repeat       |
| RadarScanMaterialProperty      | 旋转雷达扫描         | sectorAngle            |
| WallTrailMaterialProperty      | 动画墙体效果         | duration               |
| CylinderTrailMaterialProperty  | 动画圆柱效果         | duration               |

每种材质都有对应的 GLSL 着色器文件（`.glsl`）定义视觉效果。

---

## 5. 动画实体模型

### 5.1 动画类型

| 类型         | 说明                      | 关键参数            |
| ------------ | ------------------------- | ------------------- |
| Flying       | 相机飞向目标              | destination, duration |
| Circling     | 围绕点旋转                | center, radius, speed |
| GlobeRotate  | 自动旋转地球              | speed                |
| AroundPoint  | 围绕固定点轨道运动         | point, radius, speed |
| AroundView   | 围绕当前视图轨道运动       | heading 变化率       |
| Track        | 沿路径移动（键盘/航点）    | path, speed, loop    |

### 5.2 漫游实体

| 属性          | 类型       | 说明                   |
| ------------- | ---------- | ---------------------- |
| path          | Position[] | 航点数组               |
| speed         | number     | 移动速度                |
| loop          | boolean    | 是否循环路径            |
| clampToGround | boolean    | 贴地到地形表面           |

### 5.3 历史轨迹实体

| 属性        | 类型           | 说明                      |
| ----------- | -------------- | ------------------------- |
| positions   | TimedPosition[] | 带时间戳的位置             |
| model       | ModelEntity    | 跟随轨迹的 3D 模型         |
| currentTime | JulianDate     | 当前播放时间               |
| speed       | number         | 播放速度倍率               |

---

## 6. 效果与天气实体模型

### 6.1 后处理效果

| 效果类型     | 说明                | 参数                          |
| ------------ | ------------------- | ----------------------------- |
| Bloom        | 发光/辉光效果        | intensity, threshold           |
| Brightness   | 亮度调整            | intensity                      |
| Contrast     | 对比度调整          | intensity                      |
| Hue          | 色调旋转            | intensity                      |
| Saturation   | 饱和度调整          | intensity                      |
| DepthOfField | 基于深度的模糊       | focalDistance, aperture        |
| LensFlare    | 镜头光晕模拟         | intensity                      |
| NightVision  | 夜视滤镜            | intensity                      |

### 6.2 天气效果

| 天气类型 | 说明                | 参数               |
| -------- | ------------------- | ------------------ |
| Rain     | 雨粒子系统           | speed, density     |
| Snow     | 雪粒子系统           | speed, density     |
| Fog      | 大气雾效             | density, color     |

---

## 7. 控件实体模型

### 7.1 控件类型

| 控件            | 用途                          | 关键属性             |
| --------------- | ----------------------------- | -------------------- |
| Compass         | 方向指示器                     | visible, position    |
| ZoomController  | 缩放按钮                       | visible, position    |
| LocationBar     | 相机位置显示                   | visible, format      |
| DistanceLegend  | 带距离的比例尺                  | visible              |
| HawkeyeMap      | 概览/小地图                    | visible, size, position |
| Popup           | 信息弹窗                       | position, content, title |
| Tooltip         | 悬停提示                       | position, content    |
| ContextMenu     | 右键菜单                       | items[], position    |
| Slider          | 时间轴滑块                     | min, max, value, step |
| LoadingMask     | 加载指示器                     | visible, message     |
| MapSwitch       | 2D/3D 视图切换                 | mode (2D/3D)         |

---

## 8. 事件模型

### 8.1 事件类型层级

```
BaseEvent
  ├── MouseEvent     (click, dblclick, mousedown, mouseup, mousemove, wheel)
  ├── ViewerEvent    (render, resize, cameraChange 等)
  ├── SceneEvent     (preRender, postRender, preUpdate, postUpdate)
  ├── LayerEvent     (add, remove, show, hide, zIndexChange)
  └── LayerGroupEvent (addLayer, removeLayer, addGroup, removeGroup)
```

### 8.2 事件流

```
用户交互 → MouseEvent
              ├── 通过 viewer.on('click', fn) 注册的处理器
              └── 分派给已注册的回调

Viewer 生命周期 → ViewerEvent
                    └── 内部和外部订阅者

渲染循环 → SceneEvent
             └── preRender → render → postRender

图层操作 → LayerEvent → LayerGroupEvent (级联)
```

---

## 9. 坐标变换数据流

```
输入                     变换函数                              输出
─────                    ────────                             ──────
Cartesian2 (pixels)  →  transformWindowToWGS84()          → Position (lng,lat,alt)
Position (lng,lat)   →  transformWGS84ToWindow()          → Cartesian2 (pixels)
Cartesian3 (world)   →  transformCartesianToWGS84()       → Position (lng,lat,alt)
Position (lng,lat)   →  transformWGS84ToCartesian()       → Cartesian3 (world)
Cartographic (rad)   →  transformCartographicToWGS84()    → Position (lng,lat,alt)
Position (lng,lat)   →  transformWGS84ToCartographic()    → Cartographic (rad)
                     +  CoordTransform (Mercator 等)
```

---

## 10. 配置状态

### 10.1 全局参数

| 参数     | 类型   | 默认值                            | 说明                       |
| -------- | ------ | --------------------------------- | -------------------------- |
| baseUrl  | string | `./libs/dc-sdk/resources/`        | Cesium 静态资源 URL         |

### 10.2 Viewer 选项（ViewerOption）

| 选项            | 类型        | 默认值            | 说明                   |
| --------------- | ----------- | ----------------- | ---------------------- |
| creditContainer | HTMLElement | 创建的 div         | 版权显示容器            |
| creditViewport  | HTMLElement | 创建的 div         | 版权视口容器            |
| baseLayer       | boolean     | false             | 显示默认底图            |
| shouldAnimate   | boolean     | true              | 自动启动动画            |

### 10.3 相机选项（CameraOption）

| 选项    | 类型   | 说明                      |
| ------- | ------ | ------------------------- |
| lng     | number | 初始相机经度               |
| lat     | number | 初始相机纬度               |
| alt     | number | 初始相机海拔               |
| heading | number | 初始相机方位角             |
| pitch   | number | 初始相机俯仰角             |
| roll    | number | 初始相机翻滚角             |
