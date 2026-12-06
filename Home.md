通过 Docker Compose 部署 Trojan，并在 HTTPS 管理后台维护代理、证书和客户端配置。首次部署建议按下面的顺序操作。

[v1.0.0 Release](https://github.com/EXP-Tools/trojan-docker/releases/tag/v1.0.0) · [在线交互演示](https://exp-tools.github.io/trojan-docker/) · [项目 README](https://github.com/EXP-Tools/trojan-docker#readme) · [AI 安装与部署手册](https://github.com/EXP-Tools/trojan-docker/wiki/AI-Deployment)

## 目录

- [首次部署](#首次部署)
- [使用 Docker Hub 镜像](#使用-docker-hub-镜像)
- [已有部署升级 Docker Hub 镜像](#已有部署升级-docker-hub-镜像)
- [登录与账号](#登录与账号)
- [接入客户端](#接入客户端)
- [日常管理](#日常管理)
- [IPv6-only 部署](#ipv6-only-部署)
- [证书与故障排查](#证书与故障排查)
- [升级与备份](#升级与备份)

## 首次部署

在 Debian 或 Ubuntu 主机安装 Python 3、Git、Docker Engine 27 或更新版本，以及 Docker Compose 插件。确认当前 SSH 用户可以运行 `docker info` 和 `docker compose version`。[Debian 安装 Docker](https://docs.docker.com/engine/install/debian/) · [Ubuntu 安装 Docker](https://docs.docker.com/engine/install/ubuntu/)

按需在云防火墙和宿主机上放行以下 TCP 端口。云防火墙的 IPv4 与 IPv6 规则通常需要分别设置。

| 默认端口 | 用途 |
| --- | --- |
| 80 | HTTP 入口与 Let's Encrypt HTTP-01 验证 |
| 443 | Trojan 客户端入口。浏览器打开这个端口时，会收到跳往管理后台的 HTTPS 重定向 |
| 8443 | HTTPS 管理后台入口。浏览器可直接打开，用 Web 账号登录并管理代理用户、会话、证书和客户端配置 |

### 管理后台端口

默认可用 `https://proxy.example.com:8443/` 直接打开管理后台，也可从 `https://proxy.example.com/` 跳转过去。使用裸 IPv6 时，把地址放在方括号里，例如 `https://[2001:db8::1]:8443/`。示例地址请替换为实际的服务器地址。

若需改后台端口，在 `.env` 中设置 `ADMIN_PORT=18443`，然后按部署方式重新运行启动命令。浏览器的直达地址和代理入口的跳转目标将使用 `18443`，云防火墙及服务器防火墙也要允许访问该端口。Trojan 客户端使用 `PROXY_PORT` 指定的端口，默认 `443`。

使用域名时，先配置 A 或 AAAA 记录。也可以留空域名，直接填写公网 IPv4、IPv6 或两者。自动签发要求所有申报的地址都能从公网访问 TCP 80。

~~~bash
git clone https://github.com/EXP-Tools/trojan-docker.git
cd trojan-docker
python3 bin/deploy.py
docker compose ps
~~~

新版向导会询问证书模式、服务器地址、IPv6-only 选项、端口和 **Web 管理账号与密码**。密码输入不回显，按回车可随机生成。配置保存在权限为 `600` 的 `.env`。部署成功后，命令行会打印可打开的后台地址。重复运行向导会沿用现有文件，并再次打印管理地址。

新部署的 `.env` 仅包含 Web 管理凭据和服务器设置，代理账号和密码在后台创建。

### 手动配置示例

向导可完成全部配置。手动维护时，在项目根目录执行 `cp .env.example .env`，再修改配置。请将示例域名和 Web 密码替换成自己的值。

~~~dotenv
DOMAIN=proxy.example.com
PUBLIC_IPV4=
PUBLIC_IPV6=
CERT_MODE=letsencrypt
HTTP_PORT=80
PROXY_PORT=443
ADMIN_PORT=8443
ADMIN_USERNAME=admin
ADMIN_PASSWORD='填写独立的管理密码'
~~~

Linux 启动及检查

~~~bash
chmod 600 .env
docker compose config --quiet
./bin/run.sh
docker compose ps
~~~

Windows PowerShell 的手动启动命令为 `.\bin\run.ps1`。只需构建镜像时使用 `./bin/build.sh` 或 `.\bin\build.ps1`。改变宿主机 HTTP 端口后，自动签发仍需要公网 TCP 80 转发到验证入口。

## 使用 Docker Hub 镜像

`v1.0.0` 对应的镜像是 `expm02/trojan-docker:1.0.0`，适用于 `linux/amd64`。在独立部署目录保存上面的 `.env` 示例，替换域名和 Web 密码，再把下面的内容保存为 `compose.hub.yml`，即可从该目录部署。 [Docker Hub 1.0.0](https://hub.docker.com/r/expm02/trojan-docker/tags?name=1.0.0)

~~~yaml
services:
  gateway:
    image: expm02/trojan-docker:1.0.0
    init: true
    restart: unless-stopped
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    env_file: .env
    ports:
      - "${HTTP_PORT:-80}:8080"
      - "${PROXY_PORT:-443}:4443"
      - "${ADMIN_PORT:-8443}:8443"
    volumes:
      - state:/var/lib/trojan-gateway
      - ./cert:/cert-import:ro
    tmpfs:
      - /run/trojan:uid=10001,gid=10001,mode=0700,size=32m
      - /tmp:uid=10001,gid=10001,mode=0700,size=16m
    logging:
      driver: none
    healthcheck:
      test: [CMD, curl, --fail, --silent, "http://127.0.0.1:9000/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s

volumes:
  state:

networks:
  default:
    enable_ipv6: true
~~~

~~~bash
chmod 600 .env
docker compose -f compose.hub.yml pull gateway
docker compose -f compose.hub.yml up -d --no-build --wait gateway
docker compose -f compose.hub.yml ps gateway
~~~

用示例中的默认端口部署后，管理地址是 `https://你的域名:8443/`。使用裸 IPv6 时，在地址两侧加方括号，例如 `https://[你的公网IPv6]:8443/`。如果修改了 `ADMIN_PORT`，打开对应的新端口。手动证书按下文放入 `cert/`，Let's Encrypt 模式需要公网 TCP 80 可达。

以后更新镜像时，按下方的[已有部署升级步骤](#已有部署升级-docker-hub-镜像)操作。

## 已有部署升级 Docker Hub 镜像

以下步骤将已有部署切换到 `expm02/trojan-docker:latest`。在原部署目录执行，沿用原 Compose 项目名、配置文件、`.env` 和 `state` 命名卷，以保留代理用户、证书和运行设置。容器重建期间，现有代理会话会短暂断开。

### 已在使用 Docker Hub 镜像

在现有 `compose.hub.yml` 中把 `services.gateway.image` 改为 `expm02/trojan-docker:latest`。原镜像引用带有固定版本或 `@sha256:…` 时，替换完整引用。若此前通过 `-p` 指定了项目名，或用了多个 `-f` 配置文件，继续沿用原参数，并确认 `config --images` 输出 `expm02/trojan-docker:latest`。

~~~bash
docker compose -f compose.hub.yml config --images
docker compose -f compose.hub.yml pull gateway
docker compose -f compose.hub.yml up -d --no-build --wait gateway
docker compose -f compose.hub.yml ps gateway
~~~

`pull` 从 Docker Hub 拉取 `latest`，`up` 使用该镜像重建容器并等待健康检查通过。之后再次更新时，直接重复这组命令即可。需要固定在 v1.0.0 的部署可继续使用 `expm02/trojan-docker:1.0.0`。

### 从源码构建切换到 Docker Hub 镜像

在原部署目录保存 `compose.image.yml`，内容如下。

~~~yaml
services:
  gateway:
    image: expm02/trojan-docker:latest
~~~

在 Linux 上，把 `compose.image.yml` 追加到现有 `.env` 中的 `COMPOSE_FILE` 列表末尾。若原配置只使用默认的 `docker-compose.yml`，可设置 `COMPOSE_FILE=docker-compose.yml:compose.image.yml`。若一直通过 `-f` 传入文件，把 `-f compose.image.yml` 加到原列表末尾。保留已有 DNS64 等覆盖文件。如果旧版 `.env` 里有代理账密，按[升级与备份](#升级与备份)的步骤完成迁移。

~~~bash
docker compose config --images
docker compose pull gateway
docker compose up -d --no-build --wait gateway
docker compose ps gateway
~~~

`config --images` 中应看到 `expm02/trojan-docker:latest`。以上示例使用 `.env` 中的 `COMPOSE_FILE`。若采用 `-f`，在每条命令中继续带上相同的文件参数。

### 确认升级生效

1. 看 `docker compose ps gateway`，确认服务为 `healthy`。如果用 `compose.hub.yml` 部署，在 `docker compose` 后加 `-f compose.hub.yml`。项目名或文件有自定义时，继续带上相同的参数。
2. 比较运行容器的镜像 ID 与刚拉取的 `latest` 镜像 ID。两个 ID 相同，表示容器已使用本次拉取的镜像。
3. 登录原管理地址，在「客户端配置 → 客户端接入」确认 IPv4、IPv6 开关，在「连接会话」确认「已封禁 IP」「最近 7 天接入会话」「当前活动会话」三张表。用原有代理账号发起一次连接，并在历史表中核对账号。首次下载归属地数据库需要时间。

~~~bash
# 此处以 compose.hub.yml 为例，其他安装方式请使用原 Compose 参数。
container=$(docker compose -f compose.hub.yml ps -q gateway)
docker inspect --format '{{.Image}}' "$container"
docker image inspect --format '{{.Id}} {{json .RepoDigests}}' expm02/trojan-docker:latest
~~~

## 登录与账号

![海伦の禁書目録登录页（在线演示）](https://raw.githubusercontent.com/EXP-Tools/trojan-docker/7f93b51da69960a937179fae6120c81cd25b6a68/docs/screenshots/login.jpg)

打开管理地址，在「海伦の禁書目録」用 `.env` 中的 `ADMIN_USERNAME` 和 `ADMIN_PASSWORD` 登录。进入「客户端配置 → 代理用户」。

1. **创建**。输入用户名称。代理密码可以自己填写，或留空由后台随机生成。每个用户使用独立密码，代理密码与 Web 管理密码必须不同。
2. **冻结和解冻**。点击该用户的「冻结」，其原有二维码、链接和配置随即无法接入。点击「解冻」后，可用原密码连接。
3. **删除**。点击「删除」并确认，撤销并移除该用户的密码。如需让对方重新接入，应创建用户并发放新密码。

所有代理用户共用同一监听端口，默认 `443`。用户数据保存在状态卷的 `proxy-users.json`，文件权限为 `600`。生效时 Trojan 会短暂重载，其他用户可用原凭据重新连接。请把导出的配置只发给对应用户，并妥善保管 `.env`、证书私钥和状态卷备份。

GitHub Pages 演示页预填 `admin / 123456`。演示操作使用浏览器中的示例数据，实际服务器使用部署时设置的 Web 账号。

## 接入客户端

登录后台，打开「客户端配置」，选择启用的代理用户、客户端类型及能从客户端访问的服务器地址。

在页面顶部的「客户端接入」切换 IPv4 或 IPv6。开启后允许对应地址族接入，关闭后拒绝该地址族的新代理连接并断开现有代理会话。代理访问网站时的出口地址由服务器网络配置决定。

- **Shadowrocket 和 v2rayN**各有对应的导入格式。生成对应二维码扫码，或复制原始链接导入。
- **Linux 服务器**下载 `trojan-client.json`。在 Debian 或 Ubuntu 客户端安装 `trojan`、`ca-certificates` 和 `curl`，给配置文件设置 `600` 权限，再启动 Trojan。
- **Windows 命令行**把 `trojan-client.json` 和 `cacert.pem` 放在 `trojan.exe` 同一目录。在该目录打开 PowerShell 启动 Trojan。[Trojan Windows 发布包](https://github.com/trojan-gfw/trojan/releases/tag/v1.16.0) · [CA 证书包](https://curl.se/docs/caextract.html)

Linux 启动及验证命令

~~~bash
sudo apt update
sudo apt install trojan ca-certificates curl
chmod 600 trojan-client.json
trojan -c trojan-client.json
# 以下命令在另一个终端运行
curl --noproxy '' --proxy socks5h://127.0.0.1:1080 -I https://www.google.com/generate_204
~~~

Windows 启动及验证命令

~~~powershell
.\trojan.exe -c .\trojan-client.json
# 以下命令在另一个 PowerShell 窗口运行
curl.exe --noproxy localhost --proxy socks5h://127.0.0.1:11080 -I https://www.google.com/generate_204
~~~

命令行配置默认只监听本机 SOCKS5 端口。`socks5h` 会把网站域名交给代理解析。使用自有 CA 时，将该 CA 加入客户端使用的信任链，保留 TLS 证书校验。访问仅有 IPv6 地址的代理服务器时，客户端也需要能连接该公网 IPv6。

## 日常管理

| 菜单 | 常用操作 |
| --- | --- |
| 代理概况 | 启停或重启代理，查看上下行趋势、宿主机 CPU、内存和状态卷文件系统使用率，清空流量统计或服务日志 |
| 客户端配置 | 切换 IPv4 和 IPv6 客户端接入，管理用户，按用户导出二维码、分享链接和 Linux/Windows 配置 |
| 连通性测试 | 跑预设站点，或输入自定义公网域名查看 HTTPS 状态和耗时 |
| 连接会话 | 管理已封禁 IP，查看最近 7 天接入会话和连接账号，查看或断开当前活动会话 |
| 证书管理 | 查看签发来源、到期时间和续签结果，强制续签或重新导入 |

流量统计在内存保留最近 60 分钟。服务日志最多轮转 3 个文件，每个约 5 MiB，每天清理超过 7 天的日志。「强制清理」操作针对服务日志，七天接入记录按自己的保留期清理。

「系统资源」显示宿主机的 CPU 使用百分比、内存已用量和总量，以及服务数据卷所在文件系统的已用容量和总容量。内存和磁盘都显示使用百分比，三项在同一次状态轮询中刷新，通常约每 4 秒一次。代理缓存和日志各自显示实际占用字节数。

内存读数来自 Linux 的 `/proc/meminfo`。已用量等于 `MemTotal - MemAvailable`，使用率等于已用量除以总量。`MemAvailable` 会计入可回收的缓存，可用 `grep -E '^Mem(Total|Available):' /proc/meminfo` 核对总量和可用量。

### 连接会话

- **已封禁 IP**。输入 IP 或 CIDR 添加封禁，可在表内逐条解封。封禁按来源生效，覆盖该来源的所有代理账号，并断开匹配的活动会话。
- **最近 7 天接入会话**。按来源 IP 和连接账号汇总认证成功且已建立转发的连接。同一 IP 使用多个账号时，各账号分行显示最近连接时间、累计次数和归属地。可从表内直接封禁来源。
- **当前活动会话**。查看来源 IP、连接时间和上下行流量，可断开指定会话或封禁来源。

Trojan 客户端使用密码认证。后台根据通过认证的凭据对应到代理账号，历史中的账号归因只保存账号 ID 和名称。账号删除后，该账号的旧记录仍按 7 天的规则保留。升级前已记录的连接继续显示，「连接账号」列为「未记录」。

归属地由本地 DB-IP 数据提供，显示国家或地区及城市。缺少城市数据时显示国家或地区。城市为估算位置，仅供参考。 [DB-IP City Lite](https://db-ip.com/db/download/ip-to-city-lite)

## IPv6-only 部署

部署向导可开启 Linux 宿主机构建网络和 DNS64/NAT64。手动使用时，在 `.env` 配置以下内容。

~~~dotenv
COMPOSE_FILE=docker-compose.yml:compose.ipv6-build.yml:compose.dns64.yml
PREFER_IPV6=1
~~~

具备原生 IPv6 的站点优先使用 IPv6。公共 DNS64/NAT64 为仅提供 IPv4 的域名补充出口，需要由代理端解析域名。`DNS64_PRIMARY`、`DNS64_SECONDARY` 可覆盖默认解析器。[公共 DNS64 服务](https://www.nat64.net/)

若服务器无法直接克隆仓库，可在另一台机器上克隆并运行 `git archive --format=tar.gz -o trojan-docker.tar.gz HEAD`。用 `scp -6` 上传文件，再在服务器解压并运行 `python3 bin/deploy.py`。

## 证书与故障排查

- **管理后台打不开**。先看 `docker compose ps`，确认 `ADMIN_PORT` 已发布（默认 `8443`），并且对应地址族的防火墙规则允许浏览器访问该端口。用 IPv6 裸地址时记得方括号。
- **首次登录遇到证书警告**。自动签发完成前会用临时自签证书。查看「证书管理」或服务日志，确认域名解析、公布的公网地址及 TCP 80 到达路径。
- **证书快到期**。域名证书默认进入到期前 30 天时续签。裸 IP 模式使用约 6 天有效期的短期证书，续签窗口为到期前 2 天。后台每 12 小时检查一次续签条件。「强制续签」会立即向证书机构提出新申请，可以用 `./bin/renew_cert.sh` 手动触发常规检查。成功切换证书时，现有代理会话会断开，客户端需要重新连接。
- **已有证书**。设 `CERT_MODE=manual`，将与配置地址匹配的 `fullchain.pem` 和 `privkey.pem` 放入 `cert/`，为容器 UID/GID `10001` 授予所需读取权限。更换后在后台点「重新导入」。
- **客户端连不上**。核对客户端配置所选的地址、代理端口、代理密码和可信证书，检查「客户端配置 → 客户端接入」中的 IPv4/IPv6 开关及「连接会话」中的来源封禁。先在后台跑连通性测试，再从客户端验证入口。
- **站点返回 HTTP 403**。服务器已得到目标站点的 HTTP 响应，继续排查目标站点的访问策略。IPv6-only 部署测试仅 IPv4 站点时，先核对 DNS64/NAT64 和客户端的远端域名解析。

运行中的网关可用以下命令读取服务日志。

~~~bash
docker compose exec -T gateway tail -n 80 /var/lib/trojan-gateway/logs/gateway.log
~~~

如果容器无法启动，可从命名卷读取日志。

~~~bash
docker compose run --rm --no-deps --entrypoint tail gateway -n 80 /var/lib/trojan-gateway/logs/gateway.log
~~~

## 升级与备份

备份 `.env`、手动证书和 Compose 状态卷。使用预构建镜像的部署请按[已有部署升级 Docker Hub 镜像](#已有部署升级-docker-hub-镜像)更新。继续从源码构建时，保留原 Compose 项目名，更新代码后在项目目录运行下列命令。

~~~bash
docker compose up -d --build --wait
docker compose ps
~~~

从单代理密码版本升级时，首次启动请保留旧 `.env` 的 `PROXY_USERNAME` 和 `PROXY_PASSWORD`，并配置独立的 Web 管理凭据。新版会把旧代理凭据迁入状态卷。确认后台出现原代理用户、原客户端能连接后，即可从 `.env` 移除这两项，以后在后台维护代理用户。如果旧版使用宿主机 cron 续证，可在新版自动续证接管后移除旧定时任务。正常停服用 `./bin/stop.sh` 或 `./bin/stop.ps1`，状态卷会保留。
