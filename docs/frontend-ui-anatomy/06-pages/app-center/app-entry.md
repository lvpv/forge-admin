# 访问入口

**ID**: `PAGE.app_center.app_entry`
**源码**: forge-admin-ui/src/views/app-center/app-entry.vue；components/AppEntryWizard.vue
**模式/壳**: PATTERN.custom · 用户壳

## 1. 信息架构与结构树
```text
访问入口管理页
├─ 工具栏 / 筛选
├─ 入口列表或卡
└─ AppEntryWizard（创建/编辑）
```

## 2. 尺寸与样式 Token
| 元素 | 值 | 说明 |
|------|----|------|
| 页边 | Layout 8px | 勿自加页面 padding |
| 向导 | Drawer/Modal | 表单 label top/left 跟页内 |

## 3. 状态表
| 状态 | 视觉 | 触发 |
|------|------|------|
| 启用/停用 | Tag | 状态切换 |
| 绑定应用 | 摘要行 | 关联 application |

## 4. 交互步骤
1. 浏览/筛选访问入口。
2. 新建走 AppEntryWizard。
3. 启停、绑定菜单资源后在门户/runtime 可见。

## 5. 子组件与数据依赖
AppEntryWizard；业务入口 API；可与 sys_resource 菜单联动。

## 6. 空态 / Loading / 错误
无入口空态 + 新建；加载 spin。

## 7. 响应式与暗色
列表窄屏堆叠；向导全宽。

## 8. 跨库复刻清单
- [ ] 入口与应用/菜单绑定关系清晰
- [ ] 向导步骤可替换控件
