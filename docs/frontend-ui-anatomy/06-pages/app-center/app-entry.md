# 访问入口（打开桥）

**ID**: `PAGE.app_center.app_entry`
**源码**:
- `forge-admin-ui/src/views/app-center/app-entry.vue`
- API：`businessAppOpenInfo`
**模式/壳**: `PATTERN.custom` · 用户壳（居中结果页；成功内嵌时近满屏 iframe）

> 说明：本页不是「入口列表管理」，而是**解析并打开**某个访问入口（路由 `/app-center/app/:appId` 或 params.appId）。列表管理在应用中心/套件/集成/移动端的 AppCard。

## 1. 信息架构与结构树

```text
.app-entry-page (grid place-items:center; min-h 100%; pad 24; bg --bg-secondary)
├─ [frameUrl] iframe.entry-frame          ← 内部路径或可内嵌 URL
│     width/height 100%；min-h calc(100vh - 96px)
├─ [blank] n-empty.blank-holder          ← EXTERNAL/H5 无地址：不跳转不报错
│     pad 48 0；文案「该入口未配置打开地址」
└─ [else] n-result
      status: loading→info / 有外链→success / 否则 warning
      title/description 动态
      footer：返回应用中心 ·（可选）在新窗口打开
```

滚动：结果页短内容居中；iframe 自带文档滚动。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | pad 24；居中 grid | `--bg-secondary` |
| iframe | 100%×100%；`min-height: calc(100vh - 96px)` | 无边框 |
| blank | 上下 pad 48 | |
| Result footer | n-space center | secondary + primary |

无业务白卡套层；失败态用 Result，成功内嵌直接铺 iframe。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 解析中 | Result info「正在打开访问入口」 | `loading=true` |
| 缺 ID | warning「缺少访问入口 ID」 | 无 appId |
| EXTERNAL/H5 无 URL | Empty blank | 不自动跳、不报错 |
| EXTERNAL/H5 相对路径 `/` | iframe 内嵌 | `frameUrl=url` |
| EXTERNAL/H5 绝对 http | success +「在新窗口打开」 | 不自动 popup |
| IFRAME | `router.replace(/iframe?…)` | 系统 iframe 页 |
| API | warning 文案：保留接口能力，不跳集成中心 | |
| canOpen=false | warning + message | |
| 其它可开 | `router.replace(targetRoute)` 并注入上下文 query | |

## 4. 交互步骤

1. `onMounted` → `resolveAppId`（params 或 path `/app-center/app/:id`）→ `businessAppOpenInfo`。
2. 按 `openType` 分流：外链手动开、内嵌、iframe 路由、API 提示、或内部路由。
3. 上下文 query 注入：`appId` `menuKey` `menuResourceId` `title` `runtimeOpenMode`（缺省才补）。
4. 「返回应用中心」；有 `externalUrl` 时「在新窗口打开」`noopener,noreferrer`。
5. 无确认框；外链禁止自动弹窗。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| Naive `n-empty` / `n-result` / `n-button` | 三态 UI |
| `businessAppOpenInfo` | `openType` `targetUrl` `targetRoute` `canOpen` `message` `appId` `appName` `activeMenuKey` `menuResourceId` `runtimeOpenMode` |

无自研子组件；无 AppEntryWizard（旧 stub 已过时）。

## 6. 空态 / Loading / 错误

- Loading：Result info，非全屏 spin。
- 未配置地址：Empty，静默。
- 不可开：Result warning + 后端 message。
- 缺 ID：本地 warning 文案。

## 7. 响应式与暗色

- Result/Empty 居中自适应；iframe min-height 随视口。
- 背景 `--bg-secondary`；Result 跟 Naive 主题暗色。

## 8. 跨库复刻清单

- [ ] 打开桥语义：解析 openInfo，不在此页 CRUD 入口
- [ ] 外链不自动 popup；无地址 Empty 静默
- [ ] IFRAME/API/ROUTE 分流与上下文 query
- [ ] 可换 Result 组件；不可丢 openType 矩阵
- [ ] 与菜单/runtime 的 menuKey 透传保留
## 附录 · openType 矩阵（复刻必测）

| openType | 行为 |
|----------|------|
| EXTERNAL / H5 | 无 URL→Empty；`/` 开头→iframe；http→手动新窗 |
| IFRAME | replace `/iframe` + context query |
| API | Result 提示，不进集成中心 |
| 其它 + canOpen | replace targetRoute/targetUrl |
| !canOpen | warning + 后端 message |

`buildContextQuery` 仅在目标缺省时补 `appId/menuKey/menuResourceId/title/runtimeOpenMode`，避免覆盖业务自带 query。
## 验收检查点

- [ ] 缺 appId 显示 warning Result，不白屏
- [ ] EXTERNAL 无地址 → Empty，控制台无 error toast
- [ ] 相对路径 iframe 可滚动，min-height 生效
- [ ] 绝对 URL 不自动 window.open
- [ ] IFRAME 类型跳转 `/iframe` 且带 title/menuKey
- [ ] API 类型不误进集成中心
- [ ] 「返回应用中心」可达
## 相关深稿

- [index](./index.md)
- [application-portal](./application-portal.md)
- [integration](./integration.md)
- [mobile](./mobile.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
## 与入口列表页的边界

| 页面 | 职责 |
|------|------|
| 应用中心 / 套件 / 集成 / 移动 | CRUD 访问入口资产 |
| 本页 app-entry | 仅解析 `openInfo` 并打开 |

路由常见形态：`/app-center/app/:appId`。不要在本页加列表或向导；向导属于各资产中心的 `AppEditorDrawer`。
