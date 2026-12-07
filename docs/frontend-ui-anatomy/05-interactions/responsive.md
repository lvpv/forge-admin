# 响应式

**ID**: `INTERACT.responsive`

管理端以桌面为主，窄屏需可用不溢出。页面不要复制一套与 `MasterDetailWorkspace` 冲突的列宽逻辑。

## 断点（字体缩放）

来源：`forge-admin-ui/src/styles/responsive-vars.css`。

| `max-width` | `--font-scale` |
|-------------|----------------|
| （默认） | `1` |
| 1600px | `0.95` |
| 1400px | `0.9` |
| 1200px | `0.85` |
| 992px | `0.8` |
| 768px | `0.75` |
| 576px | `0.7` |
| 480px | `0.65` |

派生：`--font-size-xs` … `--font-size-5xl` = 基准 px × `--font-scale`。

## MasterDetail 堆叠

组件内建：`@media (max-width: 960px)`

```text
单列网格
├─ aside：minmax(220px, 36dvh)，底部分割线
└─ main：剩余高度
分隔线隐藏；拖拽禁用（narrowViewport）
```

页面应依赖该行为，勿再包一层自写 `n-split` 响应式。

## 其它布局要点

| 区域 | 行为 |
|------|------|
| Layout 内容边距 | 各壳统一约 8px 外边距 |
| 可滚 Flex 子项 | 始终 `min-height: 0`（窄屏更易爆） |
| 菜单顶栏 | 窄屏标题/刷新与客户端 segment 折行（`menuPage.css`） |
| 图标选择抽屉 | `min(720px, 100vw - 24px)` |
| 登录 | 小屏隐藏左侧视觉，表单单独可滚 |
| 设计器属性栏 | 按侧栏宽适配，勿只按整屏断点 |

## 亮暗色

响应式之外，主从工作台与卡片必须同时支持亮/暗 Token（边框、握柄、表面）。见主题卷。

## Forge 锚点

- `src/styles/responsive-vars.css`
- `MasterDetailWorkspace.vue`（960px）
- `DESIGN.md` §3.2、§4.2
- 登录 `loginPage.css`、菜单 `menuPage.css`

## 跨库复刻清单

- [ ] 字体随断点缩放（或等价 clamp 策略）
- [ ] 主从 ≤960px 自动上下堆叠并禁用拖拽
- [ ] 抽屉/模态宽度用 `min(固定, 100vw - 边距)`
- [ ] 窄屏无横向撑破；滚动下沉到内容区
- [ ] 登录/设计器有独立小屏策略
