# 编码规则

**ID**: `PAGE.app_center.code_rules`
**源码**: forge-admin-ui/src/views/app-center/code-rules.vue；CodeRuleEditorWorkspace；CodeRuleSegmentEditor
**模式/壳**: PATTERN.aicrud-workbench · 用户壳

## 1. 信息架构与结构树
AiCrud 列表 + 编辑工作台（段编辑器）。勿页面级 padding/白卡。

## 2. 尺寸与样式 Token
AiCrud 默认密度；段编辑器内控件 gap 6–8。

## 3. 状态表
启停 DictTag；编辑 dirty。

## 4. 交互步骤
查询→新增/编辑段→保存。

## 5. 子组件与数据依赖
ai-form、DictTag、CodeRule*。

## 6. 空态 / Loading / 错误
AiCrud 空态。

## 7. 响应式与暗色
工作台堆叠。

## 8. 跨库复刻清单
- [ ] Schema 驱动，不自加外框
