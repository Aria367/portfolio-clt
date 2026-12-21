# GitHub Pages 部署说明

本目录是可直接发布的完整静态网站。保留现有设计、11 个作品及全部引用素材，无需安装依赖或执行构建。

## 发布步骤

1. 在 GitHub 创建仓库（免费账户建议选择 Public）。
2. 将本目录内的全部内容放到仓库根目录，包括 index.html、app.js、style.css、polish.css、assets/ 和 .nojekyll。不要将 github-pages 文件夹本身作为外层目录上传，也不要将 ZIP 文件直接上传当作网站。
3. 在仓库 Settings → Pages 中，将 Source 设为 Deploy from a branch。
4. Branch 选择 main，目录选择 / (root)，点击 Save。
5. 等待 Pages 部署完成，在该页面打开网站地址，通常为 https://你的用户名.github.io/仓库名/ 。

若仓库名为 你的用户名.github.io，则地址为 https://你的用户名.github.io/ 。所有网站资源均采用相对路径，无需修改仓库名前缀。

## 上传建议

部署内容约 412 MiB，含视频与设计文档；部分文件超过网页上传常见的 25 MiB 限制。建议使用 GitHub Desktop：克隆仓库，将本目录内容复制到克隆目录，Commit 后 Push origin。不要使用 Git LFS 代替网页实际资源。

.nojekyll 用于跳过 Jekyll 处理；无需 _config.yml、Node.js 服务器或构建命令。务必保留素材目录结构、文件名及大小写。发布后可开启 Enforce HTTPS。

网站的完整作品集 PDF 保持原文件内容；新增作品在网页各项目详情中展示。简历、下载文档和联系方式会随网站公开。

## 官方说明

- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
