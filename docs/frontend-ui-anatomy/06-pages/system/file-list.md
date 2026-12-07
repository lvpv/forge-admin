# 文件管理

**ID**: `PAGE.system.file_list`
**源码**:
- `forge-admin-ui/src/views/system/file-list.vue`
- `forge-admin-ui/src/views/system/file-list/components/FileSidebar.vue`
- `forge-admin-ui/src/views/system/file-list/components/FileGrid.vue`
- `forge-admin-ui/src/views/system/file-list/components/FileActions.vue`
- `forge-admin-ui/src/views/system/file-list/components/FileDialogs.vue`
- `forge-admin-ui/src/views/system/file-list/components/FileThumbnail.vue`
- `forge-admin-ui/src/views/system/file-list/utils.js`
- `forge-admin-ui/src/stores/system/fileListStore.js`
**模式/壳**: `PATTERN.master-detail` + 资源浏览器；菜谱 `RECIPE.file-browser`；用户壳

## 1. 信息架构与结构树

```text
MasterDetailWorkspace.file-workspace (aside≈212)
├─ #aside FileSidebar
│   ├─ h2「文件管理」
│   └─ sidebar-scroll
│       ├─ 预设：全部 / 图片 / 文档（计数）
│       ├─ 「自定义分组」+ 设置
│       └─ 分组列表或「新建分组」
└─ main（非 Schema CRUD）
    ├─ header：当前分组标题 + 存储位置 Select? + 上传
    ├─ toolbar：搜索 · 筛选 Popover · 清除 · 列表/网格切换 · 刷新
    ├─ content（滚动）：
    │   ├─ loadError → Empty+重载
    │   ├─ list → AiTable（无分页工具栏）
    │   └─ grid → NSpin + FileGrid / Empty
    └─ footer：结果计数 + Pagination
FileDialogs（预览/分组管理等）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | 212 | `:aside-width="212"` |
| 侧栏标题 | padding `22px 20px 18px`；字 15/600 | |
| 分类按钮 | padding 10；圆角 4；字 13；gap 10 | active：主色边/字 |
| 主头 | padding `20px 20px 16px`；h1 16/600 | |
| 上传位置 Select | width 155（窄屏 128） | |
| 搜索框 | width 250 | |
| 视图切换 | 轨 padding 2 圆角 4 `--bg-tertiary`；钮 30×24 圆角 3 | active：`--bg-primary` + link 色 |
| 表主题 | td/th 用 `--bg-primary` / `--bg-secondary` | `tableThemeOverrides` |
| 文件名 | 13/500；次要信息 12 tabular | |
| 空态区 | min-height 240；padding 32 16 | |
| footer | padding `14px 20px`；顶边；计数 12 tertiary | |
| 筛选板 | `min(260px,76vw)` | |
| 链接色 | `--primary-color`；暗色 mix 65% white | `--file-link-color` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 分组选中 | category.active / aria-current | `selectGroup` |
| 上传中 | 主按钮 loading「上传中…」 | NUpload |
| 筛选激活 | 筛选钮 primary secondary；角标计数 | extraFilterCount |
| 视图 list/grid | switch button.active | `viewMode` |
| 加载 | table loading / grid spin；footer disabled | `loading` |
| 加载失败 | Empty「文件加载失败」+ 重载 | `loadError` |
| 空（无筛选/有筛选） | 不同 title/description | files.length===0 |
| 窄屏分页 | simple；page-slot 3；藏 size picker | `max-width:600px` |

## 4. 交互步骤

1. `initialize` 拉统计/分组/列表；离页 `dispose`。
2. 侧栏切预设或自定义分组 → 改标题与列表。
3. 可选存储配置 → 上传（多文件）；失败 message。
4. 搜索提交 / 清除文件名；Popover 设存储类型+业务类型 → 应用/重置。
5. 切列表/网格；刷新。
6. 列表：缩略图、可预览名点击 `preview`、行 `FileActions`。
7. 底部分页改页/页大小（20/50/100）。
8. 设置/新建分组 → FileDialogs。

## 5. 子组件与数据依赖

- Store：`files`/`total`/`viewMode`/`filters`/`upload*`/`statistics`/`groups`。
- 列：名称(min260)、大小100、存储类型120、上传时间166、操作154 fixed right。
- 字典 `sys_file_storage_type` → DictTag / 筛选 options。
- `canPreviewFile` / `isImageFile` / 格式化工具。

## 6. 空态 / Loading / 错误

见状态表；网格空与表 emptyTitle/Description 一致；错误可重试。

## 7. 响应式与暗色

- `@media (max-width:600px)`：头/工具/表 padding 缩；搜索满宽；分页 simple。
- MasterDetail 960 堆叠仍适用。
- 暗色链接色 mix；其余 token。

## 8. 跨库复刻清单

- [ ] 侧栏分类+自定义分组计数
- [ ] 顶上传 + 搜筛 + 列表/网格双视图 + 底分页
- [ ] aside≈212；非 AiCrud Schema 页
- [ ] 可换 Upload/Table；保留预览与操作列语义
