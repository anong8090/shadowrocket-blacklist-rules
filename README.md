# Shadowrocket 黑名单规则（个人自用）

纯域名黑名单版 v6.14：只有需要走代理的域名/规则集走 PROXY，其余全部直连。

- 规则段：34 条写死 PROXY 规则 + 8 个远程规则集（含 Global DOMAIN-SET 35,132 条域名）+ 46 条 DIRECT 豁免（富途/Moomoo 41 条 + 苹果 5 条） + `FINAL,DIRECT`
- 无策略组：走哪个节点只由 Shadowrocket 首页选中的节点决定
- 无单独 DIRECT 规则：中国域名、微信、B站等靠 FINAL 兜底直连
- 核心名单：blackmatrix7 Global（35,312 条）+ Google / YouTube / Telegram / Facebook / Gemini / Mail 等规则集，另含 Muse / Meta 域名（muse.ai、meta.ai 等）
- 规则集为远程 RULE-SET，Shadowrocket 内可自动更新

## v6.14 变更（2026-12-03）

全表复审精简（覆盖不变，只减冗余）：① Google 表由 LingJingMaster 换成 blackmatrix7 同名表，统一名单来源；② 删 LingJingMaster AI 表——实查 grok.com、x.ai、perplexity.ai 均在 Global 内，核心 AI 已写死、Gemini 有专表；③ 删 GitHub / GitLab / Atlassian 三张分表，内容与 Global 高度重叠（GitHub 另有四条写死）；④ skip-proxy 删基底模板残留的建行 / 农行 / 邮储域名。两处复审后决定不动：Mail 表保留——实查 office365.com、hotmail.com 不在 Global 内，它是 Outlook 应用端点的唯一覆盖；mzstatic.com 不在 Global 内、本来就走直连，苹果直连口径无缺口，不补规则。

## v6.13 变更（2026-11-30）

写死 T3 Connect 中转域名 1 条 PROXY：`t3coderelay.com`（后缀）。起因：手机 T3 App 经 T3 Connect 连 Mac mini 时，诊断显示「此设备」「T3 Connect」均正常，失败在取主机隧道地址一步——`prod-*.t3coderelay.com/.well-known/t3/environment` 直连传输层失败（T3 官方排查文档同款报错，指向本机 VPN／DNS 过滤）。该域名不在 Global 大名单内，规则模式下走直连被挡，补后缀规则走代理解决。

## v6.12 变更（2026-11-21）

按用户要求，苹果走代理的规则全部删除：v6.8～v6.10 为 Apple Intelligence 加的 19 条（apple.com / icloud.com 各子域、api-siri-prod、issuer、DOMAIN-KEYWORD siri、icloud-content.com）全数移除，苹果恢复 v6.6 的全直连口径，DIRECT 豁免段重新全面生效（apple.news 不在豁免内、仍随 Global 走代理）。原 AI 段中 4 条非苹果规则予以保留——challenges.cloudflare.com、accounts.google.com、oaistatic.com、oaiusercontent.com 属 ChatGPT 登录链、不是苹果流量，改段名为「ChatGPT 登录链」。

## v6.11 变更（2026-11-15）

写死 CapCut（国际版剪映）5 条 PROXY：`capcut.com`、`capcutapi.com`、`capcutcdn.com`（后缀）+ `lv-api.ulikecam.com`、`lv-pc-api.ulikecam.com`（精确域名）。起因：CapCut 域名不在 Global 大名单内，规则模式下走直连、被 CapCut 按地区挡住连不上（已实测全局模式可连）。域名集取自 yxcn 维护版配置中的 CapCut 代理例外。注：ulikecam 是字节的相机域、与国内剪映共用基础设施，此处只精确匹配两个 API 域名、不用后缀；若国内剪映出现异常，删这两行即可。

## v6.10 变更（2026-11-11）

AI 段最前置顶两条：`api-siri-prod.apple.com`（DOMAIN 精确匹配）与 `issuer.apple.com`（后缀）。出处是 GestaltX 仓库 Issue #101 的同症状实证：Siri 只有本地功能可用、联网问答不行，最后查明是 Siri 联网搜索入口 api-siri-prod 被泛 apple.com 直连规则吞掉；issuer.apple.com 是同帖补的 PCC 令牌发行域名。两条置于整个规则段靠前位置，确保不被苹果 DIRECT 豁免命中。

