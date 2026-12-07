# IconSelector（深稿）

**ID**: `COMP.icon-selector`  
**源码**: `components/IconSelector.vue`、`IconRenderer.vue`、上传依赖 `ImageUpload`

## 1. 结构

见 [pickers-upload/index](../pickers-upload/index.md)。触发器 ghost 按钮；Drawer `width=min(720px, 100vw-24px)` `placement=right`。

## 2. 样式细节（实现层）

| 区域 | 表现 |
|------|------|
| 头 | 标题「选择图标」+ 副标题「字体图标、内置图片和上传图片统一维护」 |
| 搜索 | medium Input；prefix search 图标 |
| 已选摘要 | 预览 30px + 显示名 + 清除（error secondary small） |
| Tabs | `type=segment` `size=small` |
| 网格 `.icon-grid` | 等分卡片；项含图标+名称；`.selected` 高亮 |
| 图片项 | Renderer 32px |
| 当前图片面板 | 预览 44px + meta |
| 上传面板 | ImageUpload limit1；fileSize 2MB；png/jpg/jpeg/webp/gif/svg；`business-type=menu-icon` |

## 3. 值协议

| Tab | modelValue |
|-----|------------|
| ionicons | `ionicons5:Name` 或组件约定串 |
| local | Uno class 如 `i-lucide:…` |
| localImages | 内置图片约定值 |
| upload | 上传后的 URL/文件标识 |

`IconRenderer`：`icon` + `size` + `custom-class` 统一渲染三类。

## 4. 交互

1. 打开：按当前值类型默认 Tab；有图可显示「当前图片」  
2. 搜索过滤名称/类名；无匹配「未找到…」  
3. 点击项 → `selectIcon` / `selectLocalImageIcon` 写回  
4. 上传成功写入；清除清空  
5. `trigger=false` 时可命令式 `open()`（菜单表改图标）

## 5. 跨库复刻

单一 v-model 三源协议 + Renderer 分离 + Drawer 分段网格 + 上传校验文案。
