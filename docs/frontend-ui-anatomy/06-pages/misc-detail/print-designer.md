# 打印设计器页

**ID**: `PAGE.print.designer`
**源码**: forge-admin-ui/src/views/print/designer.vue；PrintDesigner.vue；PrintBindingPanel；PrintTemplateVersions
**模式/壳**: PATTERN.designer-shell · SHELL.empty

## 1. 信息架构与结构树
```text
empty 页
├─ 无 templateId → 错误提示「从列表选择」
└─ PrintDesigner
   + Modal/侧：versions / bindings / preview
路由离开：canLeave 脏检查
```
面板深稿见 `07-designers/print-designer/`。

## 2. 尺寸与样式 Token
主题 vars 注入预览；工具条+左中右。

## 3. 状态表
dirty；publishing；panel=versions|bindings；权限 manage/publish。

## 4. 交互步骤
打开 templateId→设计→版本恢复/绑定→发布→返回（可带 applicationCode）。

## 5. 子组件与数据依赖
printDesignerStore、printTemplateStore、loadPrintFile。

## 6. 空态 / Loading / 错误
缺 id 错误；加载 spin。

## 7. 响应式与暗色
≤900px 默认收左右面板。

## 8. 跨库复刻清单
- [ ] 脏离开
- [ ] 版本文档恢复可撤销确认
