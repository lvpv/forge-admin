# GlobalLoadingOverlay

**ID**: `COMP.global-loading-overlay`  
**源码**:
- `forge-admin-ui/src/components/common/GlobalLoadingOverlay.vue`
- `forge-admin-ui/src/composables/useGlobalLoading`（active / message API）
**模式/壳**: 全局 Teleport；与页面局部 `n-spin` 正交

## 1. 信息架构与结构树

```text
Teleport → body
└─ Transition name=global-loading-fade
   └─ .global-loading-overlay? (v-if active)
      └─ .global-loading-panel
         ├─ .global-loading-spinner
         └─ .global-loading-text ← message
```

滚动：遮罩 `position:fixed; inset:0`；页面滚动被 pointer/wheel 拦截。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| overlay z | `100000` | 高于抽屉/模态常规层 |
| 背景 | `rgba(15,23,42,.38)` + 主色径向 10% @ center→transparent 34% | `--primary-color` fallback `#165dff` |
| 模糊 | `backdrop-filter: blur(2px)` | — |
| panel | flex 列居中；pad 0；`min-width:0` | `--text-primary` |
| spinner | `48×48`（`--size:1px` ×48）；主色填充；影 主色 32% | 动画 `global-loading-rotate 1s linear`；形态在方角↔圆间插值 |
| 文案 | max-width `min(70vw,420)`；line-height 1.5 | — |
| fade | enter/leave opacity | `.global-loading-fade-*` |
| ≤768 | spinner 仍 48 逻辑；panel 无额外 pad | — |

暗色：遮罩略提亮主色径向（源码 dark 分支约 18% mix）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| inactive | 无 DOM（v-if） | `useGlobalLoading().active=false` |
| active | 全屏遮罩 + spinner + message | composable 打开 |
| message 变更 | 文案更新；`aria-live=polite` | 长任务阶段文案 |
| 交互锁 | capture 拦截 click/dblclick/mouse/pointer/touch/wheel/keydown | active watch immediate |

## 4. 交互步骤

1. 业务调用 composable `open(message)` / `close()`（具体 API 名以 composable 为准）。
2. `active=true` → 挂 document capture 监听 → 任意交互 `preventDefault + stopPropagation (+ stopImmediatePropagation)`。
3. `active=false` 或组件卸载 → 卸监听；Transition 淡出后销毁节点。

禁止：在 overlay 内放可点按钮（设计为纯阻塞）。

## 5. 子组件与数据依赖

- 无 props；状态全来自 `useGlobalLoading`。
- a11y：`role=status` `aria-busy=true` `aria-live=polite`。
- 挂载点：App 根级一次即可。

## 6. 空态 / Loading / 错误

本组件即全局 Loading；错误应用 Message/Dialog，不要复用本遮罩当错误页。

## 7. 响应式与暗色

窄屏保持居中文案换行；暗色仅调径向/对比，不改 z-index 策略。

## 8. 跨库复刻清单

- [ ] 必须：Teleport + 极高 z-index + 捕获阶段阻断
- [ ] 必须：可配置文案 + 淡入淡出
- [ ] 可换：spinner 视觉（骨架/环形）
- [ ] Never：用局部 spin 冒充「不可返回的全局锁」
