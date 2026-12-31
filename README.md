# Proxy Config · 代理配置

适用于 iOS 的 Shadowrocket 和 Stash 绕过大陆配置。局域网和中国大陆流量优先直连，Google 走代理，未匹配的流量交给当前代理节点。两个客户端使用不同格式的规则库，个别网站的分流结果可能不同。

## 下载与更新

在对应客户端导入主配置时，复制下表的 Raw 链接。节点订阅单独保存在设备上。

| 客户端 | 主配置 | 更新地址 |
| --- | --- | --- |
| Shadowrocket | [Bypass-China.ini](./Bypass-China.ini) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China.ini) |
| Stash 5.1+ | [Bypass-China-Stash.yaml](./Bypass-China-Stash.yaml) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China-Stash.yaml) |

## Shadowrocket

在「配置」中用上表的 Raw 地址导入并选用 `Bypass-China.ini`，将「全局路由」设为「配置」。首页选择哪个出口，规则中的 `PROXY` 就使用哪个出口。仅用单个节点时，在首页选中它即可。要全天保持连接，可在「设置 → 按需求连接 → 始终开启」中启用。这个开关需在每台设备上单独设置。

### 五地入口与固定 SS 出口

1. 在首页添加机场订阅，把目标订阅的备注设为 `Airport`，与组名、节点名分别命名。已有订阅只需改备注，不用重新导入。打开配置内的代理分组 `youtu`，确认候选列表里只有香港、日本、新加坡、美国和台湾的机场节点。
2. 在首页编辑本地 Shadowsocks 落地节点，点「代理通过」，选择 `youtu` 并保存。回到首页，**选中 SS 落地节点**。分流规则保持 `PROXY`，直接指定 `youtu` 会跳过落地节点。
3. 连接后访问一个走代理的 IP 查询网站，核对显示的出口是 VPS。再查看代理日志，并在切换入口后确认出口没有改变。

`youtu` 按节点名称筛选，订阅更新后无需逐个改节点名。以 `http://www.gstatic.com/generate_204` 测试机场入口，周期 600 秒，超时 5 秒，切换容差 100 毫秒。测的是各入口到测试站的延迟，没有逐一比较每个入口经 VPS 的总延迟。iOS 后台执行时间可能有偏差。

### 分流与 DNS

- 以 [v2rayN 7.25.6 绕过大陆](https://github.com/2dust/v2rayN/blob/7.25.6/v2rayN/ServiceLib/Sample/custom_routing_white) 为参照。拦截所有 UDP 443，TCP 443 正常。Google 与大陆清单重叠的域名优先代理，局域网、指定的中国公共 DNS 目标、大陆域名和已知大陆 IP 直连，其余走当前代理。Apple 服务按同一套规则判断。
- 私有域名与大陆域名引用 [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules) 的 `private.txt` 和 `direct.txt`。Google 优先项、私有地址和公共 DNS 例外写在主配置里。大陆 IP 使用小火箭的 GeoIP 库，`no-resolve` 避免为判断 IP 归属额外解析域名。两个客户端的规则格式、正则支持和 IP 库有差异。
- `always-real-ip = *` 用于让 TUN 接管的查询返回真实地址。默认 DoH 使用 Cloudflare，备用为 Google，均设置 `#proxy`。命中直连域名规则的查询以及代理节点主机名查询单独使用阿里 DoH（`223.5.5.5`），节点解析无需先连上代理。代理请求也可能由远端直接解析。
- `hijack-dns` 接管列出的公共 DNS 地址的 53 端口查询。应用自带的加密 DNS 不在此范围内。可临时开启「数据」下的代理和 DNS 日志核对命中规则与查询结果，检查完关闭日志。
- 延续原配置，关闭 IPv6。节点不支持 UDP 时拒绝相应请求。开启 `close-if-proxy-chain-missing` 后，中转节点丢失时拒绝连接，避免直接连接落地节点。节点超时和手动改选出口仍需单独检查。

### 后续更新

「更新配置」会用远程文件覆盖本地对该文件的修改。更新前先备份自行添加的规则或分组。首页的机场订阅与 SS 节点单独保存，切勿把订阅地址、服务器地址或密码写进公开配置。仅刷新规则集时使用「编译配置」。

## Stash

1. 在配置列表中选择「从 URL 下载」，粘贴 Stash 的 Raw 链接。
2. 在「覆写」中从 URL 导入 [节点订阅](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Subscription.stoverride)，安装时在「机场订阅链接」填入完整订阅地址，保存并启用。若已启用旧版私人覆写，请先停用旧版。
3. 更新代理集，在 `PROXY` 中手动选择节点。初始选项 `REJECT` 会拒绝需要代理的连接。
4. 如需全天连接，在 Stash 中开启「保持运行」。

主配置只管理 DNS、分流与节点选择。订阅覆写提供远程代理集，每 24 小时检查更新。请勿提交含真实订阅地址的配置或覆写文件。

更换订阅时打开「节点订阅」→「参数」，修改后点「保存并应用」。[覆写模板](./Subscription.stoverride) 负责设置订阅地址、请求头和更新间隔。主配置会自动引入已启用覆写中的所有远程代理集。每台设备单独填写参数。

### 可选功能：五地自动测速与固定 SS 出口

保留「节点订阅」，在「覆写」中从 URL 导入 [VPS.stoverride](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/VPS.stoverride)。仅在本机输入 Shadowsocks 服务器 IP 或域名、SS 端口、加密方式和完整 SS 密码。请勿填写 SSH 登录凭据。此模板适用于无需插件的 SS 节点。

启用后在 `PROXY` 选择 `youtu`，延迟测试方式使用 HTTP HEAD。保留原分流规则，走代理的连接先经过机场，再从同一个 VPS 出口访问目标。要恢复原来的机场手选模式，停用此覆写并重新选择节点。

- 按生成时的节点名称匹配香港 14 条、日本 8 条、新加坡 8 条、美国 8 条和台湾 4 条，包含 2.5 倍线路。机场新增或改名后需要同步调整模板。
- 每 600 秒测试各条链路到 `http://www.gstatic.com/generate_204` 的延迟，超时 5 秒。当前链路健康时，候选链路快超过 100 毫秒才切换。定时探测会增加耗电和流量。
- 启用后检查出口 IP 是否为 VPS 的出口，尤其在机场节点改名、下线时。测速通过不代表 UDP 可用。

### 分流与 DNS

| 项目 | 行为 |
| --- | --- |
| UDP 443 | 优先拦截，包含大陆目标。TCP 443 不受这条规则影响 |
| Google | 命中 `GEOSITE,google` 时走 `PROXY` |
| 直连 | 局域网、中国公共 DNS 地址和域名、中国大陆 IP 与域名 |
| 其他目标 | 走 `PROXY`，切换节点时无需修改规则 |
| DNS | 默认 Fake IP，常规本地解析用腾讯和阿里普通 DNS。局域网指定后缀使用系统 DNS，部分 STUN 等域名返回真实地址 |
| IP 判断 | `no-resolve` 只检查已有 IP，避免为判断归属额外解析域名 |

[Stash 覆写说明](https://stash.wiki/configuration/override) · [Stash DNS 说明](https://stash.wiki/features/dns-server)
