# 校宠云养 · 产品介绍页

一个静态单页站点，用于介绍 Android 校园宠物云养 App「校宠云养」。

- `index.html` —— 全部内容（内联 CSS/JS，无构建步骤、无外部依赖）
- `assets/` —— 页面用到的截图（真机截图 + 运营后台截图）
- `dist/` —— 本地演示用安装包（可不上传；缺失时页面会自动把下载按钮降级为「请向作者索取」）

## 本地查看

直接双击 `index.html`，或：

    python -m http.server 8080

然后访问 http://127.0.0.1:8080

## 部署

纯静态站点，任意静态托管都可以（GitHub Pages / Cloudflare Pages / Netlify）。
GitHub Pages：仓库 Settings → Pages → Source 选 `main` 分支根目录即可。

页面里的截图与数字都来自该项目自身的实际运行结果。
