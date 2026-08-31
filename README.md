# VPS for WordPress 建站指南：WordPress 到底要选多大配置的 VPS？CN2 GIA、9929 线路怎么挑？DigitalVirt 全套餐价格对比 + 优惠码整理（附完整部署流程）

## 先聊聊你为什么会搜"VPS for WordPress"

我猜你大概率是这么个情况：WordPress 博客或者企业站跑了一阵子，虚拟主机开始闹脾气了。访问高峰期页面转圈，后台登进去点个“更新插件”能卡出心脏病，想去装个缓存插件、改个 php.ini，主机商回你一句“虚拟主机不支持自定义配置”。又或者，你压根就是新站，听说共享主机便宜，但转念一想——便宜的那点钱，够买几杯奶茶？省下来，换来的是跟几百个站点挤一台服务器，隔壁老王那个被采集到起飞的站一卡，你也跟着陪葬。

所以你搜了 "VPS for WordPress"。这个搜索词其实特别诚实：它意味着你已经不想再当“托管式韭菜”了，你想要一台自己的服务器，资源独享、想装什么装什么、想怎么调就怎么调。

但紧接着，新的问题就来了，而且是一个接一个：

- WordPress 最低要多少内存才不卡？
- CPU 核数重要还是内存重要？
- 听说还有线路之分——CN2 GIA、AS9929、CMIN2，这都什么黑话？
- 月付多少钱算合理？怎么买最省？

这篇文章就把这些问题一次讲完。顺手会把 DigitalVirt 这家的全部套餐和价格摊开给你看——这是一家主打亚太访问优化的云服务商，机房在洛杉矶、东京、香港，线路覆盖电信 CN2 GIA、联通 AS9929/4837、移动 CMI/CMIN2，正好是 WordPress 建站圈里最常被拿来比较的那几条“精品线路”。套餐表我按产品线全列了，价格、配置、购买入口一目了然。

## 为什么 WordPress 站点值得上 VPS

先说结论：WordPress 本身不挑服务器，它挑的是“资源够不够、卡不卡”。共享主机和 VPS 的差别，说白了就是合租和整租的差别。合租便宜，但邻居半夜蹦迪你也得听着；整租贵一点，但整个屋子都是你的。

具体到 WordPress，VPS 能给你这几样共享主机给不了的东西：

- **资源独享**：CPU 和内存是你自己的，别的站爆了不会连累你的 WordPress 白屏。
- **环境自由**：PHP 版本、数据库参数、OPcache、Redis 对象缓存，统统自己配。WordPress 站点上了 Redis 之后速度起飞，这是共享主机上很难体验到的。
- **装缓存不设限**：服务器级缓存方案想怎么折腾怎么折腾。
- **可控的安全边界**：自己的 SSH，自己的防火墙规则，不用跟几百个陌生站点共呼吸。

当然，VPS 也有个绕不开的门槛：你得自己动手。别慌，后面我会给你一个从零到 WordPress 上线的流程，不难，照着做就行。

## 选 VPS for WordPress，到底看哪几个指标

这部分是干货，建议看完再去看套餐表，不然表格里一堆参数你会晕。

