# 数据权限

**ID**: `PAGE.system.dataScopeConfig`
**源码**:
- `forge-admin-ui/src/views/system/dataScopeConfig.vue`
- `forge-admin-ui/src/views/system/components/DataScopeRuleEditor.vue`
- `forge-admin-ui/src/views/system/components/DataPermission.vue`
- `forge-admin-ui/src/views/system/components/DataScopeStatusSwitch.vue`
**模式/壳**: Tabs + `PATTERN.aicrud-workbench`；用户壳

## 1. 信息架构与结构树

```text
.data-permission-workbench
└─ NTabs (line)
   ├─ scope「数据范围接入」→ AiCrud 抽屉编辑（960 / 窄屏 100vw）
   │   toolbar：刷新数据权限 · refreshHint · 刷新列表
   │   表单：页面 TreeSelect + 技术配置 Collapse（mapperMethod 必填）
   └─ field「字段权限」（可经 ?tab=field / field-permission 路由进入）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑 | Drawer；960 / 100vw；grid24；xGap16 yGap8；small | form-open-mode=drawer |
| 表 scroll-x | 920 / 窄 334 | isNarrow |
| 搜索 | 3 列 / 窄 1；可见 2 字段；label-width 84 | |
| 技术摘要 | 已绑定 / 待完善·必填 | collapse header-extra |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| Tab | scope/field | 点击或 query |
| refreshing | 按钮 loading | 刷权限缓存 |
| 技术折叠 | expanded | 用户 |

## 4. 交互步骤

1. 新增接入开抽屉；选页面 → 配规则 → 填 mapperMethod。
2. 保存后自动更新权限；必要时手动「刷新数据权限」。
3. 字段权限 Tab 维护字段规则；`field-permission` 会 replace 到此 Tab。

## 5. 子组件与数据依赖

AiCrud `api=/system/dataScopeConfig`；RuleEditor / DataPermission / StatusSwitch。

## 6. 空态 / Loading / 错误

AiCrud 空表；技术必填校验；刷权限失败 message。

## 7. 响应式与暗色

isNarrow 驱动弹宽与列数；色走 token。

## 8. 跨库复刻清单

- [ ] 双 Tab + 抽屉技术配置
- [ ] mapperMethod 与 XML 对齐提示
- [ ] 与 field-permission 重定向兼容
