# 节点库 NodeShelf

**ID**: `DESIGNER.flow.shelf`
**源码**: `components/flow-designer/shelf/NodeShelf.vue`；菜单 `constants/node-menu.js`；拖拽类型 `FLOW_NODE_DRAG_TYPE`
**模式/壳**: DESIGNER.flow · 左栏

## 1. 信息架构与结构树

```text
aside.node-shelf
├─ 标题「节点库」
├─ hint：可拖到画布；也可底部「＋」；连线工具/锚点连接
├─ 分组「基础节点」← NODE_MENU_GROUPS 非「高级」
├─ 分组「高级节点」← label=高级
└─ （可选）连接线工具入口 connectTool
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 项按钮 | 行高紧凑；左图标着色 + 文案 |
| 图标色 | `getNodePresentation(type).color` |
| 暂不支持 | small 灰字；item disabled |
| 分组标签 | 次级字重；上间距分区 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐 |
|-------|------|-------------|------|
| 基础节点项 | button[draggable] | 对应 type | 始终 |
| 高级节点项 | button | unsupportedReason→禁用 | 有高级组 |
| 连线工具 | button | 切换 canvas tool | 实现时 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| readonly | 全部 disabled；不可 drag | prop |
| dragging | 浏览器 drag ghost | dragstart setData |
| unsupported | 「暂不支持」+ title | item.unsupportedReason |

## 5. 交互步骤

1. 按住项拖到画布 → `dataTransfer` 写入 `FLOW_NODE_DRAG_TYPE`。
2. 画布 drop 创建游离节点并进入选中。
3. 或与 AddNodePopover 同源菜单在节点旁添加（自动连线）。
4. 点连线工具 → emit `connectTool`。

## 6. 子组件与数据依赖

- `NODE_MENU_GROUPS` / `FLOW_NODE_DRAG_TYPE`。
- Emits：`dragStart(type)`、`connectTool`。
- 与弹出添加菜单必须同组，避免两套节点清单漂移。

## 7. 空态 / Loading / 错误

- 菜单静态；无 loading。
- 高级空数组：隐藏高级分组。

## 8. 响应式与暗色

- 左栏固定宽，项文案 ellipsis。
- 暗色：shelf 底 `--bg-secondary`，项 hover 轻高亮。

## 9. 跨库复刻清单

- [ ] 拖拽 MIME/类型常量单一来源
- [ ] 与 AddNodePopover 共用分组
- [ ] unsupported 可见不可用

## 10. 与画布添加的关系

Shelf 负责「游离放置」；选中旁「＋」负责「插入并连线」。两者节点集合必须一致，仅交互不同。

## 11. 只读查看

查看器可隐藏整个 shelf，或 `readonly` 禁用拖拽，避免误造节点。
