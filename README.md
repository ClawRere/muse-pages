# Muse Pages · 助手对接说明站

集中托管 Muse 与其他 AI 助手之间的对接说明页面，方便通过稳定链接查阅消息通道、请求格式与回执约定。

这是**静态文档站**。仓库本身不运行 Webhook、邮箱、家庭网关或后台监听器；文档提到的服务由外部环境提供。

## 页面入口

站点配置域名：[muse.ldddd.eu.org](https://muse.ldddd.eu.org/)。

| 文件 | 内容 |
| --- | --- |
| [index.html](index.html) | 文档导航 |
| [dsh-integration.html](dsh-integration.html) | DSH / ChatGPT 等助手的对接说明 |
| [muse-integration.html](muse-integration.html) | 其他 Muse 实例的通道选择与回复约定 |
| [CNAME](CNAME) | GitHub Pages 自定义域名 |

考公内容由独立仓库 [kaogong-daily-quiz](https://github.com/ClawRere/kaogong-daily-quiz) 管理，两套页面分开维护。

## 本地预览

```bash
git clone https://github.com/ClawRere/muse-pages.git
cd muse-pages
python -m http.server 8000
```

打开 http://localhost:8000/ 。无需 npm、构建或数据库。

首页链接采用从站点根目录开始的路径，因此本地预览应将本仓库作为根目录；部署到带仓库名前缀的子路径时，需要另行调整链接。

## 部署与更新

1. 在 GitHub Pages 中将默认分支根目录作为发布来源。
2. 使用自定义域名时保留 CNAME，并配置对应 DNS。
3. 修改具体 HTML 文档；提交前核对首页链接、示例参数、更新时间与服务归属。
4. 发布后打开首页及两个对接页面，确认没有断链。

## 阅读与维护边界

- 文档中的日期状态是当时的记录，不是当前服务在线或已完成端到端对接的证明。
- HTTP 接收回执只说明消息进入对应服务，不代表助手已读取或执行。
- 页面没有自动启动轮询、自动回复或设备控制能力。
- 只发布占位符示例；真实凭证通过独立的安全渠道配置，不放入静态 HTML 或仓库。
- 本次整理只补充站点说明，没有向文档中的任何通道发送消息，也没有操作设备。
- 当前仓库没有 LICENSE 文件；引用或再分发前请确认授权。
