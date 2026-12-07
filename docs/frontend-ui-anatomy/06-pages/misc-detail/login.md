# 登录

**ID**: `PAGE.login`
**源码**: forge-admin-ui/src/views/login/index.vue；loginPage.css；loginTheme.js；components/LoginBrandPanel.vue
**模式/壳**: PATTERN.auth-empty · SHELL.empty

## 1. 信息架构与结构树
```text
login-container (min-h 100dvh, --bg-secondary)
├─ login-bg-animated（当前 display:none，少动效）
└─ login-card  grid 55% | 45%
   ├─ LoginBrandPanel（左：品牌轮播/能力矩阵静态主视觉）
   └─ login-form-wrapper（右：点阵底 + 表单）
      ├─ 右上「遇到问题？联系管理员」
      ├─ mobile-brand（<960 显示）
      └─ login-form max-w 360
         ├─ 标题「欢迎登录」26px / 副标题 13px
         ├─ 用户名/密码 large + 前缀图标
         ├─ 验证码（图形|滑块|短信；可与群二维码 Tab）
         ├─ 选项行 / 登录按钮
         ├─ 找回密码切换
         └─ login-trust-strip（精简信任信息）
Support Modal
```

## 2. 尺寸与样式 Token
| 元素 | 值 | Token |
|------|----|-------|
| 左:右 | 55% : 45% | ≥960px |
| 表单区 pad | `96px 40px 80px` | 点阵 `radial 0.7px / 20px` |
| 表单宽 | max 360px | |
| 标题 | 26px/600 letter-spacing 1px | |
| label | 12px/500，mb 8 | `--text-secondary` |
| 组间距 | mb 20 | |
| 支持链 | 12px，top/right 32 | |
| 动效 | 默认关闭持续动画 | `prefers-reduced-motion` 已护栏 |

## 3. 状态表
| 登录中 | 按钮 loading |
| 验证码类型 | graphical / slider / sms |
| captcha Tab | default / group 二维码 |
| showResetForm | 标题改「找回密码」 |
| logo error | 回退默认 |

## 4. 交互步骤
1. 输入账号密码（Enter 提交）。
2. 按配置完成验证码。
3. 登录成功进系统；失败 toast。
4. 可切找回密码；联系管理员开支持层。

## 5. 子组件与数据依赖
LoginBrandPanel；login API；租户/验证码配置；loginThemeOverrides。

## 6. 空态 / Loading / 错误
N/A（认证页）；配置缺失时隐藏验证码块。

## 7. 响应式与暗色
- ≤959：单列，藏左品牌，示 mobile-brand；表单可竖滚。
- 矮屏（max-height 740/720/600/520）：压缩品牌与表单间距。
- 暗色：`.dark` 覆盖容器/表单底。

## 8. 跨库复刻清单
- [ ] 桌面左大视觉右小表单；品牌不可弱于标题
- [ ] 低端少持续动效；专业感靠信息架构
- [ ] 右侧不堆弱价值安全口号
- [ ] 控件可换，双栏比例与密度保留
