通过 Docker Compose 部署 Trojan，并在 HTTPS 管理后台维护代理、证书和客户端配置。首次部署建议按下面的顺序操作。

[在线交互演示](https://exp-tools.github.io/trojan-docker/) · [项目 README](https://github.com/EXP-Tools/trojan-docker#readme)

## 目录

- [首次部署](#首次部署)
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
| 443 | Trojan 客户端入口 |
| 8443 | HTTPS 管理后台 |

使用域名时，先配置 A 或 AAAA 记录。也可以留空域名，直接填写公网 IPv4、IPv6 或两者。自动签发要求所有申报的地址都能从公网访问 TCP 80。

~~~bash
git clone https://github.com/EXP-Tools/trojan-docker.git
cd trojan-docker
python3 bin/deploy.py
docker compose ps
~~~

向导会询问证书模式、服务器地址、IPv6-only 选项、端口和两套凭据。密码输入不回显，按回车可随机生成。配置保存在权限为 `600` 的 `.env`。重复运行向导会沿用现有文件。手动配置时可复制 `.env.example`，再运行 `./bin/run.sh` 或 PowerShell 下的 `./bin/run.ps1`。

### 手动配置示例

向导可完成全部配置。需要手动维护时，在项目根目录执行 `cp .env.example .env`，再修改配置。以下域名是占位符，两套密码也须自行设置。

~~~dotenv
DOMAIN=proxy.example.com
PUBLIC_IPV4=
PUBLIC_IPV6=
CERT_MODE=letsencrypt
HTTP_PORT=80
PROXY_PORT=443
ADMIN_PORT=8443
PROXY_USERNAME=proxy
PROXY_PASSWORD='填写独立的代理密码'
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

## 登录与账号

构建完成后，打开向导输出的管理地址。IPv6 裸地址写在方括号内，例如 `https://[你的公网IPv6]:8443/`。

| 配置 | 用途 |
| --- | --- |
| `ADMIN_USERNAME` 和 `ADMIN_PASSWORD` | Web 管理后台登录 |
| `PROXY_USERNAME` | 客户端配置和分享链接的显示名 |
| `PROXY_PASSWORD` | Trojan 客户端连接代理时使用的密码 |

Web 密码和代理密码必须不同。修改 `.env` 后重新运行启动脚本，容器会读取新配置。请将 `.env`、证书私钥和已导出的客户端配置保留在自己控制的设备上。

GitHub Pages 演示页预填 `admin / 123456`。演示操作使用浏览器中的示例数据，实际服务器使用部署时设置的 Web 账号。

## 接入客户端

登录后台，打开「客户端配置」，选择客户端类型及能从客户端访问的服务器地址。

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
| 代理概况 | 启停或重启代理，查看上下行趋势和磁盘占用，清空流量统计或服务日志 |
| 连接会话 | 断开会话，封禁或解除来源 IP/CIDR，分开控制 IPv4 和 IPv6 接入 |
| 证书管理 | 查看签发来源、到期时间和续签结果，强制续签或重新导入 |
| 连通性测试 | 跑预设站点，或输入自定义公网域名查看 HTTPS 状态和耗时 |
| 客户端配置 | 生成二维码、分享链接和 Linux/Windows 配置 |

「最近 7 天接入 IP」按来源去重，显示最近连接时间、累计 TCP 次数和国家或地区。陌生来源可在表内直接封禁。TCP 次数包含探测和普通 HTTPS 回落，适合排查来源变化。IP 归属地由本地 SQLite 数据查询。[DB-IP 国家与地区数据](https://db-ip.com/db/lite.php)

流量统计在内存保留最近 60 分钟。服务日志最多轮转 3 个文件，每个约 5 MiB，每天清理超过 7 天的日志。「强制清理」操作针对服务日志，七天接入记录按自己的保留期清理。

## IPv6-only 部署

部署向导可开启 Linux 宿主机构建网络和 DNS64/NAT64。手动使用时，在 `.env` 配置以下内容。

~~~dotenv
COMPOSE_FILE=docker-compose.yml:compose.ipv6-build.yml:compose.dns64.yml
PREFER_IPV6=1
~~~

具备原生 IPv6 的站点优先使用 IPv6。公共 DNS64/NAT64 为仅提供 IPv4 的域名补充出口，需要由代理端解析域名。`DNS64_PRIMARY`、`DNS64_SECONDARY` 可覆盖默认解析器。[公共 DNS64 服务](https://www.nat64.net/)

若服务器无法直接克隆仓库，可在另一台机器上克隆并运行 `git archive --format=tar.gz -o trojan-docker.tar.gz HEAD`。用 `scp -6` 上传文件，再在服务器解压并运行 `python3 bin/deploy.py`。

## 证书与故障排查

- **管理后台打不开**。先看 `docker compose ps`，确认 8443 已发布并且对应地址族的防火墙规则允许访问。用 IPv6 裸地址时记得方括号。
- **首次登录遇到证书警告**。自动签发完成前会用临时自签证书。查看「证书管理」或服务日志，确认域名解析、公布的公网地址及 TCP 80 到达路径。
- **证书快到期**。域名证书默认进入到期前 30 天时续签。裸 IP 模式使用约 6 天有效期的短期证书，续签窗口为到期前 2 天。后台每 12 小时检查一次续签条件。「强制续签」会立即向证书机构提出新申请，可以用 `./bin/renew_cert.sh` 手动触发常规检查。成功切换证书时，现有代理会话会断开，客户端需要重新连接。
- **已有证书**。设 `CERT_MODE=manual`，将与配置地址匹配的 `fullchain.pem` 和 `privkey.pem` 放入 `cert/`，为容器 UID/GID `10001` 授予所需读取权限。更换后在后台点「重新导入」。
- **客户端连不上**。核对客户端配置所选的地址、代理端口、代理密码和可信证书，检查 IPv4/IPv6 接入开关及来源封禁。先在后台跑连通性测试，再从客户端验证入口。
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

备份 `.env`、手动证书和 Compose 状态卷。保留原 Compose 项目名，更新代码后在项目目录运行下列命令。

~~~bash
docker compose up -d --build --wait
docker compose ps
~~~

从共用一套凭据的旧版升级时，保留代理配置，并在启动新版前补齐独立的 `ADMIN_USERNAME` 与 `ADMIN_PASSWORD`。如果旧版使用宿主机 cron 续证，可在新版自动续证接管后移除旧定时任务。正常停服用 `./bin/stop.sh` 或 `./bin/stop.ps1`，状态卷会保留。
