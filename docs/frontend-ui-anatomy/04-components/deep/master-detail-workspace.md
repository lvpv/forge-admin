# MasterDetailWorkspace（深稿）

**ID**: `COMP.master-detail-workspace`  
**源码**: `components/common/MasterDetailWorkspace.vue`

## 1. 结构

```text
section.master-detail-workspace
├─ aside.master-detail-workspace__aside → #aside
├─ div.master-detail-workspace__divider（attached 时）
│  └─ span.master-detail-workspace__grip → i i i（三点）
└─ main.master-detail-workspace__main → #main 或默认插槽
```

## 2. 尺寸与样式

| 项 | 值 |
|----|-----|
| 布局 | CSS Grid：`aside-width` + **8px** + main |
| 外框 | `border: 1px solid var(--border-light)`；`border-radius: 6px`；`background: var(--bg-primary)` |
| 高度 | `height:100%; min-height:0; overflow:hidden` |
| 握柄 | 14×36px；圆角胶囊；三点 3×3 圆；默认 opacity 0.72 scale 0.92 |
| 悬停/拖拽/焦点 | 分隔线主色混合；握柄 opacity1 scale1；点变 `--primary-color`；外晕 3px 主色 16% |
| 动效 | 0.16s ease（inset/颜色/阴影/transform） |
| 分离模式 `attached=false` | 去掉外框与分隔；`gap:8px`；两列独立 |
| 暗色 | 表面 `#0f172a`；分隔 `#334155`；握柄边 `#475569` |
| 窄屏 ≤960px | 单列；aside 行高 `minmax(220px, 36dvh)`；隐藏 divider；aside 底边框 |

CSS 变量：`--master-detail-aside-width` / `--master-detail-collapsed-aside-width` / `--master-detail-main-width`。

## 3. Props / 行为（实现细节）

见 [PATTERN.master-detail](../../03-page-patterns/master-detail.md)。补充：

- 持久化：`localStorage['forge.master-detail.aside-width.'+persistKey]`  
- `maxAsideWidth=0` → `min(480, max(minAside+40, floor(容器宽*0.4)))`  
- `canResize`：resizable ∧ attached ∧ !collapsed ∧ !narrow  
- 指针捕获拖拽；松手写回宽度  
- 键盘左右：`nudgeAside(±8)`

## 4. 状态

`is-collapsed` / `is-separated` / `is-resizing`；divider `is-interactive`；`aria-orientation=vertical`，可 resize 时 `aria-valuenow/min/max` 与 label「拖动调整左侧宽度」。

## 5. 跨库复刻

必须复刻：8px 分隔热区、握柄 affordance、960 堆叠、宽度记忆键协议、左右 `min-height:0`。
