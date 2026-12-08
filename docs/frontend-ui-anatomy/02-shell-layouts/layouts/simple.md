# 简洁布局（SHELL.simple）

> 源码：`forge-admin-ui/src/layouts/simple/index.vue`  
> 侧栏：`sidebar/index.vue`

## 何时使用

桌面**无顶栏**：仅侧栏 + 内容，追求最高内容占比与最少 chrome。窄屏才出现迷你顶栏（菜单、标题、通知、紧凑工具）。

## 结构

```mermaid
flowchart LR
  S[aside.sidebar-simple → SideBar]
  subgraph M [article.main-content-simple]
    N[simple-mobile-nav 仅窄屏]
    C[content-simple slot]
  end
  S --- M
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 壳背景 | `--bg-tertiary`（fallback `#f8fafc`） |
| 侧栏 | `max(240px, var(--side-menu-width))`；右边框 |
| 折叠 | `--side-menu-collapsed-width` |
| 移动顶栏 | min-height **48px**，padding `0 8`；色跟随侧栏表面 |
| 内容 | padding 8；flush 去 padding |

外观编辑：`hasHeader=false`（simple/bento/empty）；说明「只有侧边导航，不需要配置顶栏」。

## 交互

| 行为 | 说明 |
|------|------|
| 桌面 | 无 HeaderTools；账户/主题等由侧栏内或其它入口承担（见 SideBar 实现） |
| 窄屏 | `ResponsiveMenuToggle` + `MessageNotification` + `CompactLayoutTools` |
| 折叠 | `appStore.collapsed` |

## 动效

低；以静态分区为主。

## 源码锚点

- `layouts/simple/index.vue`
- `layouts/simple/sidebar/index.vue`
- `CompactLayoutTools.vue`、`ResponsiveMenuToggle.vue`

## 相关

- [bento](./bento.md) · [normal](./normal.md) · [外观](../../01-theme/shell-appearance.md)