## v6.9 变更（2026-11-11）

苹果 AI 段补 ChatGPT 扩展登录链 7 条（规则模式下扩展登录报「无法登入」；按用户要求先补候选、不等日志实锤）：`challenges.cloudflare.com`（OpenAI 登录的 Cloudflare Turnstile 人机验证，最可疑）、`appleid.apple.com`、`gsa.apple.com`、`idmsa.apple.com`（Apple 账号登录三件套，须留在 AI 段内、苹果 DIRECT 豁免之前）、`accounts.google.com`（Google 登录入口，写死防漏）、`oaistatic.com`、`oaiusercontent.com`（OpenAI 的独立根域，不在 openai.com 后缀覆盖内）。

## v6.8 变更（2026-11-10）

新增「苹果 AI 专用」代理段（14 条，源自 AiLac 的清单），置于苹果 DIRECT 豁免之前：itunes、smp-device-content、xp、mesu、smoot 等 apple.com 子域、guzzoni.apple.com（Siri）、gs-loc-cn、gspe1-ssl、icloud 的 gateway/setup/p150-acsegateway、bag.itunes、DOMAIN-KEYWORD siri、icloud-content.com 全部走 PROXY，保证 GestaltX 开出的 Apple Intelligence 在规则模式下也能连上苹果的资格与模型服务器；其余苹果域名仍按 v6.6 直连。清单里的 chatgpt.com、openai.com 配置中已有，未重复添加。同步把 `*.icloud-content.com` 从 skip-proxy 移除，否则它会压住 icloud-content 的 PROXY 规则。注意取舍：icloud-content.com 同时承载 iCloud 内容下载，走代理后 iCloud 同步会经节点、速度与流量成本上升；若只想保 AI 而不想让 iCloud 下载走代理，可单独删该行。

## v6.7 变更（2026-11-05，全表审计清理）

逐条审计了全部规则集与写死规则，删掉 5 处不合理/遗留项：

1. **删 Microsoft 全家桶表**（blackmatrix7 Microsoft.list，671 条）：这是微软全产品线清单而非被墙清单，连 `azure.cn`、`aadrm.cn` 等微软中国云（世纪互联）域名都被送去代理。删除后 `microsoft.com`、`bing.com`、`onedrive.com`、`linkedin.com`、`skype.com`、`xbox` 等仍在 Global 大名单内继续走代理，不受影响；微软中国云与冷门 Azure/开发域名改走直连。
2. **删 HK_Broker 券商整表**：富途已在 v6.5 豁免，该表只剩一堆富途后端 IP 段与未使用的长桥/老虎/嘉信/雪球；盈透（interactivebrokers.com、.com.hk、ibkr.com）经实查在 Global 大名单内已有，另在配置里写死 `interactivebrokers.com`、`ibkr.com` 双保险。长桥/老虎/嘉信/雪球转直连（大陆均可直达）。
3. **删 `IP-CIDR,208.54.0.0/16,PROXY`**：美国 T-Mobile 的 IP 段，原基底遗留，与本配置用途无关。
4. **删 [URL Rewrite] 与 MITM 主机名**：google.cn/g.cn 跳转重写在 MITM 关闭时本就是死配置，一并删除；[MITM] 只留 `enable = false`。
5. **删 [Host] 里 5 条 dns-sd 残留**：带具体网段（10.211.55.x 等）的是原作者局域网的记录，与本机无关；通用项保留。

另外苹果 DIRECT 豁免补上 `icloud.com.cn`（Mail 规则集原本把 mail.icloud.com.cn 送去代理）。

## v6.6 变更（2026-11-05）

苹果改直连：实查苹果被代理有三处来源——Global 大名单收了 `apple.com` 与 `icloud.com`（含 icloud-content.com、apple-cloudkit.com）、LingJing 的 ApplePush 推送表、以及一条把 TCP 5223 端口（苹果推送专用端口）一律送代理的 AND 规则。v6.6 在规则段最前加 4 条苹果 DIRECT 豁免，并删掉 ApplePush 规则集与 5223 强制代理规则。`apple.news`（Apple News）不在豁免内，仍随 Global 走代理。若后续国外 App 推送明显变不及时，多半是推送改走直连所致，可单独恢复推送规则。

