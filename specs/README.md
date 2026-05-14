# DC-SDK v5.0.0 — 按现状规格文档

> **生成日期**：2026-05-14
> **方法论**：specs-as-built — 从源代码逆向工程生成
> **原则**：源代码即真理；每条声明均可追溯到实际实现

---

## 📋 文档索引

### 项目级文档

| 文档 | 说明 | 大小 |
|------|------|------|
| [STRUCTURE.md](./STRUCTURE.md) | 完整目录树、路径清单、关键配置文件 | 12K |
| [TECH.md](./TECH.md) | 技术清单（依赖、版本、构建工具） | 7.3K |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 系统架构、设计模式、横切关注点 | 12K |
| [constitution.md](./constitution.md) | 项目治理原则（10 条原则） | 6.2K |
| [overall-spec.md](./overall-spec.md) | 系统级功能与非功能需求 | 13K |
| [overall-plan.md](./overall-plan.md) | 实现策略、合规性、工作流 | 9.2K |
| [overall-data-model.md](./overall-data-model.md) | 核心实体、状态管理、生命周期、事件 | 17K |
| [overall-api.md](./overall-api.md) | 外部 API 接口、内部合约、构建输出 | 11K |
| [SPECS_CHECKLIST.md](./SPECS_CHECKLIST.md) | 规格文档覆盖度跟踪 | 3.7K |

### 模块规格（14 个模块，28 个文件）

| # | 模块 | spec.md | plan.md | 说明 |
|---|------|---------|---------|------|
| 001 | [core-viewer](./001-core-viewer/) | 415行 | 642行 | Viewer 初始化、事件、选项、坐标变换、数据解析 |
| 002 | [layer-system](./002-layer-system/) | 386行 | 541行 | 18 种图层类型、LayerGroup、生命周期管理、数据源映射 |
| 003 | [overlay-vector](./003-overlay-vector/) | 404行 | 622行 | 16 种矢量覆盖物类型（Point、Polyline、Polygon、Box 等） |
| 004 | [overlay-primitive](./004-overlay-primitive/) | 309行 | 354行 | 19 种 Primitive 覆盖物类型，自定义 GLSL 渲染 |
| 005 | [overlay-model](./005-overlay-model/) | 377行 | 376行 | 3D 模型覆盖物（glTF、3D Tiles、模型集合） |
| 006 | [overlay-dynamic](./006-overlay-dynamic/) | 347行 | 526行 | 动态覆盖物、自定义覆盖物、HTML 覆盖物 |
| 007 | [overlay-plot](./007-overlay-plot/) | 330行 | 550行 | 军事标绘符号（攻击箭头、钳形、双箭、精细） |
| 008 | [imagery-terrain](./008-imagery-terrain/) | 569行 | 471行 | 多源影像（ArcGIS/Bing/TMS/WMTS）、地形提供者、投影 |
| 009 | [material-system](./009-material-system/) | 418行 | 88行 | 自定义 GLSL 材质（圆形、椭球、折线、墙体、雷达） |
| 010 | [animation-effect](./010-animation-effect/) | 354行 | 543行 | 相机动画、后处理效果、天气模拟 |
| 011 | [interaction-tools](./011-interaction-tools/) | 59行 | 84行 | 标绘（军事）、测量（距离/面积/高度）、地理工具 |
| 012 | [roaming-track](./012-roaming-track/) | 57行 | 115行 | 自动漫游、历史轨迹回放 |
| 013 | [widget-ui](./013-widget-ui/) | 376行 | 473行 | 11 种 UI 控件（指南针、弹窗、鹰眼图等） |
| 014 | [utils-infra](./014-utils-infra/) | 80行 | 133行 | 工具、数学函数、扩展、第三方集成、特殊图层、全局 API |

---

## 🗺️ 快速导航

### 想知道……
- **了解项目做什么**：[`overall-spec.md`](./overall-spec.md)
- **了解如何构建**：[`ARCHITECTURE.md`](./ARCHITECTURE.md)
- **了解技术栈**：[`TECH.md`](./TECH.md)
- **了解规则约定**：[`constitution.md`](./constitution.md)
- **了解数据模型**：[`overall-data-model.md`](./overall-data-model.md)
- **查找 API**：[`overall-api.md`](./overall-api.md)

### 核心架构概念

1. **Viewer 中心化设计**：所有模块通过 Viewer 实例运行（委托给 CesiumWidget）
2. **事件驱动**：4 层事件系统（Mouse → Viewer → Scene → Layer）
3. **工厂模式**：影像、地形和控件创建使用工厂函数
4. **GLSL 着色器管线**：`.glsl` 文件 → esbuild 内联 → Cesium Material API
5. **模块组织**：31 个源码模块归入 14 个规格模块

### 模块依赖图

```
014-utils-infra (基础设施)
  └── 001-core-viewer (核心协调器)
       ├── 002-layer-system
       ├── 008-imagery-terrain
       ├── 009-material-system
       ├── 010-animation-effect
       │    └── 012-roaming-track (使用动画基础设施)
       ├── 013-widget-ui
       ├── 011-interaction-tools
       └── 003-overlay-vector (Overlay 基类)
            ├── 004-overlay-primitive
            ├── 005-overlay-model
            ├── 006-overlay-dynamic
            └── 007-overlay-plot
```

---

## 文档约定

- **RFC 2119**：MUST、SHOULD、MAY 关键词承载标准语义
- **FR-NNN-XXX**：功能需求 ID（NNN=模块编号，XXX=领域+序号）
- **NFR-NNN-XX**：非功能需求 ID
- **证据溯源**：所有声明均链接到源文件（如 `src/modules/viewer/Viewer.js`）

---

*本文档套件基于 `/root/GitHub/fellow99/dc-sdk` 目录下的 DC-SDK 源代码生成。*
*最后更新：2026-05-14*
