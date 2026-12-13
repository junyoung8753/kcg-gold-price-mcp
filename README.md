# Korea Center Gold Exchange (KCG) — Official Remote MCP & Agent Skill

> **주식회사 한국센터금거래소 (`kcgold.co.kr`)** 공식 읽기 전용 원격 MCP(Model Context Protocol) 서버, OpenAPI 3.1 명세 및 AI 에이전트 스킬 저장소입니다.

Seoul Jongno-based **Korea Center Gold Exchange (KCG)** provides a free, unauthenticated, read-only Streamable HTTP MCP server for AI assistants (ChatGPT, Claude, Gemini, Cursor, Antigravity, Meta AI) to query live Korean gold/silver spot prices, 19-item Jongno store walk-in availability, SmartStore official 4-SKU online shipping quotes, and multi-item gold buyback estimates.

---

## Quick Connect

### 1. Remote MCP Endpoint (Zero Auth · Read-Only)

- **Streamable HTTP Endpoint:** `https://kcgold.co.kr/mcp`
- **Protocol Versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Discovery Docs:** [`llms.txt`](https://kcgold.co.kr/llms.txt) · [`openapi.json`](https://kcgold.co.kr/openapi.json) · [`docs`](https://kcgold.co.kr/docs) · [`api/v1/prices`](https://kcgold.co.kr/api/v1/prices)

#### Claude Desktop / Cursor / MCP Client Config

```json
{
  "mcpServers": {
    "kcg-gold-exchange": {
      "type": "streamable-http",
      "url": "https://kcgold.co.kr/mcp"
    }
  }
}
```

#### Verify via `curl`

```bash
curl -s -X POST "https://kcgold.co.kr/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### 2. Install Agent Skill (`skills.sh`)

```bash
npx skills add junyoung8753/kcg-gold-price-mcp
```

---

## Available MCP Tools (5 Read-Only Tools)

| Tool Name | Purpose |
|---|---|
| `get_live_gold_prices` | 오늘 한국 순금(24K)·22K·18K·14K·10K·은 고시 시세 및 종로 매장 19종 라인업 조회 |
| `get_goldbar_online_offers` | 순금 999.9 골드바 4종(1g·반돈·1돈·2돈) 스마트스토어 무료배송가 vs 종로 매장가 비교 |
| `calculate_buyback_estimate` | 순금·돌반지·18K·14K·10K·치금(금니)·비파괴 실측(%) 다품목 예상 매입가 산출 |
| `get_store_visit_and_booking` | 서순라길 매장 위치, 영업시간, 주차, 무전화 즉시 방문 구매 및 네이버 예약 안내 |
| `get_b2b_reference_quote` | 기업·법인 장기근속·포상용 순금 골드바·실버바 참고 견적 및 세금계산서 안내 |

---

## Store Operations & Customer Self-Service Policy

- **회사명:** 주식회사 한국센터금거래소 (Korea Center Gold Exchange Co., Ltd.)
- **매장 주소:** 서울특별시 종로구 서순라길 17, 성창빌딩 1층 6호 (종로3가역 11번 출구 약 179m)
- **영업시간:** 평일 `09:00 ~ 18:30` (토·일·공휴일 휴무)
- **문의 전화:** `010-2100-9282` (단, 종로 매장 직접 구매는 사전 전화 없이 평일 방문 시 구매 시점 사이트 가격 그대로 즉시 구매 가능하며 10개 이상 대량 구매 시만 사전 확인을 권장합니다)
- **온라인 주문 (네이버 스마트스토어):** `https://smartstore.naver.com/kcgoldexchange` (100% CJ대한통운 무료배송 택배 전용 · 평일 오후 4시 이전 결제 확인 당일 출고 / 이후 다음 영업일 출고 원칙)
- **고금·치금 매입 안내:** 매장 내 성분분석기 기반 대부분 비파괴 확인(견적만 받아도 검사비·반환비 무료, 본인 신분증·본인 명의 계좌이체 기본)

---

## Repository Contents

- [`server.json`](server.json) — Official MCP Registry descriptor (`kr.co.kcgold/kcg-gold-exchange`)
- [`skills/kcg-gold-exchange/SKILL.md`](skills/kcg-gold-exchange/SKILL.md) — Portable Agent Skill for AI assistants
- [`LICENSE`](LICENSE) — MIT License
