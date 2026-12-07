# 业务域面板

**ID**: `DESIGNER.lowcode.domain`
**源码**: DomainWorkspacePane.vue；DomainTreePanel.vue；DomainEditorDrawer.vue；MoveDomainModal.vue
**模式/壳**: DESIGNER.lowcode · domain/

## 1. 信息架构与结构树
域树 + 工作区；编辑抽屉；移动 Modal。

## 2. 尺寸与样式 Token
树独立滚动；与应用中心业务域类似层级。

## 3. 状态表
选中域；抽屉 dirty。

## 4. 交互步骤
选域→编辑/移动。

## 5. 子组件与数据依赖
domain API。

## 6. 空态 / Loading / 错误
无域。

## 7. 响应式与暗色
树可折叠。

## 8. 跨库复刻清单
- [ ] 树滚动与新建入口
