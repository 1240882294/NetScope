# NetScope · NAS 部署（绿联 4600 Pro）

在绿联云 NAS（UGOS Pro，x86-64）上用 Docker 跑 NetScope。无爱快路由器时使用 `mock` 模拟数据，功能完整。

## 前置条件

- NAS 已启用 Docker（UGOS Pro 自带）
- 内存 ≥ 4GB（8GB 更宽裕，实测占用约 300MB）
- 能访问 `ghcr.io`（国内网络慢时见文末「镜像拉取慢」）

## 部署

### 方式一：Docker 图形界面（推荐）

1. 把本目录的 `docker-compose.yml` 放到 `/volume1/docker/netscope/`
2. 打开 **Docker → 项目 → 创建项目**
   - 项目名称：`netscope`
   - 项目路径：选择 `docker/netscope`
   - Compose 来源：指向该目录下的 `docker-compose.yml`
3. 点 **部署**，等待 1～2 分钟

### 方式二：SSH

```bash
cd /volume1/docker/netscope
docker compose up -d
docker compose ps          # 6 个服务应为 running / healthy
```

### 访问

```
http://<NAS 局域网 IP>:8089
```

首次启动后端建表约需 40～60 秒，期间页面短暂 502 属正常。

## 服务构成

| 服务 | 作用 | 对外端口 |
|---|---|---|
| nginx | 反向代理（配置内置在镜像中） | **8089** |
| backend | Django + Daphne，REST API | 无 |
| collector | 数据采集（mock / ikuai） | 无 |
| frontend | Next.js 页面 | 无 |
| redis | 实时缓冲 + 缓存 | 无 |
| db | PostgreSQL 持久化 | 无 |

数据落在 `/volume1/docker/netscope/data/{db,redis,static}`，**备份只需打包 `data/db`**。

## 常用命令

```bash
docker compose logs -f backend        # 查看日志
docker compose down                   # 停止（勿加 -v，会删数据）
docker compose pull && docker compose up -d   # 更新镜像
```

## 排错

**端口被占用**（`port is already allocated`）
改 compose 中 nginx 的 `- "8089:80"`，把 8089 换成空闲端口，重启项目。

**db 反复重启、日志报 `Permission denied`**

```bash
sudo chown -R 70:70 /volume1/docker/netscope/data/db
sudo chown -R 999:999 /volume1/docker/netscope/data/redis
docker compose restart db redis
```

**镜像拉取慢**（ghcr.io 在境外）

```bash
docker pull docker.m.daocloud.io/1240882294/netscope-gateway:latest
docker tag  docker.m.daocloud.io/1240882294/netscope-gateway:latest \
            ghcr.io/1240882294/netscope-gateway:latest
```

backend / frontend 同理。再执行 `docker compose up -d`，本地已有镜像不会重复下载。

## 配置项

全部变量在 compose 的 `x-app-env` 中，均带默认值，可直改也可用同目录 `.env` 覆盖：

| 变量 | 默认 | 说明 |
|---|---|---|
| `DATA_SOURCE` | `mock` | `mock` 模拟 / `ikuai` 真实路由 |
| `PACKET_BUFFER_MAX` | `5000` | 实时缓冲条数，内存紧张可降至 2000 |
| `BROADCAST_INTERVAL_MS` | `400` | 前端刷新间隔（毫秒） |
| `POSTGRES_PASSWORD` | 已随机生成 | 改后需重建 db 容器 |
