# 对象设计器

**ID**: `PAGE.app_center.object_designer.objectCode`
**源码**: forge-admin-ui/src/views/app-center/object-designer.[objectCode].vue；BusinessObjectDesignerShell；designer/*
**模式/壳**: PATTERN.designer-shell · 用户壳或嵌入 runtime

## 1. 信息架构与结构树
```text
BusinessObjectDesignerShell
├─ 顶栏：返回 / 对象名 / 保存 / 预览 / 发布 / 刷新
├─ 左或顶 nav-panels：basic | fields | data-model | tree-model | list | form | flow-app …
├─ BusinessTableMappingSummary（字段/模型相关面板时展开）
└─ 面板内容
   ├─ basic：2 列表单（名/标题字段/图标/启停/说明）
   ├─ fields：字段表 + 草稿
   ├─ 列表/表单：Lowcode / Form 设计器
   └─ flow-app：紧凑嵌入流程相关
```

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 基本信息栅格 | cols 2，x-gap 16 |
| 说明 textarea | rows 4 |
| 嵌入 compact | `flow-app` 时 compact-embedded |

## 3. 状态表
| dirty / fieldDraftDirty | 切面板确认 |
| saving / publishing | 顶栏按钮 |
| publish-disabled | 无 objectId 等 |

## 4. 交互步骤
1. 打开对象设计。2. 基本信息→字段→列表/表单。3. 保存。4. 预览/发布。5. 可 open-runtime。

## 5. 子组件与数据依赖
IconSelector；表映射摘要；各 panel；功能市场抽屉。code-app 模式隐藏预览/发布。

## 6. 空态 / Loading / 错误
loading 壳；无 objectId 预览禁用。

## 7. 响应式与暗色
基本信息 responsive=screen；设计子区满高。

## 8. 跨库复刻清单
- [ ] 面板切换脏确认
- [ ] 字段/列表/表单/流程导航齐全
- [ ] 见 DESIGNER.lowcode / form
