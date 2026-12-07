# 看板生成记录

**ID**: `PAGE.ai.dashboard_generate_record`
**源码**: `forge-admin-ui/src/views/ai/dashboard-generate-record.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.dashboard-record-page
├─ AiCrudPage（生成记录列表）
└─ 详情 n-modal min(1080px, 100vw-32)
   .record-detail
   └─ n-tabs.detail-tabs
      prompt / validationSummaryJson / responseJson / requestJson / error
      各 tab：pre.code-block 或 .error-block
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 详情弹 | `min(1080px, calc(100vw - 32px))` | style |
| code pad | 12 | `.code-block` |
| 列宽 | 190/180/140/160… 时间 170 操作 90 | columns |
| 页宽 | 100% | page |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 详情开 | 1080 弹 tabs | 行查看 |
| 有错误 | error tab / error-block | errorMessage |
| JSON | formatJson 美化 | tab |

## 4. 交互步骤

1. 列表筛选生成记录。
2. 打开详情切 Tab 看 prompt/校验/响应/请求/错误。
3. 只读；关闭弹。

## 5. 子组件与数据依赖

`AiCrudPage`、`DictTag`；字段 prompt、*Json、errorMessage。

## 6. 空态 / Loading / 错误

列表空；详情无 record 不渲染；JSON 解析失败显示原文。

## 7. 响应式与暗色

弹跟 vw；code 暗色底。

## 8. 跨库复刻清单

- [ ] 1080 多 Tab 只读详情
- [ ] error-block 独立样式
- [ ] JSON 格式化


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[dashboard-generate-record](./dashboard-generate-record.md) ↔ `views/ai/dashboard-generate-record.vue`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

- 校对锚点：`dashboard-generate-record`。

