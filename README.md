# @crhcss/my-layout

Vue3 布局组件库：Border 布局、主框架、面板、多标签、浮动面板、栅格、分割条。

依赖 `vue ^3.3.0`（外部化，不打包进产物），无其它运行时依赖。

## 安装

### 方式一：CDN 直引（UMD，无需构建）

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/crhcss/my-layout@v1.0.0/dist/style.css">
<script src="https://cdn.jsdelivr.net/npm/vue@3/dist/vue.global.prod.js"></script>
<script src="https://cdn.jsdelivr.net/gh/crhcss/my-layout@v1.0.0/dist/my-layout.umd.js"></script>
<script>
  Vue.createApp({}).use(window.MyLayout).mount('#app')
</script>
```

### 方式二：下载产物

从 Releases 下载 `my-layout-dist.zip`，解压后引入：

```js
import MyLayout from './my-layout/my-layout.js'
import './my-layout/style.css'
```

### 方式三：源码集成

`src/mylayout/` 是自包含目录（components / composables / styles），无业务依赖，可整体拷入项目直接使用：

```js
import MyLayout from '@/mylayout/index.js'
```

> 发布仓库 `crhcss/my-layout`（GitHub / gitee 公开仓）**只含部署包**（`package.json` + `dist/` + `docs/`），不含源码；源码仓在 gitee（`https://gitee.com/crhcss/my-web-rep`）。双击 `scripts/publish_npm.bat` 会构建前端部署包并推送到 GitHub 与 gitee 对应仓库的 `frontend/` 目录（demo 站点推 GitHub Pages），第三方即可通过上述 CDN / git 安装使用。
>
> 安装：`npm i github:crhcss/my-layout`（默认分支）/ `npm i github:crhcss/my-layout#v1.0.0`（锁定版本）。

## 使用

全局注册：

```js
import { createApp } from 'vue'
import MyLayout from '@crhcss/my-layout'
import '@crhcss/my-layout/style.css'

createApp(App).use(MyLayout).mount('#app')
```

按需引入：

```js
import { MyBorderLayout, MyMainFrame, MyPanel } from '@crhcss/my-layout'
```

**样式必须单独引入**（`style.css`），组件不带内联样式。

## 组件

`MyBorderLayout` · `MyMainFrame` · `MyGridLayout` · `MyPanel` · `MyPanelContent` · `MyTabs` · `MyFloatPanel` · `MySplitter` · `MyApiDoc`

主题（`light` / `light-blue` / `dark`）与工具类：`normalizeTheme` · `themeClass` · `useThemeContext` · `THEMES` · `DEFAULT_THEME`

## API 文档

- **在线网页版**：<https://crhcss.github.io/my-layout/api-docs.html>（各组件 props / 事件 / 方法 / 插槽速查）
- **Markdown 版**：包内 `docs/API.md`（`node_modules/@crhcss/my-layout/docs/API.md`）；使用说明见 `docs/USAGE.md`
- **组件内置**：应用里放一个 `<MyApiDoc :visible="visible" @close="visible = false" />`，运行时弹层查看全部 API
- 重新生成：`npm run build:docs`（数据源 `src/mylayout/composables/apiDocs.js`，改接口后同步维护）

## 本地开发

```bash
npm install
npm run dev        # demo 站点
npm run build:lib  # 构建库产物到 dist/
```

## 发布

前后端各有独立发布入口，云端 `crhcss/my-layout` 公开仓 `main` 分支按目录区分：

| 入口 | 产物 | 云端位置 | 版本 tag |
|------|------|----------|----------|
| `scripts/publish_npm.bat` | 前端部署包（`dist/` + `docs/` + 根 `package.json` + `README.md`）+ demo 站点 | `frontend/`（demo 推 `gh-pages`） | `fe-v<version>` |
| `scripts/publish_jar.bat` | 后端 jar（`my-gis` / `my-gis-ogr`）+ `pom.xml` | `backend/<version>/` | `be-v<version>` |

- 两条线都先克隆远端 `main` 作基线，只替换自己的子目录，互不覆盖；
- 暂存目录 `target/publish-npm`、`target/publish-jar`、`target/publish-pages`（已 gitignore），日志写 `logs/publish_npm.log` / `logs/publish_jar.log`;
- 干跑：`PUBLISH_DRY=1 node scripts/publish_npm.mjs`（只构建并本地组装，不推送）。

## License

MIT
