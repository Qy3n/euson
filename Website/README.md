简易网站（主站 + 两个小游戏子站）

本项目在工作台下的 `Website` 文件夹中，包含：

- 主站：`index.html`（指引页面，链接到两个小游戏）
- 子站 1：`subsite-game1/index.html`（点击计时小游戏）
- 子站 2：`subsite-game2/index.html`（猜数字小游戏）
- 子站 3：`subsite-game3/index.html`（24点小游戏）

在本地预览：在文件管理器中打开 `Website/index.html`，或在终端运行简单静态服务器：

```bash
# 使用 Python 3
cd "D:/Vscode/Project 1/Website"
python -m http.server 8000
# 然后在浏览器打开 http://localhost:8000
```
