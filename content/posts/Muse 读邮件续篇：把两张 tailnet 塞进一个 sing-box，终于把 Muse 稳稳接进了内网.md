---
title: Muse 读邮件续篇：把两张 tailnet 塞进一个 sing-box，终于把 Muse 稳稳接进了内网
date: 2026-12-14T09:50:00+08:00
draft: false
tags:
  - Muse
  - Tailscale
  - headscale
  - sing-box
  - MCP
  - 1Panel
  - 网络排查
  - 折腾
categories:
  - 折腾记录
summary: 上一篇把 exmail MCP 逼出了国，这篇接着折腾怎么让 Muse 连回内网。先是在沙箱里硬跑 sing-box 叠了一堆保活和转发脚本，后来干脆让海外 Oracle 同时挂上自建 headscale 和官方 Tailscale 两张网，甩掉保活脚本，顺手用 ts.net 证书搭了个只在 tailnet 里可访问的 HTTPS MCP 入口。
---

> 前情提要：[想让 Meta 的 Muse 每天帮我读邮件，结果硬是把服务逼出了国]({{< relref "想让 Meta 的 Muse 每天帮我读邮件，结果硬是把服务逼出了国.md" >}})。上一篇最后把 exmail MCP 搬到了海外 Oracle，Muse 通过 Cloudflare 走公网访问，每天早上的邮件总结已经稳稳跑起来了。

## 起因：读邮件够了，可我还想让它进内网

上一篇写完之后，早上的邮件总结一直没出过岔子。但用了两天人就容易贪心：我内网里还跑着好几个其他 MCP 和自建服务，要是 Muse 也能直接调就好了——总不能每多一个服务，都像 exmail 那样搬去海外、再套一层公网入口。

最顺手的思路还是把 Muse 拉进我的 tailnet。但上一篇里这条路已经撞过两次墙了：

- 我的 headscale 控制面在国内阿里云上，Muse 沙箱从海外连过来，半路直接吃 RST 注入；
- Muse 沙箱里自带的 `tailscale` 命令是套壳包装过的，只认 `--login-server`，不认 `--authkey`。

另外，上一篇里我还信誓旦旦说过“不把海外机器加进 tailnet，免得被跨境风控盯上”。结果没过两天，这话就被我自己收回了。

## 第一条弯路：在 Muse 沙箱里硬跑 sing-box

### 先把海外 Oracle 拉进自建 headscale

既然要让海外的 Muse 进内网，中间总得有个海外节点当跳板，手头那台海外 Oracle 刚好现成。

上手试的时候居然有个意外收获：海外 Oracle 去连国内阿里云上的 headscale，**并不是一律被掐**。抓包一对比，发现这条跨境链路上的 RST 注入还挺“看 ClientHello 下菜碟”：

| 客户端 | ClientHello 特征 | 结果 |
|---|---|---|
| curl（OpenSSL，带 padding，517 字节） | 被命中 | 7 个伪造 RST，国内阿里云这边一个字节都没收到 |
| `openssl s_client`（同一个 SNI，317 字节） | 没被命中 | 正常握手 |
| sing-box 的 Tailscale 端点（Go TLS） | 没被命中 | 正常注册进 tailnet |

也就是说，海外 Oracle 上的 sing-box 能直接连上国内的 headscale。我顺手在海外机器上搭了一个自建 DERP（region 997）专门给海外节点做中继，又加了个 tun 入站，只接管 `100.64.0.0/10`——这样宿主机自己也能直接 `ping`、`curl` 内网 tailnet 里的机器了。

### 再往 Muse 沙箱里硬塞一个 sing-box

既然 Muse 沙箱里那个 `tailscale` 包装命令不好使，我就想着干脆绕开它，直接在沙箱里起一个 sing-box，拿它的 Tailscale 端点入网。

想法听着挺干脆，真动手才发现沙箱里的限制一条比一条硬：

