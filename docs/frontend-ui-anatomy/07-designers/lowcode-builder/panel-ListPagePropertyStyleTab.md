# ListPagePropertyStyleTab

**ID**: `DESIGNER.lowcode.panel.ListPagePropertyStyleTab`
**源码**: `page/ListPagePropertyStyleTab.vue`
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
宽高模式对齐 · 文字排版 · 外观(背景边框圆角阴影透明) · 自定义 style
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 盒模型 | 与画布框同步 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 宽度模式 | 默认/填充/固定+值 | — | — |
| 高度模式 | 固定/适应+值 | — | — |
| 对齐 | 左/中 | — | — |
| 字号/行高/文字颜色 | Number/Color | — | 文字 |
| 临界值 px 最小最大 | Number | 响应式字 | 可选 |
| 内边距/外边距 | Input | — | 盒 |
| 背景色/边框粗细/圆角/阴影/透明度 | 各 | — | 外观 |
| 自定义 style | Textarea CSS | 合并 | 高级 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 固定宽 | 显示宽度输入 | mode |

## 5. 交互步骤

1. 改样式类 props；自定义 style 字符串谨慎合并。

## 6. 子组件与数据依赖

style tab。

## 7. 空态 / Loading / 错误

无选中不挂。

## 8. 响应式与暗色

属性栏小尺寸控件；分组标题次级色；暗色 token。

## 9. 跨库复刻清单

- [ ] 字段表与画布摘要同步
- [ ] 列表项可增删排序
- [ ] 跳转类型区分页面/外链

## 10. store / history

- 列表/页面构建：改属性通常 `emit('patch-props')` / `patch-block` 或写 listDesigner Pinia，由宿主合并进 schema，并入撤销栈。
- 自由布局挂件：改 props 即时反映画布；遵循单一写入点，面板不直接乱改 `layout` 根。
- `canManage=false`：禁用输入与添加项。

## 11. 空态约定

- 未选中组件：`ListPageBlockPropertyPanel` 等显示「选中画布上的组件以编辑属性」。
- 列表项类（指标/入口/排行）：0 条时保留「添加」主按钮。

## 12. 显隐与 canManage

- 宿主 `canManage=false`：所有 Switch/Input/添加删除禁用。
- 按 `selectedBlock.blockType` / 自由布局 widget type 决定本面板是否挂载。
- 跳转类字段：`jumpType===external` 显示外链，否则显示应用内页面 Select。

## 13. 复刻注意

- 列表项（指标/入口/排行）保持「摘要行 + 展开编辑」，避免属性栏一次性堆满。
- 与画布预览双向：改 props 后画布块应同帧或下一 tick 更新。
- 不要在面板内直接改 `layout` 根；统一 patch 事件回传（FieldConfigDrawer 约定同样适用）。

