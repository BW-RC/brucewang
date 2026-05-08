# Trading Research Workflow

> Standard operating procedure for equity analysis. Run these steps in order.

## Step 1: Quick Screen (30秒)
- yfinance + DeepSeek analysis via `ta-quick <TICKER>`
- Covers: company overview, key metrics, technical picture, news

## Step 2: Insider Trading — OpenInsider (关键步骤)
- Check insider transactions: CEO/CFO buying or selling?
- Look for: patterns (consistent selling? insider buying before catalysts?)
- Red flag: mass insider selling at high prices
- Green flag: insider buying during dips

## Step 3: Institutional Ownership (可选)
- 13F filings via WhaleWisdom
- Who's buying/selling? Major hedge fund moves?

## Step 4: Deep Dive (可选)
- SEC EDGAR for 10-K/10-Q filings
- Full TradingAgents multi-agent pipeline for complex analysis

## Step 5: Decision
- Synthesize all signals
- Verdict with specific price targets and risk parameters

---

## OpenInsider 怎么看
- 查某个股票：用 web_search 查 `<TICKER> insider trading SEC Form 4`
- OpenInsider 网站反爬，raw HTML 抓不到数据，改用 web search
- 关注：最近 30/60/90 天内高管交易
- 10b5-1 计划内的交易忽略（是预设计划，不算主动信号）
- 计划外的 open market sale/buy 才是真信号
- **关注 CEO/CFO 的买卖**，董事次之

## 关键信号
| 信号 | 解读 |
|------|------|
| CEO 大额卖出 | ⚠️ 可能高估了 |
| 多名高管同时卖出 | 🔴 警惕 |
| 内部人逆势买入 | 🟢 强信心信号 |
| 无内部人交易 | 🟡 中性 |
