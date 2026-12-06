# AI 安装与部署手册

这页供在用户指定服务器上安装、升级或验证 trojan-docker 的 AI 助手使用。代码位于 GitHub，`v1.2.0` 对应的预构建镜像是 `expm02/trojan-docker:1.2.0`。 [v1.2.0 Release](https://github.com/EXP-Tools/trojan-docker/releases/tag/v1.2.0) · [Docker Hub](https://hub.docker.com/r/expm02/trojan-docker/tags) · [Wiki 首页](https://github.com/EXP-Tools/trojan-docker/wiki)

## 开始前确认输入

| 输入 | 如何使用 |
| --- | --- |
| 部署主机与架构 | 在目标 Linux 主机运行 `uname -m`。`x86_64` 可使用 Docker Hub 的 `linux/amd64` 镜像。其他架构可尝试在目标机从源码构建，并验证依赖是否可用。 |
| 新装或升级 | 升级时找出原部署目录、Compose 项目名、使用的 `-f` 文件或 `.env` 中的 `COMPOSE_FILE`。沿用部署目录、端口、证书和状态卷。 |
| 从客户端可达的地址 | 使用已解析到服务器的域名，或填写公网 `PUBLIC_IPV4`、`PUBLIC_IPV6`。IPv6 裸地址在 HTTPS URL 中要加方括号。 |
| 证书与网络 | `letsencrypt` 模式要求公布的地址可从公网访问 TCP `80`。如果选择 `manual`，准备 `cert/fullchain.pem`、`cert/privkey.pem`，并让容器 UID/GID `10001` 可读。只有 IPv6 出口时，保留已有的 DNS64/NAT64 设置。 |
| Web 管理账号 | 使用用户指定的管理账号和密码，或用部署向导生成密码。新装时 `.env` 中只需设置 Web 管理凭据，代理用户在后台创建。 |

用以下命令确认当前 Docker 和 Compose 可用，并独立确认主机架构。

~~~bash
uname -m
docker info --format 'Docker Engine {{.ServerVersion}}'
docker compose version
~~~

将 `.env` 保存在部署目录，权限设为 `600`。日志和交付里只报告部署地址、非敏感配置、镜像摘要及检查结果。读取现有 Compose 配置时，用 `config --quiet` 做语法检查，用 `config --images` 查镜像名。

## 新安装

### 使用 Docker Hub 镜像

1. 在新部署目录下载两个 v1.2.0 附件。环境变量模板下载为 `default.env.example`，将其重命名为 `.env`。 [下载 compose.hub.yml](https://github.com/EXP-Tools/trojan-docker/releases/download/v1.2.0/compose.hub.yml) · [下载 .env.example](https://github.com/EXP-Tools/trojan-docker/releases/download/v1.2.0/default.env.example)
2. 用目标服务器的公开地址、证书模式、端口和 Web 管理凭据填写 `.env`；示例中的 `proxy.example.com` 是占位域名。状态卷挂载到容器的 `/var/lib/trojan-gateway`。
3. 从部署目录执行下列命令。已有部署使用自定义项目名时，在每条 `docker compose` 命令中继续传入原 `-p` 参数。

~~~bash
chmod 600 .env
docker compose -f compose.hub.yml config --quiet
docker compose -f compose.hub.yml config --images
docker compose -f compose.hub.yml pull gateway
docker compose -f compose.hub.yml up -d --no-build --wait gateway
docker compose -f compose.hub.yml ps gateway
~~~

### 从源码安装

在目标机的交互式 Linux 终端执行。

~~~bash
git clone https://github.com/EXP-Tools/trojan-docker.git
cd trojan-docker
python3 bin/deploy.py
~~~

向导需要终端输入，部署成功后会打印管理地址。非交互会话可手动准备 `.env`，再运行 `docker compose config --quiet` 和 `docker compose up -d --build --wait gateway`。IPv6-only 源码构建需要加载对应的覆盖文件。 [手动配置示例](https://github.com/EXP-Tools/trojan-docker/wiki#手动配置示例) · [IPv6-only 部署](https://github.com/EXP-Tools/trojan-docker/wiki#ipv6-only-部署)

## 更新现有部署

1. 进入原部署目录，用原 Compose 参数查看 `docker compose ps gateway` 和 `docker compose config --images`。记录当前容器的镜像 ID 或摘要，保存原 `.env`、证书和状态卷备份。
2. 若已使用 Docker Hub 镜像，将现有 `gateway` 的完整镜像引用改为 `expm02/trojan-docker:1.2.0`，包括替换原固定标签或摘要。若有多个 Compose 文件，修改实际生效的 `image` 引用。用原 Compose 参数执行 `pull gateway`，再执行 `up -d --no-build --wait gateway`。
3. 若当前镜像来自源码构建，添加 `compose.image.yml`，并保留原项目名、文件参数及状态卷。确认 `config --images` 已列出 `expm02/trojan-docker:1.2.0`，再拉取和启动。 [镜像切换步骤](https://github.com/EXP-Tools/trojan-docker/wiki#从源码构建切换到-docker-hub-镜像)

已有代理用户和证书随原 `state` 卷保留。单密码旧版升级时，首次启动保留原 `.env` 中的代理凭据，让它迁入状态卷。确认原客户端仍可连接后，可将这两项移出 `.env`，改用后台管理。

## 验证与交付

使用和部署时相同的 Compose 参数。以下示例按 `compose.hub.yml` 写法执行。

~~~bash
docker compose -f compose.hub.yml ps gateway
container=$(docker compose -f compose.hub.yml ps -q gateway)
docker inspect --format '{{.Image}}' "$container"
docker image inspect --format '{{.Id}} {{json .RepoDigests}}' expm02/trojan-docker:1.2.0
~~~

- **镜像与容器**。`gateway` 应为 `healthy`，运行容器的镜像 ID 应与本次拉取的镜像 ID 一致。交付时记录 Docker Hub 摘要。
- **HTTPS 管理页**。按照实际 `ADMIN_PORT` 访问后台，默认 `https://proxy.example.com:8443/`。确认登录页标题为「海伦の禁書目録」。使用裸 IPv6 时形如 `https://[2001:db8::1]:8443/`。浏览器通过 `PROXY_PORT`（默认 `443`）访问时，应跳转到管理入口。
- **系统资源**。登录后打开「代理概况 → 系统资源」，检查 CPU、内存、磁盘读数。内存卡片应显示已用内存、总内存和百分比，大约每 4 秒和其他指标一起刷新。需要核对时，读取宿主机 `/proc/meminfo` 中的 `MemTotal` 和 `MemAvailable`。
- **客户端接入与会话**。在「客户端配置 → 客户端接入」确认 IPv4、IPv6 开关。在「连接会话」确认三张表。使用现有代理账号发起一次真实连接，在「最近 7 天接入会话」核对来源 IP 和「连接账号」。升级前的历史仍保留，账号列显示「未记录」。归属地按可用数据显示国家或地区及城市。
- **代理接入**。新装时在「客户端配置 → 代理用户」创建用户并导出配置。升级时先用现有客户端凭据验证接入，默认端口为 `443`。

交付时说明实际运行的镜像摘要、后台地址及已完成的检查。若只验证了容器和 API，将浏览器验证单独标记为待完成。遇到启动失败，先用原 Compose 参数查看 `ps` 和网关日志。保留原配置和状态卷，按已记录的旧镜像恢复服务后，再定位升级问题。 [证书与故障排查](https://github.com/EXP-Tools/trojan-docker/wiki#证书与故障排查)
