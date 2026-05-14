# DC-SDK 影像与地形模块规范 (spec.md)

> 模块编号: 008-imagery-terrain
> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应源码: `src/modules/imagery/`、`src/modules/terrain/`

---

## 1. 模块概述

### 1.1 用途

影像与地形模块（008-imagery-terrain）是 DC-SDK 中负责**瓦片影像图层和地形高程数据接入**的核心模块。它提供两层能力：

1. **Imagery（影像图层）** — 通过 `ImageryLayerFactory` 工厂方法创建各类影像瓦片服务 Provider，覆盖国内外主流地图服务商（高德、百度、天地图、腾讯、Google、GeoVis），以及 OGC 标准服务（WMS、WMTS、TMS、XYZ）和 Cesium 原生服务（ArcGIS、Bing、Mapbox、OSM、SingleTile、Grid、Coord）。
2. **Terrain（地形高程）** — 通过 `TerrainFactory` 工厂方法创建地形 Provider，支持无地形（Ellipsoid）、Cesium 标准地形、Google Earth Enterprise 地形、ArcGIS 地形、VR 地形。

本模块同时提供了面向中国地区特色坐标系的 **TilingScheme（切片方案）**和 **Projection（投影）**支撑：

| 组件 | 用途 |
|------|------|
| `GCJ02TilingScheme` | 火星坐标系（GCJ-02）的 Web Mercator 切片方案，用于高德/Google 中国区 |
| `BD09TilingScheme` | 百度坐标系（BD-09）的切片方案，用于百度地图 |
| `BD09Projection` | BD-09 投影算法实现（墨卡托 ↔ 经纬度双向转换） |
| `CustomGeographicTilingScheme` | 自定义经纬度网格切片方案，支持自定义原点和分辨率 |
| `CustomMercatorTilingScheme` | 自定义墨卡托切片方案，支持自定义原点和分辨率 |

### 1.2 解决的问题

- **多源影像统一接入**：中国国内地图服务商（高德、百度、天地图、腾讯）瓦片 URL 格式各异、坐标系不同、子域名策略不同；本模块将每个厂商封装为一个独立的 Provider 类，继承自 `Cesium.UrlTemplateImageryProvider`，对外暴露一致的 `options` 接口。
- **中国标准坐标系的 Cesium 适配**：Cesium 原生只支持 WGS-84 和 Web Mercator，而高德/Google 中国区使用 GCJ-02，百度使用 BD-09。GCJ02TilingScheme 和 BD09TilingScheme 通过重写 project/unproject 方法，注入 `CoordTransform` 坐标变换，实现了非 WGS-84 坐标系的瓦片加载。
- **地形接入的工厂化封装**：不同地形服务有各自的 Provider 类和初始化方式（`fromUrl` / `new`），`TerrainFactory` 通过统一工厂方法消除差异。
- **支持自定义非标准切片方案**：`CustomGeographicTilingScheme` 和 `CustomMercatorTilingScheme` 允许用户指定原点（origin）、缩放偏移（zoomOffset）、瓦片大小（tileSize）和分辨率数组，适用于私有瓦片服务或离线瓦片。

### 1.3 范围

| 领域 | 范围 |
|------|------|
| 影像 Provider 封装 | AMap、Baidu、GeoVis、Google、Tdt（天地图）、Tencent 共 6 个自定义 Provider |
| 标准影像服务 | ArcGIS、Bing、OSM、WMS、WMTS、TMS、XYZ、SingleTile、Mapbox(style)、Google2D、Grid、Coord 共 12 种 Cesium 原生 Provider |
| 地形 Provider 封装 | Ellipsoid（无地形）、Url（Cesium 标准地形）、Google、ArcGIS、VR 共 5 种 |
| 坐标系切片方案 | GCJ02TilingScheme、BD09TilingScheme、CustomGeographicTilingScheme、CustomMercatorTilingScheme、BD09Projection |
| 工厂路由 | ImageryLayerFactory.createImageryLayer(type, options)、TerrainFactory.createTerrain(type, options) |

