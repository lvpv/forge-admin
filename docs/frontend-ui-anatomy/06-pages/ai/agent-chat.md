# 智能体独立对话

**ID**: `PAGE.ai.agent_chat`  
**源码**: `forge-admin-ui/src/views/ai/agent-chat.vue`  
**模式/壳**: `PATTERN.custom` · 用户壳；定高聊天壳（非 AiCrud）

## 1. 信息架构与结构树

```text
.agent-chat-page (h: calc(100vh-120); 圆角 16；边框壳)
└─ .chat-main
   ├─ .chat-header (pad 14 22)
   │  ├─ left：conn-dot 6 + 连接信息 · agent 名 · model-tag · 描述≤460
   │  └─ right：工具按钮簇
   ├─ 消息列表 / .empty-state
   └─ 输入区（发送 / 停止）
```

滚动：消息区自滚；header/输入固定。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | `calc(100vh - 120px)`；圆角 **16** | 边框壳 |
| header | pad `14px 22px` | — |
| 连接点 | 6×6 圆 | 在线色态 |
| 描述 | max-width 460；ellipsis/多行策略见 scoped | — |
| empty | 居中示意 + 文案 | — |

气泡/输入精确尺寸见文件后半 scoped（长文件，复刻时对照消息 row 类名）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 连接中/已连 | conn-dot 色 | WS/SSE |
| 发送中 | 停用发送 / 显示停止 | chatSending |
| 空会话 | empty-state | 无消息 |
| agent/model | 头区标签 | 路由 query / 加载详情 |

## 4. 交互步骤

1. 从智能体工作台「独立对话」带 agentId 进入。
2. 建连 → 发消息 → 流式回显 → 可停止。
3. 切换会话/清空（若头区提供）。

## 5. 子组件与数据依赖

页面内聊天实现；智能体详情与会话 API。query 参数绑定 agent。

## 6. 空态 / Loading / 错误

empty-state；连接失败提示；发送错误 Message。

## 7. 响应式与暗色

主列 `min-width:0`；窄屏压缩描述。暗色 token。

## 8. 跨库复刻清单

- [ ] 必须：定高壳 + 头（连接态/模型）+ 消息滚 + 输入
- [ ] 必须：流式与停止
- [ ] 可换：气泡组件
- [ ] 与 agent 工作台调试面板共享协议，避免两套消息模型
