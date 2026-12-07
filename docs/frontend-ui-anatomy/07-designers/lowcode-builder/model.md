# 低代码模型字段属性

**ID**: `DESIGNER.lowcode.model`
**源码**: `components/lowcode-builder/model/ModelFieldPropertyPanel.vue` 及模型设计相关
**模式/壳**: 对象/模型设计右栏

## 1. 信息架构与结构树

```text
ModelFieldPropertyPanel
├─ 字段标识 code（约束）
├─ 显示名 / 类型 FieldTypeSelect
├─ 必填/唯一/默认值
├─ 字典 DictTypeSelect（若字典类）
└─ 校验与高级 JSON/引用
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 表单 | top label；小尺寸 |
| 类型图标 | 与物料清单一致 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐 |
|-------|------|-------------|------|
| 字段编码 | Input | 唯一；命名规则 | 新建可编，已发布受限 |
| 显示名 | Input | 非空 | 始终 |
| 字段类型 | FieldTypeSelect | string 等 | 始终；改类型慎清空 |
| 必填 | Switch | false | 始终 |
| 默认值 | 按类型编辑器 | — | 类型支持时 |
| 字典类型 | DictTypeSelect | — | 字典/枚举类 |
| 引用对象 | Select | — | 关联类型 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 系统字段 | 部分只读 | meta |
| 已发布 | code 锁 | 版本 |
| 校验失败 | 红字 | 规则 |

## 5. 交互步骤

1. 模型树选字段 → 右栏编辑。
2. 保存进模型草稿 → 发布同步 DDL（受控）。
3. 表单/列表设计器消费字段目录。

## 6. 子组件与数据依赖

`FieldTypeSelect`、`DictTypeSelect`；对象元数据 API。

## 7. 空态 / Loading / 错误

未选字段占位；保存冲突提示。

## 8. 响应式与暗色

同属性栏。

## 9. 跨库复刻清单

- [ ] 类型注册表驱动属性
- [ ] 发布后编码锁定策略
- [ ] 字典选择复用平台组件

## 10. 与表单设计器

模型字段 → 表单物料绑定；权限目录同源。
