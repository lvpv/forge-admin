# 选择器与上传

图标、图片/文件、行政区划等挑选控件。

| ID | 组件 |
|----|------|
| `COMP.icon-selector` | IconSelector |
| `COMP.icon-renderer` | IconRenderer |
| `COMP.image-upload` | ImageUpload |
| `COMP.file-upload` | file-upload |
| `COMP.region-tree-select` | RegionTreeSelect |

---

## IconSelector

**ID**: `COMP.icon-selector`

右侧抽屉统一维护字体图标、内置图片与上传图片。

### 结构

```text
Trigger（可选 ghost 按钮：预览 + 名 / 「选择图标」）
└─ Drawer（宽 min(720px, 100vw-24px)）
   ├─ 搜索框
   ├─ 当前已选摘要 + 清除
   ├─ Tabs（segment）
   │  ├─ currentImage（仅已有图片时）
   │  ├─ ionicons（常用，@vicons/ionicons5）
   │  ├─ local（Uno/本地 class 图标）
   │  ├─ localImages（内置图片图标）
   │  └─ uploadImage（ImageUpload）
   └─ 网格 / 上传面板
```

### 值约定

| 来源 | 写入 modelValue 形态（示例） |
|------|------------------------------|
| ionicons | `ionicons5:IconName` |
| local | Uno/图标 class 字符串 |
| localImages | 图片图标约定值 |
| upload | 上传后的图片 URL / 文件标识（经 ImageUpload） |

### 交互

1. `trigger=false` 时可命令式打开（菜单表内改图标等）。
2. 搜索过滤当前 Tab 列表；无匹配显示「未找到…」。
3. 选中即回写并关闭（或按实现保持抽屉）；清除走危险色次按钮。
4. 上传 Tab：`limit=1`，类型 png/jpg/jpeg/webp/gif/svg，默认 `file-size=2`，`business-type` 如 `menu-icon`。

源码：`forge-admin-ui/src/components/IconSelector.vue`

---

## IconRenderer

**ID**: `COMP.icon-renderer`

按字符串协议渲染：ionicons 组件、class 图标、图片 URL 等。供选择器预览、菜单、表格图标列复用。

源码：`forge-admin-ui/src/components/IconRenderer.vue`

---

## ImageUpload

**ID**: `COMP.image-upload`

图片上传（可预览），被 IconSelector 上传 Tab 与表单 `imageUpload` 字段复用。

关注点：数量上限、大小、类型白名单、业务 `business-type`、v-model 文件 ID/URL。

源码：`forge-admin-ui/src/components/image-upload/index.vue`

---

## file-upload

**ID**: `COMP.file-upload`

通用附件上传；表单类型 `fileUpload` / 兼容 `upload`。约束：数量、扩展名、大小、存储位置（见物料清单）。

源码：`forge-admin-ui/src/components/file-upload/index.vue`

---

## RegionTreeSelect

**ID**: `COMP.region-tree-select`

省市区树选；表单类型 `regionTreeSelect`。级数、可搜索；虚拟区划 code 以 `ALL` 结尾表示本级+下级（见 `docs/references/region-query.md`）。

源码：`forge-admin-ui/src/components/RegionTreeSelect.vue`

---

## 跨库复刻清单

- [ ] 图标选择：字体 / 本地 class / 内置图 / 上传 四源合一，同一字符串协议渲染
- [ ] 抽屉 + segment Tab + 搜索 + 网格选中态
- [ ] 上传控件统一大小/类型校验与业务类型字段
- [ ] 行政区划树与后端 code 规则（含 `ALL` 后缀）一致
- [ ] 触发器与只读预览共用同一 Renderer
