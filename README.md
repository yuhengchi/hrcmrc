# 协作搬运论文导航

[打开网站](https://hrcmrc.cyh1012574568.workers.dev/)

## 更新论文链接

1. 从 `main` 新建分支，在 `public/index.html` 的对应板块修改或添加论文链接。
2. 在浏览器里打开 `public/index.html`，检查网页和外链，然后提交拉取请求。
3. 在 Cloudflare 的预览构建中复查页面，再合并到 `main`。Cloudflare Workers Builds 会将 `main` 发布到现有网址。

`public/` 下的文件会作为网站资源发布。论文请使用出版社或公开预印本链接。

## 部署与交接

- `wrangler.jsonc` 指定 Worker `hrcmrc` 和静态文件目录 `public/`。
- Cloudflare 后台的 **Settings → Builds** 管理仓库连接和分支；生产分支为 `main`。
- 合并后在 **Deployments** 查看发布结果，在公开网址检查更新。需要恢复时，可在同一页面回滚到可用的此前部署。
