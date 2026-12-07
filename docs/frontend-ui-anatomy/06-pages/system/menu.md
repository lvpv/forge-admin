# 菜单管理

**ID**: `PAGE.system.menu`
**源码**:
- `forge-admin-ui/src/views/system/menu.vue`
- `forge-admin-ui/src/views/system/menuPage.css`
- `forge-admin-ui/src/views/system/composables/useMenuPage.js`
- `forge-admin-ui/src/views/system/components/MenuDirectoryPanel.vue`
- `forge-admin-ui/src/views/system/components/MenuResourceToolbar.vue`
- `forge-admin-ui/src/views/system/components/MenuResourceTable.vue`
- `forge-admin-ui/src/views/system/components/MenuResourceDetail.vue`
- `forge-admin-ui/src/views/system/components/MenuResourceEditor.vue`
- `forge-admin-ui/src/components/IconSelector.vue`
**模式/壳**: `PATTERN.master-detail` + `PATTERN.three-column`（表 + 详情层）；菜谱 `RECIPE.menu-three-column`；用户壳

## 1. 信息架构与结构树

```text
.system-menu-page (bg --bg-secondary；列 gap 8；overflow hidden)
├─ header.menu-workbench-header（固定卡）
│   h1「菜单管理」| client-segment（全部+各客户端）| 刷新
└─ MasterDetailWorkspace (persist-key=system-menu-255, aside=316, min=240)
   ├─ #aside MenuDirectoryPanel
   │   搜索树关键字 · 目录树 · 新增根 · 展开/折叠 · 节点 action
   └─ .menu-resource-pane（中栏，自管滚动子区）
       ├─ .resource-context：面包屑 + 摘要 +「本级操作」下拉
       ├─ MenuResourceToolbar：关键字/类型/可见性 · 新增 · 批量
       └─ MenuResourceTable：直属子项（勾选/排序/进详情）
├─ MenuResourceDetail（右详情层/抽屉式，随 activeResource）
├─ MenuResourceEditor（编辑抽屉，宽 drawerWidth）
├─ 批量迁移 Modal min(480px, 100vw-32)
└─ IconSelector（trigger=false，表格改图标）
```

三区滚动：左目录、中表、右详情正文各自独立；宿主可加 `menu-page-host-no-scroll`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页背景 | `--bg-secondary` | |
| 顶栏 | padding `9px 12px`；边 1；圆角 6；grid 三列 | `--bg-primary` |
| 标题 | 16px / 650 | |
| client-segment | padding 2；圆角 6；钮 min-h 24；字 12 | 按下：primary 边+字、字重 600 |
| aside | 316；最小 240 | persist `system-menu-255` |
| context 条 | min-h 50；padding `8px 12px`；底边 | |
| 摘要字 | 12；`--text-secondary` | |
| 迁移弹 | `min(480px, calc(100vw - 32px))` | mask 在 loading 时不可关 |

更多见表/目录/编辑子组件 scoped 样式。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 客户端筛选 | segment `aria-pressed` | `handleClientTabChange` |
| 树选中/展开 | selected/expanded keys | 进入资源 `enterResource` |
| 加载 | 刷新按钮 loading；表 loading | `loadResourceTree` |
| 搜索命中 | 摘要「N 项结果 · 含下级」 | keyword/type/status |
| 多选 | 表头半选/全选；工具栏批量 | check |
| 详情打开 | Detail 展示 activeResource | 行详情/名称 |
| 编辑抽屉 | Editor v-model show | 新增/编辑 |
| 迁移 | Modal；子项随上级提示 | 批量 move / 单条移动 |
| 图标点选 | 隐藏 IconSelector 回写 | 表内改图标 |

## 4. 交互步骤

1. 顶栏切客户端或「全部」→ 重载树/表。
2. 左树点目录 → 中栏面包屑更新 → 显示直属子项；可「本级操作」。
3. 工具栏筛选；「新增」相对当前节点或根。
4. 勾选 → 批量移动/删除/清空；移动选目标上级 → 确认。
5. 行：进入下级、详情、更多（编辑/删/迁/显隐等）、改图标、拖排序提交。
6. 详情可「进入」子级或「编辑」打开抽屉；抽屉保存 `handleDrawerSubmit`。
7. 刷新整树。

## 5. 子组件与数据依赖

- `useMenuPage`：树、过滤、勾选、抽屉 schema、路由/组件选项渲染。
- Directory/Toolbar/Table/Detail/Editor 事件见 template `@`。
- 资源字段影响 UI：`resourceName`/`resourceType`/`clientCode`/`visible`/icon/route/component/sort。
- IconSelector：`RECIPE.icon-picker`。

## 6. 空态 / Loading / 错误

- 表空：Toolbar「重置」；Table 内 empty（含搜索无结果文案）。
- loading 禁用部分操作；batchActionLoading 锁迁移弹。
- 错误：message；无整页 error。

## 7. 响应式与暗色

- 顶栏 client-segment 横向滚动；窄屏 MasterDetail 堆叠；迁移弹宽度用 vw。
- 颜色全走 CSS 变量；暗色自动。

## 8. 跨库复刻清单

- [ ] 顶栏客户端 segment + 三区（目录\|表\|详情）
- [ ] aside≈316、persist `system-menu-255`
- [ ] 图标字段接统一 IconSelector
- [ ] 批量迁移与面包屑上下文
- [ ] 可换表格实现；不可丢直属子项 vs 搜索含下级语义
