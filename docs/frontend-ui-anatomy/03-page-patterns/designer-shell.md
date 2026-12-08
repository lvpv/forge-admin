# 全屏设计器壳

**ID**: `PATTERN.designer-shell`

流程、表单、低代码、打印、业务流程等设计器共用：`route.meta.layout = 'empty'`，去掉业务壳的侧栏/Tab，由页面自管顶栏与画布。

## 共性结构

```text
EmptyLayout（仅 <slot />）
└─ DesignerRoot（100vh/100dvh，overflow:hidden）
   ├─ TopBar：返回 / 标题 / 保存·发布 / 撤销重做 / 预览
   ├─ Body（flex 行或列）
   │  ├─ 左侧物料/节点库（自身滚动）
   │  ├─ 画布（平移缩放，独立滚动或无限画布）
   │  └─ 右侧属性（标题固定，表单区滚动）
   └─ 可选底栏：缩放、适应画布、状态提示
```

## 路由与壳

| 机制 | 说明 |
|------|------|
| `meta.layout: 'empty'` | `layouts/empty/index.vue` 只渲染默认插槽 |
| `skipTab: true` | 不进多页签栏 |
| `preserveOnQuery` | 部分设计器保留查询参数导航 |

典型路由：打印设计、流程设计、应用内页面管理、业务流程设计、应用预览等（见 `router/index.js`）。

## 尺寸与边界

| 项 | 约定 |
|----|------|
| 根高度 | `100%` / `100dvh`，`min-height:0` |
| 顶栏 | 固定高度，紧凑图标+文字，一主按钮（保存/发布） |
| 侧栏宽 | 可拖或固定（约 240–320）；属性栏适配自身宽度，勿只按整屏断点 |
| 画布 | 连线层在节点层下；选中手柄可用更高 z-index |
| Loading | 分区级；打开/保存可短时阻塞 |

## 交互共性

1. 进入设计器即全屏；返回回到列表/概览（应用中心常新开浏览器页签进设计器）。
2. 未保存离开需确认（各设计器自管）。
3. 画布操作：拖入、选中、属性编辑、撤销重做；快捷键 Delete 等按域实现。
4. 空画布给短说明，不堆营销文案。

域差异（节点样式、BPMN、低代码 DDL 等）见 [07-designers](../07-designers/lowcode-builder.md)。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/layouts/empty/index.vue` | 空壳 |
| `forge-admin-ui/src/router/index.js` | `layout: 'empty'` 路由 |
| `forge-admin-ui/src/router/shell-layout.js` | 壳解析优先级 |
| `forge-admin-ui/src/views/flow/design.vue` | 流程设计器页 |
| `forge-admin-ui/src/components/flow-designer/` | 流程画布与面板 |
| `forge-admin-ui/src/components/form-designer/` | 表单设计 |
| `forge-admin-ui/src/components/lowcode-builder/` | 低代码 |
| `forge-admin-ui/src/components/print/` | 打印设计 |
| `forge-admin-ui/src/components/business-process-designer/` | 业务流程 |

## 跨库复刻清单

- [ ] 独立路由壳：无业务侧栏/多 Tab
- [ ] 顶栏 + 左库 + 画布 + 右属性四段，各区独立滚动
- [ ] 根节点锁视口高度，禁止整页双滚动条
- [ ] 一主操作在顶栏；画布内操作贴近选中对象
- [ ] 属性表单按侧栏宽度排版
