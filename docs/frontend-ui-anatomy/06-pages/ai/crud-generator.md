# AI CRUD / 页面生成器

**ID**: `PAGE.ai.crud_generator`  
**源码**:
- `forge-admin-ui/src/views/ai/crud-generator.vue`
- `forge-admin-ui/src/views/ai/crud-generator.css`（冰蓝主题变量）
- `crudGeneratorLocalComponents.js` / 生成器子组件
**模式/壳**: `PATTERN.custom` · 左栏历史 + 主画布；用户壳内定高

## 1. 信息架构与结构树

```text
.crud-generator-page (flex；h: calc(100vh-100)；渐变页底)
├─ .generator-sidebar (宽 260；可 collapsed)
│  ├─ .sidebar-header：标题 + 折叠；底渐变 2px 装饰线
│  ├─ 历史/会话列表 section
│  └─ …
└─ 主区：提示输入 / 生成步骤 / 预览或代码结果
```

滚动：侧栏列表自滚；主区内容自滚。

### 面板拆分

| 面板 | 职责 |
|------|------|
| `generator-sidebar` | 会话列表；可折叠 |
| `stage-progress` | 生成阶段可视化 |
| `message-list` | 用户/助手气泡 + 推理折叠 + typing |
| 配表弹层 | ImportDbTable / SchemaField 等 |

## 2. 尺寸与样式 Token

本页使用**局部主题变量**（`:root` 于 css 文件，复刻须隔离以免污染全局）：

| Token | 值 |
|-------|-----|
| `--b-primary` / `--b-deep` | `#3b82f6` / `#1d4ed8` |
| `--b-cyan` / `--b-indigo` / `--b-orchid` | `#06b6d4` / `#4f46e5` / `#8b5cf6` |
| `--bg-page` | `#f2f7fc` |
| `--border-pale` / `--border-soft` | `#e2edf7` / `#cde2f4` |
| `--text-main/soft/muted` | `#0f172a` / `#334155` / `#64748b` |
| `--shadow-blue` / `--shadow-card` | 蓝柔影 / 轻卡影 |

| 元素 | 尺寸 |
|------|------|
| 页底 | `linear-gradient(160deg, #f2f7fc …)` |
| 侧栏 | 宽 **260**；blur 20；右边 `--border-pale`；折叠 transition 0.3s |
| sidebar-header | pad `20 16`；底装饰渐变 cyan→primary→indigo opacity 0.3 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| sidebarCollapsed | 侧栏收窄/藏文案 | 头按钮 |
| 生成中 | 主区 loading/步骤 | 提交提示 |
| 历史选中 | `--bg-selected` | 点历史项 |
| 成功/失败 | success/danger 色变量 | 生成结果 |

## 4. 交互步骤

1. 选或新建生成会话（侧栏）。
2. 输入需求 → 生成 → 预览/应用产物。
3. 折叠侧栏获更大画布。

## 5. 子组件与数据依赖

LocalComponents 注册的步骤条、预览、历史 API。与 `crud-page` 运行时配置衔接。

## 6. 空态 / Loading / 错误

无历史 empty；生成中骨架/spin；错误 alert。

## 7. 响应式与暗色

侧栏优先；本皮肤偏浅色科技蓝——暗色需另套变量映射（现状可能不完整）。

## 8. 跨库复刻清单

- [ ] 必须：260 历史侧栏 + 定高生成主区
- [ ] 必须：局部色板与全局 `--primary-color` 并存时隔离
- [ ] 可换：生成流水 UI
- [ ] Never：把 `--b-*` 泄漏改写整站 token
