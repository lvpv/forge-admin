# 页签工作台

**ID**: `PATTERN.tabs-workbench`

同一主对象下，用页签切换多个从属工作区（用户/岗位、成员/权限、配置分区等）。常与 `PATTERN.master-detail` 组合。

## 结构

```text
MasterDetailWorkspace
├─ aside：主对象（组织树 / 角色列表…）
└─ main
   ├─ Tabs（line / segment / card，见主题 Tag·Tabs 约定）
   └─ TabPane
      └─ AiCrudPage 或专用面板（满高，独立滚动）
```

典型：`/system/org` 右侧 `n-tabs type="line"` →「用户」「岗位」等，每 pane 内嵌 `AiCrudPage`。

## Tabs 视觉（DESIGN §2.1）

| 类型 | 规则 |
|------|------|
| `line` | 底部分隔 + 主色短下划线；选中只改字色与下划线，不铺实心底 |
| `segment` | 灰轨 + 白底选中胶囊；未选中无边框 |
| `card` | Tab 之间留缝，禁止左右边框叠成双线 |

## 尺寸与布局

| 项 | 约定 |
|----|------|
| Tab 导航 | `flex: none`，不进滚动 |
| Pane 内容 | `flex:1; min-height:0; overflow:hidden`，内部表体再滚 |
| 动画 | 可 `animated`，但系统 CRUD 忌持续动效；切换时长贴近 120–180ms |

## 交互

1. 切换页签保留主对象选中；各 pane 可独立分页与选中集。
2. 主按钮落在**当前 pane 工具栏**（如「添加用户」），不跨页签共用歧义按钮。
3. 无主对象时禁用依赖上下文的新增，并给出清晰 disabled 原因（tooltip）。
4. URL/本地状态可选记忆当前 tab（页面自管）。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/views/system/org.vue` | 左树 + 右 Tabs + AiCrud |
| `forge-admin-ui/src/views/system/role.vue` | 角色对象 + 右侧成员/权限工作区 |
| `forge-admin-ui/src/views/system/config-center.vue` | 配置类多页签 |
| `forge-admin-ui/src/styles/theme.css` / `settings.js` | Tag/Tabs 主题 |

## 跨库复刻清单

- [ ] Tab 导航固定，pane 内容区独立满高滚动
- [ ] 与主从布局组合时不破坏 aside 滚动
- [ ] line/segment/card 遵守无双线、无实心选中块（line）
- [ ] 每 pane 自带工具栏主按钮与空态
- [ ] 主对象未选时禁用上下文操作
