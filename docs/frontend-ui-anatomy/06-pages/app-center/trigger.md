# 触发器（历史配置入口）

**ID**: `PAGE.app_center.trigger`
**源码**:
- `forge-admin-ui/src/views/app-center/trigger.vue`
- `forge-admin-ui/src/views/app-center/shared-center.css`
- 相关：`TriggerConditionBuilder` / 动作面板（编辑弹内）；场景模板选项
**模式/壳**: `PATTERN.custom` · 用户壳；可 `embedded` 嵌入其它壳

> 产品态：顶栏 info 提示「已整合到业务流程画布」；`legacyReadOnly` 时仅查看历史。

## 1. 信息架构与结构树

```text
.center-shell (.trigger-embedded 时 pad:0)
├─ header.trigger-page-header
│  ├─ 返回引擎中心 · 刷新 ·（非只读）新增
│  └─ 标题行 + .trigger-range 分页摘要胶囊
├─ n-alert.legacy-entry-alert（建议去业务流程）
├─ [!embedded] .trigger-stats 4 卡：总数/启用/定时/当前对象
└─ .trigger-panel
   ├─ .trigger-toolbar：标题说明 + 对象/场景筛选 + 重置
   ├─ n-data-table (small, striped, scroll-x 1040)
   └─ .trigger-pagination：range 文案 + pagination 10/20/50
└─ n-modal 编辑/查看 (宽 680)
   └─ n-form（只读加 is-read-only）名称/对象/场景/类型/事件/定时参数/分层提醒/条件/动作…
```

滚动：整页；表横向 `scroll-x:1040`；弹层表单自滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| range 胶囊 | min-w 118；边 1；r6；字 12；lh 30；居中 | `--bg-secondary` |
| stats 卡 | pad `12 14`；r8；标 12；值 20/650 | 4 列 gap 12 |
| panel | 边 1；r8 | `--bg-primary` |
| toolbar | pad `14 16`；底边 `#edf0f5` | h2 15/650；p 12 |
| filter select | 宽 220 | |
| 名 cell | strong 13/650；副文 多行 clamp | |
| 只读 form | opacity 0.82；`pointer-events:none` | |
| embedded 头 | pad `10 16`；底边 `#e5e9f2` | 无外 pad |
| Modal | 680px card | label-width 100；left placement |
| 定时网格 / tier 行 | 多控件栅格 | 业务向导，非脚本主入口 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| legacy 只读 | 无新增；Modal 标题「查看…」；form disabled | `legacyReadOnly` |
| embedded | 去壳 pad；藏返回/大标题/stats | prop |
| 筛选激活 | 重置可点 | object/scenario 有值 |
| 行 class | `rowClassName` 区分启停等 | |
| 定时表单项 | 到期字段/提前/回看/批次/间隔/分层 | `isScheduledTrigger` |
| 开发者模式 | 藏简化定时 UI | `developerMode===1`（高级兜底） |

## 4. 交互步骤

1. 进入 `/app-center/trigger`（或嵌入）：加载触发器页 + 对象选项。
2. 读 alert →「前往应用工作台业务流程」跳新入口。
3. 筛对象/场景 → 刷新表；重置清空。
4. 非只读：新增/编辑 Modal；场景模板可预填；条件与动作业务化配置。
5. 启停/删除（若开放）确认；分页跳页/改 size。
6. 关闭 Modal：取消/遮罩（card 默认）。

## 5. 子组件与数据依赖

| 项 | 说明 |
|----|------|
| 表列 | 名称/对象/类型/场景/状态/更新时间/操作（DictTag 状态） |
| 筛选 | `filterObjectCode` `filterScenarioType` |
| 路由/props | 可锁 object；embedded |
| API | 触发器分页/详情/保存/状态（以源码 import 为准） |

影响 UI：`triggerName/objectCode/triggerType/eventType/scenarioType/status` + scheduleConfig。

## 6. 空态 / Loading / 错误

- 表 `loading`；无数据空表。
- 保存校验 form rules；错误 message。
- 只读不提交。

## 7. 响应式与暗色

- stats/toolbar wrap；表横向滚保操作列可达。
- embedded 去 padding 适配父面板。
- 暗色：`--bg-*`；toolbar 底边建议改 `--border-light`。

## 8. 跨库复刻清单

- [ ] 遗留入口告警 + 跳业务流程新入口
- [ ] 四统计 + 筛选表 + 680 编辑弹
- [ ] 定时/分层用选择数字，脚本进高级
- [ ] embedded 变体可嵌应用工作台
- [ ] 可换表格；保留只读历史语义
## 附录 · 编辑弹与场景

Modal 宽 680；`label-placement=left` `label-width=100`。场景模板 `applyScenarioTemplate` 预填类型/事件，降低空白表单成本。定时配置（非 developerMode）暴露：到期字段、提前/回看天数、批次、最小间隔、分层提醒列表——符合「业务向导优先、脚本进高级」偏好。

表 `scroll-x=1040` 保证操作列在窄屏仍可横滑到达。
## 验收检查点

- [ ] 顶栏 legacy alert 可见且可跳业务流程
- [ ] legacyReadOnly 无新增、表单不可改
- [ ] 四统计与筛选/分页联动
- [ ] 表横向滚动可达操作列
- [ ] 定时字段仅在定时类型显示
- [ ] 场景模板可预填
- [ ] embedded 去 pad、藏大标题
## 相关深稿

- [engines](./engines.md)
- [business-process](./business-process.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

> DESIGN：页面根不叠白卡/大 padding；可滚动 flex 子项须 `min-height:0`。
