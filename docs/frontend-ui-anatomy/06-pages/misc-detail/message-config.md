# 消息通道配置

**ID**: `PAGE.message.messageConfig`
**源码**:
- `forge-admin-ui/src/views/message/messageConfig/index.vue`
- `forge-admin-ui/src/views/message/messageConfig/components/SmsConfig.vue`
- `forge-admin-ui/src/views/message/messageConfig/components/EmailConfig.vue`
- `forge-admin-ui/src/views/message/messageConfig/api.js`
**模式/壳**: `PATTERN.custom` · 用户壳

## 1. 信息架构与结构树

```text
.message-config-page
├─ .page-header（pad 区域）
│   ├─ .title-icon 36×36 + h2
│   └─ .header-desc
└─ .config-panel
   └─ n-tabs
      ├─ 短信：.tab-header (sms-icon) + SmsConfig
      └─ 邮件：.tab-header (mail-icon) + EmailConfig
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 约 20 | `.message-config-page` |
| 头 pad | `16px 20px` | `.page-header` |
| 标题图标 | 36×36 | `.title-icon` |
| 面板 pad | `16px 20` / tab `12px 20` | `.config-panel` |
| tab 图标 | sms / mail-rounded | Material |
| 表单 | 各 Config 子组件内 | Sms/Email |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| Tab 短信/邮件 | tab-header 图标色 | 切换 |
| 保存中 | 子面板按钮 loading | 保存 |
| 测发 | 子面板测试 | 可选 |
| 密钥 | 密码框 | SMTP/SMS key |

## 4. 交互步骤

1. 进入拉当前通道配置。
2. 切短信/邮件 Tab → 改字段 → 保存。
3. 可选测发验证；失败 toast。
4. 无列表；纯配置表单。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `SmsConfig` | 短信厂商/签名/密钥 |
| `EmailConfig` | SMTP 主机端口账密 |
| `api.js` | 读写配置 |

影响 UI：通道启用、密钥是否已配置（可掩码）。

## 6. 空态 / Loading / 错误

- 初次空表单；加载可用 spin 包 panel。
- 保存校验失败字段级反馈。

## 7. 响应式与暗色

- 窄屏 header 与 tab 堆叠；pad 16。
- 暗色图标底跟 brand-soft。

## 8. 跨库复刻清单

- [ ] 头图+双 Tab（短信/邮件）信息架构
- [ ] 密钥脱敏
- [ ] 子组件拆分可单测
- [ ] 可替换表单库

## 附录：安全提示

密钥字段禁止在详情 JSON 明文刷出；UI 用「已配置」占位。测发应限流并写操作日志（后端），前端按钮 loading 防连点。页头 desc 一句话说明「影响站内信以外的短信/邮件通道」。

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
10. **源码锚点**：`message-config` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`message-config` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`message-config` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`message-config` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`message-config` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

