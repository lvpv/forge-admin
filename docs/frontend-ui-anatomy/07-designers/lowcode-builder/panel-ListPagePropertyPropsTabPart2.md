# ListPagePropertyPropsTabPart2

**ID**: `DESIGNER.lowcode.panel.ListPagePropertyPropsTabPart2`
**源码**: `page/ListPagePropertyPropsTabPart2.vue`（大）
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
按 blockType 分段（表单/表格/搜索/工具栏/抽屉弹窗/CRUD…）
含：子表行展示、排序、对齐、行距、表单列数标签、提交接口、空态、
接口预览、折叠字段数、搜索布局、表格样式、打开方式抽屉方向弹窗宽、
工具栏按钮与开关、滚动尺寸间距等
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 长表单 | 分组折叠推荐 |
| 接口字段 | 可覆盖 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 子表行展示/可折叠 | Select/Switch | — | 子表 |
| 默认排序字段/方式 | Select | — | 表 |
| 全部列对齐/行间距 | Select/Number | — | 表 |
| 组件标题/表单列数/标签位置对齐宽度 | 多控件 | — | 表单 |
| 尺寸行距列距 | Number | — | 表单 |
| 提交接口/表单字段 | Input+字段配置 | — | 表单 |
| 空态标题/描述 | Input | '' | 列表 |
| 基础路径/行主键/真实接口预览/接口地址/响应字段 | Input/Switch | — | 数据 |
| 折叠最多字段数/显示项/搜索布局 | Number/… | — | 搜索 |
| 表格展示/样式/展开面板 | 多 | — | 表 |
| 打开方式/抽屉方向/弹窗宽度/详情页脚 | Select/Number | — | 容器 |
| 工具栏显示项/按钮文案/导出名/功能开关 | 多 | — | 工具栏 |
| 滚动尺寸/间距 | Number | — | 布局 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 类型门控 | 大量 v-if blockType | — |

## 5. 交互步骤

1. 只展示当前块相关字段；改即 patch。

## 6. 子组件与数据依赖

与 list-page-field-bindings / builtin-row-actions 协同。

## 7. 空态 / Loading / 错误

无关类型字段不渲染。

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

