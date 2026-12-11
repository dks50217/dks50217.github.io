---
layout: post
title: 把自架 MCP Server 開給別人用：從 API Key、Cloudflare Tunnel 到 OAuth 登入
date: 2026-12-12 00:00:00 +0800
description: 放在家裡 NAS 的 FFXIV MCP Server，一路接上 Claude、Claude Duet 和 Meta Muse，順便整理過程中踩到的坑
img: mcp-ffxiv.png
fig-caption: FFXIV 畫面
tags: [MCP,.NET,Cloudflare,OAuth,Security]
---

## 起點

NetStoneMCP 原本放在 NAS 的 Docker 上，只開在內網給 Discord 機器人用，這次決定改成公開服務，順便把過程記錄下來，之後寫其他各式各樣的 MCP Server 也能照這套做法

想讓 Claude、Claude Duet、Meta Muse 直接接上，手機上就能問「巴哈姆特現在有大型房可以抽嗎」，我第一個念頭是用 Cloudflare Tunnel 指到 `http://192.168.x.x:8080`

那是沒驗證的內部 port，接上去等於公開給全世界

[去年那篇](/MCPSample/)還是 stdio 版，這次的問題是：**一個跑在家裡的服務，要怎麼安全地開給別人用**

## 最後的架構

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: false });
  await mermaid.run({ querySelector: 'pre.mermaid' });
</script>

<pre class="mermaid">
flowchart LR
  C[Claude / Duet / Muse] -->|OAuth 登入| A[Cloudflare Access<br/>mcp.example.com]
  K[只支援 key 的用戶端] -->|Bearer key| H[mcp-key.example.com]
  A --> T[Cloudflare Tunnel<br/>+ 限流規則]
  H --> T
  T --> E[NAS 容器 :8081<br/>驗 JWT 或 key、每人限流]
  B[Discord 機器人] --> I[NAS 容器 :8080<br/>內部、不驗證]
</pre>

## 內外分兩個 port

同一個程式聽兩個 port，靠 `LocalPort` 分（文中程式碼都簡化過，完整版在 repo）：

```csharp
if (context.Connection.LocalPort != _externalPort)
{
    await _next(context);   // internal port: unchanged
    return;
}

if (!_keys.IsConfigured && !_access.IsConfigured)
{
    context.Response.StatusCode = 503;   // fail closed
    return;
}
```

內部 port 維持原本行為，Discord 機器人完全不用改

外部 port 一定要驗證，**沒設定任何 key 時直接 503**，設定漏掉不會變成全開

Tunnel 不用在路由器開 port，家裡 IP 也不會曝光，但**一定要指到有驗證的那個 port**

## OAuth：交給 Cloudflare Access

發 API key 也能用，但每來一個人就要產生 key、私訊、改檔案

MCP 規範定義的授權方式是 OAuth，Claude 和 Muse 也都支援，Duet 用 key 時還顯示過「需要重新登入」

自己架授權伺服器太重，已經在用 Cloudflare，就用 Access 的 **Managed OAuth**：

1. 建一個 Self-hosted Access 應用，綁新網域
2. 登入方式用 One-time PIN（email 收驗證碼）
3. Allow 規則放 email 白名單，審核就是把 email 加進去
4. Advanced settings 打開 Managed OAuth，加允許的 redirect URI

| 用戶端 | Redirect URI |
| --- | --- |
| Claude | `https://claude.ai/api/mcp/auth_callback`、`https://claude.com/api/mcp/auth_callback` |
| Meta Muse | `https://agent.meta.ai/api/hatch/oauth/callback` |

Muse 的 redirect URI 是直接問 Muse 問出來的，它設定連接器時會自己講

**伺服器還是要自己驗 JWT**，不能因為前面有 Access 就放行

Access 會在請求加上 `Cf-Access-Jwt-Assertion`，伺服器驗簽章、issuer、audience 和有效期限：

```csharp
var result = await _handler.ValidateTokenAsync(token, new TokenValidationParameters
{
    ValidIssuer = "https://<team>.cloudflareaccess.com",
    ValidAudience = "<Application AUD tag>",
    IssuerSigningKeys = keys,   // from https://<team>.cloudflareaccess.com/cdn-cgi/access/certs
    ValidateLifetime = true,
});
```

