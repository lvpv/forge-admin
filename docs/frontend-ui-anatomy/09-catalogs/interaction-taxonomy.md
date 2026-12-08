# 交互方式量化总表

**ID**: `CATALOG.interactions`

## 1. 导航与壳层交互

| ID | 交互 | 反馈 |
|----|------|------|
| `IX.nav.route` | 菜单/Tab 跳转 | 选中态主色字+浅底或底指示条 |
| `IX.nav.collapse` | 折叠侧栏 | 宽→collapsedWidth，仅图标 |
| `IX.nav.flyout` | 飞出/抽屉菜单 | 遮罩或推开；路由变化关闭 |
| `IX.nav.mega` | Mega 分组面板 | 悬停/点击展开；路由关闭 |
| `IX.nav.search` | 菜单搜索跳转 | 命令面板式 |
| `IX.tab.context` | 页签右键 | 关闭/关闭其他等，**项带图标** |
| `IX.theme.toggle` | 亮暗切换 | `isDark` + CSS/Naive |
| `IX.theme.layout-pick` | 切换壳层 | session 持久 layout 名 |
| `IX.theme.appear` | 外观抽屉调色 | 预览；租户可回滚 |

## 2. 工作台与列表交互

| ID | 交互 | 规则 |
|----|------|------|
| `IX.split.drag` | 拖分隔线 | persistKey→localStorage；窄屏禁用 |
| `IX.split.kbd` | 左右键调宽 | ±8px |
| `IX.tree.select` | 选树节点 | 驱动右侧查询 publicParams |
| `IX.tree.lazy` | 懒加载子节点 | parentId |
| `IX.crud.search` | 查询/重置 | 重置页码 |
| `IX.crud.page` | 分页/排序 | 区域 loading |
| `IX.crud.create/edit` | 打开表单层 | schema 校验→成功关层刷新 |
| `IX.crud.delete` | 确认删除 | 危险色 |
| `IX.crud.batch` | 批量 | 显示选中数 |
| `IX.crud.more` | 行/工具更多菜单 | 每项左侧图标 |
| `IX.crud.expand` | 行展开 | expand-renderers |
| `IX.crud.card-switch` | 表/卡模式 | 显式开关 |
| `IX.cell.open` | 实体单元格点击 | 必须有真实 activate |
| `IX.cell.plusN` | 关联 +N | 浮层看全部 |
| `IX.dict.tag` | 状态 Tag | 浅底描边，不靠 type class |

## 3. 选择器与上传

| ID | 交互 |
|----|------|
| `IX.icon.open` | 打开图标 Drawer |
| `IX.icon.tab` | 切换字体/本地/图片/上传 |
| `IX.icon.pick` | 点网格回写 v-model |
| `IX.upload` | 选文件→校验类型大小→预览 |
| `IX.user.pick` | 选人弹层多选/部门过滤 |
| `IX.region.pick` | 区划树；*ALL 语义 |

## 4. 设计器交互

| ID | 交互 |
|----|------|
| `IX.des.drag-palette` | 物料拖入画布 |
| `IX.des.move` | 拖节点/元素；对齐吸附 |
| `IX.des.connect` | 端口连线/改接 |
| `IX.des.select` | 选中→右侧属性 |
| `IX.des.add-peer` | 节点旁「添加」22×22 |
| `IX.des.delete` | Delete 删线/点/节点（规则见流程设计器） |
| `IX.des.undo` | 撤销重做 |
| `IX.des.zoom` | 缩放/适应 |
| `IX.des.publish` | 保存 vs 发布分离 |
| `IX.des.dirty-leave` | 脏离开确认 |

## 5. 反馈与状态交互

| ID | 规则 |
|----|------|
| `IX.load.region` | CRUD 区域 Loading |
| `IX.load.global` | 导入导出等阻塞 |
| `IX.empty.none` vs `IX.empty.filter` | 文案区分 |
| `IX.error.action` | 「加载 XX 失败」 |
| `IX.motion.hover` | 120–180ms；仅 color/bg/border/opacity/transform |

详见 [05-interactions](../05-interactions/toolbar-and-ops.md) 与各深稿。
