# 消息业务类型

**ID**: `PAGE.message.biz_type`
**源码**:
- `forge-admin-ui/src/views/message/biz-type.vue`
- `forge-admin-ui/src/views/message/biz-type-usage.js`
**模式/壳**: `PATTERN.master-detail` · 用户壳

## 1. 信息架构与结构树

```text
.biz-type-page
└─ MasterDetailWorkspace aside-width=260
   ├─ #aside .biz-aside
   │   ├─ .biz-aside-head（标题 + 新增）
   │   └─ n-spin > n-scrollbar.biz-aside-scroll     ← 滚动容器
   │        └─ .biz-item（active / 名称 / meta 启用态）
   └─ .biz-main
      ├─ 有选中：.biz-main-head + actions（保存/删…）
      │   └─ n-tabs.biz-tabs line small
      │      ├─ 配置：n-scrollbar.biz-pane-scroll + .biz-form
      │      │    字段 hint · 跳转预览行 preview-row（select 180）
      │      └─ 用法：.usage-panel · scenario-list · code-block
      └─ 未选中：.biz-empty
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | 260 | MasterDetail |
| aside 内边 | pad 约 10 | `.biz-aside` |
| 列表项 | 全宽；active 高亮 | `.biz-item` |
| 启用标 | `is-on` / `is-off` | meta em |
| Tab | line · small | n-tabs |
| 预览 select | width 180 | inline |
| 代码块 | code-head + 可复制 | `.code-block` |
| 场景卡 | `.scenario` + `current` | usage |
| 表单 hint | 次要说明 | `.field-hint` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表加载 | aside spin | `listLoading` |
| 选中 | item.active | 点击 |
| 空主区 | biz-empty | 无选中 |
| 启用 | meta is-on/off | 字段 |
| 场景 current | scenario.current | jumpPreset |
| 保存中 | 主按钮 loading | 保存 |

## 4. 交互步骤

1. 进入拉业务类型列表；默认可选首项。
2. 左栏点选 → 右栏表单；Tab「用法」看 scenario 与示例代码。
3. 改跳转预设 → preview-row 文案更新。
4. 新增：头按钮清空表单；保存校验编码唯一。
5. 删除确认；MasterDetail 窄屏堆叠。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `MasterDetailWorkspace` | 260 |
| `IconSelector` | 图标字段 |
| `biz-type-usage.js` | 用法文案/场景 |

影响 UI：`bizName`/`bizCode`/`enabled`/`jumpPreset`。

## 6. 空态 / Loading / 错误

- 左空 / 右 empty；spin 局部。
- 保存错误 toast；代码块复制失败提示。

## 7. 响应式与暗色

- ≤960 MasterDetail 上下堆叠；pane-scroll 独立滚。
- 暗色：active 项与 code-block 底跟 token。

## 8. 跨库复刻清单

- [ ] 左列表 260 + 右 Tab（配置/用法）
- [ ] 用法区 scenario + code-block
- [ ] 跳转预览 select 180
- [ ] 可替换控件；不可丢 enabled 标记与 hint

## 附录：编码与跳转预览

业务编码一经使用勿随意改；UI 上对已有编码可只读。preview-row 把「预设 → 实际跳转文案」即时反馈，避免用户保存后才在站内信踩坑。usage Tab 的 current 场景高亮必须跟表单 `jumpPreset` 双向一致。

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
10. **源码锚点**：`message-biz-type` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

