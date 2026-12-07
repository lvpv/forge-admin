# 应用设置（弃用路由）

**ID**: `PAGE.app_center.application_settings.applicationCode`
**源码**: forge-admin-ui/src/views/app-center/application-settings.[applicationCode].vue
**模式/壳**: PATTERN.custom · SHELL.empty

## 1. 信息架构与结构树
历史独立设置页；现行能力并入 runtime「应用设置」Tab / ApplicationSettingsPanel。

## 2. 尺寸与样式 Token
N/A（弃用；勿新做平行视觉）

## 3. 状态表
| 访问旧链 | 宜重定向 runtime `view=settings` |

## 4. 交互步骤
文档仅备案；新交互走 runtime。

## 5. 子组件与数据依赖
ApplicationSettingsPanel（workspace）。

## 6. 空态 / Loading / 错误
N/A

## 7. 响应式与暗色
N/A

## 8. 跨库复刻清单
- [ ] 复刻时合并到 runtime 设置，不保留双入口视觉
