# 页面构建器

**ID**: `DESIGNER.lowcode.page`
**源码**: LowcodePageBuilder.vue；ListPageGridDesigner.vue；CanvasFormDesigner.vue；ComponentPalette.vue；StructuredListPageDesigner.vue
**模式/壳**: DESIGNER.lowcode

## 1. 信息架构与结构树
```text
builder-toolbar：segment 列表页面 | 表单与详情 + layoutType radio
├─ list：ListPageGridDesigner（栅格挂件）
└─ edit：ComponentPalette + CanvasFormDesigner
```

## 2. 尺寸与样式 Token
segment small；与应用中心 segment 蓝胶囊语言可对齐。

## 3. 状态表
builderTab list/edit；layoutType。

## 4. 交互步骤
切列表/表单→拖块→右侧属性（各 *PropertyPanel）。

## 5. 子组件与数据依赖
page-schema-*；fields / modelSchema。

## 6. 空态 / Loading / 错误
画布占位引导。

## 7. 响应式与暗色
三栏可收。

## 8. 跨库复刻清单
- [ ] 列表栅格与表单区协议分离
