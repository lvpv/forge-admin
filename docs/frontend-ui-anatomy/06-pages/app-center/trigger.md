# 触发器

**ID**: `PAGE.app_center.trigger`
**源码**: forge-admin-ui/src/views/app-center/trigger.vue；TriggerConditionBuilder；TriggerActionConfigPanel
**模式/壳**: PATTERN.custom · 用户壳

## 1. 信息架构与结构树
触发器列表 + 条件构建器 + 动作配置面板。

## 2. 尺寸与样式 Token
DictTag 状态；面板表单密度。

## 3. 状态表
启用/停用；条件校验错误。

## 4. 交互步骤
新建→配条件→配动作→保存启用。

## 5. 子组件与数据依赖
DictTag、TriggerConditionBuilder、TriggerActionConfigPanel。

## 6. 空态 / Loading / 错误
无触发器 + 新建。

## 7. 响应式与暗色
条件/动作可上下堆叠。

## 8. 跨库复刻清单
- [ ] 事件驱动文案业务化，少暴露脚本
