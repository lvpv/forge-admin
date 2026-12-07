# SpEL 模板

**ID**: `PAGE.flow.spelTemplate`
**源码**:
- `forge-admin-ui/src/views/flow/spelTemplate.vue`
- 异步加载：`defineAsyncComponent` → `@/components/ai-form` 的 `AiCrudPage`
- 加载占位：`DesignerAsyncLoader`（`views/app-center/components/designer/DesignerAsyncLoader.vue`）
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳；**根 vnode 即异步 AiCrudPage**（无额外 page class / padding）

## 1. 信息架构与结构树

```text
FlowSpelCrudLoader（async loadingComponent）
  DesignerAsyncLoader
    title: 正在加载模板列表
    description: 首次打开需要准备列表和表单组件资源
defineAsyncComponent
  delay: 120ms · suspensible: false
└─ AiCrudPage
   api-config：
     list/detail/add/update/delete → /api/flow/spelTemplate...
   load-detail-on-edit=true · row-key=id
   ├─ searchSchema
   │   templateName input · category select · status select
   ├─ tableColumns
   │   templateName w150 · templateCode w120
   │   expression min200 ellipsis tooltip
   │   category DictTag w100 · status DictTag w80
   │   sort w80 · createTime w160
   └─ editSchema
       templateName* (+autoCode onChange)
       templateCode* labelTip=根据名称自动生成…
       expression* textarea rows=3
       description input
       category select (+quickCreate flow_spel_category)
       exampleParams textarea rows=2（JSON 示例）
       status switch default 1
       sort number default 100 min0 max999
       remark textarea rows=2
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 异步 delay | 120ms 后显示 Loader | `defineAsyncComponent.delay` |
| Loader | 应用中心同款标题+描述 | `DesignerAsyncLoader` |
| 名称/编码列 | 150 / 120 | |
| 表达式列 | minWidth 200；省略 + tooltip | |
| 分类/状态/排序/时间 | 100 / 80 / 80 / 160 | |
| 表达式编辑 | textarea rows 3 | 占位「输入 SPEL 表达式」 |
| 示例参数 | rows 2 | 占位 `{"deptId":"123"}` |
| 排序 | 默认 100；0–999 | 「数值越小优先级越高」 |
| 状态 | Switch checkedValue=1 | |
| 页面样式 | **无 scoped CSS** | 全靠 AiCrud 默认密度 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 分包未就绪 | DesignerAsyncLoader | 首次进入 / 冷加载 |
| 列表加载 | AiCrud 内置 | page 请求 |
| 启停 | 列 Tag；编辑 Switch | `sys_enable_disable` |
| 分类 | 列 Tag；可 quickCreate | `flow_spel_category` |
| 编码建议 | 随名称生成；可手改 | `createAutoCodeSync(templateCode)` |
| 编辑拉详情 | 打开弹前请求 detail | `load-detail-on-edit` |
| 必填缺失 | 名称/编码/表达式校验红字 | rules |

## 4. 交互步骤

1. 路由激活 → 异步 import ai-form；≥120ms 仍未完成则出 Loader。
2. 字典就绪后筛「模板名称 / 分类 / 状态」查询。
3. 新增：填名称触发编码建议（例 `find_dept_manager`）；必填 SPEL；可选描述、示例 JSON、备注。
4. 分类「新增分类」→ 字典 `flow_spel_category` quickCreate。
5. 编辑：详情回填；改表达式/排序/开关状态后保存。
6. 删除：AiCrud 标准确认。
7. 关闭弹层：取消；页面无脏检查、无顶栏返回。

## 5. 子组件与数据依赖

| 依赖 | 职责 |
|------|------|
| `AiCrudPage`（async） | CRUD 工作台 |
| `DesignerAsyncLoader` | 与设计器一致的加载视觉，降低首屏空白感 |
| `DictTag` | 分类、状态列 |
| `useDict` | `flow_spel_category`、`sys_enable_disable` |
| `createAutoCodeSync` | scene=`templateCode`；名称→编码 |
| `toNumberOptions` | 状态 value 数字化 |

影响 UI 字段：`templateName`、`templateCode`、`expression`、`description`、`category`、`exampleParams`、`status`、`sort`、`remark`、`createTime`。

## 6. 空态 / Loading / 错误

- 组件级 Loading：异步 Loader（非列表 spin）。
- 列表空/loading/分页：AiCrud。
- 校验：三必填；示例参数不在前端强制 JSON parse。
- 错误：AiCrud / 全局 message；无页面 `n-alert`。

## 7. 响应式与暗色

- 无页面 media query；窄屏行为同 AiCrud。
- 暗色：Loader 与表格跟随主题变量；无手写色。
- 长表达式：列表省略，编辑域多行。

## 8. 跨库复刻清单

- [ ] 保留 async AiCrud + DesignerAsyncLoader（delay 120、suspensible false）
- [ ] 编码自动同步与 labelTip；排序默认 100
- [ ] 分类字典 quickCreate；示例参数 JSON 占位提示
- [ ] 页面不加额外壳/padding
- [ ] 可替换：Loader 文案；不可丢：表达式必填与异步分包策略

### 实现备注（复刻锚点）

- 与应用中心共用 `DesignerAsyncLoader`，保证「重型表单包」首屏体验一致。
- 页面故意无 scoped 样式，避免破坏 AiCrud 工作台高度链（`min-height:0` 由壳保证）。
- `exampleParams` 仅作文档化示例，运行时表达式引擎另处解析。

- 异步 `suspensible:false` 避免 Suspense 与路由过渡叠层。

- 字典状态经 `toNumberOptions` 数字化，避免 Switch 与 Tag 类型不一致。