1. **内存，第一位。** WordPress + MySQL + PHP 这套组合，1GB 内存属于“能跑，但别指望它跑得欢”——数据库一查稍微复杂点就容易顶到墙。**个人博客 1C2G 起步，企业站或者装了 WooCommerce 的电商站，直接 2C2G 或 2C4G。**
2. **硬盘类型，第二位。** 优先 NVMe SSD。数据库读写全看它，机械盘和 NVMe 的差距，比很多人想象的夸张得多。DigitalVirt 全系都是 NVMe SSD，这点不用纠结。
3. **CPU，看核数也看代次。** AMD EPYC 这类新架构单核性能强，WordPress 这种吃单核响应的应用反而受益。低配站 1 核够用，上了插件二三十个的站建议 2 核起步。
4. **流量和带宽。** 个人博客月流量 1TB 绰绰有余；带图带视频的站点往 2TB 以上看。带宽方面，300Mbps 起的峰值带宽对国内访客来说已经相当奢侈——要知道很多大牌海外 VPS 还停留在 100Mbps。
5. **线路，中国大陆访客的重点。** 这就是前面说的黑话时间：
   - **电信 CN2 GIA**：电信方向的顶级回程线路，晚高峰稳，做站首选，价格也最贵。
   - **联通 AS9929**：联通精品线路，性价比和速度的平衡点，实测国内 ping 大约 150–180ms，下载 20–30MB/s。
   - **移动 CMI / CMIN2**：移动方向的优化线路，CMIN2 是 CMI 的升级款，移动用户访问体验好。
   - **联通 AS4837**：联通普通直连线路，全产品线里价格最低，带宽给得最狠（1Gbps），适合预算优先的入门玩家。
   - **香港 / 日本机房**：物理距离近，延迟天然低，香港 Pro 精品线路到大陆 ping 能压到 30–50ms，体验接近国内服务器。

6. **计费周期。** 月付灵活，年付便宜。如果你确定要长期用，年付 + 年付专属优惠码，是最省钱的组合。

## DigitalVirt 是个什么来头

简单交代一下这家。DigitalVirt 是一家主打亚太访问优化的云服务商，LLC 注册，机房部署在洛杉矶、东京、香港三个节点，走 T3 级以上数据中心。技术上全系 KVM 虚拟化（就是你可以自己换内核、装 Docker、跑什么都不会被宿主机限制的那种真虚拟化），承诺 **99.95% 服务可用性**和 **99.99% 数据可靠性**，控制台 7×24 小时可操作，也有工程师客服值班。

它家最大的卖点就是前面反复出现的那些线路：CN2 GIA、AS9929、AS4837、CMI/CMIN2、日本软银。大陆三网用户访问速度比较稳，这也是它在 WordPress 建站圈子里口碑不错的原因。系统镜像覆盖主流 Linux 发行版和 Windows Server（Windows 建议配 4GB 内存起的方案），支持支付宝、微信付款，上手门槛不高。

👉 [点这里查看 DigitalVirt 官网与全部产品](https://bit.ly/Digitalvirt)

## 全套餐价格对比表（按产品线分组）

下面是官网目前在售的主要方案，**价格为官方原价，购买时记得叠加文末的优惠码**。套餐配置和价格官方会不定期微调，下单前以官方页面实时显示为准。

### 洛杉矶电信 CN2 GIA 线路（建站稳定首选）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 20GB | 1TB | 1Gbps | ¥79 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=30) |
| 1核 | 2GB | 30GB | 2TB | 1Gbps | ¥159 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=31) |
| 2核 | 2GB | 40GB | 3TB | 1Gbps | ¥319 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=32) |
| 2核 | 4GB | 50GB | 5TB | 1Gbps | ¥699 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=33) |

### 洛杉矶联通 AS9929 线路（均衡之选，性价比狠）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 2核 | 1GB | 10GB | 1TB | 300Mbps | ¥35 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=9) |
| 2核 | 2GB | 20GB | 2TB | 300Mbps | ¥55 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=10) |
| 4核 | 2GB | 30GB | 3TB | 500Mbps | ¥75 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=11) |
| 4核 | 4GB | 50GB | 5TB | 500Mbps | ¥95 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=12) |
| 6核 | 4GB | 60GB | 6TB | 500Mbps | ¥125 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=16) |
| 6核 | 6GB | 80GB | 6TB | 500Mbps | ¥159 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=17) |
| 8核 | 6GB | 120GB | 6TB | 500Mbps | ¥199 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=18) |
| 8核 | 8GB | 150GB | 6TB | 500Mbps | ¥299 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=19) |

