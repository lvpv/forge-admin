# 投递记录

**ID**: `PAGE.system.collaboration.deliveries`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/deliveries.vue`
- `forge-admin-ui/src/views/system/collaboration/CollaborationDetailModal.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-deliveries-page
└─ AiCrudPage api=`/system/collaboration/deliveries` modal≈默认
└─ CollaborationDetailModal（只读详情，默认宽 680）
```

> 投递列表 + CollaborationDetailModal（可含 pre 正文）。

滚动：表体/抽屉/卡片内部滚动；页面根交给壳，勿重复叠加白卡 padding（本页若自带页头说明除外）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式尺寸摘录 | 100% | scoped CSS |
| 详情弹默认宽 | 680；label 132px；pre max-h 320 | CollaborationDetailModal |
| 密度 | 系统页常用 small；编辑 top label | Naive / AiCrud |

色板优先 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 | 主列表/主面板 | 进入路由 |
| Loading | 表 loading / 按钮 loading | 请求中 |
| 空 | AiCrud/NEmpty 默认 | 无数据 |
| 详情 | CollaborationDetailModal | 行查看 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.deliveries`（组件 `CollaborationDeliveries`），完成首屏加载。
2. 使用 AiCrud 查询/重置/刷新；行内编辑/删除/详情。
3. 打开详情弹层或抽屉查看只读信息；Esc/关闭按钮退出。
4. 投递列表 + CollaborationDetailModal（可含 pre 正文）。
5. 快捷习惯：搜索 Enter；弹层 Esc（若 mask 允许）。

## 5. 子组件与数据依赖

- UI 依赖：`DictTag`。
- 源码规模：collaboration/deliveries.vue≈178 行, collaboration/CollaborationDetailModal.vue≈85 行。
- AiCrud `api`：`/system/collaboration/deliveries`；list/detail/add 见 `api-config`。
- 影响 UI 的字段：名称/编码/状态字典、时间列、行操作；详情 fields 以页内 columns/schema 为准。

## 6. 空态 / Loading / 错误

- 空态：表格内置空 / 无记录提示。
- Loading：表格与主按钮；避免整页无意义遮罩。
- 错误：全局 `$message`；详情无数据不渲染 Descriptions 正文。

## 7. 响应式与暗色

- 含 `isNarrow`/`100vw` 的弹层在窄屏近全屏；工具条允许换行。
- 暗色跟随 CSS 变量；DictTag/Status 用语义色。

## 协作详情弹层（共用）

`CollaborationDetailModal`：宽默认 680；`maskClosable`；Descriptions bordered small；`dictType`→DictTag；`pre`→`.collab-detail-pre`（max-height 320）。

## 8. 跨库复刻清单

- [ ] 保留信息架构与操作链路（含抽屉/详情若有）
- [ ] AiCrud Schema 三件套（search/columns/edit）
- [ ] 空/载/错可恢复；无多余页面白卡
- [ ] 可换控件库；文案与权限点对照源码
