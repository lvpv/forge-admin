# AI 供应商

**ID**: `PAGE.ai.provider`  
**源码**: `forge-admin-ui/src/views/ai/provider.vue`（内嵌模型弹层；列渲染 AuthImage）  
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳；页根 `.ai-provider-page { height:100% }` 不加外白卡

## 1. 信息架构与结构树

```text
.ai-provider-page
├─ AiCrudPage
│  api=/ai/provider
│  search / columns / edit-schema grid=2
│  modal-width=800；add「新增供应商」
│  行操作：管理模型 → 打开弹层
└─ n-modal.provider-model-modal  preset=card
   width min(760px, 92vw)；mask-closable=false
   ├─ .model-provider-strip：Logo 40 / 首字头像 + 名 + 类型字典
   └─ n-form.model-form label=top grid 2
      供应商(disabled) / 模型类型 / modelId / modelName / maxTokens / …
```

滚动：列表在 AiCrud；弹层内容自滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| CRUD 弹宽 | 800px；edit 2 列 | — |
| 模型弹宽 | `min(760px, 92vw)` | — |
| 弹头 | pad-bottom 12；底边 `#eef0f3` | — |
| 弹体 | pad-top 16 | — |
| strip | pad 12；mb 16；r8；边 `--border-light` | `--bg-secondary` |
| Logo | 40×40；r8；cover | AuthImage |
| 首字头像 | 40；r8；底 `#111827`；白字 700 | — |
| 名称 | 14 / 650 ellipsis | — |
| meta | 12 secondary；mt 2 | — |
| 表 label | 13/600 primary | — |
| 列 Logo | 表格内 AuthImage（script h()） | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| modelModalVisible | 卡片模态 | 行「模型」类操作 |
| activeModelProvider | strip 数据 | 当前行 |
| beforeSubmit | 规范化提交字段 | AiCrud |
| 设置失败 | `$message.error` | catch |

## 4. 交互步骤

1. AiCrud 列表/增删改供应商（含 logo、类型、密钥等 schema 字段）。
2. 行内打开模型管理 → strip 展示当前供应商 → 表单增改模型。
3. 关闭弹层回列表；字典 `ai_provider_type` / 模型类型 options。

## 5. 子组件与数据依赖

- AiCrudPage apiConfig：page/detail/add/update/delete。
- AuthImage；字典 getLabel。
- 模型表单 rules / modelTypeOptions。

## 6. 空态 / Loading / 错误

CRUD 空表；弹层无独立 empty；错误 Message。

## 7. 响应式与暗色

弹宽随视口；strip token 色。页高度 100% 吃 SystemPageLayout。

## 8. 跨库复刻清单

- [ ] 必须：供应商 CRUD + 行内模型子弹双层
- [ ] 必须：strip 身份条（图/字头）
- [ ] 可换：AiCrud → 等价 schema 表
- [ ] Never：页面外包第二层白卡