### 洛杉矶联通 AS4837 线路（入门性价比，1Gbps 大带宽）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 10GB | 1TB | 1Gbps | ¥29 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=34) |
| 1核 | 2GB | 20GB | 2TB | 1Gbps | ¥49 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=35) |
| 2核 | 2GB | 30GB | 3TB | 1Gbps | ¥69 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=36) |
| 2核 | 4GB | 50GB | 5TB | 1Gbps | ¥129 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=37) |

### 洛杉矶移动 CMIN2 线路（移动用户友好）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 20GB | 1TB | 300Mbps | ¥59 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=73) |
| 1核 | 2GB | 30GB | 2TB | 400Mbps | ¥99 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=74) |
| 2核 | 2GB | 40GB | 3TB | 500Mbps | ¥169 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=75) |
| 2核 | 4GB | 50GB | 5TB | 500Mbps | ¥269 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=76) |

### 洛杉矶 Lite / Pro 系列（家宽原生 IP 与精品网）

Lite 为 BGP 直连家宽原生 IP，适合有原生 IP 需求的场景；Pro 为精品网线路（CN2 GIA + CMIN2 + 9929），适合对访问质量要求高的建站用户。

| 系列 | CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lite | 1核 | 1GB | 20GB | 1TB | 1Gbps | ¥29 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=21) |
| Lite | 1核 | 2GB | 30GB | 2TB | 1Gbps | ¥49 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=22) |
| Lite | 2核 | 2GB | 40GB | 3TB | 1Gbps | ¥59 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=23) |
| Lite | 2核 | 4GB | 50GB | 5TB | 1Gbps | ¥99 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=24) |
| Pro | 1核 | 1GB | 20GB | 1TB | 500Mbps | ¥59 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=90) |
| Pro | 1核 | 2GB | 30GB | 2TB | 500Mbps | ¥89 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=91) |
| Pro | 2核 | 2GB | 40GB | 3TB | 500Mbps | ¥129 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=92) |
| Pro | 2核 | 4GB | 50GB | 5TB | 500Mbps | ¥169 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=93) |

### 香港 Pro 精品线路（三网直连，大陆访问 30–50ms）

香港精品网：电信 CN2 + 联通 10099 + 移动 CMI，三网直连，做面向国内用户的 WordPress 站体验非常顶。

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 20GB | 1TB | 200Mbps | ¥109 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=77) |
| 1核 | 2GB | 30GB | 2TB | 300Mbps | ¥189 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=78) |
| 2核 | 2GB | 40GB | 3TB | 400Mbps | ¥289 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=79) |
| 2核 | 4GB | 50GB | 5TB | 500Mbps | ¥489 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=80) |

### 香港 Plus 三网直连线路（T3 机房，建站稳）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 10GB | 500GB | 200Mbps | ¥79 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=25) |
| 1核 | 2GB | 20GB | 1TB | 400Mbps | ¥129 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=26) |
| 2核 | 2GB | 30GB | 2TB | 600Mbps | ¥199 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=27) |
| 2核 | 4GB | 40GB | 5TB | 1000Mbps | ¥399 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=28) |

### 香港 Lite 国际线路（无大陆优化，海外访问友好）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 | 1GB | 10GB | 1TB | 1Gbps | ¥19 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=94) |
| 1核 | 2GB | 20GB | 2TB | 300Mbps | ¥39 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=95) |
| 2核 | 2GB | 30GB | 3TB | 400Mbps | ¥59 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=96) |
| 2核 | 4GB | 50GB | 5TB | 500Mbps | ¥109 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=97) |

### 日本 Lite BGP 线路（东京机房，IIJ + BBTEC + Lumen）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 EPYC | 1GB | 20GB | 1TB | 1Gbps | ¥49 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=42) |
| 1核 EPYC | 2GB | 30GB | 2TB | 1Gbps | ¥79 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=43) |
| 2核 EPYC | 2GB | 40GB | 3TB | 1Gbps | ¥139 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=44) |
| 2核 EPYC | 4GB | 50GB | 5TB | 1Gbps | ¥169 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=45) |

