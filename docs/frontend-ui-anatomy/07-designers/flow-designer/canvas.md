# 流程画布

**ID**: `DESIGNER.flow.canvas`
**源码**: components/flow-designer/canvas/FlowCanvas.vue；EdgeLayer.vue / EdgePath.vue；FlowCanvasHeader.vue；CanvasModeToolbar.vue；AddNodeButton.vue / BranchAddButton.vue；layout-engine.js / orthogonal-path.js
**模式/壳**: DESIGNER.flow · 中栏画布

## 1. 信息架构与结构树
```text
FlowCanvasHeader：返回区外由页工具栏；画布内缩放/适应
FlowCanvas
├─ EdgeLayer（z 低于节点）：主线/回退虚线/预览线
├─ NodeRenderer 层
├─ BranchHeader / MergeNode / BranchAddButton
├─ AddNodeButton（选中旁 22×22）+ AddNodePopover
├─ CanvasLinkPreview
├─ CanvasModeToolbar（选择/连线等）
└─ NodeContextMenu
```

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 节点默认 | ≈200×56，白底，中性边，r6 |
| 端口锚点 | ~6px；选中端点 r≈4.5 |
| 添加钮 | 22×22，与「更多」同规 |
| 自动布局 | 垂直~72（分支标 84）、水平~96 |
| 主线色 | `#5b6f86` 实线；回退浅灰蓝虚线 |
| 绕卡间距 | ≈12px |

## 3. 状态表
| 拖节点 | 对齐辅助线+吸附；碰撞让位 |
| 连线模式 | 预览线 |
| 选中边 | 可改接/删拐点 |
| readonly | 禁编 |

## 4. 交互步骤
1. 从 shelf 拖入或点添加菜单。
2. 拖节点对齐；端口连线。
3. 网关旁加分支；Delete 删线/节点（网关软删策略）。
4. 自动布局可撤销（历史栈 max 50）。

## 5. 子组件与数据依赖
useFreeCanvasInteraction、useCanvasBranchOverlays、designer-layout。

## 6. 空态 / Loading / 错误
仅有默认发起/结束时引导加节点。

## 7. 响应式与暗色
缩放手势；小屏工具条收纳。

## 8. 跨库复刻清单
- [ ] 线在节点下
- [ ] 自由画布+正交线
- [ ] 主题色只用于选中/主操作
