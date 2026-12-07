# 数据变更审计

**ID**: `PAGE.app_center.data_change_audit`
**源码**:
- `forge-admin-ui/src/views/app-center/data-change-audit.vue`
- `forge-admin-ui/src/views/app-center/data-audit-search.js`
- `forge-admin-ui/src/components/data-audit/DataAuditEventDetail.vue`
- `forge-admin-ui/src/components/data-audit/data-audit-submit.js`（`promptAuditReason`）
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.data-change-audit-page (flex column, height:100%, gap:8)
├─ header.audit-page-header（固定）
│  ├─ h1「数据变更记录」+ 12px 说明
│  └─ n-tag「只读记录」small bordered=false
├─ section.audit-list-panel (flex:1, min-height:0, overflow:hidden)
│  └─ AiCrudPage (height:100%)                     ← 表体滚动容器
│     ├─ search 4 列可见：应用→页面→字段→业务记录…
│     │   （更多：操作人/事件类型/时间/来源）
│     └─ table：对象·记录·操作者·类型·来源·主体·修订·字段数·原因·时间·详情
└─ n-modal 详情 (width:min(1080px,94vw), card, segmented)
   └─ DataAuditEventDetail + footer「关闭」
```

滚动：列表在 AiCrud 表区；详情弹层内部字段表自滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | `height:100%`；`gap:8`；`min-height:0` | |
| 页头 | pad `12px 14px`；边 1px；圆角 6 | `--border-light/#e5e7eb` · `--bg-primary/#fff` |
| h1 | 16px / 600 | |
| 说明 | 12px；`mt:3` | `--text-tertiary/#64748b` |
| 列表面板 | 同边/圆角 6；`overflow:hidden` | |
| 表尺寸 | `table-size=small`；搜索 `search-grid-cols=4`；`search-max-visible-fields=4` | |
| 详情 Modal | `min(1080px, 94vw)`；`bordered=false`；footer soft | |
| 列宽参考 | 操作者 110；类型 80；来源 100；主体 80；修订/字段 80；时间 170；操作 86 | |

页面禁止再加外层大留白；头+表是工作台表面。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 只读 | 顶栏 Tag；无新增/勾选/批量删/导出 | 页面常量 |
| 页面禁用 | 页面 select disabled | 未选应用 |
| 字段禁用 | 字段 select disabled | 未选页面 |
| 搜索拦截 | `$message.warning` 返回 false | 有应用无页面 / 有字段无页面 |
| 应用变更 | 自动选唯一页面或清空；清字段 | `handleApplicationChange` |
| 详情 loading | Detail 内 loading | `dataAuditEventDetail` + field page |
| 字段展开 | Detail `@toggle` | `detailExpanded` |
| 脱敏揭示 | 填原因后替换 before/after | `dataAuditReveal` + `promptAuditReason` |

## 4. 交互步骤

1. `onMounted` → `dataAuditFilterOptions`，规范化为应用→页面→字段树供搜索。
2. 选应用 →（若仅 1 页自动选）→ 选页面 → 可选字段 / 记录关键字 / 操作人 / 事件 / 时间范围 / 来源。
3. 查询前 `before-search` 组装参数（含 `selectedObjectId`、时间格式化）；重置时清三级选中。
4. 行「详情」→ 开 Modal → 拉事件 + 字段页（`accessMode=AUDIT`，pageSize 100）。
5. 脱敏字段「查看原值」→ 原因对话框 → reveal API → 就地更新字段行。
6. 关闭：footer「关闭」或 Modal 默认关闭。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AiCrudPage` | list `get@/ai/data-audit/page`；detail 配置保留；无 add/selection/batch/export |
| `DataAuditEventDetail` | props：`event` `fields` `loading` `expanded`；`@toggle` `@reveal` |
| `DictTag` | 事件类型 / 来源 / 主体 |
| `promptAuditReason` | 揭示原值原因 |

字典：`sys_data_audit_event_type` / `source_type` / `actor_type`。UI 字段：`objectName/recordLabel/actorName/eventType/sourceType/actorType/revision/visibleFieldCount/changeReason/occurredAt`。

## 6. 空态 / Loading / 错误

- 列表空态：AiCrud 默认空表。
- 筛选项失败：`$message.error`，应用列表置空。
- 详情失败：error message；Modal 仍可关。
- 揭示失败：error；不改字段态。
- 无整页骨架；勿用整页遮罩刷列表。

## 7. 响应式与暗色

- 搜索区 4 列随 AiCrud 窄屏折叠（max-visible 4）。
- Modal 宽 `94vw` 适配小屏。
- 色走 CSS 变量；页头/面板暗色下仍用 `--bg-primary` 边框层级。

## 8. 跨库复刻清单

- [ ] 应用→页面→字段级联筛选（业务语言，不暴露对象编码）
- [ ] 只读审计：无增删改导出
- [ ] 详情 1080 级 Modal + 脱敏揭示填原因
- [ ] 勿自加页面 padding/白卡；可换 Naive/AiCrud 实现
- [ ] 不可丢：`before-search` 拦截与 `accessMode=AUDIT`
## 附录 · 搜索参数组装

`buildDataAuditSearchParams`（`data-audit-search.js`）负责：

- 将 `timeRange` 拆成起止时间字符串（`formatDateTime`）
- 写入隐式 `objectId`（来自所选页面）
- 保持业务字段名，不要求用户填 objectCode

详情字段分页固定 `pageNum=1, pageSize=100`；揭示后本地 map 更新 `before/after/masked/canReveal`。Modal `segmented content + soft footer` 与系统审计详情密度对齐。
## 验收检查点

- [ ] 只读：无新增勾选批量导出
- [ ] 未选页面点查询 warning
- [ ] 应用变更清空字段并可能自动选页
- [ ] 详情 Modal ≥1080 逻辑宽
- [ ] 揭示原值必须填原因
- [ ] 头+表 gap 8，无整页大白卡套娃
## 相关深稿

- [code-rules](./code-rules.md)
- [index](./index.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
