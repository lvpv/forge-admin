# 应用预览

**ID**: `PAGE.app_center.application_preview.applicationCode`
**源码**: forge-admin-ui/src/views/app-center/application-preview.[applicationCode].vue；LowcodePreviewPane
**模式/壳**: PATTERN.custom · SHELL.empty

## 1. 信息架构与结构树
顶栏返回/标题 + `LowcodePreviewPane` 满高预览草稿或已发布快照。

## 2. 尺寸与样式 Token
| 壳 | empty 满屏 |
| 预览区 | 100% 高，内部滚动 |

## 3. 状态表
| 加载中 | spin/骨架 |
| 无草稿 | 空态说明 |

## 4. 交互步骤
1. 设计器点预览进入。2. 只读浏览。3. 返回设计。

## 5. 子组件与数据依赖
LowcodePreviewPane；应用 code 路由参数。

## 6. 空态 / Loading / 错误
无 schema 空态；加载失败重试。

## 7. 响应式与暗色
预览随视口；移动端可缩放（若预览器支持）。

## 8. 跨库复刻清单
- [ ] 与 runtime 编辑预览 Tab 语义对齐
- [ ] empty 壳
