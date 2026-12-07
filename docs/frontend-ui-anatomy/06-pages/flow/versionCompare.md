# 版本对比

**ID**: `PAGE.flow.versionCompare`
**源码**:
- `forge-admin-ui/src/views/flow/versionCompare.vue`
- 挂载方：`version.vue`（`v-if="showCompare"` + `:model-id` + `@close`）
- API：`versionApi.getVersionList` / `compareVersions`
**模式/壳**: `PATTERN.custom` · **非独立路由页**，而是版本历史弹层上的子弹窗组件（路由表仍登记 `PAGE.flow.versionCompare` 便于目录检索）

## 1. 信息架构与结构树

```text
NModal「版本对比」width=1000
  @update:show → false 时 emit('close')
  visible 初始 true（一挂载即开）
└─ NSpace vertical
   ├─ NSelect 版本1（options=「{versionName} ({publishTime})」）
   ├─ NSelect 版本2
   ├─ NButton primary「对比」
   ├─ NDivider
   └─ v-if diffResult
       NH3「差异结果」
       ├─ NEmpty（六类 diff 皆空）「两个版本未检测到节点或连线差异」
       ├─ 新增节点 NList（name + id）
       ├─ 修改节点（oldName → newName）
       ├─ 删除节点
       ├─ 新增连线（id：source → target）
       ├─ 修改连线（oldSource→oldTarget 改为 new…）
       └─ 删除连线
```

挂载时拉最多 100 条版本；**默认预选 records[0] 与 records[1]**，减少空选。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 弹宽 | 1000px | preset card |
| 选择器 | 纵向堆叠；默认满宽 | NSpace vertical |
| 对比按钮 | primary | 单枚 |
| 分隔 | NDivider | |
| 结果标题 | NH3 | |
| 空差异 | NEmpty description | |
| 列表项 | NList / NListItem | 纯文本节点/连线 |
| 页面 CSS | **无 scoped** | 全 Naive 默认 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 打开 | Modal 显示；visible=true | 父 `showCompare` |
| 选项加载中 | 下拉暂空（无显式 spin） | getVersionList |
| 预选双版本 | v1=最新，v2=次新 | records.length≥1/2 |
| 未选齐/相同 | warning toast | 点对比 |
| 有 diff | 分组列表按需出现 | compareVersions |
| 空 diff | NEmpty | 六数组皆空 |
| 关闭 | emit close；父销毁组件 | 点遮罩/关 |

## 4. 交互步骤

1. 版本历史点「版本对比」或行更多「版本对比」→ 父 `showCompare=true` 挂载本组件。
2. `onMounted` 拉版本 options；自动预选两个不同版本（若存在）。
3. 用户可改下拉；点「对比」。
4. 校验：缺选 / 两版本相同 → warning，不请求。
5. 成功：渲染节点与连线六段；全空出 Empty。
6. 关闭弹 → `handleVisibleUpdate` → `emit('close')` → 父 `showCompare=false` 卸载。
7. 无二次确认；无快捷键。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| props.`modelId` | String\|Number required |
| emit.`close` | 关闭通知父级 |
| `versionApi.getVersionList(modelId,1,100)` | records→options |
| `versionApi.compareVersions({modelId,version1,version2})` | diffResult |

diff UI 字段：`addedNodes/modifiedNodes/deletedNodes/addedFlows/modifiedFlows/deletedFlows`；节点 `id/name/oldName/newName`；连线 `id/source/target/oldSource/...`。

## 6. 空态 / Loading / 错误

- 版本列表失败：console.error；下拉空，对比会 warning。
- 对比失败：console.error；界面保留旧 diffResult。
- 空差异：专用 Empty，不是错误。
- 无独立 loading 条（复刻时可加 spin）。

## 7. 响应式与暗色

- 固定 1000 宽；小屏依赖 Naive Modal 缩放/滚动（未写 media）。
- 暗色：Naive 默认；无自定义背景。
- 长列表：Modal body 自然滚动。

## 8. 跨库复刻清单

- [ ] 作为子弹层而非独立满页；关闭必须通知父卸载
- [ ] 默认预选最新两个版本
- [ ] 六段节点/连线差异分组；全空 Empty 文案
- [ ] 禁止同版本对比的前端校验
- [ ] 可替换：diff 可视化为并排 BPMN；不可丢：结构化 added/modified/deleted

### 实现备注（复刻锚点）

- 组件自管 `visible=true`，父级用 `v-if` 控制挂载/销毁，不要改成长期挂载只改 show。
- options 的 value 是 `version` 号而非记录 id，对比 API 字段同名。
- 修改节点文案格式固定为 `oldName → newName`；连线含 id 前缀便于对照 BPMN。
- 无结果时仍保留「差异结果」标题 + Empty，避免用户以为对比没跑。
- 父级同时提供工具栏「版本对比」与行更多「版本对比」，都只是 `showCompare=true`。
- 对比请求失败不清空旧结果，便于弱网重试对照。
- 列表上限 pageSize=100，超长历史需靠服务端排序「新在前」。
- 不在弹内嵌 BPMN 双画布，刻意保持结构化列表以降低性能成本。
- `isEmptyDiff` 计算六数组，新增类型时必须同步扩展。
- Modal title 固定「版本对比」，不显示模型名（模型上下文在父级）。
- 选择器无 filterable，版本量大时依赖默认预选与短列表。
- 与 `version.md` 深稿互链：父负责挂载，子负责 diff UI。
- 关闭只 emit，不在子组件内路由跳转。
- 预选逻辑在 options 加载成功后一次性写入，避免覆盖用户已选。
- 对比按钮在选器下方而非 footer，强调「先选后比」线性流。

## 挂载契约

```text
version.vue
  showCompare=true
  └─ <VersionCompare :model-id @close="showCompare=false" />
```

卸载即丢 diffResult；再次打开重新预选最新两版本。
