# 设计器核心面板

**ID**: `DESIGNER.lowcode.core-panel`
**源码**: `designer-core/panel/SpecPropertyPanel.vue`、`UnifiedComponentPalette.vue`、`PropertyGroupCollapse.vue`；画布 `DesignerGridRenderer` / `DesignerNodeOverlay`；dnd 包
**模式/壳**: DESIGNER.lowcode · designer-core/

## 1. 信息架构与结构树

```text
左 UnifiedComponentPalette（分组物料）
中 DesignerGridRenderer + NodeOverlay（选中/拖拽镜像/幽灵/落点）
右 SpecPropertyPanel
   └─ PropertyGroupCollapse*（基础/校验/数据/样式/事件…按 spec）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 分组折叠 | 标题条 + 内容 pad |
| 拖拽反馈 | 跟手镜像、原位幽灵、落点高亮、双胞胎阴影（偏好 §4） |
| 可拖 hover | 手柄/背景/边变化，不可猜 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 | 显隐 |
|-------|------|------|------|
| 由字段 spec 驱动 | Input/Select/Switch/… | schema default | scope F/L 过滤 |
| 分组 | Collapse | 展开策略按组 | 有字段时 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 拖中 | overlay 镜像 | dnd |
| 选中 | 节点框+右栏 | click |
| 无选中 | 右栏占位 | — |

## 5. 交互步骤

1. Palette 拖到栅格/自由容器。
2. 选中 → SpecPropertyPanel 按类型渲染。
3. 改属性写回节点 props/schema。

## 6. 子组件与数据依赖

`spec/` 定义；dnd；与 page 层 List/Form 设计器可互换壳。

## 7. 空态 / Loading / 错误

属性无选中占位；物料空组隐藏。

## 8. 响应式与暗色

面板可关；token。

## 9. 跨库复刻清单

- [ ] hover 可拖反馈明显
- [ ] 属性按 spec 注册表生成
- [ ] 拖拽四件套反馈

## 10. 与挂件 PropertyPanel 关系

结构化列表挂件走 `page/*PropertyPanel`；核心 Spec 面板偏表单字段与通用组件规范。

## 11. UnifiedComponentPalette

分组、搜索、禁用项；拖出携带 type + 默认 props。

## 12. Spec 字段渲染约定

- 每个属性来自字段 spec：`label`、`control`、`default`、`visibleWhen`、`scope`（F/L）。
- PropertyGroupCollapse 按 groupKey 折叠；搜索可过滤（若壳提供）。
- 改值写回选中节点 `props`/`attrs`，画布 FormItemRender / GridBlock 同步。

## 13. 拖拽四件套验收

| 反馈 | 要求 |
|------|------|
| 跟手镜像 | 拖中可见半透明副本 |
| 原位幽灵 | 源位置保留占位 |
| 落点提示 | 合法格子高亮 |
| 双胞胎阴影 | 插入缝指示 |

缺一不可算「飞书级」拖拽（preferences §4）。
