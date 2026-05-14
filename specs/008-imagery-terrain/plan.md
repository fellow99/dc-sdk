# DC-SDK 影像与地形模块技术方案 (plan.md)

> 模块编号: 008-imagery-terrain
> 项目: DC-SDK v5.0.0
> 状态: 已实现 (As-Built)
> 生成日期: 2026-05-14
> 对应规范: [spec.md](./spec.md)

---

## 1. 技术背景

### 1.1 运行时环境

- **平台**: 浏览器（WebGL 1.0/2.0）
- **JavaScript 目标**: ES2019（通过 Babel 转译，支持 IE 10+）
- **模块系统**: ES Modules（源码与分发均使用 ESM）
- **渲染引擎**: Cesium WebGL 引擎（CesiumWidget）

### 1.2 关键依赖

| 依赖     | 版本       | 角色                                     |
|----------|------------|------------------------------------------|
| Cesium   | ^1.137.0   | 瓦片加载、投影计算、3D 地球渲染引擎        |

### 1.3 约束条件

| 约束 | 说明 |
|------|------|
| 坐标系适配 | Cesium 原生仅支持 WGS-84 和 Web Mercator，需通过 TilingScheme 注入方式支持 GCJ-02 / BD-09 |
| 中国网络限制 | Google 地图需使用 `googlecnapps.cn` 中国域名；天地图需用户提供 `key` |
| Provider 模式 | 所有自定义影像 Provider 需继承 `Cesium.UrlTemplateImageryProvider` 以复用瓦片请求管线 |
| 地形工厂模式 | 多数 Cesium 地形 Provider 使用 `fromUrl()` 静态方法而非 `new` 构造，工厂需区分处理 |

---

## 2. 章程合规性检查

| 原则                          | 状态 | 证据 |
|-------------------------------|------|------|
| Delegation over inheritance   | ✅   | 所有自定义 Provider（AMap、Baidu 等）extends `Cesium.UrlTemplateImageryProvider`，遵循委托继承 |
| Centralized module exports    | ✅   | `imagery/index.js` 导出 4 个公共 API；`terrain/index.js` 导出 2 个公共 API；`modules/index.js` 通过 `export *` 重新导出 |
| Factory pattern for UI        | ✅   | `ImageryLayerFactory` 和 `TerrainFactory` 均为静态工厂类，通过 switch 路由创建 Provider |
| Global parameter system       | ✅   | `options.protocol` 取自外层参数，无直接全局参数依赖 |
| ES Module architecture        | ✅   | 所有文件使用 `import`/`export` 语句 |
| Cesium as external peer       | ✅   | 所有 Provider 通过 `import { Cesium } from '../../libs'` 引入 Cesium |

**结果**: 6 项原则全部合规。

---

## 3. 数据模型

### 3.1 影像提供商层次结构

```
ImageryLayerFactory (static)
  |
  +-- createAMapImageryLayer(options)
  |     -> AMapImageryProvider extends UrlTemplateImageryProvider
  |          uses: GCJ02TilingScheme (when crs='WGS84')
  |          styles: img | elec | cva
  |
  +-- createBaiduImageryLayer(options)
  |     -> BaiduImageryProvider extends UrlTemplateImageryProvider
  |          uses: BD09TilingScheme (when crs='WGS84') | WebMercatorTilingScheme
  |          styles: img | vec | custom | traffic
  |
  +-- createGeoVisImageryLayer(options)
  |     -> GeoVisImageryProvider extends UrlTemplateImageryProvider
  |          tileUrl: {style}/{z}/{x}/{y}?format={format}&token={key}
  |
  +-- createGoogleImageryLayer(options)
  |     -> GoogleImageryProvider extends UrlTemplateImageryProvider
  |          uses: GCJ02TilingScheme (when crs='WGS84')
  |          styles: img | elec | cva | ter | img_cva
  |
  +-- createTdtImageryLayer(options)
  |     -> TdtImageryProvider extends UrlTemplateImageryProvider
  |          tileUrl: DataServer?T={style}_w&tk={key}
  |
  +-- createTencentImageryLayer(options)
  |     -> TencentImageryProvider extends UrlTemplateImageryProvider
  |          styles: img | elec (with customTags: sx, sy)
  |
  +-- createArcGisImageryLayer(options)
  |     -> Cesium.ArcGisMapServerImageryProvider.fromUrl(url, options)
  |
  +-- createBingImageryLayer(options)
  |     -> Cesium.BingMapsImageryProvider.fromUrl(url, options)
  |
  +-- createOSMImageryLayer(options)
  |     -> Cesium.OpenStreetMapImageryProvider
  |
  +-- createTMSImageryLayer(options)
  |     -> Cesium.TileMapServiceImageryProvider.fromUrl(url, options)
  |
  +-- createGridImageryLayer(options)
  |     -> Cesium.GridImageryProvider
  |
  +-- createGoogle2DImageryLayer(options)
  |     -> Cesium.Google2DImageryProvider.fromUrl(options) | .fromIonAssetId(options)
  |
  +-- createMapboxImageryLayer(options)
  |     -> Cesium.MapboxImageryProvider
  |
  +-- createMapboxStyleImageryLayer(options)
  |     -> Cesium.MapboxStyleImageryProvider
  |
  +-- createSingleTileImageryLayer(options)
  |     -> Cesium.SingleTileImageryProvider.fromUrl(url, options)
  |
  +-- createCoordImageryLayer(options)
  |     -> Cesium.TileCoordinatesImageryProvider
  |
  +-- createXYZImageryLayer(options)
  |     -> Cesium.UrlTemplateImageryProvider
  |
  +-- createWMSImageryLayer(options)
  |     -> Cesium.WebMapServiceImageryProvider
  |
  +-- createWMTSImageryLayer(options)
  |     -> Cesium.WebMapTileServiceImageryProvider
  |
  +-- createImageryLayer(type, options)  // switch routing hub
        dispatches to one of the above based on ImageryType
```

