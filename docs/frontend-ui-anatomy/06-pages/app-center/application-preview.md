# 应用草稿预览

**ID**: `PAGE.app_center.application_preview.applicationCode`
**源码**:
- `forge-admin-ui/src/views/app-center/application-preview.[applicationCode].vue`
- `forge-admin-ui/src/components/lowcode-builder/preview/LowcodePreviewPane.vue`
**模式/壳**: `PATTERN.custom` · 建议 `SHELL.empty` / 满宽内容（读草稿，不依赖菜单入口）

## 1. 信息架构与结构树

```text
.application-preview-page (min-h 100%; bg --bg-secondary)
├─ header.preview-page-header (min-h 74; pad 10 18; 底边 --border-default)
│  ├─ identity：返回圆钮 · 「应用草稿预览」11px · h1 17 · 说明 11
│  └─ actions：对象 select 220（>1 对象时）· 继续设计 · 返回应用
└─ main.preview-page-content (pad 14 18 20)          ← 页滚动主区
   └─ n-spin「正在准备应用草稿预览...」
      ├─ LowcodePreviewPane（有 modelSchema+pageSchema）
      ├─ Result info「还没有数据对象」→ 配置数据对象
      └─ Result 404「应用不存在或无权访问」
```

滚动：页面自然滚；PreviewPane 内部列表/表单自滚（deep `.preview-pane`）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 顶栏 | min-h 74；pad `10 18`；底 `#c9cdd4` | `--bg-primary` |
| eyebrow/说明 | 11px | `--text-tertiary/#86909c` |
| h1 | 17px；margin 0 | `--text-primary/#1d2129` |
| actions gap | 8 | |
| object-select | 220（≤760→100%） | |
| 内容 pad | `14px 18px 20px` | |
| preview-pane | 边 1；r8；白底 | deep |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spin description | 拉 workspace / 切对象草稿 |
| 有草稿 | PreviewPane | designer.modelSchema && pageSchema |
| 无对象 | info Result + CTA | application 在、objects=[] |
| 无应用 | 404 Result | catch / 空 |
| 多对象 | 显示 select；主对象优先 | PRIMARY 或 query.objectId |
| 切对象 | 清 designer → 重载 → 写 query.objectId | |

## 4. 交互步骤

1. 进入 `/app-center/application-preview/:code` → `businessApplicationWorkspaceByCode`。
2. 选初始对象（query → PRIMARY → 首个）→ `businessObjectDesigner(id)`。
3. 组装 previewDraft（含 formDesigner/view/linkage schema）。
4. 「继续设计」→ ObjectDesigner `panel=list` + returnTo。
5. 「返回应用」→ BusinessApplicationWorkspace；无 code 回应用中心。
6. 无对象 CTA → workspace `section=objects`。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `LowcodePreviewPane` | props：`app-id=configId`、`draft` |
| 路由 | `applicationCode`；query `objectId` |

UI 字段：`applicationName`、`objectName/objectRole/objectId`、`publishStatus`、schemas。

## 6. 空态 / Loading / 错误

- 三态：spin / 无对象 info / 404。
- 切对象期间整区 spin；失败清空 application。
- 无 schema 时不渲染 Pane（等同无草稿，通常伴随加载结束且 designer 空）。

## 7. 响应式与暗色

- ≤760 顶栏纵排；actions 满宽 wrap；select 100%。
- 暗色 `--bg-secondary/primary`；边框变量。

## 8. 跨库复刻清单

- [ ] 草稿预览不依赖菜单/入口配置
- [ ] 多对象切换写 query；PRIMARY 默认
- [ ] 与 object-designer / workspace 往返
- [ ] 可换 Preview 运行时；保留 draft 字段契约
- [ ] 顶栏信息架构简洁，无营销装饰
## 附录 · previewDraft 字段

```text
configKey, appName←objectName, publishStatus,
modelSchema, pageSchema, formDesignerSchema, viewSchema, linkageSchema
```

缺 `modelSchema` 或 `pageSchema` 则不挂 `LowcodePreviewPane`。对象选项 label 对 PRIMARY 追加「（主对象）」。继续设计固定 `panel=list`，与列表优先预览心智一致。
## 验收检查点

- [ ] 无对象 Result CTA 进 objects section
- [ ] 多对象切换更新 query.objectId
- [ ] PRIMARY 默认选中
- [ ] PreviewPane 仅有双 schema 时出现
- [ ] 「继续设计」进 list 面板带 returnTo
- [ ] 404 回应用总览
- [ ] ≤760 顶栏纵排
## 相关深稿

- [object-designer](./object-designer.md)
- [application](./application.md)
- [application-runtime](./application-runtime.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

> DESIGN：页面根不叠白卡/大 padding；可滚动 flex 子项须 `min-height:0`。
