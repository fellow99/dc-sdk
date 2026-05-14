# 012-roaming-track — 实现计划

## 技术上下文

| 项目 | 详情 |
|------|------|
| 运行时环境 | 浏览器 (WebGL) |
| 核心依赖 | 001-core-viewer, 003-overlay-vector, cesium |
| 源目录 | `src/modules/roaming/`, `history-track/` |

## Constitution 合规性检查

全部 PASS。

## 源文件清单

### 漫游 (`src/modules/roaming/`)

| 文件 | 用途 |
|------|------|
| `Roaming.js` | 漫游控制器 — 路径管理、插值计算、相机控制 |
| `RoamingController.js` | 漫游控制接口 — 播放/暂停/停止/速度 |

### 轨迹回放 (`src/modules/history-track/`)

| 文件 | 用途 |
|------|------|
| `HistoryTrack.js` | 历史轨迹回放 — 数据加载、时间控制、动画渲染 |
| `HistoryTrackController.js` | 回放控制器 — 进度条、速度控制 |
| `HistoryTrackPolyline.js` | 轨迹线渲染覆盖物 |

## 关键实现策略

### 漫游飞行实现

```javascript
class Roaming {
  constructor(viewer, pathPoints, options) {
    this._path = pathPoints            // Position[] 路径点
    this._speed = options.speed || 1   // 飞行速度
    this._current = 0                  // 当前路径索
  }
  
  start() {
    this._tick()
  }
  
  _tick() {
    // 1. 使用 requestAnimationFrame 或 Cesium 的动画帧
    // 2. 根据时间和速度计算两个路径点之间的插值系数
    // 3. 使用 Cesium.Cartesian3.lerp 进行位置插值
    // 4. 使用 setView() 更新相机位置
    // 5. 到达终点时停止或循环
  }
}
```

### 历史轨迹回放实现

```javascript
class HistoryTrack {
  constructor(viewer, trackData, options) {
    this._data = trackData             // [{lat, lng, alt, time}]
    this._polyline = new Polyline()    // 轨迹线覆盖物
    this._marker = new Point()         // 当前位置标记
    this._currentTime = trackData[0].time
  }
  
  play() {
    this._tick()
  }
  
  _tick() {
    // 1. 根据 currentTime 查找对应位置
    // 2. 更新 marker 位置
    // 3. 扩展 polyline 路径到当前位置
    // 4. advance currentTime 根据播放速度
  }
}
```

### 速度控制机制

- 使用 `speed` 倍数（1.0 = 正常速度, 2.0 = 双倍速, 0.5 = 半速）
- 通过 `Cesium.Clock` 或自定义计时器控制时间流逝速率
- 暂停时停止时间推进，恢复时从暂停点继续

## 数据模型

### 漫游路径点格式
```javascript
// Position 对象数组
const path = [
  new Position(116.397, 39.908, 1000, 0, -30, 0),
  new Position(116.398, 39.909, 1000, 0, -30, 45),
  // ...
]
```

### 历史轨迹数据格式
```javascript
const trackData = [
  { lng: 116.397, lat: 39.908, alt: 0, time: '2024-01-01T00:00:00Z' },
  { lng: 116.398, lat: 39.909, alt: 0, time: '2024-01-01T00:01:00Z' },
  // ...
]
```

## 实现 FR 交叉引用

| FR ID | 实现文件 |
|-------|---------|
| FR-012-011 ~ FR-012-014 | Roaming.js, RoamingController.js |
| FR-012-021 ~ FR-012-025 | HistoryTrack.js, HistoryTrackController.js, HistoryTrackPolyline.js |
| FR-012-031 ~ FR-012-032 | 数据格式在 HistoryTrack 和 Roaming 构造函数中解析 |
