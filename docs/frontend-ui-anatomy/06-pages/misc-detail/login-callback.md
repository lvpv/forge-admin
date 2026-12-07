# 社交登录回调

**ID**: `PAGE.login.callback`
**源码**: forge-admin-ui/src/views/login/callback.vue
**模式/壳**: PATTERN.custom · SHELL.empty

## 1. 信息架构与结构树
中间页：处理 OAuth/社交回调 token，成功跳转，失败提示。

## 2. 尺寸与样式 Token
居中说明+spin。

## 3. 状态表
processing / success redirect / error。

## 4. 交互步骤
回调落地→换票→进首页或显示错误。

## 5. 子组件与数据依赖
login/api；query code/state。

## 6. 空态 / Loading / 错误
N/A

## 7. 响应式与暗色
居中即可。

## 8. 跨库复刻清单
- [ ] 错误可回登录页
