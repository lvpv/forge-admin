# 业务流程设计页

**ID**: `PAGE.app_center.business_process.processId`
**源码**:
- `forge-admin-ui/src/views/app-center/business-process.[processId].vue`
- `forge-admin-ui/src/components/business-process-designer/BusinessProcessDesigner.vue`
- 详见设计师解剖：`docs/frontend-ui-anatomy/07-designers/`（若有 business-process 深稿）
**模式/壳**: `PATTERN.designer-shell` · `SHELL.empty`；支持 `embedded` 嵌入

## 1. 信息架构与结构树

```text
.process-designer-page (flex column; min-h 100vh; overflow:hidden; bg --body-color)
│  .process-designer-embedded → min-h 0; height 100%
├─ header.process-page-header (min-h 52; pad 6 16; grid auto|1fr|auto)
│  ├─ back-button「返回业务流程」/ embedded「关闭」
│  ├─ identity：过程名 strong 15 · code/meta 11
│  └─ boundary：应用边界说明（≤900 隐藏）
└─ main.process-page-main (flex 1; min-h 0; pad 12)     ← 设计器占满
   ├─ [loading] .page-loading spin+文案
   ├─ [error] Result + 返回
   └─ BusinessProcessDesigner (h calc(100vh - 72); min-h 620)
      阶段/节点画布 + 属性（设计师内部滚动）
└─ [可选] embedded-flow-designer-modal 98vw×96vh 套第二层设计器
```

滚动：页不滚；**设计器内部**画布/属性自滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页底 | `--body-color/#f5f6f8` | |
| 顶栏 | min-h 52；pad `6 16`；底边；轻阴影 | `--card-color/#fff` |
| 返回钮 | min-h 34；pad `0 10`；边 r6；字 13 | hover primary 边/字 |
| 名 | 15 ellipsis | `--text-color-1/#0f172a` |
| meta/boundary | 11；boundary max-w 360；左分隔 | `--text-color-3/#64748b` |
| 主区 pad | 12 | |
| 设计器高 | `100vh - 72`；min 620；轻阴影 | embedded：`100% - 10`；min 0 |
| 加载区 | min-h `100vh - 90`；字 13 | embedded min 200 |
| 嵌套 Modal | 98vw max 1920；高 96vh；壳 r8 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| embedded | 矮顶栏语义「关闭」；高度吃父 | props.embedded |
| loading | page-loading | 拉过程定义 |
| 不存在 | Result | load 失败 |
| dirty/saving | 设计器顶栏/自动保存（组件内） | 编辑 |
| returnTo | 返回应用工作台/runtime | query.returnTo 本地路径 |
| 嵌套流程设计 | 大 Modal | 打开子流程等 |

## 4. 交互步骤

1. 路由 `/app-center/business-process/:processId`（常带 `applicationCode` `returnTo`）。
2. 加载过程 → 渲染 BusinessProcessDesigner。
3. 编排节点；保存/自动保存；业务向导优先生效（偏好：少暴露 SPEL）。
4. 返回：优先 `returnTo`，否则回应用过程上下文；embedded emit 关闭。
5. 需要时打开嵌入式 flow designer Modal。

## 5. 子组件与数据依赖

| 项 | 说明 |
|----|------|
| `BusinessProcessDesigner` | 核心画布；props 随页注入 process |
| props | `embedded` `processId` |
| query | `applicationCode` `returnTo` |

影响 UI：过程名、编码、应用边界文案、是否可开。

## 6. 空态 / Loading / 错误

- 加载中心提示；错误 Result + 返回按钮。
- 设计器内空画布由组件处理。
- 脏离开检查在设计器/路由守卫层（复刻需保留）。

## 7. 响应式与暗色

- ≤900 藏 boundary；顶栏改两列。
- embedded 吃满父；Modal 近全屏。
- 色用 `--text-color-*` / `--border-color`；可跟 Naive 暗色。

## 8. 跨库复刻清单

- [ ] empty 顶栏 identity + 满高设计器
- [ ] embedded / returnTo / 嵌套 Modal 三种宿主
- [ ] min-height 620 桌面底线；embedded 取消硬高
- [ ] 业务配置优先，表达式进高级
- [ ] 细节面板见 DESIGNER.business-process
## 附录 · 返回与嵌入

- 非嵌入：`returnTo` 若为站内路径则 `router.push`，否则回应用过程上下文
- 嵌入：返回按钮文案「关闭」，由父级卸载；设计器高度 `calc(100% - 10px)`
- 嵌套 Modal：`embedded-flow-designer-modal` 近全屏，用于子流程等第二层编辑

自动保存与脏离开以 `BusinessProcessDesigner` 为准；本页负责宿主尺寸与返回语义。
## 验收检查点

- [ ] 顶栏显示过程名；长名 ellipsis
- [ ] 设计器高度 ≥620（桌面独立页）
- [ ] embedded 时高度吃父、按钮为「关闭」
- [ ] returnTo 回原应用工作台路径
- [ ] ≤900 隐藏 boundary 文案
- [ ] 加载失败 Result 可返回
- [ ] 嵌套 Modal 近全屏可关
## 相关深稿

- [application-runtime](./application-runtime.md)
- [application](./application.md)
- [trigger](./trigger.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

- 对照范文 `06-pages/system/user.md` 补齐缺行 Token/状态后再换库。

> DESIGN：页面根不叠白卡/大 padding；可滚动 flex 子项须 `min-height:0`。
