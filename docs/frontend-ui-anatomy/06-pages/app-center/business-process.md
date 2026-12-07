# 业务流程设计

**ID**: `PAGE.app_center.business_process.processId`
**源码**: forge-admin-ui/src/views/app-center/business-process.[processId].vue；components/business-process-designer
**模式/壳**: PATTERN.designer-shell · SHELL.empty

## 1. 信息架构与结构树
```text
顶栏：返回 / 过程名 / 保存（常自动保存提示）
主区：BusinessProcessDesigner（阶段/节点编排）
```

## 2. 尺寸与样式 Token
empty 壳；顶栏密度同其它设计器；自动保存徽标。

## 3. 状态表
| dirty | 未保存提示 |
| saving | 顶栏 loading |

## 4. 交互步骤
1. 从应用过程面板进入。2. 编排保存。3. 返回应用。

## 5. 子组件与数据依赖
BusinessProcessDesigner；processId。详见 `07-designers/business-process-designer.md`。

## 6. 空态 / Loading / 错误
过程不存在错误；加载 spin。

## 7. 响应式与暗色
画布区 min-height:0；窄屏属性改抽屉。

## 8. 跨库复刻清单
- [ ] 脏离开
- [ ] 与应用过程面板往返
