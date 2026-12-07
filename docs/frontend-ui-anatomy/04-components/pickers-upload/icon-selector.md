# 图标选择器

**ID**: `COMP.icon-selector`  
**源码**: `forge-admin-ui/src/components/IconSelector.vue`、`IconRenderer.vue`

## 触发器

- 幽灵按钮：已选则预览图标 + 显示名；未选「选择图标」占位。
- 右侧 Drawer，宽 `min(720px, 100vw-24px)`。

## Tabs（segment）

| Tab | 内容 | 值形态 |
|-----|------|--------|
| 当前图片 | 已选图片类图标摘要 | 现有 model |
| 常用图标 | Ionicons 网格，可搜索 | 字体图标名 |
| 本地图标 | Uno/本地 class 网格 | 如 `i-lucide:…` |
| 图片图标 | 内置图片资源 | 图片协议值 |
| 上传图片 | `ImageUpload` limit=1，≤2MB，png/jpg/jpeg/webp/gif/svg，`business-type=menu-icon` | 上传后 URL/文件 id 协议 |

头区：搜索框；已选摘要 + 清除（危险次按钮）。

## 交互

1. 打开 Drawer → 默认 Tab 视当前值类型。
2. 搜索过滤名称/类名。
3. 点击网格项即选中写回 `v-model`。
4. 上传成功写入图片图标值；可清空。

## IconRenderer

统一渲染字体类 / 图片 URL / 内置图；`size`、`custom-class`。

## 使用场景

菜单图标、应用图标、低代码页面挂件图标、流程/资产卡类型图标等。

## 跨库复刻清单

1. **单一 v-model 协议**兼容三种来源（字体 / 内置图 / 上传）。
2. 选择 UI：搜索 + 分段 Tab + 响应网格 + 上传面板。
3. 渲染器与选择器分离，列表/菜单只依赖 Renderer。
