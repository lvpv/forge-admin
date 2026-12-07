# 应用运行态 / 应用设计壳

**ID**: `PAGE.app_center.application_runtime.applicationCode`
**源码**:
- `forge-admin-ui/src/views/app-center/application-runtime.[applicationCode].vue`
- `forge-admin-ui/src/views/app-center/runtime-modules/application-runtime.css`
- `forge-admin-ui/src/views/app-center/runtime-modules/application-runtime-shell.css`
- `forge-admin-ui/src/views/app-center/runtime-modules/application-runtime-canvas.css`
- `forge-admin-ui/src/views/app-center/runtime-modules/useApplicationRuntime.js`（+ part1–5）
- `applicationRuntimeLocalComponents.js`；`in-app-builder/*`；application-workspace 面板
**模式/壳**: `PATTERN.designer-shell` / runtime · `SHELL.empty`

## 1. 信息架构与结构树

```text
.application-runtime-page (100vh; flex; bg --bg-secondary)
│  .is-loading | .is-ready；顶 2px 进度条伪元素
├─ [loading] .runtime-skeleton
│  ├─ header 条 h46
│  ├─ tabs 条 pad 8 16
│  └─ body：sidebar 卡 + content 卡（防 Suspense 双闪）
└─ [ready]
   ├─ [!formDesignerMode] .runtime-header h46
   │  ├─ 返回圆钮 · 面包屑 · 标题 · brand-status
   │  ├─ 个人工作台 pill
   │  ├─ .runtime-app-tabs
   │  │   页面管理 | 业务流程 | 增强 | 设置 | 发布
   │  │   或编辑态：预览 | 设计 子 Tab
   │  └─ .runtime-header-actions：编辑/保存/预览(h28)/发布/更多
   └─ 主区 (min-h:0; flex 1)                         ← 主滚动/画布宿主
      ├─ pages：Lowcode 运行 / PageBuilder
      ├─ process / enhance / settings / publish：Workspace 面板
      └─ formDesignerMode：沉浸式表单设计（藏常规 header）
```

滚动：壳不整页滚；**主区/画布** `min-height:0` + overflow；骨架与 ready 同构防闪。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 | 100vh；`--bg-secondary` | `--text-primary` |
| 顶栏 | h 46；pad `0 12`；底边 | `--bg-primary` |
| 骨架顶栏 | 同 46；tabs pad `8 16`；body pad 16；侧/内容 r8 | |
| Tab | pad `0 10`；字 12 lh18；高 100% | active：`--primary-color/#3370ff` + 底 2px 下划线 |
| 预览/发布钮 | h 28；pad `0 10`；r4；字 12 | 预览描边 primary；发布实心 |
| 工作台 pill | 小胶囊；active 主色浅底 | |
| 进度条 | 高 2px；loading/ready 动画 | `::before` |
| load-result | pad `96 24` | |
| 返回 icon | 约 14；quaternary circle tiny | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading / ready | skeleton ↔ 实页；顶条动画 | 拉应用详情 |
| edit=1 | 设计子 Tab；保存/预览显 | query |
| draft/fresh | brand-status 文案 | query |
| runtimeViewMode | Tab active | pages/process/enhance/settings/publish |
| formDesignerMode | 藏 header | 打开表单设计 |
| 工作台 active | pill.active | openRuntimeWorkbench |
| Tab loading/disabled | 降低可点 | 异步切面板 |
| 脏离开 | 路由/关闭拦截 | 未保存设计 |

## 4. 交互步骤

1. 应用中心「设计/访问」常 `window.open` 本路由；`edit=1` 进设计。
2. 页面管理浏览/编排；切业务流程/增强/设置/发布。
3. 编辑 → 保存 → 预览（可 draft）→ 发布页或面板。
4. 个人工作台 pill 进运行内工作台视图。
5. 表单设计沉浸；退出回常规 header。
6. 返回应用中心或来源；脏检查确认。

## 5. 子组件与数据依赖

| 模块 | 职责 |
|------|------|
| Workspace 面板 | Overview/Objects/Process/Automation/Extensions/Permissions/Print/Publish… |
| Lowcode PageBuilder / runtime | 页面块树、CRUD 宿主 |
| `useApplicationRuntime*` | 导航徽章、历史、画布几何 |
| Query | `edit` `view` `draft` `fresh` `pageId` `designSection` `designResource` |

影响 UI：应用名、发布态、页面节点、流程待办徽章等。

## 6. 空态 / Loading / 错误

- Skeleton 与 Suspense fallback 同款。
- 应用不存在：`runtime-load-result`。
- 子面板 empty；无首页时工作台侧会引导配置入口（与 application 工作台一致）。

## 7. 响应式与暗色

- tabs 可横向溢出滚动；窄屏压缩 brand。
- 设计子区必须 `min-height:0`。
- 暗色走 `--bg-*` / `--primary-color`。

## 8. 跨库复刻清单

- [ ] empty 壳 + 46 顶栏 + 五态 Tab 信息架构
- [ ] Skeleton 同构防闪；顶 2px 进度
- [ ] 编辑/预览/发布与 query 语义
- [ ] 表单沉浸藏 header；脏检查；新页签打开约定
- [ ] 可换按钮库；保留 pages/process/enhance/settings/publish
## 附录 · 顶栏动作与骨架同构

- 预览按钮：描边 primary；发布：实心；高度统一 28
- Tab active：文字 primary + 底部 2px 指示条（非 segment 实心胶囊）
- Skeleton：header46 + tabs 条 + 左右卡，与 ready 布局同槽位，避免 Suspense 与数据态切换闪白
- `formDesignerMode` 时整棵常规 header 不渲染，由表单设计器自带顶栏

跨页约定：发布页/设置页「页面管理」Tab 回到本壳；`draft/edit` query 由发布返回逻辑回注。
## 验收检查点

- [ ] Skeleton 与 ready 同槽不闪
- [ ] 五 Tab 可切且 active 底线
- [ ] edit=1 设计子 Tab
- [ ] formDesignerMode 藏 header
- [ ] 脏离开有确认
- [ ] 预览/发布钮高 28 样式区分
## 相关深稿

- [application-publish](./application-publish.md)
- [application-settings](./application-settings.md)
- [business-process](./business-process.md)
- [index](./index.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
