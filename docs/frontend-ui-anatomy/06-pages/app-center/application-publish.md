# 应用发布

**ID**: `PAGE.app_center.application_publish.applicationCode`
**源码**: forge-admin-ui/src/views/app-center/application-publish.[applicationCode].vue；ApplicationPublishPanel
**模式/壳**: PATTERN.custom · SHELL.empty

## 1. 信息架构与结构树
发布向导/面板：版本摘要、校验、分发（菜单/首页投放）、确认发布。亦可从 runtime `view=publish` 进入同能力。

## 2. 尺寸与样式 Token
空壳顶栏 + 内容区白底；主按钮 primary。

## 3. 状态表
| 校验失败 | 列出阻断项 |
| 发布中 | 按钮 loading |
| 已发布 | 成功摘要 + 版本号 |

## 4. 交互步骤
1. 打开发布。2. 看校验。3. 配置分发。4. 确认发布。5. 回 runtime/中心。

## 5. 子组件与数据依赖
PublishPanel / ApplicationPublishPanel；版本 API。

## 6. 空态 / Loading / 错误
无可发布草稿时禁用并说明。

## 7. 响应式与暗色
表单向导单列。

## 8. 跨库复刻清单
- [ ] 版本以服务端快照为准
- [ ] 分发与首页「我的应用」联动说明
