# 流程节点

**ID**: `DESIGNER.flow.nodes`
**源码**: components/flow-designer/nodes/NodeCard.vue；Start/Approver/CarbonCopy/Branch/Service/Script/SubProcess/CallActivity/Advanced/End；constants/node-presentation.js
**模式/壳**: DESIGNER.flow · 节点层

## 1. 信息架构与结构树
统一 NodeCard 外壳：左类型色小图标 + 标题行 + 摘要行；无左侧色条、无整卡填色。

## 2. 尺寸与样式 Token
| 类型 | 识别色（仅图标） | 图标 |
|------|------------------|------|
| start | `#5b8def` | lucide:user |
| approver | `#d99536` | user |
| carbonCopy | `#9476d6` | send |
| condition/parallel/inclusive | `#3fa487` | git-branch/split/merge |
| service/script/sub/call/advanced | `#6b8fbd` | settings/code/network/phone/shield |
| end | `#86909c` | circle-stop |
卡：白底、中性边、r6、约 200×56。选中描边用 `--primary-color`。

## 3. 状态表
选中/悬停/错误（配置校验）/软删网关。

## 4. 交互步骤
单击选中开配置；双击可同；右键上下文菜单。

## 5. 子组件与数据依赖
NODE_PRESENTATION；BranchNode 含分支头。

## 6. 空态 / Loading / 错误
N/A

## 7. 响应式与暗色
缩放时字号不另自适应，靠画布 zoom。

## 8. 跨库复刻清单
- [ ] 类型色不参与选中态
- [ ] 双行密度保留
