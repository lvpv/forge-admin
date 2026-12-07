# 组织管理（深稿）

**ID**: `PAGE.system.org`  
**源码**: `views/system/org.vue`（大单文件含树+详情工作区）、相关 styles/composables  
**模式**: `PATTERN.master-detail`（+ 右侧组织详情/子表，非纯 AiCrud 外壳）  
**壳**: SystemPageLayout  

## 1. 结构

```text
.system-org-page
└─ MasterDetailWorkspace persist-key=system-org aside=260 collapsed=64
   ├─ #aside .org-tree-panel
   │  ├─ header：标题「组织架构」+ 摘要
   │  │  └─ + 新增顶级组织；折叠面板
   │  ├─ PremiumTree（actions=orgTreeActions：增/改/删等贴树）
   │  └─ 折叠 hint「组织架构」
   └─ .org-detail-panel
      └─ 当前组织详情 / 子组织或成员工作区（页内分区，见源码后半）
```

与用户页差异：

- 折叠宽 **64**（用户 72）
- 树头有 **新增顶级**（`handleAddRootOrg`），组织操作在树上（`@action`）
- 无「全部用户」哨兵；过滤语义为组织本身

## 2. 样式要点

- 复用组织树面板 class 命名（`org-tree-header/content/collapsed-hint`）
- `data-assistant-guide` 锚点：`page` / `add-org` / `org-tree`（助手引导，非视觉必须）
- 工作台满高 flex；aside/main `min-height:0`

## 3. 交互

1. 选节点 → 右侧展示该组织详情/子项  
2. 树节点 action → 新增子级/编辑/删除（确认）  
3. 顶栏 + → 新增根组织  
4. 折叠/展开面板；拖拽宽度记忆 `system-org`  
5. Loading：树 Spin；详情区局部 loading  

## 4. 跨库复刻

- [ ] 操作贴树（不放在右侧列表工具栏抢上下文）  
- [ ] 260/64 + persist  
- [ ] PremiumTree actions 插槽协议  
