# FlowTaskCardList + FlowTaskDetailShell

**ID**: `COMP.flow-task-card-list` · `COMP.flow-task-detail-shell`  
**源码**:
- `forge-admin-ui/src/components/flow/FlowTaskCardList.vue`
- `forge-admin-ui/src/components/flow/FlowTaskDetailShell.vue`
- `forge-admin-ui/src/components/flow/FlowTaskDetailShell.css`
**模式/壳**: `PATTERN.task-card-list`；流程待办/已办/抄送等页

## 1. 信息架构与结构树

```text
FlowTaskCardList.section
├── #prepend?
├── toolbar
│   ├── titlebar（标题 | 共N / 已选+batch+#clear）
│   └── tools（search | #filters | 刷新）
├── spin
│   └── cards | empty(非loading) | loading-placeholder
│       article.task-card-item
│       ├── body: select? | tone icon | main(title/status/node/user/time)
│       └── actions 独占一行 (#actions)
└── pagination?

FlowTaskDetailShell (Modal 或 inline div)
└── .flow-task-detail-shell (±fullscreen ±inline-panel)
    ├── header.approval-topbar (状态标+标题+优先级 | #toolbar + 关)
    └── .approval-detail-layout
        ├── main.approval-main  (#default 业务表单)
        └── aside.approval-aside
            ├── 记录头 + #record-action
            ├── 时间线 records
            └── #aside-extra
```

滚动：
- 列表：`.task-card-list` 自滚。
- 详情：shell `overflow:hidden`；main/aside 分区滚（CSS）。

## 2. 尺寸与样式 Token

### CardList

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 外框 | 白面板边框；`embedded` 去双边框 | `--border-light` |
| 工具栏 | 标题+计数；搜索输入 | — |
| 卡片 | 圆角边框；hover 轻抬/边色；selected 主色边 | — |
| unread | 额外强调（左边/点） | class `unread` |
| 类型图标 | 方色块；tone blue/green/amber/red/violet | preset todo/done/started/cc |
| 标题钮 | 可点；hover 主色 | — |
| 用户首字圆 | 小头像圆 | — |
| 操作行 | 与内容分行，免挤右 | — |

### DetailShell

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 壳 | `min(1420px, 100vw-40)`；圆角 12；影重 | fullscreen 近满屏 |
| inline | 无边/影；列 flex 满高 | — |
| topbar | h `64`；底边 `#edf2f7` | — |
| 状态圆标 | `22`；pending 琥珀 / success 绿 / error 红 / info 蓝 / default 灰 | — |
| 标题 | `18px` 700 ellipsis | — |
| 优先级 chip | pad `2 8`；圆角 5；`12px` 600 | — |
| 记录轨 | 动作色 success/error/warning/info | getActionClass |
| 用户头像 | UserAvatar size 24 | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spin；占位不闪 empty | prop |
| empty | n-empty small | !loading && items=[] |
| selected 卡 | selected class | selectable + keys |
| batch | 标题区换「已选 N」+ batch slot | selectedKeys |
| unread | unread class | unreadKey 字段真 |
| detail busy | 关钮 disabled；maskClosable false | busy |
| fullscreen | 近视口 | 默认 true |
| inline | 嵌入工作台右侧 | `inline` |

## 4. 交互步骤

### 列表
1. 搜 Enter → `search`；刷新钮 → `refresh`。
2. 点卡/标题 → `rowClick` 开详情。
3. 勾选批量；清空；`#actions` 行内办/看（stop 冒泡）。
4. 分页更新 page/pageSize。

### 详情
1. Modal：`update:show`；Esc/遮罩在 !busy 时可关。
2. 顶栏关钮；`#toolbar` 放通过/驳回等。
3. 左侧业务槽；右侧审批时间线（要点/签名）。

## 5. 子组件与数据依赖

CardList props：`title` `items` `loading` `pagination` `selectedKeys` `rowKey` `searchValue` `selectable` `showSearch` `showTime` `embedded` `unreadKey` `iconPreset` 及列标题文案 props。  

Slots：`prepend` `batch-actions` `filters` `icon` `title` `status` `node` `user` `time` `actions`。

DetailShell props：`show` `inline` `title` `subtitle` `statusText/Class/Icon` `priorityText/Class` `recordTitle` `records` `busy` `fullscreen`。  

Slots：`toolbar` `default` `record-action` `aside-extra`。  
子：`UserAvatar` `SignatureImage`。

## 6. 空态 / Loading / 错误

- 列表：loading 占位；空 `emptyText`。
- 详情记录空：aside `n-empty`「暂无审批记录」。
- 业务错误由页面消息处理。

## 7. 响应式与暗色

- 壳宽随 `100vw`；窄屏详情建议业务改 inline 或全屏。
- Token 边框/背景；部分顶栏底边硬编码浅色——换库迁 Token。

## 8. 跨库复刻清单

- [ ] 必须：工具条 + 色调图标卡 + 操作分行（`PATTERN.task-card-list`）
- [ ] 必须：loading 不闪空态
- [ ] 必须：详情顶栏状态标 + 主/侧双栏时间线
- [ ] 必须：busy 时禁止误关
- [ ] 可换：Modal 实现；图标预设映射
