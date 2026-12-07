# 导出列配置

**ID**: `PAGE.system.excel_column_config`
**源码**:
- `forge-admin-ui/src/views/system/excel-column-config.vue`
**模式/壳**: `PATTERN.custom`（整表列编辑器，常由导出配置页钻入）；用户壳

## 1. 信息架构与结构树

```text
.excel-column-config
├─ header.column-toolbar
│   ├─ identity：columns-3 图标 +「设置 Excel 中显示的列」
│   │   副文：方案名 · 类型 · 共 N 列（顺序=文件列序）
│   └─ actions：添加一列 · 保存全部更改(primary) · 关闭
├─ .column-state（role=status；is-dirty 切换文案/图标）
└─ .column-table-wrap
    └─ NDataTable medium；scroll-x 760；max-height 520；无分页
       empty：「还没有设置文件列」+「添加第一列」
└─ NModal 添加/编辑列（min(680px,94vw)；禁遮罩/禁 Esc）
    └─ 表单 top：列类型 TEXT/IMAGE · 表头 · 字段 · 列宽…
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 表 | scroll-x 760；max-height 520；medium | |
| 编辑弹 | `min(680px, 94vw)` | mask/esc 关闭均禁 |
| 脏状态条 | `.column-state.is-dirty`；alert/check 图标 | 文案见交互 |
| 工具钮 | size small | 保存需 dirty |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | 表 loading；添加/保存 disabled | 拉列 |
| dirty | state 警告文案；保存可点 | 增删改列序 |
| clean | 「当前列设置已保存」 | 保存成功/初载 |
| saving | 主按钮 loading | `handleSave` |
| 编辑弹 | 添加 vs 编辑标题 | index≥0 |

## 4. 交互步骤

1. 进入显示当前方案列；顺序即导出文件列序。
2. 「添加一列」/行编辑 → Modal（TEXT/IMAGE、表头、字段、宽度）。
3. 改动后 dirty；「保存全部更改」持久化后业务页才生效。
4. 「关闭」走 `requestClose`（脏时通常确认）。
5. 空表 CTA「添加第一列」。

## 5. 子组件与数据依赖

- 无 AiCrud；自研表+Modal。
- 字段：`columnType`/`columnName`/`fieldName`/`width` 等；`configName`/`configTypeLabel` 仅展示。

## 6. 空态 / Loading / 错误

Empty + 添加第一列；校验 message；保存失败保留 dirty。

## 7. 响应式与暗色

弹宽随 vw；表可横滚；色走 token。

## 8. 跨库复刻清单

- [ ] 工具栏身份 + 脏状态 + 整表保存
- [ ] 列序即文件序；TEXT/IMAGE 双类型
- [ ] Modal 禁误关（mask/esc）
