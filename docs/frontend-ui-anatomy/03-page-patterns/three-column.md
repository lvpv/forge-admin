# 树 + 列表 + 详情（三栏滚动边界）

**ID**: `PATTERN.three-column`

适用于菜单、资源等「导航树决定列表，选中行打开详情」的工作台。核心不是固定三列像素，而是**各自独立滚动、固定区不跟着滚**。

## 结构（规范）

```text
工作台（固定高度，overflow:hidden）
├─ 左侧树：自身滚动
├─ 中间列表：工具栏/上下文固定，列表区 overflow:auto
└─ 右侧详情：标题与操作固定，正文 overflow:auto
```

滚动容器统一：`flex: 1` + `min-height: 0` + `overflow: auto`（推荐 `scrollbar-gutter: stable`）。禁止外层 `overflow:hidden` 却没有内部滚动节点；不要用 JS 一次性算 `max-height` 撑滚动。

## 菜单页现状（Forge 锚点）

`/system/menu` 在主从工作台之上实现「树 + 列表」，详情改为**右侧 Drawer**（避免挤占列表宽度），滚动规则仍对齐上表：

```text
system-menu-page（flex 列，overflow:hidden）
├─ header：标题 + 客户端 segment + 刷新（固定）
└─ MasterDetailWorkspace（persist-key=system-menu-255, aside≈316）
    ├─ MenuDirectoryPanel：顶栏固定，树区 overflow:auto
    └─ menu-resource-pane
        ├─ resource-context（面包屑，固定）
        ├─ MenuResourceToolbar（固定）
        └─ MenuResourceTable（flex:1; min-height:0; overflow:auto）
+ MenuResourceDetail（NDrawer ≈420px）
+ MenuResourceEditor（编辑抽屉）
```

性能：首屏只渲染顶级与当前层级；中间列表默认**直属子项**，筛选时才递归；Loading 局部在树/表。

## 状态

| 区域 | 空 / 加载 |
|------|-----------|
| 树 | 局部 spin；空树提示贴近 aside |
| 列表 | 无子项 vs 筛选无结果文案区分 |
| 详情 | 无选中不抢布局；Drawer 关闭即退出 |

## 交互

1. 客户端 segment 紧凑，不占首屏大说明/假指标。
2. 树节点操作（新增根、本级更多）在树/上下文；批量在列表工具栏。
3. 行点击进详情或进入下级；编辑走独立抽屉表单。
4. 操作下拉每项带左侧语义图标。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/views/system/menu.vue` | 页面编排 |
| `forge-admin-ui/src/views/system/menuPage.css` | 满高与 overflow |
| `forge-admin-ui/src/views/system/components/MenuDirectoryPanel.vue` | 左树滚动 |
| `forge-admin-ui/src/views/system/components/MenuResourceTable.vue` | 列表滚动 |
| `forge-admin-ui/src/views/system/components/MenuResourceDetail.vue` | 详情 Drawer |
| `forge-admin-ui/DESIGN.md` §3.3、§9 `/system/menu` | 规范 |

## 跨库复刻清单

- [ ] 三区各自滚动；工具栏/标题不进滚动容器
- [ ] 每个滚动子区同时具备 `min-height:0` 与 `overflow:auto`
- [ ] 详情可用固定第三列或抽屉，但不得让列表失去独立滚动
- [ ] 列表默认直属子项；筛选才扩范围
- [ ] 亮/暗色与窄屏下不出现「外层裁切、内部滚不动」
