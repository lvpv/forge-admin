# 应用工作台（重定向）

**ID**: `PAGE.app_center.application.applicationCode`
**源码**: forge-admin-ui/src/views/app-center/application.[applicationCode].vue
**模式/壳**: PATTERN.designer-shell · SHELL.empty

## 1. 信息架构与结构树
旧「应用工作台」入口；通常重定向/托管到 BusinessProcessDesigner 或 runtime。

## 2. 尺寸与样式 Token
设计器壳：顶栏+画布+属性（见 DESIGNER.business-process）。

## 3. 状态表
随目标页。

## 4. 交互步骤
书签旧 URL 应落到现行 runtime/过程设计。

## 5. 子组件与数据依赖
BusinessProcessDesigner。

## 6. 空态 / Loading / 错误
N/A

## 7. 响应式与暗色
N/A

## 8. 跨库复刻清单
- [ ] 标明重定向，避免双实现
