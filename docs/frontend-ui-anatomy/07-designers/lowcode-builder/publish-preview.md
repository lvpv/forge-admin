# 发布与预览

**ID**: `DESIGNER.lowcode.publish-preview`
**源码**: `preview/LowcodePreviewPane.vue`；`publish/` PublishPanel、VersionTimeline 等
**模式/壳**: 设计器顶栏动作 + 侧/底版本

## 1. 信息架构与结构树

```text
顶栏：保存草稿 | 预览 | 发布
预览：LowcodePreviewPane（运行时壳，只读数据可 mock）
发布：PublishPanel
├─ 版本说明
├─ 校验结果列表
└─ 确认发布
版本：VersionTimeline（快照点、回滚入口视权限）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 预览窗 | 满设计区或新页签 |
| 时间线 | 节点+时间+操作者 |
| 校验错误 | error 色行 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 | 显隐 |
|-------|------|------|------|
| 版本说明 | Textarea | 可选/必填视策略 | 发布 |
| 确认发布 | Button primary | 校验通过可点 | canManage |
| 回滚 | Button | 确认框 | 权限 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 校验中 | spin | 点发布 |
| 校验失败 | 列表阻断 | rules |
| 发布成功 | toast + 时间线刷新 | API |
| 预览 loading | 骨架 | 拉 schema |

## 5. 交互步骤

1. 保存草稿。
2. 预览运行时渲染。
3. 发布：校验 → 填说明 → 确认；服务端快照为准。
4. 时间线查看历史（回滚策略跟后端）。

## 6. 子组件与数据依赖

应用/页面版本 API；`lowcode-runtime`。

## 7. 空态 / Loading / 错误

无版本：空时间线；网络错误可重试。

## 8. 响应式与暗色

预览可新页签（应用中心偏好）。

## 9. 跨库复刻清单

- [ ] 草稿/发布分离
- [ ] 校验阻断发布
- [ ] 时间线展示服务端快照

## 10. 与扩展代码

`lowcode-extension` CSS/JS 沙箱随版本发布，预览需加载同一快照。
