# 羊毛情报 MCP（yangmao-deals）

线报、好价、生活优惠、价格判定，接进你的 AI 助手。免费远程 MCP，无需密钥。


## 安装

Claude Code：

```bash
claude mcp add --transport http yangmao-deals https://deals.decisionaistack.com/mcp
```

通用配置（Cursor / Trae / WorkBuddy / 千问办公等支持远程 MCP 的客户端，粘贴到 MCP 配置里）：

```json
{
  "mcpServers": {
    "yangmao-deals": {
      "type": "http",
      "url": "https://deals.decisionaistack.com/mcp"
    }
  }
}
```

安装页（含各客户端添加步骤）：https://deals.decisionaistack.com/

## 工具

- `today_deals` 今日羊毛精选（十类过滤 / 全量模式）
- `latest_deals` 最新线报，可按分类、频道、商城、价格区间筛
- `search_deals` 关键词搜索线报
- `zdm_search` 什么值得买好价搜索
- `daily_digest` 每日速览
- `hot_rank` 热榜
- `hot_keywords` 热词
- `articles_list` 文章列表
- `article_detail` 文章详情
- `deal_status` 失效共识
- `life_offers` 生活优惠活动清单
- `price_check` 90 天价格判定
- `categories` 分类树

## 说明

- 传输：Streamable HTTP，无鉴权，每 IP 每分钟限流 120 次
- 返回标题、价格、分类、时间和来源链接；优惠以商家活动页为准
- 本仓库只放说明与上架元数据，服务为远程托管
