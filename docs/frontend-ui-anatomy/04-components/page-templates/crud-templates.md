# 页面模板（Simple / MasterDetail / Tree / ChildTable）

**ID**: `COMP.simple-crud-template` · `COMP.master-detail-crud-template` · `COMP.tree-crud-template` · `COMP.child-table-editor`  
**源码**: `forge-admin-ui/src/components/page-templates/{Simple,MasterDetail,Tree}CrudTemplate.vue`、`ChildTableEditor.vue`  
**深稿**: [../deep/page-templates.md](../deep/page-templates.md)（结构树 / Token / 状态 / 交互全文以深稿为准）

## 模板对照

| 模板 | Pattern | 关键 props | 行为要点 |
|------|---------|-----------|----------|
| `SimpleCrudTemplate` | aicrud-workbench | `crudProps` 必填 | 直包 `AiCrudPage`；expose `showAdd/showDetail/refresh` |
| `MasterDetailCrudTemplate` | aicrud + 主从 | `crudProps` | 合并 `loadDetailOnEdit`、默认 `modalWidth=1080`、`childrenConfig` |
| `TreeCrudTemplate` | 左树右表 | `crudProps` | 读 `options.treeConfig` / `apiConfig.tree`；无树则降级 Simple |
| `ChildTableEditor` | 表单内子表 | `value`、`childrenConfig`、`readonly`、`parentFormData`… | tabs=line；行内增删改；复杂字段走 AiFormItem |

## 结构树（摘要）

```text
Simple / MasterDetail → AiCrudPage

TreeCrudTemplate
├─ [hasTree] .tree-crud-layout
│   ├─ .tree-crud-left（可折叠 rail「树」）
│   │   ├─ header：全部 / 收起
│   │   ├─ 展开|收起全部
│   │   └─ n-tree（可 lazy）
│   └─ .tree-crud-right → AiCrudPage（注入树过滤）
└─ [无树|formOnly] AiCrudPage

ChildTableEditor
└─ n-tabs type=line
   └─ pane × child
      ├─ toolbar：选已有 / 自定义 / 增行
      └─ .child-table-scroll → table|card 单元格
```

## 尺寸与样式 Token（摘要）

| 元素 | Token / 字面量 |
|------|----------------|
| Tree 左右分隔 | 边框；左栏可折成 rail |
| 子表 tabs | **line**（`STYLE.tabs.line`） |
| 子表头按钮 | small；主增行 secondary/primary |
| 必填列标 | 标签旁 `*` |
| 单子表 | 隐藏重复面板标题（sr-only） |
| MasterDetail 弹宽 | 默认 1080px |

## 状态与交互（摘要）

| 状态 | 触发 |
|------|------|
| treePanelCollapsed | 用户收起左树 |
| treeLoading / lazy on-load | 拉树 |
| 选节点过滤 | `buildLeftTreeFilterParams` 注入查询；「全部」清选 |
| child readonly | 隐增行；保留只读工具 |
| card-mode 子表 | child 配置 |

1. Tree：选节点 → 列表刷新；提交/删除后刷新树。  
2. Child：增行 / 选已有 / 行删 / 行动作 loading。  
3. MasterDetail：编辑前详载；子表挂在表单底部。

## 空态 / Loading / 错误

- 树空：左栏 empty 或仅「全部」。  
- CRUD 空表 / spin：交给 AiCrudPage。  
- 子表无行：空表 + 增行入口（非 readonly）。

## 响应式与暗色

满高随 SystemPageLayout / 壳；暗色走 CSS 变量，模板不加死色（rail 边框用 `--border-*`）。

## 跨库复刻清单

- [ ] 必须：四模板的 props 形状与降级路径（无树→Simple）
- [ ] 必须：Tree 过滤参数注入与「全部」语义
- [ ] 必须：ChildTable 与 AiFormItem 运行时单元格协议
- [ ] 可换：n-tree / n-tabs / 表格实现
- [ ] 业务页只传 schema/api，不复制布局骨架
