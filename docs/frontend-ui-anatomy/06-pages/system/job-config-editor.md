# 定时任务编辑器（新建）

**ID**: `PAGE.system.job_config.editor`  
**源码**:
- `forge-admin-ui/src/views/system/job-config.editor.vue`（薄：仅挂 `JobConfigWorkbench`）
- `forge-admin-ui/src/views/system/job-config/components/JobConfigWorkbench.vue`
- 分段：`JobBasicSection` / `JobExecutionSection` / `JobScheduleSection` + 策略区
**模式/壳**: `PATTERN.custom` 三栏工作台；用户壳 + `SystemPageLayout`  
**姊妹页**: [`job-config-editor-id.md`](./job-config-editor-id.md)（编辑同一 Workbench）

## 1. 信息架构与结构树

```text
.job-workbench
├─ .workbench-toolbar（固定）
│  ├─ 返回列表（圆 quaternary）
│  └─ 保存状态 Tag · 取消 · 保存 primary
├─ [loading] .workbench-loading：大 Spin +「正在加载任务配置」
└─ [else] .workbench-grid
   ├─ nav.section-nav（196px）
   │  └─ 分区钮 ×4：01 基本信息 / 02 执行内容 / 03 执行计划 / 04 运行策略
   ├─ main.form-column（滚动）
   │  ├─ Alerts：loadError / partialSaved / completedSchedule
   │  ├─ NForm label=top
   │  │  └─ section v-show：basic | execution | schedule | strategy
   │  └─ .section-actions：上一步 · 进度 · 下一步/保存
   └─ aside.summary-column（286px）：只读摘要/校验提示
```

滚动：仅 `.form-column`（`formScrollRef`）；nav/摘要随栅格。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| toolbar | pad `6 14`；gap 16 | — |
| grid | `196px minmax(520px,1fr) 286px` | ≤1180：藏摘要 2 列；≤768：nav 横滑 |
| section-nav | pad `18 12`；gap 6 | — |
| nav 钮 | pad `8 10`；gap 10；圆角 **6** | active：主色浅底 |
| nav-step | 28 圆；active 主色底白字 | — |
| form-column | pad `8 clamp(24px,4vw,56px) 40`；子 max-w **880** | — |
| section | pad `26 0 24` | heading gap 10 |
| summary | pad `20 18` | — |
| 策略双列 | `repeat(2,1fr)` gap 22 | 窄屏单列 |
| 底栏进度 | grid `minmax(140px,1fr) auto minmax(220px,1fr)` | — |

`pageThemeStyle` 可注入任务主题色变量。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | 全屏 spin 区 | 拉详情/初始化 |
| saving | 保存钮 loading；取消 disabled | handleSave |
| saveState Tag | 未保存/已保存/失败文案 | saveStateType/Text |
| activeSection | nav active + 单 section 显 | 点击 nav / 上一步下一步 |
| partialSaved | warning Alert + 回列表 | 配置已存调度同步失败 |
| completedSchedule | info Alert；保存默认停用 | 一次性计划已结束 |
| loadError | error Alert | 加载失败 |
| canSave | 无保存钮 | 权限 |
| invokeMode flow | 执行区换流程模型/版本 | JOB_INVOKE_FLOW |

分区 keys：`basic` · `execution` · `schedule` · `strategy`。

## 4. 交互步骤

1. 新建进入：空表；编辑页带 id 详载（见姊妹页）。
2. 左 nav 或底「下一步」切换分区（不强制校验步进，保存时整表 rules）。
3. 执行内容：处理器 vs 流程模型+版本；计划：周期/单次+时区预览。
4. 策略：并发保护、告警通道、启停与 syncError 展示。
5. 保存 → 成功回列表；partialSaved 引导「重新同步」。
6. 取消/返回 → 列表。

## 5. 子组件与数据依赖

- Workbench props/路由决定 create vs edit。
- `groupOptions` / `executors` / `flowModelOptions` / `timezoneOptions` 等异步 options。
- `formRules` + `formRef` 校验。
- 摘要列跟 form 只读映射。

## 6. 空态 / Loading / 错误

加载 spin；loadError；无独立空表（表单页）。

## 7. 响应式与暗色

断点 1180 / 768 改栅格；mobile toolbar pad 收紧。色走 token + pageThemeStyle。

## 8. 跨库复刻清单

- [ ] 必须：三栏（nav | 表单滚 | 摘要）+ 四分区文案
- [ ] 必须：partialSaved / completedSchedule 告警语义
- [ ] 必须：底栏步进与顶栏保存双入口
- [ ] 可换：分区组件实现
- [ ] Never：把四段塞进单 Tab 丢失左侧步骤导航
