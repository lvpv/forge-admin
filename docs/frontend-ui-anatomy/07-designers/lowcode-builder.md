# 设计器：低代码构建器

**ID**: `DESIGNER.lowcode`  
**源码**: `components/lowcode-builder/`（designer-core、page、domain、model、preview、publish、shared）  
**相关页**: app-center runtime/object-designer、ai/lowcode-builder（遗留）  

**写透分册**：[lowcode-builder/](./lowcode-builder/README.md) — [页面构建](./lowcode-builder/page-builder.md) · [域](./lowcode-builder/domain.md) · [模型](./lowcode-builder/model.md) · [核心面板](./lowcode-builder/core-panels.md) · [发布预览](./lowcode-builder/publish-preview.md) · [挂件属性](./lowcode-builder/block-panels.md)

## 结构

```text
顶：应用/页面切换、保存、预览、发布
左：物料 / 页面树 / 业务对象字段
中：画布（表单 CanvasFormDesigner / 列表 ListPageGridDesigner / 自由布局）
右：属性面板（SpecPropertyPanel、各 Block PropertyPanel）
底/侧：版本时间线 VersionTimeline、PublishPanel
```

## 子能力

| 模块 | 职责 |
|------|------|
| `page/` | 列表栅格、结构化列表、表单区、InfoPanel/StatsStrip/QuickEntry 等挂件 |
| `domain/` | DomainWorkspacePane + DomainTreePanel |
| `designer-core/panel` | 属性规范面板 |
| `preview/` | LowcodePreviewPane |
| `publish/` | 发布与版本 |
| `shared/` | DictTypeSelect、FieldTypeSelect、WidgetFieldPathPicker、右键菜单 |
| `lowcode-extension/` | 扩展代码工作台 / CSS/JS 沙箱 |
| `lowcode-runtime/` | LowcodeRuntimePage |

## 列表布局模式

`listLayoutMode`: grid 等；`expandLayoutModeOptions` 控制行展开。页面 schema 字段见 `page-schema-fields.js`。

## 交互要点

- 拖拽排布、自动排列、选中属性联动
- 发布与草稿版本关系以前端展示服务端快照为准
- 图标字段走 IconSelector（内置/图片/上传）

## 物料

表单字段 / 列表区块 / 页面挂件并集见 [`统一组件物料清单`](../../统一组件物料清单.md)。

## 跨库复刻

「对象模型 → 表单/列表 schema → 运行时渲染」三段；设计器 UI 可换，协议优先对齐。

挂件级 `*PropertyPanel` / `FieldConfigDrawer` 见 [block-panels.md](./lowcode-builder/block-panels.md)。
