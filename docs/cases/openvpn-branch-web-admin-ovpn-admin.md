# 分支机构VPN账号管理太麻烦？OpenVPN加装免费网页管理面板实战（CentOS 7）

发布时间：2026-11-15 · 晋元网络

![配图](https://www.jyops.cn/assets/img/case_vpn.webp)

导读：客户总部与分支机构之间早已用 OpenVPN 打通，但加减一个员工账号要登录服务器敲一串证书命令，谁在线、谁的证书快到期全靠人肉查。本次服务在不动现有 VPN 架构、不中断业务的前提下，为存量 OpenVPN 加装了开源网页管理面板 ovpn-admin：加人、删人、吊销证书、下载客户端配置、查看在线用户全部在浏览器里点鼠标完成，全程约一小时，VPN 客户端仅重连一次（数秒）。

![配图](https://www.jyops.cn/assets/sec/72_1.webp)

*现状与需求（流程示意图）*

### 一、现状与需求

| 项目 | 现状 |
| --- | --- |
| VPN 服务端 | CentOS 7 + OpenVPN 2.4（yum 手动安装，systemd 托管） |
| 证书体系 | easy-rsa 3.0.8，标准 pki 目录 |
| 加密模式 | tls-auth + AES-256-GCM，UDP 自定义端口 |
| 认证方式 | PAM 系统账号密码 + 共享客户端证书（duplicate-cn） |
| 管理方式 | 纯命令行：easy-rsa 签证书、useradd 建账号，无界面 |

客户诉求很朴素：分支机构人员流动时，总部网管不想再登服务器敲命令，希望有个网页能直接加人、停人、看谁在线。同时明确要求：不能重建 VPN、不能影响现有分支互联。

勘察结论：这套环境恰好满足开源项目 ovpn-admin（GitHub 1.7k star，Apache-2.0 协议，持续维护）的全部前提——easy-rsa 管理证书、tls-auth 模式、OpenVPN 2.4。可以直接接管存量证书库，老用户老证书原样保留。

![配图](https://www.jyops.cn/assets/sec/72_2.webp)

*选型与两个提前踩掉的坑（流程示意图）*

### 二、选型与两个提前踩掉的坑

ovpn-admin 是 Go 编写的单文件程序 + Vue 网页界面：通过 easy-rsa 的 pki 目录签发/吊销证书，通过 OpenVPN 的 management 接口读取在线用户，不需要数据库、不需要 Docker，对存量环境侵入极小。

![配图](https://www.jyops.cn/assets/sec/72_3.webp)

*坑一：Releases 页最新的安装包不是程序（流程示意图）*

### 坑一：Releases 页最新的安装包不是程序

该项目 Releases 页排在最前的 openvpn-admin-0.0.x 实际是 Kubernetes 用的 Helm chart（仅 3KB），真正的 Linux 二进制在 2.0.2 标签下的 ovpn-admin-linux-amd64.tar.gz（约 9.5MB）。下错包会在部署时浪费大量排查时间。

### 坑二：认证模式要先对齐

客户现状是「系统账号密码 + 共享证书」，而 ovpn-admin 的管理逻辑是「一人一张证书」。网页上新建的用户拿到的是证书，若服务器仍强制 PAM 密码验证，新用户光有证书连不上。处置口径二选一：A. 保持现状，网页用于查看在线/管理证书，加人仍建系统账号；B. 去掉 PAM 三行改纯证书模式，加减人全在网页完成（存量客户端需换发配置）。该决策交由客户选择，不影响面板本身的部署。

### 三、实施过程

### 第 1 步：为 OpenVPN 开启管理接口（只监听本机回环，外网不可达）

```
echo 'management 127.0.0.1 ' >> /etc/openvpn/server.conf
systemctl restart openvpn@server
systemctl is-active openvpn@server
```

→ 预期输出 active。重启会让已连接客户端断开数秒后自动重连，属正常现象，提前告知客户即可。

### 第 2 步：下载并验证二进制

```
curl -L -o ovpn-admin.tar.gz https://github.com/palark/ovpn-admin/releases/download/2.0.2/ovpn-admin-linux-amd64.tar.gz
tar xzf ovpn-admin.tar.gz
mv ovpn-admin-linux-amd64 /opt/ovpn-admin/ovpn-admin
chmod +x /opt/ovpn-admin/ovpn-admin
/opt/ovpn-admin/ovpn-admin --version
```

→ 预期输出版本号（该包显示 2.0.0 属正常，与发布标签 2.0.2 不一致是上游打包习惯）。

### 第 3 步：前台试跑，验证能读取存量证书库

```
/opt/ovpn-admin/ovpn-admin --listen.host=127.0.0.1 \
--easyrsa.path=/etc/openvpn/easy-rsa/3.0.8 \
--easyrsa.index-path=/etc/openvpn/easy-rsa/3.0.8/pki/index.txt \
--ovpn.network=/24 --ovpn.server=::udp \
--mgmt=main=127.0.0.1:
```

→ 预期：进程不退出，netstat 可见监听端口。先试跑再固化，避免把错误参数写进系统服务。

### 第 4 步：固化为 systemd 服务（开机自启 + 崩溃自动拉起）

CentOS 7 的 systemd 版本较老（219），不支持 StandardOutput=append: 语法，日志重定向要包一层 bash。服务文件核心内容：

```
[Service]
WorkingDirectory=/opt/ovpn-admin
ExecStart=/bin/bash -c '/opt/ovpn-admin/ovpn-admin  \
>> /opt/ovpn-admin/ovpn-admin.log 2>&1'
Restart=always
RestartSec=5
systemctl daemon-reload
systemctl enable --now ovpn-admin
systemctl status ovpn-admin
```

→ 预期 Active: active (running)。若进入 auto-restart 循环，先看日志 tail -20，最常见原因是试跑的旧进程没停干净、端口被占——杀掉旧进程后服务 5 秒内自动拉起。

### 第 5 步：防火墙按源网段放行（本次排障的重点）

面板上线后客户反馈：SSH 能连服务器，浏览器却打不开面板。逐层排查：程序监听正常 → iptables 规则在位 → firewalld 未运行 → 在服务器网卡上抓包，发现客户端的 SYN 包到达了服务器但没有任何回包。真相：放行规则只写了服务器所在网段，而客户办公电脑在另一个 VLAN 网段，跨网段流量被拒。

```
tcpdump -ni  tcp port      # 服务器抓包，客户端同时发起访问
iptables -I INPUT 1 -p tcp -s /24 --dport  -j ACCEPT
service iptables save                      # CentOS 7 规则持久化，重启不丢
```

→ 预期：放行后浏览器立即打开面板，用户列表完整显示存量证书。

### 四、安全边界（这类面板的红线）

ovpn-admin 作者在文档中明确声明：该面板没有登录认证、未按安全产品设计。因此本次部署坚持三条红线：

1）面板只监听内网 IP，绝不开公网端口；

2）防火墙按源网段白名单放行，只允许办公网段访问；

3）出差等外部场景走 SSH 隧道（ssh -L 本地端口:127.0.0.1:面板端口），零公网暴露。

OpenVPN 的 management 接口同样只绑定 127.0.0.1，外部无法触达。

### 五、结果

| 对比项 | 改造前 | 改造后 |
| --- | --- | --- |
| 加/删 VPN 用户 | 登录服务器敲 easy-rsa 命令 | 网页点按钮，证书自动生成/吊销 |
| 查看在线用户 | 翻 status 日志 | 网页实时列表（约 28 秒刷新） |
| 客户端配置分发 | 手工拼装配置文件 | 网页一键下载成品配置 |
| 证书吊销/恢复 | 命令行多步操作 | 网页一键完成 |
| 业务影响 | — | 仅重启 VPN 一次，客户端数秒自动重连 |
| 新增成本 | — | 0 元（Apache-2.0 开源，无数据库无 Docker） |

### 六、可复用经验

1）先验环境再动手：easy-rsa 版本（≤3.0.8）、tls-auth 模式、OpenVPN 2.4/2.5 是该面板的三个硬前提，一条 ls 和一次 cat 就能确认，不满足就别硬装。

2）下载认准 2.0.2 标签的二进制包：Releases 最新的 0.0.x 是 Helm chart，不是程序。

3）PAM 密码模式与一人一证书的管理逻辑冲突，装前先和客户对齐认证模式，避免「网页加了人却连不上」的售后纠纷。

4）老 systemd 不支持 append: 日志语法，用 bash -c 包一层重定向最稳。

5）「SSH 通但业务端口不通」优先怀疑源网段白名单漏了客户端 VLAN：服务器 tcpdump 看 SYN 有无回包，一分钟定位，别在防火墙规则里空转。

6）无认证的管理面板永远不要暴露公网：内网监听 + 网段白名单 + SSH 隧道，三件套缺一不可。

晋元网络提供企业 IT 运维外包、VPN/内网互联建设、服务器与数据库运维、AI 应用私有化部署等技术服务。本文基于真实交付过程整理，客户信息已脱敏。

官网：www.jyops.cn

---

- 原文出处（完整图文版）：[分支机构VPN账号管理太麻烦？OpenVPN加装免费网页管理面板实战（CentOS 7） - 晋元网络](https://www.jyops.cn/news/openvpn-branch-web-admin-ovpn-admin.html)
- 企业 IT 运维外包、服务器排障与数据救援服务：[晋元网络官网](https://www.jyops.cn/ops.html)
- 智能运维监控平台：[AibotOps](https://www.jyops.cn/products/aibotops.html)
