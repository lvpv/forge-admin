# AiCrudPage + AiSearch + AiTable + AiForm + AiFormItem

**ID**: `COMP.ai-crud-page` · `COMP.ai-search` · `COMP.ai-table` · `COMP.ai-form` · `COMP.ai-form-item`  
**源码**:
- `forge-admin-ui/src/components/ai-form/AiCrudPage.vue`
- `forge-admin-ui/src/components/ai-form/AiSearch.vue`
- `forge-admin-ui/src/components/ai-form/AiTable.vue`
- `forge-admin-ui/src/components/ai-form/AiForm.vue`
- `forge-admin-ui/src/components/ai-form/AiFormItem.vue`
- `forge-admin-ui/src/components/ai-form/crud/styles/{page,modal}.css`
**模式/壳**: `PATTERN.aicrud-workbench`（不画页面外框）

## 1. 信息架构与结构树

```text
.ai-crud-page (flex column; height 100%; overflow hidden)
├── flow loading mask?
├── offline draft alert?
├── [formOnly] form-only workspace + footer
└── [标准]
    ├── .ai-crud-search? → AiSearch → AiForm
    └── .ai-crud-main
        ├── workspace tabs? (列表 | 多表单页签+dirty+关)
        ├── .ai-crud-table → AiTable
        │   └── #toolbar-left: 新增/导入/导出/批量/更多…
        └── inline workspace? → AiForm (+ ChildTableEditor) + footer
    └── modal | drawer 表单（非 inline 模式）
        └── AiForm + children + footer 确定/取消
```

滚动：
- 页：`overflow:hidden`；表体/inline body/弹层 content 各自滚。
- 搜索：折叠字段；不占满高。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | 满高列 flex；`--bg-primary` | `page.css` |
| 页内 loading | 绝对 inset；64% 透底 + blur 1 | — |
| 工具栏 | `n-button` size small；主色新增唯一实心 | `STYLE.btn.primary-one` |
| 更多 | secondary「更多」下拉；项带左图标 | `STYLE.menu.item-icon` |
| inline tabs | 列表/表单页签；dirty 圆点；关 13px | 线/平铺两态 |
| 弹层 | modal 常见中宽；drawer 常 720+；`ai-crud-form-modal` 限高 | `modal.css` |
| AiSearch 操作 | 主色「搜索」+ strong secondary「重置」 small | — |
| 搜索折叠 | 默认 `maxVisibleFields=3` | props |
| 表空态 | IllustratedEmpty 文案 props | `STYLE.empty.region` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| tableLoading | AiTable spin | 拉列表 |
| searchPanelVisible | 显隐搜索区 | 工具栏切换 |
| renderMode table/card | 表/卡 | switch |
| modal/drawer/inline | 表单开合 | `formOpenMode` |
| tab workspace | 多编辑页签 + dirty | `tabWorkspace` |
| detail readonly | 表单只读；隐提交 | detail |
| formOnly | 整页填报；成功 Result | prop |
| offline draft | info alert + 重放 | 离线草稿 |
| confirmLoading | 按钮/spin | 提交 |
| flowActionPageLoading | 全页 mask | 流程动作 |

## 4. 交互步骤

1. 搜：填条件 → 搜索；重置走 `beforeReset` 清附属键。
2. 工具栏：新增 → 开表单；行编辑/详情；批量需选中；溢出进「更多」。
3. 表单：schema 驱动校验 → 确认提交 → 成功关层/刷新；取消关。
4. inline：可返回列表；页签关前看 dirty。
5. 导入/导出/子表动作由专用 composable/插槽承接。
6. 快捷：搜索 Enter（字段级）；弹层 Esc 视 Naive；busy 时 maskClosable 可关。

## 5. 子组件与数据依赖

### AiCrudPage
- Props 集中 `AiCrudPageProps.js`（api、schema、权限显隐、高度、childrenConfig…）。
- 插槽：`toolbar*` `search-*` `form-*` `table-card` 等。
- 本地：`AiCrudImportModal`、`ChildTableEditor`、expand renderers。

### AiSearch
- 封装 AiForm；`isSearch:true` context；只保留 schema 字段 + 树附属键。
- Emits：`search` `reset` `update:modelValue`。

### AiTable
- 列渲染、分页、勾选、展开、卡模式、列宽拖拽、空态、工具条左右槽。
- `showRenderModeSwitch` / `showSearchToggle`。

### AiForm
- grid、label、collapse、section nav、actions、readonly、formAssets、context。

### AiFormItem 字段分发（按模板顺序）

| type / 条件 | 控件 |
|-------------|------|
| section/group title | AiFormSectionTitle / GroupTitle |
| page widget | PageWidgetRenderer |
| `array` | AiFormArrayField |
| number-like / money | n-input-number |
| `input` | n-input（含 password slots） |
| `barcodeScanner` | input + 扫描钮 |
| `textarea` | n-input textarea |
| `select` | n-select（弹层关虚拟滚） |
| `dictSelect` | DictSelect |
| `radio` / `radioButton` | radio 组 |
| `checkbox` | checkbox 组 |
| `switch` | n-switch |
| `date` `datetime` `daterange` `datetimerange` `month` `year` `time` `timerange` | 日期/时间 |
| `upload` `fileUpload` | FileUpload |
| `imageUpload` | ImageUpload |
| `slider` `rate` `color` | 对应 Naive |
| `cascader` `treeSelect` `regionTreeSelect` | 树选 |
| `transfer` | n-transfer |
| `customSelect` | AiCustomSelect |
| `text` | 只读文本 |
| `slot` | 具名插槽 |
| （另）user/org 等 | 选择器族（schema 映射） |

完整物料见 `docs/统一组件物料清单.md`。

## 6. 空态 / Loading / 错误

- 表：`emptyTitle`/`emptyDescription`；loading 不闪空。
- 表单提交错误：校验 feedback + message。
- 记录加载：`ai-crud-record-spin`（弹层内，非全屏）。
- 流程动作：页级 mask。

## 7. 响应式与暗色

- 高度 composable `useCrudPageHeight`；跟随 SystemPageLayout 满高。
- 搜索 gridCols 可调；窄屏靠栅格换行。
- 颜色走主题变量；无组件内硬编码暗色块。

## 8. 跨库复刻清单

- [ ] 必须：Search + Toolbar + Table/Card + Form 编排，**不画外框**
- [ ] 必须：schema → 控件注册表（上表分发）
- [ ] 必须：每区一个实心主按钮；操作菜单左图标
- [ ] 必须：modal / drawer / inline(+tabs) 三种开单
- [ ] 可换：Naive 控件；表格虚拟滚
- [ ] 可换：导入导出实现细节