### 德国法兰克福 AS9929 线路（欧洲节点，三网回程优化）

| CPU | 内存 | NVMe | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| 1核 EPYC | 1GB | 10GB | 1TB | 300Mbps | ¥39 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=115) |
| 1核 EPYC | 2GB | 20GB | 2TB | 300Mbps | ¥69 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=116) |
| 2核 EPYC | 2GB | 30GB | 3TB | 500Mbps | ¥89 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=117) |
| 2核 EPYC | 4GB | 40GB | 5TB | 500Mbps | ¥169 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=118) |

### TikTok 跨境专属方案（原生 IP + 双 ISP + 独享资源）

| 方案 | CPU | 线路 | 月流量 | 峰值带宽 | 价格（月付） | 购买入口 |
| --- | --- | --- | --- | --- | --- | --- |
| TikTok1 | 独享 CPU | 三网优化 | 1TB | 100Mbps | ¥88 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=56) |
| TikTok2 | 独享 CPU | 三网优化 | 2TB | 200Mbps | ¥288 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=57) |
| TikTok3 | 独享 CPU | 三网优化 | 5TB | 500Mbps | ¥688 | [点击购买](https://digitalvirt.com/aff.php?aff=1298&pid=58) |

除了以上 VPS 方案，DigitalVirt 在洛杉矶、香港、东京机房还有物理服务器（独服）业务，配置从 E3-1230v5 / 16GB 到 EPYC 7302 双路 / 256GB，带宽走 CN2 GIA、CMI、9929 等线路，月付从 ¥500 到 ¥10500 不等，适合流量大到 VPS 已经扛不住、或者需要独立硬件的 WordPress 站群玩家。👉 [有需要的可以点这里去官网看独服产品线](https://bit.ly/Digitalvirt)

## 当前有效优惠码整理

购买的时候在服务器配置页的优惠码输入框里填上就行，验证后能看到折扣金额。注意：**使用优惠码的产品不再支持退款**，所以下手前想清楚。

- **HY1K5L5YY6** —— 全场 8.5 折循环优惠，月付、年付均可用，有效期至 2026 年 12 月 31 日。不确定要不要长期用、先月付试试水的，用这个。
- **DigitalVirt/Annually/20FF** —— 全场 8 折循环优惠，仅限年付，续费同价。确定长期用、想一步到位的，年付 + 这个码最省。
- **DigitalVirt/US/9929/40OFF** —— 洛杉矶 9929 线路 6 折循环优惠，月付年付均可，叠加后入门款低至约 ¥21/月，而且使用后 CPU 规格还会翻倍，9929 用户圈子里口碑很好。
- **DigitalVirt/CMIN2/60** —— CMIN2 线路 6 折循环优惠，¥59 的入门款折后约 ¥35/月。
- **DigitalVirt/2024/HongKongLite** —— 香港 Lite 系列 5 折，年付折后低至 ¥95/年，是目前香港方向最便宜的入手价。

👉 [点我去 DigitalVirt 官网选套餐](https://bit.ly/Digitalvirt)

## WordPress 部署上手流程（从裸机到上线）

买完 VPS，登录控制台你会拿到一个 IP 和 root 密码。接下来五步走完，你的 WordPress 就上线了：

1. **装系统**：控制台里选镜像。WordPress 推荐 Debian 12 或 Ubuntu 22.04/24.04，这两个发行版资料多、踩坑少。
2. **连服务器**：Windows 用户用 Termius 或系统自带 PowerShell 的 `ssh`，Mac/Linux 直接终端 `ssh root@你的IP`。
3. **装环境**：两条路子。图省事就装宝塔面板或 aaPanel（海外版宝塔），点几下鼠标 Nginx + MySQL + PHP 一套齐活；想干净高效就敲命令装 LNMP 或者用 Docker Compose 拉一套 WordPress 官方镜像。个人建议新手走面板，熟手走 Docker，都能把 WordPress 伺候得舒舒服服。
4. **建库装站**：面板里创建数据库 → 下载 WordPress 最新包丢进站点目录 → 访问域名进入著名的“五分钟安装向导”，填库名、用户名、密码，一路下一步。
5. **上 HTTPS + 缓存**：SSL 证书用 Let's Encrypt 免费签一个，全站强制 HTTPS；再装个 WP Super Cache 或 W3 Total Cache，有条件加 Redis 对象缓存。这一步做完，页面速度会有肉眼可见的提升。

一个小提醒：服务器买来别用来放任何违规内容（BT、网盘、发包、攻击、跨境访问节点等都在官方禁止列表里），一旦发现是直接停机不退款的，别给自己找麻烦。

## 按场景挑套餐，我的推荐清单

表格看花眼了？直接抄作业：

- **个人博客 / 轻量站，预算有限**：洛杉矶 4837 的 1C2G（¥49/月）或者 Lite 的 1C2G（¥49/月），1Gbps 大带宽 + 8.5 折码，月付四十来块，能跑得非常体面。👉 [4837 线路 1C2G 点这里买](https://digitalvirt.com/aff.php?aff=1298&pid=35)
- **正经企业站 / 有排名压力的站**：CN2 GIA 1C2G（¥159/月）或 9929 的 2C2G（¥55/月，叠 6 折码约 ¥33/月）。晚高峰稳如老狗，搜索引擎抓取也更顺畅。👉 [9929 线路 2C2G 点这里买](https://digitalvirt.com/aff.php?aff=1298&pid=10)
- **国内用户为主、追求极致速度**：香港 Pro 1C2G（¥189/月），30–50ms 的延迟，体验接近国内服务器，预算够就上。👉 [香港 Pro 1C2G 点这里买](https://digitalvirt.com/aff.php?aff=1298&pid=78)
- **WooCommerce 电商 / 多站**：9929 的 4C4G（¥95/月）或 CN2 GIA 的 2C2G（¥319/月），内存和 CPU 都给足，数据库不憋屈。👉 [9929 线路 4C4G 点这里买](https://digitalvirt.com/aff.php?aff=1298&pid=12)
- **移动用户占大头**：CMIN2 的 1C2G（¥99/月，叠 6 折码约 ¥59/月）。👉 [CMIN2 线路 1C2G 点这里买](https://digitalvirt.com/aff.php?aff=1298&pid=74)

## 几个你大概率会问的问题

- **能退款吗？** 正价商品、总流量不超过 10GB 可以全额退款；用了优惠码、参加了促销、流量超 10GB、IP 被封锁的，都不退款。
- **带宽是独享吗？** 默认共享，标注“保证带宽”的为独享。国际带宽受出口和高峰期影响，官方保证 99% 时段达到标称带宽。
- **IP 是原生的吗？** 洛杉矶地区为原生 IP；香港和日本为广播 IP，查询归属地时可能显示其他地区。
- **可以换 IP 吗？** 可以，IPv4 付费更换，¥30/次。IP 被墙了自己花三十块换一个，这个售后逻辑对建站用户还挺友好。
- **支持什么付款？** 支付宝、微信都行，国内用户零门槛。

## 最后说两句

选 VPS for WordPress 这件事，说难不难，说简单也不简单。配置看内存和 NVMe，大陆访客看线路，钱包看优惠码——这三条抓住，基本就不会买错。DigitalVirt 的优势在于线路全、价格带宽（从 ¥19 的香港 Lite 到几千块的独服都有），而且月付门槛低，先用一个月试试水，不合意换就是了，成本可控。

👉 [现在去 DigitalVirt 官网看看在售套餐](https://bit.ly/Digitalvirt)

你的 WordPress 站，值得一台不被邻居拖累的服务器。
