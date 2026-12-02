# 好久不见呀，蕴仪 · 邀请函

线上地址：https://18807414703.github.io/grapevine-letter/

一个手机竖屏的 H5 邀请函：拆信 → 读信 → 手写签名 → 信变成鸟飞向天空 → 可保存的尾卡。

## 文件

```
index.html              页面结构、样式、全部动画逻辑
assets/scene.jpg        水彩葡萄藤背景（来自你提供的参考图）
assets/bgm.m4a          背景音乐片段（约 2 分钟，已做淡入淡出）
assets/fonts/wenkai-subset.woff2   页面用到的中文字体子集（霞鹜文楷，OFL）
assets/share.jpg        分享缩略图
assets/favicon.svg      小图标
```

## 改邀请信息

打开 `index.html`，在 `<script>` 开头找到：

```js
const INVITE = {
  to: "蕴仪",                 // 信封上的“致 …”
  toLong: "蕴仪",             // 信纸开头和尾卡里的名字
  from: "在北京很想念你的朋友", // 落款
  year: "2026"                // 分享/卡片上的年份
};
```

邀请正文在 `<div class="letter-text">` 里，诗句在 `<p class="poem">` 里，直接改文字即可。

## 本地预览

```bash
cd grapevine-invite
python -m http.server 5173
```

打开 http://127.0.0.1:5173/ （不要直接双击 html，字体和音频在 file:// 下会被浏览器限制）。

## 部署到 GitHub Pages

1. 新建一个 public 仓库，比如 `grapevine-letter`；
2. 把本目录里的 `index.html` 和 `assets/` 推到仓库根目录；
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`；
4. 等一两分钟，链接是 `https://<用户名>.github.io/grapevine-letter/`；
5. 把 `index.html` 里 `og:image` 的地址换成 `https://<用户名>.github.io/grapevine-letter/assets/share.jpg`，分享卡片才有缩略图。

## 说明

- 背景音乐必须等用户第一次点击（拆信）后才会播放，这是微信 / iOS 的限制；右上角可以随时关。
- 手写签名画在 Canvas 上，最后会一起画进“保存这张卡片”的图里；不上传、不存储。
- 音乐是从你提供的 playlist 里截取的片段；如果是公开发布，建议换成无版权音乐。
- 字体为霞鹜文楷（SIL OFL），已按页面用字做子集化，可随页面一起分发。
