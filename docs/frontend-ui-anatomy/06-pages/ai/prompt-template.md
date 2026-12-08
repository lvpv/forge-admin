# 提示词模板

**ID**: `PAGE.ai.prompt_template`
**源码**: `forge-admin-ui/src/views/ai/prompt-template.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.prompt-template-page
├─ AiCrudPage modal-width=920px
└─ 预览 n-modal min(960px, 100vw-32)
   .template-preview
   └─ 多块 pre.prompt-block（内容/示例输入/说明）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `920px` | modal-width |
| 预览弹 | `min(960px, calc(100vw - 32px))` | style |
| prompt-block | pad 12；等宽 | pre |
| 列 | 190/120/…/操作 230 | columns |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 预览 | 960 弹 | 行预览 |
| 编辑 | 920 | 增改 |
| 字典列 | DictTag | 类型/状态 |

## 4. 交互步骤

1. CRUD 提示词；预览只读块。
2. 保存校验内容非空。

## 5. 子组件与数据依赖

`AiCrudPage`、`DictTag`；`promptContent`/`exampleInput`。

## 6. 空态 / Loading / 错误

AiCrud；预览无模板不渲染。

## 7. 响应式与暗色

弹 vw；pre 暗色。

## 8. 跨库复刻清单

- [ ] 920 编辑 + 960 预览分离
- [ ] pre 块展示长文本


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[prompt-template](./prompt-template.md) ↔ `views/ai/prompt-template.vue`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

- 校对锚点：`prompt-template`。

