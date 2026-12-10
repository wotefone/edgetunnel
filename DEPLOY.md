# edgetunnel 部署记录

- 平台：Cloudflare Pages（连接 Git 仓库，push 自动构建发布）
- 仓库：wotefone/edgetunnel（fork 自 cmliu/edgetunnel），生产分支 main
- Pages 项目：wotefone（wotefone.pages.dev）
- 构建配置：框架预设「无」，构建命令留空，构建输出目录 `/`（根目录即 `_worker.js` 所在目录）
- 环境变量：ADMIN（后台管理密码，在 Pages 项目「变量和密钥」中配置，不写入仓库）
- KV 绑定：变量名 `KV` → 命名空间 `wotefone-kv`（后台修改配置时写入 KV，持久化）
- 自定义域名：https://tev.ccwu.cc
- 管理后台：https://tev.ccwu.cc/admin

> 之后只需向 main 分支提交代码，Cloudflare Pages 会自动构建并发布；
> UUID、ProxyIP、订阅等配置建议在后台面板里改（走 KV），不必重新部署。
