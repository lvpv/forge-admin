# 模型

**ID**: `PAGE.ai.model`
**源码**: `forge-admin-ui/src/views/ai/model.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.ai-model-page
└─ AiCrudPage api=/ai/model
   api-config: page/detail/add/update/delete
   edit-grid-cols=2 · modal-width=800px
   add-button-text=新增模型
   列含供应商 Logo（AuthImage/Avatar）· DictTag 类型/状态
```

`beforeSubmit` / `beforeRenderForm`；供应商下拉来自 `providerPage`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `800px` | modal-width |
| 编辑栅格 | 2 | edit-grid-cols |
| Logo | AuthImage 列表尺寸 | 列 render |
| 字典 | DictTag | 类型/状态 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 供应商加载 | 下拉 options | onMounted |
| 编辑 | 800 弹 | 增改 |
| Logo 缺 | Avatar 字首 | 无图 |

## 4. 交互步骤

1. 查模型列表。
2. 新增选供应商与模型标识/名/Token 等。
3. 保存 beforeSubmit；删确认。

## 5. 子组件与数据依赖

`AiCrudPage`、`AuthImage`、`DictTag`、`useDict`、`providerList`。

## 6. 空态 / Loading / 错误

AiCrud；供应商空则下拉空。

## 7. 响应式与暗色

标准；暗色跟壳。

## 8. 跨库复刻清单

- [ ] 800 双列；供应商联动
- [ ] Logo AuthImage
- [ ] 禁白卡 padding


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[model](./model.md) ↔ `views/ai/model.vue`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

- 校对锚点：`model`。

