# 数据权限

**ID**: `PAGE.system.dataScopeConfig`
**源码**:
- `forge-admin-ui/src/views/system/dataScopeConfig.vue`
- `forge-admin-ui/src/views/system/components/DataScopeRuleEditor.vue`
- `forge-admin-ui/src/views/system/components/DataPermission.vue`
- `forge-admin-ui/src/views/system/components/DataScopeStatusSwitch.vue`
**模式/壳**: Tabs 工作台 + `PATTERN.aicrud-workbench`（scope）+ 字段权限 Tab；用户壳

## 1. 信息架构与结构树

```text
.data-permission-workbench
└─ NTabs.data-permission-tabs (line)
   ├─ scope「数据范围接入」(lazy)
   │   └─ AiCrudPage.data-scope-page
   │       ├─ 开抽屉编辑 form-open-mode=drawer；宽 960 / 窄屏 100vw
   │       ├─ toolbar-end：刷新数据权限（Tooltip）
   │       ├─ toolbar-right-start：refreshHint + 刷新列表
   │       ├─ #form-resourceCode → NTreeSelect 选页面
   │       └─ #form-technicalConfig → NCollapse「技术配置」
   │             mapperMethod 必填 textarea + 字段绑定
   └─ field「字段权限」(query tab=field 可定位)
```

`field-permission` 路由会 `replace` 到本页 `?tab=field`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑形态 | Drawer；宽 960 / 100vw | `isNarrow` |
| 编辑栅格 | 24 列；xGap16 yGap8；top label；small | `system-edit-form` |
| 表横向 | scroll-x 920 / 窄 334 | |
| 搜索 | 3 列 / 窄 1；最多可见 2 字段；label-width 84；y-gap 8 | |
| Tab 标签 | 图标 + 文案 | `.data-permission-tab-icon` |
| 技术摘要 | 「已绑定查询方法」/「待完善 · 必填」 | collapse header-extra |
| 批量 | hide-selection / hide-batch-delete | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| Tab scope/field | activeTab | 点击或 query |
| 保存成功 | hint 更新；可手动刷权限缓存 | `handleSaved` / `refreshPermissions` |
| 技术折叠 | expandedTechnical | 用户展开 |
| 页面树选中 | resourceCode | `handlePageChange` |
| refreshing | 按钮 loading/disabled | 刷权限 |

## 4. 交互步骤

1. 默认数据范围列表；「新增接入」开抽屉。
2. 选页面资源 → 配规则 → 技术配置填 `mapperMethod`（与 XML `namespace.方法` 一致）。
3. 保存后自动更新权限；列表仍旧时可「刷新数据权限」再查。
4. 切字段权限 Tab 维护字段级规则。
5. 窄屏抽屉近全宽；搜索单列。

## 5. 子组件与数据依赖

- AiCrud `api=/system/dataScopeConfig`；`load-detail-on-edit`。
- `DataScopeRuleEditor` / `DataPermission` / `DataScopeStatusSwitch`。
- UI 字段：`resourceCode`、`mapperMethod`、范围类型、启停。

## 6. 空态 / Loading / 错误

AiCrud 空表；技术项必填校验；刷权限失败 message。

## 7. 响应式与暗色

`isNarrow` 驱动弹宽/scroll/搜索列；色走 token。

## 8. 跨库复刻清单

- [ ] 双 Tab（范围接入 + 字段）
- [ ] 抽屉编辑 + 技术配置折叠必填 mapper
- [ ] 保存后权限刷新提示
- [ ] 与 `field-permission` 重定向兼容
