# 字典数据

**ID**: `PAGE.system.dictData`  
**源码**:
- `forge-admin-ui/src/views/system/dictData.vue`（薄挂载）
- `forge-admin-ui/src/views/system/components/DictDataPanel.vue`
**模式/壳**: `PATTERN.aicrud-workbench` + 身份头；用户壳 + `SystemPageLayout`  
**复用**：字典类型抽屉亦可嵌 `DictDataPanel`（`showBack=false`）

## 1. 信息架构与结构树

```text
.dict-data-page (flex column; height:100%; gap:16; min-height:0)
├─ header.dict-data-header（固定；边框方卡；圆角 0）
│  ├─ button.dict-data-back?（showBack；高 32）
│  └─ .dict-data-identity
│     ├─ 图标盒 32（book-type）
│     └─ 标题「字典数据管理」+ 类型名
│        ├─ meta：类型编码 code + 复制
│        └─ empty：「未指定字典类型…」
└─ AiCrudPage (flex:1)
   api=/system/dict/data；lazy；modal 960；grid 24；label top；xGap16 yGap8
   ├─ toolbar-end：树模式「展开/折叠全部」
   ├─ toolbar-right-start：viewMode radio（列表/树）
   └─ 表体滚动；树模式关分页
```

滚动：仅 AiCrud 表体；头不滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页根 | flex 列；gap **16**；height 100% | — |
| header | pad `12 14`；边 1；**圆角 0** | `--bg-primary` / `--border-light` |
| 返回钮 | h 32；pad `0 10`；字 13/500；圆角 0 | hover 主色 35% 边 + 6% 底 |
| 返回 icon | 16 | — |
| 身份图标 | 32；主色 10% 底；icon 18 | `--primary-color` |
| 标题 | 15/600 lh 1.3 | `--text-primary` |
| 编辑弹 | **960px**；`system-edit-form`；size small | — |
| 列宽示例 | 标签/值/排序等约 100–172 | SystemTableCell / NTag |

方角（radius 0）是本页刻意系统方卡语言，勿改成大圆角。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无 dictType | empty 文案；列表受 publicParams 约束 | 直开路由未带类型 |
| 有类型 | meta code + 复制 | props / query |
| viewMode 列表/树 | radio；树：关分页 + 展开钮 | handleViewModeChange |
| expandAll | 树全展/折 | toggleExpandAll |
| showBack false | 无返回（抽屉态） | prop |
| CRUD loading/空 | AiCrud | 请求 |

`ROOT_PARENT_CODE=0`；提交/删除前后清字典缓存。

## 4. 交互步骤

1. 从字典类型进入（路由或抽屉）带 `dictType`/`dictName`。
2. 列表/树切换；树可展开全部。
3. 新增/编辑：详载；schema 含标签样式 `DICT_TAG_TYPE_OPTIONS` 等。
4. 复制类型编码；返回类型页或 `emit('close')`。
5. 成功提交后刷新并 `clearDictCache`。

## 5. 子组件与数据依赖

| 依赖 | 用途 |
|------|------|
| AiCrudPage | 主 CRUD |
| SystemTableCell / NTag | 列渲染 |
| `buildSystemEditCards` | 编辑分区卡 |
| `getDictData` / `clearDictCache` | 缓存 |
| props | `dictType` `dictName` `showBack` |

## 6. 空态 / Loading / 错误

无类型提示；表空/spin 走 AiCrud；复制失败 Message。

## 7. 响应式与暗色

头 title-row wrap；全 CSS 变量。暗色边/底随 token。

## 8. 跨库复刻清单

- [ ] 必须：身份头 + AiCrud；列表/树双模
- [ ] 必须：弹宽 960、方角头、类型编码复制
- [ ] 必须：抽屉可关返回钮
- [ ] 可换：表格实现
- [ ] Never：页面再外包白卡；头已自带边框
