# 定时任务

**ID**: `PAGE.system.job_config`
**源码**:
- `forge-admin-ui/src/views/system/job-config.vue`
- `forge-admin-ui/src/views/system/job-log-list.vue`（运行日志 Modal 内嵌）
- `forge-admin-ui/src/views/system/job-config/job-permission.js`
**模式/壳**: 监控条 + `PATTERN.aicrud-workbench`（隐藏默认新增工具栏，自管顶栏）；用户壳

## 1. 信息架构与结构树

```text
.job-config-page (:style pageThemeStyle)
├─ section.monitor-overview (aria-label 近24h；is-loading)
│   ├─ 标题「运行概览」
│   ├─ 指标：执行次数 / 成功 / 失败 / 运行中
│   └─ 连续失败 risk（Tooltip 任务清单）或 is-healthy 0
├─ main.job-content
│   ├─ .job-toolbar：新建任务 · 刷新 · 管理下拉
│   └─ AiCrudPage（hide-add/hide-toolbar；max-height --job-table-max-height）
└─ NModal「运行日志」mask-closable=false
    └─ JobLogList(:job-config-id) + 关闭/刷新
```

新建跳转编辑器路由（非弹层）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 表最大高 | `calc(100vh - 298px)`（窄屏另算） | `--job-table-max-height` |
| 概览底/边 | 白 78% mix；边 mix `#dbe4f5` | `--job-overview-bg/border` |
| 指标态 | `is-success` / `is-error` / `is-running` / `is-healthy` / `is-clickable` | |
| 搜索纵缝 | search-y-gap 8 | |
| 暗色概览 | bg mix `--bg-primary` 82% | `.dark` 变量 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 概览 loading | overview is-loading；aria-busy | 拉 summary |
| 有失败 | 失败卡 is-error；连续失败 Tooltip | summary |
| 运行中 | strong is-running | runningCount>0 |
| 权限 | 无 canAdd 藏新建；管理项按 JOB_PERMISSIONS | `hasJobPermission` |
| 日志弹 | Modal + JobLogList | 行「日志」 |

## 4. 交互步骤

1. 挂载拉监控 summary + 列表。
2. 顶栏新建 → 路由编辑器；刷新列表；管理下拉批量运维项。
3. 行操作：启停/编辑/日志/删除等（列 render）。
4. 日志 Modal 内刷新 JobLogList；关闭。
5. 连续失败悬停看任务名与次数。

## 5. 子组件与数据依赖

- `getJobMonitorSummary` → `normalizeJobMonitorSummary`。
- AiCrud 仅 list `get@/job/config/page`；增删改走路由/request。
- `DictTag`/`SystemTableCell`/`NEllipsis`。
- UI：`jobName`/`jobGroup`/状态/cron/上次结果等。

## 6. 空态 / Loading / 错误

AiCrud 空表；概览数字可为 0；接口错误 message。

## 7. 响应式与暗色

- 窄屏 overview 改布局、表高 520 或 `100vh-410`（见 media）。
- 暗色 overview 变量切换。

## 8. 跨库复刻清单

- [ ] 24h 概览条 + 自管工具栏 + 无内置 add 的 AiCrud
- [ ] 日志 Modal 复用 job-log-list
- [ ] 权限拆分新建/管理
- [ ] 编辑器分离为 `job-config-editor*` 深稿
