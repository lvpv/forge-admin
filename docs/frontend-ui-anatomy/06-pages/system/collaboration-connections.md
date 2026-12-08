# 协作连接（企业协同控制台）

**ID**: `PAGE.system.collaboration.connections`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/connections.vue`
- `forge-admin-ui/src/views/system/collaboration/components/ConnectionGuidePanel.vue`
- `forge-admin-ui/src/views/system/collaboration/components/ConnectionSetupPanel.vue`
- `forge-admin-ui/src/views/system/collaboration/components/ConnectionTestPanel.vue`
- `forge-admin-ui/src/views/system/collaboration/components/ConnectionStatusBadge.vue`
- 内嵌复用：`sync.vue` / `issues.vue` / `mappings.vue` / `deliveries.vue` / `callback-events.vue` 作 Tab 面板
**模式/壳**: 控制台壳 + `PATTERN.aicrud-workbench`（连接 Tab）+ 详情装配面板；用户壳

## 1. 信息架构与结构树

```text
.collaboration-console-page
├─ .console-shell (v-show !detailVisible)
│   ├─ .console-header：标题「企业协同」+ 副文 +「配置指南」
│   └─ n-tabs.console-tabs
│       ├─ 连接管理 → AiCrud（新建连接；modal 900；无批量删/勾选）
│       ├─ 同步批次 / 问题单 / 映射查询 / 投递记录 / 回调事件
│       │     （各 v-if 权限；lazy）
│       └─ pane-class=console-tab-pane
├─ ConnectionGuidePanel (v-model show)
├─ ConnectionSetupPanel (detailVisible；manageMode；@saved 刷新表)
└─ ConnectionTestPanel (连通性/消息测试双可见)
```

企业平台集合：`WECHAT_ENTERPRISE` / `DINGTALK` / `DINGTALK_ACCOUNT` / `FEISHU`（具备通讯录与消息）；其它平台偏 OAuth。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 连接编辑弹 | 900px；edit-grid-cols 2 | |
| 指南钮 | size small tertiary；图标「?」 | `.console-guide-icon` |
| Tabs | line；权限控制可见 pane | |
| 状态 | `ConnectionStatusBadge` | 列渲染 |
| 平台图 | `AuthImage` 等 | 列/详情 |

页级 console 样式见 `connections.vue` `<style>`（header 间距、shell 高）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表壳 / 详情壳 | console-shell vs SetupPanel | `detailVisible` |
| Tab | activeTab；无权限 pane 不渲染 | 点击 / 路由 |
| 指南 | GuidePanel | 配置指南 |
| 测试 | TestPanel test/message visible | 行操作 |
| CRUD | AiCrud 标准；提交前 `handleBeforeSubmit` | |
| 企业 vs OAuth | 表单字段集不同 | platform |

## 4. 交互步骤

1. 默认「连接管理」列表；可开配置指南。
2. 「新建连接」→ 900 弹或进入 Setup 装配（视列操作）。
3. 行：编辑、测试、同步触发、进详情管理（`manageMode`）。
4. 有权限时切到同步/问题/映射/投递/回调，面板为同目录独立页组件嵌入。
5. Setup 保存 → `crudRef.refresh`；返回列表 `detailVisible=false`。

## 5. 子组件与数据依赖

- AiCrud api `/system/collaboration/connections`；REST add/put/delete。
- `normalizeConnectionDetail`；字典 Tag；权限码 `system:collaboration:*:view`。
- 测试能力 options、企业 API base（如企微 `qyapi.weixin.qq.com`）影响说明文案。

## 6. 空态 / Loading / 错误

- 各嵌入 AiCrud/面板自带空加载；指南/测试独立。
- 同步触发失败 message。

## 7. 响应式与暗色

- 控制台头与 Tabs 窄屏换行；Setup 面板自身适配。
- Token 色；AuthImage 暗色边跟随。

## 8. 跨库复刻清单

- [ ] 页头 + 多 Tab 运维（权限门闸）
- [ ] 连接 AiCrud + Setup/Test/Guide 三面板
- [ ] 企业平台与纯 OAuth 字段分岔
- [ ] 独立深稿页（sync/issues…）与控制台嵌入可共用组件
