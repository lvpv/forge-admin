# 数据集

**ID**: `PAGE.data.dataset`
**源码**: forge-admin-ui/src/views/data/dataset.vue
**模式/壳**: PATTERN.master-detail + PATTERN.aicrud-workbench · 用户壳

## 1. 信息架构与结构树
```text
MasterDetail persist-key=data-dataset aside 260 (min 220)
├─ aside：分类头+分类管理入口；范围「全部/未分类」；搜索；树
└─ 主：AiCrud 数据集 + 定义编辑器
```

## 2. 尺寸与样式 Token
aside 头部分区；tiny 范围按钮。

## 3. 状态表
activeCategoryScope；选中分类过滤。

## 4. 交互步骤
选分类→维护数据集定义→保存。

## 5. 子组件与数据依赖
MasterDetailWorkspace、AiCrud、定义编辑器。

## 6. 空态 / Loading / 错误
分类/列表空。

## 7. 响应式与暗色
堆叠。

## 8. 跨库复刻清单
- [ ] RECIPE.dataset-master
- [ ] 连体工作台