- **禁了 UDP**，Tailscale 的直连和 STUN 直接宣判死刑；
- **TCP 不能直连外网**，所有出站必须过平台的 HTTPS 代理，而这个代理还会对一部分流量做中间人解密；
- **DNS 返回的全是假 IP**（`198.18.x.x`）；
- **没有 `NET_ADMIN` 权限**，`ip` 和 iptables 统统用不了；
- **VM 随时会被平台回收替换**，一换机器，后台进程全军覆没。

为了在这么苛刻的笼子里硬把它跑起来，配置像叠罗汉一样越垒越高：

- 控制面走 sing-box 的 detour，DERP 走环境变量代理，靠 `NO_PROXY` 把两边拆开（因为如果控制面走平台代理，代理连国内 headscale 照样吃 RST）；
- 本地再挂一个 CONNECT relay（`127.0.0.1:3129`），把出站转给平台代理；
- 改系统的证书信任链，把平台的中间人 CA 塞进去；
- 平台代理还会主动掐长连接，DERP 大概每 30 秒就要重连一次。

最折磨人的是 **home DERP**。`tsnet` 启动后会测一轮各个 DERP 的延迟，挑一个当 home。偏偏 sing-box 的 Tailscale fork 测延迟时用的是“强制直连”的 dialer，既不走 detour，也不认环境变量代理。在沙箱里直连必然被拦，测完结果就是 `derp=0`，home DERP 只能瞎选；一旦随机挑到国内那台 DERP，数据面直接死翘翘。

最后硬是凑了三处“土办法”，才把 home DERP 按死在海外 Oracle 的 997 上：

1. headscale 的 DERP map 里，997 节点干脆不填 `ipv4`，逼着客户端按域名解析；
2. Muse 沙箱里的 sing-box 配一个 `hosts` 类型的 DNS server，把自建 DERP 域名解析到 `127.0.0.1`；
3. 沙箱本地再起一个小脚本监听 `127.0.0.1:443`，把流量经由平台代理 CONNECT 到真正的海外 DERP。

跑是跑通了，可 VM 隔三差五就会被平台换掉，relay、转发脚本和 sing-box 一起人间蒸发。没办法，又补了个每 15 分钟巡检一次的保活 cron。

那几天，Muse 能不能连上我内网，全靠这堆叠在一起的小脚本和后台进程还活着没。**这套方案勉强能用，但心里一点底都没有。**

## 转机：既然平台自带 Tailscale 连接器，不如拆成两张网

过了几天我突然反应过来：Muse 的 App 里本来就内置了一个官方的 **Tailscale 连接器**。那是平台自己托管维护的，填上 auth key 就能入网，沙箱里根本不用起任何进程，更不用写什么保活 cron。

唯一的问题是它只能连 **官方 Tailscale**，不给填 `--login-server`，进不了我的自建 headscale。

换个角度一想，路就通了：**干脆让海外 Oracle 同时加入两张 tailnet。**

- 海外 Oracle 连内网机器 → 走自建 headscale（跟原来一样）；
- Muse 连海外 Oracle → 走官方 Tailscale（用平台自带连接器）。

海外 Oracle 夹在中间当桥。Muse 和海外 Oracle 都在海外，官方 Tailscale 的控制面和 DERP 也全在海外，这一段压根不过境，跨境 RST 自然碰不着。

剩下的问题只有一个：**同一个 sing-box 进程里，能不能同时挂两个 Tailscale 端点？**

## 把两张 tailnet 塞进一个 sing-box

官方文档里没提这事，我让 Claude 直接去翻 sing-box 源码（`protocol/tailscale/endpoint.go`，我用的是 `1.15.0-alpha.13`）：

- 每个 Tailscale 端点都会独立创建一个 `tsnet.Server`，状态目录、ControlURL、Dialer、DNS 钩子和 HTTP Client 全是各自实例的字段；
- 包级别的全局操作只有 `init()` 里调了一次 `version.SetVersion`，不影响多实例并存；
- `tsnet` 本身也允许单进程跑多个 Server。

理论上完全可行。不过真配上去，还是连着踩了四个坑。

### 坑 1：状态目录必须彻底分开

