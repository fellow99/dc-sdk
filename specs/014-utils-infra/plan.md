# 014-utils-infra — 实现计划

## 技术上下文

| 项目 | 详情 |
|------|------|
| 运行时环境 | 浏览器 (WebGL) |
| 核心依赖 | 无（本模块是对等依赖的基础层） |
| 源目录 | `src/modules/utils/`, `tools/`, `math/`, `exts/`, `chart/`, `heat-map/`, `wind/`, `third-part/`, `global-api/`, `icons/`, `images/` |

## Constitution 合规性检查

全部 PASS。原则 4（全局参数系统）和 5（外部库注册）直接由本模块的 global-api 实现。

## 源文件清单

### 工具函数 (`src/modules/utils/`)
| 文件 | 用途 |
|------|------|
| `Util.js` | 核心工具函数：merge, type, mergeObj, is 类型判断, 字符串/数组/DOM 操作, 坐标转换, 节流防抖等 |
| `index.js` | 工具函数导出 |

### 数学 (`src/modules/math/`)
| 文件 | 用途 |
|------|------|
| `Math.js` | 数学工具：插值、矩阵运算、向量计算 |
| 其他文件 | 几何计算、角度转换等 |

### 全局 API (`src/modules/global-api/`)
| 文件 | 用途 |
|------|------|
| `GlobalApi.js` | setParam/getParam/registerLib/getLib 的实现 |

### 扩展系统 (`src/modules/exts/`)
| 文件 | 用途 |
|------|------|
| `Exts.js` | 扩展注册和管理 |

### 数据可视化
| 文件 | 用途 |
|------|------|
| `chart/Chart.js` | 图表组件（基于 ECharts 集成） |
| `heat-map/HeatMap.js` | 热力图渲染器 |
| `wind/Wind.js` | 风场粒子系统 |

### 开发工具 (`src/modules/tools/`)
| 文件 | 用途 |
|------|------|
| `Tools.js` 或各文件 | 调试工具、性能监测、日志 |

### 其他
| 文件 | 用途 |
|------|------|
| `third-part/` | 第三方库适配层 |
| `icons/` | SVG 图标资源 |
| `images/` | 图片资源 |

## 关键实现模式

### Util.merge 实现（核心工具）

```javascript
const Util = {
  merge(target, ...sources) {
    return sources.reduce((acc, src) => {
      Object.keys(src).forEach(key => {
        if (Util.type(src[key]) === 'object') {
          acc[key] = Util.merge(acc[key] || {}, src[key])
        } else {
          acc[key] = src[key]
        }
      })
      return acc
    }, Object.assign({}, target))
  },
  
  type(obj) {
    return Object.prototype.toString.call(obj).slice(8, -1).toLowerCase()
  }
}
```

### global-api 模式

```javascript
// 全局参数存储
const _params = {}
export function setParam(name, value) { _params[name] = value }
export function getParam(name) { return _params[name] }

// 外部库注册表
const _libs = {}
export function registerLib(name, lib) { _libs[name] = lib }
export function getLib(name) { return _libs[name] }
```

### 热力图实现策略

- 使用 Canvas 2D 离屏渲染生成热力图纹理
- 将纹理应用到 Cesium 的地面图元（GroundPrimitive）或自定义材质
- 根据数据密度计算每个像素的权重值
- 使用颜色映射表将权重值映射为热力图颜色

### 风场实现策略

- 基于 Cesium.ParticleSystem 或自定义 GLSL 着色器
- 根据风场数据（U/V 分量）计算粒子运动向量
- 使用纹理存储风场数据，在着色器中查找粒子运动方向

## 数据模型

### 全局参数约定
| 参数名 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| baseUrl | String | './' | 静态资源基础路径 |
| cesiumBaseUrl | String | 自动检测 | Cesium 资源路径 |

### 外部库注册约定
| 库名 | 类型 | 用途示例 |
|------|------|---------|
| turf | Object | GIS 空间分析（缓冲区、可视化等） |
| echarts | Object | 图表渲染 |
| supercluster | Object | 点聚合（ClusterLayer 使用） |

## 实现 FR 交叉引用

| FR ID | 实现文件 |
|-------|---------|
| FR-014-011 ~ FR-014-013 | Util.js |
| FR-014-021 ~ FR-014-024 | GlobalApi.js |
| FR-014-031 ~ FR-014-032 | math/*.js |
| FR-014-041 ~ FR-014-043 | heat-map/, wind/, chart/ |
| FR-014-051 ~ FR-014-052 | exts/, tools/ |
