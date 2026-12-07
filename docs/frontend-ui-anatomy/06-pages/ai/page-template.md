# 页面模板

**ID**: `PAGE.ai.page_template`
**源码**: `forge-admin-ui/src/views/ai/page-template.vue`
**模式/壳**: `PATTERN.card-asset-grid` · 用户壳

## 1. 信息架构与结构树

```text
.page-template-page（pad 16 档）
├─ 工具/过滤
├─ 卡片栅格 auto-fill minmax(300px,1fr)
│   .template-card
│   ├─ 封面/标题/描述/prompt 预览
│   ├─ .card-actions
│   └─ 末尾 .add-card 虚线新增
├─ .template-pagination
└─ 编辑 n-modal 720
   表单 + JSON 编辑器（默认配置/Schema 约束）+ prompt 编辑头
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页/卡 pad | 16 / `16 20` | scoped |
| 网格 | `minmax(300px,1fr)` | auto-fill |
| 编辑弹 | `720px` | style |
| JSON 编辑 | `.mono-input` + hint | |
| 排序 | n-input-number 100% | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 卡列表 | grid | 拉数 |
| 新增卡 | add-card | 点击 |
| JSON 非法 | 校验 hint | 保存 |
| 分页 | template-pagination | total>0 |

## 4. 交互步骤

1. 浏览模板卡；点开编辑 720。
2. 改 prompt / defaultConfig JSON / schema 约束。
3. 排序；保存；删除。

## 5. 子组件与数据依赖

页面内表单；影响 UI：`sort`、JSON 字符串、prompt 预览。

## 6. 空态 / Loading / 错误

仅 add-card；JSON 错误提示；列表 spin。

## 7. 响应式与暗色

网格自适应；暗色 mono 编辑器。

## 8. 跨库复刻清单

- [ ] 300min 卡片栅格 + 末尾新增卡
- [ ] 720 含双 JSON + prompt
- [ ] hint 说明 JSON 用途


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[page-template](./page-template.md) ↔ `views/ai/page-template.vue`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

- 校对锚点：`page-template`。

