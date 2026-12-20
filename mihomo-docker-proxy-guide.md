# 国内 Linux 主机使用 mihomo 代理拉取 Docker 镜像及安装 GitHub 开源软件完整指南

> 适用环境：Debian / Ubuntu，systemd，mihomo 以混合代理端口 `7890` 运行。  
> 目标：让 Docker 守护进程、GitHub 下载工具、安装脚本内部下载都能稳定走代理。

---

## 目录

1. 安装 mihomo

2. 配置文件与 systemd 服务

3. 故障排查：服务反复重启

4. 验证代理可用性

5. 配置 Docker 守护进程使用代理

6. 安装 GitHub 开源软件时使用代理

7. 安装脚本内部下载不走代理的问题

8. 切换 mihomo 节点

9. Web 管理面板

10. 自动切换节点

11. 安全与注意事项

12. 快速排查表

---

## 1. 安装 mihomo

mihomo 是 Clash 的活跃分支，支持 VLESS、Hysteria2 等新协议。

### 1.1 确定系统架构

```bash
uname -m
```

常见结果：`x86_64` 对应 `amd64`，`aarch64` 对应 `arm64`。

### 1.2 下载并安装

以 `amd64` 为例，`arm64` 请替换下载链接中的 `amd64`：

```bash
curl -Lo /tmp/mihomo.gz \
 https://github.com/MetaCubeX/mihomo/releases/download/v1.19.35/mihomo-linux-amd64-compatible-v1.19.35.gz

gunzip /tmp/mihomo.gz
chmod +x /tmp/mihomo
sudo mv /tmp/mihomo /usr/local/bin/mihomo
```

文件地址更新成最新的。

验证：

```bash
mihomo -v
```

应输出版本号。

---

## 2. 配置文件与 systemd 服务

### 2.1 准备 `/etc/mihomo/config.yaml`

```bash
mixed-port: 7890    # 同时提供 HTTP/SOCKS5 代理，Docker 代理将指向此端口
allow-lan: fals     # 仅本机使用，无需开放到局域网
mode: rule
log-level: info

# 管理 API，供节点切换和 Web 面板使用
external-controller: 127.0.0.1:9090
# secret: "设置一个强密码"

proxies:
  - name: "your-node"
    type: vless
    server: your.server.ip
    port: 443
    # ... 其余参数

# 以下为你的节点、代理组、规则等内容，请替换为你自己的配置
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "your-node"

rules:
  - MATCH,PROXY
```

说明：

- `mixed-port: 7890` 同时提供 HTTP 和 SOCKS5 代理。

- `allow-lan: false` 表示仅本机使用，更安全。

- 如果节点服务器 IP 也在代理规则中，建议将其设为 `DIRECT`，避免回环。

- 如果后续要通过浏览器直接访问服务器 IP 的 Web 面板，`external-controller` 需要改为 `0.0.0.0:9090`，并务必设置 `secret`。

### 2.2 创建 systemd 服务

```bash
sudo mkdir -p /etc/mihomo
# 确保 config.yaml 已放入 /etc/mihomo/

sudo tee /etc/systemd/system/mihomo.service > /dev/null <<'EOF'
[Unit]
Description=mihomo Daemon (Clash Meta)
After=network.target NetworkManager.service systemd-networkd.service

[Service]
Type=simple
LimitNOFILE=1000000
Restart=always
ExecStartPre=/usr/bin/sleep 1s
ExecStart=/usr/local/bin/mihomo -d /etc/mihomo
ExecReload=/bin/kill -HUP $MAINPID

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now mihomo
```

查看状态：

```bash
sudo systemctl status mihomo
```

查看日志：

```bash
journalctl -u mihomo -n 20
```

---

## 3. 故障排查：服务反复重启

如果 `journalctl` 显示 mihomo 启动后很快退出，然后 systemd 自动拉起，形成循环，最常见原因是：

**`geoip.metadb` 缺失或损坏，mihomo 尝试从 GitHub 自动下载超时。**

### 3.1 前台运行获取完整错误

先停掉服务：

```bash
sudo systemctl stop mihomo
```

然后前台运行：

```bash
/usr/local/bin/mihomo -d /etc/mihomo
```

观察最后几行输出，重点看是否有 `geoip.metadb`、`download`、`timeout`、`dial tcp` 等字样。按 `Ctrl+C` 结束。

### 3.2 手动放置 `geoip.metadb`

检查文件：

```bash
ls -lh /etc/mihomo/geoip.metadb
```

