# @crhcss/my-layout 使用说明（第三方 / AI 读取）

> 版本 `fe-v2.1.0`｜包名 `@crhcss/my-layout`｜peer 依赖 `vue ^3.3.0`
> 接口细节（props / 事件 / 方法 / 插槽）见同目录 [API.md](API.md)；本文只讲**怎么拿到、怎么跑起来、怎么避坑**。

## 1. 这是什么

Vue 3 布局组件库：Border 布局、主框架、栅格、面板、多标签、浮动面板、分割条、列表栅格、树、照片查看器。
零业务依赖，样式通过 CSS 变量覆盖，支持 Vite / Webpack / Rollup 任意打包器。

## 2. 获取

### 2.1 npm（推荐锁版本）

```jsonc
// package.json → dependencies
"@crhcss/my-layout": "github:crhcss/my-layout#fe-v2.1.0"
```

```bash
npm install
```

gitee 备用源（GitHub 访问不稳时）：

```bash
npm i git+https://gitee.com/crhcss/my-pub-rep.git#fe-v2.1.0
```

跟随最新（不锁版本，`package-lock.json` 钉住 sha）：

```bash
npm install github:crhcss/my-layout --force
```

验证链路（不污染工程依赖）：`npm pack github:crhcss/my-layout`，能落下一个 tgz 即正常。

### 2.2 CDN 直引（UMD，免安装）

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/crhcss/my-layout@fe-v2.1.0/frontend/dist/style.css">
<script src="https://cdn.jsdelivr.net/npm/vue@3/dist/vue.global.prod.js"></script>
<script src="https://cdn.jsdelivr.net/gh/crhcss/my-layout@fe-v2.1.0/frontend/dist/my-layout.umd.js"></script>
<script>
  Vue.createApp({}).use(window.MyLayout).mount('#app')
</script>
```

全局变量名 `MyLayout`。

## 3. 最小接入

```js
import { createApp } from 'vue'
import MyLayout from '@crhcss/my-layout'
import '@crhcss/my-layout/style.css'   // 漏引 = 完全没有样式

createApp(App).use(MyLayout).mount('#app')
```

按需引入（不全局注册）：

```js
import { MyMainFrame, MyBorderLayout, MyGridList } from '@crhcss/my-layout'
```

> 宿主若把本库以 SDK 形式再对外发布，构建配置里必须 `external` + `globals`，不要把布局库打进入口包，避免多份 Vue 实例与体积翻倍。

## 4. 约定

| 项 | 约定 |
|----|------|
| Vue | peer 依赖，由宿主提供；同工程只允许一份 Vue 实例 |
| 样式 | 必须单独引入 `@crhcss/my-layout/style.css`，组件不带内联样式 |
| 主题 | `normalizeTheme` / `themeClass` / `useThemeContext`；`light` / `light-blue` / `dark` |
| 图标 | 用 `iconCls` 文本，库不强依赖字体图标方案 |

## 5. 常见坑

| 现象 | 原因 | 处置 |
|------|------|------|
| 布局完全没有样式 | 漏引 `style.css` | 单独 `import '@crhcss/my-layout/style.css'` |
| 组件不生效 / `inject` 报错 | 出现多份 Vue 实例 | 保证宿主只一份 vue，构建里把库 `external` |
| 构建报 `Cannot resolve '@crhcss/my-layout'` | 未安装依赖 | 按 §2.1 安装，或改用 §2.2 UMD |
| 比例 / 嵌套区域异常 | `layoutId` 重复 | 每个布局用唯一 `layoutId`，嵌套靠 `parentLayoutId` |

## 6. 本目录内容

| 文件 | 内容 |
|------|------|
| `API.md` | 各组件 props / 事件 / 方法 / 插槽全量速查（唯一一份） |
| `USAGE.md` | 本文：安装、CDN、最小接入、约定、避坑 |
| `api-docs.html` | 与 `API.md` 同源的独立网页版 |

发布仓目录：`frontend/`（`docs/` 下即本目录内容）+ `frontend/dist/`（构建产物）。