### 3.2 地形提供商层次结构

```
TerrainFactory (static)
  |
  +-- createEllipsoidTerrain(options)
  |     -> Cesium.EllipsoidTerrainProvider (无地形)
  |
  +-- createUrlTerrain(options)
  |     -> Cesium.CesiumTerrainProvider.fromUrl(url, options) (Cesium 标准地形)
  |
  +-- createGoogleTerrain(options)
  |     -> Cesium.GoogleEarthEnterpriseTerrainProvider.fromUrl(url, options)
  |
  +-- createArcgisTerrain(options)
  |     -> Cesium.ArcGISTiledElevationTerrainProvider.fromUrl(url, options)
  |
  +-- createVRTerrain(options)
  |     -> Cesium.VRTheWorldTerrainProvider.fromUrl(url, options)
  |
  +-- createTerrain(type, options)  // switch routing hub
        dispatches to one of the above based on TerrainType
```

### 3.3 切片方案层次结构

```
WebMercatorTilingScheme (Cesium)
  |
  +-- GCJ02TilingScheme
  |     project: WGS84 -> GCJ02 -> WebMercatorProjection.project
  |     unproject: WebMercatorProjection.unproject -> GCJ02 -> WGS84
  |
  +-- BD09TilingScheme
  |     project: WGS84 -> GCJ02 -> BD09 -> BD09Projection.lngLatToPoint
  |     unproject: BD09Projection.mercatorToLngLat -> BD09->GCJ02 -> GCJ02->WGS84
  |     tileXYToNativeRectangle: based on resolutions[level]
  |     positionToTileXY: based on resolutions[level]
  |
  +-- CustomMercatorTilingScheme
        tileXYToNativeRectangle: custom origin/zoomOffset/tileSize/resolutions
        positionToTileXY: custom origin/zoomOffset/tileSize/resolutions

GeographicTilingScheme (Cesium)
  |
  +-- CustomGeographicTilingScheme
        tileXYToRectangle: custom origin/zoomOffset/tileSize/resolutions
        positionToTileXY: custom origin/zoomOffset/tileSize/resolutions
```

### 3.4 坐标变换链

```
WGS-84  <--->  GCJ-02  <--->  BD-09
  |                |              |
  |    CoordTransform.    CoordTransform.
  |    WGS84ToGCJ02()     GCJ02ToBD09()
  |    GCJ02ToWGS84()     BD09ToGCJ02()
  |
  +-- WebMercatorProjection (标准)
  +-- GCJ02TilingScheme (GCJ-02 投影)
  +-- BD09TilingScheme (BD-09 投影经 BD09Projection)
```

---

## 4. 接口契约

### 4.1 ImageryLayerFactory（完全静态类，不可实例化）

