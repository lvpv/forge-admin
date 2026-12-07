# LayoutSetting + AppearanceThemeEditor + ToggleTheme

**ID**: `COMP.layout-setting` · `COMP.appearance-theme-editor` · `COMP.toggle-theme`  
**源码**:
- `forge-admin-ui/src/components/common/LayoutSetting.vue`
- `forge-admin-ui/src/components/common/appearance/AppearanceThemeEditor.vue`
- `forge-admin-ui/src/components/common/appearance/LayoutPicker.vue`
- `forge-admin-ui/src/components/common/appearance/AppearanceRestoreActions.vue`
- `forge-admin-ui/src/components/common/appearance/TopMenuIndicatorControl.vue`
- `forge-admin-ui/src/components/common/ToggleTheme.vue`
**模式/壳**: 壳层 Chrome；会话级布局/配色预览

## 1. 信息架构与结构树

```text
LayoutSetting
├── tooltip 触发钮? (#layout-setting)  → appStore.appearanceOpen=true
└── n-drawer 右 (min(760px, 100vw-24))
    └── n-tabs type=line   ← STYLE.tabs.line
        ├── 布局 → LayoutPicker (v-model layout)
        └── 配色 → AppearanceThemeEditor
    ├── tip 说明条
    └── footer AppearanceRestoreActions

AppearanceThemeEditor
├── 预设色条按钮组
├── 基础色 ColorPicker 字段
├── 浅/深预览切换 + sample 迷你壳
├── TopMenuIndicatorControl?
└── collapse「高级自定义」

ToggleTheme
└── chrome-icon-button (sun/moon) → appStore.toggleDark()
```

滚动：Drawer `native-scrollbar=false`；内容随面板滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 入口钮 | `36×36`；圆角 6；边 `--border-light`；影轻 | hover 主色边/字 |
| 入口图标 | `18×18` lucide panels | — |
| Drawer | 右开 ≤760 | — |
| Tabs | **line**；pane pad-top 14 | `STYLE.tabs.line` |
| tip 条 | pad `10 12`；圆角 6；主色 8% 底 + 18% 边；`12px` | — |
| 预设钮 | 色块条 header/primary/side | active 态 |
| sample 预览 | 迷你顶栏+侧栏(+flyout)+内容 | 跟 layout |
| ToggleTheme | `chrome-icon-button`；可选 withLabel | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| drawer open | Pinia `appearanceOpen` | 入口 / 工作台顶栏 |
| showTrigger=false | 无浮钮（empty 壳仍可开） | prop |
| tab=layout/theme | 提示文案切换 | activeTab |
| preset active | 匹配当前导航色 | matchesPreset |
| previewDark | 仅 sample，不改全局 | 本地 ref |
| manualMode | 高级展开后显文字色字段 | navigation mode custom |
| isDark | sun↔moon | ToggleTheme |

## 4. 交互步骤

1. 开抽屉 → 选布局即时 `setLayout`（会话）。
2. 配色：点预设 / 改基础色 → 草稿主题；刷新仍回租户品牌色。
3. 预览浅/深只影响 sample；高级可独立配深色表面与手动文字色。
4. 底栏「恢复租户外观」回滚。
5. ToggleTheme 一键全局暗色，与抽屉预览独立。

## 5. 子组件与数据依赖

- LayoutSetting props：`showTrigger`（默认 true）。
- ThemeEditor：`layout`；`defineModel` 主题对象。
- 依赖：`useAppStore`、`navigation-theme` utils、`defaultThemeConfig`。
- 永久生效入口：租户管理（文档 tip 明示）。

## 6. 空态 / Loading / 错误

N/A；`layout=empty` 时隐藏 sample/高级预览块，保留恢复。

## 7. 响应式与暗色

- Drawer 宽随视口。
- 全局暗色由 ToggleTheme / 系统类；编辑器内 previewDark 局部。

## 8. 跨库复刻清单

- [ ] 必须：右抽屉「布局 | 配色」线页签
- [ ] 必须：会话级预览 vs 租户永久配置分离 + 恢复
- [ ] 必须：迷你壳预览跟 12 落地布局差异（含 side-flyout）
- [ ] 可换：ColorPicker / Tabs 控件
- [ ] 可换：入口按钮位置（工作台顶栏共用状态）
