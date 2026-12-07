# 模型路由

**ID**: `PAGE.ai.model_routing`
**源码**: `forge-admin-ui/src/views/ai/model-routing.vue`
**模式/壳**: `PATTERN.custom` · 用户壳（双 Tab 手工表）

## 1. 信息架构与结构树

```text
.routing-page
└─ n-tabs line animated
   ├─ 路由策略
   │   toolbar（搜 · 查 · 新增）
   │   n-data-table · pagination
   └─ （其它绑定/规则 Tab，以源码 pane 为准）
└─ 弹层
   ├─ 策略表单 modal（编码/能力/状态/候选模型列表）
   │   target-row：模型 select + 优先级 + 状态 + 移除
   │   虚线「添加候选模型」
   └─ 预览路由 modal：agentCode → 结果/跳过候选 Tag
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 搜索 | `.search-input` 工具栏 | |
| 表 | size small | n-data-table |
| 候选行 | `.target-row` 多控件横排 | |
| 预览 | `.preview-result` / `.skipped-item` | |
| 分页 | `.pagination` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| policyLoading | 表 loading | 拉策略 |
| canEditPolicies | 新增/编辑显隐 | 权限 |
| 保存中 | modal saving | savePolicy |
| 预览结果 | provider/model + skipped Tags | preview |

## 4. 交互步骤

1. Tab「路由策略」查询列表。
2. 新增/编辑：填编码、能力多选、候选模型优先级。
3. 预览：输入 agentCode 看命中与跳过原因。
4. 删除/启停跟行操作。

## 5. 子组件与数据依赖

本地 modal 状态；模型 options；能力 options。影响 UI：`targets[]`、`requiredCapabilities`、`status`。

## 6. 空态 / Loading / 错误

空表；保存校验；预览无结果不渲染块。

## 7. 响应式与暗色

工具栏堆叠；暗色表跟 Naive 主题。

## 8. 跨库复刻清单

- [ ] 策略表 + 候选模型动态行
- [ ] 预览跳过候选 Tag
- [ ] 权限闸 `canEditPolicies`


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[model-routing](./model-routing.md) ↔ `views/ai/model-routing.vue`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

- 校对锚点：`model-routing`。

