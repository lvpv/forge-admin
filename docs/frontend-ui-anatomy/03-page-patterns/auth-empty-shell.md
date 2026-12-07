# 鉴权与空壳页

**ID**: `PATTERN.auth-empty-shell`

登录、社交登录回调、403、404、MCP 授权等：同样走 `layout: 'empty'`，无业务导航 Chrome。

## 结构对照

| 页面 | 结构要点 |
|------|----------|
| 登录 | 左产品视觉 + 右登录表单（桌面）；小屏藏左栏、表单可竖滚 |
| OAuth 回调 | 居中状态/结果，短文案，完成后跳转 |
| 403 | `CommonPage`（无 header）+ Result + 插画 +「返回上一页/首页」 |
| 404 | 同上，主按钮回首页 |

```text
EmptyLayout
└─ Login | Callback | CommonPage(showHeader=false)
          └─ Result / 表单区
```

## 登录视觉约束（偏好对齐）

- 专业感来自信息架构与静态主视觉，**不是**持续扫光、流光边框、大模糊。
- 低端设备优先流畅；避免无业务价值的循环动画。
- 右侧登录区少堆「安全登录、租户隔离…」弱文案；少用英文装饰。
- 桌面：左视觉大、右表单相对紧凑；小屏：隐左栏。

## 尺寸

| 项 | 建议 |
|----|------|
| 403/404 插画宽 | 约 `360px` |
| Result | Naive `n-result` large/medium |
| 页面底 | `--bg-secondary` / CommonPage 浅灰底 |
| 主按钮 | 主题色；次按钮 ghost |

## 状态与交互

| 状态 | 行为 |
|------|------|
| 登录提交 | 按钮 loading；校验错误贴近字段 |
| 验证码/滑块 | 阻塞在控件内，非整页无意义动画 |
| 403 来源 | 若 `history.state.from === 'permission-guard'` 可提供返回 |
| 404 | `replace(homePath)` 回首页 |
| OAuth | 展示处理中 → 成功/失败 → 跳转业务页 |

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/layouts/empty/index.vue` | 空壳 |
| `forge-admin-ui/src/views/login/index.vue` + `loginPage.css` | 登录 |
| `forge-admin-ui/src/views/login/callback.vue` | 社交登录回调 |
| `forge-admin-ui/src/views/error-page/403.vue` | 无权限 |
| `forge-admin-ui/src/views/error-page/404.vue` | 未找到 |
| `forge-admin-ui/src/router/index.js` | 上述页 `layout: 'empty'` |
| `forge-admin-ui/src/components/common/CommonPage.vue` | 403/404 容器 |

## 跨库复刻清单

- [ ] 无侧栏/顶栏业务壳
- [ ] 登录双栏响应式；小屏单栏表单
- [ ] 错误页插画 + 明确主/次操作
- [ ] 动效克制，无持续装饰动画
- [ ] OAuth 回调有明确终态与跳转
