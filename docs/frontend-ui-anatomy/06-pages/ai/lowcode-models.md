# 低代码模型（遗留）

**ID**: `PAGE.ai.lowcode_models`
**源码**:
- `forge-admin-ui/src/views/ai/lowcode-models.vue`
- `DomainEditorDrawer` / `LowcodeModelDesigner` / `LowcodeModelImportModal` / model-schema 相关
**模式/壳**: `PATTERN.master-detail` · 用户壳（遗留工作台）

## 1. 信息架构与结构树

```text
.model-workbench-page  flex
├─ aside.model-nav
│   .nav-block.tree-block
│   ├─ nav-head（刷新/新建域…）
│   └─ spin > .asset-tree 滚动
│      .tree-domain active/disabled
│      .tree-model active
│      .tree-state 空/加载
└─ main.model-main
   ├─ header.page-header（kicker + 动作组）
   ├─ 无域：.empty-panel
   ├─ 域概览：.domain-overview
   │   hero（code · metrics · 按钮）
   │   .model-card-grid
   └─ 编辑模型：设计器 / Drawer / ImportModal
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 左树 | aside 固定宽（源码 scoped） | `.model-nav` |
| 节点 | indent · kind 域/模型徽章 | `.node-kind` |
| hero 指标 | `.hero-metric` | overview |
| 模型卡 | `.model-card-grid` | |
| Drawer/Modal | 设计器宽 | 子组件 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| domainLoading | tree spin | 拉树 |
| 域 disabled | 节点 disabled | status |
| 选域/模型 | active | 点击 |
| isEditingModel | 主区切设计器 | 编辑 |
| 空域 | empty-panel | 未选 |

## 4. 交互步骤

1. 树选域 → 概览卡；新建模型/导入。
2. 进设计器改字段关系；Drawer 编域。
3. 保存；返回概览。
4. 标注遗留，新品走应用中心模型。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| 树 | 域-模型资产 |
| `LowcodeModelDesigner` | 编辑 |
| `DomainEditorDrawer` | 域 |
| `LowcodeModelImportModal` | 导入 |

## 6. 空态 / Loading / 错误

tree-state / empty-panel；保存 toast。

## 7. 响应式与暗色

窄屏树可抽屉化；暗色节点 active。

## 8. 跨库复刻清单

- [ ] 左资产树 + 域 hero + 模型卡
- [ ] 编辑态切主区设计器
- [ ] 遗留声明；链应用中心


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[lowcode-models](./lowcode-models.md) ↔ `views/ai/lowcode-models.vue`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

- 校对锚点：`lowcode-models`。

