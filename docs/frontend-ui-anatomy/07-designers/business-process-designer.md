# 设计器：业务过程

**ID**: `DESIGNER.business-process`  
**源码**: `components/business-process-designer/`  
**入口**: `views/app-center/business-process.[processId].vue`

## 结构

```text
BusinessProcessDesigner
├─ Canvas（BusinessProcessCanvas + NodeRenderer）
├─ AddNodeButton
├─ NodeConfigDrawer（Start / ActionAndApproval / Condition / Message…）
└─ layout/schema helpers（business-process-layout.js, *-schema.js, node-templates.js）
```

## 与审批流设计器差异

- 面向业务对象过程（非钉钉式审批卡片全集）
- 节点类型见 `business-process-node-types.js`
- 仍是 empty 壳 + 左物料/中画布/右属性 的设计器模式

## 跨库复刻

复用 `PATTERN.designer-shell`；节点配置抽屉按类型切换表单。
