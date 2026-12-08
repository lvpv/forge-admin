# 登录

**ID**: `PAGE.login`
**源码**:
- `forge-admin-ui/src/views/login/index.vue`
- `forge-admin-ui/src/views/login/loginPage.css`
- `forge-admin-ui/src/views/login/loginTheme.js`
- `forge-admin-ui/src/views/login/composables/useLoginPage.js` (+ part1)
- `forge-admin-ui/src/views/login/components/LoginBrandPanel.vue`
- `forge-admin-ui/src/views/login/api.js`
**模式/壳**: `PATTERN.auth-empty` · `SHELL.empty`

## 1. 信息架构与结构树

```text
.login-container (min-h 100dvh, --bg-secondary)          ← 全屏滚动容器
├─ .login-bg-animated（当前 display:none，少动效护栏）
└─ .login-card  CSS grid 55% | 45%（≥960px）
   ├─ LoginBrandPanel（左：品牌主视觉 / 能力矩阵）
   └─ .login-form-wrapper（右：点阵底）
      ├─ .login-support-link 绝对定位 top/right 32
      ├─ .mobile-brand（<960 显示）
      └─ .login-form max-width 360
         ├─ .form-header：欢迎登录 26px / 副标题 13px
         ├─ 用户名 · 密码（large + 前缀图标 17px）
         ├─ 验证码区（graphical | slider | sms；可与群二维码 Tab）
         ├─ .form-options：记住我 / 找回密码
         ├─ .login-button 圆角 6 · 14px
         ├─ .login-trust-strip 11px
         └─ 可选社交登录分隔
Support Modal（联系管理员）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 容器 | min-height `100dvh`；`--bg-secondary` | `.login-container` |
| 栅格 | 左 55% / 右 45%；≥960 两列 | `.login-card` |
| 表单区 pad | `96px 40px 80px` | 点阵 `radial 0.7px / 20px` + `--bg-secondary` |
| 表单宽 | max `360px` | `.login-form` |
| 标题 | 26px / 600；letter-spacing 1px | `.form-title` |
| 副标题 | 13px；`--text-tertiary` | `.form-subtitle` |
| label | 12px / 500；mb 8；`--text-secondary` | `.form-label` |
| 组间距 | mb 20 | `.form-group` |
| 输入字号 | 14px；前缀图标 17px `--text-tertiary` | `.modern-input` |
| 验证码图 | 宽 110；圆角 6；边 `--border-light` | `.captcha-image` |
| Tab | pad `8px 0`；字 13；active 底边 primary | `.captcha-tab-btn` |
| 滑块触发 | min-h 40；pad `0 12`；圆角 6 | `.slider-verify-trigger` |
| 短信按钮 | min-w 108 | `.sms-button` |
| 登录钮 | 圆角 6；字 14；icon 16；content gap 10 | `.login-button` |
| 支持链 | 12px；top/right 32 | `.login-support-link` |
| 信任条 | gap 16；字 11；icon 13 | `.login-trust-strip` |
| 主题覆盖 | `loginThemeOverrides` | Naive 局部主题 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 登录中 | 主按钮 loading | `handleLogin` |
| 验证码类型 | graphical / slider / sms 切换块 | 租户/系统配置 |
| captcha Tab | default / group 二维码 | Tab 点击 |
| 找回密码 | 标题改「找回密码」；展示通道表单 | `showResetForm` |
| logo 失败 | 回退默认品牌图 | `LoginBrandPanel` onerror |
| 社交登录 | 分隔线 + 图标入口 | 配置开启时 |
| 动效关闭 | `.login-bg-animated` 隐藏 | 默认 / `prefers-reduced-motion` |

## 4. 交互步骤

1. 进入 `/login`：拉租户/验证码配置；左品牌、右表单就绪。
2. 输入账号密码；Enter 提交等同点击登录。
3. 按配置完成图形码 / 滑块 / 短信码；可切「群二维码」Tab。
4. 成功：写 token → 进系统；失败：`$message` toast，验证码可刷新。
5. 「忘记密码」切找回流程；「联系管理员」开 Support Modal。
6. 社交入口（若开）跳第三方，回跳见 `PAGE.login.callback`。
7. 无全局快捷键；遮罩关闭随 Modal 默认。

## 5. 子组件与数据依赖

| 组件/模块 | 职责 / UI 相关 |
|-----------|----------------|
| `LoginBrandPanel` | 左栏品牌轮播/静态主视觉 |
| `useLoginPage` | 表单态、验证码、登录/重置提交 |
| `loginTheme.js` | Naive 主题 overrides |
| `api.js` | 登录、验证码、社交、重置 |
| 存储键 | `login_selected_tenant_id` 等 |

影响 UI：`captchaType`、租户列表、`showResetForm`、社交开关。

## 6. 空态 / Loading / 错误

- 认证页无列表空态；配置缺验证码时隐藏对应块。
- 登录/发短信按钮 loading。
- 错误走 toast；图形码加载失败显示「加载中/重试」12px 文案。
- 禁止整页白卡套壳（`SHELL.empty`）。

## 7. 响应式与暗色

- `≤959`：单列，藏左品牌，示 `.mobile-brand`；表单可竖滚。
- 矮屏（max-height 740/720/600/520）：压缩品牌区与表单上下间距。
- `.dark`：容器/表单底/点阵对比度覆盖；输入与按钮跟主题 token。

## 8. 跨库复刻清单

- [ ] 保留 55/45 品牌+表单与 max 360 表单宽
- [ ] 点阵底 + pad `96/40/80`；标题 26 / label 12
- [ ] 验证码三态 + 可选群二维码 Tab
- [ ] 少动效默认；`prefers-reduced-motion` 护栏
- [ ] 可替换：Naive Input/Button → 其他库；品牌图资源
- [ ] 不可丢：空壳无侧栏；社交回调独立页；信任条与支持链位置
