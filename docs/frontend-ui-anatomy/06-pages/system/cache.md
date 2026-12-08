# 缓存管理

**ID**: `PAGE.system.cache`
**源码**:
- `forge-admin-ui/src/views/system/cache.vue`（薄包装）
- `forge-admin-ui/src/views/system/cache/ManagedCachePolicies.vue`
**模式/壳**: `PATTERN.custom`；用户壳

## 1. 信息架构与结构树

```text
cache.vue → <ManagedCachePolicies />
.managed-cache-page
├─ .workbench-toolbar
│   ├─ filter：应用编码 · 缓存名称（Enter 查）
│   └─ 查询 / 重置
├─ .table-shell（桌面）
│   └─ NDataTable size=small scroll-x=1060；无内置分页条（外部分页见源码）
└─ .mobile-policy-list（窄屏卡列表）
    ├─ NSpin
    ├─ NEmpty「暂无受管缓存」
    └─ .mobile-policy-item ×N
        名 · mode/enabled Tag · 描述 · 应用/scope · TTL 指标 · 覆盖标记 · 编辑/清空/恢复
└─ 编辑策略 Modal（openEdit → 校验 → POST /system/cache/policy/edit）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 表 | small；scroll-x 1060 | |
| 行键 | ``${applicationCode}::${cacheName}`` | |
| 移动项 | 卡片式 meta/details 栅格 | Tag bordered=false |
| 失败次数 | 有失败时 `themeVars.errorColor` | |
| 覆盖标记 | warning「管理覆盖」；否则「代码默认」 | |

（细间距见 `ManagedCachePolicies.vue` scoped。）

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | 表 loading / 移动 Spin | `loadPolicies` |
| 空 | Empty「暂无受管缓存」 | records=[] |
| 过滤 | 输入 applicationCode/cacheName | 查询/重置 |
| 编辑开 | Modal + form | 编辑 |
| saving | 保存 loading | `handleSave` |
| overridden | warning Tag；可「恢复默认」 | 策略是否管理覆盖 |
| 清空/恢复 | `$dialog.warning` | 确认后 POST clear/reset |

## 4. 交互步骤

1. 进入加载策略列表与命中统计。
2. 过滤 → 查询；重置清空条件。
3. 编辑：改 mode/TTL/容量/空值策略等 → 校验 `validateManagedCachePolicy` → 保存。
4. 清空缓存 / 恢复默认：确认框 → 成功刷新。
5. 桌面表与移动列表操作同构。

## 5. 子组件与数据依赖

- 无 AiCrud；自研表 + Modal。
- API：`/system/cache/policy/*`（list/edit/clear/reset）。
- UI 字段：`cacheName`/`cacheMode`/`enabled`/`scope`/`localTtlSeconds`/`redisTtlSeconds`/`localMaxSize`/`cacheNull`/`hitCount`/`missCount`/`putCount`/`failureCount`/`overridden`。

## 6. 空态 / Loading / 错误

Empty + loading；校验 warning message；接口错误吞并于 request 层提示。

## 7. 响应式与暗色

- 桌面表 / `.mobile-policy-list` 互斥显示（CSS media）。
- Tag/表跟随 Naive 暗色；错误色用 themeVars。

## 8. 跨库复刻清单

- [ ] 过滤工具栏 + 桌面表/移动卡双呈现
- [ ] 编辑/清空/恢复默认三操作与覆盖态
- [ ] 薄路由页只转调工作台组件
