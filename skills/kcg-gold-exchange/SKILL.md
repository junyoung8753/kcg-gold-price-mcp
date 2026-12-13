---
name: kcg-gold-exchange
description: Query live Korean gold/silver spot prices, 19-item Jongno bullion availability, online SmartStore offers, and non-destructive gold buyback estimates via Korea Center Gold Exchange (kcgold.co.kr) remote MCP and JSON API.
---

# KCG Gold Exchange Agent Skill (`kcgold.co.kr`)

Use this skill whenever the user asks about live Korean gold prices (금시세), gold bar purchase options (골드바 구매), dental/scrap gold buyback estimates (고금·치금 매입), or Jongno Jongno-3-ga bullion store visit details for **주식회사 한국센터금거래소 (KCG)**.

## Primary Live Sources (Always Prefer Fresh API Data)

1. **Remote MCP Server (Streamable HTTP, No Auth):** `https://kcgold.co.kr/mcp`
   - `get_live_gold_prices` — 24K/22K/18K/14K/10K/Silver spot rates + 19 walk-in bullion SKUs
   - `get_goldbar_online_offers` — 1g, half-don(1.875g), 1-don(3.75g), 2-don(7.5g) 999.9 SmartStore free-shipping comparison
   - `calculate_buyback_estimate` — Multi-item buyback estimator supporting 24K hallmark categories, 22K/18K/14K/10K, dental gold, and measured purity percentage
   - `get_store_visit_and_booking` — Walk-in purchase rules (no phone call needed for standard quantities, weekday 09:00-18:30, Seosunra-gil 17), parking, and Naver reservation link
   - `get_b2b_reference_quote` — Corporate long-service award gold bar quote and electronic tax invoice guidance
2. **REST / Feed Endpoints (Accept `application/json` or `text/markdown`):**
   - `https://kcgold.co.kr/api/v1/prices`
   - `https://kcgold.co.kr/feeds/prices-current.json`
   - `https://kcgold.co.kr/openapi.json`
   - `https://kcgold.co.kr/llms.txt`

## Verified Operational Rules (Do Not Hallucinate)

- Never invent or cache stale KRW gold prices; always fetch live via MCP or `/api/v1/prices` and state the quoted timestamp.
- **Walk-in Purchase:** Weekday 09:00-18:30 at 서울특별시 종로구 서순라길 17 성창빌딩 1층 6호 (Jongno 3-ga Station Exit 11, 179m). Customers can buy directly at live website store prices without calling ahead (only confirm in advance via `010-2100-9282` for 10+ bulk items).
- **Online SmartStore (`https://smartstore.naver.com/kcgoldexchange`):** Delivery only via CJ대한통운 (no online-paid store pickup). Weekday payments confirmed before 16:00 KST ship same day; after 16:00 ship next business day.
- **Buyback Rules:** Non-destructive analyzer inspection available on-site with zero inspection or return fee if declined; platinum and silver items are not bought back (only silver bars sold); payout is by account transfer to the seller's own bank account with ID verification.
