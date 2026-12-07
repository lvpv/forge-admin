# 流程模型

**ID**: `PAGE.flow.model`
**源码**: forge-admin-ui/src/views/flow/model.vue；flowModel.css；components/FlowModelCard.vue；flowModelCard.css；FlowModelToolbar.vue
**模式/壳**: PATTERN.card-asset-grid · 用户壳

## 1. 信息架构与结构树
```text
flow-page
├─ FlowModelToolbar（名称/分类/状态/排序/新增）
└─ model-workbench
   ├─ model-list-context（共/匹配 N 个 + 排序提示）
   ├─ 局部 notice（查询失败 / 绑定失败可重试）
   ├─ model-list-body
   │  ├─ model-grid → FlowModelCard…
   │  ├─ skeleton×6
   │  ├─ n-result 错误
   │  └─ IllustratedEmpty
   └─ pagination-wrapper（12/24/48）
Modal：新增编辑（designerType 选择器）/ 详情等
```

## 2. 尺寸与样式 Token
| 元素 | 值 | Token/来源 |
|------|----|------------|
| 卡边框 | 1px | `--border-light` |
| 卡圆角 | 4px | |
| Hover | 边框主色 + `0 2px 8px / 4%`，160ms | `--primary-color` |
| Header pad | `16px 16px 12px` | |
| 图标盒 | 32×36 | WorkspaceIllustration |
| 标题 | 14px/500，lh 20 | `--text-primary` |
| 编码 | 11px mono | `--text-tertiary` |
| 状态 Tag | min-h 20，pad 0 6，r3，11px | designing/deployed/… |
| Footer | pad `8px 16px`，浅灰底 | |
| 排序态卡 | dashed 边框，grab | |
| 网格 | minmax≈300px 自适应 | flowModel.css |
| 编辑 Modal | `min(760px, 100vw-32px)` | |

## 3. 状态表
| 状态 | 视觉 | 触发 |
|------|------|------|
| designing/deployed/suspended/disabled | 色 Tag | 字典 flow_model_status |
| sortMode | 虚线卡可拖 | 工具栏排序 |
| busy / deploy-disabled | 操作锁定 | 进行中动作 |
| bindingLoadError | 警告 notice，列表仍可见 | 绑定 API 失败 |
| loadError | 顶 notice 或整页 result | 查询失败 |

## 4. 交互步骤
1. 筛选搜索；新增选审批/BPMN 设计器类型（编辑锁定类型）。
2. 卡「设计流程」进 design；「发布」部署；「运行记录」看实例。
3. 更多：编辑信息、版本等（下拉项带左图标）。
4. 排序：拖拽本页顺序→保存/取消。
5. 分页改 pageSize 触发重查。

## 5. 子组件与数据依赖
FlowModelToolbar、FlowModelCard、IllustratedEmpty、字典 publication_state；业务绑定摘要。

## 6. 空态 / Loading / 错误
空：IllustratedEmpty artwork=workflow + 新增/重置筛选；加载 skeleton 6 卡；错误 n-result。

## 7. 响应式与暗色
网格减列；Modal 全宽受限；暗色走 CSS 变量。

## 8. 跨库复刻清单
- [ ] 四段卡：Header/Tags/Body/Footer（DESIGN §10）
- [ ] 发布态以服务端为准
- [ ] 查询失败与绑定失败文案分离
- [ ] 无营销色条/大圆角
