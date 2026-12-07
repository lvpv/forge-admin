# Ai 表单与 CRUD 组件

标准列表工作台与 schema 驱动表单。模式层见 [PATTERN.aicrud-workbench](../../03-page-patterns/aicrud-workbench.md)。

| ID | 组件 |
|----|------|
| `COMP.aicrud-page` | AiCrudPage |
| `COMP.ai-search` | AiSearch |
| `COMP.ai-table` | AiTable |
| `COMP.ai-form` | AiForm |
| `COMP.ai-form-item` | AiFormItem |
| `COMP.ai-toolbar-action` | AiToolbarAction |

---

## AiCrudPage

**ID**: `COMP.aicrud-page`

编排：`AiSearch` → 工具栏 → `AiTable` → 表单 Modal/Drawer（+ 可选子表）。

### 结构

```text
AiCrudPage
├─ # 搜索（showSearch）
├─ 工具栏槽：toolbar / toolbar-start / toolbar-end / toolbar-right-*
├─ AiTable（columns、rowKey、分页、卡片模式）
└─ 表单弹层（editSchema / addSchema）
```

### 关键 Props（摘自 `AiCrudPageProps.js`）

| 分组 | Props |
|------|-------|
| 搜索 | `searchSchema`、`showSearch`、`searchGridCols`、`searchMaxVisibleFields`、`searchEnableCollapse`、`searchLabelWidth`、`searchYGap` |
| 空态 | `emptyTitle`、`emptyDescription`/`emptyText`、`emptyFilterTitle`、`emptyFilterDescription` |
| 表 | `columns`（必填）、`rowKey`、`tableSize`（默认 medium）、`hideSelection`、`striped`、`bordered`、`maxHeight`、`scrollX`、`tableProps` |
| 渲染 | `renderMode`、`showRenderModeSwitch`（默认 false）、`cardProps` |
| 表单 | `editSchema`、弹窗宽高等（详见 Props 文件） |
| API | `api` / `apiConfig`、列表前后钩子 |

不负责页面级外框、间距、背景。

源码：`forge-admin-ui/src/components/ai-form/AiCrudPage.vue`、`AiCrudPageProps.js`

---

## AiSearch / AiTable / 工具栏

**AiSearch**：按 `searchSchema` 渲染查询字段；可折叠；查询/重置驱动列表。

**AiTable**：列渲染、多选、行操作、分页；支持 `#toolbar-left` 等把 CRUD 工具栏嵌进表头区；`showRenderModeSwitch` 时提供表/卡切换。

**工具栏约定**（与 [toolbar-and-ops](../../05-interactions/toolbar-and-ops.md) 一致）：

- 一区一主按钮；溢出进下拉，**每项左侧图标**。
- 批量仅在可多选时出现，选中数可见。
- `AiToolbarAction` 统一动作按钮外观。

源码：`AiSearch.vue`、`AiTable.vue`、`AiToolbarAction.vue`

---

## AiForm / AiFormItem

**AiForm**：schema → 栅格/分段布局 → 校验提交。  
**AiFormItem**：按 `field.type` 分支渲染具体控件。

### 字段类型摘要

权威物料表：[docs/统一组件物料清单.md](../../../统一组件物料清单.md)（33 个字段组件，勿在本卷整表粘贴）。运行时分支以 `AiFormItem.vue` 为准；常用常量见 `config.js` → `FIELD_TYPES`。

| 类别 | 类型键（示例） |
|------|----------------|
| 文本数字 | `input`、`textarea`、`number`、`money`、`barcodeScanner`、`text` |
| 选择 | `select`、`dictSelect`、`radio`、`radioButton`、`checkbox`、`transfer`、`cascader`、`treeSelect`、`customSelect` |
| 日期时间 | `date`、`datetime`、`daterange`、`datetimerange`、`month`、`year`、`time`、`timerange` |
| 其它录入 | `switch`、`slider`、`rate`、`color` |
| 组织人员地理 | `userSelect`、`orgTreeSelect`、`regionTreeSelect` |
| 业务引用 | `objectReference`、`recordSelector`、`array` |
| 上传 | `upload`、`fileUpload`、`imageUpload` |
| 扩展 | `slot` |

共用字段属性概念：`fieldCode`、标题、占位、默认值、必填、只读、校验、联动、`queryType` 等（见物料清单「使用说明」）。

源码：

- `forge-admin-ui/src/components/ai-form/AiForm.vue`
- `forge-admin-ui/src/components/ai-form/AiFormItem.vue`
- `forge-admin-ui/src/components/ai-form/config.js`
- `forge-admin-ui/src/components/ai-form/field-type-utils.js`
- `forge-admin-ui/src/components/ai-form/control-type-utils.js`

---

## 跨库复刻清单

- [ ] CRUD 四段：搜索 / 工具栏 / 表体 / 表单层
- [ ] 默认中等密度；显式开关才显示表/卡切换
- [ ] 字段用统一 type 字符串映射控件，便于设计器与运行时共用
- [ ] 字典/远程/关系数据源在字段级声明，不写死在页面
- [ ] 工具栏与行「更多」菜单项均带图标
