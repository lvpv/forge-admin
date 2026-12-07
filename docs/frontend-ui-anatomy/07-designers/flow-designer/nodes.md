# 流程节点视觉

**ID**: `DESIGNER.flow.nodes`
**源码**: `components/flow-designer/nodes/NodeCard.vue` + `StartNode` / `ApproverNode` / `CarbonCopyNode` / `BranchNode` / `ServiceNode` / `ScriptNode` / `SubProcessNode` / `CallActivityNode` / `AdvancedNode` / `EndNode`；色表 `constants/node-presentation.js`
**模式/壳**: DESIGNER.flow · 画布节点层

## 1. 信息架构与结构树

```text
*Node.vue
└─ NodeCard
   ├─ 左：类型图标（着色）
   ├─ 中：标题（name）+ 摘要行（审批人/条件摘要等）
   ├─ 右：更多 / 状态微标
   └─ 四周：连线端口（显隐随 hover/选中/连线模式）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 卡片 | ≈200×56；白底；中性边；**r6**；无左侧色条 |
| 图标 | 小方色；颜色见下表 |
| 标题 | 13–14px 600；ellipsis |
| 摘要 | 12px secondary |
| 选中 | 主题色边/影，非整卡填色 |

### 类型色（仅图标）

| type | label | color |
|------|-------|-------|
| start | 发起人 | `#5b8def` |
| approver | 审批 | `#d99536` |
| carbonCopy | 抄送 | `#9476d6` |
| condition/parallel/inclusive | 条件/并行/包容 | `#3fa487` |
| service/script/subProcess/callActivity/advanced | 系统类 | `#6b8fbd` |
| end | 流程结束 | `#86909c` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 | 中性边 | — |
| hover | 边略深；端口显 | pointer |
| selected | 主题描边；旁添加钮 | 选中 |
| 摘要变化 | 副行文案更新 | 配置保存后 |
| unsupported 高级 | shelf 标「暂不支持」 | menu.unsupportedReason |

## 4. 交互步骤

1. 单击选中；双击或「更多」开配置。
2. 从端口拖线；或接受入边。
3. 拖动画布内移动（辅助线）。
4. 右键 NodeContextMenu。

## 5. 子组件与数据依赖

- `getNodePresentation(type)` 统一 icon/label/color。
- 摘要由各 Node 从 `config` 派生（如审批人显示名、条件短句）。
- Branch 节点配合 BranchHeader / MergeNode。

## 6. 空态 / Loading / 错误

- name 空：显示类型默认名「未命名」。
- 配置不完整：摘要可显示「未设置审批人」类提示（弱警示，非阻塞）。

## 7. 响应式与暗色

- 缩放时卡片矢量清晰；暗色底用 token，图标色保持识别度。

## 8. 跨库复刻清单

- [ ] 统一 NodeCard 密度
- [ ] 类型色只维护 presentation 表
- [ ] 禁止整卡彩色背景

## 9. 各类型摘要字段（配置保存后）

| 类型 | 摘要优先展示 |
|------|----------------|
| start | 发起人 / initiator |
| approver | 审批人类型 + 人名/角色 |
| carbonCopy | 抄送来源摘要 |
| condition | 分支数 / 默认支 |
| service/script | 实现类型短句 |
| callActivity | calledElement |
| end | normal / terminate |

## 10. 与配置抽屉联动

卡片本身不直接改 config；一律经 NodeConfigDrawer 保存后刷新摘要，避免半写入。
