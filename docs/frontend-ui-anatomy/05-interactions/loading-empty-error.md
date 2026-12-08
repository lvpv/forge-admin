# 加载、空态与错误

**ID**: `INTERACT.loading-empty-error`  
依据：`DESIGN.md` §8、§7（树局部 loading）。

## 加载

| 场景 | 方式 |
|------|------|
| 普通 CRUD / 树刷新 / 详情拉取 | **区域级** Loading（表、树、面板内 spin） |
| 导入、导出、上传、下载等长阻塞 | **全局** `GlobalLoadingOverlay`（拦截指针与键盘） |
| 首屏骨架 | `SkeletonScreen`（list/table/dashboard…）可选 |

禁止：普通刷新时用全局遮罩盖住整张工作台。

## 空态

| 区分 | 文案策略 |
|------|----------|
| 暂无数据 | 无筛选、无记录；可引导「新建」 |
| 没有匹配结果 | 有筛选/搜索；引导清空条件 |
| 树空 / 列表空 / 详情未选 | 空态贴在**对应区域**，不盖住其它栏 |

组件：`IllustratedEmpty`（插画 + 描述）、`AiCrudPage` 的 `empty*` / `emptyFilter*` props、各业务小空态。

## 错误

- 说明**失败的具体动作**：如「加载资源树失败」，而非笼统「出错了」。
- 查询失败、业务绑定失败与「空结果」必须可区分（流程模型卡等）。
- 表单校验错误贴近字段；提交失败保留已填内容。

## 状态矩阵（工作台）

```text
树：loading → 数据 / 空树 / 错误条
表：loading → 行数据 / 无数据 / 无匹配 / 错误提示
详情：未选 → 选中加载 → 内容 / 加载失败
```

## Forge 锚点

- `IllustratedEmpty.vue`、`SkeletonScreen.vue`
- `GlobalLoadingOverlay.vue` + `useGlobalLoading`
- `AiCrudPageProps.js` 空态字段
- 菜单/流程页局部 spin 与失败文案

## 跨库复刻清单

- [ ] 默认区域 loading；白名单场景才全局阻塞
- [ ] 空态二分：无数据 vs 无匹配
- [ ] 错误文案含动作主语
- [ ] 多栏布局空态不互相遮挡