`state_directory` 不显式指定的话，默认都是 `tailscale`。两个端点要是共用同一个目录，node key 会互相覆盖，两边一起抽风。新加的官方端点必须给一个独立目录，并在 compose 里单独挂卷：

```json
{
  "type": "tailscale",
  "tag": "ts-official",
  "state_directory": "/tailscale-official",
  "hostname": "bridge"
}
```

```yaml
volumes:
  - ./tailscale:/tailscale                    # 自建 headscale
  - ./tailscale-official:/tailscale-official  # 官方 Tailscale
```

`auth_key` 也可以不填。启动后日志里会吐出一条 `login.tailscale.com/a/...` 的授权链接，自己在浏览器里点一下就入网了，省得把 key 贴得到处都是。

### 坑 2：两张网的 IP 段完全重合

headscale 默认用的地址段是 `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48`，和官方 Tailscale **一模一样**。按网段已经分不开流量了，只能精确到单个 IP 分流——在原来那条“tailnet 流量走 headscale”的规则前面，插一条精确匹配 `/32` 和 `/128` 的规则：

```json
{ "ip_cidr": ["100.x.y.z/32", "fd7a:115c:a1e0::xxxx:xxxx/128"], "outbound": "ts-official" },
{ "inbound": "tun-tailnet", "outbound": "tailscale-out" }
```

好在 headscale 是从 `100.64.0.1` 开始顺序分配，官方 Tailscale 是在整个 `/10` 里随机抽，撞车的概率极低；真撞上了，去官方控制台给 Muse 手动改个 IP 就行。

DNS 也按同样思路分流：`*.ts.net` 交给官方端点的 MagicDNS，内网自定义域名继续走 headscale 那边。

### 坑 3：排障记得开 trace，再找个对照节点

配完一看，控制台里 Muse 明明显示在线，可怎么测都 ping 不通。这一轮排查让我长了两个记性：

**第一，`tsnet` 的内部日志必须把日志级别拉到 `trace` 才看得到。** sing-box 把 `tsnet` 的 `Logf` 接到了 Trace 级别，平时开 `info` 或 `debug`，`magicsock`、`DERP`、`netcheck` 这些关键日志一行都不会打出来。顺手还开了 sing-box 1.14 新加的 API 服务（只绑 `127.0.0.1`），查 peer 状态和 ping 都方便得多：

```bash
sing-box api --url 127.0.0.1:19091 tailscale peer list --endpoint ts-official
sing-box api --url 127.0.0.1:19091 tailscale ping <peer-name> --endpoint ts-official
```

**第二，排障先找一个对照组。** 我的官方 tailnet 里原本还有另一台早就在线的机器。一测，海外 Oracle 连那台机器也 ping 不通——说明锅根本不在 Muse，而是海外 Oracle 这边或者这张官方 tailnet 自己出了毛病。

把日志调到 `trace` 一看，直接给我逗笑了：

```text
netcheck: DNS lookup error for "derp.<一个早已过期的域名>" (node "902a" region 902): NXDOMAIN
netcheck: report: udp=false ... derp=0
```

原来是很久以前做实验时，我在官方 tailnet 的 ACL policy 里写过一段自定义 `derpMap`，设了 `OmitDefaultRegions: true`，只留了一个自建的 region 902。后来那个域名过期了，我自己也把这事忘得一干二净。结果整张官方 tailnet 里**所有节点都连不上任何 DERP**。

解决办法简单粗暴：把那段 `derpMap` 整个删掉，换回官方 DERP。Tailscale 控制台改版后我一时没找着 policy 入口，干脆让 Claude 开着 `playwright-cli` 帮忙改——它负责把配置填进编辑器再读回来核对，最后“保存”那个按钮由我自己点。中间还闹了个小乌龙：Claude 扫了一眼页面，看到 `"saved."` 就宣布保存成功了，结果那是 policy 注释里 `"…every time they're saved."` 的半句话。**让 AI 操作外部控制台，改完务必从服务端重新拉一遍确认，别光看页面字面。**

把 `derpMap` 清干净再测，那台对照机器立刻通了：

```text
pong from <peer-name> (100.x.y.z) via DERP(hkg) in 326ms
```

