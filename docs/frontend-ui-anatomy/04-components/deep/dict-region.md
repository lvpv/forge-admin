# DictTag / DictSelect / RegionTreeSelect

**ID**: `COMP.dict-tag` · `COMP.dict-select` · `COMP.region-tree-select`  
**源码**:
- `forge-admin-ui/src/components/DictTag.vue`
- `forge-admin-ui/src/components/DictSelect.vue`
- `forge-admin-ui/src/components/RegionTreeSelect.vue`
**模式/壳**: 表列状态 / 表单字典 / 区划筛选与编辑；`STYLE.tag.soft`

## 1. 信息架构与结构树

```text
DictTag
├── 多值 text 拼接?  (shouldShowAsText)
├── 多值 n-tag 列表?
├── 单值纯文本?      (default 且未强制 type)
├── 单值 n-tag
└── loading「—」| fallback 原值

DictSelect
├── n-select (dict options)
├── FormQuickCreateTrigger?
└── FormQuickCreateHost?

RegionTreeSelect
└── n-tree-select (一次性 treeAll)
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| DictTag 默认 size | `small` | Naive Tag |
| Tag 语义 | success/warning/error/info/default ← `listClass` 或 prop `type` | `STYLE.tag.soft` + theme Tag |
| 多标签列表 | `.dict-tag-list` 并排 | — |
| DictSelect wrap | 可并排 quick-create 触发 | `.has-quick-create` |
| Region | 标准 tree-select；size medium 默认 | — |

Tag 色板源：`settings.js` → `naiveThemeOverrides.Tag` + `theme.css`。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading 字典 | 「—」 | getDictData 中 |
| 未命中 | 显示原始 value | 无匹配项 |
| default→文本 | 无彩 Tag，纯文字 | type 空且 default |
| multiple Tag | 多枚 Tag 或顿号文本 | value 数组/逗号 |
| Select loading | n-select loading | 拉字典 |
| quick-create | 旁路「+」开 Host | `quickCreate` 且未平台封锁 |
| 虚拟区划 | `*ALL` 节点 disabled | `virtualDisabled=true`（编辑） |
| 筛选可选 ALL | 虚拟可选 | `virtualDisabled=false` |

## 4. 交互步骤

1. **DictTag**：`options` 优先，否则 `dictType` 拉缓存；多选值拆分匹配。
2. **DictSelect**：选值 `update:value`；可选快捷新建字典项成功后刷新选项。
3. **RegionTreeSelect**：挂载 `GET /system/region/treeAll`（`dataRight`/`rootCode`）→ 转 label/value/key；变更 emit `update:modelValue`+`change`。

## 5. 子组件与数据依赖

| 组件 | Props 要点 |
|------|------------|
| DictTag | `options` `dictType` `value`/`dictValue` `type` `size` `round` `bordered` `closable` |
| DictSelect | `value` `dictType`(必填) `multiple` `clearable` `filterable` `disabled` `readonly` `quickCreate`… |
| RegionTreeSelect | `modelValue` `rootCode` `dataRight` `virtualDisabled` `filterable` `clearable` `disabled` `size` |

依赖：`getDictData` / `dictStore`；区划 `request`；QuickCreate 异步 Host 防 TDZ。

## 6. 空态 / Loading / 错误

- Tag loading 短横；失败留 fallback。
- Select 空选项 = 空下拉；Region 失败 console.error，options=[]。

## 7. 响应式与暗色

随 Naive 主题；无自有断点。虚拟 `ALL` 语义见 `docs/references/region-query.md`。

## 8. 跨库复刻清单

- [ ] 必须：字典 listClass → 软 Tag 语义色（`STYLE.tag.soft`）
- [ ] 必须：default 可降级纯文本，避免满屏灰 Tag
- [ ] 必须：区划编辑禁选 `*ALL`；筛选可选「本级+下级」
- [ ] 可换：Select/TreeSelect 控件
- [ ] 可换：快捷新建 Host
