# ListPagePropertyPropsTabPart3

**ID**: `DESIGNER.lowcode.panel.ListPagePropertyPropsTabPart3`
**源码**: `page/ListPagePropertyPropsTabPart3.vue`
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
时间线/Tab/富文本/Markdown/水印/HTML/自定义组件/公示/倒计时/数值动画/分页/面板分隔等长尾块
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 长尾 | 按类型一小段 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| Tab 项/标题/方向/当前内容 | 列表+Select | — | tabs |
| 富文本 HTML/源码/字号行高最小高 | Editor | — | richtext |
| Markdown 源码/预览/高度 | Textarea | — | md |
| 水印文字/字体行高字重/色样式对齐/宽高旋转/间隔偏移/图片水印 | 多 | — | watermark |
| HTML 内容/纯文本 | Textarea | — | html/text |
| 组件名/预览/Template/Script/Style/Props JSON | 多 | — | custom |
| 公示/倒计时/数值动画/分页/面板分隔 | 各 | — | 对应类型 |
| 空状态 | Input | — | 多类型 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| JSON 坏 | 提示 | Props JSON |

## 5. 交互步骤

1. 长尾类型配置集中本 Part，避免 Part2 再膨胀。

## 6. 子组件与数据依赖

page-schema 类型表。

## 7. 空态 / Loading / 错误

未知类型回退空。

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

