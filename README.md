# 从零搭建自用代理：VPS + v2ray-agent + Cloudflare CDN 完整教程

## 写在前面

**适用人群**：需要稳定访问 Google、Claude、ChatGPT、YouTube 等境外服务的用户。

**预计费用**：

- VPS 约 $15/年
- 域名约 $1/年
- Cloudflare 免费
- **总计约 ¥120/年**

**预计耗时**：约 1 小时（从零到可用）。

**最终效果**：

- 稳定访问所有主流境外网站
- 多客户端支持（Windows / Mac / iOS / Android）
- 多用户管理（可给家人朋友开子账号）
- 通过 Cloudflare CDN 中转，隐藏真实 IP，增强稳定性

---

## 整体架构

```
客户端（手机/电脑）
    │
    ▼
Cloudflare CDN（中转加速，隐藏 VPS 真实 IP）
    │
    ▼
VPS 服务器（运行 v2ray-agent）
    │                    ↑
    ▼            订阅管理系统（Web 面板）
目标网站（Google / Claude / YouTube ...）
```

**工作原理**：客户端将请求发送到 Cloudflare CDN，CDN 转发到你的 VPS，VPS 再请求目标网站并将结果原路返回。由于 Cloudflare 在国内有大量节点，这种方式比直连 VPS 更快更稳。

---

## 第一步：购买 VPS

### 推荐 VPS 提供商

