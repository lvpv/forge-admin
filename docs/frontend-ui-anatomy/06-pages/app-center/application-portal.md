# 应用门户（旧入口）

**ID**: `PAGE.app_center.application_portal`
**源码**: forge-admin-ui/src/views/app-center/application-portal.vue
**模式/壳**: PATTERN.custom · SHELL.app-portal

## 1. 信息架构与结构树
```text
ApplicationPortal 壳
├─ 门户顶栏 / 应用品牌
├─ 入口导航（IconRenderer）
└─ 内容区：应用首页或入口列表
```
路由 `/app-center/application-portal`；新链路多用 runtime 门户 slug。

## 2. 尺寸与样式 Token
| 元素 | 值 | Token |
|------|----|-------|
| 壳 | App Portal Layout | `SHELL.app-portal` |
| 图标 | IconRenderer | 跟随主题 |

## 3. 状态表
| 状态 | 视觉 | 触发 |
|------|------|------|
| 无权限/无应用 | 空态或跳转 | 加载失败 |
| 正常 | 门户导航 | 有入口 |

## 4. 交互步骤
1. 从应用中心「门户」打开（可新页签）。
2. 按入口进入运行页或外部链接。
3. 旧入口保留兼容；新应用优先 runtime。

## 5. 子组件与数据依赖
- `IconRenderer`；应用/入口 API。
- 路由参数可用 portalSlug / applicationCode。

## 6. 空态 / Loading / 错误
无入口时空态说明；加载失败提示重试或返回应用中心。

## 7. 响应式与暗色
门户壳自适应；小屏导航可收为顶栏/抽屉（随 SHELL.app-portal）。

## 8. 跨库复刻清单
- [ ] 区分旧门户 vs runtime 新开页签
- [ ] 图标语义一致，无营销装饰块
- [ ] 换库只换控件，保留入口信息架构
