# 静静兔 AILab · 漫画版

[打开网页](https://jingjingtu.github.io/jingjing-ailab-ink/) · [精选项目](https://jingjingtu.github.io/jingjing-ailab-ink/#projects) · [产品笔记](https://jingjingtu.github.io/jingjing-ailab-ink/#writing) · [公众号文章](https://jingjingtu.github.io/jingjing-ailab-ink/#wechat)

哪些步骤能替用户省掉，哪些决定该留给用户？我用做产品时遇到的具体问题，记录自己如何设计 Agent 工作流、验证判断和处理 AI 的不确定性。

[![静静兔的漫画主页](assets/preview.png)](https://jingjingtu.github.io/jingjing-ailab-ink/)

## 维护内容

- **精选项目**　在 `index.html` 的 `.projects` 里复制一项，替换链接、图标、项目名和一句话说明。贴纸会依次使用荧光绿、浅蓝、杏橙和薄荷绿。
- **产品取舍**　在 `home.js` 的 `cases` 数组末尾追加案例，再在 `index.html` 的 `.cases` 里增加按钮。`data-case` 对应从 0 开始的数组下标。第一则案例的回测图在 `show()` 中维护。
- **产品笔记和公众号**　在 `index.html` 的 `.writing` 和 `#wechat` 中维护标题与原文链接。
- **版式与动效**　`home.css` 包含颜色、字体、响应式布局和动效。漫画、图标、字体及字体许可在 `assets/` 下。分享卡片使用 `assets/preview.png`。

## 预览与发布

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 [本地预览](http://127.0.0.1:8000/)。无需安装前端依赖。

GitHub Pages 从本仓库 `main` 分支根目录发布。更新这里的内容不会改变 [3D 展台](https://jingjingtu.github.io/jingjing-ailab/) 或 [GitHub 个人主页](https://github.com/jingjingtu)。
