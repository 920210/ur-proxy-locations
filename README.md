# UR 线路清单（自动更新）

UR（bringyour）网络的**国家/地区线路清单**，由 GitHub Actions 定时从官方只读接口抓取并提交，任何程序可直接 HTTP 拉取，不依赖本机客户端、不需要 API Key。

## 直接拉取

```
https://raw.githubusercontent.com/920210/ur-proxy-locations/main/locations.json
```

国内访问 raw 偶尔被 DNS 污染，推荐用 jsDelivr 镜像（CDN，通常更快更稳）：

```
https://cdn.jsdelivr.net/gh/920210/ur-proxy-locations@main/locations.json
```

两个地址内容相同；raw 走 CDN、jsDelivr 走它自己的节点，客户端高频拉都会被缓存命中，不必自己限频。

## 数据结构

```json
{
  "updatedAt": 1797133454,
  "updatedAtISO": "2026-12-13T03:44:14Z",
  "source": "https://api.bringyour.com/network/provider-locations",
  "count": 84,
  "totalProviders": 37787,
  "regions": [
    { "cc": "US", "name": "United States", "providers": 29669 },
    { "cc": "FR", "name": "France", "providers": 2070 }
  ]
}
```

| 字段 | 含义 |
|---|---|
| `updatedAt` / `updatedAtISO` | 本文件生成时间（Unix 秒 / UTC ISO8601） |
| `count` | 有节点的国家/地区数量 |
| `totalProviders` | 全部出口节点数 |
| `regions[].cc` | 两位国家代码（大写） |
| `regions[].name` | 国家英文名 |
| `regions[].providers` | 该地区当前可用出口节点数 |

按 `providers` 降序排列。

## 更新机制

`.github/workflows/locations.yml` 每小时（cron `17 * * * *`）执行一次：`curl` 官方 `provider-locations`（该接口无需鉴权）→ `jq` 精简字段 → 有变化就 commit 回 `main`。也可以在仓库 Actions 页面手动 `Run workflow` 立即刷新。

免费号限制下偶尔会拉取失败，workflow 带有 3 次重试；失败时不会覆盖旧文件，上一次的数据继续可用。

## 这个清单能做什么、不能做什么

**能**：选地区、统计节点分布、给客户端做地区下拉框、监控某国节点是否下架。

**不能**：直接当代理用。真正出网要现场调 `POST /network/auth-client` 抽一个出口，拿到 `https_proxy_url` + `auth_token`，这绑定你的账号（免费号 1 个活跃槽、每分钟最多 5 个新代理），无法公开分发。清单只是"哪里有节点"，不含任何可用代理或密钥。

## 在自己的程序里用

```powershell
$r = Invoke-RestMethod "https://raw.githubusercontent.com/920210/ur-proxy-locations/main/locations.json"
"$($r.count) 个地区，共 $($r.totalProviders) 节点"
$r.regions | Where-Object providers -gt 1000 | Format-Table cc,name,providers
```

```python
import requests
r = requests.get("https://raw.githubusercontent.com/920210/ur-proxy-locations/main/locations.json", timeout=15).json()
print(r["count"], r["totalProviders"], [x["cc"] for x in r["regions"][:5]])
```

## 说明

- 数据来自 UR 官方公开接口，仅做字段精简与排序，不含任何账号、密钥或代理凭据。
- 本项目与 UR/bringyour 官方无关，仅作线路信息聚合。
