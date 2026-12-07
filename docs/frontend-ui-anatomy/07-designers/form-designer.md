# 设计器：表单

**ID**: `DESIGNER.form`  
**源码**:  
- `components/form-designer/` — 通用设计/预览  
- `components/form-create/` — 流程表单创建  
- `views/app-center/components/designer/forge-form-designer/` — 应用内表单设计（含大量 Field*SlotsPanel）

## 结构

```text
左：字段物料板（按分组）
中：画布栅格/自由容器（选中、拖拽、嵌套 maxDepth）
右：字段属性（基础/校验/数据源/样式/事件/打印）
```

## 字段属性共性

id、label、span/24、显隐、样式、联动、数据源类型（七类）、打印 hidden/breakAvoid。  
专属属性按类型见物料清单。

## 与 AiForm 关系

设计器产出 schema → 运行时 `AiForm`/`AiFormItem` 或低代码渲染器消费。

## 跨库复刻

物料注册表（type → 设计态组件 + 运行态组件 + 属性编辑器）是核心；面板按 scope 过滤 F/L。