### 1.4 不在本模块范围内的功能

- 图层生命周期管理（add/remove/show/hide）归 Layer 模块（002-layer-system）及 Viewer 管理
- 基础底图切换器（BaseLayerPicker）归 Viewer 模块
- 坐标变换数学工具（WGS84 ↔ GCJ02 ↔ BD09 变换）归 Transform 模块（001-core-viewer）

---

## 2. User Stories

### US-008-001: 接入高德地图影像
As a developer, I can 通过 `ImageryLayerFactory.createAMapImageryLayer(options)` 或 `createImageryLayer(ImageryType.AMAP, options)` 创建高德地图影像图层，MUST 支持 `style` 参数切换影像/电子/注记样式。

### US-008-002: 接入百度地图影像
As a developer, I can 创建百度地图影像图层，MUST 支持 BD-09 和 WGS-84 两种坐标系模式（通过 `crs` 参数切换），SHOULD 支持影像/矢量/自定义/交通四种瓦片样式。

### US-008-003: 接入天地图影像
As a developer, I can 创建天地图影像图层，MUST 传入 `key` 参数（开发者令牌），MUST 支持 `style` 参数切换矢量/影像/地形等瓦片类型。

### US-008-004: 接入腾讯地图影像
As a developer, I can 创建腾讯地图影像图层，MUST 支持影像和电子两种瓦片样式。

### US-008-005: 接入 Google 地图影像
As a developer, I can 创建 Google 地图影像图层，MUST 支持影像/电子/注记/地形四种瓦片样式，SHOULD 支持 `crs` 参数切换 WGS-84（实际使用 GCJ-02 投影）。

### US-008-006: 接入 GeoVis 影像
As a developer, I can 创建 GeoVis Earth 影像图层，MUST 支持 `style` 和 `key` 参数，SHOULD 支持瓦片格式配置。

### US-008-007: 接入标准影像服务
As a developer, I can 创建 ArcGIS、Bing、OSM、Mapbox（含 Style）、WMS、WMTS、TMS、XYZ、SingleTile、Grid、Coord、Google2D 等 12 种标准影像服务图层，MUST 与 Cesium 原生 API 保持一致的 options 接口。

### US-008-008: 基于类型路由创建影像
As a developer, I can 通过 `ImageryLayerFactory.createImageryLayer(type, options)` 传入 ImageryType 枚举值自动路由到对应的工厂方法，SHOULD 减少样板代码。

### US-008-009: 配置地形高程
As a developer, I can 通过 `TerrainFactory.createTerrain(type, options)` 创建五种地形 Provider（None、XYZ、Google、ArcGIS、VR），MUST 支持 Cesium 标准地形（`fromUrl`）和 ArcGIS/Google 等企业地形。

### US-008-010: 使用中国本地坐标系
As a developer, I can 在创建高德/Google 影像时指定 `crs: 'WGS84'`，MUST 自动应用 GCJ02TilingScheme 使得瓦片在中国区域正确对齐。创建百度影像时指定 `crs: 'WGS84'`，MUST 应用 BD09TilingScheme。

### US-008-011: 自定义非标准切片方案
As a developer, I can 使用 `CustomGeographicTilingScheme` 或 `CustomMercatorTilingScheme` 接入私有瓦片服务，MUST 支持自定义原点、缩放偏移、瓦片大小和分辨率数组。

---

## 3. Functional Requirements

### 3.1 命名约定

本文档使用 RFC 2119 关键字：MUST（必须）、MUST NOT（禁止）、SHOULD（应该）、SHOULD NOT（不应）、MAY（可以）。

### 3.2 影像工厂要求

#### FR-008-001: ImageryLayerFactory 架构

`ImageryLayerFactory` MUST 是一个静态工厂类，所有方法均为 `static`。MUST 提供以下 API：

