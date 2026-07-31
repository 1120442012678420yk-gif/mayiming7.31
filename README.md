# 唐墟记

这是一个无需构建步骤的静态网站，已针对 GitHub 与 Cloudflare Pages 做了体积优化。视频为 H.264 MP4，图片为 WebP，可直接由现代浏览器播放。

## GitHub

1. 解压本包。
2. 新建一个空 GitHub 仓库。
3. 将本文件夹内的全部文件上传到仓库根目录。

## Cloudflare Pages

1. 在 Cloudflare Dashboard 打开 **Workers & Pages**，创建 Pages 项目。
2. 选择刚连接的 GitHub 仓库。
3. Framework preset 选择 **None**。
4. Build command 可留空；若已有项目设置为 `npm run build`，本包也已兼容。Build output directory 填 `.`。
5. 点击 Deploy。

每次推送到 GitHub 默认分支后，Cloudflare Pages 会自动重新部署。
