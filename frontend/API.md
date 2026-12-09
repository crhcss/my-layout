# @crhcss/my-layout API 索引

> 版本 fe-v2.1.0。完整 API（props / 事件 / 方法 / 插槽速查）见 [docs/API.md](docs/API.md) 与 [docs/api-docs.html](docs/api-docs.html)。

## 组件清单

| 组件 | 定位 | 能力 |
| --- | --- | --- |
| `MyBorderLayout` | 核心布局容器 | 五区（north/west/center/east/south）CSS Grid、嵌套、区域优先级、悬浮、最大化、面板导航、区域多标签 |
| `MyMainFrame` | 主框架 | `frameType=1` 一张图（north+center+south）/ `frameType=2` 运维布局（含 west）；`getLayout/open/openBody/openDefault/show/hide/toggleRegion/isVisible` |
| `MyGridLayout` | 栅格布局 | 行/列切分、行列合并、嵌套 |
| `MyPanel` | 通用面板 | 标题栏 + 内容区；min/max/close/refresh；独立使用与布局内自动切换 |
| `MyPanelContent` | 内容渲染器 | `component > url(+params) > html > 默认插槽` 优先渲染 |
| `MyTabs` | 多标签 | 四方位标签栏、右键菜单、竖排标题、`lazy`/`reload`、受控与非受控 |
| `MyFloatPanel` | 浮动面板 | 拖拽、吸附、叠层 |
| `MySplitter` | 分割条 | 横向/纵向拖拽分割 |
| `MyGridList` | 列表栅格 | 列定义、排序、过滤、分页 |
| `MyTree` / `MyTreeSelect` | 树 / 树选择 | 懒加载、过滤、多选 |
| `MyPhotoViewer` | 照片查看器 | 缩放（滚轮锚点/双击）、旋转、平移、进度、`embedded` 内嵌、`overlay` 插槽叠层 |
| `MyApiDoc` | API 查看器 | 运行时弹层查看全部 API |

## 主题与工具

`normalizeTheme`、`themeClass`、`useThemeContext`、`THEMES`（`light` / `light-blue` / `dark`）、`DEFAULT_THEME`。

## 约定

- `vue` 是 peer 依赖，由宿主提供，同工程只允许一份 Vue 实例。
- 样式必须单独引入 `@crhcss/my-layout/style.css`，组件不带内联样式。
