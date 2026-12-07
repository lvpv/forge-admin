# 上传与业务选择器

## COMP.image-upload / COMP.file-upload

**源码**: `components/image-upload/`、`components/file-upload/`

| 能力 | 说明 |
|------|------|
| 数量/大小/类型限制 | props：`limit`、`fileSize`、`fileType` |
| 业务类型 | `businessType` 影响存储路径与鉴权 |
| 预览 | 图片预览；`ImagePreview.vue` |
| 头像场景 | 用户表单：左侧大圆预览 + 右下相机角标 +「上传头像」描边按钮（DESIGN §9） |

## COMP.user-select

- `UserSelectModal` / `UserSelectPicker` / `UserSelectPanel` / 根级 `UserSelectPanel.vue`
- 多选、部门范围过滤；展示名 + `@username` 规则与表格一致

## COMP.region-tree-select

- 省市区树；级数可配；虚拟区划 `*ALL` 语义见 `docs/references/region-query.md`

## DictSelect / DictTag

- 字典下拉与标签展示；Tag 视觉跟全局 theme（浅底描边）

## SqlEditor

- 代码类编辑（数据源/生成器等），等宽字体 Token

## 跨库复刻

选择器都要支持：**搜索、空态、分页/懒加载、权限范围**；上传要有明确大小/类型错误文案。
