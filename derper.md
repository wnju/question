# 自建 Tailscale 纯IP访问的 derp 中继服务器

---

**Tailscale** 的核心作用是**让你在不同网络下的设备，像在同一个局域网里一样直接、安全地互联**。它基于 WireGuard 协议，优先尝试建立点对点（P2P）直连，只有直连失败时，才会通过中继服务器（DERP）转发流量。

### 🧭 Tailscale 的常见用途：

- **随时连 NAS / 家里电脑**：出门在外也能连家里的群晖/飞牛等 NAS、访问 WebDAV 或 SMB 共享、远程桌面（RDP）甚至网络唤醒。
- **开发与运维**：SSH 连云服务器或内网机器、传文件、访问 Docker 里的本地后台，不用把端口暴露到公网上。
- **异地组网 / 子网路由**：把两地的路由器或小主机串起来，顺带访问对方局域网里没装客户端的设备（比如打印机、摄像头）。
- **出口节点（Exit Node）**：让流量走指定节点出去，在公共 Wi-Fi 下多一层保护或统一出口

### 🐢 国内不稳定的根源：

当两台国内设备无法直连时，Tailscale 会启用 **DERP 中继**作为兜底，**官方中继节点全在境外，绕路严重** 。 ↩



- **自建国内 DERP 中继是最佳方案，效果最确定**

实测可将中继延迟从 **300ms 以上降到 20ms 以内**。

***你需要准备***：一台国内云服务器（1核1G的轻量主机就足够）、距离你越近越好。



- **更轻量的方案：Peer Relay（对等中继）**

如果你已经有一台带公网 IP 的国内 VPS 并加入了 Tailscale 网络，可以不用完整部署 DERP，而是让它充当 **Peer Relay**。这是一种更轻量的中继方式，复用原生 WireGuard 的 UDP 通道转发流量。

操作上，只需在 VPS 上开放一个 UDP 端口（如 40000），执行 `tailscale set --relay-server-port=40000`，并在 ACL 中配置授权即可。

---

### 一、安装tailscale

