# 应用中心

**ID**: `PAGE.app_center`
**源码**:
- `forge-admin-ui/src/views/app-center/index.vue`
- `forge-admin-ui/src/views/app-center/applicationOverview.css`（若拆分）
- `components/AppCard.vue` / `AppMarketPanel.vue` / `SuiteEditorDrawer.vue` / `AppCreateWizard.vue` / `AppEditorDrawer.vue` / `AppCodePanel.vue`
**模式/壳**: `PATTERN.card-asset-grid` + 左树业务域 · 用户壳

## 1. 信息架构与结构树

```text
.app-center-page (height:100%; overflow:hidden)
├─ .app-center-view-head (min-h 56; pad 10×18; 底边框)
│  ├─ brand：34×34 渐变 mark + 「应用中心」15/650 + small 副文案
│  └─ segment Tabs：我的应用 | 应用市场（min-w 120; h 30）
├─ [MARKET] AppMarketPanel
└─ [MY_APPS] .app-center-layout (grid 236px | 1fr；折叠 52 | 1fr)
   ├─ .suite-nav
   │  ├─ .suite-nav-head h52：业务域 · 新建 · 折叠
   │  └─ .suite-list (overflow-y:auto ← 左滚动; min-h:0)
   │     ├─ 「全部应用」
   │     └─ 树行（indent level×12px；图标 20×20 r4）
   └─ .application-workspace (overflow:auto ← 右滚动)
      ├─ panel-toolbar h52：范围段控 / 搜索筛选 / 新建应用
      ├─ 应用卡网格 AppCard
      └─ 底部分页
侧抽屉：SuiteEditorDrawer / AppCreateWizard / AppEditorDrawer / AppCodePanel
```

滚动：左 `.suite-list`、右应用主区各自 `overflow:auto` + `min-height:0`；页根 `overflow:hidden`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页底 | 白底满高 | `--bg-primary` |
| 顶栏 | min 56；pad `10 18`；底边 | `--border-light` |
| brand mark | 34×34；r8 | 渐变 `#60a5fa→#2563eb` + 轻阴影 |
| brand 标题 | 15px / 650 | `#0f172a`（暗色应改 token） |
| segment 轨 | pad 3；r8；底 `#f2f3f5` | 选中胶囊 `--primary-color` 白字 |
| 左栏 | 236（折叠 52） | 右边框 `--border-light` |
| 域头 | h 52 | 与右工具栏对齐 |
| 域行 | min-h 38；图标 20 r4 | 选中 primary 12% mix |
| 树缩进 | `level * 12px` | `--suite-indent` |
| 工具栏 | h 52 | 同左头 |
| 资产卡 | 见 AppCard；非营销大阴影 | 操作进「更多」带图标 |

页面禁止再叠 Layout 级白卡 padding（壳已有 8px）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 我的应用 / 市场 | segment 蓝胶囊 | Tab / `?view=market` |
| 业务域选中 | 行浅蓝底 + 主色字 | 点击 / `suiteCode` query |
| 域折叠 | 栅格 52px 仅图标 | 折叠按钮 |
| 列表刷新 | suite-list opacity ~0.74 | loadSuites |
| 应用启停 | 卡状态 Tag | 更多菜单确认 |
| 最近访问 | 范围=RECENT | localStorage 最近约 30 id |
| 筛选空 | IllustratedEmpty + 重置引导 | 无匹配 |

## 4. 交互步骤

1. 进入 `/app-center`，默认「我的应用」；可读 query：`view` `suiteCode` `scope` `keyword` `status` `page`。
2. 左：全部应用 / 选域；展开折叠树；新建/编辑/启停/删域（Drawer）。
3. 工具栏：范围（全部/我创建/最近）、关键字、状态；「新建应用」向导。
4. 卡主操作「设计/访问」默认 **新开页签** 进 runtime（`edit=1` 可选）——偏好：勿挤占左树。
5. 更多：门户、设置、发布、源码、启停、删除（确认）。
6. 市场 Tab：模板浏览安装。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AppCard` | 应用资产卡；主按钮+更多菜单（项带左图标） |
| `AppMarketPanel` | 市场 |
| `SuiteEditorDrawer` / `AppCreateWizard` / `AppEditorDrawer` / `AppCodePanel` | 侧抽屉 |
| API | 套件树、应用分页、状态、删除 |

## 6. 空态 / Loading / 错误

- 无应用：`IllustratedEmpty` + 新建 CTA；有筛选时引导重置。
- Loading：卡区 skeleton/spin；左树 refreshing 半透明。
- 列表失败局部 notice + 可重试。

## 7. 响应式与暗色

- 窄屏顶栏 brand+tabs 换行；左栏可折到 52。
- 暗色：`--bg-*` / `--text-*`；brand 标题勿写死过浅；mark 渐变可保留。
- 卡网格随主区宽度 reflow。

## 8. 跨库复刻清单

- [ ] 左树独立滚动 + 顶「新建业务域」+ 宽≥~220（偏好）
- [ ] 顶 segment：我的应用 | 市场
- [ ] 设计/访问默认新开页签
- [ ] 资产卡非营销风；更多菜单项带语义图标
- [ ] 控件可换库；query 语义与 suite 同源保留
- [ ] 不可丢：无页面级额外白卡 padding
## 附录 · Query 与最近访问

| query | 作用 |
|-------|------|
| view=market | 市场 Tab |
| suiteCode | 左树选中域 |
| scope | 全部/我创建/最近 |
| keyword / status / page | 筛选与分页 |

最近访问写入 localStorage（约 30 个应用 id），范围段控 RECENT 读取。卡「更多」菜单项必须带左侧语义图标（DESIGN.md §6）。左栏折叠宽度 52 与「宽不能过窄」偏好折中：展开默认 236。
## 验收检查点

- [ ] 左树与右卡双滚动互不带动整页
- [ ] 折叠 52 / 展开 ≥220
- [ ] 设计访问默认新页签
- [ ] 更多菜单项均有左图标
- [ ] view=market 深链
- [ ] 空态 IllustratedEmpty + 新建
## 相关深稿

- [suite](./suite.md)
- [application-runtime](./application-runtime.md)
- [engines](./engines.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
