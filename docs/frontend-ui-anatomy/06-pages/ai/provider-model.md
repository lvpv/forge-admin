# 供应商模型（资源控制台）

**ID**: `PAGE.ai.provider_model`
**源码**:
- `forge-admin-ui/src/views/ai/provider-model.vue`（9 行壳）
- `forge-admin-ui/src/views/ai/components/resource-console/ResourceConfigurationWorkspace.vue`
- `ProviderRail.vue` / `ModelResourceList.vue` / `ModelResourceTable.vue` / Dialogs…
**模式/壳**: `PATTERN.master-detail` · 用户壳

## 1. 信息架构与结构树

```text
provider-model.vue
└─ ResourceConfigurationWorkspace initial=models
   main.ai-workspace.configuration-workspace
   ├─ nav.configuration-navigation（分区：models/stores/retrieval…）
   └─ section.configuration-content
      └─ models：
         MasterDetailWorkspace aside=264（min220 max340）
         ├─ #aside ProviderRail
         └─ ModelResourceList / 表 / 空 ResourceEmpty
      stores / retrieval：独立 panel（含 KnowledgeRetrievalDefaultsPanel）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | **264**（220–340） | MasterDetail |
| 顶部分区 nav | active 态 | configuration-navigation |
| compact providers | `is-provider-browser` | store.compactPanel |
| 表格/卡 | ModelResource* | 控制台 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| section | nav active | 切 models/stores/retrieval |
| 供应商选中 | Rail active | 点供应商 |
| 空 | ResourceEmpty | 无模型 |
| 导入/模板 | Dialogs/PickerModal | 工具栏 |

## 4. 交互步骤

1. 默认 models；左 Rail 选供应商 → 右模型表。
2. 增改模型、导入、模板安装。
3. 切 stores/retrieval 配存储与检索默认。
4. 拖 aside 宽 220–340。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `ProviderRail` | 左供应商 |
| `ModelResourceList/Table` | 右列表 |
| `ProviderModelDialogs` | 弹层 |
| `useModelResourceStore` | 状态 |

## 6. 空态 / Loading / 错误

ResourceEmpty；列表 spin；对话框错误。

## 7. 响应式与暗色

MasterDetail 堆叠；暗色控制台变量。

## 8. 跨库复刻清单

- [ ] 壳只挂 Workspace；逻辑在 resource-console
- [ ] aside 264 + 顶部分区 nav
- [ ] 与 provider.vue 挂模型弹互补（控制台为集中态）


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[provider-model](./provider-model.md) ↔ `views/ai/provider-model.vue`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

- 校对锚点：`provider-model`。

