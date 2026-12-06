# NetScope 部署指南

NetScope 由 6 个容器组成：`nginx`（入口）、`backend`（Django）、`collector`（采集）、`frontend`（Next.js）、`redis`、`postgres`。
镜像由 GitHub Actions 自动构建并发布到 GHCR，公开可拉取。

## 选择部署方式

| 场景 | 文件 | 说明 |
|---|---|---|
| **绿联 NAS（4600 Pro / UGOS Pro）** | [`deploy/nas/docker-compose.yml`](deploy/nas/docker-compose.yml) | 端口 8089，路径 `/volume1/docker/netscope`，详见 [deploy/nas/README.md](deploy/nas/README.md) |
| 通用 Linux / 群晖 / 其他 x86 主机 | [`docker-compose.yml`](docker-compose.yml) | 端口 8080，需同目录放 `.env` 与 `nginx.conf` |

## 镜像

```
ghcr.io/1240882294/netscope-gateway:latest    # nginx，配置内置
ghcr.io/1240882294/netscope-backend:latest    # Django + Daphne
ghcr.io/1240882294/netscope-frontend:latest   # Next.js
```

均为 public，无需登录即可拉取。

## 通用部署（非 NAS）

```bash
cp .env.example .env          # 修改 DJANGO_SECRET_KEY
docker compose up -d
```

访问 `http://<主机 IP>:8080`。

## 运维

```bash
docker compose ps                             # 状态
docker compose logs -f backend                # 日志
docker compose down                           # 停止（勿加 -v）
docker compose pull && docker compose up -d   # 更新镜像
```

## 切换到真实 iKuai 路由

在 `.env` 或 compose 的 `x-app-env` 中设置：

```env
DATA_SOURCE=ikuai
IKUAI_ROUTER_URL=http://192.168.1.1
IKUAI_USERNAME=admin
IKUAI_PASSWORD=你的密码
GATEWAY_IP=192.168.1.1
```

`mock` 模式不需要以上任何配置，可直接体验完整界面与数据流。

## 故障排查

见 [deploy/nas/README.md](deploy/nas/README.md) 的「排错」一节，涵盖端口占用、数据目录权限、镜像拉取慢三类常见问题。
