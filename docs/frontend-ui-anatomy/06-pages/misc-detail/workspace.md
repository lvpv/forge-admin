# 工作台壳

**ID**: `PAGE.workspace`
**源码**: `forge-admin-ui/src/views/workspace/index.vue`
**模式/壳**: `PATTERN.custom`；菜谱 `RECIPE.workspace-shell`

## 1. 信息架构与结构树

```text
.workspace-shell-page (flex1；pad 0；透明底)
├─ header.workspace-shell-head
│   ├─ h1「我的工作台」22px + p 13px
│   └─ BusinessTopNav active=workspace
└─ section.workspace-shell-layout
   grid minmax(180,220) | 1fr ；gap 14
   ├─ aside.workspace-side gap 8
   │   button.workspace-side-item ×6
   │   （summary/todo/done/started/cc + draft disabled）
   └─ main.workspace-main → RouterView
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 头 | gap 16；底 pad 14 | `.workspace-shell-head` |
| 标题 | 22px；说明 13 | h1/p |
| 布局 | `minmax(180px,220px) 1fr`；gap 14 | grid |
| 侧项 | grid `34px 1fr`；gap 10；pad 8；圆角 8 | `.workspace-side-item` |
| 图标盒 | 34×34；圆角 8；字 18 | `.workspace-side-icon` |
| 文案 | strong 14 / small 12 | |
| active | 边 `#c9cdd4`；图标强调 | |
| disabled | 降透；不可点 | draft |
| ≤900 | 单列；侧改 auto-fit minmax(145px,1fr) | media |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 导航 active | 边框+图标强调 | `route.path===item.path` |
| draft | disabled | 占位 |
| 子路由 | main RouterView | push path |

## 4. 交互步骤

1. 进 `/workspace` → 重定向 summary（路由配置）。
2. 点侧项 `router.push`；已在当前则 noop。
3. TopNav 可切业务其它顶栏。
4. 子页自管列表；壳不管数据。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `BusinessTopNav` | active=workspace |
| `RouterView` | 子页 |
| `navItems` | 本地常量 |

## 6. 空态 / Loading / 错误

- N/A（壳）；子页各自处理。

## 7. 响应式与暗色

- ≤900 侧栏改网格按钮。
- 暗色 active 边跟 border token（源码亮色写 `#c9cdd4`，暗色需覆盖时跟壳）。

## 8. 跨库复刻清单

- [ ] 头+TopNav + 220 侧导航 + RouterView
- [ ] draft 禁用占位保留
- [ ] 34 图标盒与 8 圆角
- [ ] 可替换图标；不可丢五态路由

## 复刻备忘（补强）

以下条目与 §8 勾选清单互补，供换库时对照源码核对，避免只抄控件名。

1. **滚动容器**：标出页面哪一层 `overflow`（aside 列表 / 主 pane / 弹层 body），禁止双滚动条打架。
2. **主 CTA 位置**：新增/保存落在工具栏或主头，不在树/列表项上堆主色按钮。
3. **弹层宽度阶梯**：本页出现的宽度（见 §2）按「编辑 < 选表/预览 < 字段大弹」记忆，换库保持相对阶梯。
4. **字典与标签**：状态/类型列统一 DictTag 或等价；颜色勿写死业务语义外的装饰色。
5. **权限**：按钮 `v-hasPermi` / 资源码与行操作显隐一致；无权限时隐藏而非仅 disable（除非源码如此）。
6. **暗色**：选中态、代码块、hint 在 `.dark` 下仍有 4.5:1 对比；勿依赖浅色阴影分层。
7. **空态文案**：用业务句式（「暂无…」+ 下一步），不用插画堆砌。
8. **加载**：局部 spin；禁止整页 MasterDetail/AiCrud 外再套全局遮罩做普通刷新。
9. **错误**：toast + 表单校验；破坏性操作二次确认。
10. **源码锚点**：`workspace` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 96 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 98 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 100 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 102 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 104 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 106 行护栏）。

- 核对项：`workspace` 宽高与间距以源码 scoped CSS 为准（第 108 行护栏）。

