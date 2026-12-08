# 引擎中心

**ID**: `PAGE.app_center.engines`
**源码**:
- `forge-admin-ui/src/views/app-center/engines.vue`
- `forge-admin-ui/src/views/app-center/shared-center.css`
- `forge-admin-ui/src/components/business-top-nav/BusinessTopNav.vue`
**模式/壳**: `PATTERN.custom` · 用户壳 + `BusinessTopNav`

## 1. 信息架构与结构树

```text
.center-shell
├─ header
│  ├─ BusinessTopNav active="capability"
│  ├─ h1「引擎中心」24px
│  └─ 说明：流程/报表/权限/消息/触发器挂接业务单元或入口
└─ .capability-grid (auto-fill minmax(240px,1fr), gap 12)
   └─ .capability-card × 5 (min-h 152, pad 16, r8)
      ├─ n-icon 40×40 r8 底 #eef6ff 色 #2563eb 字 22
      ├─ strong 15px
      ├─ p 两行 clamp min-h 40
      ├─ .engine-meta：状态 · N 个接入 · 最近 MM-DD HH:mm
      └─ n-button text primary（无 entry 时 disabled）
```

滚动：整页；卡网格自适应列。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| shell/header | pad 20 / 头 pad 16 r8 | `shared-center` |
| 卡 | min-h 152；pad 16；边 1；r8 | `--bg-primary` |
| 图标盒 | 40×40；r8；`#eef6ff` / `#2563eb` | |
| 标题 | `mt:14`；15px | |
| 描述 | `mt:7 mb:12`；2 行省略 | `--text-secondary` 继承 p |
| meta span（页级覆盖） | pad `0 8`；lh 22；r4；字 12 | `--bg-tertiary`；色 `#374151` |
| shared 默认 span | 底 `#ecfdf5`；字 `#15803d` | 被 `.engine-meta span` 覆盖 |
| ≤520 | shell pad 12 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 接入数 | meta「N 个接入」 | bindings 中 type∈引擎 types 且 status=1 |
| 最近更新 | 有 updateTime 时显示 | 取最新一条本地化 |
| 按钮禁用 | text primary disabled | `resolveEngineEntry` 空 |
| 跳转 | router.push | 固定 entry 或 binding.entryUrl |

五引擎固定：

| 名 | types | entry | action |
|----|-------|-------|--------|
| 流程引擎 | FLOW | `/flow/model` | 流程配置 |
| 报表引擎 | REPORT | `/app-center/stats` | 数据统计 |
| 权限引擎 | PERMISSION | `/system/role` | 权限配置 |
| 消息引擎 | MESSAGE | `/message/template` | 消息模板 |
| 触发器 | TRIGGER | `/app-center/trigger` | 触发器配置 |

## 4. 交互步骤

1. 挂载 `businessBindingList({})`。
2. 扫读五卡状态与接入数。
3. 点动作按钮进入真实配置页（非假面板）。
4. 顶栏 BusinessTopNav 可切到其它业务能力入口。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `BusinessTopNav` | `active=capability` |
| ionicons | GitBranch / BarChart / Key / Mail / Flash |

bindings 字段影响 UI：`bindingType` `status` `updateTime` `canOpen` `entryUrl`。

## 6. 空态 / Loading / 错误

- bindings 空：接入数 0，卡仍展示，按钮仍可用（有硬编码 entry）。
- 无独立 loading 骨架；列表失败时 bindings 保持 []。
- 无 entry 且无 canOpen binding：按钮 disabled。

## 7. 响应式与暗色

- grid auto-fill；窄屏自动少列。
- meta 字面 `#374151` 暗色可能偏硬，复刻时建议改 `--text-secondary`。
- 图标浅蓝底在暗色可改为 `color-mix(primary)`。

## 8. 跨库复刻清单

- [ ] 五引擎信息架构 + 跳真实配置路由
- [ ] 接入数/最近来自 bindingList
- [ ] BusinessTopNav capability 对齐
- [ ] 可换图标与按钮库；不可做成空壳「即将上线」墙
- [ ] 卡密度管理风，非营销大图
## 附录 · binding 统计

```text
bindingCount(types) = bindings.filter(type∈types && status===1).length
latestBindingUpdate = max(updateTime) → zh-CN MM-DD HH:mm
resolveEngineEntry = item.entry || first(canOpen binding).entryUrl
```

报表入口写死 `/app-center/stats`（与 stats-dashboard 路由别名需保持一致）。触发器卡跳 `/app-center/trigger` 历史页，新产品应引导业务流程画布（见 trigger 深稿告警）。
## 验收检查点

- [ ] 五卡齐全且 action 文案正确
- [ ] 接入数只计 status=1
- [ ] 有 entry 的按钮可跳对应路由
- [ ] BusinessTopNav capability 高亮
- [ ] 窄屏 grid 自动少列
- [ ] 非营销大图/渐变英雄区
## 相关深稿

- [trigger](./trigger.md)
- [stats-dashboard](./stats-dashboard.md)
- [index](./index.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
## 非目标

- 不在本页内嵌流程/消息配置器
- 不做「即将上线」占位英雄区
- 不引入多色营销图标体系（一级导航语义双色除外，本页用 ionicons 单色盒）

卡上 meta 使用 `--bg-tertiary` 中性芯片，覆盖 shared-center 默认绿芯片。
