# IllustratedEmpty / SkeletonScreen / GlobalLoadingOverlay

**ID**: `COMP.illustrated-empty` · `COMP.skeleton-screen` · `COMP.global-loading-overlay`  
**源码**:
- `forge-admin-ui/src/components/common/IllustratedEmpty.vue`
- `forge-admin-ui/src/components/common/WorkspaceIllustration.vue`（插画）
- `forge-admin-ui/src/components/common/SkeletonScreen.vue`
- `forge-admin-ui/src/components/common/GlobalLoadingOverlay.vue`
- `forge-admin-ui/src/composables/useGlobalLoading`（状态）
**模式/壳**: 区域空态 / 首屏骨架 / 阻塞型全局操作；`STYLE.empty.region`

## 1. 信息架构与结构树

```text
IllustratedEmpty → NEmpty
└── #icon: WorkspaceIllustration(artwork, size)
└── #extra?

SkeletonScreen
├── type=list | card | table | form | chart | dashboard | simple
└── 灰条/块占位（shimmer）

GlobalLoadingOverlay → Teleport body
└── Transition
    └── overlay (fullscreen)
        └── panel: spinner + message
```

滚动：空态贴容器；Overlay 锁交互不滚底层。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Empty pad | `20 16`；compact `16 12` | — |
| Empty 描述 | `13px` tertiary lh 1.5 | `--text-tertiary` |
| 插画 | compact→`small`；默认 `empty` | artwork 名 |
| Overlay | z-index `100000`；半透明 slate + 径向主色 10% | blur 2px |
| Spinner | 逻辑 48× size；圆角 10%；主色块旋转 | `--primary-color` |
| Spinner 影 | `0 10 30` 主色 32% | — |
| 文案 | `14px` 500；白 92%；max `min(70vw,420)` | — |
| Fade | opacity `0.16s` | — |

Skeleton：行/列/字段数 props；avatar/header/image 开关；动画在组件 CSS（灰条脉冲）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 暂无数据 vs 无匹配 | 文案+artwork 区分（调用方） | description/artwork |
| compact | 更紧 padding + 小插画 | prop |
| skeleton types | 不同占位结构 | `type` |
| overlay active | 全屏遮罩+转圈 | `useGlobalLoading` |
| overlay 关 | fade out；卸事件守卫 | active=false |

## 4. 交互步骤

1. 区域无数据：容器内 IllustratedEmpty；可 `#extra` 放「新建」等。
2. 首屏：SkeletonScreen 对应布局 type，数据到了替换。
3. 全局：`startGlobalLoading(msg)` / `finish…`（上传等）；active 时 capture 拦截 click/pointer/wheel/keydown。
4. **勿**用 GlobalLoading 表达表格局部 loading。

## 5. 子组件与数据依赖

| 组件 | Props |
|------|-------|
| IllustratedEmpty | `artwork` `description` `compact`；slot `extra` |
| SkeletonScreen | `type` `rows` `columns` `fields` + showAvatar/Description/Header/Image… |
| GlobalLoadingOverlay | 无 props；读 composable `active`/`message` |

## 6. 空态 / Loading / 错误

本组件即空态与 loading。错误页多用 CommonPage + Result，不在此。

## 7. 响应式与暗色

- Empty/骨架随容器宽。
- Overlay 文案固定近白以保证对比；底随主色 Token。

## 8. 跨库复刻清单

- [ ] 必须：空态贴区域，非整页遮罩（`STYLE.empty.region`）
- [ ] 必须：区分「暂无」与「无匹配」文案/插画
- [ ] 必须：全局 overlay 仅阻塞型；带交互拦截
- [ ] 可换：插画资源；骨架动画实现
