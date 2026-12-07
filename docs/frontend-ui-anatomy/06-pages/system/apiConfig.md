# API 配置

**ID**: `PAGE.system.apiConfig`
**源码**:
- `forge-admin-ui/src/views/system/apiConfig.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.api-config-page
└─ AiCrudPage api=`/system/apiConfig` modal≈960px add「t('system.apiConfig.add')」
```

> AiCrud（modal 960）+ 配置详情 Modal；工具栏含智能/刷新类操作。

滚动：表体/抽屉内部；页面根交给壳，勿重复叠加白卡 padding（自带页头说明的页面除外）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹宽 | 960px | modal-width |
| 样式尺寸摘录 | 100% | scoped CSS |
| 样式尺寸摘录 | 8px | scoped CSS |
| 密度 | small；编辑 top label 常见 | Naive / AiCrud |

色板优先 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 | 主列表/主面板 | 进入路由 |
| Loading | 表/按钮 loading | 请求中 |
| 空 | AiCrud/NEmpty 默认 | 无数据 |

## 4. 交互步骤

1. 进入 `PAGE.system.apiConfig`（组件 `ApiConfig`），完成首屏加载。
2. 使用 AiCrud 查询/重置/刷新与「t('system.apiConfig.add')」；行内编辑/删除/详情。
3. 提交成功刷新列表；失败保留表单并 message。
4. AiCrud（modal 960）+ 配置详情 Modal；工具栏含智能/刷新类操作。
5. 搜索 Enter；确认类删除走 dialog。

## 5. 子组件与数据依赖

- UI 依赖：`DictTag`、`SystemTableCell`。
- 源码规模：apiConfig.vue≈653 行。
- AiCrud `api`：`/system/apiConfig`；其余见 `api-config`。
- 影响 UI 字段：名称/编码/状态字典、时间列、行操作；详情以 columns/schema 为准。

## 6. 空态 / Loading / 错误

- 空态：表格内置空。
- Loading：表格与主按钮；避免整页无意义遮罩。
- 错误：`$message`；详情无 data 不渲染正文。

## 7. 响应式与暗色

- `isNarrow`/`100vw` 弹层窄屏近全屏；工具条可换行。
- 暗色跟随 CSS 变量。

## 8. 跨库复刻清单

- [ ] 保留信息架构与操作链路
- [ ] AiCrud Schema（search/columns/edit）
- [ ] 空/载/错可恢复；无多余页面白卡
- [ ] 可换控件库；文案与权限对照源码
