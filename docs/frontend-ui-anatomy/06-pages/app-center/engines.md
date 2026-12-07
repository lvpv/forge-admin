# 引擎中心

**ID**: `PAGE.app_center.engines`
**源码**: forge-admin-ui/src/views/app-center/engines.vue
**模式/壳**: PATTERN.custom · 用户壳 + BusinessTopNav

## 1. 信息架构与结构树
```text
center-shell
├─ BusinessTopNav active=capability
├─ h1 引擎中心 + 说明
└─ capability-grid
   └─ capability-card × N（流程/报表/权限/消息/触发器）
      图标 · 名 · 描述 · meta（状态/接入数/最近）· 文字链按钮
```

## 2. 尺寸与样式 Token
能力卡网格；文字主色按钮；非营销大卡。

## 3. 状态表
按钮 disabled 当无 resolveEngineEntry；meta 来自 bindingList。

## 4. 交互步骤
1. 看接入统计。2. 点「流程配置」等跳转 `/flow/model`、`/system/role`、消息模板、trigger 等。

## 5. 子组件与数据依赖
BusinessTopNav；`businessBindingList`；engines 常量入口。

## 6. 空态 / Loading / 错误
bindings 空则接入数 0，卡仍展示。

## 7. 响应式与暗色
grid 自动少列。

## 8. 跨库复刻清单
- [ ] 五引擎信息架构
- [ ] 跳转真实配置页而非假面板
