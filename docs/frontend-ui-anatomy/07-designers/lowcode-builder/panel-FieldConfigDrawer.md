# FieldConfigDrawer

**ID**: `DESIGNER.lowcode.panel.FieldConfigDrawer`
**源码**: `page/FieldConfigDrawer.vue`；`fieldDrawerConfig.js`
**模式/壳**: DESIGNER.lowcode · 右栏属性

## 1. 信息架构与结构树

```text
FieldConfigDrawer（飞书风）
├─ 摘要行：展示字段 + N 个字段 + 设置
└─ 浮层/抽屉：
   ├─ 已选字段：拖拽手柄 · 类型图标 · 名/编码 · 显隐 · 删
   ├─ 逐字段：渲染方式/对齐/点击动作…
   └─ 可选字段：添加
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 摘要行 | 外层不堆开关 |
| 字段行 | 手柄+图标+操作 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 已选排序 | 拖拽 | emit patch | 抽屉开 |
| 显隐 | Icon button | — | 行 |
| 渲染/对齐/点击 | Select | — | 字段详情 |
| 添加可选字段 | 列表点选 | — | 可选区 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 关抽屉 | 提交 patch-props/patch-block | 宿主 |
| store | 读选中块不直接写 layout | 约定 |

## 5. 交互步骤

1. 点设置开抽屉。
2. 拖拽排序动画（镜像/幽灵/落点，偏好§4）。
3. 关闭后宿主合并。

## 6. 子组件与数据依赖

listDesigner Pinia；preferences §4。

## 7. 空态 / Loading / 错误

无字段：引导从可选添加。

## 8. 响应式与暗色

属性栏小尺寸控件；分组标题次级色；暗色 token。

## 9. 跨库复刻清单

- [ ] 字段表与画布摘要同步
- [ ] 列表项可增删排序
- [ ] 跳转类型区分页面/外链

## 10. store / history

- 列表/页面构建：改属性通常 `emit('patch-props')` / `patch-block` 或写 listDesigner Pinia，由宿主合并进 schema，并入撤销栈。
- 自由布局挂件：改 props 即时反映画布；遵循单一写入点，面板不直接乱改 `layout` 根。
- `canManage=false`：禁用输入与添加项。

## 11. 空态约定

- 未选中组件：`ListPageBlockPropertyPanel` 等显示「选中画布上的组件以编辑属性」。
- 列表项类（指标/入口/排行）：0 条时保留「添加」主按钮。

## 12. 显隐与 canManage

- 宿主 `canManage=false`：所有 Switch/Input/添加删除禁用。
- 按 `selectedBlock.blockType` / 自由布局 widget type 决定本面板是否挂载。
- 跳转类字段：`jumpType===external` 显示外链，否则显示应用内页面 Select。

## 13. 复刻注意

- 列表项（指标/入口/排行）保持「摘要行 + 展开编辑」，避免属性栏一次性堆满。
- 与画布预览双向：改 props 后画布块应同帧或下一 tick 更新。
- 不要在面板内直接改 `layout` 根；统一 patch 事件回传（FieldConfigDrawer 约定同样适用）。

