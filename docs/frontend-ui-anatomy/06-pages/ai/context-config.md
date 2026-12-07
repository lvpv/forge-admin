# 上下文配置

**ID**: `PAGE.ai.context_config`
**源码**: `forge-admin-ui/src/views/ai/context-config.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.ai-context-config-page
└─ AiCrudPage api=/ai/context-config（以源码 api 为准）
   搜索 · 表 · 分页
   编辑弹 modal-width=700px
```

列：Agent编码 150 · 配置名称 150 · 类型 80 · 排序 70 · 状态 70 …

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `700px` | `modal-width` |
| 列宽 | 见上 | columns |
| 类型/状态 | 渲染函数或 DictTag | 80/70 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表加载 | AiCrud | 查询 |
| 编辑 | 700 弹 | 增改 |
| 启用 | 状态列 | 字段 |

## 4. 交互步骤

1. 按 Agent 编码/名称查。
2. 新增/编辑上下文片段（类型/排序/内容）。
3. 删除确认；保存校验。

## 5. 子组件与数据依赖

`AiCrudPage` + `DictTag`；字段 `agentCode`/`configName`/`configType`/`sort`/`status`。

## 6. 空态 / Loading / 错误

AiCrud 内置；toast 错误。

## 7. 响应式与暗色

标准 AiCrud；暗色跟壳。

## 8. 跨库复刻清单

- [ ] 700 编辑弹
- [ ] Agent 编码列优先展示
- [ ] 禁页面 padding 白卡


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[context-config](./context-config.md) ↔ `views/ai/context-config.vue`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

- 校对锚点：`context-config`。

