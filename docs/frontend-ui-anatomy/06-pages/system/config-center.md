# 配置中心

**ID**: `PAGE.system.config_center`
**源码**:
- `forge-admin-ui/src/views/system/config-center.vue`
**模式/壳**: `PATTERN.custom`（集中配置表单，非 AiCrud）；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.config-center-page (padding 20; column; height 100%)
├─ .page-header（固定卡，mb 16）
│   ├─ 左：36 图标 +「统一配置中心」+ 副文案
│   └─ 右：「刷新配置」·「保存全部」(primary, saveAllLoading)
└─ .config-panel（flex 1；overflow-y:auto ← 主滚动）
    └─ n-tabs line animated
        ├─ login     登录配置（RSA/验证码/注册/记住我/Gitee…）
        ├─ watermark 水印
        ├─ security  安全
        ├─ crypto    加解密/传输
        ├─ auth      认证相关
        └─ log       日志
            各 pane：
            .config-section
              ├─ .section-header（标题+说明）
              └─ .config-group+
                   ├─ .group-title
                   └─ .config-grid → .config-item（label/help + switch/select/input）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 padding | 20px | |
| 头卡 | padding `16px 20px`；圆角 12；阴影 `0 1px 4px rgba(15,23,42,.04)` | `--bg-primary` |
| 标题图标 | 36×36；圆角 8；字 18 白 | 渐变 `#6366f1→#4f46e5` |
| 标题 | 18/700 | `--text-primary` |
| 副文 | 12 | `--text-secondary` |
| 面板卡 | 同头阴影/圆角；padding `16px 20px`；纵向滚 | |
| Tab 图标 | 16；secondary | |
| Tab 状态徽 | padding `2px 8px`；圆角 6；字 11/600 | active `#dcfce7/#15803d`；inactive `#fee2e2/#b91c1c` |
| section | padding `20px 0` | |
| 控件 | Switch / DictSelect / InputNumber 等 | `.config-select` `.config-input` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| Tab 激活 | line tabs | `activeTab` |
| 保存中 | 「保存全部」loading | `saveAllConfig` |
| 刷新 | 重拉各表单模型 | `handleRefreshConfig` |
| 项开关 | n-switch 即时改本地 model | 用户切换；需保存才持久 |
| 帮助文案 | `.config-help` 灰字 | 关键项旁常驻 |

## 4. 交互步骤

1. 进入拉全量配置填入 `configForms.*`。
2. 切 Tab 浏览分组；改 Switch/字典/数字等。
3. 「保存全部」提交；成功 message。
4. 「刷新配置」丢弃未保存改动并重载。
5. 部分项含 `quick-create` 字典（如验证码类型）。

## 5. 子组件与数据依赖

- `DictSelect`、`AuthImage`（若品牌/图类配置）、Naive 表单控件。
- 无 AiCrud；按域对象 `configForms.login|watermark|security|crypto|auth|log`。
- UI 关键字段：各开关布尔、天数、字典值、密钥/端点类字符串（展示时注意脱敏）。

## 6. 空态 / Loading / 错误

- 初次加载可用按钮/局部状态；保存失败 message 保留编辑。
- 无表级 empty；配置项始终渲染。

## 7. 响应式与暗色

- 窄屏头右按钮可换行；grid 在小屏变单列（见源码 media，若有）。
- 卡面 `--bg-primary`；暗色阴影仍轻；状态徽亮色字需在暗色下仍可读（源码徽为固定浅绿/浅红）。

## 8. 跨库复刻清单

- [ ] 顶「刷新 + 保存全部」+ 多 Tab 分组表单
- [ ] 项=标签(+help)+控件；非 CRUD 表
- [ ] 圆角 12 双卡布局可换视觉，不可丢集中保存语义
- [ ] 注意本页自带 padding（与纯 AiCrud 系统页不同）
