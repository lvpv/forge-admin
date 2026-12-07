# 打印设计器壳

**ID**: `DESIGNER.print.shell`
**源码**: PrintDesigner.vue；PrintDesignerToolbar.vue；PrintElementPalette.vue；PrintFieldTree / FieldPicker；PrintSectionList.vue
**模式/壳**: DESIGNER.print

## 1. 信息架构与结构树
```text
PrintDesignerToolbar
左：ElementPalette + FieldTree + SectionList（可折叠）
中：PrintCanvas + Ruler + SelectionOverlay + MiniMap + ActionBar
右：PaperPanel + PropertyTabsPanel（可折叠）
校准 PrintCalibration；预览 Modal
```

## 2. 尺寸与样式 Token
三栏设计器；≤900px 默认收左右。

## 3. 状态表
leftPanelOpen/rightPanelOpen；dirty；banner error/notice。

## 4. 交互步骤
拖元素→选中改属性→预览→保存/发布（页级）。

## 5. 子组件与数据依赖
printDesignerStore；draftStorage；history。

## 6. 空态 / Loading / 错误
无元素示意；无真实数据用 sample context。

## 7. 响应式与暗色
紧凑模式折叠侧栏。

## 8. 跨库复刻清单
- [ ] 协议/分页先定再可视化

## 深稿补强

### 结构树

```text
PrintDesigner
├─ PrintDesignerToolbar（保存/预览/撤销/缩放/格线…）
├─ 左：PrintElementPalette + PrintFieldTree/Picker + PrintSectionList
├─ 中：PrintCanvas + Ruler + Overlay + MiniMap + Calibration 入口
└─ 右：PaperPanel 与/或 PropertyTabsPanel
```

### Token

| 区域 | 值 |
|------|----|
| 工具条 | 紧凑 icon+文案；主操作 primary |
| 左库项 | 可拖；字段树可折叠 |
| 右栏宽 | 可拖拽分隔；表单 size=small |

### 交互

1. 选数据源/字段目录 → 拖元素。
2. 改纸张与边距（Paper）。
3. 选元素改绑定/几何/样式（即时 history）。
4. 预览 / 校准套打底图。

### 状态

| canManage | 写入口 |
|-----------|--------|
| true | 全开 |
| false | 只读浏览 |

### 跨库复刻

- [ ] 三栏壳 + mm 坐标
- [ ] 右栏 Tab 重置策略（identity）
- [ ] 字段目录与 Binding 错误提示

