# 低代码构建器（遗留）

**ID**: `PAGE.ai.lowcode_builder`
**源码**: `forge-admin-ui/src/views/ai/lowcode-builder.vue`
**模式/壳**: `PATTERN.designer-shell` · 用户壳（**deprecated**；优先应用中心对象设计）

## 1. 信息架构与结构树

```text
.app-builder-page
├─ header.app-header（返回 · breadcrumb · 动作簇）
├─ n-alert.legacy-builder-notice（遗留提示）
└─ n-spin.builder-spin
   └─ .app-shell > .app-main
      ├─ 无域：.empty-canvas + illustration
      └─ 有域：
         .domain-context（code + metric-strip）
         .app-config（step-strip 节点 · app-form）
         .model-source-panel（选模型卡 primary）
         .stage-panel
            source：field-pool-grid / chips
            code：code-output-form 设置栅格 …
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 遗留 alert | info bordered=false | notice |
| step-node | active 态 | `.step-strip` |
| 模型卡 | primary 边 | `.selected-model-card` |
| 字段 chip | `.field-chip`；>16 显示 muted 余量 | |
| 空画布 | empty-illustration | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| pageLoading | spin | 加载应用 |
| 无 selectedDomain | empty-canvas | |
| currentStep | source/code… | step 点击 |
| 主模型 | card.primary | primaryModelKey |

## 4. 交互步骤

1. 见遗留 alert；选域/模型。
2. 步进配置源字段 → 代码输出设置。
3. 保存/生成；返回应用列表。
4. 新产品路径改走应用中心。

## 5. 子组件与数据依赖

页内大表单；域/模型 API。影响 UI：`selectedDataModels`、`fieldPools`、`currentStep`。

## 6. 空态 / Loading / 错误

empty-canvas；status-alert；spin。

## 7. 响应式与暗色

步进条可横滚；暗色壳。

## 8. 跨库复刻清单

- [ ] **必须**保留遗留 alert
- [ ] step-strip + 模型卡 + 字段池
- [ ] 引导迁移应用中心；细节见 `07-designers/lowcode-builder`


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[lowcode-builder](./lowcode-builder.md) ↔ `views/ai/lowcode-builder.vue`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

- 校对锚点：`lowcode-builder`。