```
static createAMapImageryLayer(options)     -> Promise<AMapImageryProvider>
static createBaiduImageryLayer(options)    -> Promise<BaiduImageryProvider>
static createGeoVisImageryLayer(options)   -> Promise<GeoVisImageryProvider>
static createGoogleImageryLayer(options)   -> Promise<GoogleImageryProvider>
static createTdtImageryLayer(options)      -> Promise<TdtImageryProvider>
static createTencentImageryLayer(options)  -> Promise<TencentImageryProvider>
static createArcGisImageryLayer(options)   -> Promise<ArcGisMapServerImageryProvider>
static createBingImageryLayer(options)     -> Promise<BingMapsImageryProvider>
static createOSMImageryLayer(options)      -> Promise<OpenStreetMapImageryProvider>
static createTMSImageryLayer(options)      -> Promise<TileMapServiceImageryProvider>
static createGridImageryLayer(options)     -> Promise<GridImageryProvider>
static createGoogle2DImageryLayer(options) -> Promise<Google2DImageryProvider>
static createMapboxImageryLayer(options)   -> Promise<MapboxImageryProvider>
static createMapboxStyleImageryLayer(options) -> Promise<MapboxStyleImageryProvider>
static createSingleTileImageryLayer(options)  -> Promise<SingleTileImageryProvider>
static createCoordImageryLayer(options)    -> Promise<TileCoordinatesImageryProvider>
static createXYZImageryLayer(options)      -> Promise<UrlTemplateImageryProvider>
static createWMSImageryLayer(options)      -> Promise<WebMapServiceImageryProvider>
static createWMTSImageryLayer(options)     -> Promise<WebMapTileServiceImageryProvider>
static createImageryLayer(type, options)   -> Promise<ImageryProvider>
```

#### FR-008-002: 类型路由工厂

`ImageryLayerFactory.createImageryLayer(type, options)` MUST 根据 `ImageryType` 枚举值路由到对应的工厂方法。MUST 支持以下类型映射：

| ImageryType 值   | 路由目标                         |
|------------------|----------------------------------|
| `AMAP`           | `createAMapImageryLayer`         |
| `BAIDU`          | `createBaiduImageryLayer`        |
| `GEO_VIS`        | `createGeoVisImageryLayer`       |
| `GOOGLE`         | `createGoogleImageryLayer`       |
| `TDT`            | `createTdtImageryLayer`          |
| `TENCENT`        | `createTencentImageryLayer`      |
| `ARCGIS`         | `createArcGisImageryLayer`       |
| `BING`           | `createBingImageryLayer`         |
| `OSM`            | `createOSMImageryLayer`          |
| `SINGLE_TILE`    | `createSingleTileImageryLayer`   |
| `TMS`            | `createTMSImageryLayer`          |
| `WMS`            | `createWMSImageryLayer`          |
| `WMTS`           | `createWMTSImageryLayer`         |
| `XYZ`            | `createXYZImageryLayer`          |
| `COORD`          | `createCoordImageryLayer`        |
| `GRID`           | `createGridImageryLayer`         |
| `GOOGLE_2D`      | `createGoogle2DImageryLayer`     |
| `MAPBOX`         | `createMapboxImageryLayer`       |
| `MAPBOX_STYLE`   | `createMapboxStyleImageryLayer`  |

#### FR-008-003: ImageryType 枚举

`ImageryType` MUST 是一个枚举对象，定义以下常量：

| 常量           | 字符串值          |
|----------------|-------------------|
| `ARCGIS`       | `'arcgis'`        |
| `BING`         | `'bing'`          |
| `COORD`        | `'coord'`         |
| `GRID`         | `'grid'`          |
| `GOOGLE_2D`    | `'google_2d'`     |
| `OSM`          | `'osm'`           |
| `MAPBOX`       | `'mapbox'`        |
| `MAPBOX_STYLE` | `'mapbox_style'`  |
| `SINGLE_TILE`  | `'single_tile'`   |
| `TMS`          | `'tms'`           |
| `WMS`          | `'wms'`           |
| `WMTS`         | `'wmts'`          |
| `XYZ`          | `'xyz'`           |

每个自定义 Provider 文件 MUST 额外向 `ImageryType` 注入自身类型：

