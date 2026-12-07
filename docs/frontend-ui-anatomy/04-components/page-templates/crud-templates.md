# 页面模板

**源码**: `forge-admin-ui/src/components/page-templates/`

| 模板 | Pattern | Props | 行为 |
|------|---------|-------|------|
| `SimpleCrudTemplate` | aicrud | `crudProps` 必填 | 直接包 AiCrudPage |
| `MasterDetailCrudTemplate` | aicrud + 主从 | `crudProps` | 合并 `loadDetailOnEdit`、`modalWidth`、`childrenConfig` |
| `TreeCrudTemplate` | 左树右表 | `crudProps` | 读 `options.treeConfig` / `apiConfig.tree` |
| `ChildTableEditor` | 表单内子表 | `value`、`childrenConfig`、`readonly`、`parentFormData`… | 行内增删改子表 |

## 跨库复刻

模板 = 约定好的 props 形状 + 布局骨架；业务页只传 schema/api。