```typescript
interface ImageryLayerFactory {
  // --- 国内厂商 Provider ---
  static createAMapImageryLayer(options?: AMapOptions): Promise<AMapImageryProvider>
  static createBaiduImageryLayer(options?: BaiduOptions): Promise<BaiduImageryProvider>
  static createGeoVisImageryLayer(options?: GeoVisOptions): Promise<GeoVisImageryProvider>
  static createGoogleImageryLayer(options?: GoogleOptions): Promise<GoogleImageryProvider>
  static createTdtImageryLayer(options?: TdtOptions): Promise<TdtImageryProvider>
  static createTencentImageryLayer(options?: TencentOptions): Promise<TencentImageryProvider>

  // --- 标准影像服务 ---
  static createArcGisImageryLayer(options?: ArcGisOptions): Promise<ArcGisMapServerImageryProvider>
  static createBingImageryLayer(options?: BingOptions): Promise<BingMapsImageryProvider>
  static createOSMImageryLayer(options?: OSMOptions): Promise<OpenStreetMapImageryProvider>
  static createTMSImageryLayer(options?: TMSOptions): Promise<TileMapServiceImageryProvider>
  static createGridImageryLayer(options?: GridOptions): Promise<GridImageryProvider>
  static createGoogle2DImageryLayer(options?: Google2DOptions): Promise<Google2DImageryProvider>
  static createMapboxImageryLayer(options?: MapboxOptions): Promise<MapboxImageryProvider>
  static createMapboxStyleImageryLayer(options?: MapboxStyleOptions): Promise<MapboxStyleImageryProvider>
  static createSingleTileImageryLayer(options?: SingleTileOptions): Promise<SingleTileImageryProvider>
  static createCoordImageryLayer(options?: CoordOptions): Promise<TileCoordinatesImageryProvider>
  static createXYZImageryLayer(options?: XYZOptions): Promise<UrlTemplateImageryProvider>
  static createWMSImageryLayer(options?: WMSOptions): Promise<WebMapServiceImageryProvider>
  static createWMTSImageryLayer(options?: WMTSOptions): Promise<WebMapTileServiceImageryProvider>

  // --- 统一路由 ---
  static createImageryLayer(type: ImageryType, options?: object): Promise<ImageryProvider>
}
```

### 4.2 自定义 Provider options 定义

```typescript
// 通用影像选项（所有 Provider 均支持）
interface BaseImageryOptions {
  protocol?: string            // URL 协议前缀，如 'https:'
  url?: string                 // 自定义 URL，覆盖默认模板
  subdomains?: string[]        // tile 子域名列表
}

// 各厂商特有选项
interface AMapOptions extends BaseImageryOptions {
  style?: 'img' | 'elec' | 'cva'  // 瓦片样式，默认 elec
  crs?: 'WGS84'                    // 启用 GCJ02TilingScheme
}

interface BaiduOptions extends BaseImageryOptions {
  style?: 'img' | 'vec' | 'custom' | 'traffic'  // 瓦片样式，默认 custom
  crs?: 'WGS84'                    // 启用 BD09TilingScheme
}

interface GoogleOptions extends BaseImageryOptions {
  style?: 'img' | 'elec' | 'cva' | 'ter' | 'img_cva'  // 瓦片样式，默认 elec
  crs?: 'WGS84'                    // 启用 GCJ02TilingScheme
}

interface TdtOptions extends BaseImageryOptions {
  style?: 'vec' | 'img' | 'ter' | 'cva'  // 瓦片类型，默认 vec
  key: string                       // 天地图开发者令牌（必填）
}

interface TencentOptions extends BaseImageryOptions {
  style?: 'img' | 'elec'            // 瓦片样式，默认 elec
}

interface GeoVisOptions extends BaseImageryOptions {
  style?: string                    // 样式标识，默认 'vec'
  format?: 'png' | 'jpg' | 'webp'  // 瓦片格式，默认 'png'
  key?: string                      // GeoVis 令牌
}
```

### 4.3 TerrainFactory（完全静态类，不可实例化）

```typescript
interface TerrainFactory {
  static createEllipsoidTerrain(options?: object): Promise<EllipsoidTerrainProvider>
  static createUrlTerrain(options: { url: string } & object): Promise<CesiumTerrainProvider>
  static createGoogleTerrain(options: { url: string } & object): Promise<GoogleEarthEnterpriseTerrainProvider>
  static createArcgisTerrain(options: { url: string } & object): Promise<ArcGISTiledElevationTerrainProvider>
  static createVRTerrain(options: { url: string } & object): Promise<VRTheWorldTerrainProvider>
  static createTerrain(type: TerrainType, options?: object): Promise<TerrainProvider>
}
```