| Provider              | 注入常量   | 字符串值       |
|-----------------------|------------|----------------|
| `AMapImageryProvider` | `AMAP`     | `'amap'`       |
| `BaiduImageryProvider`| `BAIDU`    | `'baidu'`      |
| `GeoVisImageryProvider`| `GEO_VIS` | `'geoVis'`     |
| `GoogleImageryProvider`| `GOOGLE`  | `'google'`     |
| `TdtImageryProvider`  | `TDT`      | `'tdt'`        |
| `TencentImageryProvider`| `TENCENT` | `'tencent'`    |

#### FR-008-004: 自定义影像 Provider 要求

每个自定义影像 Provider MUST 继承 `Cesium.UrlTemplateImageryProvider`，MUST 在构造函数中完成 URL 拼接和参数注入，MUST 支持 `options.protocol` 前缀协议。

##### FR-008-004a: AMapImageryProvider

MUST 支持三种样式通过 `options.style` 切换：

| style 值 | 说明     | URL 模板                                      |
|----------|----------|-----------------------------------------------|
| `'img'`  | 影像     | `//webst{s}.is.autonavi.com/appmaptile?style=6` |
| `'elec'` | 电子地图 | `//webrd{s}.is.autonavi.com/appmaptile?lang=zh_cn` |
| `'cva'`  | 注记     | `//webst{s}.is.autonavi.com/appmaptile?lang=zh_cn` |

MUST 支持通过 `options.crs === 'WGS84'` 启用 `GCJ02TilingScheme`。子域名默认 `['01','02','03','04']`。

##### FR-008-004b: BaiduImageryProvider

MUST 支持四种样式通过 `options.style` 切换：

| style 值    | 说明   | URL 模板                                              |
|-------------|--------|-------------------------------------------------------|
| `'img'`     | 影像   | `//shangetu{s}.map.bdimg.com/it/u=x={x};y={y};z={z}` |
| `'vec'`     | 矢量   | `//online{s}.map.bdimg.com/tile/?qt=tile&x={x}&y={y}&z={z}` |
| `'custom'`  | 自定义 | `//api{s}.map.bdimg.com/customimage/tile?`            |
| `'traffic'` | 交通   | `//its.map.baidu.com:8002/traffic/TrafficTileService` |

MUST 支持两种坐标系模式：
- `crs === 'WGS84'` -> 使用 `BD09TilingScheme`，瓦片坐标 `y` 取负值
- 其他 -> 使用 `WebMercatorTilingScheme`，瓦片坐标偏移 `(x - xTiles/2, yTiles/2 - y - 1)`

MUST 重写 `requestImage(x, y, level)` 方法实现自定义瓦片坐标计算。MUST 限制 `maximumLevel` 为 18。

##### FR-008-004c: GoogleImageryProvider

MUST 支持五种样式通过 `options.style` 切换：

| style 值    | 说明     | URL 模板                                              |
|-------------|----------|-------------------------------------------------------|
| `'img'`     | 影像     | `//gac-geo.googlecnapps.cn/maps/vt?lyrs=s`           |
| `'elec'`    | 电子地图 | `//gac-geo.googlecnapps.cn/maps/vt?lyrs=m`           |
| `'cva'`     | 注记     | `//gac-geo.googlecnapps.cn/maps/vt?lyrs=h`           |
| `'ter'`     | 地形     | `//gac-geo.googlecnapps.cn/maps/vt?lyrs=t@131,r`     |
| `'img_cva'` | 影像+注记| `//gac-geo.googlecnapps.cn/maps/vt?lyrs=y`           |

MUST 支持通过 `options.crs === 'WGS84'` 启用 `GCJ02TilingScheme`。所有瓦片均通过 Google 中国域名（`googlecnapps.cn`）访问。

##### FR-008-004d: TdtImageryProvider

