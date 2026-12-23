# comorant233.github.io

个人主页源码，纯静态 HTML + CSS，无构建步骤。推送到 `main` 分支根目录后，GitHub Pages 会自动发布到 <https://comorant233.github.io/>。

页面通过一行官方脚本加载 Live2D 看板娘（`live2d-widgets@1.0.1/dist/autoload.js`），无需本地存放模型或额外配置；左下角看板娘自带切换模型、换装、关闭等功能（点关闭后左侧边缘会留一个小按钮可重新打开）。

## 日常怎么改

只需要编辑 `index.html`：

1. 搜索注释 `1. 首屏介绍`、`2. 关于我`、`4. 链接区` 修改文字。
2. 想公开邮箱时，搜索 `mailto:`，去掉那段注释并填入邮箱。
3. “仓库与项目”区域自动拉取 GitHub 公开仓库（非 Fork 优先，最多 6 个），无需手动维护。

样式（颜色、间距、深色模式配色）在 `style.css` 顶部的 CSS 变量里集中定义。

## 本地预览

在本目录运行以下任意一条命令，然后浏览器打开 <http://localhost:8000>：

```bash
python -m http.server 8000
# 或者
npx serve .
```

## 发布到线上

确认 GitHub 仓库的 `Settings` → `Pages` → `Build and deployment` 中：
- Source 选择 `Deploy from a branch`
- Branch 选择 `main` / `/ (root)`

然后在仓库目录执行：

```bash
git add index.html style.css .nojekyll README.md
git commit -m "Build minimalist personal homepage with Live2D widget"
git push origin main
```

`.nojekyll` 文件用于关闭 Jekyll 默认模板渲染，确保直接展示 `index.html`。推送后约 1 分钟即可生效（浏览器可能有缓存，可强制刷新 `Ctrl+F5`）。
