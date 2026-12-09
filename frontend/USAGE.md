# @crhcss/my-layout 使用说明（第三方 / AI 读取）

版本：fe-v2.1.0｜包名：@crhcss/my-layout｜peer 依赖：vue ^3.3.0

## 1. 安装

```bash
npm i github:crhcss/my-layout#fe-v2.1.0
# gitee 备用源（GitHub 访问不稳时）：
npm i git+https://gitee.com/crhcss/my-pub-rep.git#fe-v2.1.0
```

## 2. CDN 直引（UMD，无需构建）

```html
https://cdn.jsdelivr.net/gh/crhcss/my-layout@fe-v2.1.0/frontend/dist/style.css
https://cdn.jsdelivr.net/gh/crhcss/my-layout@fe-v2.1.0/frontend/dist/my-layout.umd.js
```

全局变量名 `MyLayout`，需先引入 Vue 的全局构建。

## 3. 最小接入

```js
import { createApp } from 'vue'
import MyLayout from '@crhcss/my-layout'
import '@crhcss/my-layout/style.css'   // 漏引 = 完全没有样式

createApp(App).use(MyLayout).mount("#app")
```

按需引入：`import { MyMainFrame, MyBorderLayout, MyGridList } from "@crhcss/my-layout"`。

## 4. 常见接入坑

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| 布局完全没有样式 | 漏引 `style.css` | 单独 `import "@crhcss/my-layout/style.css"` |
| 组件不生效 / 报 inject 缺失 | 出现多份 Vue 实例 | 宿主只保留一份 vue，构建配置里把库 external |
| 构建报 Cannot resolve | 未安装依赖 | 用上面的 github/gitee 安装方式 |

## 5. 本目录内容

| 文件 / 目录 | 内容 |
| --- | --- |
| `dist/` | `my-layout.js`（ESM）/ `.cjs` / `.umd.js` / `style.css` |
| `docs/API.md` | 全量 props / 事件 / 方法 / 插槽表 |
| `docs/api-docs.html` | 同上的独立网页版 |
| `API.md` | 组件与工具名索引（本文件） |