MUST 从 `options.key` 读取天地图开发者令牌。MUST 用 `{style}` 占位符替换 `options.style`（默认 `'vec'`）。MUST 使用 8 个子域名 `['0','1','2','3','4','5','6','7']`。MUST 限制 `maximumLevel` 为 18。URL 模板格式：

```
//t{s}.tianditu.gov.cn/DataServer?T={style}_w&x={x}&y={y}&l={z}&tk={key}
```

##### FR-008-004e: TencentImageryProvider

MUST 支持两种样式：

| style 值 | 说明   | URL 模板                                             |
|----------|--------|------------------------------------------------------|
| `'img'`  | 影像   | `//p{s}.map.gtimg.com/sateTiles/{z}/{sx}/{sy}/{x}_{reverseY}.jpg` |
| `'elec'` | 电子地图 | `//rt{s}.map.gtimg.com/tile?z={z}&x={x}&y={reverseY}` |

影像模式下 MUST 通过 `customTags` 注入 `sx`（`x >> 4`）和 `sy`（`((1 << level) - y) >> 4`）自定义标签。子域名默认 `['1','2','3']`。

##### FR-008-004f: GeoVisImageryProvider

MUST 支持通过 `options.style`（默认 `'vec'`）、`options.format`（默认 `'png'`）、`options.key` 配置。URL 模板：

```
//tiles{s}.geovisearth.com/base/v1/{style}/{z}/{x}/{y}?format={format}&tmsIds=w&token={key}
```

子域名默认 `['1','2','3']`。

### 3.3 地形工厂要求

#### FR-008-005: TerrainFactory 架构

`TerrainFactory` MUST 是一个静态工厂类。MUST 提供以下 API：

```
static createEllipsoidTerrain(options) -> Promise<EllipsoidTerrainProvider>
static createUrlTerrain(options)       -> Promise<CesiumTerrainProvider>
static createGoogleTerrain(options)    -> Promise<GoogleEarthEnterpriseTerrainProvider>
static createArcgisTerrain(options)    -> Promise<ArcGISTiledElevationTerrainProvider>
static createVRTerrain(options)        -> Promise<VRTheWorldTerrainProvider>
static createTerrain(type, options)    -> Promise<TerrainProvider>
```

#### FR-008-006: 地形类型路由

`TerrainFactory.createTerrain(type, options)` MUST 根据 `TerrainType` 枚举值路由：

| TerrainType  | 路由目标                       | Cesium 类                                |
|--------------|-------------------------------|------------------------------------------|
| `NONE`       | `createEllipsoidTerrain`      | `EllipsoidTerrainProvider`               |
| `XYZ`        | `createUrlTerrain`            | `CesiumTerrainProvider.fromUrl()`        |
| `GOOGLE`     | `createGoogleTerrain`         | `GoogleEarthEnterpriseTerrainProvider.fromUrl()` |
| `ARCGIS`     | `createArcgisTerrain`         | `ArcGISTiledElevationTerrainProvider.fromUrl()` |
| `VR`         | `createVRTerrain`             | `VRTheWorldTerrainProvider.fromUrl()`    |

#### FR-008-007: TerrainType 枚举

`TerrainType` MUST 是一个枚举对象：

| 常量     | 字符串值    |
|----------|-------------|
| `NONE`   | `'none'`    |
| `XYZ`    | `'xyz'`     |
| `ARCGIS` | `'arcgis'`  |
| `GOOGLE` | `'google'`  |
| `VR`     | `'vr'`      |

### 3.4 TilingScheme 要求

#### FR-008-008: GCJ02TilingScheme

MUST 继承 `Cesium.WebMercatorTilingScheme`。MUST 重写 `_projection.project` 和 `_projection.unproject` 方法，在 WGS-84 <-> 墨卡托的转换链中插入 `CoordTransform.WGS84ToGCJ02` / `GCJ02ToWGS84` 变换。适用于高德地图和 Google 中国区域瓦片。

#### FR-008-009: BD09TilingScheme

