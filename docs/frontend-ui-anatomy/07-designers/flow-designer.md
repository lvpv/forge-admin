# 设计器：审批流程

**ID**: `DESIGNER.flow`  
**源码**: `components/flow-designer/`（`DingFlowDesigner.vue`、`canvas/`、`nodes/`、`panel/`、`shelf/`、`viewer/`）  
**入口页**: `views/flow/design.vue`（可切 BPMN `FlowModeler`）  
**依据**: DESIGN §11  

**写透分册**：[flow-designer/](./flow-designer/README.md) — [画布](./flow-designer/canvas.md) · [节点](./flow-designer/nodes.md) · [节点架](./flow-designer/shelf.md) · [面板索引](./flow-designer/panels.md)

## 结构

```text
顶栏 FlowCanvasHeader：返回 / 名称 / 保存发布 / 撤销重做
左 NodeShelf：节点库（NODE_MENU_GROUPS 基础+高级）
中 FlowCanvas：节点层 + EdgeLayer（线在节点下）
右 NodeConfigDrawer：左导航+右表单的「更多设置」
角：缩放、适应画布；模式工具条 CanvasModeToolbar
```

## 节点视觉

- 白底、中性边框、**6px** 圆角；约 **200×56** 双行（图标+标题/摘要）
- 类型色仅小图标：发起蓝 / 审批琥珀 / 条件绿 / 抄送紫 — 统一 `node-presentation.js`
- 选中与主操作仍用全局主题色；无左侧色条、无彩色整卡

## 画布交互

| 动作 | 行为 |
|------|------|
| 拖入节点 | 从 shelf 放到画布 |
| 拖节点 | 对齐辅助线+轻吸附；碰撞松手就近让位 |
| 连线 | 端口手动连；锚点 ~6px；选中端点 r≈4.5 可改接 |
| 选中节点 | 右侧「添加」22×22；与「更多」同规格 |
| 添加菜单 | 与 shelf 同组；含「连接线」工具 |
| 网关加分支 | 旁侧按钮+紧邻浮层箭头锚点 |
| Delete | 删线/拐点；普通节点删后重连；网关软删 |
| 自动布局 | 垂直 ~72px（分支标注 84）、水平 ~96；可撤销 |

## 连线样式

- 主线灰蓝实线 `#5b6f86`；回退浅灰蓝虚线
- 线层 z 低于节点；预览/对齐线可更高
- 绕卡间距约 12px；减少交叉

## 属性面板

- 左导航紧凑单行；状态进 meta
- 字段限宽左对齐
- 面板模块：审批人/多人/权限/表单权限/条件/抄送/逾期/监听/脚本/服务/子过程/打印策略/合并审批 Modal 等
- 每个面板文件用途见 [panels.md](./flow-designer/panels.md)（含 `NodeConfigDrawer`、`ApproverConfig`、`ConditionConfig` 等深稿）

## 跨库复刻

先实现自由画布+端口连线+节点卡片密度，再移植 BPMN 往返；颜色只维护一份 presentation 表。
