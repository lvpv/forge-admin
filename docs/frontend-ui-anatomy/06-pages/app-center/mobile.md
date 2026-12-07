# 移动端中心

**ID**: `PAGE.app_center.mobile`
**源码**:
- `forge-admin-ui/src/views/app-center/mobile.vue`
- `forge-admin-ui/src/views/app-center/shared-center.css`
- `forge-admin-ui/src/views/app-center/components/AppCard.vue`
- `forge-admin-ui/src/views/app-center/components/AppEditorDrawer.vue`
**模式/壳**: `PATTERN.custom` + `PATTERN.card-asset-grid` · 用户壳

## 1. 信息架构与结构树

```text
.center-shell
├─ header
│  ├─ 返回 · 刷新 · 新增移动入口
│  ├─ h1「移动端中心」
│  └─ 说明：菜单与角色授权统一接入
├─ section.mobile-summary (grid 4)
│  ├─ 全部入口
│  ├─ 列表入口（runtimeOpenMode=LIST）
│  ├─ 填报入口（CREATE_FORM）
│  └─ 已同步菜单（options.adminMenu.syncEnabled）
└─ section.entry-panel
   ├─ panel-head + 入口模式 select（H5/ROUTE/EXTERNAL，宽 180）
   ├─ n-spin → entry-grid(2) AppCard / n-empty「暂无移动访问入口」
   └─ pagination 6/12/24
└─ AppEditorDrawer（默认 appType=MOBILE, entryMode=H5）
```

滚动：整页随壳；与集成中心同构。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| shell / header | 同 `shared-center.css`：pad 20；头 pad 16 r8 | |
| summary | 4 列 gap 12；卡 min-h 86 pad 14 r8 | `--border-light` |
| icon | 42；`#2563eb`；字 24 | |
| 计数 / 标签 | 22 / 12 | `--text-primary/secondary` |
| mode-select | 180（≤620→100%） | |
| entry-grid | 2 列 gap 12 | ≤960 仍 2；≤620→1 |
| 面板 strong | 15px | |

与集成页共享视觉语言，差异只在摘要语义与筛选维度。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading / 空 | spin / empty | `loadApps` |
| 入口模式筛 | select → 服务端 `entryMode` | H5/ROUTE/EXTERNAL |
| 摘要计数 | 四卡数字 | total / LIST / CREATE_FORM / 菜单同步 |
| 打开 | H5/EXTERNAL → 新窗；否则 router | `openInfo` |
| 启停/删除 | message + 刷新 / dialog | AppCard 事件 |

## 4. 交互步骤

1. 挂载拉套件摘要 + `businessAppPage({ appType:'MOBILE', entryMode })`。
2. 新增：抽屉预填 MOBILE/H5；编辑先 `businessAppDetail`。
3. 筛入口模式重载；分页改尺寸回页 1。
4. 打开：不可开 warning；H5/外链 `window.open`；路由型 `router.push`。
5. 启停/删除与集成中心同交互文案（移动入口）。
6. 返回应用中心。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AppCard` | 同集成中心事件 |
| `AppEditorDrawer` | suites + editingApp |

UI 字段：`runtimeOpenMode` / `options.runtimeOpenMode` / `options.adminMenu.syncEnabled` / `adminMenuSyncEnabled`。API 同 `business-app` 族。

## 6. 空态 / Loading / 错误

- 空文案：「暂无移动访问入口」。
- Loading：spin；打开失败 warning。
- 删除确认标题「删除移动入口」。

## 7. 响应式与暗色

- 断点与 integration 对齐（960 / 620）。
- 暗色走 `--bg-*`；摘要 icon 蓝保持语义一致。

## 8. 跨库复刻清单

- [ ] 四摘要：全部/列表/填报/已同步菜单
- [ ] 入口模式服务端筛选（非纯前端）
- [ ] H5/外链新窗；菜单同步字段可读
- [ ] 与集成中心共享 AppCard/Drawer，勿复制第三套卡片皮肤
- [ ] 可换 Naive；保留 MOBILE 类型约定
## 附录 · runtimeOpenMode

摘要「列表/填报」读取顺序：`app.runtimeOpenMode` → `JSON.parse(options).runtimeOpenMode` → 默认 `LIST`。菜单同步：`options.adminMenu.syncEnabled` 或 `adminMenuSyncEnabled`。

入口模式选项固定：`H5` 移动端页面、`ROUTE` 系统已有页面、`EXTERNAL` 外部链接。打开时 H5 与 EXTERNAL 一律新窗，避免嵌在管理壳内。
## 验收检查点

- [ ] 四摘要卡数字与列表语义一致
- [ ] entryMode 变更触发服务端重查
- [ ] 新建默认 MOBILE + H5
- [ ] H5/EXTERNAL 新窗；ROUTE 站内跳转
- [ ] 删除确认文案含应用名
- [ ] ≤620 单列且 select 满宽
- [ ] 与 integration 视觉同构、文案不串
## 相关深稿

- [integration](./integration.md)
- [app-entry](./app-entry.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。
