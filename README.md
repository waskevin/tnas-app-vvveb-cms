# Vvveb CMS for TerraMaster TOS

Vvveb CMS  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Vvveb CMS 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://www.vvveb.com
- Docker 镜像：vvveb/vvvebcms@sha256:1a1fe077c6c29c95c4573b6af6535cb6548d5378310271fe5e76461ee35011f2
- 项目仓库：https://github.com/waskevin/tnas-app-vvveb-cms

## 双架构支持

当前 Docker Hub digest 仅确认提供 `linux/amd64`。上游仓库提供 buildx 多架构构建命令，但本项目尚未获得可验证的 arm64 发布镜像，因此暂不作为双架构候选。

当前可验证平台为：

- linux/amd64（x86_64）

镜像按 digest 固定；当前官方 digest 仅确认提供 linux/amd64，不能宣称 arm64 兼容。

## Docker 运行示例

```bash
docker compose up -d
```

Web 界面映射到 NAS 宿主端口 `10625`（容器端口 `80`），应用目录持久化到 `./data:/var/www/html`。

## 配置与数据

- Vvveb CMS 文件与应用配置位于容器 `/var/www/html`，由 `./data` 持久化到 NAS。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Vvveb CMS 上游项目许可证为准。

## 相关链接

- 上游：https://www.vvveb.com
- 镜像：https://hub.docker.com/r/vvveb/vvvebcms

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
