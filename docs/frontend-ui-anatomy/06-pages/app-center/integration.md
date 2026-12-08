# 集成中心

**ID**: `PAGE.app_center.integration`
**源码**:
- `forge-admin-ui/src/views/app-center/integration.vue`
- `forge-admin-ui/src/views/app-center/shared-center.css`
- `forge-admin-ui/src/views/app-center/components/AppCard.vue`
- `forge-admin-ui/src/views/app-center/components/AppEditorDrawer.vue`
**模式/壳**: `PATTERN.custom` + `PATTERN.card-asset-grid` · 用户壳

## 1. 信息架构与结构树

```text
.center-shell (min-height:100%; pad 20; bg --bg-secondary)   ← 页滚动容器（壳内容区）
├─ header（表面卡 pad 16, r8）
│  ├─ .center-head-row：返回应用中心 · 刷新 · 新增集成入口
│  ├─ h1「集成中心」24px
│  └─ 说明 13px
├─ section.integration-summary (grid 4 列, gap 12, mb 16)
│  └─ .summary-card × 平台类型（API/Webhook/协作/外部…）
│     icon 42 · 计数 22 · 标签 12
└─ section.entry-panel (pad 16, r8)
   ├─ .panel-head：标题「集成应用定义」+ 计数摘要 · 类型 n-select 190
   ├─ n-spin
   │  ├─ .entry-grid (2 列) → AppCard
   │  └─ n-empty「暂无集成访问入口」
   └─ n-pagination（pageSize 6/12/24）
└─ AppEditorDrawer（新建默认 appType=INTEGRATION, entryMode=API）
```

滚动：页面随 Layout 内容区滚；无内部双滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| shell pad | 20（≤520→12） | `shared-center.css` |
| header | pad 16；边 1px；圆角 8 | `--bg-primary` / `--border-light` |
| h1 | 24px；`mt:12` | `--text-primary` |
| 说明 | 13px；行高 1.55 | `--text-secondary` |
| summary 卡 | min-h 86；pad 14；圆角 8；grid `42px 1fr` | |
| icon | 42×42；色 `#2563eb`；字 24 | |
| 计数 | 22px / 主键色 | `--text-primary` |
| 标签 | 12px | `--text-secondary` |
| 面板头 strong | 15px | |
| mode-select | 宽 190 | |
| entry-grid | 2 列；gap 12 | ≤960→2；≤620→1 |
| 分页 | `mt:14`；右对齐 | |

摘要卡是统计条，不是营销指标带；保持边框+轻表面。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | `n-spin` 罩入口网格 | `loadApps` |
| 空 | `n-empty` | records 空且非 loading |
| 类型筛选 | select 值；前端按 `options.platformType` 过滤 | `@update:value` |
| 启用计数 | 面板副文案「N 个入口 · M 个启用」 | `status===1` |
| 打开失败 | `$message.warning` | `canOpen=false` |
| 外部链 | `window.open` | EXTERNAL / http(s) |
| 编辑抽屉 | Drawer 打开 | 新增/配置 |

## 4. 交互步骤

1. 进入页：`loadSuites` + `loadApps`（`appType=INTEGRATION`）。
2. 顶栏刷新重载；「新增集成入口」打开抽屉（预填 INTEGRATION/API）。
3. 选集成类型过滤当前页 records；分页改 pageSize 回第 1 页。
4. AppCard「打开」→ `businessAppOpenInfo` → 外链新窗或 `router.push`。
5. 配置 → detail 合并后进抽屉；启停 → `updateBusinessAppStatus`；删除 → `$dialog.warning`。
6. 返回：顶栏「返回应用中心」。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AppCard` | `@open` `@config` `@toggle` `@delete` |
| `AppEditorDrawer` | `v-model:show`、`app`、`suites`、`@saved` |
| 字典 | `ai_business_app_platform_type` → summary 与筛选 |

API：`businessAppPage` / `Detail` / `OpenInfo` / `delete` / `updateStatus` / `businessSuiteSummary`。UI 字段：`id/appName/appCode/status/options.platformType`。

## 6. 空态 / Loading / 错误

- 空：暂无集成访问入口。
- Loading：spin；打开/删改错误走 message。
- 无应用时摘要计数为 0，卡仍展示（按字典项）。

## 7. 响应式与暗色

- ≤960：summary/entry 两列；≤620：单列，头行纵排，select 100%。
- 暗色：`--bg-primary/secondary`、`--border-light`；icon 字面 `#2563eb` 在暗色仍可读，如需可跟 primary token。

## 8. 跨库复刻清单

- [ ] 返回+刷新+新增头行动线
- [ ] 平台类型摘要条 + 入口资产卡网格 + 分页
- [ ] 打开走后端 `openInfo` 校验
- [ ] 可换控件；保留 INTEGRATION 类型与 Drawer 编辑
- [ ] 勿做成营销仪表盘大阴影卡
## 附录 · 与移动端差异

| 项 | 集成 | 移动 |
|----|------|------|
| appType | INTEGRATION | MOBILE |
| 摘要维度 | 字典 platformType | LIST / CREATE_FORM / 菜单同步 |
| 筛选项 | 前端滤 platformType | 服务端 entryMode |
| 默认新建 | entryMode=API | entryMode=H5 |
| select 宽 | 190 | 180 |

打开外链均 `noopener,noreferrer`；删除文案区分「集成入口/移动入口」。
## 验收检查点

- [ ] 平台摘要随字典项渲染
- [ ] 类型筛选后计数/网格一致
- [ ] 新建预填 INTEGRATION/API
- [ ] 打开走 openInfo 校验
- [ ] 分页 6/12/24
- [ ] ≤620 单列
## 相关深稿

- [mobile](./mobile.md)
- [app-entry](./app-entry.md)
- [engines](./engines.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
