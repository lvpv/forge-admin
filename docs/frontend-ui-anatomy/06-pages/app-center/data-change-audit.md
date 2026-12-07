# 数据变更审计

**ID**: `PAGE.app_center.data_change_audit`
**源码**: forge-admin-ui/src/views/app-center/data-change-audit.vue；DataAuditEventDetail
**模式/壳**: PATTERN.aicrud-workbench · 用户壳

## 1. 信息架构与结构树
审计事件列表 AiCrud + 详情 DataAuditEventDetail；提交组件 data-audit-submit。

## 2. 尺寸与样式 Token
标准 AiCrud。

## 3. 状态表
事件类型 DictTag。

## 4. 交互步骤
筛选→打开详情→必要时提交。

## 5. 子组件与数据依赖
DictTag、ai-form、DataAuditEventDetail。

## 6. 空态 / Loading / 错误
无事件空态。

## 7. 响应式与暗色
详情抽屉/页随 AiCrud。

## 8. 跨库复刻清单
- [ ] 详情只读为主
