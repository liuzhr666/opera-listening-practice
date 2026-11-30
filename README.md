# 听辨随机自测

中外歌剧赏析课程听辨练习静态网页。

## 本地运行

直接用浏览器打开 `index.html`。如果浏览器限制本地音频读取，可在项目目录运行：

```powershell
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## GitHub Pages

仓库创建后，在 GitHub 仓库的 **Settings → Pages** 中选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)` 并保存。网页入口为仓库对应的 GitHub Pages 地址。

音频和配图位于 `听辨练习音频/`，请保留该目录结构。
