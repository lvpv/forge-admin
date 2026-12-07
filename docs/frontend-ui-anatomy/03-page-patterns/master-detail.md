# 主从工作台

**ID**: `PATTERN.master-detail`

当树、角色、组织、分类等**主对象**决定右侧内容时，使用连体工作台：一个外框、可拖分隔线，左对象区 + 右从属工作区。

## 结构

```text
MasterDetailWorkspace（height:100%, min-height:0）
├─ aside 插槽：树 / 对象列表 / 筛选导航
├─ divider（8px，可拖；折叠或窄屏隐藏/禁用）
└─ main / 默认插槽：AiCrudPage、Tabs、详情等
```

```vue
<MasterDetailWorkspace
  persist-key="system-user"
  :collapsed="collapsed"
  :aside-width="260"
  :collapsed-aside-width="72"
>
  <template #aside>
    <OrgTreePanel />
  </template>
  <AiCrudPage ... />
</MasterDetailWorkspace>
```

## Props / 插槽

| Prop | 默认 | 说明 |
|------|------|------|
| `asideWidth` | `260` | 左侧宽度（用户/组织/岗位/菜单等系统左树页统一 260） |
| `collapsedAsideWidth` | `64`（页面常传 `72`） | 收起宽度 |
| `mainWidth` | `minmax(0, 1fr)` | 右侧轨 |
| `collapsed` | `false` | 收起左侧 |
| `attached` | `true` | `false` 时分体两卡（`gap:8px`，无共用外框） |
| `resizable` | `true` | 折叠 / `max-width:960px` 时自动禁用 |
| `minAsideWidth` | `200` | 拖拽下限 |
| `maxAsideWidth` | `0` → `min(480, 容器40%)` | `0` 表示按容器推算 |
| `persistKey` | `''` | 有值时记忆宽度到 `localStorage` |

**存储键**: `forge.master-detail.aside-width.{persistKey}`

**插槽**: `#aside`（含 `collapsed` 作用域）、`#main` 或默认插槽（二者择一）。

## 尺寸与视觉

| 元素 | 值 |
|------|-----|
| 外框 | `1px` 边框、`6px` 圆角、`--bg-primary` |
| 分隔轨宽 | `8px`；握柄约 `14×36`，三点指示 |
| 悬停/拖拽 | 主色高亮分隔线 + 握柄放大（约 160ms） |
| 窄屏 | `≤960px` 上下堆叠：上 `minmax(220px, 36dvh)`，下剩余 |

## OrgTree 用法（系统页范式）

典型页面：`system/user`、`system/post`、`system/org`、`system/role`。

1. `#aside` 放组织树：搜索、展开/折叠、局部 `n-spin`。
2. 选中节点把 `orgId`（或等价过滤）注入右侧 `AiCrudPage` 的 `before-load-list` / 查询参数。
3. 「新增用户」等操作放在**用户工具栏**，不在树上造大标题。
4. 独立 `persist-key`（如 `system-user`、`system-post`、`system-role`）。
5. 树选中：轻主题底 + 细边框；首次展开当前层级，勿无条件全量深开（`DESIGN.md` §7）。

菜单页 aside 更宽：`aside-width="316"`、`min-aside-width="240"`、`persist-key="system-menu-255"`。

## 交互

- 拖分隔线或 ←/→ 微调 8px；松手写 `persistKey`。
- `title` / `aria-label`：「拖动调整左侧宽度」。
- Loading 局部在树或右侧，禁止整张工作台全局遮罩（普通刷新）。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/components/common/MasterDetailWorkspace.vue` | 布局、拖拽、持久化、窄屏 |
| `forge-admin-ui/src/views/system/user.vue` 等 | OrgTree + AiCrud 组合 |
| `forge-admin-ui/DESIGN.md` §3.2、§4.2 | 约束 |

## 跨库复刻清单

- [ ] 单外框连体布局；无关双区才用分体
- [ ] 可拖宽度 + localStorage 按页记忆
- [ ] 窄屏自动改上下堆叠，页面不自写第二套断点
- [ ] aside/main 均 `min-width/min-height:0; overflow:hidden`，滚动下沉到内容
- [ ] 分隔线有握柄 affordance 与键盘微调
