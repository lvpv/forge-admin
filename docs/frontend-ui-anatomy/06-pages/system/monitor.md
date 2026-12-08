# 服务监控

**ID**: `PAGE.system.monitor`
**源码**:
- `forge-admin-ui/src/views/system/monitor.vue`
**模式/壳**: `PATTERN.custom` + `PATTERN.dashboard-metrics`；用户壳

## 1. 信息架构与结构树

```text
.monitor-page (overflow:auto ← 页滚动；padding 12 10 16；圆角 16)
├─ .monitor-ambient（绝对铺满径向渐变氛围，pointer-events:none）
├─ header：42 图标 + 标题/副文 + round primary「刷新数据」
├─ .metrics-section（grid 4 列）
│   ├─ metric-card theme-cpu（核心/负载/使用率 + SVG 折线）
│   ├─ theme-memory（物理/JVM + progress）
│   ├─ theme-jvm
│   └─ theme-server
└─ 下部：磁盘/进程等区块（见源码后续 section）
```

`is-loading` 类挂在根；内容 `z-index:1` 压过 ambient。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 卡背景/边/影 | mix 白 78%；边 mix 白+`#dbe4f5`；影 `0 10px 30px` | `--monitor-card-*` |
| 指标卡 | min-h 236；padding `16/12`；圆角 18；blur 18 | |
| 头图标 | 42×42；圆角 12；字 20；渐变 `#4f8cff→#2563eb` | 影 primary 28% |
| 标题/副文 | 20/700 · 12 tertiary | |
| 刷新钮 | round 999；影 primary 28% | |
| 指标网格 | `repeat(4,1fr)`；gap 14 | 窄屏降列 |
| 装饰 art | `--monitor-art-size:40px` | 右上半透明 |
| CPU 曲线 | stroke `#3b82f6`；面积渐变 opacity 0.35→0 | SVG viewBox 200×48 |
| 使用率告警 | `getUsageClass` 着色 | 高占用强调 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | 根 `is-loading`；刷新钮 loading | `loadAllData` |
| 无数据 | 行内 `-` / `N/A` | 字段缺失 |
| 高占用 | strong 告警 class | 使用率阈值 |
| 图表 | path 随采样更新 | 定时/刷新 |

## 4. 交互步骤

1. 挂载拉 `systemInfo` 等；渲染四卡+下方明细。
2. 「刷新数据」重拉；loading 期 `aria-busy` 语义由按钮承担。
3. 只读页，无编辑弹层。

## 5. 子组件与数据依赖

- 纯页内 article + SVG；Naive `n-button`。
- 字段：`cpu.cores/systemLoadAverage/systemCpuLoad/processCpuLoad`；`memory.physical*`/`heap*`；JVM/服务器同理。

## 6. 空态 / Loading / 错误

- 无整页 Empty；缺省显示占位符。
- 请求失败 message；可再点刷新。

## 7. 响应式与暗色

- 指标网格在中小屏改为 2/1 列（见源码 `@media`）。
- 暗色需覆盖 ambient 与 `--monitor-card-bg`（页内若有 `.dark` 规则则跟随；否则半透明白卡在暗底上需主题变量）。
- 页允许自身滚动（与多数系统工作台不同）。

## 8. 跨库复刻清单

- [ ] 氛围底 + 四主题指标卡 + 刷新
- [ ] 使用率着色与迷你图装饰
- [ ] 可换图表库；保留只读运维信息架构
