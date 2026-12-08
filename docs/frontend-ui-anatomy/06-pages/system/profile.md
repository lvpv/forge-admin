# 个人中心

**ID**: `PAGE.system.profile`
**源码**:
- `forge-admin-ui/src/views/system/profile.vue`
**模式/壳**: `PATTERN.custom`；用户壳

## 1. 信息架构与结构树

```text
.profile-page (padding 16; overflow-y:auto ← 页滚动)
└─ .profile-layout (flex gap 16)
   ├─ .profile-left (width 320)
   │   └─ n-card.profile-info-card
   │       ├─ 头像 72 round + 上传遮罩/相机钮
   │       ├─ 显示名 + 编辑图标；ID
   │       ├─ info-list：用户名/手机/邮箱/部门/角色（脱敏）
   │       └─ 注册时间
   └─ .profile-right (flex 1, column gap 16)
       ├─ 安全设置卡：手机/邮箱/密码… 行（Tag 已绑/未绑 + 文本按钮）
       ├─ 第三方账号等卡（源码后续）
       └─ 各类 Modal（改资料/手机/邮箱/密码）
└─ 全屏头像裁剪层 .avatar-cropper-full（可见时盖住）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 左栏 | 320px 固定 | |
| 信息卡 | 圆角 12；主色 6% 混渐变底 | `--primary-color` / `--bg-primary` |
| 头像 | size 72；边 3px；影 `0 2px 8px` | 无图时 primary-500 字 28 |
| 上传遮罩 | inset 0；圆；字 12 白；底 `rgba(15,23,42,.68)` | blur 2 |
| 相机钮 | 右下角；hover 态 | `.avatar-edit-btn` |
| 安全行 | 左图标盒 + 标题/Tag/说明 + 右 text primary 按钮 | success/warning Tag |
| 裁剪层 | 全屏壳 + topbar + stage + 圆/方框 + 网格线 | shape 切换 class |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 上传中 | container wait；遮罩 spin「上传中」 | `avatarUploading` |
| 裁剪开 | 全屏 cropper | 选图后 |
| 绑定态 | success「已绑定」/ warning「未绑定」 | phone/email 有无 |
| 编辑资料/密 | Modal | 铅笔或安全行按钮 |

## 4. 交互步骤

1. 展示当前用户；点头像选 png/jpeg/webp → 裁剪 → 确认上传。
2. 点名旁编辑 → 改显示名等。
3. 安全手机/邮箱：绑定或修改（验证码流见 Modal）。
4. 改密码等其它安全项同列表。
5. 关闭 Modal 取消；成功刷新 store 展示。

## 5. 子组件与数据依赖

- `n-avatar`/`n-card`/`n-tag`/`AuthImage`（若用）；userStore 字段。
- 脱敏：`maskPhone`/`maskEmail`。
- 裁剪：本地 canvas/blob 再上传。

## 6. 空态 / Loading / 错误

- 部门/角色「暂无」；上传/提交 loading；失败 message。
- 无列表 empty。

## 7. 响应式与暗色

- 窄屏 layout 应折为上下（见源码 media）；左卡全宽。
- 信息卡注释明确：跟随主题表面，避免暗黑白底浅字。
- 裁剪全屏在移动端 stage 可拖。

## 8. 跨库复刻清单

- [ ] 左名片 320 + 右安全列表
- [ ] 头像上传含裁剪与 loading 遮罩
- [ ] 手机/邮箱脱敏与绑定 Tag
- [ ] 可换裁剪组件；保留安全项「改/绑」双文案
