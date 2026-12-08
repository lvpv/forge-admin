# IconSelector + IconRenderer

**ID**: `COMP.icon-selector` · `COMP.icon-renderer`  
**源码**:
- `forge-admin-ui/src/components/IconSelector.vue`
- `forge-admin-ui/src/components/IconRenderer.vue`
- `forge-admin-ui/src/utils/local-image-icons`（本地图片清单）
**模式/壳**: 表单字段 / 菜单图标配置；抽屉选择器

## 1. 信息架构与结构树

```text
IconSelector
├── n-button.trigger? (IconRenderer + 名 | 空态「选择图标」)
└── n-drawer (width min(720px, 100vw-24))
    └── header: 标题+副标题
    └── .icon-selector-popover
        ├── sticky header
        │   ├── 搜索
        │   ├── 已选摘要 + 清除?
        │   └── n-tabs type=segment
        │       currentImage? | ionicons | local | localImages | uploadImage
        └── scroll content
            ├── currentImage 大预览
            ├── icon-grid (auto-fill minmax 86)
            └── uploadImage → ImageUpload

IconRenderer
└── forge | ionicons(Icon) | local <i> | AuthImage | <img localImage> | placeholder
```

滚动：`.icon-selector-content` `max-height: calc(100vh - 190px)`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Drawer | 右开；`min(720px, 100vw-24)` | — |
| Tabs | **segment** small | `STYLE.tabs.segment` |
| Header sticky | pad `12 14`；gap 10；底边 | `--bg-primary` |
| Content 区 | `--bg-secondary`；pad `12 14 16` | — |
| Grid | `repeat(auto-fill, minmax(86px,1fr))` gap 10；≤768 → 76px | — |
| icon-item | h `86`（窄屏 80）；圆角 6；边框 | 白底 |
| item hover | 主色 5% 底；上移 1px；轻阴影 | `0.16s` |
| item selected | 主色字；8% 底；inset 1px 环 | — |
| 图标预览格 | ionicons 盒 `28`；localImage size 32；当前图 44 | — |
| 已选摘要 | min-h 46；预览盒 `34` 圆角 6 | — |
| 上传面板 | dashed 边；圆角 6 | — |
| 空匹配 | dashed 区；pad 32 | — |
| Renderer 默认 size | `18`（`size` \|\| `fontSize`） | — |

### 尺寸约定（IconRenderer）

| 场景 | size |
|------|------|
| 触发行内预览 | CSS `.icon-preview` 20 |
| 已选摘要 | 30 |
| 当前图片面板 | 44 |
| 图片网格 | 32 |
| 表单内缀 | 常 16 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无值 | 空态图标+「选择图标」 | modelValue 空 |
| 有值 | 预览+显示名 | — |
| disabled | 按钮禁用；open 短路 | prop |
| tab=currentImage | 仅当值为上传/URL 图片 | getInitialTab |
| selected 格 | inset 主色环 | isIconSelected |
| 搜索无结果 | 「未找到匹配…」 | filter length 0 |

## 4. 交互步骤

1. 点触发 / `expose.open()` → 按当前值选初始 Tab → 滚动到已选格。
2. 搜索过滤当前 Tab 列表（local 只搜 `:` 后文件名）。
3. 点格子：写入前缀值并关抽屉。
   - ionicons → `ionicons5:Name`
   - local → `local:name`
   - localImages → `local-image:…`
   - upload → fileId/URL；`ImageUpload` success 后关闭
4. 清除：二次 secondary 危险钮 → `''` 并关抽屉。
5. 切 Tab 后再次 scrollIntoView 已选项。

## 5. 子组件与数据依赖

| Props | 说明 |
|-------|------|
| modelValue | 图标字符串协议 |
| disabled / trigger | 无 trigger 时可仅 expose.open |

IconRenderer 协议：`forge:` / `forge-color:` / `ionicons5:` / `local:` / `i-` / `local-image:` / URL|fileId|扩展名。

依赖：`@vicons/ionicons5`、`isme:icons`、`ImageUpload`、`ForgeSymbol`、`AuthImage`。

## 6. 空态 / Loading / 错误

- 网格空：dashed「未找到」。
- 上传错误由 ImageUpload 提示。
- Renderer 无匹配显示 `placeholder`。

## 7. 响应式与暗色

- Drawer 宽度随视口；网格 ≤768 缩格。
- 颜色走 CSS 变量，暗色随主题。

## 8. 跨库复刻清单

- [ ] 必须：五 Tab（当前图/常用/本地/图片/上传）+ segment
- [ ] 必须：CSS grid `minmax(86px)` 选中 inset 环
- [ ] 必须：统一前缀协议 + IconRenderer 分发
- [ ] 可换：抽屉/弹层控件；图标包来源
- [ ] 可换：上传组件实现
