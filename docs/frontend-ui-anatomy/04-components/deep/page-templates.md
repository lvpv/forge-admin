# page-templates：Simple / MasterDetail / Tree / ChildTableEditor

**ID**: `COMP.simple-crud-template` · `COMP.master-detail-crud-template` · `COMP.tree-crud-template` · `COMP.child-table-editor`  
**源码**:
- `forge-admin-ui/src/components/page-templates/SimpleCrudTemplate.vue`
- `forge-admin-ui/src/components/page-templates/MasterDetailCrudTemplate.vue`
- `forge-admin-ui/src/components/page-templates/TreeCrudTemplate.vue`
- `forge-admin-ui/src/components/page-templates/ChildTableEditor.vue`
**模式/壳**: `PATTERN.aicrud-workbench` + 左树 / 主从子表

## 1. 信息架构与结构树

```text
SimpleCrudTemplate
└── AiCrudPage ← crudProps

MasterDetailCrudTemplate
└── AiCrudPage ← merged（loadDetailOnEdit、modalWidth、childrenConfig）

TreeCrudTemplate
├── [hasTree]
│   .tree-crud-layout
│   ├── .tree-crud-left (±collapsed rail)
│   │   ├── header 全部/收起
│   │   ├── 展开/收起全部
│   │   └── n-tree (可 lazy)
│   └── .tree-crud-right → AiCrudPage (注入树过滤参数)
└── [无树|formOnly] AiCrudPage 直出

ChildTableEditor（嵌在 AiCrud 表单底）
└── n-tabs type=line
    └── pane × child
        ├── head 工具：选已有 / 自定义动作 / 增行
        └── scroll table|card
            └── 单元格：AiFormItem | 内联 Naive | UserSelectPicker…
```

滚动：左树区自滚；右 AiCrud 满高；子表 `.child-table-scroll`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Tree 布局 | 左树 + 右 CRUD 横排满高 | `.tree-crud-layout` |
| 左栏 | 可折叠为 rail「树」+ › 展开 | 边框分隔 |
| 树头 | 标题 + 文本钮「全部」+ ‹ 收起 | — |
| 节点工具条 | 「节点层级」展开/收起 | 小按钮 |
| 子表 tabs | **line** | `STYLE.tabs.line` |
| 子表头 | 右簇 small 按钮；主增行 secondary primary | `STYLE.btn.primary-one` |
| 必填列 | 标签旁 `*` | — |
| 单子表 | 隐藏重复面板标题（sr-only） | 避免双标题 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| treePanelCollapsed | 窄 rail | 用户收起 |
| treeLoading | n-spin | 拉树 |
| lazy 子节点 | on-load | `loadMode=lazy` |
| 无 treeConfig | 降级 Simple | hasTree false |
| child readonly | 隐增行；保留可见工具动作 | prop |
| card-mode 子表 | 卡片滚动布局 | child 配置 |
| 行删除/动作 loading | 按钮 loading | row/toolbar action |

## 4. 交互步骤

1. **Simple**：透传 `crudProps`；expose `showAdd/showDetail/refresh`。
2. **MasterDetail**：强制详载；默认 modal `1080px`；挂 `childrenConfig`。
3. **Tree**：选节点 → `buildLeftTreeFilterParams` 注入查询；清选「全部」；提交/删除后刷新树。
4. **ChildTable**：增行/选已有记录/行内编辑/行删；复杂字段走 `AiFormItem` runtime cell。

## 5. 子组件与数据依赖

| 模板 | 关键依赖 |
|------|----------|
| 皆 | `crudProps` Object（api/schema/options…） |
| Tree | `options.treeConfig` 或 `apiConfig.tree`；`request` |
| Child | `childrenConfig`、`parentFormData`、`context`、row/toolbar action 回调 |

Child 控件类型：textarea / number / select / userSelect / date|datetime / switch / … / AiFormItem fallback。

## 6. 空态 / Loading / 错误

- 树 loading spin；无节点由 n-tree 空。
- 子表无行：空表头仍在，靠「增行」填充。
- CRUD 空态交给 AiCrudPage。

## 7. 响应式与暗色

- Tree 左栏固定思路偏桌面；窄屏需业务自适配（模板未强制堆叠）。
- 跟随主题变量；无额外暗色块。

## 8. 跨库复刻清单

- [ ] 必须：Simple = AiCrud 直通；MasterDetail = 子表配置 + 详载
- [ ] 必须：Tree = 左筛树 + 右 CRUD 参数注入 + 可折叠 rail
- [ ] 必须：ChildTable = line tabs + 行内编辑 + 主从数据绑定
- [ ] 可换：左树用 PremiumTree（当前为 n-tree）
- [ ] 可换：子表卡片模式实现
