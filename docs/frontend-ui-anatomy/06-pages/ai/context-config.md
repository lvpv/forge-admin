# 上下文配置

**ID**: `PAGE.ai.context_config`  
**源码**: `forge-admin-ui/src/views/ai/context-config.vue`  
**模式/壳**: `PATTERN.aicrud-workbench · 用户壳`；页根 height:100%，勿自加白卡 padding

## 1. 信息架构与结构树

```text
.ai-*-page (height:100%)
└─ AiCrudPage
   api=见源码
   search-schema / columns / edit-schema
   edit-grid-cols=1；modal-width=700px
   标准 AiCrud
```

滚动：表体在 AiCrud 内。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | height 100% | 吃 SystemPageLayout |
| 编辑弹 | 700px；grid 1 列 | AiCrud props |
| 表单项 | 跟随 AiForm 密度 | DESIGN / ai-form 深稿 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表 loading/空 | AiCrud 内置 | 查询 |
| 编辑/详情弹 | modal | 行操作 |
| 字典列 | DictTag / AuthImage | 列 render |

## 4. 交互步骤

1. 进入拉分页；搜索 schema 过滤。
2. 新增/编辑：弹层校验提交。
3. 删除确认；详情只读。

## 5. 子组件与数据依赖

AiCrudPage + 字典；接口字段以 schema 为准（影响 UI 的枚举/图片列）。

## 6. 空态 / Loading / 错误

AiCrud 空表 / spin / Message。

## 7. 响应式与暗色

弹宽随 AiCrud；暗色 token。

## 8. 跨库复刻清单

- [ ] 必须：schema 驱动 CRUD，页面不堆布局卡
- [ ] 必须：modal-width=700px 与 grid=1
- [ ] 可换：表格/表单控件库