正常大小约 6–9 MB。如果不存在或大小为 0，手动下载：

```bash
sudo curl -L -o /etc/mihomo/geoip.metadb \
  https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geoip.metadb
```

如果服务器直连 GitHub 仍失败，可在其他可访问的机器下载后通过 `scp` 传到 `/etc/mihomo/`。

meta-rules-dat文件下载地址：[https://github.com/MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)

### 3.3 检查端口占用

```bash
sudo ss -lntp | grep 7890
```

如果 7890 被占用，停掉占用进程，或修改 `config.yaml` 中的 `mixed-port`。

### 3.4 校验 YAML 语法

```bash
python3 -c "import yaml; yaml.safe_load(open('/etc/mihomo/config.yaml'))"
```

无报错表示 YAML 语法合法。常见问题包括 Tab 缩进、特殊字符未加引号。

### 3.5 调整 systemd 重启策略

避免错误配置下无限秒级重启，推荐：

```
[Service]
Restart=on-failure
RestartSec=5s
```

并确保：

```
[Unit]
After=network-online.target
Wants=network-online.target
```

修改后：

```bash
sudo systemctl daemon-reload
sudo systemctl restart mihomo
```

---

## 4. 验证代理可用性

```bash
curl -x http://127.0.0.1:7890 -I https://www.google.com
```

应返回 `HTTP/2 200` 或类似成功响应。

也可以检查 API：

```bash
curl http://127.0.0.1:9090/version
```

应返回 mihomo 版本 JSON。

---

## 5. 配置 Docker 守护进程使用代理

Docker 守护进程不会自动继承 shell 环境变量。推荐通过 `/etc/docker/daemon.json` 配置。

### 5.1 推荐方式：`daemon.json`

编辑或创建：

```bash
sudo vim /etc/docker/daemon.json
```

内容：

```json
{
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1,.local,.internal"
  }
}
```

如果私有镜像仓库在内网，将其域名或 IP 加入 `no-proxy`。

重启 Docker：

```bash
sudo systemctl restart docker
```

验证：

```bash
docker info | grep -i proxy
```

应看到：

```
HTTP Proxy: http://127.0.0.1:7890
HTTPS Proxy: http://127.0.0.1:7890
```

测试拉取：

```bash
docker pull hello-world
docker pull alpine:latest
```

### 5.2 备选方式：systemd drop-in

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d

sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf > /dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7890"
Environment="HTTPS_PROXY=http://127.0.0.1:7890"
Environment="NO_PROXY=localhost,127.0.0.1,.local,.internal"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

注意：`daemon.json` 中的代理配置优先于环境变量。

---

## 6. 安装 GitHub 开源软件时使用代理

### 6.1 临时使用：单条命令

适合偶尔下载一个 Release 或克隆仓库。

```bash
# curl 下载 GitHub Release
curl -x http://127.0.0.1:7890 -LO \
  https://github.com/owner/repo/releases/download/v1.0/app.tar.gz

# wget
wget -e use_proxy=yes -e https_proxy=http://127.0.0.1:7890 \
  https://github.com/...

# git clone
git -c http.proxy=http://127.0.0.1:7890 \
  clone https://github.com/owner/repo.git
```

注意：这种方式只对当前这一条命令生效。

### 6.2 推荐：Shell 环境变量

`curl`、`wget`、`git`、`pip`、`npm`、`go`、`cargo` 等大多数工具都会读取环境变量。

创建 `/etc/profile.d/proxy.sh`：

```bash
sudo tee /etc/profile.d/proxy.sh > /dev/null <<'EOF'
export http_proxy="http://127.0.0.1:7890"
export https_proxy="http://127.0.0.1:7890"
export all_proxy="socks5h://127.0.0.1:7890"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export ALL_PROXY="$all_proxy"
export no_proxy="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,.internal"
export NO_PROXY="$no_proxy"
EOF

source /etc/profile.d/proxy.sh
```

要点：

- 大小写都设置，兼容不同工具。

- `socks5h://` 表示 DNS 解析也交给代理，避免污染。

- `no_proxy` 必须包含内网段和 `127.0.0.1`，避免访问本机或内网仓库时绕行代理。

- 只对交互式 shell 生效，systemd 服务、cron 等不会自动继承。

验证：

```bash
env | grep -i proxy
curl -I https://github.com
```

### 6.3 各工具独立配置（环境变量不生效或不方便时）

#### Git 全局代理

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

只让 GitHub 走代理：

```bash
git config --global http.https://github.com.proxy http://127.0.0.1:7890
```

取消：

```bash
git config --global --unset http.proxy
```

#### curl 配置文件

```bash
echo 'proxy = "http://127.0.0.1:7890"' >> ~/.curlrc
```

#### wget 配置文件

```bash
cat >> ~/.wgetrc <<'EOF'
use_proxy = on
https_proxy = http://127.0.0.1:7890
http_proxy = http://127.0.0.1:7890
EOF
```

#### pip（从 GitHub 安装时有用）

```bash
pip install --proxy http://127.0.0.1:7890 \
  git+https://github.com/owner/repo.git
```

也可写入 `~/.config/pip/pip.conf`：

```yaml
[global]
proxy = http://127.0.0.1:7890
```

如果只是安装 PyPI 包，国内镜像通常更快，可与代理并存。

#### npm

```bash
npm config set proxy http://127.0.0.1:7890
npm config set https-proxy http://127.0.0.1:7890
```

#### apt（Debian/Ubuntu）

apt 不读取 `http_proxy` 环境变量，需要单独配置：

```bash
sudo tee /etc/apt/apt.conf.d/99proxy > /dev/null <<'EOF'
Acquire::http::Proxy "http://127.0.0.1:7890";
Acquire::https::Proxy "http://127.0.0.1:7890";
EOF
```

#### systemd 服务（daemon 类程序）

systemd 启动的服务**不读 shell 环境变量**。像 Docker 那样，为具体服务加 drop-in：

<service>

```bash
sudo mkdir -p /etc/systemd/system/<service>.service.d

sudo tee /etc/systemd/system/<service>.service.d/proxy.conf > /dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7890"
Environment="HTTPS_PROXY=http://127.0.0.1:7890"
Environment="NO_PROXY=localhost,127.0.0.1,.local,.internal"
EOF

sudo systemctl daemon-reload
sudo systemctl restart <service>
```

Docker 已通过 `daemon.json` 配置，不需要重复。

### 6.4 安装 GitHub 开源软件的常见场景对照

| 安装方式                                         | 是否自动走代理              | 说明                  |
| -------------------------------------------- | -------------------- | ------------------- |
| `curl -LO .../releases/download/...`         | 配环境变量后自动             | 最常用                 |
| `wget ...`                                   | 配环境变量后自动             | 同上                  |
| `git clone https://github.com/...`           | 配环境变量或 `git config`  | 建议 `git config`     |
| `pip install git+https://github.com/...`     | 配环境变量自动              | 也可 `--proxy`        |
| `go install github.com/...@latest`           | 读取 `HTTPS_PROXY`     | 也可配 `GOPROXY`       |
| `cargo install --git https://github.com/...` | 读取 `HTTPS_PROXY`     | —                   |
| `npm install github:owner/repo`              | 需 `npm config` 或环境变量 | —                   |
| Docker 拉镜像                                   | 不读 shell 环境变量        | 已用 `daemon.json` 配置 |

---

## 7. 安装脚本内部下载不走代理的问题

### 7.1 为什么外层 `-x` 不够

```bash
curl -x http://127.0.0.1:7890 -LO https://example.com/install.sh
bash install.sh
```

`-x` 只作用于下载 `install.sh` 的那一条 `curl`。脚本执行时启动的是新的子进程，内部如果执行：

```bash
curl -fsSL https://github.com/.../app.tar.gz -o app.tar.gz
wget https://github.com/.../app.tar.gz
```

这些内部命令不会自动走代理，仍然可能超时。

### 7.2 正确做法：把环境变量注入执行脚本的 shell

#### 写法一：先下载脚本，再带环境变量执行

```bash
curl -x http://127.0.0.1:7890 -LO https://example.com/install.sh

sudo env http_proxy=http://127.0.0.1:7890 \
         https_proxy=http://127.0.0.1:7890 \
         NO_PROXY=localhost,127.0.0.1 \
         bash install.sh
```

#### 写法二：管道执行

```bash
curl -x http://127.0.0.1:7890 -fsSL https://example.com/install.sh \
  | sudo env http_proxy=http://127.0.0.1:7890 \
             https_proxy=http://127.0.0.1:7890 \
             bash
```

左侧 `-x` 只负责下载脚本，右侧 `sudo env ... bash` 负责让脚本内部走代理。

#### 写法三：先 export，再执行

```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890

sudo -E bash install.sh
```

如果 `sudo -E` 被拒绝，改用显式传入：

```bash
sudo env http_proxy=$http_proxy https_proxy=$https_proxy bash install.sh
```

### 7.3 注意事项

1. **`sudo` 默认清空环境变量**  
     直接 `sudo bash install.sh` 会丢失你 shell 中的代理变量。应使用 `sudo env VAR=... bash` 或 `sudo -E`。

2. **脚本内部使用 `apt-get` 时不读环境变量**  
     需要依赖 `/etc/apt/apt.conf.d/99proxy`，或显式加：

```bash
sudo apt-get -o Acquire::http::Proxy=http://127.0.0.1:7890 install ...
```

3. **嵌套下载要逐层传递环境变量**  
     只要环境变量存在，内部 `curl`、`wget`、`git` 会继承；但每层 `sudo` 都要注意重新注入。

### 7.4 验证脚本确实走了代理

```bash
sudo env | grep -i proxy
```

或调试执行：

```bash
sudo env http_proxy=http://127.0.0.1:7890 \
         https_proxy=http://127.0.0.1:7890 \
         bash -x install.sh 2>&1 | grep -iE 'curl|wget|proxy'
```

也可以临时将 mihomo 的 `log-level` 改为 `debug`，然后：

```bash
journalctl -u mihomo -f
```

观察是否有对应域名的连接进入。

---

## 8. 切换 mihomo 节点

### 8.1 开启外部控制器

在 `/etc/mihomo/config.yaml` 中确保：

```yaml
external-controller: 127.0.0.1:9090
# secret: "你的密码"
```

# secret: "你的密码"

重启：

```bash
sudo systemctl restart mihomo
```

验证：

```bash
curl http://127.0.0.1:9090/version
```

如果设置了 `secret`，后续请求需要加：

```bash
-H "Authorization: Bearer 你的密码"
```

### 8.2 查看代理组和节点

```bash
curl -s http://127.0.0.1:9090/proxies | python3 -m json.tool | less
```

**退出 `less` 按 `q`。**

常用 `less` 按键：

| 按键                    | 作用                   |
| --------------------- | -------------------- |
| `q`                   | 退出                   |
| `↑` / `↓` 或 `k` / `j` | 上下滚动                 |
| `空格` / `b`            | 下一页 / 上一页            |
| `g` / `G`             | 跳到开头 / 结尾            |
| `/关键词`                | 向下搜索，`n` 下一个，`N` 上一个 |
| `?关键词`                | 向上搜索                 |
| `h`                   | 帮助                   |

如果不想进入 `less`，可以用 Python 过滤：

```bash
curl -s http://127.0.0.1:9090/proxies | python3 -c "
import sys, json
d = json.load(sys.stdin)['proxies']
for name, p in d.items():
    if p['type'] in ('Selector','URLTest','Fallback','LoadBalance'):
        print(f\"{name}  [{p['type']}]  now={p.get('now')}\")
"
```

### 8.3 通过 API 切换节点

假设代理组名为 `PROXY`，目标节点为 `香港-01`：

```bash
curl -X PUT http://127.0.0.1:9090/proxies/PROXY \
  -H "Content-Type: application/json" \
  -d '{"name":"香港-01"}'
```

如果设置了 `secret`：

```bash
curl -X PUT http://127.0.0.1:9090/proxies/PROXY \
  -H "Authorization: Bearer 你的密码" \
  -H "Content-Type: application/json" \
  -d '{"name":"香港-01"}'
```

验证：

```bash
curl -s http://127.0.0.1:9090/proxies/PROXY \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['now'])"
```

注意：通过 API 切换的节点，在 mihomo 重启后会恢复为配置文件中的默认选择。需要持久生效时，修改 `config.yaml` 中对应代理组的顺序，或使用持久化配置。

---

## 9. Web 管理面板

Web 面板都是纯前端应用，通过 `external-controller` API 与 mihomo 通信。

### 9.1 Metacubexd（首选）

MetaCubeX 官方维护，功能最全，支持 mihomo 的代理组类型、Rule Provider、DNS 查询日志、连接详情、延迟排序等。

**公共实例：**

```
https://metacubex.github.io/metacubexd
```

打开后填写：

- **API Base URL**：`http://服务器IP:9090`，或通过 SSH 隧道时填 `http://127.0.0.1:9090`

- **Secret**：`config.yaml` 中设置的 `secret`

**Docker 自托管：**

```bash
docker run -d --restart always -p 8080:80 \
  --name metacubexd \
  ghcr.io/metacubex/metacubexd
```

浏览器访问：

```bash
http://服务器IP:8080
```

### 9.2 Yacd-meta（经典稳定）

MetaCubeX 从经典 Yacd fork 并适配 mihomo，功能成熟。

公共实例：

```
https://yacd.metacubex.one
```

填入 API 地址和 Secret 即可。适合只需要切换节点、查看连接、测延迟的场景。

### 9.3 Zashboard（现代 UI）

社区新生代面板，界面现代，支持多实例管理、节点延迟历史趋势图、规则测试与调试。

适合在意界面观感，或需要同时管理多台服务器 mihomo 的场景。

### 9.4 其他轻量选择

- **Razord-meta**：极简，只有节点列表和一键切换，适合路由器、嵌入式设备。

- **3m-ui**：自托管轻量服务端面板，侧重 Listener、用户、订阅和运行状态管理。

### 9.5 连接面板前的关键检查

1. 如果浏览器直接访问服务器 IP，`external-controller` 不能只写 `127.0.0.1:9090`，应改为：

```yaml
external-controller: 0.0.0.0:9090
```

  如果只在本机通过 SSH 隧道访问，保持 `127.0.0.1` 更安全。

2. 监听 `0.0.0.0` 时务必设置 `secret`，否则 API 会暴露给整个网络。

---

## 10. 自动切换节点

如果希望 mihomo 自动选择节点，可在 `proxy-groups` 中使用自动策略。

### 10.1 `url-test`

定期测试延迟，自动选择最低延迟节点：

```yaml
proxy-groups:
  - name: "AUTO"
    type: url-test
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    proxies:
      - "香港-01"
      - "新加坡-01"
      - "日本-01"
```

### 10.2 `fallback`

按顺序使用节点，当前节点不可用时切换到下一个：

```yaml
proxy-groups:
  - name: "FALLBACK"
    type: fallback
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    proxies:
      - "香港-01"
      - "新加坡-01"
```

自动组也可以通过 API 或 Web 面板手动锁定节点，但下次测试周期可能被自动选择覆盖。需要持久锁定时应使用 `select` 组。

---

## 11. 安全与注意事项

- `external-controller` 绑定 `0.0.0.0` 时必须设置 `secret`，并尽量通过防火墙限制来源 IP。

- Docker 代理使用 `127.0.0.1:7890`，不要将 mihomo 代理端口直接暴露公网。

- `no_proxy` 必须包含 `localhost`、`127.0.0.1` 和内网网段，避免内网访问绕行代理。

- `geoip.metadb` 应放在 `/etc/mihomo/`，与 systemd 中 `-d /etc/mihomo` 一致。

- 安装脚本内部下载走代理的关键是：把 `http_proxy` / `https_proxy` 注入执行脚本的 shell，而不是只给外层下载命令加 `-x`。

- `sudo` 默认清空环境变量，注意使用 `sudo env ...` 或 `sudo -E`。

- `apt` 不读取环境变量，需要单独配置 `Acquire::http::Proxy`。

---

## 12. 快速排查表

| 现象                    | 排查动作                                                                        |
| --------------------- | --------------------------------------------------------------------------- |
| mihomo 服务反复重启         | `systemctl stop mihomo` 后前台运行 `/usr/local/bin/mihomo -d /etc/mihomo` 看完整错误  |
| 启动报 `geoip.metadb` 缺失 | 手动下载到 `/etc/mihomo/geoip.metadb`，确认大小约 6–9 MB                               |
| 端口冲突                  | `ss -lntp \| grep 7890`                                                     |
| YAML 语法错误             | `python3 -c "import yaml; yaml.safe_load(open('/etc/mihomo/config.yaml'))"` |
| 代理本身不通                | `curl -x http://127.0.0.1:7890 -I https://www.google.com`                   |
| Docker 拉镜像不走代理        | `docker info \| grep -i proxy`，检查 `/etc/docker/daemon.json`                 |
| 安装脚本内部下载失败            | 用 `sudo env http_proxy=... https_proxy=... bash install.sh` 注入环境变量          |
| 脚本内 `apt-get` 不走代理    | 配置 `/etc/apt/apt.conf.d/99proxy`                                            |
| `less` 看完 JSON 退不出    | 按 `q`                                                                       |
| Web 面板连不上 API         | 检查 `external-controller` 绑定地址、`secret`、防火墙                                  |
| API 切换节点重启后失效         | 修改 `config.yaml` 默认顺序，或使用持久化配置                                              |
| 内网仓库访问异常              | 检查 `no_proxy` / `NO_PROXY` 是否包含内网地址                                         |
