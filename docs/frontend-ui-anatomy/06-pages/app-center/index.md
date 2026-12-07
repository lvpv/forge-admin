# 应用中心

**ID**: `PAGE.app_center`
**源码**: forge-admin-ui/src/views/app-center/index.vue；applicationOverview.css；components/AppCard.vue；AppMarketPanel.vue；SuiteEditorDrawer.vue；AppCreateWizard.vue
**模式/壳**: PATTERN.card-asset-grid + 左树业务域 · 用户壳（BusinessWorkbench 等）

## 1. 信息架构与结构树
```text
app-center-page (height:100%, overflow:hidden)
├─ app-center-view-head (min-h 56, pad 10×18, 底边框)
│  ├─ brand：34×34 渐变 mark + 标题「应用中心」+ small 副文案
│  └─ segment Tabs：我的应用 | 应用市场（min-w 120, h 30）
├─ [MARKET] AppMarketPanel
└─ [MY_APPS] app-center-layout (grid 236px | 1fr；折叠 52px | 1fr)
   ├─ suite-nav（独立纵向滚动 .suite-list）
   │  ├─ suite-nav-head h52：业务域 + 新建 + 折叠
   │  └─ suite-list：全部应用 + 树行（indent level×12px）
   └─ application-workspace（主区滚动）
      ├─ panel-toolbar：范围段控 / 搜索筛选 / 新建应用
      ├─ 应用卡网格 AppCard
      └─ 底部分页
侧抽屉：SuiteEditorDrawer / AppCreateWizard / AppEditorDrawer / AppCodePanel
```
滚动：左侧 `.suite-list`、右侧应用主区各自 `overflow:auto` + `min-height:0`。

## 2. 尺寸与样式 Token
| 元素 | 尺寸/色/圆角/字号 | Token |
|------|-------------------|-------|
| 页底 | 白底满高 | `--bg-primary` |
| 顶栏高 | min 56px，pad `10px 18px` | 底边 `--border-light` |
| brand mark | 34×34，r8 | 渐变 `#60a5fa→#2563eb` + 阴影 |
| brand 标题 | 15px / 650 | `#0f172a` |
| segment 轨 | pad 3，r8，底 `#f2f3f5` | 选中胶囊 `--primary-color` 白字 |
| 左栏宽 | 236px（折叠 52） | 右边框 `--border-light` |
| 域行高 | min 38px，图标 20×20 r4 | 选中底 primary 12% mix |
| 树缩进 | `level * 12px` | `--suite-indent` |
| 工具栏 | 与左头同高 52 | 对齐底部分隔线 |

## 3. 状态表
| 状态 | 视觉 | 触发 |
|------|------|------|
| 我的应用 / 市场 | segment 蓝胶囊选中 | Tab / `?view=market` |
| 业务域选中 | 行浅蓝底 + 主色字 | 点击域 / `suiteCode` query |
| 域折叠 | 栅格变 52px，仅图标 | 折叠按钮 |
| 列表刷新中 | suite-list opacity 0.74 | loadSuites |
| 应用启停 | 卡状态 Tag | 更多菜单确认 |
| 最近访问 | 范围=RECENT | localStorage 最近 30 个 id |

## 4. 交互步骤
1. 进入 `/app-center`，默认「我的应用」。
2. 左侧选业务域或「全部应用」；可展开/折叠树、新建/编辑/启停/删域。
3. 工具栏切范围（全部/我创建/最近）、关键字与状态筛选；「新建应用」开向导。
4. 卡主操作「设计/访问」默认 `window.open` 新页签进 runtime（`edit=1` 可选）。
5. 更多：门户、设置、发布、源码、启停、删除——删除有确认对话框。
6. 市场 Tab 浏览模板安装。

## 5. 子组件与数据依赖
- `AppCard`：应用资产卡；`AppFilterBar` / 内建筛选。
- `AppMarketPanel`：市场视图。
- `SuiteEditorDrawer` / `AppCreateWizard` / `AppEditorDrawer` / `AppCodePanel`。
- API：业务套件/应用列表、状态、删除；路由 query：`view` `suiteCode` `scope` `keyword` `status` `page`。
- 偏好：设计/访问新开页签，避免挤占概览左树。

## 6. 空态 / Loading / 错误
- 无应用：`IllustratedEmpty` + 新建 CTA；有筛选时文案引导重置。
- Loading：卡区 skeleton / spin；左树 refreshing 半透明。
- 错误：列表失败可重试（与流程模型卡页同类局部 notice）。

## 7. 响应式与暗色
- 窄屏顶栏 brand+tabs 换行；左栏可折叠到 52px。
- 暗色：表面走 `--bg-*` / `--text-*`；brand mark 渐变可保留，标题勿写死过浅色时需跟 token。
- 应用卡网格随主区变窄自动 reflow（见 AppCard / overview CSS）。

## 8. 跨库复刻清单
- [ ] 左树独立滚动 + 顶「新建业务域」+ 宽≥~220
- [ ] 顶 segment：我的应用 | 市场
- [ ] 设计/访问默认新开页签
- [ ] 资产卡非营销风；操作进「更多」带图标
- [ ] 控件可换库，信息架构与 query 语义保留
