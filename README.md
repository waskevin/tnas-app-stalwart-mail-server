# Stalwart Mail Server for TerraMaster TOS

Stalwart Mail Server 是集成 JMAP、IMAP、POP3、SMTP 和 Web 管理界面的自托管邮件服务器。

## 应用信息

- 上游项目：https://stalw.art
- Docker 镜像：`stalwartlabs/mail-server:v0.11`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name stalwart-mail-server --restart unless-stopped -e TZ=Asia/Shanghai stalwartlabs/mail-server:v0.11
```

官方 Docker 镜像使用 Web 管理端口 8080、HTTPS 443、SMTP 25/587/465、IMAP 143/993 和 ManageSieve 4190，并将配置与数据保存到 `/opt/stalwart-mail`。本 TOS 包将这些端口映射到非保留宿主端口（Web 10031、HTTPS 10443、SMTP 2525/2587/2465、IMAP 2143/2993），并持久化整个目录。

## 状态