| 提供商 | 价格 | 特点 | 官网 |
|--------|------|------|------|
| CloudCone | ~$15/年 | 性价比高，洛杉矶机房 | [购买链接](https://app.cloudcone.com/?ref=14065) |
| RackNerd | ~$10-20/年 | 黑五常有特价 | racknerd.com |
| DMIT | ~$40/年 | 线路优质，延迟低 | dmit.io |

### 选购建议

- **配置**：2 核 CPU + 2GB 内存足够（1 核 1GB 也能跑）
- **机房**：优先选洛杉矶（Los Angeles）
- **系统**：Ubuntu 22.04 LTS（64bit）
- **流量**：每月 1TB 以上

### 购买后记录信息

购买完成后，你会收到一封邮件或在控制面板看到以下信息，务必记下来：

```
VPS IP 地址：你的VPS IP
SSH 端口：22（默认）
root 密码：你的root密码
```

---

## 第二步：购买域名

### 去哪里买

推荐以下注册商，首年价格便宜：

- **Spaceship**（spaceship.com）：`.top` 域名首年约 $0.98
- **Namesilo**（namesilo.com）：`.xyz` 域名首年约 $1

> **注意**：不建议在 Cloudflare 购买域名。Cloudflare 没有首年优惠，价格是续费价（通常 $3-10/年）。在便宜的注册商买域名，然后把 DNS 托管到 Cloudflare 即可。

### 域名选择

- 随便取个名字，比如 `abc123.top`
- 买最便宜的后缀（`.top` / `.xyz` / `.online`）
- 不需要买 SSL 证书、隐私保护等附加服务

购买后记录：

```
你的域名：你的域名（例如 abc123.top）
```

---

## 第三步：配置 Cloudflare

### 3.1 注册 Cloudflare 账号

1. 打开 [cloudflare.com](https://www.cloudflare.com)
2. 点击 Sign Up，用邮箱注册（免费计划即可）

### 3.2 添加域名到 Cloudflare

1. 登录 Cloudflare Dashboard
2. 点击「Add a site」
3. 输入你购买的域名（如 `你的域名`）
4. 选择 **Free** 免费计划，点击 Continue
5. Cloudflare 会给你两个 NS（域名服务器）地址，类似：
   ```
   NS1：xxx.ns.cloudflare.com
   NS2：yyy.ns.cloudflare.com
   ```
6. **复制这两个 NS 地址**，下一步要用

### 3.3 在域名注册商修改 NS

1. 登录域名注册商（Spaceship / Namesilo）的后台
2. 找到域名管理 → DNS / Nameservers 设置
3. 将默认的 NS 替换为 Cloudflare 提供的两个 NS
4. 保存，等待生效（通常 5-30 分钟，最长 24 小时）

### 3.4 添加 DNS 记录

回到 Cloudflare Dashboard → 你的域名 → DNS → Records：

1. 点击「Add record」
2. 填写：
   - **Type**：`A`
   - **Name**：`vps`（这样子域名就是 `vps.你的域名`）
   - **IPv4 address**：`你的VPS IP`
   - **Proxy status**：先选 **DNS only**（灰色云朵），安装完代理后再改
   - **TTL**：Auto
3. 点击 Save

> **重要**：此时一定要选灰色云朵（DNS only），否则后续安装证书会失败。

### 3.5 验证 DNS 生效

在终端或命令行运行：

```bash
ping vps.你的域名
```

如果返回的 IP 是你的 VPS IP，说明 DNS 已生效。

---

## 第四步：SSH 连接 VPS

### Mac / Linux

打开终端（Terminal），输入：

```bash
ssh root@你的VPS IP
```

- 首次连接会提示 `Are you sure you want to continue connecting (yes/no)?`，输入 `yes` 回车
- 然后输入 root 密码（输入时屏幕不会显示任何字符，这是正常的），回车

### Windows

**方式一：PowerShell**（Windows 10/11 自带）

```powershell
ssh root@你的VPS IP
```

**方式二：MobaXterm**（推荐，有图形界面）

1. 下载 MobaXterm：[mobaxterm.mobatek.net](https://mobaxterm.mobatek.net)
2. 打开 → Session → SSH
3. 输入 VPS IP 和端口 22
4. 用户名 `root`，密码填 VPS 密码

### 连接成功标志

看到类似下面的提示就说明连上了：

```
root@你的主机名:~#
```

---

## 第五步：基础环境配置

连上 VPS 后，依次执行以下命令。

### 5.1 关闭自动更新

Ubuntu 默认开启自动更新，可能在你操作时突然重启，先关掉：

```bash
systemctl disable --now apt-daily.timer
systemctl disable --now apt-daily-upgrade.timer
systemctl disable --now unattended-upgrades.service
```

### 5.2 安装基础工具

```bash
apt update && apt install -y wget curl sudo
```

等待安装完成即可。

---

## 第六步：安装 v2ray-agent

### 6.1 下载安装脚本

```bash
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh
```

执行后会看到 v2ray-agent 的主菜单。

> **提示**：以后随时可以输入 `vasma` 回到这个主菜单。

### 6.2 安装 VLESS Reality（直连备用线路）

这个协议不需要域名，走直连，作为备用线路：

1. 在主菜单输入 `3`（一键无域名 Reality 安装）
2. 选择 `1`（Xray-core）
3. 后续所有提示**直接回车**使用默认值
4. 等待安装完成

安装完成后会显示节点信息，记录下来：

```
VLESS Reality 节点信息：
端口：你的Reality端口
UUID：你的UUID
publicKey：你的publicKey
```

### 6.3 安装 VLESS + WS + TLS（CDN 中转主力线路）

这是走 Cloudflare CDN 中转的线路，更稳定，是日常使用的主力：

1. 输入 `vasma` 打开主菜单
2. 输入 `2`（任意组合安装）
3. 选择 `1`（Xray-core）
4. 输入 `1`（VLESS + TLS + WS [CDN]）
5. 输入你的域名：`vps.你的域名`
6. 端口提示直接回车使用默认 `443`
7. 等待脚本自动申请 TLS 证书（需要 1-2 分钟）
8. 后续提示全部回车使用默认值

安装完成后会显示节点信息和订阅链接。

> **如果证书申请失败**：确保第三步中 DNS 记录是灰色云朵（DNS only），并且 `ping vps.你的域名` 能解析到你的 VPS IP。

---

## 第七步：开启 Cloudflare CDN

安装完成后，现在可以开启 CDN 了：

### 7.1 开启代理（橙色云朵）

1. 打开 Cloudflare Dashboard → 你的域名 → DNS → Records
2. 找到之前添加的 A 记录（`vps`）
3. 点击编辑，将 **Proxy status** 从灰色云朵（DNS only）改为**橙色云朵**（Proxied）
4. 保存

### 7.2 设置 SSL 模式

1. 在 Cloudflare Dashboard 左侧菜单点击 **SSL/TLS**
2. 将加密模式设置为 **Full**

> **为什么选 Full 而不是 Full (Strict)**：Full 模式下 Cloudflare 会加密到你的 VPS 的连接，但不会严格验证证书，兼容性更好。

---

## 第八步：Cloudflare 优选 IP（可选但推荐）

默认情况下，客户端会通过 Cloudflare 自动分配的节点连接，但不一定是最快的。通过优选 IP 可以找到延迟最低的 Cloudflare 节点。

### 8.1 下载 CloudflareSpeedTest

项目地址：[github.com/XIU2/CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest)

到 Releases 页面下载对应你系统的版本：

- Windows：`CloudflareST_windows_amd64.zip`
- Mac（Intel）：`CloudflareST_darwin_amd64.zip`
- Mac（Apple Silicon）：`CloudflareST_darwin_arm64.zip`

### 8.2 运行测速

解压后在终端中运行：

```bash
# Mac / Linux
./CloudflareST

# Windows（在 PowerShell 中）
.\CloudflareST.exe
```

等待测速完成（约 2-5 分钟），会输出延迟最低、速度最快的 IP 列表。

### 8.3 使用优选 IP

记下结果中延迟最低的 IP（例如 `优选IP地址`），在客户端配置中：

- **地址（Address）**：改为优选 IP
- **SNI**：保持 `vps.你的域名`
- **Host**：保持 `vps.你的域名`

这样流量依然通过 Cloudflare CDN 中转，但走的是更快的节点。

---

## 第九步：客户端配置

### 9.1 获取订阅链接

在 VPS 上执行：

```bash
vasma
```

1. 输入 `7`（账号管理）
2. 输入 `2`（查看订阅）
3. 会显示多种格式的订阅链接

不同客户端使用不同的订阅链接：

| 客户端 | 使用的订阅格式 |
|--------|---------------|
| Clash Verge | clashMetaProfiles |
| Shadowrocket | default |
| V2RayN / V2RayNG | default |
| Hiddify | default 或 sing-box |

### 9.2 各客户端导入方式

#### Clash Verge（Windows / Mac）

推荐使用 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)。

1. 下载并安装 Clash Verge Rev
2. 打开软件 → 订阅（Profiles）
3. 粘贴 `clashMetaProfiles` 订阅链接 → 点击导入
4. 选中导入的配置 → 点击启用
5. 主界面开启系统代理

#### Shadowrocket（iOS）

1. 在 App Store（美区账号）下载 Shadowrocket（$2.99，一次购买永久使用）
2. 打开 → 右上角 `+` → Type 选「Subscribe」
3. URL 粘贴 `default` 订阅链接
4. 保存 → 选中节点 → 开启连接

#### V2RayN（Windows）

1. 从 GitHub 下载 [V2RayN](https://github.com/2dust/v2rayN)
2. 打开 → 订阅分组 → 订阅分组设置
3. 添加订阅，粘贴 `default` 订阅链接
4. 更新订阅 → 选择节点 → 启用系统代理

#### V2RayNG（Android）

1. 从 GitHub 或 Google Play 下载 [V2RayNG](https://github.com/2dust/v2rayNG)
2. 打开 → 左上角菜单 → 订阅分组设置
3. 添加订阅，粘贴 `default` 订阅链接
4. 更新订阅 → 选择节点 → 点击右下角 V 图标启动

#### Hiddify（全平台）

1. 从 GitHub 下载 [Hiddify](https://github.com/hiddify/hiddify-app)
2. 打开 → 添加配置 → 粘贴 `default` 或 `sing-box` 订阅链接
3. 选择节点 → 点击连接

---

## 第十步：验证是否成功

### 10.1 基础验证

1. 打开浏览器访问 [https://myip.com](https://myip.com)
   - 如果显示的 IP **不是**你的本地 IP，说明代理生效
   - 如果走 CDN 线路，显示的 IP 应该是 Cloudflare 的 IP 或你的 VPS IP
2. 访问 [google.com](https://www.google.com) 确认可以正常搜索
3. 访问 [youtube.com](https://www.youtube.com) 确认可以播放视频
4. 访问 [claude.ai](https://claude.ai) 确认可以使用 AI 服务

### 10.2 IP 质量检测（可选）

在 VPS 上运行：

```bash
bash <(curl -sL IP.Check.Place)
```

这个脚本会检测你的 VPS IP 是否被主流服务（Netflix、ChatGPT 等）封锁。

---

## 第十一步：用户管理（可选）

v2ray-agent 支持多用户管理，可以给家人朋友开子账号。

### 添加用户

```bash
vasma
```

1. 输入 `7`（账号管理）
2. 输入 `4`（添加用户）
3. 按提示输入用户名
4. 完成后会生成该用户的专属订阅链接

### 查看所有用户订阅

```bash
vasma
```

1. 输入 `7`（账号管理）
2. 输入 `2`（查看订阅）

### 删除用户

```bash
vasma
```

1. 输入 `7`（账号管理）
2. 输入 `5`（删除用户）
3. 选择要删除的用户

---

## 日常维护

### 系统更新

每月手动更新一次系统：

```bash
apt update && apt upgrade -y && reboot
```

> 执行 `reboot` 后 SSH 会断开，等待 1-2 分钟后重新连接即可。

### v2ray-agent 更新

```bash
vasma
```

输入 `17`（升级脚本），按提示操作。

### TLS 证书

v2ray-agent 会自动续期 TLS 证书，无需手动操作。

---

## 常见问题

### 1. SSH 连不上 VPS

- 检查 IP 地址是否输入正确
- 确认 VPS 是否处于开机状态（去 VPS 控制面板检查）
- 如果之前能连现在不行，可能 IP 被封了，联系 VPS 提供商更换 IP

### 2. 节点连接超时

- 检查 Cloudflare 的 DNS 记录是否开启了 CDN 代理（橙色云朵）
- 检查 SSL/TLS 模式是否设置为 Full
- 尝试切换到 Reality 直连线路

### 3. 延迟很高

- 运行 CloudflareSpeedTest 优选 IP
- 在客户端中将地址替换为优选 IP（保持 SNI 和 Host 为域名）
- 尝试不同时段测试，网络高峰期延迟会升高

### 4. TLS 证书申请失败

- 确保域名 DNS 已指向 VPS IP（在终端 `ping vps.你的域名` 验证）
- 确保 Cloudflare 的 DNS 记录是灰色云朵（DNS only）
- 确保 VPS 的 80 和 443 端口没有被其他程序占用
- 等待 DNS 完全生效后重试（可能需要几分钟）

### 5. UDP 协议（Hysteria2 / TUIC）被封

- 部分 ISP 会封锁 UDP 流量，导致 Hysteria2、TUIC 等协议不可用
- 解决方案：使用 VLESS + WS + TLS 走 Cloudflare CDN（TCP 协议，不受影响）

### 6. Cloudflare 报 521 / 522 错误

- 521：VPS 上的代理服务没在运行，SSH 到 VPS 执行 `vasma` 检查状态
- 522：Cloudflare 无法连接到 VPS，检查 VPS 是否在线、防火墙是否放行 443 端口

### 7. 客户端订阅更新失败

- 检查订阅链接是否完整复制
- 检查代理是否开启（部分订阅链接本身需要代理才能访问）
- 尝试关闭代理后直接在浏览器打开订阅链接，看是否能访问

---

## 费用汇总

| 项目 | 费用 | 说明 |
|------|------|------|
| VPS | ~$15/年 | CloudCone 等年付方案 |
| 域名 | ~$1/年 | .top 或 .xyz 首年价格 |
| Cloudflare | 免费 | DNS 托管 + CDN 加速 |
| **总计** | **约 ¥120/年** | 按汇率 7.3 估算 |

---

## 相关项目

- **v2ray-agent**：[github.com/mack-a/v2ray-agent](https://github.com/mack-a/v2ray-agent) - 一键安装脚本
- **CloudflareSpeedTest**：[github.com/XIU2/CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest) - Cloudflare 优选 IP 工具
- **Clash Verge Rev**：[github.com/clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) - Windows / Mac 客户端
- **V2RayN**：[github.com/2dust/v2rayN](https://github.com/2dust/v2rayN) - Windows 客户端
- **V2RayNG**：[github.com/2dust/v2rayNG](https://github.com/2dust/v2rayNG) - Android 客户端
- **Hiddify**：[github.com/hiddify/hiddify-app](https://github.com/hiddify/hiddify-app) - 全平台客户端
