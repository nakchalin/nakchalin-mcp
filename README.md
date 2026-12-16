# 낙찰인 (Nakchalin) 공식 원격 MCP 서버

> 대한민국 법원 부동산 경매(아파트·빌라·오피스텔) 진행 물건, AI시세·시세차, 대법원 원문 기반 권리·임차인 판정 요약, 동네 낙찰 통계, 낙찰 뒤 국토교통부 실거래 후일담을 제공하는 **무료 · 읽기 전용 · 광고 0개** 공식 원격 MCP(Model Context Protocol) 서버입니다.

> **참고**: 이 공개 저장소는 낙찰인 공식 원격 MCP 서버의 클라이언트 연결 설정(`mcp-client-config.json`), 에이전트 스킬 가이드(`SKILL.md`), 레지스트리 매니페스트(`server.json`) 및 문서를 제공합니다. 서버 실행 엔진은 `https://mcp.nakchalin.com`에서 호스팅되며 내부 소스는 비공개로 운영됩니다.

---

## 빠른 연결 (설치 · API 키 · 로그인 불필요)

- **무료 공개 원격 MCP 주소 (Streamable HTTP, 인증 없음)**:
  ```text
  https://mcp.nakchalin.com/mcp/public
  ```
- **서버 식별**: `nakchalin-mcp` · 버전 `1.1.0` · 프로토콜 `2025-06-18` (`2025-03-26`, `2024-11-05` 하위 호환)

### 주요 엔드포인트 · 표준 문서

| 구분 | URL | 비고 |
|---|---|---|
| 공개 원격 MCP (무료 · 무인증) | `https://mcp.nakchalin.com/mcp/public` | 읽기 전용 · Streamable HTTP (`POST`) · 광고 0개 |
| 인증 원격 MCP (2단계 확장용) | `https://mcp.nakchalin.com/mcp` | OAuth 2.1 / Bearer API 키 메타데이터 지원 |
| Discovery JSON | `https://mcp.nakchalin.com/.well-known/mcp.json` | 자동 발견 매니페스트 |
| OAuth Protected Resource | `https://mcp.nakchalin.com/.well-known/oauth-protected-resource` | RFC 9728 메타데이터 |
| MCP 서버 `llms.txt` | `https://mcp.nakchalin.com/llms.txt` | AI 에이전트용 요약 문서 |
| 웹 연결 안내 페이지 | `https://nakchalin.com/mcp` | 한국어 가이드 · 예시 질문 |
| 개인정보처리방침 | `https://nakchalin.com/privacy` | 개인정보 보호 및 실명 비공개 기준 |
| 이용약관 | `https://nakchalin.com/terms` | 서비스 범위 및 비자문·면책 기준 |
| 데이터 · API · MCP 문의 | `https://nakchalin.com/mypage#inquiry` | 이메일: `report@nakchalin.com` |

---

## 클라이언트별 설정 방법

### 1. Claude (웹 · 데스크톱 · 모바일)

1. Claude **Settings → Connectors → Add custom connector** 선택
2. 이름(Name): `낙찰인` (또는 `Nakchalin`)
3. 원격 MCP URL(Remote MCP server URL): `https://mcp.nakchalin.com/mcp/public`
4. 인증(Authentication): **None (인증 없음)** 으로 저장 후 대화창에서 바로 질문

### 2. Claude Code

CLI 명령 한 줄로 등록:

```bash
claude mcp add --transport http nakchalin https://mcp.nakchalin.com/mcp/public
```

또는 프로젝트 `.mcp.json` / `~/.claude.json`에 추가:

```json
{
  "mcpServers": {
    "nakchalin": {
      "type": "http",
      "url": "https://mcp.nakchalin.com/mcp/public"
    }
  }
}
```

### 3. Cursor · Windsurf

`.cursor/mcp.json` 또는 `~/.cursor/mcp.json`에 추가:

```json
{
  "mcpServers": {
    "nakchalin": {
      "url": "https://mcp.nakchalin.com/mcp/public"
    }
  }
}
```

### 4. OpenCode

`opencode.json`에 추가:

```json
{
  "mcp": {
    "nakchalin": {
      "type": "remote",
      "url": "https://mcp.nakchalin.com/mcp/public"
    }
  }
}
```

### 5. 일반 Streamable HTTP MCP 클라이언트

이 저장소의 [`mcp-client-config.json`](./mcp-client-config.json)을 그대로 사용할 수 있습니다:

```json
{
  "mcpServers": {
    "nakchalin": {
      "type": "streamable-http",
      "url": "https://mcp.nakchalin.com/mcp/public"
    }
  }
}
```

연결 확인 (`curl` JSON-RPC 2.0 `initialize`):

```bash
curl -sS -X POST https://mcp.nakchalin.com/mcp/public \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": { "name": "curl-check", "version": "1.0" }
    }
  }'
```

---

## 제공 도구 4종 (모두 읽기 전용 · `readOnlyHint: true`)

