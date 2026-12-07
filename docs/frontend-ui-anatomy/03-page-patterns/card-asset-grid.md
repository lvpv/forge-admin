# 资产卡片网格

**ID**: `PATTERN.card-asset-grid`

以 `/flow/model` 为基线的企业控制台资产卡：可浏览、可编辑、可发布。不是营销卖点卡或彩色卡片墙（`DESIGN.md` §10）。

## 结构

```text
工具栏（筛选 / 主操作 / 视图）
└─ 响应式 Grid（卡 min-width ≈ 300px）
   └─ Card
      ├─ Header：32×32 图标容器 + 名称 + 编码；右侧状态 Tag
      ├─ Tags：类型/分类，最多 2 个
      ├─ Body：绑定条 / 一行描述 / 发布摘要
      └─ Footer：左元数据 · 右文字操作（+ 更多）
```

## 推荐尺寸

| 元素 | 值 |
|------|-----|
| 卡最小宽 | ≈ `300px` |
| 边框 | `1px solid` 浅灰（`--border-light` / `#e5e7eb`） |
| 圆角 | `2px`–`4px`（基线实现 `4px`） |
| Header padding | `16px 16px 12px` |
| Body padding | `0 16px 10px` |
| Footer padding | `8px 16px`，浅灰底 |
| 图标容器 | `32×32`（基线插画盒可 `32×36`） |
| 标题 | `14px` / 500–600，单行省略 |
| 编码/元数据 | `11px`，等宽，灰色 |
| 标签高 | `20px` |
| 操作字号 | `12px` 文字链接 |
| Hover | 边框转主色 + 轻阴影 `0 2px 8px / 4%`；时长约 160ms |

## 操作区规则

- Footer 左右分区：元数据左、操作右。
- 直显最多两个文字链接（如「设计流程」「发布」）；低频进三点「更多」。
- 操作间 1px 竖线；不用胶囊/描边按钮组。
- 「更多」为图标按钮，`aria-label="更多操作"`，建议 `i-lucide:more-horizontal`。
- 下拉项必须带左侧图标。

## 禁止项

- 左侧/顶部装饰色条、随机彩色图标底、火箭/闪电等营销图标。
- 大圆角（`12px+`）、毛玻璃、外发光、默认重阴影。
- Footer 操作与元数据混排或堆在左侧。
- 同卡堆大图标块 + 多彩色 Tag + 彩色边框。

## `/flow/model` 基线语义

- 主入口「设计流程」、信息维护「编辑信息」、实例「运行记录」。
- 发布版本以服务端快照为准；未发布不用 `version=1` 冒充；未知标「待核对」。
- 查询失败 / 绑定失败与空结果文案区分。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/views/flow/model.vue` | 网格页 |
| `forge-admin-ui/src/views/flow/components/FlowModelCard.vue` | 卡片结构 |
| `forge-admin-ui/src/views/flow/components/flowModelCard.css` | 密度样式 |
| `forge-admin-ui/DESIGN.md` §10 | 规范全文 |

## 跨库复刻清单

- [ ] 四段结构固定：Header / Tags / Body / Footer
- [ ] 白底浅边、小圆角、hover 才轻阴影
- [ ] 单语义图标；状态 Tag 只出现一次
- [ ] Footer 元数据左、文字链接右 + 图标「更多」
- [ ] 去掉装饰色条与营销图标
