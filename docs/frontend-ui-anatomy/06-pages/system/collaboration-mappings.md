# 协作映射

**ID**: `PAGE.system.collaboration.mappings`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/mappings.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-mappings-page
└─ n-card.h-full
   ├─ 连接 Select width=320 + 刷新
   └─ Tabs orgs/users/posts/tags → n-data-table max-height=560
```

> 先选连接(320)再 Tabs：部门/用户/岗位/标签映射表；tableMaxHeight=560。

滚动：表体/抽屉内部；页面根交给壳，勿重复叠加白卡 padding（自带页头说明的页面除外）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 连接 Select | width 320px | inline |
| 表 max-height | 560 | tableMaxHeight |
| 密度 | small；编辑 top label 常见 | Naive / AiCrud |

色板优先 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认 | 主列表/主面板 | 进入路由 |
| Loading | 表/按钮 loading | 请求中 |
| 空 | AiCrud/NEmpty 默认 | 无数据 |
| Tab | 激活 pane | 切换 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.mappings`（组件 `CollaborationMappings`），完成首屏加载。
2. 按页头/工具区完成筛选与主操作。
3. 提交成功刷新列表；失败保留表单并 message。
4. 先选连接(320)再 Tabs：部门/用户/岗位/标签映射表；tableMaxHeight=560。
5. 搜索 Enter；确认类删除走 dialog。

## 5. 子组件与数据依赖

- UI 依赖：页内 Naive / AiCrud。
- 源码规模：collaboration/mappings.vue≈158 行。
- 接口见源码 request/api。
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
- [ ] 自定义表/Tabs 与过滤入口
- [ ] 空/载/错可恢复；无多余页面白卡
- [ ] 可换控件库；文案与权限对照源码
