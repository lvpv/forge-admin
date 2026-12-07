# 应用运行态

**ID**: `PAGE.app_center.application_runtime.applicationCode`
**源码**: forge-admin-ui/src/views/app-center/application-runtime.[applicationCode].vue；application-workspace/*；in-app-builder/*；lowcode-runtime
**模式/壳**: PATTERN.designer-shell / runtime · SHELL.empty

## 1. 信息架构与结构树
```text
application-runtime-page
├─ [loading] ApplicationRuntimeSkeleton
└─ [ready]
   ├─ runtime-header（非表单设计全屏时）
   │  ├─ 返回圆钮 + 面包屑 + 标题
   │  ├─ 个人工作台 pill
   │  ├─ runtime-app-tabs：页面管理|业务流程|增强|设置|发布
   │  │   或编辑态：预览|设计子 Tab
   │  └─ 右侧：编辑/保存/预览/更多
   └─ 主区
      ├─ pages：Lowcode 运行/构建
      ├─ process / enhance / settings / publish：Workspace 面板
      └─ formDesignerMode：沉浸式表单设计
```
滚动：主内容区独立；header 固定。

## 2. 尺寸与样式 Token
| 元素 | 值 | Token |
|------|----|-------|
| 壳 | 全屏 empty | 无业务壳侧栏 |
| 返回钮 | quaternary circle tiny，icon 14 | |
| 面包屑 sep | icon 12 | `--text-tertiary` |
| Tab | icon 13 + 文案，底线选中 | `--primary-color` |
| 工作台 pill | 小圆角胶囊 | active 主色浅底 |
| 骨架 | 与 Suspense fallback 同款 | 防双闪 |

## 3. 状态表
| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | Skeleton 满屏 | 拉应用详情 |
| editing / draft preview | brand-status 文案；Tab 切预览 | `?edit=1` / fresh |
| runtimeViewMode | Tab active | pages/process/enhance/settings/publish |
| formDesignerMode | 藏常规 header | 打开表单设计 |
| 工作台 active | pill.active | openRuntimeWorkbench |

## 4. 交互步骤
1. 从应用中心新开 `/app-center/application-runtime/:code`。
2. 浏览「页面管理」运行页；「业务流程/增强/设置/发布」切面板。
3. 点编辑进入设计；保存/预览/发布；脏离开拦截。
4. 「个人工作台」进运行内工作台视图。
5. 返回回到应用中心或来源。

## 5. 子组件与数据依赖
- Workspace：`ApplicationOverview/Objects/Process/Automation/Extensions/Permissions/Print/Publish…`
- Lowcode：`LowcodePageBuilder` / runtime page；表单设计器嵌入。
- Query：`edit` `view` `fresh` 等。

## 6. 空态 / Loading / 错误
加载骨架；应用不存在错误页；子面板各自 empty。

## 7. 响应式与暗色
header tabs 可横向滚动；≤窄屏压缩 brand；设计器子区 min-height:0。

## 8. 跨库复刻清单
- [ ] empty 壳 + 顶栏信息架构
- [ ] 页面/流程/增强/设置/发布五态
- [ ] 骨架与 Suspense 一致防闪
- [ ] 脏检查与新页签打开约定
