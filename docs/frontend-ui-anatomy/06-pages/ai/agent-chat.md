# 智能体对话

**ID**: `PAGE.ai.agent_chat`
**源码**:
- `forge-admin-ui/src/views/ai/agent-chat.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/SessionSidebar.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/MessageList.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/MessageBubble.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/ChatInput.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/ChatRunTrace.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/ThinkingBlock.vue`
- `forge-admin-ui/src/views/ai/components/agent-chat/ToolCard.vue`
**模式/壳**: `PATTERN.custom` · 用户壳内定高对话工作台（非 AiCrud）

## 1. 信息架构与结构树

```text
.agent-chat-page
  height: calc(100vh - 120px)；圆角 16；边 --border；双层阴影
  CSS 变量：--primary #2563eb · --primary-hover #1d4ed8
            --border #e8ebf0 · --chat-col 760px · --bg-soft #f8fafc …
├─ SessionSidebar.chat-sidebar  width 280
│   ├─ .sidebar-header（新建会话）pad 16×14×12
│   ├─ 搜索
│   └─ .session-list 滚动（scrollbar thin 10）
│      分组标题 pad 8×12×4
│      .session-item pad 9×12 · active
│      ops：置顶 / 重命名 / 删
│      empty / loading / end
└─ .chat-main  flex column · min-width 0
   ├─ .chat-header pad 14×22 · 底边 --border
   │   左：agent 选择 · 名 14/600 · model Tag · desc 12 max 460
   │   右：conn-dot 6×6（conn-info 脉冲 1.2s）
   ├─ MessageList
   │   MessageBubble · ThinkingBlock · ToolCard · ChatRunTrace
   ├─ ChatInput（发送 / 停止）
   └─ 无会话：.empty-state（字 14 · gap 12）
└─ NModal（重命名等）
```

滚动：侧栏列表、消息区各自滚动；header / 输入固定。

### 面板拆分

| 面板 | 职责 | 关键尺寸/交互 |
|------|------|----------------|
| `SessionSidebar` | 会话资产 | 宽 **280**；分组；无限滚 |
| `chat-header` | 智能体身份 + 连接态 | pad 14×22；desc≤460 |
| `MessageList` | 历史与流式 | 限宽阅读列 `--chat-col` |
| `ThinkingBlock` | 推理折叠 | 用时秒 / 思考中 |
| `ToolCard` / `ChatRunTrace` | 工具调用轨迹 | 嵌在助手消息 |
| `ChatInput` | 输入发送停止 | 底栏固定 |

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页高 | `calc(100vh - 120px)`；圆角 **16** | `.agent-chat-page` |
| 主色 | `#2563eb` / hover `#1d4ed8` | `--primary` |
| 浅底 | `#eff4ff` / `#e0e9ff` | `--primary-light/soft` |
| 边框 | `#e8ebf0` / strong `#d7dce4` | `--border` |
| 文案 | strong `#0f172a` · body `#334155` · muted `#6b7280` | |
| 侧栏 | **280px**；头 `16px 14px 12px` | SessionSidebar |
| 会话项 | pad `9px 12px` | `.session-item` |
| 连接点 | 6×6；margin-right 5 | `.conn-dot` |
| 头名/描述 | 14/600 · 12 muted | |
| 对话列 | `--chat-col: 760px` | 内容限宽 |
| 阴影 | `0 1px 2px rgba(15,23,42,.03), 0 12px 32px rgba(15,23,42,.06)` | |
| 暗色表面 | `#131c2b`；border `#26303f`；bg-soft `#0f1826` | `:global(.dark)` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 会话选中 | item.active | 点击 |
| 连接中 | conn-info 脉冲 | SSE/WS |
| 流式 | 气泡 typing / 停用发送 | streaming |
| 思考 | ThinkingBlock open | reasoning |
| 工具 | ToolCard / RunTrace | toolCalls |
| 空会话 | empty-state | 无 session |
| 侧栏加载/到底 | loading / end | 分页滚 |
| 置顶 | session-pinned 标 | pin |

## 4. 交互步骤

1. 从智能体工作台「对话」带 agent 进入；或本页选智能体。
2. 新建/选会话；搜侧栏；置顶/重命名（Modal）/删。
3. ChatInput 发送 → 流式回显；可停止；看推理与工具卡。
4. 滚侧栏加载更多会话；断线看 conn-dot。
5. 快捷：输入区 Enter 发送（以组件为准）；无全局快捷键。

## 5. 子组件与数据依赖

| 组件 | 职责 / UI 相关 |
|------|----------------|
| `SessionSidebar` | sessions、currentSessionId、agentNameMap、pinned |
| `MessageList`/`MessageBubble` | 角色气泡 |
| `ChatInput` | 发送/停止；disabled 随 chatSending |
| `ThinkingBlock` | reasoning 文本与时长 |
| `ToolCard`/`ChatRunTrace` | 工具与资源 |

影响 UI：`connectionState.type`、`currentAgent.modelName/description`、`messageCount`。

## 6. 空态 / Loading / 错误

- 无会话：主区 empty「选择或新建会话」；侧栏「暂无会话」。
- 历史/流式局部 loading；发送失败 toast，可重试。
- 连接失败：头区状态 + 提示，不整页遮罩。

## 7. 响应式与暗色

- 主列 `min-width:0`；窄屏可藏侧栏（产品若加抽屉跟壳）。
- 描述 460 在窄屏自然截断。
- 暗色：整套页面 CSS 变量覆盖（见 §2）；选区 `rgba(37,99,235,.18)`。

## 8. 跨库复刻清单

- [ ] 280 侧栏 + 定高 16 圆角对话壳 + `--chat-col` 阅读列
- [ ] conn-dot / 流式停止 / 思考 / 工具轨迹
- [ ] 会话分组、置顶、重命名 Modal
- [ ] 可替换 Markdown 气泡；不可丢与 agent 工作台消息协议一致
- [ ] Never：把调试面板与独立对话拆成两套互不兼容的消息模型