MUST 继承 `Cesium.WebMercatorTilingScheme`。MUST 在 project 中执行 `WGS84 -> GCJ02 -> BD09 -> BD09Projection.lngLatToPoint` 链式变换，在 unproject 中执行 `BD09Projection.mercatorToLngLat -> BD09->GCJ02 -> GCJ02->WGS84` 逆变换。MUST 使用 `BD09Projection` 进行 BD-09 投影计算。MUST 实现 `tileXYToNativeRectangle` 和 `positionToTileXY` 方法，基于 `resolutions` 分辨率数组计算瓦片范围。

#### FR-008-010: BD09Projection

MUST 实现 BD-09 坐标系的墨卡托投影。MUST 提供以下核心方法：

| 方法              | 说明                                 |
|-------------------|--------------------------------------|
| `convertMC2LL`    | 平面墨卡托坐标 -> 经纬度              |
| `convertLL2MC`    | 经纬度 -> 平面墨卡托坐标              |
| `convertor`       | 分段多项式投影转换内核                |
| `getDistanceByMC` | 基于墨卡托坐标的两点距离计算           |
| `getDistanceByLL` | 基于经纬度的两点距离计算               |

MUST 使用分段逼近算法，6 个纬度带分别对应不同的投影参数。MUST 支持 `isWgs84` 开关在该算法与标准 Web Mercator 之间切换。

#### FR-008-011: CustomGeographicTilingScheme

MUST 继承 `Cesium.GeographicTilingScheme`。MUST 支持以下自定义参数：

| 参数          | 默认值                     | 说明               |
|---------------|----------------------------|--------------------|
| `origin`      | `[-180, 90]`               | 切片原点（经纬度） |
| `zoomOffset`  | `0`                        | 缩放级别偏移       |
| `tileSize`    | `256`                      | 瓦片像素大小       |
| `resolutions` | `[]`                       | 分辨率数组         |

MUST 重写 `tileXYToRectangle` 和 `positionToTileXY`。当分辨率数组未配置时，MUST 返回 `Rectangle.MAX_VALUE`。

#### FR-008-012: CustomMercatorTilingScheme

MUST 继承 `Cesium.WebMercatorTilingScheme`。MUST 支持以下自定义参数：

| 参数          | 默认值                               | 说明               |
|---------------|--------------------------------------|--------------------|
| `origin`      | `[-20037508.3427892, 20037508.3427892]` | 切片原点（墨卡托米） |
| `zoomOffset`  | `0`                                  | 缩放级别偏移       |
| `tileSize`    | `256`                                | 瓦片像素大小       |
| `resolutions` | `[]`                                 | 分辨率数组         |

MUST 重写 `tileXYToNativeRectangle` 和 `positionToTileXY`。当 `x` 或 `y` 为负数时 MUST 返回 `Rectangle.MAX_VALUE`。

### 3.5 模块导出要求

#### FR-008-013: 公共 API 导出

`src/modules/imagery/index.js` MUST 导出：

```
ImageryType
ImageryLayerFactory
CustomGeographicTilingScheme
CustomMercatorTilingScheme
```

`src/modules/terrain/index.js` MUST 导出：

```
TerrainType
TerrainFactory
```

`src/modules/index.js` MUST 通过 `export * from './imagery'` 和 `export * from './terrain'` 重新导出。

#### FR-008-014: Provider 内部类型注入

每个自定义 Provider 文件 MUST 在执行时向 `ImageryType` 注入自身类型常量（如 `ImageryType.AMAP = 'amap'`），SHOULD 在文件底部以副作用方式完成注入。

---

## 4. 关键实体

### 4.1 ImageryType（影像类型枚举）

