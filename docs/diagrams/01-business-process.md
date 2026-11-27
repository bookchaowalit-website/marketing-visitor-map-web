# 01 — Business process (As-Is / To-Be)

marketing-visitor-map-web คือหน้าเว็บ Next.js แผนที่จำลอง 5 เมืองคงที่ ที่ผู้เยี่ยมชมกด "Mark my visit" (เทียบจาก time zone ของเบราว์เซอร์) หรือ "Simulate a visitor" เพื่อเพิ่มจุดบนแผนที่ โดยเก็บในเบราว์เซอร์ตัวเองเท่านั้น ไม่ใช่ analytics จริง และมี `/api/mcp` แบบ stateless เพียงตัวเดียวฝั่งเซิร์ฟเวอร์

Last reviewed: 2026-11-28 · commit `a0b91c4`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens /"] --> LOAD["useStoredState: read localStorage book-visitor-map-v2"]
  LOAD --> PARSE["parseHits: drop bad JSON, unknown city, duplicate id; re-derive x/y from fixed cities; keep newest 40"]
  PARSE --> UI["map dots, 4 stat tiles, city register"]
  UI --> MARK["Mark my visit"]
  MARK --> TZ["Intl time zone in browser, never sent"]
  TZ --> NEAR{"cityForTimeZone: near Bangkok, Tokyo, Berlin, San Francisco or Sydney?"}
  NEAR -->|no| NOTE["notice: time zone not near any city, nothing added"]
  NEAR -->|yes| ADD["addHit source=self, cap MAX_HITS 40"]
  UI --> SIM["Simulate a visitor: Math.random picks a city"]
  SIM --> ADD2["addHit source=simulated"]
  UI --> CLEAR["Clear marks: empty list"]
  ADD --> SAVE["setItem localStorage + storage event to other tabs"]
  ADD2 --> SAVE
  CLEAR --> SAVE
  SAVE -->|"storage blocked or full"| MEM["kept in memory for this page view"]
  MCP["POST /api/mcp (edge)"] --> RPC["handleRpc: initialize, ping, tools/list, tools/call get_app_info"]
  RPC -->|"bad JSON"| E1["400 Parse error"]
  RPC -->|"unknown tool or method"| E2["JSON-RPC error"]
```

Sources: `app/page.tsx`, `lib/visits.ts`, `lib/use-stored-state.ts`, `app/api/mcp/route.ts`, `lib/mcp.ts`, `lib/sentry.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด:

- ไม่มี geolocation ผ่าน IP หรือ GPS, ไม่มีผู้เยี่ยมชมจริง, ไม่มี backend ที่เก็บข้อมูล; ล้าง site data แล้วจุดหาย
- Sentry ส่งเฉพาะ error เมื่อมี `NEXT_PUBLIC_SENTRY_DSN` ตั้งบน Vercel จริงหรือไม่ [ต้องยืนยัน]
- การ deploy: `PRODUCT.md` (2026-10-23) บอกว่า Git link ของ Vercel ยังชี้ repo เก่า ทำให้ push ไป main ไม่ deploy; สถานะวันนี้ [ต้องยืนยัน]

## To-Be (docs/UPGRADE-PLAN.md และ PRODUCT.md)

```mermaid
flowchart LR
  V["Visitor opens /"] --> LOAD["useStoredState: read localStorage"]
  LOAD --> UI["map dots, stat tiles, city register"]
  UI --> MARK["Mark my visit (time zone to city)"]
  MARK --> PROJ["more cities, lat-lon projection (P1)"]
  PROJ --> SAVE["localStorage"]
  UI --> SIM["Simulate a visitor"]
  SIM --> SAVE
  UI -.-> COUNTER["optional shared counter, country-level only (P1, if the product wants real visits)"]
  SMOKE["Playwright smoke: mark, simulate, clear (P2)"] -.-> UI
  PUSH["push to main"] --> DEPLOY["Vercel Git deploy (owner action D9)"]
```

Sources: `docs/UPGRADE-PLAN.md` §Backlog, `PRODUCT.md` §Live URL and deploy state

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | 5 เมืองคงที่บนแผนที่นามธรรม → เพิ่มเมืองหรือใช้การฉาย lat-lon ให้การจับคู่ time zone ละเอียดขึ้น | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog P1 |
| G2 | ข้อมูลอยู่ในเบราว์เซอร์เดียว → ตัวนับร่วมแบบ privacy-safe ระดับประเทศ (ถ้าผลิตภัณฑ์ต้องการ visits จริง) | decide | owner | `docs/UPGRADE-PLAN.md` §Backlog P1 ("if the product wants") |
| G3 | ไม่มี Playwright smoke test (มี vitest + CI) → smoke mark / simulate / clear | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog P2 |
| G4 | push ไป main ไม่ deploy (Vercel Git link ชี้ repo เก่า ตาม PRODUCT.md 2026-10-23) → push = deploy | decide | owner | `PRODUCT.md` §Live URL and deploy state, owner action D9 [ต้องยืนยัน] |

## Open questions

- Vercel Git link ของโปรเจกต์นี้ถูกเชื่อมกับ repo ปัจจุบันแล้วหรือยัง (PRODUCT.md ลงวันที่ 2026-10-23)
- ผลิตภัณฑ์ต้องการตัวนับ visits จริงหรือคงเป็นของเล่นแบบ client-only (G2)
