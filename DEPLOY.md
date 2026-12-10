# edgetunnel 部署记录

## 当前可用部署

- 平台：Cloudflare Pages（**上传部署**，非 Git 自动构建）
- 账号：Wotefonee@gmail.com（Account ID `9ac9e7213fb55ffcf1baae1ce276a6a4`）
- 项目：`wotefone`（站点域 `wotefone.pages.dev`）
- 自定义域名：https://tev.ccwu.cc （CNAME → `wotefone.pages.dev`，已代理）
- 管理后台：https://tev.ccwu.cc/admin
- 环境变量：`ADMIN`（后台登录密码，仅在 Pages 项目「变量和密钥」里配置，**不写入仓库**）
- KV 绑定：变量名 `KV` → 命名空间 `wotefone-kv`（后台改配置时写入 KV）
- 构建配置：框架预设「无」，构建命令留空，构建输出目录 `/`（根目录即 `_worker.js`）

## 日常维护

- **配置类修改**（UUID、ProxyIP、订阅设置、节点备注等）：直接登录后台面板改，保存即写入 KV，立即生效，不需要重新部署。
- **不要再重新部署来“应用变量”**：当前项目已被平台限制，新的构建会被拒绝（见下）。
- 建议把管理员密码改成自己的强密码（面板内修改，走 KV）。

## 已知限制（2026-12-10 实测）

1. **Pages 被判定滥用**：Git 连接、构建配置都正常，首次部署能成功；之后任何新构建/部署返回
   `8000119: Your Pages project has been blocked. Contact abusereply@cloudflare.com.`
   即 push 触发、部署挂钩、重新上传 zip 都会被拒。
2. **Workers 同样被拦截**：把同一份代码部署到 Worker 后，所有请求返回 `522`；
   在同一 Worker 上把代码换回三行 Hello World 仍然 `522`（封禁状态不随代码回退）；
   而全新 Worker + Hello World 返回 `200`，带同样的 KV/ADMIN 也返回 `200`。
   → 结论：这是**按代码内容**的拦截，不是账号、域名、KV 或变量的问题。
3. 因此 **GitHub push → 自动部署当前不可用**，两个产品线都走不通。

## 如果将来要重建

- 需要全新 Cloudflare 账号 + 新建项目，部署后尽快完成 ADMIN / KV / 自定义域配置；
- 每次重建后仍可能在一段时间内被同样的规则命中，不要把它当作长期方案；
- 申诉渠道：`abusereply@cloudflare.com`（代理类用途成功率较低）。
