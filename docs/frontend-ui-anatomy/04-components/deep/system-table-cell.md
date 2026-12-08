# SystemTableCell 系统表格单元格

**ID**: `COMP.system-table-cell`  
**源码**: `forge-admin-ui/src/components/common/SystemTableCell.vue`  
**模式/壳**: `PATTERN.aicrud-workbench` / 任意系统 CRUD 表列；`STYLE.cell.entity` · `STYLE.cell.plusN`

## 1. 信息架构与结构树

```text
interactive=true（实体）
button.system-table-cell--interactive--entity
├── span.avatar? (AuthImage | 首字)
└── span.identity
    ├── primary (title)
    └── secondary? (subtitle)

interactive=false（关联/纯值）
div.system-table-cell
├── primary = values[0] | title
├── button.+N → NPopover 列表?   (values.length>1)
└── secondary? (subtitle)
```

滚动：单元格自身 nowrap 省略；Popover 内容列可窄宽。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 单元格 | `13px` / lh 1.4；gap 6（实体 8） | `--text-primary` |
| 主标题 interactive | 主色；hover `--primary-hover-color` | `--primary-color` |
| 副标题 | `12px` tertiary；ellipsis | `--text-tertiary` |
| 头像块 | `28×28`；字首圆角 `8px`；有图 `999px` | 主色 12% 底 |
| +N | `11px` medium tabular；hover 主色下划线 | — |
| Popover 列 | min 132 / max `min(320px,70vw)`；项 `12px` gap 6 | — |
| focus-visible | `2px` 主色 42% outline offset 2 | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 实体可点 | 主色标题 + 可选头像 | `interactive` |
| 关联多值 | 首值 + `+N` | `values.length>1` |
| 空 | 显示 `-` | 无 title/values |
| hover 实体 | 标题加深；头像底 18% | mouse |
| Popover 开 | 列展示全部去重值 | click +N（stop） |

## 4. 交互步骤

1. 实体列：整块 `button` click → `activate`（父绑定真实导航/详情，禁止空回调）。
2. 关联列：主值只读；点 `+N` 打开浮层，不触发行选。
3. 用户列约定：真实姓名/昵称 → title；`@username` → subtitle；相同时不重复。

## 5. 子组件与数据依赖

Props：`title` `subtitle` `values[]` `tooltip` `interactive` `avatar` `avatarText` `avatarSrc`  
Emit：`activate`  
子：`AuthImage`、`NPopover`

`values` 会 trim + Set 去重。

## 6. 空态 / Loading / 错误

无独立 loading；空显示 `-`。头像失败由 AuthImage 兜底。

## 7. 响应式与暗色

- 宽度 `auto`（勿 `width:100%`，避免树表挤丢展开箭头）。
- 暗色仅覆写 popover 文字 `#e2e8f0`。

## 8. 跨库复刻清单

- [ ] 必须：实体双行信息层级（`STYLE.cell.entity`）
- [ ] 必须：关联 `+N` 浮层（`STYLE.cell.plusN`）
- [ ] 必须：interactive 绑定真实 activate
- [ ] 可换：Popover 控件库
- [ ] 勿：把单元格当装饰卡片加边框阴影
