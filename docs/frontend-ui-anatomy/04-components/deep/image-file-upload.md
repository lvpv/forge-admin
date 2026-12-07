# ImageUpload + file-upload

**ID**: `COMP.image-upload` · `COMP.file-upload`  
**源码**:
- `forge-admin-ui/src/components/image-upload/index.vue`
- `forge-admin-ui/src/components/file-upload/index.vue`
**模式/壳**: AiForm 字段 `imageUpload` / `fileUpload` / `upload`；图标选择器上传 Tab

## 1. 信息架构与结构树

```text
ImageUpload
├── .image-list (flex wrap gap 8)
│   ├── .image-item ×N (96×96)
│   │   uploading | finished(+actions overlay+name) | error
│   └── .upload-trigger? (+)
├── 隐藏 NUpload
├── tip?
├── 预览 Modal 800px
└── 重命名 Modal

file-upload
├── NUpload
│   └── .upload-dropzone (虚线横条)
├── .custom-file-list
│   └── .file-card ×N (icon | body | actions)
├── 重命名 Modal
└── tip?
```

滚动：列表随表单；图片网格 wrap。

## 2. 尺寸与样式 Token

### ImageUpload

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 图块 | `96×96`；圆角 4；边 `#e0e0e6`；底 `#fafafc` | — |
| 触发 | 同尺寸 dashed `--border-light`；hover 主色边 | — |
| hover 遮罩 | `rgba(0,0,0,.5)`；白图标；删 hover `#ff4d4f` | — |
| 文件名条 | `11px` ellipsis | `--text-secondary` |
| 进度环 | 圆进度宽 40；stroke 4 | NProgress |
| error | 边 `#ff4d4f`；文案 12 | — |

### file-upload

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| dropzone | pad `16 24`；圆角 10；虚线 `#d0d5dd`；min-h 56 | — |
| dropzone hover | 主色边；浅绿底 `#f6fcf8` | `--primary-500` |
| 主文案 | `13px` 600 `#495057` | — |
| 提示 | `11px` `#adb5bd` | — |
| file-card | pad `8 12`；圆角 8；边 `#e9ecef` | — |
| icon 盒 | `36×36` 圆角 8 | — |
| 操作/重命名 | 默认 opacity 0；hover 显 | — |
| danger | `#e03131` / `#fff5f5` | — |
| uploading 卡 | 蓝边 `#bac8ff` / `#f8f9ff` | — |
| error 卡 | `#ffc9c9` / `#fff5f5` | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| uploading | 图：圆进度；文件：蓝卡+% | on upload |
| finished | 预览/元数据+操作 | success |
| error | 红框+失败文案 | on-error |
| 达 limit | 隐藏触发区 | `fileList.length >= limit` |
| disabled | 无触发、无删改 | prop |
| hover 图块 | 遮罩操作 | mouse |
| hover 文件卡 | 显下载/删/重命名 | mouse |

## 4. 交互步骤

1. 选文件 → beforeUpload 校验类型/大小/数量 → 全局 loading token → finish 回写 model。
2. Image：点预览开 Modal；重命名 dialog；删触发 `remove`。
3. File：类型图标色分派；下载可选关（`showDownload`）；重命名同图。
4. v-model：`valueType` = `string`（逗号）/ `array`；（file 另支持 `object`）。
5. 存储：`useStorageConfig` 合并服务端上限；`businessType`/`businessId`/`storageType` 随请求。

## 5. 子组件与数据依赖

共用要点 props：`modelValue` `action` `businessType` `businessId` `storageType` `limit` `fileSize` `fileType` `multiple` `showTip` `disabled` `valueType`

Image 默认：limit 5、fileSize 5MB、类型 png/jpg/jpeg/webp/gif、`accept=image/*`  
File 默认：limit 5、fileSize 10MB、类型空=不限、`showDownload`、`uploadButtonText`

Emits：`update:modelValue` `success` `error` `remove`  
依赖：`useGlobalLoading`、`/api/file/upload`、`getFileUrl` / `resolveRenderableFileUrl`

## 6. 空态 / Loading / 错误

- 空：仅触发区（图+）或 dropzone。
- Loading：项内进度 + 全局 overlay（阻塞上传）。
- 错误：项级失败态 + `$message` 校验文案。

## 7. 响应式与暗色

无独立断点；宽度 100%。颜色部分硬编码浅色边，暗色下边框可能偏亮——换库时改为 Token。

## 8. 跨库复刻清单

- [ ] 必须：图 = 96 方格网格；文件 = 虚线 dropzone + 行卡
- [ ] 必须：hover 显操作；危险删除红
- [ ] 必须：limit/size/type 校验与 valueType 协议
- [ ] 可换：上传 SDK / Modal
- [ ] 建议：字面量色迁到 `--border-*` / `--danger-*`
