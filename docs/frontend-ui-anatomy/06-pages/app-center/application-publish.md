# 应用发布

**ID**: `PAGE.app_center.application_publish.applicationCode`
**源码**:
- `forge-admin-ui/src/views/app-center/application-publish.[applicationCode].vue`
- `components/publish/AppPublishStatusCard.vue`
- `components/publish/AppPublishAccess.vue`
- `components/publish/AppPublishAiAssistant.vue`
- `components/publish/AppPublishDistribute.vue`
- `components/publish/AppPublishVersionHistory.vue`
- `workspace-redirect.js`
**模式/壳**: `PATTERN.custom` · `SHELL.empty`（fixed 满屏自滚，同设置页）

## 1. 信息架构与结构树

```text
.application-publish-page (100vh; overflow-y:auto; fixed; bg --bg-secondary)
├─ header.publish-header h56 grid(1fr | auto | 1fr)
│  ├─ left：返回圆钮 · breadcrumb（返回设计/预览/页面管理）· 标题
│  ├─ tabs：页面管理|应用设置|应用发布(active)
│  └─ actions：电脑端运行 · 立即发布
└─ n-spin
   ├─ [ok] .publish-page-body (宽 min(1280,100%-48); gap 20; my 20)
   │  ├─ AppPublishStatusCard（启停）
   │  └─ .publish-section-layout (180 | 1fr)
   │     ├─ aside nav sticky top72：访问地址 / AI 助理 / 应用分发 / 发布历史
   │     └─ main：Access | AiAssistant | Distribute | VersionHistory
   └─ Result error + 重新加载
```

滚动：页根；左 nav sticky。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 顶栏 | h 56；pad `0 14`；三列 grid gap 16 | `--bg-primary` |
| breadcrumb | pad `4 6`；r4；字 13 | hover `--bg-tertiary` |
| 标题 span/strong | 13 tertiary · 15/600 ellipsis | |
| Tab | pad `5 14`；r6；13 lh20 | active 底 tertiary + 600 |
| body 宽 | `min(1280px, calc(100% - 48px))` | |
| 左 nav | pad 8；r10；sticky top 72 | 项 pad `9 12`；gap 8 |
| nav active | 底 `#e8f1ff`；字 `#1677ff` / 600 | |
| section 卡 | pad 24；r10；轻阴影 `0 1px 3px rgb(31 35 41/4%)` | |
| 卡 h2 | 17/650 | |
| 立即发布 | 需 `status===1` | primary + Rocket 图标 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading / 失败 | spin / Result | detailByCode |
| 启停 toggling | StatusCard | `updateBusinessApplicationStatus` |
| 发布段 | access/ai/distribute/history | 默认 history |
| 立即发布禁用 | 无应用或 status≠1 | |
| 返回文案 | 返回预览/设计/页面管理 | query draft/edit/fromPageDesign |
| 电脑端运行 | 新开 Portal（slug） | 可带 pageId |

## 4. 交互步骤

1. watch code 加载应用；解析 `inAppBuilder.nodes` 供 AI 段。
2. 左栏切四段；历史段 `preparePublish` 由顶栏「立即发布」触发。
3. 分发/AI `@changed` 刷新应用；历史 `@navigate` 走 deprecated workspace 重定向。
4. StatusCard 切换启停。
5. 顶 Tab：Runtime（带回设计/预览 query）/ Settings / 当前发布。
6. 「电脑端运行」新页签门户。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AppPublishStatusCard` | `@toggle` |
| `AppPublishAccess` | 访问地址展示 |
| `AppPublishAiAssistant` | pages + `@changed` |
| `AppPublishDistribute` | 分发 |
| `AppPublishVersionHistory` | ref `preparePublish`；`@navigate` |

API：`businessApplicationDetailByCode`、`updateBusinessApplicationStatus`。

## 6. 空态 / Loading / 错误

- 加载失败可重试；子段 empty 自管。
- 发布校验失败在 VersionHistory/preparePublish 内呈现阻断项（见组件）。
- status≠1 不能点立即发布。

## 7. 响应式与暗色

- 顶栏三列在窄屏可能挤压，Tab 居中优先；body 宽随视口。
- active 蓝底字面量，暗色可改 primary mix；表面变量。

## 8. 跨库复刻清单

- [ ] 与设置页同构顶栏三 Tab
- [ ] 状态卡 + 四发布段 + sticky 左 nav
- [ ] 立即发布门控 status=1；版本以服务端为准
- [ ] 从设计/预览返回保留 draft/edit query
- [ ] 可换按钮；保留分发与门户运行新开页签
## 附录 · 返回 query 保留

| 来源 query | runtimeReturnLabel | 回 Runtime 时带 |
|------------|--------------------|-----------------|
| draft=1 | 返回预览 | draft + returnEdit + pageId? |
| edit/fromPageDesign/returnEdit | 返回设计 | edit / returnEdit + pageId? |
| 其它 | 页面管理 | {} |

`openPcRuntime` 使用 `portalSlug || applicationCode` 打开 `ApplicationPortal`，与列表「运行」一致。
## 验收检查点

- [ ] 默认段为发布历史
- [ ] status≠1 不可立即发布
- [ ] 启停刷新 StatusCard
- [ ] 从设计返回保留 edit/draft
- [ ] 电脑端运行新开 portal slug
- [ ] 左 nav sticky active 高亮
## 相关深稿

- [application-settings](./application-settings.md)
- [application-runtime](./application-runtime.md)
- [application-portal](./application-portal.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
