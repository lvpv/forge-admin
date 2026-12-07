# 应用设置

**ID**: `PAGE.app_center.application_settings.applicationCode`
**源码**:
- `forge-admin-ui/src/views/app-center/application-settings.[applicationCode].vue`
- `components/settings/AppSettingsBasic|Access|Navigation|Permission|Globalization|Advanced.vue`
- `components/portal/portal-config.js` / `portal-shell-layouts.js`
**模式/壳**: `PATTERN.custom` · `SHELL.empty`（`position:fixed; inset:0` 自管滚动，覆盖 body overflow:hidden）

> 索引标注「弃用」倾向：能力逐步并入 runtime「设置」Tab，但本路由仍可用；与发布页共享顶栏信息架构。

## 1. 信息架构与结构树

```text
.application-settings-page (100vh; overflow-y:auto; fixed inset 0; bg --bg-secondary)
├─ header.settings-page-header sticky z20 top0 h56
│  ├─ 返回圆钮 → Runtime
│  ├─ 应用名 12 tertiary + h1「应用设置」18/650
│  └─ 预览门户 · 保存设置
├─ nav.settings-app-tabs sticky top56
│  └─ 页面管理 | 应用设置(active) | 应用发布
└─ n-spin
   ├─ [ok] .settings-layout (min(1280,100%-48); grid 200px | 1fr; gap 20; my 20)
   │  ├─ aside.settings-nav (pad 8; sticky 内容)
   │  │  └─ 按钮行 h42：基础属性/访问地址/导航与布局/应用权限/全球化/高级
   │  └─ main.settings-content → 对应 AppSettings*
   └─ [fail] n-result error + 重新加载
```

滚动：**页面根** `overflow-y:auto`；顶栏/Tabs sticky。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 顶栏 | h 56；pad `0 20`；底边 | `--bg-primary` |
| 应用名 / h1 | 12 tertiary · 18/650 | |
| Tabs 条 | pad `6 20`；gap 2；`top:56` | |
| Tab 按钮 | pad `5 14`；r6；字 13 lh20 | active：`--bg-tertiary` + 600 |
| 布局宽 | `min(1280px, calc(100% - 48px))` | 中列 200 |
| nav 项 | h 42；pad `0 12`；gap 10；r6 | hover/active `--bg-tertiary` |
| section 卡 | 边 1；r8；pad 24 | deep `.settings-section-card` |
| 卡头 h2/p | 18/650 · 13 tertiary；`mb:22` | |
| ≤768 | 顶栏 pad 12；单列；nav 横滚 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spin | `businessApplicationDetailByCode` |
| 加载失败 | Result + loadError | catch |
| section | 左 nav active；`?section=` | selectSection |
| saving | 保存按钮 loading | update + portalConfig |
| 名称空 | error message → 切 basic | 校验 |
| slug 冲突 | 切 access + error | `checkSlug` / API |
| 预览/发布禁用 | 无 application | |
| 保存成功 | success「重新发布后正式门户生效」 | 后 reload |

sections：`basic|access|navigation|permission|globalization|advanced`。

## 4. 交互步骤

1. watch `applicationCode` 立即加载；合并 portalConfig + 应用字段到 `settingsModel`；导航 pageOrder 缺省用 inAppBuilder 页排序。
2. 左栏切换写 query.section。
3. 保存：校验名 → slug → `updateBusinessApplication` → `saveBusinessApplicationPortalConfig`（strip 应用字段 + sync shell navigation）。
4. pageOrder 写回 `options.inAppBuilder.nodes[].sort`。
5. 「预览门户」→ ApplicationPortal（slug 优先）；顶 Tab 去 Runtime/Publish。
6. 返回圆钮/「页面管理」→ Runtime。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AppSettingsBasic` | 名/图标/说明/启停 |
| `AppSettingsAccess` | slug；`checkSlug` expose |
| `AppSettingsNavigation` | 导航；`pages` 自 inAppBuilder.nodes |
| `AppSettingsPermission` / `Globalization` / `Advanced` | 权限/全球化/高级 |

API：`businessApplicationDetailByCode`、`updateBusinessApplication`、`saveBusinessApplicationPortalConfig`、`checkBusinessApplicationSlugAvailable`。

## 6. 空态 / Loading / 错误

- 失败 Result「应用设置加载失败」。
- 保存错误 message；slug 引导修正。
- 无应用时操作按钮 disabled。

## 7. 响应式与暗色

- ≤768 导航改横向滚动 chips。
- fixed 满屏；暗色 `--bg-secondary` 页底 + primary 表面。

## 8. 跨库复刻清单

- [ ] sticky 顶栏 + 三 Tab（页面/设置/发布）对齐发布页
- [ ] 左 6 段设置 nav + section query
- [ ] 保存双写应用元数据与 portalConfig；强调「发布后生效」
- [ ] 可换表单控件；保留 slug 校验
- [ ] empty 壳自管滚动，勿再套 Layout 白卡
## 附录 · 保存载荷

1. `updateBusinessApplication`：name/icon/description/status/options(JSON，含 pageOrder 写回 nodes.sort)
2. `saveBusinessApplicationPortalConfig`：portalSlug + `syncPortalShellNavigationFields(stripApplicationFields(model))`

`stripApplicationFields` 删除 id/applicationName/applicationCode/portalSlug/icon/description/status，避免门户配置污染应用主键字段。成功文案明确「重新发布后正式门户生效」。
## 验收检查点

- [ ] sticky 顶栏 + Tabs 不挡内容
- [ ] section query 深链可恢复
- [ ] 空名称保存拦截并切 basic
- [ ] slug 冲突切 access
- [ ] 保存成功提示含「重新发布」
- [ ] ≤768 nav 横滚
- [ ] fixed 壳覆盖 body overflow
## 相关深稿

- [application-publish](./application-publish.md)
- [application-runtime](./application-runtime.md)
- [application-portal](./application-portal.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
