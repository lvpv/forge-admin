# 应用工作台（控制台）

**ID**: `PAGE.app_center.application.applicationCode`
**源码**:
- `forge-admin-ui/src/views/app-center/application.[applicationCode].vue`
- `forge-admin-ui/src/views/app-center/application-workspace/ApplicationWorkspaceHeader.vue`
- `forge-admin-ui/src/views/app-center/application-workspace/ApplicationWorkspaceNav.vue`
- 面板：`ApplicationOverviewPanel` / `Objects` / `Entries` / `Extensions` / `Permissions` / `Publish`
- `forge-admin-ui/src/views/app-center/components/AppCodePanel.vue`
- `forge-admin-ui/src/views/app-center/workspace-redirect.js`（旧链兼容）
**模式/壳**: `PATTERN.designer-shell` 的控制台变体 · 用户壳内（非 empty 满屏设计器）

> 路由 `/app-center/application/:applicationCode`。业务流程/动作增强已收敛到应用设计器；旧 `?section=automation|enhancements` 显示引导卡。

## 1. 信息架构与结构树

```text
.application-workspace-shell (pad 0 8 8; bg --bg-secondary)
└─ .workspace-state (min-h calc(100vh - 38px); relative)
   ├─ [ready] .workspace-surface (边 --border-default; r6; bg primary)
   │  ├─ ApplicationWorkspaceHeader
   │  │   返回 · 刷新 · 页面设计 · 运行 · 源码 · 主操作 · 发布
   │  └─ .workspace-body (grid 204px | 1fr; min-h calc(100vh - 108px))
   │     ├─ aside.workspace-sidebar (bg secondary; 右边框)
   │     │  └─ ApplicationWorkspaceNav（可见 sections）
   │     └─ main.workspace-content (overflow:auto ← 主滚动; pad 12)
   │        ├─ [designerOwned] .designer-redirect-card
   │        └─ KeepAlive max=7 → 当前面板
   ├─ [404] n-result
   ├─ [initialLoading] .workspace-loading 绝对居中 spin
   └─ AppCodePanel
```

滚动：**仅** `.workspace-content`；侧栏导航通常短列表。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| shell pad | `0 8px 8px` | `--bg-secondary/#f7f8fa` |
| surface | 边 `#c9cdd4`；r6 | `--bg-primary` |
| 侧栏宽 | 204px | `--bg-secondary`；边 `--border-light/#e5e6eb` |
| 内容 pad | 12（overview `10 12 12`） | |
| 引导卡 | max-w 760；`mt:48`；pad 28；r8 | 图标盒 48 r10；primary 10% mix |
| 引导标题/说明 | 16 / 13 lh20 | `--text-primary/#1d2129` · tertiary `#86909c` |
| loading 罩 | inset 0；z2；边 r8；底 primary 88% mix | min-h 260 |
| ≤860 | 单列；侧栏底边；nav `auto-fit minmax(150px,1fr)` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 初始加载 | 半透明罩 + spin | `businessApplicationWorkspaceByCode` |
| 刷新中 | Header refreshing | `businessApplicationWorkspace(id)` |
| section | 路由 query；overview 省略 query | Nav `@select` |
| 设计器托管 section | 引导卡+「打开设计器」 | automation / enhancements |
| 隐藏 printing | 导航过滤 | sections filter |
| 发布请求 | `publishRequestToken++` → releases 面板 | Header 发布 / `?publish=1` |
| 运行优先入口 | 无 homePage 时开入口 URL | `runnableEntry` |
| 404 | Result + 回总览 | 无权限/不存在 |

validSections：`overview|objects|entries|automation|enhancements|permissions|releases`。

## 4. 交互步骤

1. 进入拉 workspace；消费 `publish=1` 切到 releases。
2. 左侧切 overview/对象/入口/权限/发布；增强/流程旧链见引导 → Runtime `edit=1`。
3. 「页面设计」→ Runtime 编辑态；可带 `designSection`/`designResource`。
4. 「运行」：有设计首页则开 runtime；否则开启用入口；都无则 warning。
5. 对象面板可 `?create=database` 导入；打开设计器带 `returnTo`。
6. 源码面板；流程 processId → `BusinessProcessDesigner` 路由。
7. KeepAlive 保活最多 7 个面板状态。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| Header/Nav | 应用元数据与 section 列表 |
| Overview/Objects/Entries/Extensions/Permissions/Publish | 各 `@navigate` `@changed` `@action` |
| AppCodePanel | `scope=APPLICATION` |
| `normalizeInAppBuilder` | 解析 homePageId |

API：`businessApplicationWorkspaceByCode` / `Workspace(id)`。

## 6. 空态 / Loading / 错误

- 初始 loading 罩；刷新不卸表面。
- 404 Result；子面板自管 empty。
- 运行/入口缺失 warning，不硬跳空 runtime。

## 7. 响应式与暗色

- ≤860 上下结构；nav 网格化。
- 色变量 + 少量字面灰；暗色跟 `--bg-*`。

## 8. 跨库复刻清单

- [ ] 204 侧栏 + 内容滚动工作台
- [ ] 流程/增强引导到设计器，不维护双入口
- [ ] 运行优先入口、发布 token、KeepAlive
- [ ] 可换 Nav 控件；保留 section query 语义
- [ ] shell 8px 底边距，勿再套大白卡
## 附录 · 设计器托管与运行策略

```text
designerOwnedSectionMeta:
  automation → designSection=automation
  enhancements → designResource=automation-enhancements
```

`openApplicationRuntime`：无 `homePageId` 且有启用入口 → `buildEntryOpenUrl` 新窗；皆无 → warning「先配置访问入口或设计页面」。`?create=database` 进入对象面板 DB 导入模式，打开后 `clearCreateHint` 去掉 query。
## 验收检查点

- [ ] 侧栏 204 + 内容独滚
- [ ] automation/enhancements 出引导卡
- [ ] 发布 token 进入 releases
- [ ] 无首页优先开入口
- [ ] KeepAlive 切回保留面板
- [ ] ≤860 单列 nav 网格
## 相关深稿

- [application-runtime](./application-runtime.md)
- [object-designer](./object-designer.md)
- [business-process](./business-process.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
