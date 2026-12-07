# 消息模板

**ID**: `PAGE.message.template_list`
**源码**: forge-admin-ui/src/views/message/template-list.vue
**模式/壳**: PATTERN.master-detail · 用户壳

## 1. 信息架构与结构树
```text
MasterDetail aside≈280
├─ 头：标题说明 + 新增
├─ 搜索
└─ 列表项：名称 / 编码+启停
主区：模板编辑表单（标题正文变量）
```

## 2. 尺寸与样式 Token
tpl-item active 主色底；aside 滚动。

## 3. 状态表
enabled Tag；listLoading spin。

## 4. 交互步骤
新增/选中→编辑保存。

## 5. 子组件与数据依赖
MasterDetailWorkspace。

## 6. 空态 / Loading / 错误
n-empty「还没有模板」。

## 7. 响应式与暗色
堆叠。

## 8. 跨库复刻清单
- [ ] RECIPE.message-template
