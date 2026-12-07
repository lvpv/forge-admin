# 发布与预览

**ID**: `DESIGNER.lowcode.publish-preview`
**源码**: PublishPanel.vue；VersionTimeline.vue；LowcodePreviewPane.vue
**模式/壳**: DESIGNER.lowcode

## 1. 信息架构与结构树
PublishPanel 校验/分发；VersionTimeline 快照；PreviewPane 只读运行。

## 2. 尺寸与样式 Token
时间线条；主按钮发布。

## 3. 状态表
publishing；版本选中。

## 4. 交互步骤
预览→发布→看版本。

## 5. 子组件与数据依赖
应用发布 API。

## 6. 空态 / Loading / 错误
无版本。

## 7. 响应式与暗色
面板全宽。

## 8. 跨库复刻清单
- [ ] 版本以服务端为准
