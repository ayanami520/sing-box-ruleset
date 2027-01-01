# 规则集构建报告

> 由 `build.sh` 自动生成。**不含时间戳**：内容不变时不会产生提交。
> 删除明细见 `report/removed/*.txt`（未截断完整版在 `report/.full/`，不提交）；完整构建日志见 `report/build.log`。

## 总览

| 规则集 | 上游 | 本地 | 产物(B) | 原始条目 | 重复删除 | 覆盖删除 | 最终条目 | 与上次 |
|---|---|---|---|---|---|---|---|---|
| `ads` | 8 | 1 | 148453 | 20401 | 7319 | 226 | 12856 | +12 / -20 |
| `ads-domain` | 派生(ads) | 0 | 148344 | 12834 | 0 | 0 | 12834 | +12 / -20 |
| `ads-ip` | 派生(ads) | 0 | 125 | 22 | 0 | 0 | 22 | = 无变化 |
| `ai` | 1 | 0 | 2692 | 258 | 0 | 0 | 258 | = 无变化 |
| `direct-domain` | 13 | 0 | 41884 | 10574 | 519 | 2828 | 7227 | +106 / -0 |
| `direct-ip` | 1 | 0 | 34328 | 8168 | 0 | 0 | 8168 | = 无变化 |
| `google` | 1 | 0 | 7291 | 962 | 0 | 78 | 884 | = 无变化 |
| `steam-cn` | 1 | 16 | 527 | 33 | 4 | 2 | 27 | = 无变化 |
| `steam-proxy` | 0 | 38 | 460 | 38 | 0 | 0 | 38 | = 无变化 |
| `tailscale` | 1 | 0 | 80 | 3 | 0 | 0 | 3 | = 无变化 |
| `twitter` | 1 | 0 | 341 | 26 | 0 | 1 | 25 | = 无变化 |
| `us` | 1 | 8 | 667 | 60 | 0 | 0 | 60 | = 无变化 |
| `youtube` | 1 | 0 | 1374 | 194 | 0 | 1 | 193 | = 无变化 |

- `原始条目` = 各上游条目直接相加（`local/` 手写条目也算在内，含重复）；`最终条目` 才是写进 `.srs` 的条数。
- `覆盖删除` = 被更短的 `domain_suffix` 覆盖而剔除的条目（语义等价）。
- `与上次` = 相对**上次提交的 `dist/*.srs`** 的新增/移除条数（`.srs` 是二进制，这里是它唯一的人类可读 diff）。

## 匹配器体检

| 规则集 | domain | domain_suffix | domain_keyword | domain_regex | ip_cidr | 其它 | 判定 |
|---|---|---|---|---|---|---|---|
| `ads` | 145 | 12664 | 24 | 1 | 22 | 0 | ✅ |
| `ads-domain` | 145 | 12664 | 24 | 1 | 0 | 0 | ✅ |
| `ads-ip` | 0 | 0 | 0 | 0 | 22 | 0 | ✅ |
| `ai` | 55 | 202 | 0 | 1 | 0 | 0 | ✅ |
| `direct-domain` | 530 | 6688 | 0 | 9 | 0 | 0 | ✅ |
| `direct-ip` | 0 | 0 | 0 | 0 | 8168 | 0 | ✅ |
| `google` | 31 | 851 | 0 | 2 | 0 | 0 | ✅ |
| `steam-cn` | 1 | 26 | 0 | 0 | 0 | 0 | ✅ |
| `steam-proxy` | 0 | 38 | 0 | 0 | 0 | 0 | ✅ |
| `tailscale` | 0 | 3 | 0 | 0 | 0 | 0 | ✅ |
| `twitter` | 1 | 24 | 0 | 0 | 0 | 0 | ✅ |
| `us` | 0 | 59 | 1 | 0 | 0 | 0 | ✅ |
| `youtube` | 7 | 186 | 0 | 0 | 0 | 0 | ✅ |

