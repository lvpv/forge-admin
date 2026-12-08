# 插件中心

**ID**: `PAGE.system.plugin`
**源码**:
- `forge-admin-ui/src/views/system/plugin.vue`
- `forge-admin-ui/src/views/system/plugin/components/PluginCenterToolbar.vue`
- `forge-admin-ui/src/views/system/plugin/components/PluginRuntimeGallery.vue`
- `forge-admin-ui/src/views/system/plugin/components/PluginDiscovery.vue`
- `forge-admin-ui/src/views/system/plugin/components/PluginListNavigation.vue`
- `forge-admin-ui/src/views/system/plugin/components/PluginDetail.vue`
- 以及 `Plugin*Outlet` / License / Delivery / Card 等子组件
- `forge-admin-ui/src/stores/plugin/centerStore.js`
- `forge-admin-ui/src/assets/illustrations/plugins/plugin-modules.png`
**模式/壳**: 首页 Tabs 画廊 + 详情 `PATTERN.master-detail`（aside≈280）；用户壳

## 1. 信息架构与结构树

```text
.plugin-center-page (column, height 100%, overflow hidden, --bg-primary)
├─ header：插画 120×80 或「返回」| 标题/副文案 | 插件市场外链 + 刷新
├─ 无权限 → NAlert
└─ 有权限
    ├─ Home (v-show !detailVisible) 保留 DOM/滚动
    │   ├─ Tabs：我的插件 | 发现插件
    │   ├─ installed：Toolbar + scroll 区 Gallery/Error + footer 分页
    │   └─ discover：PluginDiscovery scroll
    └─ Detail：MasterDetailWorkspace aside=280
        ├─ #aside PluginListNavigation（examples 模式隐藏）
        └─ PluginDetail（settings/guide/examples 等 outlet）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 头 | padding `12px 16px`；gap 8 | |
| 标题 | 17/500；ellipsis | |
| 副文/caption | 12 / 11 tertiary | |
| 插画 | 120×80；≤540 → 72×56 | object-fit contain |
| Tabs/Toolbar/Scroll | 水平 padding 16（窄 12） | |
| Scroll | flex 1；overflow auto；scrollbar-gutter stable | |
| Footer | padding `10px 16px`；顶边；字 12 tertiary | 分页 15/30/48 |
| 详情 aside | 280 | |
| examples 工作台 | 单列；藏 aside+divider | modifier class |
| 窄屏主区 | min-height 540（一般详情） | ≤960 |
| settings/guide/examples 窄屏 | 藏 aside；主区 min-height 0 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无 list 权限 | info Alert | `!canList` |
| homeTab | installed / discover | Tabs |
| 列表 loading/error | Gallery loading / error Alert+重载 | `load` |
| 关键字/来源过滤 | Gallery `filtered` | toolbar query |
| 打开详情 | 藏 Home（keep DOM）；显示工作台 | `open` |
| 返回 | `store.back`；恢复 Home 滚动 | 头按钮 |
| detailTab | settings/installation/examples… | 详情内 |
| focusedExamples | 标题用插件名；无侧栏 | examples |
| 刷新 | 重 load；详情中则 reopen | |

## 4. 交互步骤

1. `activate` onMounted/onActivated；deactivate 离页。
2. 「我的插件」浏览卡片 → 打开详情；或「发现插件」浏览市场说明。
3. 外链「前往插件市场」（配置 `pluginMarketUrl`）。
4. 详情左侧切换插件；右侧看概述/安装指引/许可/设置/示例。
5. 返回列表不强制重查（Home v-show）。
6. 分页改页/页大小。

## 5. 子组件与数据依赖

- Store：`records`/`total`/`query`/`detail`/`detailTab`/`canList`/`canDetail`/`error`。
- Gallery：`@open`；Discovery 自管。
- Detail 内多 Outlet：Guide / Settings / Examples / Delivery / License 等。
- UI 字段：插件 id/name/origin/运行状态等（以卡片与详情为准）。

## 6. 空态 / Loading / 错误

- Gallery 负责空与 loading；页脚在 error 时显示「清单加载失败」。
- 权限 Alert；error Alert 可重载。

## 7. 响应式与暗色

- ≤960 / ≤540 规则见上；分页可折行。
- 背景/字色全 token；暗色跟随。

## 8. 跨库复刻清单

- [ ] 首页双 Tab + 详情双栏（examples 单栏）
- [ ] Home 保活；aside≈280
- [ ] 市场外链与权限门闸
- [ ] 可换卡片栅格；保留发现/安装/许可信息架构
