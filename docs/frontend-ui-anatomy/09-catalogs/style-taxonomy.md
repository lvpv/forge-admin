# 样式配方量化总表

**ID**: `CATALOG.styles`  
重复出现的视觉配方；页面/组件深稿引用配方 ID，避免每页重抄。实现锚点以 `forge-admin-ui` CSS 变量与 Naive 主题覆写为准。

## 1. 速查表

| ID | 名称 | 规则摘要 |
|----|------|----------|
| `STYLE.surface.page` | 页底 | `--bg-secondary` / 浅灰 `#f5f6fb`；内容面板 `--bg-primary` |
| `STYLE.surface.panel` | 工作台面板 | 白底 + `1px --border-light` + 圆角 **6px** |
| `STYLE.split.grip` | 分隔握柄 | **14×36** 胶囊三点；hover 主色 **0.16s** |
| `STYLE.tree.selected` | 树选中 | 浅主色底 + **细边框**；亮色禁粗左边条 |
| `STYLE.tree.header` | 对象区头 | 语义图标容器 + 标题 + 12px 级摘要 |
| `STYLE.btn.primary-one` | 区主按钮 | 每区**一个**实心主色；其余 secondary/quaternary |
| `STYLE.btn.danger` | 危险操作 | 红字/红底浅；删除 hover `#dc2626` / `#e03131` 系 |
| `STYLE.btn.icon-quiet` | 安静图标钮 | quaternary / 线框小方；靠 title/aria |
| `STYLE.menu.item-icon` | 操作菜单项 | 左侧语义图标必有（DESIGN §6） |
| `STYLE.tag.soft` | 软 Tag | 浅底+同色描边+小圆角；语义低饱和 |
| `STYLE.tabs.line` | 线页签 | 底部分隔 + 主色短下划线 |
| `STYLE.tabs.segment` | 段页签 | 灰轨 + 白选中胶囊 |
| `STYLE.tabs.card` | 卡片页签 | 页签呈卡片面；少用于系统 CRUD，多见内容分组 |
| `STYLE.cell.entity` | 实体单元格 | 主标题+换行辅助；可整块点击主色 |
| `STYLE.cell.plusN` | 关联 +N | 主值 + 浮层列 |
| `STYLE.card.asset` | 资产卡 | **2–4px** 圆角；**32** 图标；14/11 字号；footer 链 |
| `STYLE.form.compact-card` | 紧凑编辑卡 | 头 12–14、内容 10–12 padding |
| `STYLE.avatar.edit` | 头像编辑 | 上 label；圆角预览+上传 |
| `STYLE.empty.region` | 区域空态 | 贴容器；区分无数据/无匹配 |
| `STYLE.motion.ui` | 微交互 | **120–180ms**；色/透明度/transform |
| `STYLE.flow.node` | 审批节点卡 | ~200×56；6px 圆；白底中性边 |
| `STYLE.flow.edge` | 审批连线 | `#5b6f86` 实线；回退虚线；线在节点下 |

Tag/Tabs 色板源：`settings.js` → `naiveThemeOverrides.Tag` + `theme.css`。

## 2. 配方细案

### STYLE.tag.soft

- 用途：DictTag、状态列、优先级 chip。
- 规则：`small` 为主；语义色来自字典 `listClass` 或显式 `type`；**default 可降级纯文本**，避免灰 Tag 噪声。
- 形状：非强制 `round`；圆角跟随 Naive Tag 覆写（约 4px 级）。
- 多值：并排 Tag 或顿号文本（`shouldShowAsText`）。

### STYLE.tabs.line / segment / card

| 配方 | 典型场景 | 特征 |
|------|----------|------|
| line | 外观抽屉、子表 ChildTable、详情多面板 | 底边轨道 + 激活短下划线主色 |
| segment | IconSelector 图标源切换 | 灰底轨道、选中白胶囊、高度紧凑 `size=small` |
| card | 少见；内容级分组时才用卡片面页签 | 勿与线/段混在同一工具条 |

换库时保留「轨道隐喻」即可，不必绑定 Naive `type` 名。

### STYLE.cell.entity / plusN

- 实体：`13px` 主标题 + `12px` tertiary 副标题；可选 `28` 头像/首字；interactive 主色字。
- 关联：首值 + `+N`（11px）；Popover 列 `12px`。
- 禁：单元格加卡片阴影；interactive 空回调。

### STYLE.card.asset

- 应用中心/资源网格：小圆角（2–4px 级）、图标约 32、标题 14 / 描述 11、footer 链接操作。
- 与 `AppCard` 通用壳区分：资产卡跟 DESIGN §10，勿套大阴影 `xl` 营销风。

### STYLE.tree.selected

- 亮：主色 ≈9% 底 + ≈20% 细边；**无** inset 粗条、**无**重阴影。
- 暗：可 inset `2px` 主色条（PremiumTree dark 例外）。
- 行高约 28；缩进 14；操作 hover 显。

### STYLE.btn.primary-one / danger

- 每一视觉区（工具栏、弹层 footer、子表头）仅一实心主按钮（通常「新增/确定/提交」）。
- 其余：`secondary` / `quaternary` / text。
- 危险：删除/清除用 error secondary 或红 hover；树行 `type-danger` 红 10% 底。

### STYLE.split.grip

- 轨宽 8px；握柄 14×36 胶囊三点；默认 opacity ~0.72 scale 0.92。
- Hover/focus/resizing：线偏主色 + 3px 光晕；握柄放大不透明；过渡 **0.16s**。
- 键盘：分隔聚焦后 ←/→ ±8px。

## 3. 动效与密度

- UI 微交互统一落在 `STYLE.motion.ui`（120–180ms）；树展开可到 ~220ms grid。
- `prefers-reduced-motion: reduce` 时关掉非必要 transform。
- 系统 CRUD 偏紧凑（树 28 行、表 13px）；设计器画布可更松，勿反套。

## 4. 深稿引用

组件深稿目录：[`04-components/deep/`](../04-components/deep/)（模板见 [deep-template](./deep-template.md)）。  
布局/交互总表：[layout-taxonomy](./layout-taxonomy.md) · [interaction-taxonomy](./interaction-taxonomy.md)。
