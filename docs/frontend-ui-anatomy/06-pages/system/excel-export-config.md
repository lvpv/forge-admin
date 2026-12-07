# 导出配置

**ID**: `PAGE.system.excel_export_config`
**源码**:
- `forge-admin-ui/src/views/system/excel-export-config.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.excel-export-config-page
└─ AiCrudPage api=`（见 api-config）` modal≈isNarrow ? '100vw' : '720px' add「新建导出方案」
```

> 页头上下文条 + AiCrud；技术设置区；窄屏弹宽 100vw / 桌面 720。

滚动：表体/抽屉/卡片内部滚动；页面根交给壳，勿重复叠加白卡 padding（本页若自带页头说明除外）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹宽 | isNarrow ? '100vw' : '720px' | modal-width |
| 样式尺寸摘录 | 100% | scoped CSS |
| 样式尺寸摘录 | 48px | scoped CSS |
| 样式尺寸摘录 | 6px 12px | scoped CSS |
| 样式尺寸摘录 | 6px 6px | scoped CSS |
| 样式尺寸摘录 | 10px | scoped CSS |
| 样式尺寸摘录 | 22px | scoped CSS |
| 样式尺寸摘录 | 14px | scoped CSS |
| 样式尺寸摘录 | 20px | scoped CSS |
| 密度 | 系统页常用 small；编辑 top label | Naive / AiCrud |

色板优先 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 | 主列表/主面板 | 进入路由 |
| Loading | 表 loading / 按钮 loading | 请求中 |
| 空 | AiCrud/NEmpty 默认 | 无数据 |

## 4. 交互步骤

1. 进入 `PAGE.system.excel_export_config`（组件 `ExcelExportConfig`），完成首屏加载。
2. 使用 AiCrud 查询/重置/刷新与「新建导出方案」；行内编辑/删除/详情。
3. 提交成功刷新列表；失败保留表单并 message。
4. 页头上下文条 + AiCrud；技术设置区；窄屏弹宽 100vw / 桌面 720。
5. 快捷习惯：搜索 Enter；弹层 Esc（若 mask 允许）。

## 5. 子组件与数据依赖

- UI 依赖：`DictTag`、`SystemTableCell`。
- 源码规模：excel-export-config.vue≈1028 行。
- 数据接口见源码 request/api 调用。
- 影响 UI 的字段：名称/编码/状态字典、时间列、行操作；详情 fields 以页内 columns/schema 为准。

## 6. 空态 / Loading / 错误

- 空态：表格内置空 / 无记录提示。
- Loading：表格与主按钮；避免整页无意义遮罩。
- 错误：全局 `$message`；详情无数据不渲染 Descriptions 正文。

## 7. 响应式与暗色

- 含 `isNarrow`/`100vw` 的弹层在窄屏近全屏；工具条允许换行。
- 暗色跟随 CSS 变量；DictTag/Status 用语义色。

## 8. 跨库复刻清单

- [ ] 保留信息架构与操作链路（含抽屉/详情若有）
- [ ] AiCrud Schema 三件套（search/columns/edit）
- [ ] 空/载/错可恢复；无多余页面白卡
- [ ] 可换控件库；文案与权限点对照源码
