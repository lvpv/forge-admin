# 工作台壳

**ID**: `PAGE.workspace`
**源码**: forge-admin-ui/src/views/workspace/index.vue
**模式/壳**: PATTERN.custom · 用户壳

## 1. 信息架构与结构树
```text
workspace-shell-page
├─ head：标题「我的工作台」+ BusinessTopNav active=workspace
└─ layout
   ├─ aside workspace-side：summary/todo/done/started/cc 项（图标+标题+说明）
   └─ main RouterView
```

## 2. 尺寸与样式 Token
侧项 active 主色浅底；图标语义。

## 3. 状态表
路由匹配 active；disabled 项灰。

## 4. 交互步骤
点侧导航切子路由。

## 5. 子组件与数据依赖
BusinessTopNav；子页 todo/done/…

## 6. 空态 / Loading / 错误
N/A

## 7. 响应式与暗色
侧栏可改顶 Tab（若 CSS 有）；主区滚动。

## 8. 跨库复刻清单
- [ ] RECIPE.workspace-shell
- [ ] 与 /flow/todo 等能力对应但不混路由
