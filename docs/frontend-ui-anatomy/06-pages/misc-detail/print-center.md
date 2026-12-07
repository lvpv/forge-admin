# 打印中心

**ID**: `PAGE.print`
**源码**: forge-admin-ui/src/views/print/index.vue；components/print/center/PrintCenterWorkspace.vue；management/PrintTemplateList.vue
**模式/壳**: PATTERN.master-detail · 用户壳

## 1. 信息架构与结构树
```text
/print
├─ query.applicationId? → 遗留 PrintTemplateList（应用内嵌）
└─ else → PrintCenterWorkspace
   同页：数据源 / 模板 / 绑定 等 Tab 或分区（非营销卡墙）
```

## 2. 尺寸与样式 Token
连体工作台；与设计器 empty 壳区分。

## 3. 状态表
按 source query 过滤；权限 print:*。

## 4. 交互步骤
管模板→配数据源/绑定→进设计器（templateId）。

## 5. 子组件与数据依赖
printRouteContext、printPermissions。

## 6. 空态 / Loading / 错误
无模板 CTA。

## 7. 响应式与暗色
MasterDetail 窄屏堆叠。

## 8. 跨库复刻清单
- [ ] 中心≠设计器壳
- [ ] applicationId 遗留路径仍可用