| 属性           | 类型     | 说明                              |
|---------------|----------|-----------------------------------|
| `ARCGIS`      | `string` | ArcGIS MapServer                  |
| `BING`        | `string` | Bing Maps                         |
| `COORD`       | `string` | 瓦片坐标调试图层                   |
| `GRID`        | `string` | 网格参考图层                       |
| `GOOGLE_2D`   | `string` | Google 2D 地图                    |
| `OSM`         | `string` | OpenStreetMap                     |
| `MAPBOX`      | `string` | Mapbox                            |
| `MAPBOX_STYLE`| `string` | Mapbox Style                      |
| `SINGLE_TILE` | `string` | 单张图片图层                       |
| `TMS`         | `string` | TMS 瓦片服务                       |
| `WMS`         | `string` | WMS 服务                          |
| `WMTS`        | `string` | WMTS 服务                         |
| `XYZ`         | `string` | XYZ 瓦片模板                       |
| `AMAP`        | `string` | 高德地图（Provider 注入）           |
| `BAIDU`       | `string` | 百度地图（Provider 注入）           |
| `GEO_VIS`     | `string` | GeoVis Earth（Provider 注入）       |
| `GOOGLE`      | `string` | Google 地图（Provider 注入）        |
| `TDT`         | `string` | 天地图（Provider 注入）             |
| `TENCENT`     | `string` | 腾讯地图（Provider 注入）           |

### 4.2 TerrainType（地形类型枚举）

| 属性     | 类型     | 说明                     |
|----------|----------|--------------------------|
| `NONE`   | `string` | 无地形（椭球体表面）      |
| `XYZ`    | `string` | Cesium 标准地形服务       |
| `ARCGIS` | `string` | ArcGIS 地形高程服务       |
| `GOOGLE` | `string` | Google Earth 企业地形     |
| `VR`     | `string` | VR 地形服务               |

### 4.3 TilingScheme（切片方案）

| 实体                        | 基类                               | 坐标系        | 核心能力                       |
|-----------------------------|-------------------------------------|---------------|-------------------------------|
| `GCJ02TilingScheme`         | `WebMercatorTilingScheme`           | GCJ-02 -> Mercator | project/unproject 注入 CoordTransform |
| `BD09TilingScheme`          | `WebMercatorTilingScheme`           | BD-09 -> Mercator | 完整 PP 链 + resolutions 驱动 |
| `CustomGeographicTilingScheme`| `GeographicTilingScheme`          | Geographic    | 自定义 origin/zoomOffset/tileSize/resolutions |
| `CustomMercatorTilingScheme`| `WebMercatorTilingScheme`           | Mercator      | 自定义 origin/zoomOffset/tileSize/resolutions |

### 4.4 Projection（投影）

| 实体              | 说明                           | 核心算法                       |
|-------------------|--------------------------------|-------------------------------|
| `BD09Projection`  | BD-09 墨卡托投影               | 6 段多项式逼近，LL <-> MC 双向   |

---

## 5. Acceptance Scenarios

### AS-008-001: 创建高德影像图层

```
Given: ImageryLayerFactory.createAMapImageryLayer({ style: 'img' })
When: Promise resolved
Then: 返回 AMapImageryProvider 实例，url 包含 webst{s}.is.autonavi.com/appmaptile?style=6
```

### AS-008-002: 创建百度影像图层（BD-09）

```
Given: ImageryLayerFactory.createBaiduImageryLayer({ style: 'vec' })
When: Promise resolved
Then: 返回 BaiduImageryProvider 实例，tilingScheme 为 WebMercatorTilingScheme
```

### AS-008-003: 创建百度影像图层（WGS-84）

```
Given: ImageryLayerFactory.createBaiduImageryLayer({ style: 'vec', crs: 'WGS84' })
When: Promise resolved
Then: tilingScheme 为 BD09TilingScheme，requestImage 时 y 取负值
```

### AS-008-004: 创建天地图影像图层

```
Given: ImageryLayerFactory.createTdtImageryLayer({ style: 'vec', key: 'my-token' })
When: Promise resolved
Then: 返回 TdtImageryProvider 实例，url 包含 DataServer?T=vec_w&tk=my-token
```

### AS-008-005: 创建腾讯影像图层

```
Given: ImageryLayerFactory.createTencentImageryLayer({ style: 'img' })
When: Promise resolved
Then: url 包含 map.gtimg.com/sateTiles/{z}/{sx}/{sy}/{x}_{reverseY}.jpg
       customTags 包含 sx 和 sy 计算函数
```

