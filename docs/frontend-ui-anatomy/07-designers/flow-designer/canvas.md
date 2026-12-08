# 流程画布

**ID**: `DESIGNER.flow.canvas`
**源码**:
- `components/flow-designer/canvas/FlowCanvas.vue`
- `EdgeLayer.vue` / `EdgePath.vue` / `edge-route.js` / `orthogonal-path.js` / `layout-engine.js`
- `FlowCanvasHeader.vue`、`CanvasModeToolbar.vue`、`AddNodeButton.vue` / `AddNodePopover.vue` / `BranchAddButton.vue`
- `BranchHeader.vue`、`MergeNode.vue`、`CanvasLinkPreview.vue`、`NodeContextMenu.vue`、`NodeRenderer.vue`
**模式/壳**: `DESIGNER.flow` 中栏；自由画布 + 正交连线

## 1. 信息架构与结构树

```text
FlowCanvas（overflow 自滚 / 平移缩放）
├─ EdgeLayer（z 低于节点）
│  └─ EdgePath：主线实线 / 回退虚线 / 选中端点 / 拐点
├─ NodeRenderer 层 → 各 *Node.vue → NodeCard
├─ BranchHeader / MergeNode / BranchAddButton（网关旁）
├─ AddNodeButton（选中旁 22×22）+ AddNodePopover（与 shelf 同组）
├─ CanvasLinkPreview（连线预览）
├─ CanvasModeToolbar（选择 / 连线）
├─ 对齐辅助线 alignment-guides
└─ NodeContextMenu（删/复制/更多设置…）
```

滚动：画布视口平移；节点内容不内滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 节点默认 | ≈200×56；白底；中性边；圆角 **6px** |
| 类型色 | 仅小图标：发起蓝 / 审批琥珀 / 条件绿 / 抄送紫 |
| 端口锚点 | ~6px；选中端点 r≈4.5 可改接 |
| 添加钮 | 22×22，与「更多」同规 |
| 主线 | `#5b6f86` 实线；回退浅灰蓝虚线；绕卡 ≈12px |
| 自动布局 | 垂直 ~72（分支标 84）、水平 ~96 |
| 选中 | 主题色描边/手柄，无整卡染色 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 拖节点 | 对齐辅助线 + 轻吸附；碰撞松手让位 | pointer drag |
| 连线模式 | 预览线 CanvasLinkPreview | tool=connect / 端口拖出 |
| 选中边 | 端点可改接；可删拐点 | 点击边 |
| 选中节点 | 旁侧添加钮；可开配置抽屉 | 点击 / 双击 |
| 网关软删 | 保留结构策略 | Delete |
| readonly | 禁拖禁连禁删 | 查看器 |

## 4. 交互步骤

1. 从 NodeShelf 拖入或点选中旁「＋」菜单添加节点。
2. 端口拖出连线，或工具条切「连线」模式。
3. 网关旁 BranchAddButton 加分支；标签可点开 ConditionConfig（`focusEdgeId`）。
4. Delete：删线/拐点；普通节点删后重连；网关软删。
5. 自动布局写入历史，可撤销（栈约 50）。
6. 「更多设置」打开 NodeConfigDrawer（draft 编辑）。

## 5. 子组件与数据依赖

- 交互：`useFreeCanvasInteraction`、`useCanvasBranchOverlays`、`designer-layout.js`。
- 数据：`useFlowDesigner` 节点/边数组；历史栈。
- 添加菜单项与 `NODE_MENU_GROUPS` 同源。

## 6. 空态 / Loading / 错误

- 仅默认发起/结束：弱引导「从左侧拖入或点＋添加」。
- 布局/路由失败不崩画布；非法边忽略或提示。

## 7. 响应式与暗色

- 缩放手势 / 适应画布；小屏工具条收纳。
- 暗色：节点底用 `--bg-primary`，线色保持可辨中灰蓝。

## 8. 跨库复刻清单

- [ ] 线层 z 低于节点
- [ ] 自由画布 + 正交路由 + 绕卡
- [ ] 类型色只上图标
- [ ] 添加钮 22×22 规格
- [ ] 配置走 draft 抽屉而非即时脏写

## 9. 快捷键与工具

| 键/工具 | 行为 |
|---------|------|
| Delete / Backspace | 删选中边或节点 |
| 选择工具 | 拖移、框选（若启用） |
| 连线工具 | 点击端口配对 |
| 适应画布 | Header / 角控 |

## 10. 与审批卡片差异

本画布是自由坐标 + 端口，不是纯垂直钉钉条。Viewer（`DingFlowViewer`）可只读复用节点视觉。
