# 打印预览

**ID**: `PAGE.print.preview`
**源码**: forge-admin-ui/src/views/print/preview.vue；PrintTemplatePicker；PrintPreview
**模式/壳**: PATTERN.custom · SHELL.empty

## 1. 信息架构与结构树
选模板（Picker）+ PrintPreview 渲染；路由上下文 printRouteContext。

## 2. 尺寸与样式 Token
预览纸张居中；可注入 `--primary-color`。

## 3. 状态表
无数据样本 vs 业务上下文。

## 4. 交互步骤
选模板→预览/打印 PDF。

## 5. 子组件与数据依赖
runtime PrintPreview；query 业务键。

## 6. 空态 / Loading / 错误
未选模板。

## 7. 响应式与暗色
纸张缩放。

## 8. 跨库复刻清单
- [ ] 与设计器预览一致协议