### AS-008-006: 创建 Google 影像图层（GCJ-02）

```
Given: ImageryLayerFactory.createGoogleImageryLayer({ style: 'elec', crs: 'WGS84' })
When: Promise resolved
Then: tilingScheme 为 GCJ02TilingScheme
```

### AS-008-007: 创建 GeoVis 影像图层

```
Given: ImageryLayerFactory.createGeoVisImageryLayer({ style: 'vec', key: 'my-key' })
When: Promise resolved
Then: url 包含 tiles{s}.geovisearth.com/base/v1/vec/{z}/{x}/{y}?format=png&tmsIds=w&token=my-key
```

### AS-008-008: 类型路由创建影像

```
Given: ImageryLayerFactory.createImageryLayer(ImageryType.AMAP, { style: 'img' })
When: Promise resolved
Then: 返回 AMapImageryProvider 实例（结果与 AS-008-001 一致）
```

### AS-008-009: 创建 Cesium 标准地形

```
Given: TerrainFactory.createUrlTerrain({ url: 'https://example.com/terrain' })
When: Promise resolved
Then: 返回 CesiumTerrainProvider 实例
```

### AS-008-010: 创建无地形

```
Given: TerrainFactory.createEllipsoidTerrain()
When: Promise resolved
Then: 返回 EllipsoidTerrainProvider 实例
```

### AS-008-011: 地形类型路由

```
Given: TerrainFactory.createTerrain(TerrainType.ARCGIS, { url: 'https://elevation.arcgis.com/arcgis/rest/services' })
When: Promise resolved
Then: 返回 ArcGISTiledElevationTerrainProvider 实例
```

### AS-008-012: GCJ02TilingScheme 坐标变换

```
Given: 投影一个 WGS-84 坐标 (116.4, 39.9) 通过 GCJ02TilingScheme
When: project 被调用
Then: 结果坐标经过 WGS84->GCJ02 偏移，与标准 Web Mercator 投影结果不同
```

### AS-008-013: BD09TilingScheme 瓦片计算

```
Given: BD09TilingScheme 初始化为 resolutions 长度 19
When: tileXYToNativeRectangle(0, 0, 0, result)
Then: west = 0, south = -resolution[0], east = resolution[0], north = 0
```

### AS-008-014: 自定义切片方案

```
Given: new CustomMercatorTilingScheme({ origin: [0, 0], tileSize: 512, resolutions: [1, 0.5, 0.25] })
When: tileXYToNativeRectangle(0, 0, 0)
Then: west = 0, south = -512, east = 512, north = 0
```

---

## 6. 依赖关系

| 依赖模块                | 依赖内容                         | 方向       |
|-------------------------|----------------------------------|------------|
| 001-core-viewer (libs)  | `Cesium` 核心库                  | 强依赖     |
| 001-core-viewer (transform)| `CoordTransform` 坐标变换工具  | 强依赖     |
| 002-layer-system        | Layer 管理（使用本模块的 Provider）| 被依赖     |

---

## 7. 术语表

| 术语           | 英文对照                  | 说明                                        |
|----------------|---------------------------|---------------------------------------------|
| 影像图层       | Imagery Layer             | 覆盖在地球表面的瓦片地图                      |
| 地形高程       | Terrain / Elevation       | 地形起伏数据，用于三维地表渲染                |
| 瓦片           | Tile                      | 影像/地形数据的最小请求单元                   |
| 切片方案       | TilingScheme              | 定义瓦片如何剖分地球表面的规则                |
| 投影           | Projection                | 地球椭球面到平面坐标系的数学映射              |
| Provider       | ImageryProvider / TerrainProvider | 提供瓦片数据的 Cesium 接口            |
| 火星坐标系     | GCJ-02                    | 中国国家标准加密坐标系                        |
| 百度坐标系     | BD-09                     | 百度在 GCJ-02 基础上二次加密的坐标系          |
| 工厂模式       | Factory Pattern           | 通过静态方法创建对象实例的设计模式            |
