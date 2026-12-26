# 发布双语文章

[English](README.md) | **简体中文**

1. 发布独立文章时，将[文章模板](article/README.zh.md)所在目录中的两个文件复制到 `posts/YYYY-MM-DD-english-slug/`。日期取首次发布日期，英文短标题用小写字母和连字符。替换两份文件中的占位内容。系列文章及素材留在原项目。
2. 所有 Markdown 文件成对维护。首页和正文使用 `README.md` 和 `README.zh.md`，其他文档使用 `name.md` 和 `name.zh.md`。在标题下方用相对链接双向切换语言，其他链接直接指向同语言页面。
3. 配图放在文章目录的 `assets/` 下。封面、图表、截图等含文字素材的可编辑源文件和导出文件都要区分语言，例如 `result.en.drawio`、`result.zh.drawio`、`result.en.svg` 和 `result.zh.svg`。无文字素材共用一份。翻译替代文本和图注，删除不用的配图段落。
4. 先在正文所属仓库发布两个语言版本，确认两页均可公开访问。将各自的 GitHub 文件完整网址加入同语言的[博客首页](../README.zh.md)和[个人主页](https://github.com/Jingshuai-QIAN/Jingshuai-QIAN/blob/main/README.zh.md)，本站文章也一样。博客索引按首次发布日期倒序列出日期、标题和标签。
5. 发布两版索引和个人主页。以未登录读者的身份逐一打开链接，双向切换语言，核对事实、示例、命令、标识符、配图、图注和替代文本。
