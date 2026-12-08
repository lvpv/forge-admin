# CRUD 运行页

**ID**: `PAGE.ai.crud_page`
**源码**: `forge-admin-ui/src/views/ai/crud-page.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳（运行时动态 Schema）

## 1. 信息架构与结构树

```text
.ai-crud-page-wrapper
├─ （可选）.runtime-list-grid 配置摘要
├─ 有 schema：AiCrudPage（动态 api/columns/schema）
├─ loading：.loading-wrapper
└─ error：.error-wrapper + 重试/返回
```

由路由 query（configKey/pageId 等）解析运行配置。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| wrapper | 高度跟壳 | `.ai-crud-page-wrapper` |
| loading/error | 居中提示区 | wrappers |
| AiCrud | 动态 modal/列 | 配置驱动 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | loading-wrapper | 拉配置 |
| error | error-wrapper | 配置缺失/失败 |
| ready | AiCrudPage | schema 就绪 |

## 4. 交互步骤

1. 进页带配置键 → 拉运行 Schema。
2. 成功则标准 CRUD；失败展示错误可返。
3. 增删改查跟生成物 API。

## 5. 子组件与数据依赖

`AiCrudPage`；运行配置服务。影响 UI：动态 `search/edit/columns`。

## 6. 空态 / Loading / 错误

三分态明确；错误勿空白。

## 7. 响应式与暗色

AiCrud 标准；暗色跟壳。

## 8. 跨库复刻清单

- [ ] loading/error/ready 三分态
- [ ] Schema 驱动禁写死列
- [ ] 禁页面白卡 padding


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[crud-page](./crud-page.md) ↔ `views/ai/crud-page.vue`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

- 校对锚点：`crud-page`。

