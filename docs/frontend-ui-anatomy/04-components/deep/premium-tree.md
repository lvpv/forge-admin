# PremiumTree + PremiumTreeNode + organization-tree-icons

**ID**: `COMP.premium-tree` · `COMP.premium-tree-node` · `COMP.organization-tree-icons`  
**源码**:
- `forge-admin-ui/src/components/common/PremiumTree.vue`
- `forge-admin-ui/src/components/common/PremiumTreeNode.vue`
- `forge-admin-ui/src/components/common/organization-tree-icons.js`
**模式/壳**: `PATTERN.master-detail` 左树；选人面板左组织树；`STYLE.tree.selected`

## 1. 信息架构与结构树

```text
.premium-tree [role=tree]
└── PremiumTreeNode ×N
    ├── .tree-guide-vertical? (level>0)
    ├── .premium-tree-row [role=treeitem]
    │   ├── switcher (chevron)
    │   ├── checkbox? (checkable)
    │   ├── icon
    │   ├── copy (title + subtitle?)
    │   ├── meta? (label+value 胶囊)
    │   └── actions? (hover 显)
    └── Transition → children group
```

滚动：树本身不滚；外层容器（如 UserSelectPanel `.panel-left-tree`）负责。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 行 | min-h `28`；pad `2 6 2`；圆角 `4`；左缩进 `level*14+2` | — |
| 选中（亮） | 主色 9% 底 + 主色 20% 细边；无阴影 | `STYLE.tree.selected` |
| hover | 主色 4% 混 `--bg-secondary` | — |
| focus-visible | 主色边 + 2px 光晕 | — |
| 导轨 | `1px` 竖线；left `(level-1)*14+11` | `--border-light` |
| switcher | `18×18`；chevron `15px`；展开旋转 90° | cubic-bezier 0.2,0.8 |
| icon | `18` 盒 / 字 `14`；默认 tertiary | — |
| 标题 | `12px` medium lh18；选中 primary 字重 600 | `--text-secondary` |
| 副标题 | `11px` tertiary | — |
| meta 胶囊 | 圆角 999；边框；`--bg-secondary`；`11px` | — |
| 操作钮 | `22×22`；默认透明；危险 hover 红 10% 底 | — |
| 展开动画 | grid-template-rows 0fr→1fr `0.22s` | prefers-reduced-motion:none |
| 暗色选中 | 蓝半透明底 + **inset 2px 左边条** `#60a5fa` | 仅 dark |

### organization-tree-icons

| 节点 | 图标 |
|------|------|
| 根 (`!parentId` 或 `0`) | `i-lucide:building-2` |
| 有子 / `hasChildren` | `i-lucide:folder-tree` |
| 叶 | `i-lucide:users` |

线性语义，避免厚重结构图标占行。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| selected | 浅主色底+细边（亮）/ inset 左边条（暗） | `selectedKeys[0]` |
| expanded | chevron 90°；子节点网格展开 | `expandedKeys` |
| checked / indeterminate | 原生 checkbox + cascade 半选 | checkable |
| hover actions | actions opacity 0→1 右移收 | hover/focus/selected |
| tone-* | root/folder/menu/action/api 图标色微调 | `getNodeTone` |
| disabled action | opacity 0.45 | action.disabled |

## 4. 交互步骤

1. 单击行：非 checkable → `select`；有子且未展开则自动 expand。
2. checkable：点行切换 check（叶子级联）；点 checkbox 同理。
3. switcher 单独 toggle；`→` 展开 / `←` 折叠；Enter/Space 等同 select。
4. 级联：`cascade=true` 时 checked 归一到叶子；父显示 indeterminate。
5. `cascadeData` 可与展示 `data` 分离（过滤树仍对全量级联）。

## 5. 子组件与数据依赖

PremiumTree props：`data` `cascadeData` `selectedKeys` `expandedKeys` `checkedKeys` `checkable` `cascade` `keyField` `labelField` `childrenField` `getNodeIcon/Meta/Subtitle/Tone` `actions` `showMeta` `showSubtitle`  

Emits：`update:selected-keys` `update:expanded-keys` `update:checked-keys` `select` `check` `action`

默认图标：有子 `folder` / 叶 `file-text`（组织场景请注入 `getOrganizationNodeIcon`）。

## 6. 空态 / Loading / 错误

N/A；父层 `n-spin` + `n-empty`（如选人面板）。

## 7. 响应式与暗色

无自有断点。暗色选中允许 inset 左边条；亮色禁止粗左边条。`prefers-reduced-motion` 关掉过渡。

## 8. 跨库复刻清单

- [ ] 必须：亮色选中 = 浅底+细边，禁止粗左边条（`STYLE.tree.selected`）
- [ ] 必须：行高约 28、缩进 14、线性图标
- [ ] 必须：hover 才露行内操作
- [ ] 必须：组织图标三分法（building / folder-tree / users）
- [ ] 可换：级联算法细节；控件库 Tree
- [ ] 建议：默认只展开当前层，大数据懒加载 `parentId`
