# ConditionConfig

**ID**: `DESIGNER.flow.panel.ConditionConfig`
**源码**: forge-admin-ui/src/components/flow-designer/panel/ConditionConfig.vue
**模式/壳**: DESIGNER.flow · 节点配置 · `condition/parallel/inclusive`

## 1. 信息架构与结构树
分支列表与条件；parallel/inclusive 仅列表；业务选择优先于裸 SpEL。

## 2. 尺寸与样式 Token
字段限宽左对齐；左导航（若有）紧凑单行；控件间距 6–8px；抽屉宽 400。

## 3. 状态表
readonly 禁用；校验错误红字；draft vs 已保存。

## 4. 交互步骤
打开节点→改配置→保存关闭；取消丢弃 draft。

## 5. 子组件与数据依赖
挂到 NodeConfigDrawer；类型 `condition/parallel/inclusive`；可能依赖 formFieldCatalog / formAssetOptions / outgoingEdges。

## 6. 空态 / Loading / 错误
无节点时不渲染。

## 7. 响应式与暗色
宽 `min(400, max(320, vw-16))`。

## 8. 跨库复刻清单
- [ ] 业务文案优先，表达式放高级
- [ ] 保存才提交 patch