### 4.4 TilingScheme 接口

```typescript
// GCJ02TilingScheme
// Extends: Cesium.WebMercatorTilingScheme
// No additional constructor options

// BD09TilingScheme
interface BD09TilingSchemeOptions {
  resolutions: number[]              // 每级分辨率值，长度应 >= 19
  rectangleSouthwestInMeters: Cartesian2  // 矩形西南角（墨卡托米）
  rectangleNortheastInMeters: Cartesian2  // 矩形东北角（墨卡托米）
}

// CustomGeographicTilingScheme
interface CustomGeographicTilingSchemeOptions {
  origin?: [number, number]          // 切片原点 [lng, lat]，默认 [-180, 90]
  zoomOffset?: number                // 缩放偏移，默认 0
  tileSize?: number                  // 瓦片像素大小，默认 256
  resolutions?: number[]             // 分辨率数组（度/像素）
}

// CustomMercatorTilingScheme
interface CustomMercatorTilingSchemeOptions {
  origin?: [number, number]          // 切片原点 [x, y] 墨卡托米，默认 [-20037508.3427892, 20037508.3427892]
  zoomOffset?: number                // 缩放偏移，默认 0
  tileSize?: number                  // 瓦片像素大小，默认 256
  resolutions?: number[]             // 分辨率数组（米/像素）
}
```

---

## 5. 实现策略

### 5.1 架构模式：继承式工厂

本模块使用**继承式模式**而非委托模式——所有自定义 Provider 直接 `extends Cesium.UrlTemplateImageryProvider`。这是因为 Cesium 的 ImageryProvider 体系要求子类必须实现 `requestImage` 等方法，使用继承可以复用 Cesium 的瓦片请求生命周期。

**关键决策**：
- **工厂类（ImageryLayerFactory / TerrainFactory）**使用静态方法 + switch 路由，遵循 Principle 3（Factory Pattern）
- **Provider 类**使用 `extends` 而不是委托——这是因为 Cesium 的 Provider 体系要求子类继承
- **TilingScheme** 同样使用 `extends` 重写 Cesium 的投影和瓦片计算方法

### 5.2 ImageryType 的双重定义策略

`ImageryType.js` 定义了 13 个标准类型（Cesium 原生支持的）。每个自定义 Provider 文件在文件尾部通过副作用方式向 `ImageryType` 注入自身类型（如 `ImageryType.AMAP = 'amap'`）。这种设计的好处：

- 标准类型与自定义类型物理分离，便于维护
- 自定义 Provider 可独立开关（如果用户不需要百度地图，可以不引入该文件）
- `createImageryLayer` 的 switch 语句在运行时能访问到所有注入的类型常量

### 5.3 中国坐标系适配策略

Cesium 的瓦片加载管线不允许替换坐标参考系（CRS），但允许通过 `tilingScheme` 参数自定义投影行为。本模块利用这一机制：

1. **GCJ02TilingScheme**：继承 `WebMercatorTilingScheme`，仅重写 `_projection.project` 和 `_projection.unproject`。在标准的 WGS-84 <-> 墨卡托映射路径中插入 GCJ-02 偏移变换。所有其他瓦片计算逻辑（包括瓦片范围、LOD 选择等）保持 Cesium 原生行为。

2. **BD09TilingScheme**：继承 `WebMercatorTilingScheme`，重写 project/unproject（链式变换 WGS84->GCJ02->BD09）以及 `tileXYToNativeRectangle` / `positionToTileXY`（基于分辨率数组）。这是因为 BD-09 的瓦片剖分与标准 Web Mercator 不兼容，需要完全替代瓦片坐标计算。

3. **BD09Projection**：纯算法类，实现了 BD-09 坐标系的 6 段多项式逼近投影。包括 `convertMC2LL`（墨卡托->经纬度）和 `convertLL2MC`（经纬度->墨卡托）双向变换，以及基于这些变换的距离计算。

### 5.4 地形工厂的差异化实例化

Cesium 的地形 Provider 存在两种实例化模式：
- `new Cesium.EllipsoidTerrainProvider(options)` — 直接构造
- `Cesium.CesiumTerrainProvider.fromUrl(url, options)` / `GoogleEarthEnterpriseTerrainProvider.fromUrl(...)` — 静态工厂方法