## v6.5 变更（2026-11-02）

富途 / Moomoo 改直连：HK_Broker 券商表与 Global 大名单都收录了富途全系域名（futunn.com、futu5.com 等），在规则段最前面加 41 条 DOMAIN-SUFFIX DIRECT 豁免（覆盖 HK_Broker 与 Global 两处来源的富途/Moomoo 域名全集）。同一张 HK_Broker 表里的盈透（Interactive Brokers）、长桥、老虎、嘉信不在豁免内，仍走 PROXY。注：HK_Broker 表里还有一批富途后端 IP-CIDR，纯按 IP 发起的连接仍可能命中代理，富途 App 的行情/交易接口均为域名连接，不受影响。

## v6.4 变更（2026-10-31，修 v6 的误删）

v6 时误把 `Global_Domain.list` 当作与 Global RULE-SET 重复而删除。实查 blackmatrix7 文件结构：Global 的 34,993 条 DOMAIN-SUFFIX 全部在 `Global_Domain.list`（DOMAIN-SET 格式），`Global.list` 本体只有 36 条关键词、119 条 IP-CIDR、46 条 USER-AGENT。删除后大名单主体实际缺失，专项表之外的站点（包括 github.com 的部分覆盖）只能落 FINAL 直连。v6.4 恢复该 DOMAIN-SET，并写死 GitHub 家族四域名（github.com、githubusercontent.com、githubassets.com、github.io），不再单靠远程表加载。

## v6.3 变更（2026-10-31）

一分机场面板/订阅域名走 PROXY（直连打不开）：`xn--4gqx1hgtfdmt.com`（一分机场.com 面板）、`yfjc.my`（订阅转换等）、`yfjc.win`（官方网盘/教程）、`yfjc.sbs`（节点根域，兜住同根域的面板/API；节点连接本身由 App 直连、不受规则影响）。

## v6.2 变更（2026-10-31，对照 Johnshall 31k star 版）

1. `tun-excluded-routes` 补 `198.18.0.0/15`（代理假 IP 段）与 IPv6 私有/保留段（::1/128、2001:db8::/32、fc00::/7、fe80::/10、ff00::/8）
2. `skip-proxy` 补 `fe80::/10`、`fc00::/7`、`*.lan`、`*.internal`
3. Muse/Meta 段写死 Instagram：instagram.com、cdninstagram.com、instagr.am

## v6.1 变更（2026-10-31，对照 LOWERTOP 无策略组版）

1. `ipv6` 改为 true（prefer-ipv6 仍为 false），避免影响机场节点解析/连接
2. `dns-direct-system` 改为 false：直连域名也走配置的国内 DoH，不再用运营商系统 DNS
3. `dns-direct-fallback-proxy` 改为 true：直连解析失败时走代理兜底
4. 新增 `stun-response-ip = 1.1.1.1` / `stun-response-ipv6 = ::1`，防 WebRTC 泄漏真实 IP

## v6 变更（2026-10-31）

1. DNS 改国内 DoH 直连（doh.pub / alidns + 223.5.5.5 / 119.29.29.29），不再全部走代理；hijack-dns 只留 8.8.8.8 / 8.8.4.4，fallback 改 system
2. MITM 关闭（订阅版无 CA 证书，原开启状态不生效）
3. 删除重复的 Global_Domain DOMAIN-SET，只保留 Global RULE-SET
4. 写死 Claude / OpenAI 域名：claude.ai、anthropic.com、openai.com、chatgpt.com

## 订阅链接（Raw）

```
https://raw.githubusercontent.com/anong8090/shadowrocket-blacklist-rules/main/merged-blacklist.conf
```

## 导入方法

1. 复制上面的 Raw 链接
2. Shadowrocket → 配置 → 右上角 `+` → 粘贴链接 → 下载
3. 点已下载的配置，设为使用中
4. 首页添加自己的节点/订阅，选一个可用节点连接，全局路由选「配置」

已导入过的，在远程文件上更新一次即可升级到 v6.14。

注：本配置不含任何节点、账号或密钥。
