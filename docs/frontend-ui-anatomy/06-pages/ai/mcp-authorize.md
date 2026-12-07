# MCP 授权

**ID**: `PAGE.ai.mcp_authorize`
**源码**: `forge-admin-ui/src/views/ai/mcp-authorize.vue`
**模式/壳**: `PATTERN.custom` · `SHELL.empty`（独立授权页）

## 1. 信息架构与结构树

```text
.authorize-page  display grid；pad 24；居中
└─ main.authorize-panel width min(100%,560)；pad 28；圆角 10
   ├─ .panel-heading gap 14
   │   .security-mark 42×42 圆角 8 · Shield 24
   │   h1 20px + p 14
   └─ NSpin
      ├─ error：NAlert
      └─ requestInfo：
         客户端区（label 13 · strong 17 · client-id 12）
         详情行（身份/有效期）
         权限 ul（icon 17 + 文案 14）
         .security-note pad 12×14 圆角 6 字 12
         .panel-actions 拒绝/同意
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 24 | `.authorize-page` |
| 面板 | `min(100%,560)`；pad 28；圆角 10 | `.authorize-panel` |
| 盾标 | 42；圆角 8；图标 24 | `.security-mark` |
| 标题 | 20 | h1 |
| 客户端名 | 17 | strong |
| 权限行 | gap 8；字 14；icon 17 | li |
| 安全注 | pad `12 14`；圆角 6；字 12 | `.security-note` |
| ≤640 | 页 pad 16；面板 `22 18` | media |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spin | mount 拉请求 |
| error | alert | 缺参/失败 |
| ready | 详情+权限 | requestInfo |
| submitting | 同意 loading；拒 disabled | decide |

## 4. 交互步骤

1. 外部客户端带 OAuth query 打开本页。
2. `getMcpAuthorizationRequest` 展示客户端/身份/scopes。
3. 同意/拒绝 → `decideMcpAuthorization` → redirect。
4. 无侧栏；SHELL.empty。

## 5. 子组件与数据依赖

API：`capability-oauth`；query：`client_id/response_type/redirect_uri/resource/scope/code_challenge…`。  
`scopeLabel` 映射友好名。身份文案：`tenant / org`。

## 6. 空态 / Loading / 错误

无 request 时 error；loading 全面板。

## 7. 响应式与暗色

≤640 压缩 pad；暗色面板跟 `--bg-primary`。

## 8. 跨库复刻清单

- [ ] 空壳居中 560 面板
- [ ] 盾标+权限列表+双按钮
- [ ] 短期令牌说明文案
- [ ] 可替换图标；不可丢 OAuth query 契约


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[mcp-authorize](./mcp-authorize.md) ↔ `views/ai/mcp-authorize.vue`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

- 校对锚点：`mcp-authorize`。

