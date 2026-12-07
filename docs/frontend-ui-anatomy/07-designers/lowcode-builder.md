# 设计器：低代码构建器

**ID**: `DESIGNER.lowcode`  
**源码**: `components/lowcode-builder/`（designer-core、page、domain、model、preview、publish、shared）  
**相关页**: app-center runtime/object-designer、ai/lowcode-builder（遗留）  

**写透分册**：[lowcode-builder/](./lowcode-builder/README.md) — [页面构建](./lowcode-builder/page-builder.md) · [域](./lowcode-builder/domain.md) · [模型](./lowcode-builder/model.md) · [核心面板](./lowcode-builder/core-panels.md) · [发布预览](./lowcode-builder/publish-preview.md) · [挂件属性](./lowcode-builder/block-panels.md)

## 1. 结构

```text
顶：应用/页面切换、保存、预览、发布
左：物料 / 页面树 / 业务对象字段
中：画布（表单 CanvasFormDesigner / 列表 ListPageGridDesigner / 自由布局）
右：属性面板（SpecPropertyPanel、各 Block PropertyPanel、FieldConfigDrawer）
底/侧：VersionTimeline、PublishPanel
```

## 2. 子能力

| 模块 | 职责 |
|------|------|
| `page/` | 列表栅格、表单区、InfoPanel/StatsStrip/QuickEntry/Chart… |
| `domain/` | DomainWorkspacePane + DomainTreePanel（新页签打开设计，偏好 §8） |
| `designer-core/panel` | Spec 属性、统一物料板、拖拽 overlay |
| `preview/` `publish/` | 预览与版本发布 |
| `shared/` | DictTypeSelect、FieldTypeSelect、WidgetFieldPathPicker |
| `lowcode-extension/` | CSS/JS 沙箱 |
| `lowcode-runtime/` | 运行页 |

## 3. 列表布局模式

`listLayoutMode`：grid 等；`expandLayoutModeOptions` 控制行展开。字段见 `page-schema-fields.js`。

## 4. 属性面板共性

| 约定 | 说明 |
|------|------|
| 写入 | patch-props / patch-block；抽屉不直接写 layout 根 |
| 字段配置 | 摘要行 + 设置浮层（偏好 §4） |
| 拖拽 | 镜像/幽灵/落点/双胞胎阴影 |
| 空选中 | 「选中画布上的组件以编辑属性」 |

挂件级深稿：[block-panels.md](./lowcode-builder/block-panels.md)。

## 5. 状态表

| 状态 | 触发 |
|------|------|
| 拖物料 | Palette → 画布 |
| 选中块 | 右栏分发 PropertyPanel |
| 发布校验失败 | PublishPanel 列表阻断 |
| canManage=false | 禁编 |

## 6. 交互要点

- 拖拽排布、自动排列、选中属性联动
- 发布与草稿以服务端快照为准
- 图标字段走 IconSelector

## 7. 空态 / 错误

空画布引导；schema 损坏可提示恢复；JSON 高级项非法不静默应用。

## 8. 响应式与暗色

桌面优先；域左树独立滚动且宽度足够。

## 9. 物料

表单字段 / 列表区块 / 页面挂件并集见[`统一组件物料清单`](../统一组件物料清单.md)。

## 10. 跨库复刻

「对象模型 → 表单/列表 schema → 运行时渲染」三段；UI 可换，协议优先。

## 11. 阅读顺序

page-builder → core-panels → FieldConfigDrawer → 各挂件 panel → publish-preview。
