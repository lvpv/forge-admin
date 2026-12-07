# 流程设计

**ID**: `PAGE.flow.design`
**源码**: forge-admin-ui/src/views/flow/design.vue；FlowDesignToolbar.vue；components/flow-designer
**模式/壳**: PATTERN.designer-shell · 用户壳（设计区满高）

## 1. 信息架构与结构树
```text
model-design-page
├─ FlowDesignToolbar（返回/名/状态/设计|设置/历史/AI/保存/发布）
├─ [可选] business-context-banner（绑定业务对象）
└─ main-content
   ├─ design：DingFlowDesigner 或 FlowModeler(BPMN)
   └─ settings：流程级设置表单
```
深稿设计器见 `07-designers/flow-designer/`。

## 2. 尺寸与样式 Token
工具栏紧凑；业务横幅图标+主色文字链；画布区 `min-height:0`。

## 3. 状态表
| workspaceMode | design/settings |
| saving/deploying | 按钮 loading |
| AI panel | ai-active |
| 业务绑定 | banner 显示 |

## 4. 交互步骤
1. 从模型卡进入。2. 画布编排。3. 切设置。4. 保存草稿/发布。5. 版本历史。6. 返回。

## 5. 子组件与数据依赖
DingFlowDesigner / FlowModeler；processConfig；formFieldCatalog。

## 6. 空态 / Loading / 错误
模型加载中；XML 空则默认发起+结束。

## 7. 响应式与暗色
属性抽屉宽 min(400, vw-16)；窄屏 shelf 可收。

## 8. 跨库复刻清单
- [ ] 业务人员向配置（偏好 §6）
- [ ] 脏离开
- [ ] DESIGN §11 节点视觉
