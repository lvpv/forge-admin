# 业务套件（业务域详情）

**ID**: `PAGE.app_center.suite.suiteCode`
**源码**:
- `forge-admin-ui/src/views/app-center/suite.[suiteCode].vue`
- `forge-admin-ui/src/views/app-center/components/ObjectCard.vue`
- `forge-admin-ui/src/views/app-center/components/AppCard.vue`
- `forge-admin-ui/src/views/app-center/components/SuiteAcceptancePanel.vue`
- `forge-admin-ui/src/views/app-center/components/SuiteEditorDrawer.vue`
- `forge-admin-ui/src/views/app-center/components/AppEditorDrawer.vue` / `AppCodePanel.vue`
- `BusinessObjectWizardDrawer` / `BusinessObjectEditorDrawer` / 嵌入 `BusinessObjectDesignerPage`
**模式/壳**: `PATTERN.custom` + 资产卡网格 · 用户壳

## 1. 信息架构与结构树

```text
.suite-detail-page (pad 20; bg --bg-secondary)          ← 页滚动
├─ header.suite-head (pad 16, r8, mb 16)
│  ├─ suite-head-top：返回 · 编辑/启停/删除业务域
│  ├─ suite-title：52 头像(IconRenderer|字首) · h1 24 · DictTag · 说明
│  └─ suite-stats 3 列：业务单元 / 访问入口 / 本页启用
└─ .suite-content-grid (1fr | 360–420；gap 16)
   ├─ main.suite-main
   │  ├─ section 业务单元：工具「业务域看板」「新建对象」+ ObjectCard 网格 + 分页
   │  └─ section 场景入口：新增入口 + AppCard 网格 + 分页
   └─ aside.suite-side (sticky top 16)
      └─ acceptance-section（浅蓝边底）SuiteAcceptancePanel compact
抽屉/嵌入：SuiteEditor · ObjectWizard/Editor · AppEditor · AppCode · ObjectDesigner
```

滚动：页面滚；右侧验收 `sticky`；≤1100 侧栏改静态堆叠。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 20（≤680→12） | |
| 头/节 | pad 16；边 1；r8 | `--bg-primary` |
| 头像 | 52×52；r8；无图标 `#eef2ff/#3730a3`；有图标 `--bg-secondary/#2563eb` | Icon 28 |
| h1 | 24px；ellipsis | |
| 说明 | 13px | `--text-secondary` |
| stats | 3 列；左条 `#dbeafe` 3px；pad `10 12`；值 20 / 标 12 | `--bg-secondary` |
| 内容栅格 | `1fr minmax(360px,420px)` | ≤1100→1 列 |
| 对象/入口网格 | `auto-fill minmax(360px,1fr)` gap 12 | ≤680→1 |
| 验收节 | 边 `#dbeafe`；底 `#f8fbff` | |
| 分页 | 右对齐；`mt:14` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 套件启停 Tag | DictTag `sys_enable_disable` | suite.status |
| 按钮文案 | 启停按钮动态 | `suiteStatusActionText` |
| 对象/入口 loading | 各 section spin | loadObjects / loadApps |
| 空 | empty「暂无业务单元/访问入口」 | |
| 验收点击 | 滚到对象或开设计/向导 | `@object-click` `@action` |
| 设计器嵌入 | 条件挂载 DesignerPage | designerVisible |

## 4. 交互步骤

1. 进入 `/app-center/suite/:suiteCode` 拉套件详情、对象页、入口页。
2. 头：编辑抽屉 / 启停确认 / 删除确认 → 回应用中心。
3. 业务单元：看板跳 stats（带 suiteCode）；新建对象向导；卡上打开/编辑/设计/统计/启停/删。
4. 场景入口：新增/配置 AppEditor；打开/源码/启停/删。
5. 右侧验收检查最小交付；可驱动对象点击与补齐动作。
6. 返回应用中心（与左树同源数据）。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `IconRenderer` / `DictTag` | 头像与状态 |
| `ObjectCard` / `AppCard` | 资产卡事件 |
| `SuiteAcceptancePanel` | compact 验收 |
| 各 Drawer / 嵌入设计器 | 编辑闭环 |

路由参数 `suiteCode`；分页 pageSize 选项与对象/入口独立。

## 6. 空态 / Loading / 错误

- 两区独立 spin/empty。
- 套件不存在时头信息降级显示 code；操作 disabled。
- 删除/启停走 dialog + message。

## 7. 响应式与暗色

- 1100 / 680 断点：侧栏下沉、stats 单列、网格单列、头操作换行。
- 验收浅蓝在暗色可改为 `color-mix(primary)`；主体走 `--bg-*`。

## 8. 跨库复刻清单

- [ ] 头统计 + 主区双资产网格 +  sticky 验收
- [ ] 与应用中心左树套件同源（同一 suiteCode）
- [ ] 设计/对象向导可嵌可抽屉，勿丢验收闭环
- [ ] 可换卡组件；保留启停/删确认
- [ ] 管理风边框表面，非营销域页
## 附录 · 抽屉与嵌入

同页挂载：

- `SuiteEditorDrawer` / `BusinessObjectWizardDrawer` / `BusinessObjectEditorDrawer`
- `AppEditorDrawer` / `AppCodePanel`
- 条件 `BusinessObjectDesignerPage`（设计对象）

验收面板 `@action` 可驱动新建对象、打开设计等补齐路径；`@object-click` 定位到对应 ObjectCard。统计「本页启用」基于当前入口页 `status===1` 计数，不是全域。
## 验收检查点

- [ ] 头像 IconRenderer / 字首双态
- [ ] 三统计数字正确
- [ ] 对象/入口独立分页与 empty
- [ ] 右侧验收 sticky；≤1100 下沉
- [ ] 新建对象/入口抽屉可保存回刷
- [ ] 删除业务域回应用中心
## 相关深稿

- [object](./object.md)
- [index](./index.md)
- [stats-dashboard](./stats-dashboard.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