### 坑 4：Muse 不回 ping，而且只能单向往外连

对照机器通了，但 `tailscale ping muse` 依然石沉大海。这时候还冒出一个特别容易把人带偏的假象：在海外 Oracle 上用 `bash /dev/tcp` 测 Muse 的任意端口，**全都显示“连上了”**。

这其实是 tun 模式的锅：sing-box 的 tun 会先在本地用户态把 TCP 握手接下来，之后才去发起真正的出站连接。所以在 tun 下面测“端口通不通”，永远都是通，说明不了任何问题；日志里 outbound 那行看到的 300ms，也只是 sniff 的等待超时，并不是真正的往返延迟。另外 ICMP 走 sing-box 内嵌的 Tailscale 端点本来就不通（已知的 sing-box issue #3931），系统 `ping` 失败也算不上证据。

真正靠谱的线索藏在紧跟在后面的那行 ERROR 里：

```text
connection: open connection to 100.x.y.z:22 using outbound/tailscale[ts-official]: connection refused  (77ms)
```

不管测哪个端口，都在 70 多毫秒后稳稳回一个 `connection refused`。这说明包已经实打实穿过 WireGuard 到了 Muse 那边，是她的协议栈回了个 RST。**数据面其实是通的。**

为了进一步验证，我让 Muse 在沙箱里起了一个 `python -m http.server`，从外面连过去照样 `refused`。Muse 自己分析得也没错：平台托管的连接器**只支持单向往外连**，隧道跑在沙箱容器外面，沙箱里监听的端口根本不会映射到她的 tailnet IP 上；disco ping 不回，多半也是同一个原因。

好在这压根不影响用，我本来要的就是 Muse 主动来连海外 Oracle 上的服务。换个方向测：让 Muse 从沙箱里连海外 Oracle 的 22 端口，连测三次全通，拿到的 SSH banner 和机器上实际的 OpenSSH 版本完全一致；海外 Oracle 的 sing-box 日志里也稳稳打出了入站记录：

```text
endpoint/tailscale[ts-official]: inbound connection from 100.x.y.z:43996
```

（Muse 跑的是轻量模型，她嘴上说通了我习惯先去自己服务端日志里对一遍账再信。不过这次她说的全对。）

## 送走沙箱里那套“叠罗汉”

官方 Tailscale 这条路确认通畅之后，终于可以让 Muse 把沙箱里那套 sing-box + headscale 方案撤掉了。照老规矩，动手前留好退路：

- 停掉 sing-box、本地 DERP 转发脚本和 3129 relay；
- 删掉那个每 15 分钟跑一次的保活 cron；
- 文件不直接 `rm`，整个目录打包挪进 `archive-headscale-<日期>/`，顺手写份 README 记清楚怎么回滚；
- 状态目录原封不动保留、不执行 logout，node key 还在，哪天真想切回去，原来那个节点还能接着用。

最后去 headscale 控制台核对了一眼：Muse 那个旧节点的 `Last seen` 稳稳停在了撤除的那一刻，而海外 Oracle 这边依然源源不断收到她从官方 tailnet 发来的请求。

**保活脚本这件事，总算彻底翻篇了。**

## 给 tailnet 里的 MCP 补上 HTTPS

还有最后一关：Muse 的 MCP 连接器硬性要求地址必须是 `https://`。原本跑在 tailnet 里的 MCP 是纯 HTTP，得给它配张正经证书。

### 用 `ts.net` 一条命令签出证书

官方 Tailscale 会给每台设备分配一个 `<主机名>.<tailnet>.ts.net` 的域名。在控制台把 HTTPS 开关打开之后，就能直接签 Let's Encrypt 证书。sing-box 1.14 起，通过 API 一条命令就能把证书导出成文件：

```bash
sing-box api --url 127.0.0.1:19091 tailscale certificate export bridge.<tailnet>.ts.net \
  --endpoint ts-official --cert-file ... --key-file ...
```

这里有三个小细节提前想清楚比较好：