- `domain` / `domain_suffix`：简洁字典树查找，**耗时与条数无关**，只看域名长度 ⇒ 放多少条都基本不影响速度。
- `domain_keyword`（阈值 300）：源码为 `for` 循环 + `strings.Contains`，**随条数线性变慢**。
- `domain_regex`（阈值 50）：源码为 `for` 循环 + `MatchString`，**最慢**，尽量改用 `domain_suffix`。

## 告警

无

## 各规则集明细

### ads

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 8 / 1 |
| 产物 | `dist/ads.srs` — 148453 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 20401 / 13082 / 12856 |
| 删除: 上游重复 / 被覆盖 | 7319 / 226 |
| 匹配器 | domain=145, domain_suffix=12664, domain_keyword=24, domain_regex=1, ip_cidr=22 |
| 与上次提交对比 | +12 / -20 |
| 明细 | [`report/removed/ads.txt`](removed/ads.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-category-ads-all.srs` | 8178 B | 906 |
| `adblocksingboxlite.srs` | 30464 B | 3819 |
| `category-social-media-!cn@ads.srs` | 276 B | 23 |
| `category-social-media-cn@ads.srs` | 270 B | 26 |
| `BanAD.srs` | 72023 B | 8911 |
| `BanADCompany.srs` | 1473 B | 131 |
| `BanEasyListChina.srs` | 41484 B | 5576 |
| `BanProgramAD.srs` | 7940 B | 1008 |
| `local/ads.txt` (本地手写) | - | 1 |

</details>

与上次相比 **移除 20 条**（前 10 条，完整见明细文件）：

```
domain_suffix	api.eagllwin.com
domain_suffix	bm.alimama.cn
domain_suffix	bmvip.alimama.cn
domain_suffix	cb.alimama.cn
domain_suffix	cc.sys.intl.xiaomi.com
domain_suffix	ccc.sys.intl.xiaomi.com
domain_suffix	creative.eagllwin.com
domain_suffix	datacollector-dra.dt.hicloud.com
domain_suffix	gw6.push.mcp.weibo.cn
domain_suffix	h5.eagllwin.com
```

与上次相比 **新增 12 条**（前 10 条）：

```
domain_suffix	aaxdetect.com
domain_suffix	adbxb.com
domain_suffix	advgalaxy.com
domain_suffix	baihuwang.com
domain_suffix	derbysoftsec.com
domain_suffix	icws.jb51.net
domain_suffix	mypagerank.net
domain_suffix	onlinedown.net
domain_suffix	ophoacit.com
domain_suffix	rzvxcon.bond
```

### ai

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/ai.srs` — 2692 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 258 / 258 / 258 |
| 删除: 上游重复 / 被覆盖 | 0 / 0 |
| 匹配器 | domain=55, domain_suffix=202, domain_keyword=0, domain_regex=1, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/ai.txt`](removed/ai.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-category-ai-!cn.srs` | 2688 B | 258 |

</details>

### direct-domain

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 13 / 0 |
| 产物 | `dist/direct-domain.srs` — 41884 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 10574 / 10055 / 7227 |
| 删除: 上游重复 / 被覆盖 | 519 / 2828 |
| 匹配器 | domain=530, domain_suffix=6688, domain_keyword=0, domain_regex=9, ip_cidr=0 |
| 与上次提交对比 | +106 / -0 |
| 明细 | [`report/removed/direct-domain.txt`](removed/direct-domain.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-cn.srs` | 62095 B | 9912 |
| `geosite-category-pt.srs` | 1156 B | 126 |
| `geosite-category-game-platforms-download@cn.srs` | 428 B | 24 |
| `115.srs` | 154 B | 14 |
| `category-netdisk-cn.srs` | 675 B | 90 |
| `category-social-media-cn.srs` | 852 B | 118 |
| `category-speedtest@cn.srs` | 220 B | 18 |
| `apple-cn.srs` | 1306 B | 165 |
| `apple-music@cn.srs` | 129 B | 8 |
| `aws-cn.srs` | 394 B | 28 |
| `bilibili-cdn.srs` | 184 B | 14 |
| `bilibili.srs` | 463 B | 53 |
| `bilibili2.srs` | 107 B | 4 |

</details>

与上次相比 **新增 106 条**（前 10 条）：

```
domain_suffix	21wecan.com
domain_suffix	263xmail.com
domain_suffix	360che.com
domain_suffix	5i5j.com
domain_suffix	aibank.com
domain_suffix	aidaxue.com
domain_suffix	aifuwus.com
domain_suffix	apusic.com
domain_suffix	bestcem.com
domain_suffix	bigdataxy.com
```

### direct-ip

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/direct-ip.srs` — 34328 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 8168 / 8168 / 8168 |
| 删除: 上游重复 / 被覆盖 | 0 / 0 |
| 匹配器 | domain=0, domain_suffix=0, domain_keyword=0, domain_regex=0, ip_cidr=8168 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/direct-ip.txt`](removed/direct-ip.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geoip-cn.srs` | 36036 B | 8168 |

</details>

### google

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/google.srs` — 7291 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 962 / 962 / 884 |
| 删除: 上游重复 / 被覆盖 | 0 / 78 |
| 匹配器 | domain=31, domain_suffix=851, domain_keyword=0, domain_regex=2, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/google.txt`](removed/google.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-google.srs` | 8004 B | 962 |

</details>

### steam-cn

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 16 |
| 产物 | `dist/steam-cn.srs` — 527 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 33 / 29 / 27 |
| 删除: 上游重复 / 被覆盖 | 4 / 2 |
| 匹配器 | domain=1, domain_suffix=26, domain_keyword=0, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/steam-cn.txt`](removed/steam-cn.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-steam%40cn.srs` | 305 B | 17 |
| `local/steam-cn.txt` (本地手写) | - | 16 |

</details>

### steam-proxy

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 0 / 38 |
| 产物 | `dist/steam-proxy.srs` — 460 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 38 / 38 / 38 |
| 删除: 上游重复 / 被覆盖 | 0 / 0 |
| 匹配器 | domain=0, domain_suffix=38, domain_keyword=0, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/steam-proxy.txt`](removed/steam-proxy.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `local/steam-proxy.txt` (本地手写) | - | 38 |

</details>

### tailscale

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/tailscale.srs` — 80 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 3 / 3 / 3 |
| 删除: 上游重复 / 被覆盖 | 0 / 0 |
| 匹配器 | domain=0, domain_suffix=3, domain_keyword=0, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/tailscale.txt`](removed/tailscale.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-tailscale.srs` | 77 B | 3 |

</details>

### twitter

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/twitter.srs` — 341 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 26 / 26 / 25 |
| 删除: 上游重复 / 被覆盖 | 0 / 1 |
| 匹配器 | domain=1, domain_suffix=24, domain_keyword=0, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/twitter.txt`](removed/twitter.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-twitter.srs` | 341 B | 26 |

</details>

### us

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 8 |
| 产物 | `dist/us.srs` — 667 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 60 / 60 / 60 |
| 删除: 上游重复 / 被覆盖 | 0 / 0 |
| 匹配器 | domain=0, domain_suffix=59, domain_keyword=1, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/us.txt`](removed/us.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `18comic.srs` | 580 B | 52 |
| `local/us.txt` (本地手写) | - | 8 |

</details>

### youtube

| 项 | 值 |
|---|---|
| 上游数 / 本地条目 | 1 / 0 |
| 产物 | `dist/youtube.srs` — 1374 B |
| 条目: 原始 / 去重后 / 覆盖过滤后 | 194 / 194 / 193 |
| 删除: 上游重复 / 被覆盖 | 0 / 1 |
| 匹配器 | domain=7, domain_suffix=186, domain_keyword=0, domain_regex=0, ip_cidr=0 |
| 与上次提交对比 | = 无变化 |
| 明细 | [`report/removed/youtube.txt`](removed/youtube.txt) |

<details><summary>上游明细</summary>

| 上游 | 原始体积 | 条目 |
|---|---|---|
| `geosite-youtube.srs` | 1367 B | 194 |

</details>