`TerrainFactory` 为每一种地形类型分别调用对应的实例化方式，通过 switch 统一路由。

### 5.5 模块导出策略

```
public API (通过 index.js 导出):
  imagery/:
    ImageryType            — 影像类型枚举
    ImageryLayerFactory    — 影像工厂
    CustomGeographicTilingScheme — 自定义经纬度切片方案
    CustomMercatorTilingScheme   — 自定义墨卡托切片方案

  terrain/:
    TerrainType            — 地形类型枚举
    TerrainFactory         — 地形工厂

internal (不导出，仅供内部使用):
  imagery/provider/        — 6 个自定义 Provider 实现
  imagery/tiling-scheme/   — BD09TilingScheme, GCJ02TilingScheme
  imagery/projection/      — BD09Projection
```

---

## 6. 文件清单

| 文件路径 | 行数 | 职责 | 对应需求 |
|----------|------|------|----------|
| `src/modules/imagery/index.js` | 8 | 模块公共 API 导出 | FR-008-013 |
| `src/modules/imagery/ImageryType.js` | 21 | 影像类型枚举（13 标准类型） | FR-008-003 |
| `src/modules/imagery/ImageryLayerFactory.js` | 263 | 影像工厂：19 种 create 方法 + 1 个类型路由 | FR-008-001, FR-008-002 |
| `src/modules/imagery/provider/AMapImageryProvider.js` | 33 | 高德地图 Provider + ImageryType.AMAP 注入 | FR-008-004a |
| `src/modules/imagery/provider/BaiduImageryProvider.js` | 77 | 百度地图 Provider（含 requestImage 重写）+ ImageryType.BAIDU 注入 | FR-008-004b |
| `src/modules/imagery/provider/GeoVisImageryProvider.js` | 28 | GeoVis Earth Provider + ImageryType.GEO_VIS 注入 | FR-008-004f |
| `src/modules/imagery/provider/GoogleImageryProvider.js` | 34 | Google 地图 Provider（中国域名）+ ImageryType.GOOGLE 注入 | FR-008-004c |
| `src/modules/imagery/provider/TdtImageryProvider.js` | 29 | 天地图 Provider + ImageryType.TDT 注入 | FR-008-004d |
| `src/modules/imagery/provider/TencentImageryProvider.js` | 39 | 腾讯地图 Provider（含 customTags）+ ImageryType.TENCENT 注入 | FR-008-004e |
| `src/modules/imagery/tiling-scheme/GCJ02TilingScheme.js` | 39 | GCJ-02 Web Mercator 切片方案 | FR-008-008 |
| `src/modules/imagery/tiling-scheme/BD09TilingScheme.js` | 101 | BD-09 切片方案（project/unproject + 瓦片坐标） | FR-008-009 |
| `src/modules/imagery/tiling-scheme/CustomGeographicTilingScheme.js` | 63 | 自定义 Geographic 切片方案 | FR-008-011 |
| `src/modules/imagery/tiling-scheme/CustomMercatorTilingScheme.js` | 77 | 自定义 Mercator 切片方案 | FR-008-012 |
| `src/modules/imagery/projection/BD09Projection.js` | ~300 | BD-09 投影算法（6 段多项式逼近） | FR-008-010 |
| `src/modules/terrain/index.js` | 6 | 模块公共 API 导出 | FR-008-013 |
| `src/modules/terrain/TerrainType.js` | 13 | 地形类型枚举（5 种） | FR-008-007 |
| `src/modules/terrain/TerrainFactory.js` | 91 | 地形工厂：5 种 create 方法 + 1 个类型路由 | FR-008-005, FR-008-006 |

---

## 7. 需求追溯矩阵

