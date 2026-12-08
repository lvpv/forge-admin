# 社交登录回调

**ID**: `PAGE.login.callback`
**源码**:
- `forge-admin-ui/src/views/login/callback.vue`
- `forge-admin-ui/src/views/login/api.js`
**模式/壳**: `PATTERN.custom` · `SHELL.empty`

## 1. 信息架构与结构树

```text
.callback-container (全屏居中, --bg-secondary)
└─ .callback-card (max-w 400；pad 2.5rem 2rem；白底圆角卡)
   ├─ .callback-icon 60×60
   │   loading: ai-icon:loader + spin
   │   success: check-circle #22C55E
   │   fail: x-circle #EF4444
   ├─ .callback-title 1.25rem / 600
   └─ .callback-desc 0.875rem --text-secondary
```

无导航、无侧栏；路由 query 携带 `code` / `state` / provider。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 容器 | width 100%；min-h 100vh；flex 居中 | `.callback-container` |
| 卡 | max-w `400px`；pad `2.5rem 2rem`；圆角约 12；阴影轻 | `.callback-card` |
| 图标盒 | 60×60；字号 2rem；mb ~1rem | `.callback-icon` |
| 成功色 | `#22C55E` | inline |
| 失败色 | `#EF4444` | inline |
| 标题 | 1.25rem / 600；mb 0.5rem | `.callback-title` |
| 描述 | 0.875rem；`--text-secondary` | `.callback-desc` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spinner +「正在处理授权...」 | mount 初始 |
| success | 绿勾 + 成功文案 → 跳转系统 | ticket 兑换成功 |
| fail | 红叉 + 错误 detail | code≠200 / 异常 |
| Gitee 社区失败 | 特定文案分支 | `presentGiteeCommunityFailure` |
| 租户映射 | 读 `login_social_tenant_map` | 多租户社交回跳 |

## 4. 交互步骤

1. 第三方 OAuth 回跳 `/login/callback?...`。
2. 读 query → `api.socialCallback`；必要时密钥交换 `initKeyExchange`。
3. 成功：写 auth / user / permission / tenant store → `applyTenantConfig` → 路由进系统。
4. 失败：卡内展示错误；用户可手动回 `/login`（无自动重试按钮，依赖浏览器返回）。
5. 无快捷键；无 Modal。

## 5. 子组件与数据依赖

| 依赖 | UI 相关 |
|------|---------|
| `api.socialCallback` | ticket / token |
| `useAuthStore` / `useUserStore` / `usePermissionStore` / `useTenantStore` / `useAppStore` | 登录态落地 |
| `lStorage` | `login_selected_tenant_id`、`login_social_tenant_map` |
| `VITE_USER_CLIENT` | 默认 `pc` |

影响 UI：`loading` / `success` / `message` / `detailMessage`。

## 6. 空态 / Loading / 错误

- 无列表空态；全程单卡。
- Loading：图标 spin +「请稍候...」。
- 错误：红叉 + msg；社区 Gitee 特殊失败文案。
- 不套 SystemPageLayout。

## 7. 响应式与暗色

- 窄屏：卡 `max-width:400` 自然收缩，pad 保持。
- 暗色：容器跟 `--bg-secondary`；卡面跟 `--bg-primary` / 边框 token（与登录页一致）。

## 8. 跨库复刻清单

- [ ] 全屏居中单卡（max 400）三态图标
- [ ] 成功绿 `#22C55E` / 失败红 `#EF4444`
- [ ] 成功后写多 store 再跳转，禁止半登录进壳
- [ ] 可替换：图标库；卡片控件
- [ ] 不可丢：空壳、租户映射键、社交 ticket 兑换链路
## 附录：回跳参数与文案

| query / 存储 | 用途 |
|--------------|------|
| `code` / `state` | OAuth 回传 |
| `login_selected_tenant_id` | 登录前选中租户 |
| `login_social_tenant_map` | provider→租户映射 |
| `VITE_USER_CLIENT` | 默认 `pc`，影响客户端标识 |

成功文案示例：「授权成功，正在进入系统…」；失败保留服务端 `msg`。卡内**不**放「返回登录」主按钮（避免与自动跳转竞态）；用户可浏览器后退。

图标语义：loading 旋转暗示不可点；success/fail 静态。容器背景与登录页同 `--bg-secondary`，保证跳转闪白最小。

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
10. **源码锚点**：`login-callback` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

