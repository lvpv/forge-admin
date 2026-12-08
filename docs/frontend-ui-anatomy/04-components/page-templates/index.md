# 页面模板

低代码/代码生成落地时的 CRUD 壳，内部仍落到 `AiCrudPage`。

| ID | 组件 | 场景 |
|----|------|------|
| `COMP.simple-crud-template` | SimpleCrudTemplate | 平坦表 CRUD |
| `COMP.master-detail-crud-template` | MasterDetailCrudTemplate | 主表 + 子表配置 |
| `COMP.tree-crud-template` | TreeCrudTemplate | 左树筛选 + 右表 |
| `COMP.child-table-editor` | ChildTableEditor | 弹窗内子表编辑 |

---

## SimpleCrudTemplate

**ID**: `COMP.simple-crud-template`

- Props：`crudProps`（必填）→ 原样绑定 `AiCrudPage`。
- Expose：`showAdd`、`showDetail`、`refresh`。
- 源码：`forge-admin-ui/src/components/page-templates/SimpleCrudTemplate.vue`

## MasterDetailCrudTemplate

**ID**: `COMP.master-detail-crud-template`

在 `crudProps` 上合并：

- `loadDetailOnEdit: true`
- `modalWidth` 默认回落 `1080px`
- `childrenConfig` ← `childrenConfig` 或 `options.masterDetailConfig.children`

仍是单页 `AiCrudPage`，子表在表单内由 ChildTableEditor 呈现。  
源码：`MasterDetailCrudTemplate.vue`

## TreeCrudTemplate

**ID**: `COMP.tree-crud-template`

```text
tree-crud-layout
├─ tree-crud-left（可折叠为窄轨）
│  ├─ 标题 / 全部 / 展开收起
│  └─ n-tree（full | lazy）
└─ tree-crud-right → AiCrudPage（注入树过滤参数）
```

- `treeConfig` 来自 `crudProps.options.treeConfig`；或仅有 `apiConfig.tree` 也显示左树。
- 无树配置 / `formOnly` 时降级为纯 `AiCrudPage`。
- 选中节点通过 `buildLeftTreeFilterParams` 等注入列表查询（默认含下级策略见实现）。
- 源码：`TreeCrudTemplate.vue`；过滤工具 `lowcode-builder/shared/runtime-tree-table`

> 与 `PATTERN.master-detail`（`MasterDetailWorkspace`）不同：本模板是生成器友好的左树右表，未必使用连体工作台组件。

## ChildTableEditor

**ID**: `COMP.child-table-editor`

主从表单内的子表页签编辑器。

| Prop | 说明 |
|------|------|
| `value` / `update:value` | 子表数据对象 |
| `childrenConfig` | 子表字段与关系配置数组 |
| `readonly` | 只读 |
| `parentFormData` / `context` | 父表与运行时上下文 |
| `rowActionVisible` / `rowActionLoading` | 行动作控制 |

事件：`rowAction`、`toolbarAction`。支持 QUERY_SOURCE / 业务对象选项预加载，避免单元格下拉空数据。  
源码：`forge-admin-ui/src/components/page-templates/ChildTableEditor.vue`

---

## 跨库复刻清单

- [ ] 三种模板共享同一 CRUD 运行时，仅布局与默认 props 不同
- [ ] 树模板可折叠左栏；懒加载与全量加载可切换
- [ ] 主从模板统一拉详情再编辑，子表配置可发现
- [ ] 子表编辑器按配置出列，选项源可预取
- [ ] Expose 刷新/打开表单 API，便于页面包装
