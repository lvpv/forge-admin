# 首页

**ID**: `PAGE.home`
**源码**: forge-admin-ui/src/views/home/index.vue；home.css；components/HomeWelcomeProfile；HomeCommunityEntry；HomeBuildPath；HomeApprovalCenter；HomeTodoList
**模式/壳**: PATTERN.custom / dashboard · 用户壳

## 1. 信息架构与结构树
```text
home-page
├─ welcome-pane：HomeWelcomeProfile + welcome-metrics（可点跳转）
├─ HomeCommunityEntry（社区/支持，二维码按需展开）
├─ HomeBuildPath（业务搭建路径）
└─ workspace-grid
   ├─ main-column
   │  ├─ HomeApprovalCenter（待办/已办/发起摘要）
   │  ├─ HomeTodoList
   │  └─ app-row：我的应用快捷 | 访问趋势图
   └─ （侧栏若有）支持/资讯
```

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| dashboard-pane | 白底浅边中性卡 |
| welcome-metric | 可点按钮块；数字偏大 |
| app-icon | ~方盒，图标 16px |
| app 标题/说明 | 12px/600 · 11px muted |
| 空应用 | WorkspaceIllustration small |

## 3. 状态表
todoLoading/appLoading spin；趋势刷新。

## 4. 交互步骤
看欢迎指标→处理待办→进应用快捷→社区支持按需。

## 5. 子组件与数据依赖
工作台统计 API；应用投放列表；社区入口偏好：二维码可点放大，文案委婉。

## 6. 空态 / Loading / 错误
应用空态文案引导发布分发；待办空。

## 7. 响应式与暗色
workspace-grid / app-row 减列；暗色 home CSS 变量。

## 8. 跨库复刻清单
- [ ] 社区入口不挤压业务首屏过高
- [ ] 指标可点达真实路由
- [ ] 非营销仪表盘风
