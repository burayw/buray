# 家庭主机远程唤醒与远程串流实战指南


> 场景：家中有一台台式游戏主机（局域网内用 Sunshine + Moonlight 串流），一台 24 小时开机的威联通 NAS。目标是在外网用手机或笔记本**远程唤醒主机**并**串流使用**，全程以图形界面操作为主。  
> 实施时间：2026-12-13 至 2026-12-18。整理日期：2026-12-18。

---

## 一、方案总览

### 1.1 最终架构

整套方案分三层，各司其职：

| 层   | 组件                   | 角色                     | 载体                           |
| --- | -------------------- | ---------------------- | ---------------------------- |
| 唤醒层 | UpSnap               | 图形化发送 WoL 魔术包          | 威联通 NAS（Docker，host 网络）      |
| 组网层 | EasyTier             | 把手机、笔记本、主机、NAS 组成虚拟局域网 | NAS 自建入口节点 + 各端客户端           |
| 串流层 | Sunshine / Moonlight | 主机推流、终端观看              | 游戏主机装 Sunshine，终端装 Moonlight |

远程操作流程：外网终端连入 EasyTier → 浏览器打开 UpSnap 唤醒主机 → 主机开机后自动连入 EasyTier → Moonlight 通过虚拟 IP 串流。

![](https://img.buray.top/blog/img/1a8eefb6-d15a-491e-ad72-980baa985b26.webp)

### 1.2 为什么需要 NAS 常开

网络唤醒（WoL）依赖**二层广播的魔术包**，目标主机关机时网卡只认得同一个局域网里的广播帧。三层 VPN 无法转发二层广播，所以必须有一台局域网内常开的设备代为发送——这里由 24 小时开机的 NAS 承担。

出处：WoL 魔术包为以太网广播帧的技术说明见 Wake-on-LAN 概述（Wikipedia, "Wake-on-LAN," *Wikipedia*, en.wikipedia.org/wiki/Wake-on-LAN，访问于 2026-12-13）。

---

## 二、部署步骤

![](https://img.buray.top/blog/img/ad305e24-9fbe-4dae-97b3-c5af21be46c0.webp)

### 2.1 NAS 端安装 UpSnap（图形化唤醒）

安装方式：威联通 Container Station 中用 Docker Compose YAML。镜像用 GHCR 源，因为本机拉取 Docker Hub 的 `registry-1.docker.io` 超时。

最终配置（文件 `upsnap-ghcr.yaml`）：

```yaml
services:
  upsnap:
    image: ghcr.io/seriousm4x/upsnap:latest
    container_name: upsnap
    restart: unless-stopped
    network_mode: host
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /share/Container/upsnap:/app/pb_data
```

关键点：

1. **必须用 `network_mode: host`**。UpSnap 要往局域网发二层广播，桥接网络发不出去。
2. **首次管理员从容器日志创建**。UpSnap 5.4.0 起，首个超级管理员不再走初始化表单，而是从容器日志里取一条一次性链接创建。日志里的 `http://0.0.0.0:8090/...` 要把 `0.0.0.0` 换成 NAS 内网 IP 再访问。
3. **不要进 PocketBase 后台**。管理后台路径是 `/_/`，那是 PocketBase 管理界面，创建管理员和日常操作都在 UpSnap 根路径 `http://NAS内网IP:8090/`。
4. **中文界面**：UpSnap 主界面右上角头像 → Edit account → Language 选 Chinese (China)。
5. **添加主机**：填入主机的 MAC 地址与局域网 IP，保存后即可点按钮唤醒；先在内网测试成功再做远程。

远程关机的补充说明：UpSnap 官方远程关机需在设备配置里填 shutdown command（如 Windows 的 `net rpc shutdown`），本项目未使用，主机端也没配。

### 2.2 游戏主机侧 WoL 设置

- BIOS：开启 PCI-E 设备唤醒（ Wake on LAN / PCI-E Wake ），关闭 ErP（节能模式，会断电断网导致唤不醒）。
- Windows：设备管理器 → 网卡属性 → 电源管理 → 勾选“允许此设备唤醒计算机”；电源选项里关闭快速启动（本项目所用系统无此选项，判定不影响）。

### 2.3 EasyTier 异地组网

#### 2.3.1 选型经过

最初建议 Tailscale，但用户因国外账号与海外中继访问麻烦而放弃，改用国产开源 EasyTier（LGPL-3.0，无需注册账号）。实测发现官方公共节点已大面积失效：

- `public.easytier.cn` 域名 NXDomain（官方已停服）
- `8.148.29.206` 连接超时
- 社区节点 `et.gbc.moe` 等在 NAS 侧报 `HostUnreachable`

结论：不要依赖公共节点。

#### 2.3.2 最终方案：NAS 自建入口节点

用户有公网 IPv6 + DDNS（`home.example.com`），让 NAS 自己当入口节点，其余所有设备都指向这个入口。这样不依赖任何第三方节点。

NAS 端最终配置（文件 `easytier-qnap.yaml`，凭证已脱敏为占位符）：

```yaml
services:
  easytier:
    image: ghcr.io/easytier/easytier:latest
    hostname: easytier-nas
    container_name: easytier
    restart: unless-stopped
    network_mode: host
    cap_add:
      - NET_ADMIN
      - NET_RAW
    environment:
      - TZ=Asia/Shanghai
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - /etc/machine-id:/etc/machine-id:ro
    command: >
      -i 10.144.144.10
      --hostname easytier-nas
      --network-name <你的网络名>
      --network-secret <你的网络密码>
```

- **无 `-p` 参数**：NAS 作为入口节点，不再指向任何公共节点。
- 监听端口：TCP/UDP 11010（主），另有 wg/ws 11011、quic/wss 11012、faketcp 11013；有网络名+密码鉴权。11011/11012 属于默认全协议监听的额外暴露面，如需收紧可在 command 里加 `--listeners` 限定，本项目未改动。
- 网络名与密码在 NAS、手机、笔记本、主机四端必须一致；密码不在本文档记录，以各端实际填写为准。

#### 2.3.3 各端配置

统一参数（除虚拟 IP 外四端相同）：

| 字段       | 值                                                   |
| -------- | --------------------------------------------------- |
| 网络名      | 与 NAS 一致                                            |
| 网络密码     | 与 NAS 一致                                            |
| 节点/服务器地址 | `tcp://home.example.com:11010`、`udp://home.example.com:11010` |

虚拟 IP 分配（不可重复）：

| 设备                  | 虚拟 IP         |
| ------------------- | ------------- |
| NAS                 | 10.144.144.10 |
| 手机（荣耀 Magic4）       | 10.144.144.11 |
| 笔记本                 | 10.144.144.12 |
| 游戏主机      | 10.144.144.13 |

- **手机端**：荣耀 Magic4（arm64）装官方 `app-arm64-release.apk`，节点填上面两条地址，虚拟 IP 填 `.11`。
- **电脑端**：Win10 装官方 GUI（v2.6.4），表单填网络名、密码、两条节点地址、虚拟 IP，点“运行网络”。
- **游戏主机开机自启**：官方 GUI v2.6.4 没有内置开机自启开关（见踩坑清单），最终用官方 `install.cmd` 脚本把 EasyTier 装成 **Windows 系统服务**，实现后台运行、开机自动入网、无需登录。安装后在 PowerShell 里选 CLI 模式，参数填：

```text
-i 10.144.144.13 --network-name <你的网络名> --network-secret <你的网络密码> -p tcp://home.example.com:11010 -p udp://home.example.com:11010
```

出处（Windows 服务安装）：EasyTier, "安装为 Windows 服务," *EasyTier 官方文档*, easytier.cn/guide/network/install-as-a-windows-service.html（访问于 2026-12-13）。

#### 2.3.4 开机自启的验证

装成系统服务后分两步验证，两步均已通过，开机自启闭环：

1. **服务接管验证（已完成）**：退出 GUI 后，在笔记本或手机的节点列表确认 `10.144.144.13`（游戏主机）在线。实测在线，p2p 直连、延迟约 6ms、丢包 0%，说明后台服务已接管，GUI 那条可以彻底退出。
2. **重启回连验证（已完成）**：重启游戏主机后不登录 Windows，待完全启动，经用户确认 `.13` 在节点列表中自动重新出现，说明开机后无需人工干预即可入网。

结论：游戏主机的 EasyTier 已实现后台运行、开机自动入网，开机自启需求完成。

### 2.4 QuFirewall 安全加固

#### 2.4.1 端口暴露问题

初次从真正外网扫描（扫描源与 NAS 分属不同 IPv6 `/64` 前缀），发现 `111/139/445/2049/8090/11010/11011/11012` 全部 OPEN。其中 445/139/111/2049 是文件服务端口（勒索软件常见入口），8090 是 UpSnap 管理页，都不应暴露公网。

#### 2.4.2 加固规则

在 QuFirewall 的 IPv6 规则加：

- 允许：`11010` TCP + UDP（来源任意，置于拒绝规则之上）
- 拒绝：`111`、`445`、`139`、`2049`（TCP + UDP）、`8090` TCP（来源任意）
- 虚拟网访问：IPv4 规则允许来源 `10.144.144.0/24` 访问 TCP 8090（供手机经虚拟 IP 打开 UpSnap）

规则顺序：从上到下匹配，放行规则必须排在“拒绝所有”之前。

#### 2.4.3 规则保存（易踩坑）

QuFirewall 没有“保存”按钮。要让规则生效需两级确认：规则窗口点“应用” → 配置文件窗口点“应用” → 弹窗点“是”。窗口底部按钮被遮挡时，用 `Ctrl + 0` 恢复浏览器缩放、最大化窗口或 `F11` 全屏即可看到。

### 2.5 公网端口扫描验证

#### 2.5.1 两个方法学教训

1. **先确认扫描源与目标的 IPv6 前缀不同**。若两者同属一个 `/64`，流量可能根本没出局域网，扫描结果无效。本项目曾据此误判“裸奔”，后更正。
2. **PowerShell 扫描 IPv6 要用对方法**。`TcpClient.ConnectAsync("ipv6字符串", port)` 字符串重载和 `[IPAddress]::Parse + ConnectAsync` 都会把所有端口误判为 closed；可靠做法是 `Socket(InterNetworkV6) + BeginConnect`，或直接用 `Test-NetConnection`。本项目靠交叉验证才发现“全 closed”是假象。

#### 2.5.2 最终结果

加固后从真正公网复扫：仅 `11010/11011/11012`（EasyTier）OPEN，其余全部 closed，包括 `111/139/445/2049/8090`。高危文件服务端口与 UpSnap 管理页的公网暴露已消除。

### 2.6 终端串流与快捷入口

- **Moonlight 手机版**：荣耀 Magic4 装官方 Android 版（当前 v12.2，`app-nonRoot-release.apk`，未 root 用这个）。打开后右上角“+”手动输入游戏主机虚拟 IP `10.144.144.13` 添加主机。  
  出处：Moonlight, "Releases · moonlight-stream/moonlight-android," *GitHub*, github.com/moonlight-stream/moonlight-android/releases（访问于 2026-12-13）。
- **UpSnap 桌面快捷方式**：UpSnap 是网页，不能当 App 安装，但可在手机浏览器里“添加到主屏幕”。Chrome 为右上角三点 → 添加到主屏幕；荣耀自带浏览器在菜单里找“添加到桌面”。前提：点图标前 EasyTier 必须先连上，因为快捷方式指向虚拟 IP `10.144.144.10`。

---

## 三、网络规划速查表

| 项目                  | 值                                                   |
| ------------------- | --------------------------------------------------- |
| DDNS 域名             | `home.example.com`（仅 AAAA 记录 → 公网 IPv6）          |
| 入口节点                | `tcp://home.example.com:11010`、`udp://home.example.com:11010` |
| 虚拟网段                | 10.144.144.0/24                                     |
| NAS / 手机 / 笔记本 / 主机 | .10 / .11 / .12 / .13                               |
| 需公网放行的端口            | 11010 TCP+UDP（EasyTier）                             |
| 需公网封堵的端口            | 111、139、445、2049、8090                               |
| UpSnap 内网地址         | `http://10.144.144.10:8090/`（走虚拟网）                  |
| Moonlight 主机地址      | `10.144.144.13`                                     |

---

## 四、经验总结与踩坑清单

| 问题               | 根因                                  | 解决 / 结论                                         |
| ---------------- | ----------------------------------- | ----------------------------------------------- |
| Docker 拉镜像超时     | Docker Hub 在本网络不可达                  | 改用 `ghcr.io` 镜像源                                |
| UpSnap 初始化页异常    | 新版首个管理员改从日志一次性链接创建                  | 日志链接里的 `0.0.0.0` 换成 NAS 内网 IP                   |
| 进到 PocketBase 后台 | 误入 `/_/` 路径                         | 回到 UpSnap 根路径 `http://NAS_IP:8090/`             |
| 公共节点连不上          | 官方与社区节点大面积失效                        | 放弃公共节点，用 NAS + 公网 IPv6 + DDNS 自建入口              |
| 公网扫描“全 OPEN”假象   | 扫描源与目标同 `/64`，流量没出局域网               | 换不同前缀的外网出口重扫                                    |
| 公网扫描“全 closed”假象 | PowerShell IPv6 扫描方法用错              | 改用 `Socket+BeginConnect` 或 `Test-NetConnection` |
| 手机连不上 EasyTier   | QuFirewall 无 11010 UDP 放行规则         | 加 TCP+UDP 11010 允许，置于拒绝规则之上                     |
| 规则配了不生效          | 没有“保存”按钮，只改了规则没两级“应用”               | 规则窗口“应用”+ 配置文件窗口“应用”+ 弹窗“是”                     |
| 虚拟 IP 8090 打不开   | 指向物理 IPv6 的规则对 tun0 虚拟网卡 IPv4 入站不生效 | IPv4 规则放行来源 `10.144.144.0/24` 的 TCP 8090        |
| 官方 GUI 找不到开机自启   | v2.6.4 无此开关，第三方教程讲的是别的客户端           | 用官方 `install.cmd` 装 Windows 服务                  |
| 手机浏览器找不到“添加到桌面”  | 不同浏览器菜单位置不同                         | Chrome 用“添加到主屏幕”；荣耀浏览器在菜单找“添加到桌面”               |

**可复用的三条原则**：

1. 内网服务一律不要直接暴露公网；需要外网访问时，优先用组网工具进虚拟网，再按虚拟 IP 访问。
2. 判断“公网可达”前，先确认扫描源与目标不在同一 IPv6 前缀，并选对扫描方法，否则结论不可信。
3. 图形界面能解决的优先图形界面；但无人值守的开机自启场景，Windows 服务比 GUI 开关更可靠。

---

## 五、参考出处（MLA）

- EasyTier. "下载." *EasyTier 官方文档*, easytier.cn/guide/download.html（访问于 2026-12-13）。
- EasyTier. "安装为 Windows 服务." *EasyTier 官方文档*, easytier.cn/guide/network/install-as-a-windows-service.html（访问于 2026-12-13）。
- EasyTier. "EasyTier 管理器." *EasyTier 官方文档*, easytier.cn/guide/gui/easytier-manager.html（访问于 2026-12-13）。
- Moonlight. "Releases · moonlight-stream/moonlight-android." *GitHub*, github.com/moonlight-stream/moonlight-android/releases（访问于 2026-12-13）。
- "Easytier GUI Windows 无法设置开机启动，没有选项设置打开程序自动运行网络." *GitHub Issue #746*, github.com/EasyTier/EasyTier/issues/746, 2025。
- 小铁. "EasyTier 内网穿透、远程访问详细配置教程." *小铁的博客*, www.xiaotiewinner.com/2026/easytier-deployment-tutorial.html（访问于 2026-12-13）。
- Wikipedia. "Wake-on-LAN." *Wikipedia*, en.wikipedia.org/wiki/Wake-on-LAN（访问于 2026-12-13）。


---

> 作者: [Buray](https://buray.top)  
> URL: https://buray.top/posts/wol-easytier-moonlight/  

