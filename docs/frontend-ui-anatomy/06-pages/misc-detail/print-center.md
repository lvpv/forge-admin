# 打印中心

**ID**: `PAGE.print`
**源码**:
- `forge-admin-ui/src/views/print/index.vue`
- `forge-admin-ui/src/components/print/center/PrintCenterWorkspace.vue`
- `forge-admin-ui/src/components/print/center/PrintSourceList.vue`
- `forge-admin-ui/src/components/print/center/PrintSourceForm.vue`
- `forge-admin-ui/src/components/print/management/PrintTemplateList.vue`
- `forge-admin-ui/src/components/print/management/printRouteContext.js`
**模式/壳**: `PATTERN.master-detail` · 用户壳

## 1. 信息架构与结构树

```text
views/print/index.vue
├─ 若 query.applicationId 合法 → PrintTemplateList（应用内嵌遗留）
└─ 否则 PrintCenterWorkspace.print-center-page
   └─ MasterDetailWorkspace aside-width=250
      ├─ #aside PrintSourceList（数据源列表）
      └─ .print-center-main
         └─ NSpin.detailLoading
            ├─ 空：引导选源
            └─ 有源：
               ├─ header.identity（图标 32 · 标题 · 动作：设置/启停/删）
               ├─ .print-center-guide
               ├─ .print-center-usage 可折叠（snippet + copy）
               └─ .print-center-pane → 模板列表/绑定区
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | 250 | MasterDetail |
| 主区头 pad | `14px 16px 8px` | workspace |
| 图标盒 | 32×32 grid 居中 | `__icon` |
| usage toggle | pad `8 12`；全宽 | `__toggle` |
| usage body | pad `0 12px 10`；code 区 | `__body` |
| 主内容底 pad | `0 16px 16` | pane |
| ≤720 | 动作区全宽 | media |
| 源类型图标 | database / braces | lucide |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 应用内嵌 | 仅 TemplateList | applicationId |
| 源选中 | 左列表 active；右详情 | 点源 |
| 详情加载 | main spin | detailLoading |
| usage 展开 | chevron up/down | toggle |
| 启停 | pause/play 图标 | status 0/1 |
| 可管理 | 设置/删显隐 | `canManageSource` |

## 4. 交互步骤

1. `/print` 无 applicationId → 中心工作台；有则遗留列表。
2. 左选数据源 → 右看指南/用法 snippet/模板。
3. 展开用法 → 复制代码；设置打开源表单。
4. 启停/删除源（权限）；进模板设计见 designer 路由。
5. 窄屏堆叠。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `PrintCenterWorkspace` | 连体壳 |
| `PrintSourceList/Form` | 源 CRUD |
| `PrintTemplateList` | 应用范围列表 |
| `printSourceFromQuery` | 路由上下文 |

影响 UI：`sourceType` DATASET/其它、`status`、usageSnippet。

## 6. 空态 / Loading / 错误

- 未选源：主区空引导；列表空。
- detailLoading spin；错误 store.error。

## 7. 响应式与暗色

- ≤720 头动作全宽；MasterDetail 窄屏堆叠。
- 暗色 code/snippet 底。

## 8. 跨库复刻清单

- [ ] applicationId 分支保留
- [ ] aside 250 + usage 折叠 snippet
- [ ] 权限控制启停/删
- [ ] 可替换列表；不可丢源类型图标语义

## 复刻备忘（补强）

以下条目与 §8 勾选清单互补，供换库时对照源码核对，避免只抄控件名。

1. **滚动容器**：标出页面哪一层 `overflow`（aside 列表 / 主 pane / 弹层 body），禁止双滚动条打架。
2. **主 CTA 位置**：新增/保存落在工具栏或主头，不在树/列表项上堆主色按钮。
3. **弹层宽度阶梯**：本页出现的宽度（见 §2）按「编辑 < 选表/预览 < 字段大弹」记忆，换库保持相对阶梯。
4. **字典与标签**：状态/类型列统一 DictTag 或等价；颜色勿写死业务语义外的装饰色。
5. **权限**：按钮 `v-hasPermi` / 资源码与行操作显隐一致；无权限时隐藏而非仅 disable（除非源码如此）。
6. **暗色**：选中态、代码块、hint 在 `.dark` 下仍有 4.5:1 对比；勿依赖浅色阴影分层。
7. **空态文案**：用业务句式（「暂无…」+ 下一步），不用插画堆砌。
8. **加载**：局部 spin；禁止整页 MasterDetail/AiCrud 外再套全局遮罩做普通刷新。
9. **错误**：toast + 表单校验；破坏性操作二次确认。
10. **源码锚点**：`print-center` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

