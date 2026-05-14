# 011-interaction-tools — 实现计划

## 技术上下文

| 项目 | 详情 |
|------|------|
| 运行时环境 | 浏览器 (WebGL) |
| 核心依赖 | 001-core-viewer, 003-overlay-vector, cesium |
| 源目录 | `src/modules/plot/`, `measure/`, `geo-tools/` |

## Constitution 合规性检查

全部 PASS。

## 源文件清单

### 测量工具 (`src/modules/measure/`)

| 文件 | 用途 |
|------|------|
| `DistanceMeasure.js` | 距离测量 — 直线/多段折线 |
| `AreaMeasure.js` | 面积测量 — 多边形面积 |
| `HeightMeasure.js` | 高度测量 — 两点高程差 |
| `PolylineMeasure.js` | 多段折线测量 |
| `SurfaceAreaMeasure.js` | 地表面积测量 |

### 标绘工具 (`src/modules/plot/`)

| 文件 | 用途 |
|------|------|
| `Plot.js` | 交互式标绘工具类 |

### 地理工具 (`src/modules/geo-tools/`)

| 文件 | 用途 |
|------|------|
| `Buffer.js` | 缓冲区分析 |
| `Viewshed.js` | 可视域分析 |
| `Profile.js` | 剖面分析 |
| 其他分析工具 | GIS 空间分析 |

## 关键实现策略

### 测量流程

```
1. 用户激活测量工具
2. 监听 MouseEvent.LEFT_CLICK → 记录测量点 WGS84 坐标
3. 创建临时 Polyline/Polygon 覆盖物渲染测量路径
4. 使用 Cesium.EllipsoidGeodesic 计算椭球面距离
5. 使用 Cesium.Cartographic + Cesium.Ellipsoid 计算面积
6. 使用 Cesium.sampleTerrainMostDetailed 获取高程做高度测量
7. 将测量结果以 Label 覆盖物显示在路径旁
```

### 交互绘制流程

```javascript
class Plot {
  start() {
    this._viewer.on(MouseEventType.CLICK, this._onClick, this)
    this._viewer.on(MouseEventType.MOUSE_MOVE, this._onMove, this)
  }
  
  _onClick(event) {
    // 记录控制点
    // 实时渲染绘制进度
  }
}
```

### 空间分析

- 缓冲区分析：使用 Turf.js 或 Cesium 几何计算
- 可视域分析：使用 Cesium 射线检测 + 地形采样
- 剖面分析：沿路径采样高程数据

## 实现 FR 交叉引用

| FR ID | 实现文件 |
|-------|---------|
| FR-011-011 ~ FR-011-014 | DistanceMeasure.js, AreaMeasure.js, HeightMeasure.js |
| FR-011-021 ~ FR-011-022 | Plot.js |
| FR-011-031 ~ FR-011-033 | geo-tools/ 各文件 |