公鑰不要寫死，Cloudflare 大約每 6 週換一次，抓不到對應的 kid 就重抓

OAuth 和 key 用**不同網域**：OAuth 那個網域整個在 Access 後面，只支援 key 的用戶端走另一個，兩邊互不影響

## API Key：給不支援 OAuth 的用戶端

用戶端帶 `Authorization: Bearer <key>` 或 `X-API-Key`，比對用 `CryptographicOperations.FixedTimeEquals`

一開始只有一組 key，問題是給了別人就收不回來，換 key 大家都要重設

後來改成 JSON 檔，每個人一組：

```json
[
  { "name": "alice", "key": "...", "enabled": true },
  { "name": "bob", "key": "...", "enabled": false }
]
```

- 每次請求檢查檔案修改時間，有變就重讀，改完不用重啟
- JSON 寫壞時沿用上一版，不會把所有人鎖在外面
- log 只記名稱，不記 key

Docker 掛載要掛**資料夾**不要掛單一檔案，很多編輯器存檔是整個換掉檔案，單檔掛載的容器會一直看到舊的

## 兩層限流

**Cloudflare 免費方案的 Rate Limiting 規則**

只能建一條、時間窗只能選 10 秒，我設每 10 秒 30 次

踩到的坑：Field 選成 `URI Path` 再填網域，規則永遠比對不到，測了 70 次都沒被擋

免費方案的下拉選單沒有 Hostname，最後用 Edit expression 改成比對路徑：

```
(http.request.uri.path in {"/" "/sse" "/message"})
```

設好要實測，我同時送 60 個請求，35 個通過、25 個回 429，才確定規則有生效

**伺服器端每人限流**

Claude 的連接器請求應該是從 Anthropic 的伺服器發出，用 IP 很難分出誰是誰，所以伺服器再依 key 或登入的 email 限流：

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
    context.Items["McpApiKeyName"] is string name
        ? RateLimitPartition.GetFixedWindowLimiter(name, _ => new FixedWindowRateLimiterOptions
            { PermitLimit = 60, Window = TimeSpan.FromMinutes(1) })
        : RateLimitPartition.GetNoLimiter(string.Empty));
```

驗證 middleware 把名稱放進 `HttpContext.Items`，`UseRateLimiter()` 要放在它後面

## 用 API 設定 Cloudflare

後台要點的地方很多，改成用 API token 讓 AI agent 用 `curl` 設定

| 坑 | 說明 |
| --- | --- |
| 權限勾成 Read | 讀得到、寫入回 `auth.forbidden` |
| One-time PIN 早就存在 | 權限不夠時列表是空的，建立時才回 conflict |
| Tunnel 設定是整份覆寫 | 先 GET 全部路由，只插一條新的再 PUT，不然其他服務會斷 |
| DNS 權限沒生效 | 回 Authentication error，最後手動加 CNAME |
| Token 沒有到期日 | 設定完就刪掉 |

Token 存成檔案讓 agent 在指令裡讀，不要貼在對話裡

## 怎麼讓別人用

網址要不要公開在 README？

使用者本來就要私訊申請，審核過才能登入，公開網址沒有實際好處，反而會有人拿去亂試

最後 README 只寫「有架好的服務，私訊申請」，網址跟登入方式私訊給

Discord 公告也只寫一句：私訊附上 email，開通後在 Claude / Duet / Muse 用 email 登入

<p align="center">
  <img src="../assets/img/MCP/remote-duet.png" alt="Claude Duet" height="560"/>
  <img src="../assets/img/MCP/remote-muse.png" alt="Meta Muse" height="560"/>
</p>

## 這樣算安全嗎

工具都只查公開資料、不存使用者資料，最壞的情況是被拿去多查幾次

再加上沒登入一律擋、每個人可以單獨停用，給朋友和頻道成員用夠了，README 也直接寫明這是輕量的自架專案，不保證可用時間

[GitHub：NetStoneMCP](https://github.com/dks50217/NetStoneMCP)，細節在 `docs/remote-access.md`
