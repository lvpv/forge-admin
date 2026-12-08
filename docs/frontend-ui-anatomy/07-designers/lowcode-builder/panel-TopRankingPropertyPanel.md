# TopRankingPropertyPanel

**ID**: `DESIGNER.lowcode.panel.TopRankingPropertyPanel`
**源码**: `page/TopRankingPropertyPanel.vue`
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
基础(标题/N/单位/空态/色) · 外观开关 · 排行数据手动行（可绑列表）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 数据行 | 名称/数值/单位 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 标题/副标题 | Input | — | 基础 |
| 展示前 N 名 | Number | — | 基础 |
| 数值单位/空状态/强调色 | Input/Color | — | 基础 |
| 显示标题栏/TOP角标/进度条/紧凑 | Switch | — | 外观 |
| 名称/数值/单位 | Input/Number | 手动维护 | 数据行 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 绑列表 | 数据来源覆盖手动 | 绑定启用 |

## 5. 交互步骤

1. 手动维护或绑列表字段映射。

## 6. 子组件与数据依赖

可与数据源面板协同。

## 7. 空态 / Loading / 错误

空数据用空状态文案。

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

