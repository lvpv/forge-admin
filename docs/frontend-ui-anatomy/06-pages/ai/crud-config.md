# CRUD 配置（遗留跳转）

**ID**: `PAGE.ai.crud_config`
**源码**: `forge-admin-ui/src/views/ai/crud-config.vue`
**模式/壳**: `PATTERN.custom` · 用户壳（遗留提示页）

## 1. 信息架构与结构树

```text
.legacy-config-page (pad 24)
└─ 说明卡片 / 空态引导
   文案提示本能力已迁移 → 指向 crud-generator / 新配置入口
   主按钮跳转
```

源码约 33 行，无 AiCrud；是退役说明壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 24px | `.legacy-config-page` |
| 说明区 | 居中或顶对齐卡片 | 页面内 |
| 主按钮 | primary | 跳转生成器 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 静态说明 | 无列表 | 进入即展示 |
| 跳转 | router.push | CTA |

## 4. 交互步骤

1. 进入看到遗留说明。
2. 点 CTA 去 `crud-generator`（或源码写明的目标）。
3. 无表单保存。

## 5. 子组件与数据依赖

无重型子组件；仅路由。影响 UI：文案/链接。

## 6. 空态 / Loading / 错误

整页即「空/说明」态；无 loading。

## 7. 响应式与暗色

pad 24 窄屏仍可读；暗色跟壳背景。

## 8. 跨库复刻清单

- [ ] 保留遗留说明而非假 CRUD
- [ ] CTA 指向现行生成器
- [ ] 勿再实现旧配置表


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[crud-config](./crud-config.md) ↔ `views/ai/crud-config.vue`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

- 校对锚点：`crud-config`。

