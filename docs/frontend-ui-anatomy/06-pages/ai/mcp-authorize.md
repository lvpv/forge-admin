# MCP 访问授权

**ID**: `PAGE.ai.mcp_authorize`  
**源码**: `forge-admin-ui/src/views/ai/mcp-authorize.vue`；API `api/ai/capability-oauth`  
**模式/壳**: `PATTERN.custom` · **`SHELL.empty`**（独立授权页，无后台 chrome）

## 1. 信息架构与结构树

```text
.authorize-page（居中铺底）
└─ main.authorize-panel
   ├─ .panel-heading：Shield 24 安全标 + h1「确认访问授权」+ 副文
   └─ NSpin
      ├─ NAlert.error? 
      └─ [requestInfo]
         ├─ .client-section：客户端名 + clientId
         ├─ .detail-section：当前身份 / 有效时间
         ├─ .scope-section：权限 ul + Check 17
         ├─ .security-note
         └─ .panel-actions：拒绝 | 同意授权 primary
```

滚动：短页通常无需；长 scope 列表在 panel 内。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 | pad 24（≤640→16）；居中 | — |
| panel | `min(100%,560)`；pad 28（窄 22×18）；圆角 **10** | — |
| 安全标盒 | 42×42；圆角 8 | `.security-mark` |
| 安全标 | NIcon 24 | ShieldCheckmark |
| section | pad `22 0` | client/scope |
| 权限勾 | NIcon 17 | — |
| 安全说明 | pad `12 14`；圆角 6 | `.security-note` |
| 主/次按钮 | primary loading / default | `.panel-actions` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | NSpin | onMounted 拉请求 |
| errorMessage | error Alert | 缺参/接口失败 |
| requestInfo | 正文各 section | getMcpAuthorizationRequest |
| submitting | 同意 loading；拒绝 disabled | decideMcpAuthorization |
| OAuth query | client_id/redirect_uri/scope/PKCE… | route.query |

## 4. 交互步骤

1. empty 壳打开；解析 query OAuth 参数。
2. 拉取授权请求详情（客户端、租户/组织、scopes、过期）。
3. 「同意授权」/「拒绝」→ `decideMcpAuthorization` → 按 redirect 回客户端。
4. 错误态只展示 Alert，无表单。

## 5. 子组件与数据依赖

- `getMcpAuthorizationRequest` / `decideMcpAuthorization`
- scopeLabel 映射展示文案
- identityText = 租户名 / 组织名

## 6. 空态 / Loading / 错误

无 request 且非 loading：被 error 或空 spin 覆盖。错误优先于正文。

## 7. 响应式与暗色

窄屏 panel 收缩；SHELL.empty 无侧栏。暗色走 Naive + 页面变量。

## 8. 跨库复刻清单

- [ ] 必须：empty 壳独立页；安全标 + 客户端 + scope 列表 + 双按钮
- [ ] 必须：PKCE/state 等 query 透传决策 API
- [ ] 可换：Icon 集 / Button
- [ ] Never：挂进带侧栏的业务壳造成「后台里授权」错觉