| 도구 | 설명 | 주요 입력 인자 |
|---|---|---|
| `search_auctions` | 지역·예산·전용면적·준공연도·유찰·권리 조건·사건번호로 전국 진행 법원경매(아파트·빌라·오피스텔) 검색. 기본으로 대항력·인수보증금 부담 물건을 분리하며 최저가+확정인수금(`effective_min_krw`), AI시세·시세차, 매각기일 여유 구간, 원문 링크를 함께 반환합니다. | `query`, `sido`, `sigungu`, `dong`, `place_code`, `kinds`, `budget_min_krw`, `budget_max_krw`, `area_min_m2`, `area_max_m2`, `built_year_min`, `built_year_max`, `failed_min`, `failed_exact`, `no_burden_only`, `include_burden`, `below_ai_only`, `price_gap_min_krw`, `exclude_below_ground`, `exclude_share`, `date_from`, `date_to`, `sort`(`default`\|`soon`\|`min_bid_asc`\|`area_desc`), `page`(1~10), `limit`(1~20) |
| `get_case_detail` | 특정 경매 물건의 감정가·최저가·확정인수금·AI시세·최근 국토부 실거래·네이버 호가 구간·권리분석·임차인 판정 요약·매각기일 이력과 **낙찰인 3대 실전 축**(수익성·낙찰가능성·매각가능성) 및 웹 입찰함 담기 링크를 조회합니다. | `lot_key`, `court_code`, `case_no`, `lot_no`, `court_hint` |
| `get_dong_market_stats` | 법정동·시군구·시도·전국 단위 경매 진행 수, 최근 1년 낙찰가율 중앙값·단독 낙찰 비율·빈발 유찰 회차·후일담 중앙 개월 수, 최근 2년 매매·전세·월세(연환산 포함) 중앙값과 표본 부족 여부(`thin_sample`)를 제공합니다. | `place_code`, `place_name`, `kind_bundle`(`아파트`\|`빌라`\|`오피스텔`) |
| `get_aftermath_resales` | 경매 낙찰 뒤 실제 국토교통부 실거래 매매로 다시 팔린 후일담 사례와 세전 차익·보유기간 분포·표본 수를 조회합니다. | `place_name`, `sido_code`, `sigungu_code`, `dong_code`, `kind_bundle`, `sign`(`all`\|`plus`\|`minus`), `sort`(`recent`\|`gap`\|`fast`\|`award`), `page`(1~10), `limit`(1~20) |

### 도구별 예시 질문 · 호출 인자

#### 1) `search_auctions` — 조건 검색
> 질문 예시: **"서울 강남구 10억 이하 인수보증금 없는 아파트 경매 찾아줘"**

```json
{
  "sido": "서울",
  "sigungu": "강남구",
  "kinds": ["아파트"],
  "budget_max_krw": 1000000000,
  "no_burden_only": true,
  "sort": "soon",
  "limit": 10
}
```

#### 2) `get_case_detail` — 사건 상세 · 권리·임차인 분석
> 질문 예시: **"2025타경102931 물건 권리분석, 임차인, 최근 실거래랑 호가 정리해줘"**

```json
{
  "case_no": "2025타경102931",
  "lot_no": "1"
}
```

#### 3) `get_dong_market_stats` — 동네 경매·실거래 통계
> 질문 예시: **"수원 영통구 아파트 최근 1년 낙찰가율 중앙값이랑 단독 낙찰 비율 알려줘"**

```json
{
  "place_name": "경기 수원시 영통구",
  "kind_bundle": "아파트"
}
```

#### 4) `get_aftermath_resales` — 낙찰 뒤 실거래 후일담
> 질문 예시: **"서울에서 낙찰 뒤 단기 매도로 차익 내고 팔린 아파트 후일담 사례 보여줘"**

```json
{
  "place_name": "서울",
  "kind_bundle": "아파트",
  "sign": "plus",
  "sort": "fast",
  "limit": 10
}
```

---

## 내장 리소스 및 프롬프트

- **리소스 (Resource)**: `nakchalin://skills/auction-guide` (`text/markdown`) — 낙찰인 3대 실전 축(수익성·낙찰가능성·매각가능성), 권리 지뢰 5종 해독, 현장 확인 질문 5선을 담은 마스터 가이드 (저장소의 [`SKILL.md`](./SKILL.md) 참고)
- **내장 프롬프트 5종 (Prompts)**:
  - `find_home_5min`: 실거주 후보 상위 3건 5분 비교표 + 부동산·관리실 확인 질문 5선
  - `compare_rent_gap`: 진행 물건 최저가(+확정 인수금) vs 동네 2년 전세·월세 중앙값 대조표
  - `check_aftermath_margin`: 지역 후일담 실거래 사례표 + 제비용 본인 차감 체크리스트
  - `find_low_competition`: 단독 낙찰 비율·빈발 유찰 회차·특수권리 원문 숙제 대조
  - `analyze_case`: 특정 사건 3대 실전 축 및 권리 지뢰 심층 점검

---

## 응답 정책 · 이용 한도 · 안전 원칙

