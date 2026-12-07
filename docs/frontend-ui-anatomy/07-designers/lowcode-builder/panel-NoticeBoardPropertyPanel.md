# NoticeBoardPropertyPanel

**ID**: `DESIGNER.lowcode.panel.NoticeBoardPropertyPanel`
**源码**: `page/NoticeBoardPropertyPanel.vue`
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
基础标题条数 · 样式密度空态色 · 字段显隐一堆开关 · 跳转消息中心路径
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 开关密度 | 多 Switch 列表 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 标题/副标题 | Input | — | 基础 |
| 展示条数 | Number | — | 基础 |
| 密度/空状态文案/强调色 | Select/Input/Color | — | 样式 |
| 紧凑/标题栏/全部未读切换/仅未读/角标/圆点/类型标签/摘要/发送人/时间/刷新/全部已读/更多/打开标已读 | Switch | 各默认见源码 | 内容显示 |
| 消息中心路径 | Input | — | 跳转 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 数据绑定 | 可接消息列表源 | 数据来源 Tab 若有 |

## 5. 交互步骤

1. 拨开关即时预览列表外观。

## 6. 子组件与数据依赖

与消息中心路由约定。

## 7. 空态 / Loading / 错误

无数据用空状态文案。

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

