# 样式配方量化总表

**ID**: `CATALOG.styles`  
重复出现的视觉配方；页面深稿引用配方 ID，避免每页重抄。

| ID | 名称 | 规则摘要 |
|----|------|----------|
| `STYLE.surface.page` | 页底 | `--bg-secondary` / 浅灰；内容面板 `--bg-primary` |
| `STYLE.surface.panel` | 工作台面板 | 白底 + `1px --border-light` + 圆角 6px |
| `STYLE.split.grip` | 分隔握柄 | 14×36 胶囊三点；hover 主色 0.16s |
| `STYLE.tree.selected` | 树选中 | 浅主色底 + 细边框；禁粗左边条 |
| `STYLE.tree.header` | 对象区头 | 语义图标容器 + 标题 + 12px 级摘要 |
| `STYLE.btn.primary-one` | 区主按钮 | 每区一个实心主色；其余 secondary/quaternary |
| `STYLE.btn.icon-quiet` | 安静图标钮 | quaternary circle small + title |
| `STYLE.menu.item-icon` | 操作菜单项 | 左侧语义图标必有 |
| `STYLE.tag.soft` | 软 Tag | 浅底+同色描边+4px 圆角；语义色低饱和 |
| `STYLE.tabs.line` | 线页签 | 底部分隔+主色短下划线 |
| `STYLE.tabs.segment` | 段页签 | 灰轨+白选中胶囊 |
| `STYLE.cell.entity` | 实体单元格 | 主标题+换行辅助；可整块点击 |
| `STYLE.cell.plusN` | 关联 +N | 主值 + 浮层 |
| `STYLE.card.asset` | 资产卡 | 2–4px 圆角；32 图标；14/11 字号；footer 链 |
| `STYLE.form.compact-card` | 紧凑编辑卡 | 头 12–14、内容 10–12 padding |
| `STYLE.avatar.edit` | 头像编辑 | 上 label；圆角预览+上传 |
| `STYLE.empty.region` | 区域空态 | 贴容器；区分无数据/无匹配 |
| `STYLE.motion.ui` | 微交互 | 120–180ms；色/透明度/transform |
| `STYLE.flow.node` | 审批节点卡 | ~200×56；6px 圆；白底中性边 |
| `STYLE.flow.edge` | 审批连线 | `#5b6f86` 实线；回退虚线；线在节点下 |

Tag/Tabs 色板源：`settings.js` → `naiveThemeOverrides.Tag` + `theme.css`。
