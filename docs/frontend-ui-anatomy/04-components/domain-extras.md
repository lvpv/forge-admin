# 其它业务组件域

计划主目录未单列、但前端完整复刻需要覆盖的组件包。

## flow — 流程运行时 UI

**路径**: `components/flow/`

| 组件 | 用途 |
|------|------|
| `FlowTaskCardList` | 待办/已办/抄送/发起卡片列表 |
| `FlowTaskDetailShell` | 任务详情壳 |
| `FlowTaskBusinessSummary` | 业务摘要 |
| `FlowReadonlyFormPanel` | 只读任务表单 |
| `FlowPrintAction` | 打印入口 |
| 时间线/签名等 | 审批轨迹、手写签 |

模式：`PATTERN.task-card-list`。

## bpmn — BPMN 建模

**路径**: `components/bpmn/`（`FlowModeler.vue` 等）  
流程设计页可与钉钉式 `DingFlowDesigner` 切换；自带亮暗切换。壳：`SHELL.empty`。

## job — 定时任务

**路径**: `components/job/`  
Cron 构建器、OpenAPI 使用指南；用于 `PAGE.system.job-*`。

## notice — 公告

**路径**: `components/notice/NoticeDetailModal.vue`  
公告详情弹层；列表页仍多为 AiCrud。

## data-audit — 数据审计

**路径**: `components/data-audit/`  
策略/事件/差异面板；`PAGE.app-center.data-change-audit`。

## data — 数据集辅助

**路径**: `components/data/`  
参数 schema 编辑等；配合 `PAGE.data.dataset`。

## ai-workspace / ai-modal

| 路径 | 用途 |
|------|------|
| `components/ai-workspace/` | `AiAssistantDock` 助手坞、Hub 引导 |
| `components/ai-modal/` | 共用 AI 弹层壳 |

挂在 `App.vue` 级，不占业务页布局。

## form-create

**路径**: `components/form-create/`  
流程表单创建设计器/渲染器；`PAGE.flow.form` 使用。

## 跨库复刻

这些域按「页面配方引用到的组件」优先实现；助手坞可后置。
