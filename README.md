# llm-rules

各 profile 共用的路由规则清单，只含公开域名，不含任何节点或凭据。
所有 `.list` / `.yaml` 都由 `sync.py` 在本地**展开**生成（不嵌套引用别的清单），GitHub Action 每天自动同步。

## 文件

| 数据源（手写） | 生成物 | 用途 |
| --- | --- | --- |
| `custom.yaml` + 上游 AI 规则集 | `llm.list` / `llm.yaml` | AI 服务走代理（Shadowrocket / Clash） |
| `custom.yaml` + 上游 AI 规则集 + `custom-hk.yaml` | `hk.list` | HKV2 profile：默认直连，只有这份走代理 |
| `custom-cn.yaml` | `cn.list` | CN profile：大陆直连清单 |
| `custom-cn-proxy.yaml` | `cn-proxy.list` | CN profile：强制代理清单（防 `GEOIP,CN` 误判） |
| `custom-sg-cn.yaml` | `sg-cn.yaml` | SG profile（OpenClash）：大陆流媒体 / 教育站，对应 `CN-Proxies` 组 |
| `custom-sg-hk.yaml` | `sg-hk.yaml` | SG profile（OpenClash）：香港流媒体，对应 `HK-Proxies` 组 |
| `custom-sg-cn.yaml` + `custom-sg-hk.yaml` | `sg.list` | SG profile（Shadowrocket）：上面两份合并，策略选 `PROXY`；`DOMAIN-REGEX` 是 mihomo 专有，已去掉 |

上游 AI 规则集：blackmatrix7 的 OpenAI/Claude/Gemini/Copilot、jinxinkai 的 xAI/Muse、MetaCubeX 的 openai 与 category-ai-!cn。

**只需要手动编辑 `custom*.yaml`**，生成物不要手改。

- 本地更新：`./sync.py`（需要 python3 和 curl）
- 自动更新：`.github/workflows/sync.yml` 每天 UTC 20:17 跑一次，`custom*.yaml` / `sync.py` 有 push 时也会跑，有变化就自动提交 `*.list`、`llm.yaml` 和 `sg-*.yaml`

## Clash / OpenClash

```yaml
rule-providers:
  llm:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/stephenzwj/llm-rules/main/llm.yaml"
    path: ./ruleset/llm.yaml
    interval: 3600
rules:
  - RULE-SET,llm,Proxies
```

## Shadowrocket

配置 → 规则 → 添加规则 → 类型 `RULESET`，URL 填下面对应的清单，策略按表里的选。
URL 前缀都是 `https://raw.githubusercontent.com/stephenzwj/llm-rules/main/`。

### HKV2（默认直连）

```
# 个人内网规则（Tailscale、内网 IP 等）、广告拦截放在最前
RULE-SET,<前缀>hk.list,PROXY
FINAL,DIRECT
```

### CN（默认代理）

规则顺序有讲究：个人例外 → `hk.list`/`llm.list` → `cn.list` → `cn-proxy.list` → LAN → `GEOIP,CN` → `FINAL`。

```
# 个人内网规则；必须排在 cn.list 前面的"代理例外"（apple.com 下的 apple-relay.apple.com 等）
RULE-SET,<前缀>llm.list,PROXY
RULE-SET,<前缀>cn.list,DIRECT
RULE-SET,<前缀>cn-proxy.list,PROXY
IP-CIDR,192.168.0.0/16,DIRECT
IP-CIDR,10.0.0.0/8,DIRECT
IP-CIDR,172.16.0.0/12,DIRECT
IP-CIDR,127.0.0.0/8,DIRECT
GEOIP,CN,DIRECT
FINAL,PROXY
```

LAN 的 4 条没有放进清单：它们故意不带 `no-resolve`（域名解析到内网 IP 时也要直连），而 `sync.py` 会给所有 IP-CIDR 自动补 `no-resolve`。

### SG（默认直连，港/中流媒体走代理）

```
RULE-SET,<前缀>sg.list,PROXY
# sg.list 没覆盖的个人补充域名
GEOIP,HK,PROXY
FINAL,DIRECT
```

OpenClash 对应 `rule-providers` 里的 `sg-cn`（→ `CN-Proxies`）和 `sg-hk`（→ `HK-Proxies`），都是 `behavior: classical`、`format: yaml`，
URL 是 `<前缀>sg-cn.yaml` / `<前缀>sg-hk.yaml`。规则里 `sg-cn` 必须排在 `sg-hk` 前面（域名重叠时以前者为准，和旧配置一致）。
