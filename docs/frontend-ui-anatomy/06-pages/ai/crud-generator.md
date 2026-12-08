# CRUD 生成器

**ID**: `PAGE.ai.crud_generator`
**源码**:
- `forge-admin-ui/src/views/ai/crud-generator.vue`
- `forge-admin-ui/src/views/ai/crud-generator.css`（冰蓝局部主题）
- `forge-admin-ui/src/views/ai/crudGeneratorLocalComponents.js`（若存在）
- 相关弹层：`ImportDbTableModal`、`SchemaFieldEditor`、`AiGenerateConfigModal` 等
**模式/壳**: `PATTERN.custom` · 左会话历史 + 右生成对话；用户壳内定高

## 1. 信息架构与结构树

```text
.crud-generator-page  flex；定高约 calc(100vh-100)；--bg-page 渐变底
├─ .generator-sidebar 宽 260（可 collapsed）
│   ├─ .sidebar-header
│   │   展开：标题 + 新建会话；底 2px 渐变装饰线（cyan→primary→indigo 0.3）
│   │   折叠：仅圆钮展开
│   └─ 展开体
│      .sidebar-section-title + 折叠钮
│      .session-list 滚动
│         .session-item.active
│         title（configKey）· meta（tableName · time）· 删 tiny
│      .empty-tip
└─ .generator-main
   ├─ .chat-area
   │   ├─ .stage-progress（generating 时）
   │   │   .stage-step + .stage-step-dot + label
   │   └─ .message-list                    ← 滚动容器
   │      .message.user|assistant
   │      ├─ .message-avatar（user / ai）
   │      ├─ .stage-indicator
   │      ├─ .reasoning-section（可折；duration 秒）
   │      └─ .message-bubble ± typing
   └─ 底栏输入 / 配置入口 / 结果操作
└─ 弹层：配表、Schema、生成配置…
```

### 面板拆分

| 面板 | 职责 | 关键交互 |
|------|------|----------|
| `generator-sidebar` | 历史会话 | 折叠 0.3s；删会话 stopPropagation |
| `stage-progress` | 多阶段进度 | `currentStageIndex` active/done |
| `message-list` | 对话与推理 | 推理头点击 `expandedReasonings` |
| 配表/Schema 弹 | 结构化输入 | 写入 session metadata |
| 结果区 | 预览/落地配置 | 衔接 `crud-page` 运行时 |

## 2. 尺寸与样式 Token

局部主题在 `crud-generator.css`，**须隔离**，勿泄漏改写全局 `--primary-color`：

| Token | 值 |
|-------|-----|
| `--b-primary` / `--b-deep` | `#3b82f6` / `#1d4ed8` |
| `--b-cyan` / `--b-indigo` / `--b-orchid` | `#06b6d4` / `#4f46e5` / `#8b5cf6` |
| `--bg-page` | `#f2f7fc` |
| `--border-pale` / `--border-soft` | `#e2edf7` / `#cde2f4` |
| `--text-main/soft/muted` | `#0f172a` / `#334155` / `#64748b` |
| `--shadow-blue` / `--shadow-card` | 蓝柔影 / 轻卡影 |

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页底 | `linear-gradient(160deg, #f2f7fc …)` | `--bg-page` |
| 侧栏 | 宽 **260**；blur 20；右边 `--border-pale`；折叠 transition **0.3s** | `.generator-sidebar` |
| sidebar-header | pad `20px 16px`；底装饰渐变 opacity 0.3 | |
| 会话项 | active 用 `--bg-selected`；delete tiny | `.session-item` |
| 阶段点 | `.stage-step-dot` + label | progress |
| 推理头 | icon 16；toggle 16 | `.reasoning-*` |
| 头像 | user / ai 两套圆标 | `.avatar` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| sidebarCollapsed | 侧栏收窄/仅圆钮 | 头按钮 |
| generating | stage-progress + typing | 提交生成 |
| stage index | step active/done | `currentStageIndex` |
| reasoning 展开 | `expandedReasonings[i]` | 点击头 |
| 会话空 | empty-tip | 无历史 |
| 选中会话 | item.active；带 configKey/表名 | 点击 |
| 成功/失败 | success/danger 局部色 | 生成结果 |

## 4. 交互步骤

1. 新建会话或点历史（展示 configKey、tableName meta）。
2. 打开配表/Schema 弹层完善结构化上下文。
3. 输入需求发送 → 看阶段条与推理折叠 → 收结果。
4. 可迭代追问；删会话；折叠侧栏扩主区。
5. 产物可落到运行配置，供 `PAGE.ai.crud_page` 消费。

## 5. 子组件与数据依赖

| 依赖 | UI 相关 |
|------|---------|
| 会话列表 API | sidebar；`metadata.configKey/tableName` |
| 流式生成 | `messages[]`、`reasoning`、`streaming` |
| `ImportDbTableModal` / `SchemaFieldEditor` | 配表 |
| `AiGenerateConfigModal` | 生成参数 |
| LocalComponents | 步骤/预览注册 |

影响 UI：`sessionId`、`generating`、`currentStageIndex`、气泡角色。

## 6. 空态 / Loading / 错误

- 无会话：sidebar empty-tip；主区引导新建。
- 生成中：禁用重复提交；阶段条可见。
- 失败：toast/alert，保留已有气泡与推理文本。

## 7. 响应式与暗色

- 窄屏默认 `sidebarCollapsed`，主区优先。
- 皮肤偏浅色科技蓝；暗色需另套 `--b-*` 映射（现状可能不完整，复刻时补 `.dark`）。
- 消息区 `min-width:0` 防撑破 flex。

## 8. 跨库复刻清单

- [ ] 260 可折叠会话侧栏 + 定高主对话
- [ ] 阶段条 + 推理折叠 + typing
- [ ] metadata 展示 configKey / 表名
- [ ] **隔离** `--b-*` 局部色板，Never 泄漏整站 token
- [ ] 可替换流式协议与预览控件
- [ ] 与 `crud-page` 运行配置衔接，勿只做一次性聊天
