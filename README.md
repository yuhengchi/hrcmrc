# 协作搬运论文导航

[打开网站](https://hrcmrc.cyh1012574568.workers.dev/)

## 更新论文链接

1. 从 `main` 新建分支，在 `public/index.html` 的对应板块修改或添加论文链接。
2. 在浏览器里打开 `public/index.html`，检查网页和外链，然后提交拉取请求。
3. 如果拉取请求提供预览地址，先检查预览。连接 Workers Builds 后，合并到 `main` 会发布到现有网站。

`public/` 下的文件会作为网站资源发布。论文请使用出版社或公开预印本链接。

## 部署与交接

- `wrangler.jsonc` 指定 Worker `hrcmrc` 和静态文件目录 `public/`。
- Cloudflare 后台的 **Settings → Builds** 管理仓库连接和生产分支，**Deployments** 用于查看发布结果或回滚。
