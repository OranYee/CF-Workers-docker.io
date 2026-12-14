![CF-Workers-docker.io](./img.png)

# 🐳 CF-Workers-docker.io：多源 Docker 镜像代理工具

基于 Cloudflare Workers 的容器镜像代理工具，支持 Docker Hub 及常见上游镜像仓库的加速中转，并支持通过 Cloudflare Secrets 绑定个人 Docker Hub 只读 Token 解决共享出口 IP 导致的 `429 Too Many Requests` 限流问题。

> [!WARNING]
> 根据 [Cloudflare 服务条款](https://www.cloudflare.com/zh-cn/terms/) 2.2.1(j)，使用代理类服务可能存在账号合规风险，建议仅限个人或内部环境使用，并配合 `PROXY_TOKEN` 防止被公开扫描或滥用。

---

## 🌐 镜像域名映射

通过 `wrangler.toml` 绑定了以下 8 个自定义子域名（`orangene.cn`），由 `_worker.js` 按域名前缀自动路由：

| 代理域名 | 上游镜像仓库 |
| --- | --- |
| `registry.orangene.cn` | Docker Hub (`registry-1.docker.io`) |
| `quay.orangene.cn` | `quay.io` |
| `k8s.orangene.cn` | `registry.k8s.io` |
| `gcr.orangene.cn` | `gcr.io` |
| `ghcr.orangene.cn` | `ghcr.io` |
| `k8s-gcr.orangene.cn` | `k8s.gcr.io` |
| `cloudsmith.orangene.cn` | `docker.cloudsmith.io` |
| `nvcr.orangene.cn` | `nvcr.io` |

---

## 🚀 部署与认证配置（避免 Docker Hub 429 限流）

### 1. 部署 Worker

项目已包含 `wrangler.toml`（对应 Worker 名称 `cf-workers-docker`，已开启日志与追踪 `observability`）：

```bash
npx wrangler deploy
```

也可直接在 Cloudflare 控制台 **Workers & Pages → `cf-workers-docker`** 中连接本 GitHub 仓库（`main` 分支）实现自动构建部署。

### 2. 配置环境变量与 Secrets（推荐）

Cloudflare Workers 共享出口 IP，匿名拉取 Docker Hub 极易触发 `429`。建议在 Cloudflare 控制台 **Workers & Pages → `cf-workers-docker` → Settings → Variables and Secrets** 中配置以下变量（**切勿将密钥写入仓库代码**）：

| 变量名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `DOCKER_USER` | Plaintext / Secret | 推荐 | Docker Hub 用户名（Docker ID，非邮箱） |
| `DOCKER_PASS` | **Secret** | 推荐 | Docker Hub **Public Repo Read-only** Personal Access Token（PAT） |
| `PROXY_TOKEN` | **Secret** | 推荐 | 自定义代理口令（如 `openssl rand -hex 24`），仅携带匹配 `X-Proxy-Token` 请求头的客户端才使用你的 Docker Hub 独享配额 |
| `URL302` | Plaintext | 可选 | 浏览器访问首页时的 302 跳转地址 |
| `URL` | Plaintext | 可选 | 浏览器访问首页时的伪装地址（设为 `nginx` 则返回默认 Nginx 欢迎页） |
| `UA` | Plaintext | 可选 | 额外屏蔽的爬虫 User-Agent（多个以空格或换行分隔） |

> [!TIP]
> **关于 Docker Hub PAT 过期更新**：在 Docker Hub 生成只读 PAT 时可选 `30 days`、`90 days`、`Custom`（最长 1 年）或 `None`（永不过期）。若设置的 PAT 到期，只需在 Docker Hub 新建 PAT 并在 Cloudflare 控制台更新 `DOCKER_PASS` 即可，**无需修改代码或节点上的 `hosts.toml`**。

---

## ⚙️ 客户端使用方法

### 1. Containerd（Kubernetes 节点推荐）

#### 1.1 确认 `/etc/containerd/config.toml` 已启用 `certs.d`

- **containerd 1.x**：
  ```toml
  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"
  ```
- **containerd 2.x**：
  ```toml
  [plugins.'io.containerd.cri.v1.images'.registry]
    config_path = '/etc/containerd/certs.d'
  ```

如刚修改 `config.toml`，请执行 `sudo systemctl restart containerd`。

#### 1.2 配置 Docker Hub 镜像代理（带 `X-Proxy-Token` 鉴权）

编辑 `/etc/containerd/certs.d/docker.io/hosts.toml`：

```toml
server = "https://registry-1.docker.io"

[host."https://registry.orangene.cn"]
  capabilities = ["pull", "resolve"]
  [host."https://registry.orangene.cn".header]
    X-Proxy-Token = ["替换为你在 Cloudflare 设置的 PROXY_TOKEN"]
```

#### 1.3 一键配置全部 8 个上游仓库

```bash
PROXY_TOKEN="替换为你在 Cloudflare 设置的 PROXY_TOKEN"

declare -A MIRRORS=(
  ["docker.io"]="registry-1.docker.io|registry.orangene.cn"
  ["quay.io"]="quay.io|quay.orangene.cn"
  ["registry.k8s.io"]="registry.k8s.io|k8s.orangene.cn"
  ["gcr.io"]="gcr.io|gcr.orangene.cn"
  ["ghcr.io"]="ghcr.io|ghcr.orangene.cn"
  ["k8s.gcr.io"]="k8s.gcr.io|k8s-gcr.orangene.cn"
  ["docker.cloudsmith.io"]="docker.cloudsmith.io|cloudsmith.orangene.cn"
  ["nvcr.io"]="nvcr.io|nvcr.orangene.cn"
)

for dir in "${!MIRRORS[@]}"; do
  IFS="|" read -r upstream mirror <<< "${MIRRORS[$dir]}"
  sudo mkdir -p "/etc/containerd/certs.d/${dir}"
  if [[ "$dir" == "docker.io" ]]; then
    sudo tee "/etc/containerd/certs.d/${dir}/hosts.toml" >/dev/null <<EOF
server = "https://${upstream}"

[host."https://${mirror}"]
  capabilities = ["pull", "resolve"]
  [host."https://${mirror}".header]
    X-Proxy-Token = ["${PROXY_TOKEN}"]
EOF
  else
    sudo tee "/etc/containerd/certs.d/${dir}/hosts.toml" >/dev/null <<EOF
server = "https://${upstream}"

[host."https://${mirror}"]
  capabilities = ["pull", "resolve"]
EOF
  fi
done
```

#### 1.4 拉取验证

```bash
# K8s / CRI 路径验证
sudo crictl pull docker.io/library/redis:8.6.4-alpine
sudo crictl pull registry.k8s.io/pause:3.9

# 使用 nerdctl（日常管理推荐）
sudo nerdctl -n k8s.io --hosts-dir /etc/containerd/certs.d pull docker.io/library/nginx:alpine

# 使用 ctr（必须显式传 --hosts-dir）
sudo ctr images pull --hosts-dir "/etc/containerd/certs.d" docker.io/library/nginx:alpine
```

> 在 Cloudflare Worker 实时日志中看到 `docker_hub_pull: authMode=authenticated ... ratelimit_limit=200;w=3600` 即表示已成功走个人独享配额。

---

### 2. Docker Engine

#### 直接带域名前缀拉取

```bash
# 如需使用个人 Docker Hub 额度，可先登录（Worker 会自动透传认证头到 auth.docker.io）
docker login registry.orangene.cn

docker pull registry.orangene.cn/library/nginx:alpine
docker pull ghcr.orangene.cn/owner/repo:tag
```

#### 配置全局镜像加速（`/etc/docker/daemon.json`）

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://registry.orangene.cn"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

---

### 3. Podman

编辑 `/etc/containers/registries.conf`：

```toml
unqualified-search-registries = ['docker.io', 'registry.k8s.io', 'k8s.gcr.io', 'gcr.io', 'ghcr.io', 'quay.io']

[[registry]]
prefix = "docker.io"
location = "registry-1.docker.io"
[[registry.mirror]]
location = "registry.orangene.cn"

[[registry]]
prefix = "registry.k8s.io"
location = "registry.k8s.io"
[[registry.mirror]]
location = "k8s.orangene.cn"

[[registry]]
prefix = "k8s.gcr.io"
location = "k8s.gcr.io"
[[registry.mirror]]
location = "k8s-gcr.orangene.cn"

[[registry]]
prefix = "gcr.io"
location = "gcr.io"
[[registry.mirror]]
location = "gcr.orangene.cn"

[[registry]]
prefix = "ghcr.io"
location = "ghcr.io"
[[registry.mirror]]
location = "ghcr.orangene.cn"

[[registry]]
prefix = "quay.io"
location = "quay.io"
[[registry.mirror]]
location = "quay.orangene.cn"
```

---

## 🙏 鸣谢

本项目基于 [cmliu/CF-Workers-docker.io](https://github.com/cmliu/CF-Workers-docker.io) 修改与完善，感谢原项目及社区贡献者：
- [cmliu](https://github.com/cmliu/CF-Workers-docker.io)
- [ciiiii](https://github.com/ciiiii/cloudflare-docker-proxy)
- [muzihuaner](https://github.com/muzihuaner)
