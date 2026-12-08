# QuickActionsPanel

**ID**: `COMP.quick-actions-panel`  
**源码**: `forge-admin-ui/src/components/common/QuickActionsPanel.vue`  
**模式/壳**: 壳层挂件 / 命令面板区块；可嵌抽屉或 Popover

## 1. 信息架构与结构树

```text
.quick-actions-panel
├─ .quick-actions
│  └─ .quick-action-item × N  (:class action-disabled)
│     ├─ .action-icon (bg=action.color)
│     ├─ .action-info → title + shortcut?
│     └─ n-badge? (value, max=99)
├─ .quick-search?          ← showSearch
│  └─ n-input size=large clearable prefix=search
├─ .action-history?        ← showHistory && history.length>0
│  ├─ header「最近操作」+ 清空
│  └─ history-item × ≤5（icon / title / relative time）
└─ .shortcuts-hint?        ← showShortcuts
   └─ shortcut-item × N（desc + kbd[]）
```

滚动：面板自身 column；历史列表短（最多展示 5，内存最多 10）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 面板 | flex 列；pad/gap `--space-4` | — |
| 操作行 | pad `space-3`/`space-4`；圆角 `--radius-lg`；gap `space-3` | hover 背景态见 scoped |
| 图标盒 | `40×40`；min-width 40；圆角 `--radius-lg` | 背景来自 `action.color` |
| 搜索区 | large Input | — |
| 历史块 | pad `space-4`；圆角 `--radius-lg` | 项 pad `space-2/3`；圆角 `--radius-md` |
| 快捷键块 | 同历史块圆角 | `kbd` pad `space-1/2`；圆角 `--radius-sm` |
| Badge | max 99 | Naive NBadge |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| disabled | `.action-disabled`；点击 noop | `action.disabled` |
| 搜索过滤 | 列表缩为 title/description 命中 | `searchKeyword` |
| 历史空 | 整块不渲染 | length=0 或 showHistory=false |
| 历史持久化 | localStorage `quick-actions-history` | add/clear |
| Ctrl+K | 聚焦 `.quick-search input` | document keydown |
| Ctrl+/ | `emit('toggle')` | 由父显隐面板 |

## 4. 交互步骤

1. 父传入 `actions`（或 expose `addAction`/`removeAction`）。
2. 点击项：若 disabled 返回；否则 `addToHistory` → `handler()` 或 `useMenu().handleMenuSelect(key, path)` → `emit('action')`。
3. 点历史：有 path 则菜单跳转。
4. 清空：清数组并 `removeItem('quick-actions-history')`。
5. 卸载：移除 keydown。

默认快捷键提示文案：搜索 Ctrl+K；面板 Ctrl+/；新建 Ctrl+N；刷新 Ctrl+R（提示区；后两者需业务自行绑定）。

## 5. 子组件与数据依赖

**Props**

| 名 | 类型 | 默认 |
|----|------|------|
| actions | Array | [] |
| showSearch | Boolean | true |
| showHistory | Boolean | true |
| showShortcuts | Boolean | true |

**action 形状**: `{ key, title, icon, color?, shortcut?, badge?, disabled?, description?, handler?, path? }`

**Emits**: `action` · `search` · `toggle`  
**Expose**: `addAction` · `removeAction` · `clearHistory` · `focusSearch`

依赖：`useMenu` 路由选择。

## 6. 空态 / Loading / 错误

- 无 actions 且无搜索命中：空列表（无 IllustratedEmpty，由父决定）。
- history JSON 解析失败：console.error，不炸面板。

## 7. 响应式与暗色

全 token 色；窄屏由父容器限宽。勿在面板内再套白卡（父级 chrome 负责）。

## 8. 跨库复刻清单

- [ ] 必须：搜索 / 历史(localStorage) / 快捷键提示三块可关
- [ ] 必须：handler 与 path+菜单选中双通道
- [ ] 必须：Ctrl+K / Ctrl+/ 行为或等价
- [ ] 可换：Badge、Input、图标集
- [ ] Never：把历史 key 写成业务耦合硬编码（仅 `'quick-actions-history'` 存储键）