- **只能签本机自己的主机名**，不支持泛域名，所以签之前先把控制台里的机器名改成你顺眼的那个；
- 这个域名**只在 tailnet 内部**解析到 `100.x`，公网上压根解不出来；
- 证书签发记录会进公开的证书透明度日志（CT log），相当于把你的机器名公示了，介意的话提前挑个不含个人信息的名字。

### 自动续期：systemd timer + hook 目录

导出来的证书是静态文件，90 天就过期。我配了个每天跑一次的 systemd timer，带着 `--min-validity 720h` 调 export：剩余有效期不到 30 天就自动重签，没到就直接退出。一旦检测到证书文件发生变化，就依次跑一遍 `/etc/renew-ts-cert.d/` 目录里的所有 hook。目前里面只有一个脚本：把新证书拷到 1Panel 站点的 ssl 目录，先跑 `openresty -t` 验一下配置，没问题再 reload。

顺便记个测 hook 的小技巧：**千万别为了测试去把 `--min-validity` 调大**，那样会真去请求 Let's Encrypt 重签，测几次容易撞上频率限制。只要往本地证书文件末尾顺手加一个换行符、让它的文件哈希变掉就行——export 会用 `tsnet` 本地缓存的证书把文件还原，既不触发远程重签，又能把整套 hook 链路走一遍。

### 1Panel 站点：把公网流量挡在门外

在 1Panel 里给 `bridge.<tailnet>.ts.net` 新建了个反向代理站点。但这里有个隐蔽的坑：OpenResty 监听在 `0.0.0.0:443` 上。如果有人拿海外 Oracle 的公网 IP、强行带上这个 SNI 发起请求，依然能摸到 MCP，到时就只剩 MCP 自己的 Bearer 密钥一道防线了。

怎么在 nginx 里把“从 tailnet 进来的”和“从公网进来的”分开？翻了下 sshd 日志就明白了：**经过 sing-box Tailscale 端点转进来的连接，落到本机服务这一层时，来源 IP 全是 `127.0.0.1`**（因为是 sing-box 在本机重新发起的连接）。

那拦起来就太省事了，直接加两行：

```nginx
allow 127.0.0.1;
deny all;
```

实测了一下，效果很干脆：

| 访问来源 | 返回结果 |
|---|---|
| 通过 tailnet 访问（本机看到 `127.0.0.1`） | 401（已经到达 MCP，等待鉴权） |
| 公网 IP + 伪造这个 SNI | 403（直接拒在门口） |

顺便吐槽一下 1Panel v2.5.1 的一个小别扭：**普通网站的设置界面里找不到 IP 白名单**。面板里的白名单只在「AI → MCP 服务器 → 绑定域名」和 Ollama 域名这两处有，可 MCP 绑定域名全局只能绑一个（我的已经绑给上一篇的公网 exmail 了）。普通站点想加白名单，要么写进「伪静态」（那里的规则会被 include 进 server 块），要么直接改站点配置文件。

### 一个域名，按路径挂多个 MCP

既然入口都搭好了，以后肯定不止挂一个 exmail。1Panel 自带的 MCP 管理要求每个 MCP 占一个唯一路径，但 exmail 用的是通用的 `/mcp`，而且公网那个 exmail 站点还在用它，不能乱改。

解法也很经典：**在反代里加路径前缀，转发时把前缀剥掉。** 1Panel 的反向代理配置原生支持这种写法：

```nginx
location ^~ /exmail/ {
    proxy_pass http://127.0.0.1:8003/;   # 末尾的 / 会自动剥掉 /exmail/ 前缀
    proxy_buffering off;                 # 下面几行给 SSE 流式响应留的，在“源文”里补上
    proxy_cache off;
    proxy_http_version 1.1;
    proxy_set_header Connection '';
    chunked_transfer_encoding off;
    proxy_read_timeout 3600s;
}
```

把默认那条根路径 `/` 的代理删掉，没配过的路径一律 404。以后想把内网的哪个 MCP 接给 Muse，复制一份 location、改个前缀和目标地址就行。

