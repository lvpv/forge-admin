# 对象设计器

**ID**: `PAGE.app_center.object_designer.objectCode`
**源码**:
- `forge-admin-ui/src/views/app-center/object-designer.[objectCode].vue`
- `forge-admin-ui/src/views/app-center/objectDesigner.css`
- `forge-admin-ui/src/views/app-center/objectDesignerLocalComponents.js`
- `forge-admin-ui/src/views/app-center/composables/useObjectDesigner.js`（+ part1/part2）
- 壳：`BusinessObjectDesignerShell`；面板：`BusinessFieldManager` / 列表表单设计 / `BusinessFlowAppConfigPanel` / `BusinessPermissionFlowPanel` / `BusinessPublishChecklist` / `BusinessAdvancedConfig` / `BusinessTableMappingSummary`
- `FormulaFunctionMarket`
**模式/壳**: `PATTERN.designer-shell` · 独立路由用户壳或 `embedded` 嵌入对象详情/应用

## 1. 信息架构与结构树

```text
BusinessObjectDesignerShell
│  props: embedded / compact-embedded(flow-app) / activePanel / dirty / saving…
├─ 顶栏：返回 · 对象名 · 刷新 · 保存 · 预览 · 发布 ·（功能市场）
├─ 导航面板：basic | fields | data-model | tree-model | list/form… | actions | flow-app | publish | advanced
├─ BusinessTableMappingSummary（fields/data-model/tree-model 时展开）
└─ 内容
   ├─ basic：.basic-panel pad20；2 列 form（名/标题字段/图标/启停/说明 rows4）
   ├─ fields：BusinessFieldManager + 草稿脏
   ├─ list/form/detail：Lowcode / Form 设计器（.form-detail-panel）
   ├─ actions：动作配置
   ├─ flow-app：BusinessFlowAppConfigPanel（compact 嵌入）
   ├─ tree-model：树/权限流面板
   ├─ publish：BusinessPublishChecklist
   └─ advanced：开发者信息网格
FormulaFunctionMarket 抽屉
```

滚动：壳固定高；**当前面板**内部滚；basic `min-height: calc(100vh - 106px)`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| basic/placeholder 面板 | pad 20；min-h `100vh - 106` | |
| panel-head h2/p | 18 / 13；`mb:18` | `--text-primary/secondary` |
| basic-form | max-w 920 | grid cols 2；x-gap 16；y-gap 4；`responsive=screen` |
| grouped 面板 | pad `0 20 20` | |
| form tabs nav | pad `0 16` | deep |
| advanced-grid | `auto-fit minmax(220px,1fr)`；卡 pad 12 r8 | code 12 ellipsis |
| compact-embedded | flow-app + embedded | 压缩壳边距 |

页面/壳勿再加管理 Layout 大白卡；设计器表面由 Shell 提供。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | Shell loading | loadDesigner |
| dirty / fieldDraftDirty | 顶栏提示；切面板确认（fieldDraft 时策略不同） | 编辑 |
| saving / publishing | 按钮 loading | save/publish |
| preview-disabled | 无 objectId | |
| publish-disabled | 计算属性 | 未就绪 |
| code-app | 藏预览/发布 | `isCodeAppDesigner` |
| 功能市场 | Drawer | open-function-market |
| 面板切换 | `update:active-panel` + query | handlePanelSwitch |

## 4. 交互步骤

1. 路由 `/app-center/object-designer/:objectCode`（query：objectId/suiteCode/panel/detailTab/returnTo）或 embedded props。
2. 基本信息 → 字段 → 列表/表单 →（流程 flow-app）→ 发布清单。
3. 表映射摘要在字段/模型面板展开；可 apply indexes / modelSchema。
4. 保存；预览；发布（清单校验可 fix 跳面板）。
5. 打开运行态；返回 returnTo / emit close。
6. 高级：开发者模式与编码只读信息。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `BusinessObjectDesignerShell` | 壳事件 save/preview/publish/back/refresh/open-runtime… |
| `BusinessTableMappingSummary` | 映射；`@dirty-change` `@apply-*` |
| `BusinessFieldManager` | 字段草稿 |
| `BusinessFlowAppConfigPanel` | 流程应用；`@flow-context-change` |
| `BusinessPublishChecklist` | 发布检查 |
| `IconSelector` | 基本信息图标 |
| `useObjectDesigner` | 状态机与 API |

draft 影响 UI：`objectName/displayField/icon/status/description/fields/modelSchema/pageSchema/documentConfig`。

## 6. 空态 / Loading / 错误

- Shell loading；无 id 预览禁用。
- 发布检查列出阻断；保存失败 message。
- 切面板脏确认防丢失。

## 7. 响应式与暗色

- basic 表单 `responsive=screen` 自动改列。
- 设计子区 `min-width:0`；embedded 吃父高。
- 色走 `--text-*` / `--border-light`。

## 8. 跨库复刻清单

- [ ] 多面板导航 + 脏切换确认
- [ ] 字段/列表/表单/流程/发布齐全；code-app 藏预览发布
- [ ] 表映射摘要与字段面板联动
- [ ] embedded + compact flow-app
- [ ] 见 DESIGNER.lowcode / form；可换壳控件
## 附录 · 导航面板与嵌入 props

常用 panel：`basic` `fields` `data-model` `tree-model` 列表/表单/详情 `actions` `flow-app` `publish` `advanced`。嵌入 props：

| prop | 用途 |
|------|------|
| embedded / embeddedObjectCode|Id|SuiteCode | 宿主注入 |
| initialPanel / initialDetailTab / initialFormPropertyTab | 深链 |
| embeddedNavPanels | 裁剪导航 |
| applicationPages | 流程/应用页上下文 |

`confirm-dirty-switch` 在 `fieldDraftDirty` 时为 false（字段管理自管确认）。`compact-embedded` 仅 embedded 且 `flow-app`。
## 验收检查点

- [ ] 脏切换确认（字段草稿例外策略）
- [ ] code-app 藏预览发布
- [ ] 表映射在 fields/model 展开
- [ ] flow-app compact 嵌入
- [ ] 发布清单可 fix 跳面板
- [ ] returnTo / embedded close
