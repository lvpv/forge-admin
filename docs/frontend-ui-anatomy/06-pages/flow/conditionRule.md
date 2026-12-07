# 条件规则

**ID**: `PAGE.flow.conditionRule`
**源码**:
- `forge-admin-ui/src/views/flow/conditionRule.vue`
- 列表：`AiCrudPage`；编辑/测试：页面自研 `n-modal`
**模式/壳**: `PATTERN.aicrud-workbench`（列表）+ 自定义双弹层 · 用户壳

## 1. 信息架构与结构树

```text
.flow-condition-rule-page (height:100%)
├─ AiCrudPage ref=crudRef
│   api-config.list = get@/api/flow/conditionRule/page
│   list-data-field=list · hide-add · hide-selection · hide-batch-delete
│   search-grid-cols=3 · max-visible=3 · y-gap=8 · label=72 · scroll-x=1100
│   before-load-list：pageNum → page
│   #toolbar-end → NButton primary「新增规则」icon=mdi:plus
│   列：
│     SystemTableCell(ruleName + ruleCode) → 编辑
│     DictTag ruleType w110 · priority w90 · status Tag w100
│     createTime w170 · action w180（编辑 / 测试 / 删除）
├─ n-modal 编辑「新增|编辑规则」width=800
│   form label-left 100
│   规则名称* · 规则编码*(编辑 disabled) · 规则类型* select
│   关联流程 filterable clearable（模型列表）· 关联节点ID 可选
│   条件表达式 SpEL textarea rows=3
│   条件项 .condition-items
│     行：字段 select(150) · 操作符(100) · 值 input(150) · 删 text error
│     「添加条件项」dashed block
│   优先级 input-number 0–999 · 状态 Switch · 备注 textarea×2
│   footer 取消 / 确定(loading)
└─ n-modal「测试规则」width=600
    测试数据 JSON textarea×6
    n-divider「测试结果」
    n-alert success|warning（匹配成功 / 失败）
    footer 关闭 / 执行测试(loading)
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面 / AiCrud | height 100% 透传 | `:deep(.ai-crud-page)` |
| 搜索 | 3 列；label 72；yGap 8 | |
| 横滚 | scroll-x 1100 | 保操作列 |
| 名称列 | minWidth 180；交互双行 | SystemTableCell |
| 类型/优先级/状态 | 110 / 90 / 100 | 字典 Tag |
| 时间/操作 | 170 / 180 fixed right | |
| 编辑弹 | 800px；label 100 | |
| 条件项容器 | width 100% | `.condition-items` |
| 条件项行 | flex；align center；gap 8；mb 8 | `.condition-item` |
| 字段/操作符/值宽 | 150 / 100 / 150 | 行内 style |
| 测试弹 | 600px；label 80；JSON rows 6 | |
| 结果 alert | type success / warning | `testResult` 布尔 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无内置新增 | hide-add；右侧自定义「新增规则」 | |
| 编辑模式 | 编码 disabled；标题「编辑规则」 | `isEdit` |
| 条件项空 | 仅虚线「添加条件项」 | `conditionItems=[]` |
| 测试未执行 | 无结果 alert | `testResult=null` |
| 测试匹配/不匹配 | success / warning 文案 | POST `/conditionRule/test` |
| 启停 | Switch 1/0；列 DictTag | |
| 删除 | 行「删除」直接 DELETE（源码无 `$dialog`） | |
| 提交中 | 确定 loading | `submitLoading` |
| 测试中 | 执行测试 loading | `testLoading` |

## 4. 交互步骤

1. `onMounted`：`request.get('/api/flow/model/list')` → `modelOptions`（label=modelName）。
2. 搜索规则名称/类型/状态；翻页参数经 `beforeLoadList` 改写 `page`。
3. 「新增规则」清空表单（priority 默认 100，status=1）→ 开 800 弹。
4. 编辑：点单元格或行「编辑」；回填含 `conditionItems`。
5. 「添加条件项」推 `{fieldName,operator,fieldValue}`；行尾删除 splice。
6. 「测试」：记下当前行；清空 JSON/结果 → 600 弹；「执行测试」先 `JSON.parse`，再带 `ruleId+variables` 请求。
7. 提交：validate → post（新建）/ put（编辑）同 URL `/api/flow/conditionRule` → refresh。
8. 关闭：取消/关闭；测试失败 toast「测试失败，请检查数据格式」。

## 5. 子组件与数据依赖

| 依赖 | UI 相关 |
|------|---------|
| `AiCrudPage` | 仅 list；`#toolbar-end` 插槽 |
| `SystemTableCell` / `DictTag` | 名称、类型、状态 |
| `useDict` | `flow_rule_type` · `flow_rule_operator` · `sys_enable_disable` |
| 字段 options（写死） | 金额 amount · 部门级别 deptLevel · 请假天数 leaveDays · 处理状态 approvalStatus |
| `request` | 模型列表、规则 CRUD、测试 |

表单影响 UI：`ruleName`、`ruleCode`、`ruleType`、`modelId`、`nodeId`、`conditionExpression`、`conditionItems[]`、`priority`、`status`、`remark`。

## 6. 空态 / Loading / 错误

- 列表空/loading：AiCrud。
- 测试未填数据：`$message.warning('请输入测试数据')`。
- 模型加载失败：console.error，关联流程下拉为空。
- 删除/保存失败：`$message.error`；校验失败中断提交。

## 7. 响应式与暗色

- 无页面 `@media`；条件项横排依赖弹层自身滚动，窄屏可能需横向挤压缩。
- `scroll-x=1100` 保证列表操作列可滑出。
- 暗色：无自定义色板，跟随 AiCrud/Modal 变量。

## 8. 跨库复刻清单

- [ ] 列表 AiCrud 与 800 编辑弹、600 测试弹三分离
- [ ] SpEL 文本 + 条件项构建器双轨
- [ ] `pageNum→page` 与 `list-data-field=list`
- [ ] 编辑锁编码；优先级默认 100
- [ ] 可替换：字段选项改为元数据驱动；不可丢：测试 JSON 闭环

### 实现备注（复刻锚点）

- 列表不走 AiCrud 内置编辑 schema，避免条件项动态行被 Schema 限制。
- 字段 options 当前为前端常量，复刻时可替换为表单元数据，但行布局（150/100/150）应保留。
- 测试结果用布尔 `res.data` 直接驱动 alert 类型，不要改成仅 toast。
- 关联节点为自由输入 ID，不做流程节点下拉（降低与设计器耦合）。
