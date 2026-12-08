# 编码规则

**ID**: `PAGE.app_center.code_rules`
**源码**:
- `forge-admin-ui/src/views/app-center/code-rules.vue`
- `forge-admin-ui/src/views/app-center/components/CodeRuleEditorWorkspace.vue`
- `forge-admin-ui/src/views/app-center/code-rule-utils.js`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳（Layout 8px 外边距；页面根不另叠白卡 padding）

## 1. 信息架构与结构树

```text
[editorVisible] CodeRuleEditorWorkspace          ← query.editor=create|edit 全屏编辑
  ├─ workspace-header（固定）：返回 · 标题 · 内置 Tag · 保存
  └─ workspace-scroll（overflow:auto）
     └─ code-rule-editor
        ├─ main：基础信息 / 分段编排 / 高级选项
        └─ aside：实时预览样例

[列表态] .code-rule-page (flex column, height:100%, gap:8)
├─ header.code-rule-page__header（固定，不滚）
│  ├─ title：h2「编码规则」+ 12px 说明
│  └─ legend：日期/固定值/流水号/变量 四色胶囊
└─ section.code-rule-list-panel (flex:1, min-height:0, overflow:hidden)
   └─ AiCrudPage (height:100%)                    ← 表体为滚动容器
      ├─ search：规则编码 / 名称 / 分类 / 状态
      ├─ #toolbar：新增规则 + 流水号提示
      └─ table：编码·名称·分类·场景·模板·分段·模式·状态·时间·操作
```

滚动：列表滚动在 `AiCrudPage` 表体；编辑工作台滚动在 `.workspace-scroll`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | flex 列；`gap:8`；`height:100%`；`min-height:0` | `--text-primary` |
| 页头 | pad `12px 14px`；边 1px；圆角 6 | `--border-light` / `--bg-primary` |
| 页头 h2 | 16px / 600；行高 1.4 | |
| 页头说明 | 12px；`mt:3` | `--text-tertiary` |
| 图例胶囊 | pad `3px 8px`；圆角 999；字 12 | `--bg-secondary` |
| legend-dot | 7×7；圆角 2 | 日期=`--primary-color`；固定=`--warning-color/#f0a020`；流水=`--success-color/#18a058`；变量=`--info-color/#2080f0` |
| 列表面板 | 边 1px；圆角 6；`overflow:hidden` | `--bg-primary` |
| 工具栏 hint | 字 12；icon 14 | `--text-tertiary` |
| 编码/模板 cell | mono 12 | `ui-monospace` / `--text-secondary` |
| 行操作按钮 | pad `2px 6px`；圆角 4；字 13；icon 15 | hover `--bg-secondary` |
| 操作列宽 | 220；固定 right | |
| 分类/场景列 | 宽 120 | DictTag small |
| 分段列 | 宽 76 | |
| 配置模式 Tag | 宽 104；LEGACY=warning / 结构化=success | NTag |
| ≤900px | 页头改纵排 | |

禁止在根节点再叠 Layout 级 padding；头/表是工作台内部表面，不是营销大卡。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表 / 编辑 | 整页切换为 `CodeRuleEditorWorkspace` | `?editor=create\|edit` + 权限 |
| 内置规则 | 编码旁 tiny info「内置」 | `builtin===1` |
| LEGACY | warning Tag「待结构化」 | `compatibilityMode==='LEGACY'` |
| 启用/停用 | DictTag `sys_normal_disable`；操作链「启用/停用」 | `updateSystemCodeRuleStatus` |
| 删除禁用 | 删除链 `is-disabled` + info 提示 | 内置不可删 |
| 权限隐按钮 | 无 add/edit/remove 时藏对应控件 | `hasCodeRulePermission` |
| 保存后 | 清 query → 列表 refresh | `@saved` |

## 4. 交互步骤

1. 进入 `/app-center/code-rules`：`onMounted` 拉 `systemCodeRuleCapabilities`；字典 `sys_code_rule_category/scene`、`sys_normal_disable`。
2. 搜索四字段；表分页由 AiCrud 默认处理；`hide-add` / `hide-batch-delete`，新增走自定义工具栏。
3. 「新增规则」→ `router.push({ editor:'create' })` → 工作台；「编辑」带 `ruleId`。
4. 工作台：配分段（日期/固定/流水/变量），右侧预览；校验通过后「保存规则」；「返回列表」清 query。
5. 行内启停：直接调状态 API + `$message`；删除：`dialog.warning`（error 确认按钮）。
6. 工具栏常驻提示：「修改规则不会重置已分配的流水号」。
7. 关闭编辑：工作台关闭按钮 / 返回列表；无全局快捷键。

## 5. 子组件与数据依赖

| 组件 | 职责 / UI 相关 |
|------|----------------|
| `AiCrudPage` | `api=/system/code-rule`；`list=get@/system/code-rule/page`；`edit-schema=[]`；`empty-title/description` |
| `CodeRuleEditorWorkspace` | props：`rule-id`、`capabilities`、`category-options`、`scene-options`；`@close` `@saved` |
| `DictTag` | 分类/场景/状态列 |
| `NTag` | 内置、配置模式 |

影响 UI 字段：`ruleCode/ruleName/category/scene/template/segmentCount/compatibilityMode/status/builtin/versionNo/updateTime`。权限码：`system:codeRule:add|edit|remove`。

## 6. 空态 / Loading / 错误

- 列表空：`暂无编码规则` +「创建规则后，可为业务字段自动生成稳定编号」。
- AiCrud 内置表加载；工作台 `n-spin`（loading 草稿）。
- 删除/启停失败走全局 message；内置删除拦截为 info，不发请求。
- 无整页 error boundary；编辑权限不足时 `editorVisible` 为 false，退回列表。

## 7. 响应式与暗色

- `≤900px`：页头标题与图例纵向堆叠。
- 色值走 `--bg-*` / `--text-*` / `--border-light` / 语义色变量；暗色下列表面板仍为 `--bg-primary` 边框分隔。
- 操作链 hover 用 `--bg-secondary`，暗色自动跟随主题。

## 8. 跨库复刻清单

- [ ] 列表 + 路由 query 驱动的全屏编辑工作台（非行内弹窗主路径）
- [ ] 四色分段图例与模板 mono 摘要
- [ ] 内置不可删、可停用；改规则不重置流水号文案
- [ ] AiCrud Schema 搜索；勿自加页面级 padding/外层白卡
- [ ] 可替换：Naive / DictTag / 图标集；不可丢：权限门控与 `editor` query 语义
## 附录 · 编辑工作台要点

`CodeRuleEditorWorkspace` 在列表同路由以 query 切换，避免第二路由栈：

| 区 | 内容 |
|----|------|
| 基础信息 | ruleCode（创建后不可改）、ruleName、category、scene、status |
| 分段编排 | 日期/固定值/流水号/变量；顺序可调；右侧样例预览 |
| 高级 | capabilities 门控的兼容/重置策略等 |

行操作类名：`text-primary` / `text-warning` / `text-success` / `text-error` / `is-disabled`，与 DESIGN.md 操作链密度（13px、icon 15）一致。

复刻时保留：`hide-add` + 自定义「新增规则」，不要再用 AiCrud 默认新增弹窗承载分段编排。
