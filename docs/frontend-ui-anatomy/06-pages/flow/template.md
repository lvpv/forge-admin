# 流程模板

**ID**: `PAGE.flow.template`
**源码**:
- `forge-admin-ui/src/views/flow/template.vue`
- `DingFlowDesigner`（`@/components/flow-designer`）
- 分类工具：`views/flow/utils/categoryOptions.js`
**模式/壳**: `PATTERN.aicrud-workbench` + 弹层内嵌 `PATTERN.designer-shell`（高度 400 画布）· 用户壳

## 1. 信息架构与结构树

```text
.flow-template-page (flex column; height 100%)
├─ n-alert.template-hint info bordered=false
│   「维护独立流程模板；业务应用流程从应用中心进入」
└─ AiCrudPage（flex 1；hide-add；scroll-x=1400）
    #toolbar-end「新增模板」
    search：templateName · category treeSelect · status
    列：SystemTableCell(名称+Key) · 分类名 · 表单类型 Tag
        usageCount · status · description · createTime · 操作200
        操作：「创建流程」·「编辑」· 更多(复制/启停/删除?)
Teleport 弹层：
├─ 编辑弹 800px
│   n-grid 2 列：名称* · Key(disabled 自动) · 分类* · 表单类型
│   描述 span2 · 图标 · 排序
│   divider「流程设计」
│   .bpmn-container h=400 → DingFlowDesigner :xml @change
│   footer 取消 / 确定(loading；提交前 getXML)
└─ 从模板创建 500px
    模板名 disabled · 流程名称* · 流程Key 可选
    成功 → router.push `/flow/design?id=`
```

系统模板 `isSystem===1` 更多菜单不出现删除。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面 | flex 列；高 100%；min-height 0 | |
| 提示 alert | flex none；mb 8 | `.template-hint` |
| AiCrud | flex 1；height auto；min-height 0 | `:deep` |
| 搜索 | 3 列；label 72；yGap 8 | treeSelect 分类 |
| 名称列 | min180 交互 | SystemTableCell |
| 分类/类型/次数/状态 | 120 / 110 / 100 / 100 | |
| 描述/时间/操作 | min160 / 170 / 200 | |
| 编辑弹 | 800；grid x-gap 16；label 100 | |
| BPMN 容器 | height 400；边 1px；圆角 4；overflow hidden | `--border-light` |
| 创建流程弹 | 500 | |
| 行操作 | gap 12；更多 22×22 tertiary | `.flow-row-actions` |

默认 BPMN：仅 StartEvent 的最小 definitions（源码内联 XML 字符串）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 提示条 | 常显 info | 独立模板边界说明 |
| 启停 | 列 Tag；更多「禁用/启用」 | enable/disable API |
| 系统模板 | 无删除项 | `isSystem===1` |
| 编辑拉详情 | getTemplateDetail；分类 resolve 树值 | 「编辑」 |
| 画布变更 | `@change` 写 `formData.bpmnXml` | 设计器 |
| 创建中 | createLoading；成功跳设计页 | createModelFromTemplate |
| 名称必填拦截 | 创建流程无名称则 return | handleCreateModel |

## 4. 交互步骤

1. 挂载 `loadCategories`：`getCategoryTreeSelect` → tree + flatten options。
2. 列表筛名称/分类树/状态；「新增模板」开 800 弹，画布用 defaultBpmnXml。
3. 编辑：详情回填；`resolveFlowCategoryValue`；确定前 `modelerRef.getXML()`。
4. 「创建流程」：500 弹填模型名/Key → API → `/flow/design?id=`。
5. 更多：复制（`_副本`）、启停、非系统删除。
6. 关闭编辑弹不强制脏检查（与全页 design 不同）。
7. 行首单元格激活等同编辑。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| `AiCrudPage` | 仅 list；自定义新增/编辑 |
| `DingFlowDesigner` | 弹内 400 高画布；`getXML` |
| `DictTag` | `flow_process_form_type`、启停 |
| `buildFlowCategoryTreeOptions` 等 | 分类展示与回填 |
| `flowApi` | template CRUD/copy/enable + createModelFromTemplate |
| `useRouter` | 创建后进设计页 |

字段：`templateName/templateKey/category/formType/description/icon/sortOrder/bpmnXml/formJson/variables/usageCount/status/isSystem`。

## 6. 空态 / Loading / 错误

- 列表 AiCrud 空/loading。
- 详情失败 console.error（可补 toast 于复刻时）。
- 保存/复制/启停失败 console.error。
- 画布空 XML 时用 defaultBpmnXml 保底。

## 7. 响应式与暗色

- 无专用 media；800 弹 + 400 画布在小屏靠弹层滚动。
- 暗色：hint/AiCrud/边框变量；画布容器边 `--border-light`。
- scroll-x=1400 保操作列。

## 8. 跨库复刻清单

- [ ] 顶栏职责提示 + AiCrud 列表 + 弹内设计师（非满页 SHELL.empty）
- [ ] 「创建流程」跳转 `/flow/design?id=`
- [ ] 系统模板禁删；分类树与分类页同源
- [ ] 提交前强制 `getXML()`，不要只信 @change 缓存
- [ ] 可替换：设计器实现；不可丢：独立模板 vs 应用中心边界文案

### 实现备注（复刻锚点）

- 弹内设计师高度固定 400，与满页 `PAGE.flow.design` 不同，勿复用满高 SHELL 预期。
- `templateKey` 展示禁用，创建时由后端生成；不要在前端造 Key 除非 API 变更。
- 分类列用 `resolveFlowCategoryLabel`，避免树节点 value/label 不一致。
- `#toolbar-end` 自挂新增，因 `hide-add` 去掉 AiCrud 默认按钮以免双入口。
- 复制命名硬编码 `_副本`，与表单复制策略一致。
- 表单类型字典键为 `flow_process_form_type`（不是 `flow_form_type`）。
- 创建流程弹不校验 Key 格式，空 Key 交后端生成。
- `DingFlowDesigner` 与满页设计共用组件，但无 AI/发布工具条。
- 弹内 `NTreeSelect` 未直接用于编辑分类（编辑用扁平 select options），搜索才用树。
