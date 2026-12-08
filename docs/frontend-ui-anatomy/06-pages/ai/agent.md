# 智能体

**ID**: `PAGE.ai.agent`
**源码**:
- `forge-admin-ui/src/views/ai/agent.vue`
- `forge-admin-ui/src/views/ai/components/AgentConfigForm.vue`
- `forge-admin-ui/src/views/ai/components/AgentResourceBindingPanel.vue`
**模式/壳**: `PATTERN.card-asset-grid` + 工作台切换 · 用户壳

## 1. 信息架构与结构树

```text
.agent-console-page
├─ viewMode=market：.resource-main.agent-market
│   ├─ header.resource-heading（bot 图标 + 标题/说明）
│   ├─ .resource-query（搜索 input + 状态下拉 + 新建）
│   ├─ .resource-result-meta
│   ├─ .resource-scroll                    ← 滚动容器
│   │   └─ spin → .resource-grid
│   │        .resource-card
│   │        ├─ header（图标 · 标题 · 状态 Tag）
│   │        ├─ body（描述 · binding · secondary）
│   │        └─ footer（启用 · 配置/对话/更多）
│   │   空：.resource-empty + CTA
│   └─ footer.resource-pagination
└─ viewMode=workbench：.agent-workbench
   ├─ header.workbench-header
   │   返回 · 标题/副标题 · 动作（设置/对话…）
   └─ .workbench-body（双栏）
      ├─ .orchestration-panel → AgentConfigForm
      │    模型/路由/参数 · 打开工具数/问题数/上下文预览
      │    @open-tools / @open-context → 弹层
      └─ .chat-panel「调试与预览」
         ├─ chat-header（hint 已发布可试聊 · 新会话）
         ├─ .chat-scroll ← 滚动
         │   消息 meta · reasoning details · ChatRunTrace · 气泡
         └─ 输入发送
└─ 同级弹层：工具绑定 / 上下文配置 / AgentResourceBindingPanel 等
```

### 面板拆分

| 面板 | 职责 | 关键交互 |
|------|------|----------|
| 市场 `resource-*` | 卡片资产浏览 | 搜/筛/分页/启用/进工作台 |
| `AgentConfigForm` | 编排主表单 | 供应商·模型·路由策略·计数徽章 |
| `chat-panel` | 页内试聊 | 与 agent-chat 独立；发布态才鼓励试聊 |
| `AgentResourceBindingPanel` | 工具/资源绑定 | 由表单事件或侧动作打开 |
| 工具/上下文 Modal | 列表多选绑定 | 计数回写 Form props |


## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 市场网格 | auto-fill 卡片栅格；滚动区独立 | `.resource-grid` |
| 查询区 | fields + actions 横排 | `.resource-query` |
| 卡片 | 头/体/底分区；描述多行截断 | `.resource-card` |
| 工作台头 | 返回箭头 + 标题组 | `.workbench-header` |
| 编排面板 | 左/主配置区 | `.orchestration-panel` |
| 空态图标 | bot lucide | `.resource-empty__icon` |

（具体 px 以 `agent.vue` scoped 中 resource-* / workbench-* 为准：卡片圆角、头图尺寸、间距 12–16 档。）

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| market/workbench | 整页切换 | 新建/配置进入；返回 |
| agentLoading | 列表 spin | 拉页 |
| 空市场 | empty + 新建 | list=[] |
| 启用/停用 | 卡脚开关/Tag | 行操作 |
| 绑定摘要 | binding 行 | 资源数 |
| 保存配置 | 工作台按钮 loading | 提交 |

## 4. 交互步骤

1. 市场浏览/搜索/筛选 → 分页。
2. 「新建」或卡片「配置」→ workbench；填 AgentConfigForm。
3. 绑定模型/工具/知识 → BindingPanel。
4. 保存后可「对话」跳 `agent-chat`（带 agent）。
5. 返回市场；更多菜单：删/复制等。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AgentConfigForm` | 基础/模型/提示词等 |
| `AgentResourceBindingPanel` | 资源绑定 |
| 分页对象 | `pagination.itemCount` |

影响 UI：`agentCode`、`modelName`、`description`、启用态、绑定计数。

## 6. 空态 / Loading / 错误

- 市场 empty CTA；工作台无 agent 时不应进入。
- 列表/保存 loading；错误 toast。

## 7. 响应式与暗色

- 窄屏：query 改堆叠；网格少列。
- 暗色：resource 卡边/选中跟 AI 资源控制台同系变量。

## 8. 跨库复刻清单

- [ ] market ↔ workbench 双态
- [ ] 卡片网格 + 分页 + 空态 CTA
- [ ] 配置表单与资源绑定分面板
- [ ] 可替换卡片；不可丢「配置/对话」双入口


## 复刻备忘（AI 域）

1. 外框交给用户壳 / SystemPageLayout，页面勿自加整页白卡 padding。
2. 字典列统一 DictTag；头像/Logo 用 AuthImage。
3. 弹层宽度写死在 §2；换库保持相对阶梯。
4. 暗色下选中态、气泡、卡片边使用页面 CSS 变量（见源码 `:global(.dark)`）。
5. 空态给下一步 CTA（新建/配置），禁止只放插画。
6. Loading 用局部 spin；流式输出区单独滚动。
7. 权限按钮与 `@SaCheckPermission` / `v-hasPermi` 资源码对齐。
8. 本文件 ID `agent` 与路由文件名一致，索引见 [ai.md](../ai.md)。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

- 核对：`views/ai/agent.vue` 与本节结构树。