**1. windwos电脑安装**
   下载安装文件：[download](https://tailscale.com/download)
   先在官网上注册，完成安装后通过绑定链接进行绑定，并点击Desable key expiry，这样绑定就是永久失效了



**2. 服务器安装**

```bash
curl -fsSL https://tailscale.com/install.sh | sh

# 完成安装后通过绑定链接进行绑定，并点击Desable key expiry
```



**3. tailscale 常用命令**
  3.1. 启动、登录与断开

```bash
sudo tailscale up       # 启动并关联账号（首次会输出授权链接）。
sudo tailscale up --auth-key=tskey-...    # 使用 Auth Key 无交互接入节点。
sudo tailscale login    # 登录/切换账号。
sudo tailscale down     # 断开 Tailscale 连接（保留节点身份）。
sudo tailscale logout   # 登出并从当前 tailnet 移除节点。
```

  3.2. 状态、IP 与连通性排查

```bash
tailscale status       # 查看组网成员、在线状态、流量及是直连（`direct`）还是中继（`relay` / `DERP`）。
tailscale ip           # 查看本机分配的 IPv4/IPv6；加 `-4` 只看 IPv4，或传主机名查对端 IP（如 `tailscale ip raspberrypi`）。
tailscale ping <目标主机名或IP>    # 探测延迟并观察是否能从 DERP 打洞升级为直连。
tailscale netcheck    # 检查本机 NAT 类型、UDP 连通性与各 DERP 节点延迟。 
```

  3.3. 子网路由与出口节点（Exit Node）

```bash
# 宣告子网路由
sudo tailscale up --advertise-routes=192.168.1.0/24    #（需先开启内核转发并在控制台批准路由）。

# 接收子网路由
sudo tailscale up --accept-routes

# 设为出口节点
sudo tailscale up --advertise-exit-node    #（需在控制台批准）。

# 使用出口节点并保留局域网访问
sudo tailscale set --exit-node=<节点IP或名> --exit-node-allow-lan-access=true

查看/推荐出口节点
tailscale exit-node list / tailscale exit-node suggest
```

  3.4. 传文件（Taildrop）与设备集成

```bash
tailscale file cp <文件> <目标主机>:    # 向同网设备发送文件。
sudo tailscale file get <保存目录>     # 接收端拉取保存。
```

---

### 二、搭建derp服务器

**1. 刷新软件列表、升级软件**

```bash
apt update && apt upgrade
```

**2. 安装必备工具**

```bash
apt install -y wget git openssl curl
```

**3. 安装go**
   下载最新版go，[go1.27.5.linux-amd64.tar.gz](https://go.dev/dl/)

```bash
wget https://go.dev/dl/go1.27.5.linux-amd64.tar.gz

rm -rf /usr/local/go && tar -C /usr/local -xzf go1.20.5.linux-amd64.tar.gz

export PATH=$PATH:/usr/local/go/bin

go version	# 测试
# 返回 go version go1.27.5 linux/amd64

# 添加go目录到PATH
echo "export PATH=$PATH:/usr/local/go/bin" >> /etc/profile
source /etc/profile
```

国内添加代理

```bash
go env -w GO111MODULE=on
go env -w GOPROXY=https://goproxy.cn,direct
```

**4. 下载编译derper**

```bash
go install tailscale.com/cmd/derper@main

cd /root/go/pkg/mod/tailscale.com@v1.107.0-pre.0.20261220165208-9f221eac4410/cmd/derper

nano cert.go
```

注释掉前面3行代码

```go
func (m *manualCertManager) getCertificate(hi *tls.ClientHelloInfo) (*tls.Certificate, error) {
        // if hi.ServerName != m.hostname && !m.noHostname {
        //      return nil, fmt.Errorf("cert mismatch with hostname: %q", hi.ServerName)
        // }

        // Return a shallow copy of the cert with a capacity-clamped chain
        // so callers can never mutate the manager's long-lived certificate.
        certCopy := *m.cert
        certCopy.Certificate = slices.Clip(certCopy.Certificate)
        return &certCopy, nil
}
```

重新编译

```bash
go build -o /etc/derp/derper
cd
ls /etc/derp/derp
看是否有derper文件
```

**5. 生成自签证书**

```bash
# 这个域名随意编写，不起访问作用，只用来启动derper服务
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes -keyout /etc/derp/derp.myself.com.key -out /etc/derp/derp.myself.com.crt -subj "/CN=derp.myself.com" -addext "subjectAltName=DNS:derp.myself.com"

# 验证：
ls /etc/derp/derp
这是包含derper  derp.myself.com.crt  derp.myself.com.key 3个文件

# 如果有域名和证书，也指定自己的域名证书，这样就可以使用原版文件，不用修改上面代码重新编译了。
```

**6. 启动derp服务**
   创建derp.service文件

```bash
cat > /etc/systemd/system/derp.service <<EOF
[Unit]
Description=TS Derper
After=network.target
Wants=network.target
[Service]
User=root
Restart=always
ExecStart=/etc/derp/derper -hostname derp.myself.com -a :10803 -http-port -1 -stun-port=10804 -certmode manual -certdir /etc/derp --verify-clients
RestartPreventExitStatus=1
[Install]
WantedBy=multi-user.target
EOF

# 自行修改端口
# 10803是https端口，默认443
# 10804是STUN端口, 默认3478
```

启动derp

```bash
systemctl enable derp
systemctl start derp
```

> 浏览器里输入：`https://服务器IP:10803`,会有返回



**7. 登陆tailscale.com,修改JSON editor**

```bash
"derpMap": {
        "OmitDefaultRegions": true,
        "Regions": {
            "901": {
                "RegionID":   901,
                "RegionCode": "Myself",
                "RegionName": "Myself Derper",
                "Nodes": [
                    {
                        "Name":             "901a",
                        "RegionID":         901,
                        "DERPPort":         10803,
                        "STUNPort":         10804,
                        "IPv4":             "服务器IP",
                        "InsecureForTests": true,
                    },
                ],
            },
        },
    },
 

            "1":  null,
            "2":  null,
            "3":  null,
            "4":  null,
            "5":  null,
            "6":  null,
            "7":  null,
            "8":  null,
            "9":  null,
            "10": null,
            "11": null,
            "12": null,
            "13": null,
            "14": null,
            "15": null,
            "16": null,
            "17": null,
            "18": null,
            "19": null,
            "20": null,
            "21": null,
            "22": null,
            "23": null,
            "24": null, 
            "25": null,
```

**现在在本地电脑上测试**

```bash
tailscale netcheck
```

正常状态!
[状态图片](img/derp01.png)

```bash
tailscale status
```

正常状态!
[状态图片](img/derp_ok.png)



报错状态!
[状态图片](img/derp_err.png)



说明前面哪个环节弄错了。

```bash
tailscale ping 100.xx.xx.xx
# 能看到延时
```
