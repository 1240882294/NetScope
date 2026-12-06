# NetScope 部署到绿联 NAS（Docker Compose）

适用于：绿联 4600 Pro（x86-64 / 8GB 内存），无 iKuai 路由器（使用 mock 模拟数据源）。

---

## 一、前提

- NAS 已安装 **Docker** 应用（UGOS Pro → 应用中心 → Docker）
- 内存建议 ≥ 4GB（本项目实测峰值约 1.2–1.5GB）
- 已开启 SSH（可选，用于命令行部署；也可用 Docker 图形界面的「项目」导入 compose）

---

## 二、部署步骤（图形界面 / 项目方式）

### 1. 准备配置文件

在 NAS 的 `docker/netscope/` 目录下准备两个文件：

- `docker-compose.yml`（本仓库根目录的这个文件）
- `.env`（由 `.env.example` 复制并修改）
- `nginx.conf`（本仓库根目录的这个文件）

### 2. 修改 `.env`

```bash
cp .env.example .env
```

必改项：

| 变量 | 说明 |
|------|------|
| `DJANGO_SECRET_KEY` | 生成强随机串：`openssl rand -hex 32`，把结果填入 |

其余保持默认即可（数据库、Redis 连接串使用 compose 服务名 `db` / `redis`，无需改 IP）。

### 3. 创建项目

在 UGOS Pro 的 Docker 应用中：

1. 打开 **Docker → 项目 → 创建**
2. 项目名称填写：`netscope`
3. 上传 / 粘贴 `docker-compose.yml` 的内容
4. 按向导完成创建并启动

> 若使用 SSH 命令行，进入 `docker/netscope/` 目录执行：
> ```bash
> docker compose up -d
> ```

### 4. 访问

浏览器打开：

```
http://<你的 NAS IP>:8080
```

首次启动需 1–2 分钟（数据库迁移 + 依赖初始化），之后会出现开屏动画，随后进入全球网络图谱界面。

---

## 三、镜像说明

compose 中的镜像来自你的 GitHub 镜像空间（GHCR）：

| 服务 | 镜像 |
|------|------|
| backend / collector | `ghcr.io/1240882294/netscope-backend:latest` |
| frontend | `ghcr.io/1240882294/netscope-frontend:latest` |
| redis | `redis:7-alpine`（官方） |
| db | `postgres:15-alpine`（官方） |
| nginx | `nginx:1.27-alpine`（官方） |

> 如果 NAS 拉取 ghcr.io 镜像失败（网络原因），可将镜像 pull 到本地后导入，或改用 Registry 镜像加速。

镜像由仓库内的 **GitHub Actions**（`.github/workflows/docker-publish.yml`）自动构建：每次推送 `backend/`、`frontend/` 或 `Dockerfile.*` 的改动，都会在 GitHub 云端重新构建并推送 `latest` 到 GHCR。你也可以在仓库 **Actions** 页面手动点 **Run workflow** 触发重建。

---

## 四、常用运维命令

```bash
# 查看状态
docker compose ps

# 查看日志
docker compose logs -f backend
docker compose logs -f collector

# 停止 / 启动
docker compose down
docker compose up -d

# 更新镜像后重启
docker compose pull
docker compose up -d
```

---

## 五、从 mock 切换到真实 iKuai 路由（将来）

1. 修改 `.env`：`DATA_SOURCE=ikuai`，并填写 `IKUAI_ROUTER_URL` / `IKUAI_USERNAME` / `IKUAI_PASSWORD` / `LISTEN_PORTS`
2. compose 中 collector 服务的 `environment` 里 `DATA_SOURCE` 改为 `ikuai`（或删除该行让它读 `.env`）
3. `docker compose up -d --force-recreate collector`

> 当前镜像不含 GeoLite2 数据库文件；真实模式下 Geo 走内置 API + 降级源，可满足基本定位需求。

---

## 六、故障排查

| 现象 | 处理 |
|------|------|
| 页面打开空白 / 一直转圈 | 等 1–2 分钟让后端完成迁移；查看 `docker compose logs backend` |
| API 请求失败 | 确认 nginx 正常：`docker compose logs nginx`；确认 backend 健康 |
| 没有数据流动 | 确认 collector 在运行：`docker compose ps` 中 `netscope-collector` 状态为 Up |
| 拉取镜像超时 | 配置 Docker 镜像加速器，或手动导入镜像 |