- **사실 원문 중심 · 광고 0개**: 일일 스냅샷(`data_as_of_date`) 기준 사실 수치만 반환하며 `/mcp/public` 응답에 비요청 광고를 섞지 않습니다.
- **개인 실명 및 입찰가 추정치 제외**: 채무자·소유자·임차인의 개인 실명과 추천 입찰가/예상 낙찰가는 공개 MCP 응답에서 제외됩니다.
- **읽기 전용 · 대량 수집 차단**:
  - 페이지당 최대 `20`건 · 최대 `10`쪽(200건), 지역 미지정 전국 검색 최대 `2`쪽(40건), 지역 미지정 `below_ai_only` 최대 `4`건 제한.
  - 전 시장 할인순·감정가비순 정렬 및 전체 덤프(`export_all`)는 차단됩니다.
- **기본 요청 한도 (서버 기본 설정 기준)**:
  - 일반 IP 분당 30회(burst 10), 클라이언트 세션/헤더 분당 40회(burst 15), `get_case_detail` IP 일일 100회 · 세션당 50회.
- **원문 링크 귀속**: 반환되는 모든 웹 링크는 `https://nakchalin.com`의 해당 물건·통계 페이지로 연결됩니다(`?src=mcp_<client>`).

---

## 공공자료 안내 및 비중개 · 비자문 면책

- 낙찰인은 대법원 법원경매정보, 국토교통부 실거래가 공개시스템, 행정안전부 법정동 코드 등 공개된 공공 자료를 정리해 제공하는 **정보 서비스**입니다.
- 낙찰인은 **공인중개사(부동산 중개업)가 아니며**, 법률·세무·투자 자문, 매수 추천, 입찰가 제안 또는 수익 보장을 제공하지 않습니다.
- 경매 **최저가는 낙찰가가 아니며**, 취득세·양도세·명도비·수리비·체납관리비 등 제비용은 별도입니다.
- 매각기일 변경·취하·연기, 권리관계 및 점유 현황은 입찰 전 반드시 **대법원 법원경매정보 원문, 등기부등본, 매각물건명세서 및 현장 확인**을 거쳐 본인 책임하에 판단해야 합니다.

---

## English Overview (For Global MCP Directories & Developers)

**Nakchalin MCP** (`nakchalin-mcp` v1.1.0) is an official, free, read-only remote Model Context Protocol (MCP) server for **South Korean court real-estate auctions** (apartments, villas, and officetels).

### Endpoint & Discovery
- **Remote MCP Endpoint (Streamable HTTP, No Auth, Zero Ads)**: `https://mcp.nakchalin.com/mcp/public`
- **Discovery Manifest**: `https://mcp.nakchalin.com/.well-known/mcp.json`
- **LLMs Summary**: `https://mcp.nakchalin.com/llms.txt`
- **Human Guide**: `https://nakchalin.com/mcp`
- **Privacy / Terms**: `https://nakchalin.com/privacy` · `https://nakchalin.com/terms`
- **Support**: `https://nakchalin.com/mypage#inquiry` (`report@nakchalin.com`)

### Read-Only Tools (4)
1. **`search_auctions`** — Search active Korean court auctions by region (`sido`/`sigungu`/`dong`/`place_code`), property type (`아파트`/`빌라`/`오피스텔`), KRW budget (`min_bid + confirmed tenant burden`), area, build year, failed rounds, rights filters, or case number. Returns AI price estimates, price gaps, schedule bands, and source links.
2. **`get_case_detail`** — Retrieve full factual breakdown for a specific case (`lot_key` or `case_no`): appraisal, min bid, confirmed/uncertain tenant burden, AI price, recent MOLIT official sales, Naver asking range, rights & tenant opposing-power summary, round history, and Nakchalin's 3 practical axes (profitability, bidding context, exit liquidity). Personal names of debtors/owners/tenants and bid recommendations are excluded.
3. **`get_dong_market_stats`** — Query 1-year court award-ratio medians, solo-bid rates, typical failed rounds, post-auction resale lags, and 2-year MOLIT sale/jeonse/monthly-rent medians at dong, sigungu, sido, or national level with explicit `thin_sample` indicators.
4. **`get_aftermath_resales`** — Inspect real post-auction resale transactions matched against MOLIT filings, showing award price, resale price, pre-tax gap, and holding duration.

### Quick Connect (Generic Streamable HTTP / Claude Code)
```json
{
  "mcpServers": {
    "nakchalin": {
      "type": "streamable-http",
      "url": "https://mcp.nakchalin.com/mcp/public"
    }
  }
}
```

### Public-Data & Non-Brokerage Disclaimer
Nakchalin aggregates publicly available South Korean court auction notices and Ministry of Land, Infrastructure and Transport (MOLIT) real-transaction records on a read-only, daily-snapshot basis. Nakchalin is **not** a licensed real-estate brokerage and does **not** provide investment, legal, or tax advice, bid recommendations, or return guarantees. Minimum bid prices are not winning prices; always verify current court schedules, registries, and physical property conditions directly before bidding.
