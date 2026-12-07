# 设计器：审批流程

**ID**: `DESIGNER.flow`  
**源码**: `components/flow-designer/`（`DingFlowDesigner.vue`、`canvas/`、`nodes/`、`panel/`、`shelf/`、`viewer/`）  
**入口页**: `views/flow/design.vue`（可切 BPMN `FlowModeler`）  
**依据**: DESIGN §11；偏好 §6（业务文案优先，表达式进高级）

**写透分册**：[flow-designer/](./flow-designer/README.md) — [画布](./flow-designer/canvas.md) · [节点](./flow-designer/nodes.md) · [节点架](./flow-designer/shelf.md) · [面板索引](./flow-designer/panels.md)

## 1. 信息架构与结构树

```text
顶栏 FlowCanvasHeader：返回 / 名称 / 保存发布 / 撤销重做
左 NodeShelf：节点库（NODE_MENU_GROUPS 基础+高级）
中 FlowCanvas：节点层 + EdgeLayer（线在节点下）
右 NodeConfigDrawer：draft 编辑；底取消/保存
角：缩放、适应画布；CanvasModeToolbar（选择/连线）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 节点卡 | ≈200×56；白底；中性边；**r6**；类型色仅小图标 |
| 端口 / 选中端点 | ~6px / r≈4.5 |
| 添加钮 | 22×22 |
| 主线 / 回退 | `#5b6f86` 实线 / 浅灰蓝虚线；绕卡 ≈12px |
| 自动布局 | 垂直 ~72（分支标 84）、水平 ~96 |
| 配置抽屉 | 宽默认 400；`min(400,max(320,vw-16))` |

类型色表见 [nodes.md](./flow-designer/nodes.md)（`node-presentation.js`）。

## 3. 画布交互

| 动作 | 行为 |
|------|------|
| 拖入节点 | shelf → 画布游离节点 |
| 拖节点 | 对齐辅助线+轻吸附；碰撞松手让位 |
| 连线 | 端口或连线工具；预览线 |
| 选中 | 旁「＋」；更多设置开抽屉 |
| 网关加分支 | BranchAddButton + 浮层 |
| Delete | 删线/拐点；普通节点重连；网关软删 |
| 自动布局 | 可撤销；历史约 50 |

## 4. 属性面板要点

- **draft 语义**：改配置不即时脏写画布；保存才 `updateNode` / `updateEdge`。
- Approver：segment 四 Tab（审批办理 / 表单权限 / 审批权限 / 扩展）；会签仅多人场景显示。
- Condition：审批结果卡片 + 字段规则 + 高级表达式；parallel 仅分支列表。
- 抄送/监听/脚本/服务：业务入口与开发者高级分离。

逐文件深稿见 [panels.md](./flow-designer/panels.md)。

## 5. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 编辑 draft | 抽屉已改、卡片未变 | 打开配置 |
| 已保存 | 摘要刷新 | 抽屉保存 |
| readonly | 无底栏、禁拖 | 查看器 |
| 连线模式 | 预览线 | toolbar |

## 6. 空态 / Loading / 错误

仅发起/结束时弱引导添加；条件无出边提示先连线；外置表单目录失败 NAlert。

## 7. 响应式与暗色

缩放手势；抽屉缩宽；暗色 token；线色保持可辨。

## 8. 跨库复刻清单

- [ ] 自由画布 + 端口 + 正交线（线在节点下）
- [ ] NodeCard 密度与类型色表
- [ ] Drawer draft 保存语义
- [ ] 业务文案优先于 SpEL
- [ ] shelf 与 AddNodePopover 菜单同源

## 9. 与业务过程设计器

审批流直接编 BPMN 友好 flowJson；业务过程 `APPROVAL` 节点引用本设计器产物并钉版本。勿混端口模型。

## 10. 阅读顺序

总述 → canvas → shelf/nodes → panels → `panel-ApproverConfig` / `panel-ConditionConfig`。
