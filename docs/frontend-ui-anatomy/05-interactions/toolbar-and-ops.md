# 工具栏与操作

**ID**: `INTERACT.toolbar-ops`  
依据：`forge-admin-ui/DESIGN.md` §6。

## 原则

1. **操作贴近对象**：树操作在树/对象面板，行操作在行，页面级才进顶栏。
2. **一区一主按钮**：其余低频进三点「更多」或溢出菜单。
3. **不要把单个常用操作藏进更多**：至少两个低频才折叠。
4. **图标按钮**必须有中文 `title` 或 `aria-label`。
5. **批量**只在可多选列表出现，选中数量清晰可见。

## 更多 / 下拉必须带图标

适用：`NDropdown`、三点「更多」、右键/上下文菜单。

- 每一项（含展开/收起、复制、删除）左侧语义图标。
- **禁止**纯文字操作项。
- 危险项可红字，图标仍保留。
- 若图标 class 只写在 JS `options` 里：同步 Uno `safelist`，或同页模板放静态 `<i class="i-lucide:…" />`，避免生产空白图标。

## 结构示意

```text
Toolbar
├─ 主按钮（type=primary，唯一）
├─ 次要描边/次按钮（可选，少用）
├─ 批量区（选中 N 项时显现）
└─ 更多 ▾（每项 icon + label）

Row actions
├─ 直显 ≤2 个文字操作
└─ 更多 ▾（图标项）
```

资产卡片 Footer 则用文字链接 + 竖线分隔 + 图标更多（见 [card-asset-grid](../03-page-patterns/card-asset-grid.md)）。

## 状态

| 状态 | 表现 |
|------|------|
| 主按钮 loading | 防重复提交 |
| 批量无选中 | 隐藏或禁用批量 |
| 上下文缺失 | 禁用并 tooltip 说明（如未选组织） |
| 危险确认 | 删除等二次确认 |

## Forge 锚点

- `DESIGN.md` §6
- `AiCrudPage.vue` 工具栏溢出与批量
- 菜单页 `getMoreActionOptions` + `menu-dropdown-icons.js`
- 流程卡 `FlowModelCard.vue` 操作区

## 跨库复刻清单

- [ ] 每区域最多一个 primary
- [ ] 所有操作下拉项带左图标
- [ ] 行直显 ≤2；其余进更多
- [ ] 批量与选中数绑定
- [ ] 图标按钮有中文无障碍名