Muse 那边把连接器地址换成 `https://bridge.<tailnet>.ts.net/exmail/mcp`，OpenResty 日志里立刻蹦出了熟悉的“三连”：

```text
127.0.0.1 "POST /exmail/mcp HTTP/1.1" 200 172  "muse-custom-connector/1"
127.0.0.1 "POST /exmail/mcp HTTP/1.1" 202 0    "muse-custom-connector/1"
127.0.0.1 "POST /exmail/mcp HTTP/1.1" 200 3369 "muse-custom-connector/1"
```

`initialize` → `notifications/initialized` → `tools/list`，和上一篇在公网上跑通的节奏一模一样，只不过这次全程走的是私有 tailnet。

## 现在的架构

整套折腾下来，现在的分工比上一篇清净多了：

```text
Muse App（平台自带的 Tailscale 连接器，只能单向往外连）
        │  官方 Tailscale（官方控制面 + 官方 DERP，全在海外）
        ▼
海外 Oracle ── sing-box ─┬─ ts-official 端点（官方 tailnet）
                         │     └─▶ OpenResty :443  bridge.<tailnet>.ts.net（仅允许 127.0.0.1）
                         │            ├─ /exmail/ ─▶ 127.0.0.1:8003  exmail MCP
                         │            └─ /<下一个>/ ─▶ 内网其他 MCP / 服务
                         │
                         └─ tailscale-out 端点（自建 headscale）
                               └─▶ 内网各台主机（海外节点走海外 Oracle 自建 DERP 997）

国内阿里云：headscale 控制面（只服务自建那张网）
```

梳理一下各层的职责：

- **自建 headscale** 继续管内网机器之间的互联，控制面在国内，内网用着顺滑；
- **官方 Tailscale** 只干一件事：借平台连接器，把 Muse 稳稳接到海外 Oracle；
- **海外 Oracle** 夹在两张网之间当桥——对内是 headscale 节点，对 Muse 是官方 tailnet 节点，再挂一张 `ts.net` 证书专门给 Muse 提供 HTTPS 入口；
- 以后想让 Muse 碰哪个内网服务，在海外 Oracle 上按路径加一条反代规则就行，不用再挨个往公网搬。

## 最后留几条备忘

这一轮踩的坑比上一篇更偏底层，记几条给自己留个底：

- **一个 sing-box 可以同时挂多个 Tailscale 端点**，但 `state_directory` 必须彻底分开；headscale 和官方 Tailscale 的地址段完全重合，分流规则只能写到单个 IP（`/32`、`/128`）。
- **Tailscale 不通时，先找一台早就在线的对照节点。** 连对照节点都不通，别死磕新客户端，先查本机和 tailnet 自己的 ACL policy（说不定里面还躺着几年前忘删的过期 `derpMap`）。
- **`tsnet` 日志要开到 `trace` 才看得到**，重点盯 `netcheck: report ... derp=N`；只要看到 `derp=0`，就是连一个 DERP 都没连上。
- **tun 模式下 TCP“连上了”不算数**，真正有参考价值的是紧跟在后面的 ERROR：几十毫秒稳定返回 `connection refused` 说明链路其实是通的，什么都没回来才是断了。另外 ICMP 走内嵌 Tailscale 端点本来就不通，别拿系统 `ping` 下结论。
- **平台托管的连接器多半只支持单向出站**，画架构图时直接把它当纯客户端看待。
- **`ts.net` 证书只能签本机名，且会进 CT 日志**，签之前先把机器名想好；测自动续期 hook 别去调大 `--min-validity`，改一下证书文件哈希就行。
- **经过 sing-box tailnet 端点转进来的流量，本机看到的来源是 `127.0.0.1`**，配个 `allow 127.0.0.1; deny all;` 就能轻松防住公网拿 IP + SNI 偷连。
- **让 AI 改外部控制台，让它填、自己点保存**，改完再从服务端重新加载一遍核对，别被页面注释里的某个词骗过去。
- **能用平台托管的原生能力，就别在沙箱里硬堆保活脚本。** 沙箱随时会被回收，靠 cron 续命永远只是权宜之计。
