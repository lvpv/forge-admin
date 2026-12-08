# 业务对象（业务单元详情）

**ID**: `PAGE.app_center.object.objectCode`
**源码**:
- `forge-admin-ui/src/views/app-center/object.[objectCode].vue`
- `ReadinessPanel` / `ObjectRelationPanel` / `BusinessBindingPanel`
- 嵌入 `BusinessObjectDesignerPage`；`BusinessObjectEditorDrawer`
**模式/壳**: `PATTERN.custom` · 用户壳

## 1. 信息架构与结构树

```text
.object-detail-page (pad 20; bg --bg-secondary)          ← 页滚动
├─ header.object-head (pad 16, r8, mb 16)
│  ├─ 返回业务域
│  ├─ object-title：48 图标盒 · 名 24 · 说明 · DictTag
│  └─ object-actions：设计/编辑/打开应用/就绪度/启停/删除/(高级)
├─ section.readiness-section → ReadinessPanel
├─ section.operation-guide
│  └─ .guide-steps ×4（设计→发布→运行…）可点
├─ section.runtime-panel
│  └─ n-alert + 设计/发布/运行/导入模板/导入/导出
└─ n-tabs.object-tabs (line)
   ├─ 关联数据 ObjectRelationPanel
   ├─ 能力配置 BusinessBindingPanel
   └─ [高级] 开发者信息 code 行
嵌入：DesignerPage；EditorDrawer；隐藏 file input（xlsx）
```

滚动：整页；就绪度可用「查看就绪度」`scrollIntoView`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页/头 | pad 20 / 头 16 r8 | `--bg-secondary/primary` |
| 图标盒 | 48×48；r8；`#eef6ff/#2563eb`；icon 24 | |
| h1 | 24px | |
| 操作行 | `mt:16`；gap 10；多按钮 wrap | |
| guide-steps | 4 列 gap 10 | ≤ 窄屏应堆叠（见媒体查询） |
| guide-step | pad 12；边 1；r8；grid `36px 1fr` | hover 边 `#93c5fd` + 轻阴影 |
| 步骤序号盒 | 36；r8；默认 `#eff6ff/#2563eb` | done `#dcfce7/#16a34a`；locked 灰 |
| 步骤标题/说明 | 13 / 12 | |
| 步骤态 em | 12/600；蓝/绿/灰 | |
| guide-head h2 | 16px | |
| runtime strong/p | 14 / 12 | |
| tabs 容器 | pad `8 16 16`；r8 | |
| 隐藏 file | `display:none` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 启停 Tag | DictTag | object.status |
| 步骤 done/locked/pending | `step-*` class + em 文案 | operationSteps 计算 |
| 运行可开 | 「打开应用」enabled | `runtimeInfo.canOpen` |
| 导入导出可点 | 按钮 enabled | `canUseImportExport` |
| 导入中/导出中 | button loading | template/import/export |
| runtime alert type | info/success/warning… | `runtimeStatusType` |
| 高级 Tab | 仅 `canAdvanced` | 权限 |
| 设计器嵌入 | 全屏/层叠 Designer | designerVisible |

## 4. 交互步骤

1. 进入 `/app-center/object/:objectCode` 拉对象、运行态、就绪度。
2. 「设计对象」嵌入设计器（默认 form 面板）；「编辑业务单元」开抽屉。
3. 交付路径四步点击：进设计/发布面板或运行。
4. 运行面板：设计/发布/运行；下载导入模板；选 xlsx 导入；导出。
5. Tabs：关联数据动作可回跳设计；能力配置绑 FLOW/REPORT 等。
6. 启停/删除确认；返回 `suiteCode` 业务域。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `ReadinessPanel` | `@action` → 设计修复 |
| `ObjectRelationPanel` | 关联 |
| `BusinessBindingPanel` | `target-type=OBJECT` |
| `BusinessObjectDesignerPage` | embedded props：code/id/suite/panel |
| `DictTag` | 启停 |

UI 字段：`objectName/description/status/objectCode/modelCode`；runtime：`canOpen/message/configKey/routePath`。

## 6. 空态 / Loading / 错误

- 就绪度/关联自管空态。
- 运行信息加载中文案「正在加载运行态信息」。
- 导入导出失败 message；文件类型限 xlsx/xls。

## 7. 响应式与暗色

- guide-steps 在小屏应变少列（源码含 placeholder-grid 等后续样式）；操作按钮自然换行。
- 步骤色含字面绿/蓝，暗色建议 token 化；容器走变量。

## 8. 跨库复刻清单

- [ ] 头操作全集 + 就绪度 + 四步交付路径 + 运行条 + Tabs
- [ ] 设计器嵌入与独立 object-designer 路由一致面板语义
- [ ] 导入导出与 canOpen 门控
- [ ] 可换 Tabs/Alert；不可丢「设计→发布→运行」主路径
- [ ] 无页面级营销大卡；表面边框即可
## 附录 · 交付路径与运行条

`operationSteps` 四步（设计对象 / 发布对象 / 运行应用 / …）`state` ∈ pending|done|locked，驱动 `step-*` 样式与 em 文案。运行条按钮：

- 设计 → `openDesigner('form')`
- 发布 → `openDesigner('publish')`
- 运行 → `openRuntime`（依赖 canOpen）
- 导入模板 / 导入 / 导出 → 受 `canUseImportExport` 与 loading 门控

开发者 Tab 只读展示 objectCode / modelCode / configKey / routePath。
## 验收检查点

- [ ] 四步交付路径状态色正确
- [ ] 就绪度滚动定位
- [ ] 运行条门控 canOpen/importExport
- [ ] 设计器嵌入可关回详情
- [ ] 高级 Tab 权限门控
- [ ] 返回业务域带 suiteCode
## 相关深稿

- [object-designer](./object-designer.md)
- [suite](./suite.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
