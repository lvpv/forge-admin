# 模型供应商

**ID**: `PAGE.ai.provider`
**源码**: `forge-admin-ui/src/views/ai/provider.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.ai-provider-page
├─ AiCrudPage api=/ai/provider
│  edit 2 列 · modal 800 · 新增供应商
└─ n-modal 模型挂载 min(760px,92vw) mask-closable=false
   ├─ .model-provider-strip（Logo 40×40 圆角 8 或字首）
   └─ n-form.model-form top label · n-grid cols2 xGap16 yGap4
      供应商(禁改) · 类型 · modelId · modelName · maxTokens …
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `800px` | AiCrud |
| 模型弹 | `min(760px, 92vw)` | style |
| Logo | 40×40；圆角 8 | AuthImage img-style |
| 字首盒 | `.model-provider-avatar` | |
| 栅格 | 2 列；xGap 16；yGap 4 | n-grid |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 供应商 CRUD | AiCrud | |
| 挂模型 | 760 弹 | 行「模型」 |
| 保存模型 | form loading | 提交 |
| Logo 缺 | 字首 | 无 logo |

## 4. 交互步骤

1. 维护供应商（类型/密钥/Logo）。
2. 行开「模型」弹挂载 provider-model 字段。
3. 保存；列表刷新。

## 5. 子组件与数据依赖

`AiCrudPage`、`AuthImage`、`DictTag`；模型表单本地。影响 UI：`providerType`、`logo`、模型字段。

## 6. 空态 / Loading / 错误

AiCrud；模型校验失败字段级。

## 7. 响应式与暗色

92vw 弹；暗色 strip。

## 8. 跨库复刻清单

- [ ] 800 供应商 + 760 挂模型
- [ ] strip Logo 40
- [ ] mask-closable=false 保草稿


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[provider](./provider.md) ↔ `views/ai/provider.vue`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

- 校对锚点：`provider`。

