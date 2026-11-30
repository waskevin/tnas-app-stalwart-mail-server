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

## 应用简介

本文档说明本应用在 TerraMaster TOS 上的部署与使用方式；具体功能以应用本身及上游项目文档为准。

## 双架构支持

应用元数据与安装材料按 linux/amd64 和 linux/arm64（aarch64）双架构维护；部署时请使用与设备架构匹配的包。

## 配置与数据

请先查看 `docker-compose.yml` 中的环境变量、端口和卷挂载。将持久化目录放在 NAS 数据卷中，并为必填密钥设置强随机值。

## 合规与维护

镜像版本按固定标签维护；许可证、上游来源和第三方声明见 `NOTICE.md`、`LICENSE`（如有）及相关链接。问题反馈请使用 GitHub Issues。

## 相关链接

上游项目、许可证和维护入口以 `app-metadata.json`、`NOTICE.md` 及仓库中的链接为准。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