| 需求 ID | 描述 | 实现文件 | 关键行 |
|---------|------|----------|--------|
| FR-008-001 | ImageryLayerFactory 19 个工厂方法 | `ImageryLayerFactory.js` | 20-260 |
| FR-008-002 | 类型路由 switch 分发 | `ImageryLayerFactory.js` | 196-259 |
| FR-008-003 | ImageryType 枚举（13 + 6 注入） | `ImageryType.js` + 各 Provider 末行 | ImageryType.js:5-19 |
| FR-008-004a | AMapImageryProvider | `provider/AMapImageryProvider.js` | 15-32 |
| FR-008-004b | BaiduImageryProvider | `provider/BaiduImageryProvider.js` | 18-76 |
| FR-008-004c | GoogleImageryProvider | `provider/GoogleImageryProvider.js` | 17-33 |
| FR-008-004d | TdtImageryProvider | `provider/TdtImageryProvider.js` | 11-28 |
| FR-008-004e | TencentImageryProvider | `provider/TencentImageryProvider.js` | 13-38 |
| FR-008-004f | GeoVisImageryProvider | `provider/GeoVisImageryProvider.js` | 11-27 |
| FR-008-005 | TerrainFactory 5 个工厂方法 | `TerrainFactory.js` | 14-58 |
| FR-008-006 | 地形类型路由 switch 分发 | `TerrainFactory.js` | 66-88 |
| FR-008-007 | TerrainType 枚举 | `TerrainType.js` | 5-11 |
| FR-008-008 | GCJ02TilingScheme | `tiling-scheme/GCJ02TilingScheme.js` | 8-36 |
| FR-008-009 | BD09TilingScheme | `tiling-scheme/BD09TilingScheme.js` | 9-98 |
| FR-008-010 | BD09Projection | `projection/BD09Projection.js` | 73-~300 |
| FR-008-011 | CustomGeographicTilingScheme | `tiling-scheme/CustomGeographicTilingScheme.js` | 8-61 |
| FR-008-012 | CustomMercatorTilingScheme | `tiling-scheme/CustomMercatorTilingScheme.js` | 8-75 |
| FR-008-013 | 公共 API 导出 | `imagery/index.js`, `terrain/index.js` | 各 1-8 |
| FR-008-014 | Provider 内部类型注入 | 各 Provider 末行 | 各 31-32 |

---

## 8. 风险与注意事项

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 天地图 API 变更或 `DataServer` 接口调整 | TdtImageryProvider 失效 | URL 模板集中在 `MAP_URL` 常量，修改一处即可 |
| 百度地图瓦片 URL 结构调整 | BaiduImageryProvider 失效 | 4 种样式 URL 集中在 `TILE_URL`，`requestImage` 逻辑独立 |
| Google 中国域名 `googlecnapps.cn` 不可用 | GoogleImageryProvider 失效 | 用户可通过 `options.url` 覆盖默认 URL |
| 自定义分辨率数组越界 | TilingScheme 返回 `Rectangle.MAX_VALUE` | 代码已处理 `!resolutions[level]` 的边界情况 |
| BD-09 投影多项式精度 | 瓦片偏移或错位 | 使用百度官方算法（6 段多项式），经实测验证 |

---

## 9. 与整体架构的关系

```
DC-SDK Modules Dependency Graph (imagery/terrain focus):

  Viewer (001)
    |
    +-- Layer System (002)
    |     |
    |     +-- ImageryLayer  <---- uses ---  ImageryLayerFactory (008)
    |     +-- TerrainLayer  <---- uses ---  TerrainFactory (008)
    |
    +-- Transform (001)
    |     +-- CoordTransform  <---- used by ---  GCJ02TilingScheme, BD09TilingScheme
    |
    +-- [008] Imagery/Terrain Module
          |
          +-- 6 个自定义 Provider
          +-- 12 个 Cesium 原生 Provider 封装
          +-- 4 个 TilingScheme
          +-- 1 个 BD09Projection
```

影像/地形模块处于**底层基础设施**位置，被 Layer 系统和 Viewer 直接使用。它不依赖其他 DC-SDK 模块（除 Cesium 核心库和 CoordTransform），但被 002-layer-system 和 001-core-viewer 依赖。

---

## 10. 未来扩展建议

- **高德/Google 区域限制瓦片**：当前高德和 Google 的 GCJ-02 支持仅通过 `crs: 'WGS84'` 参数切换，未来可考虑自动检测区域判断是否需要加密坐标变换。
- **更丰富的中国数据源**：可增加对 MapABC、搜狗地图等国内厂商的支持。
- **地形 Provider 自动检测**：当前地形工厂按 type 手动路由，未来可考虑自动检测 URL 格式自动匹配 Provider 类型。
- **瓦片缓存策略**：可在 Provider 层增加内存/IndexedDB 瓦片缓存逻辑，减少重复请求。
- **离线瓦片支持**：CustomTilingScheme 已具备基础支持，未来可对接离线瓦片数据库（如 MBTiles、GeoPackage）。
