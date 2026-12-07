# MasterDetailWorkspace 主从工作台

**ID**: `COMP.master-detail-workspace`  
**源码**:
- `forge-admin-ui/src/components/common/MasterDetailWorkspace.vue`
**模式/壳**: `PATTERN.master-detail` + 任意 `SHELL.*`（内容区满高）

## 1. 信息架构与结构树

```text
section.master-detail-workspace          ← height:100%; overflow:hidden; 滚动在子区
├── aside.master-detail-workspace__aside  (#aside)  左主对象
├── div.master-detail-workspace__divider  [attached=true]  8px 分隔 + grip
└── main.master-detail-workspace__main    (#main | 默认插槽)
```

- **滚动容器**：组件自身 `overflow:hidden`；左右插槽内自行滚动。
- **分离态** (`attached=false`)：去掉外框与分隔，两侧 `gap:8px` 独立卡片感。
- **窄屏 ≤960px**：改为上下两行（上 aside ≈36dvh / 下 main），隐藏分隔。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 外框 | `1px` 边 + `6px` 圆角；白底 | `--border-light` / `--bg-primary`；`STYLE.surface.panel` |
| 列轨 | `asideWidth` \| `8px` \| `main` | CSS 变量 `--master-detail-aside-width` 等 |
| 默认 aside | `260px`；折叠 `64px` | props |
| 最小/最大 aside | min `200`；max 默认 `min(480, 40%容器)` | props / 运行时 |
| 分隔可视线 | 居中细线；interactive 时 `::before` inset `0 3px` | `--border-light` |
| Grip | `14×36` 胶囊；三点 `3px`；opacity `0.72` | `STYLE.split.grip` |
| Grip hover | 主色边/底 8%；三点变主色；`0.16s` | `--primary-color` |
| 暗色外框 | 背景 `#0f172a`；grip 边 `#475569` | `.dark` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 attached | 连体面板 + 分隔 | `attached=true` |
| collapsed | 左列改用 `collapsedAsideWidth` | `collapsed` |
| separated | 无边框、无 divider、透明底 | `attached=false` |
| resizing | 全区 `col-resize` + user-select:none | pointer down on divider |
| canResize=false | 无 grip、不可拖 | `!resizable` / collapsed / 窄屏 / separated |
| divider hover/focus | 线加粗偏主色 + 外圈光晕 | hover / focus-visible / resizing |
| 窄屏 | 上下堆叠，aside 底部分隔线 | `max-width:960px` |

## 4. 交互步骤

1. 拖拽分隔（左键 pointer capture）→ 实时改 aside 宽 → pointerup 写入 `localStorage`（若有 `persistKey`）。
2. 键盘：分隔 `tabindex=0`；`←/→` 每次 ±8px 并持久化。
3. 折叠由父组件控 `collapsed`；本组件不内置折叠按钮。
4. 无确认/关闭语义；关闭由业务页负责。

## 5. 子组件与数据依赖

| 项 | 说明 |
|----|------|
| Props | `asideWidth`、`collapsedAsideWidth`、`mainWidth`、`collapsed`、`attached`、`resizable`、`minAsideWidth`、`maxAsideWidth`、`persistKey` |
| Slots | `#aside`（传 `{ collapsed }`）、`#main` 或默认 |
| 持久化键 | `forge.master-detail.aside-width.${persistKey}` |
| 事件 | 无 emit；宽度纯内部 |

## 6. 空态 / Loading / 错误

N/A（纯布局壳；空态由 aside/main 内容提供）。

## 7. 响应式与暗色

- ≤960px 禁用拖拽并纵向堆叠。
- 暗色单独覆写背景/分隔/grip；hover grip 仍跟主色。

## 8. 跨库复刻清单

- [ ] 必须：连体 `aside | 8px | main` 网格 + 满高 overflow 边界
- [ ] 必须：三点胶囊握柄与主色 hover（`STYLE.split.grip`）
- [ ] 必须：键盘 ±8px、可选 localStorage 记忆
- [ ] 必须：窄屏上下布局、隐藏分隔
- [ ] 可换：Naive/原生 pointer；任意拖拽实现
- [ ] 可换：折叠按钮 UI（业务侧）
