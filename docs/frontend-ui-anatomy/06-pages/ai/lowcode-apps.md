# 低代码应用（遗留）

**ID**: `PAGE.ai.lowcode_apps`
**源码**: `forge-admin-ui/src/views/ai/lowcode-apps.vue`
**模式/壳**: `PATTERN.card-asset-grid` · 用户壳（遗留；优先应用中心）

## 1. 信息架构与结构树

```text
.lowcode-domain-page
└─ main.domain-main
   ├─ .main-toolbar（域切换/模型入口/新建/AI 创建）
   └─ .apps-board
      ├─ .apps-board-head + .filter-strip
      ├─ .apps-grid
      │   .app-card
      │   ├─ topline 状态
      │   ├─ title-row + .app-mark
      │   ├─ .app-code-grid
      │   ├─ version-row
      │   └─ actions + 更多下拉
      ├─ 空态
      └─ .apps-pagination
└─ AI 创建大弹 min(1280px, 100vw-24) .lc-agent-modal-card
   ├─ topbar（AI logo · 保存指示 · 关闭）
   ├─ .lc-agent-input
   │   chip 行 · form 栅格 · demand 盒 · 开始卡
   └─ .lc-agent-workspace
      ├─ aside.lc-step-rail（步骤点）
      └─ .lc-agent-output
         welcome 能力格 / stream 面板 / result 摘要栅格与列
```

### 面板拆分（AI 创建弹）

| 面板 | 职责 |
|------|------|
| `lc-agent-topbar` | 品牌 + 保存指示 + 关闭 |
| `lc-agent-input` | 需求表单、芯片、开始卡 |
| `lc-step-rail` | 流水线步骤状态 |
| `lc-agent-output` | welcome / stream 双 pre / result 摘要 |
| 列表 `apps-board` | 过滤 + 卡网格 + 分页 |

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 应用网格 | 卡片栅格 | `.apps-grid` |
| AI 弹 | `min(1280px, calc(100vw - 24px))` | modal style |
| 步骤轨 | 左侧 step-item · orderNo 圆点 | `.lc-step-rail` |
| 能力格 | 理/模/页/验 四格 | `.lc-capability-grid` |
| 开始卡 | primary 大按钮 | `.lc-agent-start-card` |
| 流式 pre | `.lc-stream-content` | 滚动 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表过滤 | filter-strip | 条件 |
| AI 创建中 | stream + step status | generate |
| step pending/active/done | `is-${status}` | 流水线 |
| 有结果 | summary-grid + mini-list | aiCreateResult |
| 卡片更多 | dropdown | 编辑/删/发布 |

## 4. 交互步骤

1. 浏览应用卡；过滤；分页。
2. 普通新建或「AI 创建」开 1280 弹。
3. 填需求 → 开始 → 看步骤轨与流式推理/正文。
4. 结果确认落域/模型/页 → 关闭回列表。
5. 可跳 `/ai/lowcode-models`。

## 5. 子组件与数据依赖

页面内聚；API 生成草稿与应用 CRUD。影响 UI：`apps[]`、`aiCreateLoading`、`aiReasoningContent`、`aiRawContent`、步骤 `status`。

## 6. 空态 / Loading / 错误

- 网格空；welcome 四能力；stream empty 文案。
- 生成 loading；失败 toast，保留已流内容。

## 7. 响应式与暗色

- 弹 100vw-24；窄屏 step-rail 可改上置。
- 暗色卡/流式底。

## 8. 跨库复刻清单

- [ ] 卡片板 + **1280 AI 弹**（输入 | 步骤轨 | 输出）三截
- [ ] 步骤状态机与流式双 pre
- [ ] 标注遗留；引导应用中心
- [ ] 禁色条按钮堆叠


## 复刻备忘（AI 域）

1. 外框交给用户壳 / SystemPageLayout，页面勿自加整页白卡 padding。
2. 字典列统一 DictTag；头像/Logo 用 AuthImage。
3. 弹层宽度写死在 §2；换库保持相对阶梯。
4. 暗色下选中态、气泡、卡片边使用页面 CSS 变量（见源码 `:global(.dark)`）。
5. 空态给下一步 CTA（新建/配置），禁止只放插画。
6. Loading 用局部 spin；流式输出区单独滚动。
7. 权限按钮与 `@SaCheckPermission` / `v-hasPermi` 资源码对齐。
8. 本文件 ID `lowcode-apps` 与路由文件名一致，索引见 [ai.md](../ai.md)。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

- 核对：`views/ai/lowcode-apps.vue` 与本节结构树。

