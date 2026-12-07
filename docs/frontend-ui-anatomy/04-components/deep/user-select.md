# UserSelectModal / UserSelectPicker / UserSelectPanel

**ID**: `COMP.user-select-modal` · `COMP.user-select-picker` · `COMP.user-select-panel`  
**源码**:
- `forge-admin-ui/src/components/common/UserSelectModal.vue`
- `forge-admin-ui/src/components/common/UserSelectPicker.vue`
- `forge-admin-ui/src/components/UserSelectPanel.vue`
**模式/壳**: 表单选人；岗位/授权批量选人

## 1. 信息架构与结构树

```text
UserSelectPicker（表单触发）
├── n-input-group
│   ├── readonly input（展示名）
│   ├── clear btn?（独立；因 readonly 不能用 input clearable）
│   └── pick btn（人物搜索图标 SVG）
└── UserSelectModal

UserSelectModal（800px 卡）
├── 搜索：关键词 + 部门树选 + 搜索/重置
├── n-data-table（多/单选；max-h 400）
├── 已选摘要?
├── 分页
└── footer 取消/确定

UserSelectPanel（860px 卡；左右分栏）
├── left ~组织
│   ├── 搜组织
│   └── PremiumTree (+ organization icons)
└── right ~用户
    ├── 搜人 + 按钮
    ├── checkbox 用户行（头像/名/账号/组织/已授权）
    └── 已选数 + 分页
```

滚动：Modal 表 `max-height:400`；Panel 左右分区各自滚动（`.panel-left-tree` / `.panel-right-list`）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Modal 宽 | 800 / Panel 860；`max-width:90vw` | — |
| Picker SVG 图标 | 内联 path；避免 Uno 漏生成空白钮 | — |
| Panel 用户行 | pad `8 10`；圆角 6；gap 8 | — |
| 行 checked | 底 `#eff6ff`（暗 `#172554`） | — |
| 头像圆 | `32`；`--bg-tertiary` | — |
| 名/账号/组织 | 13/12/12 | primary/secondary/tertiary |
| 已授权 tag | 11px；底 `#10b981`；圆角 3 | — |
| 已选计数 | 12px `#2563eb` medium | — |
| 左树区 | 左栏边框分隔；暗底 `#111827` | PremiumTree |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | 表/spin；空态不闪「无数据」 | fetch |
| 多选摘要 | 「已选 N 人：…」 | checkedKeys |
| allowEmpty=false | 确定禁用直至有选 | Modal |
| org 锁定 | 部门树缩到子树；placeholder 提示 | `orgId` / `lockedOrgId` |
| assigned | 行半透明；checkbox disabled + 绿标 | `assignedUserIds` |
| 搜索无组织 | empty「未匹配到组织」 | filter |
| label 解析中 | 输入框暂空（防闪 ID） | Picker resolve |

## 4. 交互步骤

### Picker → Modal
1. 点输入/选人钮开 Modal；清空钮 `clear`。
2. 搜关键词 Enter / 按钮；部门树筛；重置。
3. 勾选（多选跨页靠 `knownUsers` Map）；确定 → `confirm` 写回 id + label。
4. 缺 label 时 `POST /system/user/getById` 补全。

### Panel
1. 载组织树；可选 `initialOrgId` / `lockedOrgId` / `directOrgOnly`。
2. 选组织刷新用户；搜姓名/账号/手机。
3. 勾选未授权用户；确定带 loading；emit `confirm`。

## 5. 子组件与数据依赖

| 组件 | 关键 props |
|------|-----------|
| Modal | `show` `title` `multiple` `selectedUsers` `userStatus` `allowEmpty` `orgId` `includeChildren` |
| Picker | `modelValue` `labelValue` `multiple` `clearable` `size` `orgId` `includeChildren` |
| Panel | `show` `title` `confirmLoading` `assignedUserIds` `tenantId` `initialOrgId` `lockedOrgId` `directOrgOnly` |

API：用户分页列表、部门/组织树、`getById`。  
Panel 依赖 `PremiumTree` + `getOrganizationNodeIcon`。

## 6. 空态 / Loading / 错误

- Modal：loading 期间 empty 槽空白；结束后「无数据」。
- Panel：组织/用户各自 empty；spin 包树与列表。
- 接口失败：控制台/消息；不崩 UI。

## 7. 响应式与暗色

- 弹层 `max-width:90vw`。
- Panel 提供完整 `.dark` 覆写（树选中、行 checked、tag）。

## 8. 跨库复刻清单

- [ ] 必须：Picker = readonly 输入 + 独立清空 + 选人（勿依赖 readonly clearable）
- [ ] 必须：Modal 表格选人；多选跨页记忆
- [ ] 必须：Panel 左 PremiumTree 右勾选列表 + 已授权禁用
- [ ] 可换：表格/分页控件
- [ ] 可换：组织树实现（须保留选中密度）
