# 字段权限

**ID**: `PAGE.system.field_permission`
**源码**:
- `forge-admin-ui/src/views/system/field-permission/index.vue`
- 实际工作台：`forge-admin-ui/src/views/system/dataScopeConfig.vue`（`tab=field`）
**模式/壳**: 重定向壳 → 数据权限页字段 Tab；用户壳

## 1. 信息架构与结构树

```text
.field-permission-redirect
└─ 文案「正在跳转到数据权限配置…」
onMounted → router.replace({ path:'/system/dataScopeConfig', query:{ tab:'field' } })
```

独立深稿意义：路由书签/菜单仍指向本页，但 UI 合并进数据权限工作台。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 跳转提示 | padding 24；字 13 | `--text-tertiary` |

目标页样式见 `dataScopeConfig.md`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 短暂停留 | 灰字提示 | 进入本路由 |
| 已替换 | 数据权限字段 Tab | replace 完成 |

## 4. 交互步骤

1. 打开菜单「字段权限」。
2. 自动 replace 到数据权限并激活 field Tab。
3. 浏览器后退可能再进本页并再次跳转（replace 无额外历史）。

## 5. 子组件与数据依赖

- 仅 `vue-router`；无业务请求。
- 字段权限 CRUD/规则编辑依赖 `PAGE.system.dataScopeConfig`。

## 6. 空态 / Loading / 错误

无加载态；跳转失败则停留提示文案。

## 7. 响应式与暗色

提示色走 tertiary；目标页负责响应式。

## 8. 跨库复刻清单

- [ ] 保留路由兼容跳转或直接改菜单指到 dataScopeConfig?tab=field
- [ ] 深稿交叉链接数据权限页字段 Tab
