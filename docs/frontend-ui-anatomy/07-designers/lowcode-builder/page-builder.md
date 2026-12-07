# 低代码页面构建器

**ID**: `DESIGNER.lowcode.page-builder`
**源码**: `LowcodePageBuilder.vue`、`ListPageGridDesigner.vue`、`CanvasFormDesigner.vue`、`BuilderCanvas.vue`、`ComponentPalette.vue`
**模式/壳**: DESIGNER.lowcode 中栏

## 1. 信息架构与结构树

```text
LowcodePageBuilder
├─ 顶：页切换 / 保存 / 预览 / 发布
├─ 左：ComponentPalette / 字段树
├─ 中：ListPageGridDesigner | CanvasFormDesigner | 自由 BuilderCanvas
└─ 右：Block/Component/Spec PropertyPanel | FieldConfigDrawer
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 栅格块 | 选中描边主题色 |
| 拖拽 | 镜像/幽灵/落点 |
| 右栏 | 可宽拖；小表单 |

## 3. 状态表

| listLayoutMode | 画布形态 |
|----------------|----------|
| grid 等 | 列表栅格 |
| 表单 | CanvasFormDesigner |
| 自由 | BuilderCanvas 绝对/流式 |

## 4. 交互步骤

1. 选页面类型 → 对应画布。
2. 拖物料 → 选中 → 配属性。
3. 字段配置开抽屉。
4. 保存/预览/发布。

## 5. 子组件与数据依赖

`page-schema*.js`；listDesigner store；统一物料清单。

## 6. 空态 / Loading / 错误

空画布引导拖入；schema 损坏提示恢复。

## 7. 响应式与暗色

设计器桌面优先；小屏警告。

## 8. 跨库复刻清单

- [ ] 三种画布可切换协议
- [ ] 右栏按选中分发面板
- [ ] 字段抽屉飞书风

## 9. 与运行时

设计 schema → `lowcode-runtime` / AiForm 消费；预览同渲染器。

## 10. 挂件面板

见 [block-panels.md](./block-panels.md)。

## 11. 工具栏动作

| 动作 | 行为 |
|------|------|
| 保存 | 草稿 schema |
| 预览 | LowcodePreviewPane / 新页签 |
| 发布 | 校验 + PublishPanel |
| 撤销重做 | 设计器历史 |

## 12. 与表单设计器边界

- 对象「表单设计」主路径是 `ForgeFormDesigner`（DESIGNER.form）。
- page-builder 内 `CanvasFormDesigner` 为页面级表单区嵌入，属性仍可走 Spec/Component 面板。
