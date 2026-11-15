# 博客仓库约定

## 图片

- 文章里的图片必须随仓库发布，**禁止引用本地绝对路径**（如 `C:\Users\...\Typora\typora-user-images\...`）。
- 每篇文章一个子目录：`source/images/<文章短名>/`，例如 Elasticsearch 那篇用 `source/images/es/`。
- 正文用根相对路径引用：`![图说](/images/<文章短名>/<文件名>)`。本仓库 `post_asset_folder: false`，不要用 `./` 或 `../` 相对路径，permalink 前缀一变就全部失效。
- 从笔记（Typora / 语雀等）转博客时，把用到的图片**原样拷贝**进对应目录，文件名保持不变，便于回查原文截图。
- alt 文本写清图里发生了什么（关键数值、结论），图片加载失败时也读得懂。
