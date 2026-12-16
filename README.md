# Taobao & Tmall Official Procurement Ordering API Skill

> [简体中文说明 (README.zh-CN.md)](./README.zh-CN.md) | [Official Website](https://ecommerce-api.shanjing-inc.com/) | [Interactive API Docs](https://ecommerce-api.shanjing-inc.com/docs) | [OpenAPI 3.0.1](https://ecommerce-api.shanjing-inc.com/openapi.json) | [Pricing](https://ecommerce-api.shanjing-inc.com/pricing)

**Shanjing Ecommerce API** is a standard Bearer-token REST API gateway for **official, OAuth-authorized Taobao & Tmall automated procurement ordering** (`https://ecommerce-api.shanjing-inc.com`). Unlike read-only third-party Taobao scraper APIs (`GET`-only catalog feeds with no seller authorization and no ordering capability), it provides a production-verified **6-step closed-loop purchase-order pipeline** for overseas sourcing agencies, self-built procurement ERPs/CRMs, and AI coding agents (Claude Code, Cursor, Codex).

1688 procurement ordering API is on our roadmap as we expand multi-platform China sourcing support.

---

## Install as an AI Agent Skill (One Command)

```bash
npx skills add shanjing-inc/taobao-ordering-api-skill
```

Or point your AI coding agent directly at the live hosted skill file:

```text
https://ecommerce-api.shanjing-inc.com/SKILL.md
```

This repository contains **caller-side documentation, Agent Skill rules, a zero-dependency Python 3 client, and safe workflow examples only** (no gateway server source code, no secrets, and no credentials).

---

## Official Ordering Gateway vs. Read-Only Scraper APIs

| Dimension | Read-Only Scraper / Data APIs | Shanjing Ecommerce API |
| :--- | :--- | :--- |
| **Core Capability** | `GET`-only product and shop scraping | Official closed-loop procurement ordering (search -> SKU check -> `mp_id` match -> dry-run render -> idempotent order -> query/cancel) |
| **Authorization & Compliance** | Unofficial scraping without seller OAuth | Official Taobao Open Platform seller OAuth + gateway-managed request signing (`Authorization: Bearer <token>`) |
| **Pricing & Commission** | Per-request / credit packs (no ordering) | Free real-environment Test App (`$0`); flat monthly plans Pro `$29/mo` (1 account) / Scale `$45/mo` (up to 10 accounts), unlimited gateway calls, **0% gateway order commission** |
| **AI Agent Readiness** | Static docs without runtime guardrails | Hosted `SKILL.md`, `/llms.txt`, verified contract pitfalls, and approval-gated Python examples |

Read the full comparison: [Official Taobao Ordering API vs. Scrapers](https://ecommerce-api.shanjing-inc.com/guides/taobao-ordering-api-vs-scrapers).

---

## Standard 6-Step Closed-Loop Ordering Pipeline

```mermaid
flowchart LR
    A["1. Product Search<br/>GET /rest/taobao/traffic/item/search<br/>or imgsearch"] --> B["2. Item & SKU Check<br/>GET /rest/taobao/traffic/item/get"]
    B --> C["3. Match Order IDs<br/>GET /rest/taobao/product/get<br/>(mp_id & mp_skuId)"]
    C --> D["4. Dry-Run Quote<br/>POST /rest/taobao/purchase/order/render<br/>(zero side effects)"]
    D --> E["5. Approval + Idempotent Order<br/>POST /rest/taobao/purchase/order/create<br/>(outer_purchase_id)"]
    E --> F["6. Query / Cancel / Refresh<br/>orders/query · asyn/cancel<br/>POST /auth/token/refresh"]
```

| Step | Method & Endpoint | Side Effect | Purpose |
| :---: | :--- | :--- | :--- |
| 1 | `GET /rest/taobao/traffic/item/search` (or `upload/image` + `imgsearch`) | Read-only | Discover candidate Taobao / Tmall items |
| 2 | `GET /rest/taobao/traffic/item/get` | Read-only | Inspect SKU specs, live stock, and prices (CNY fen) |
| 3 | `GET /rest/taobao/product/get` | Read-only | Map raw `item_id` to orderable `mp_id` and `sku_list[].mp_skuId` |
| 4 | `POST /rest/taobao/purchase/order/render` | Read-only | Dry-run availability (`unavailable_sku_list`) and exact payable total (`total_real_pay_price.amount`) |
| 5 | `POST /rest/taobao/purchase/order/create` | **WRITE** | Create purchase order with alphanumeric idempotency key `outer_purchase_id` |
| 6 | `GET /rest/taobao/purchase/orders/query` / `POST .../asyn/cancel` / `POST /auth/token/refresh` | Query / Write | Reconcile order status, cancel asynchronously, rotate OAuth token pair |

---

## Pricing & Real-Environment Test Onboarding

> **Production-only gateway (no fake sandbox).** Always run zero-side-effect `order/render` before calling `order/create`.

| Tier | Price | Authorized Accounts | Calls & Gateway Commission | Scope & Settlement Boundary |
| :--- | :--- | :---: | :--- | :--- |
| **Free Test App** | `$0 / mo` (`¥0`) | 0 production accounts | Self-serve virtual test token (`test_...`, time-limited) | Real Taobao/Tmall environment, 2-product add-only official URL whitelist, 6 core routes; **test orders stop at `order/create` with no payment settlement** |
| **Pro** | `$29 / mo` (`¥199`) | 1 seller account | Unlimited gateway calls · **0% commission** | Full production ordering; manual settlement in caller's own authorized seller console |
| **Scale** | `$45 / mo` (`¥299`) | Up to 10 seller accounts | Unlimited gateway calls · **0% commission** | Multi-account production ordering; manual settlement in caller's own authorized seller console |

Full pricing details: [ecommerce-api.shanjing-inc.com/pricing](https://ecommerce-api.shanjing-inc.com/pricing).

---

## Quickstart (Zero-Dependency Python 3)

### 1. Read-Only CLI (`scripts/client.py`)

```bash
export ECOMMERCE_API_TOKEN="<your_bearer_token>"

# Keyword search
python3 scripts/client.py search --keyword "帽子" --page-size 5

# Match orderable mp_id / mp_skuId
python3 scripts/client.py product-get --item-id 955611004382

# Zero-side-effect order dry-run
python3 scripts/client.py render \
  --mp-id 4096614344995294 \
  --mp-sku-id 30347697123806 \
  --qty 1 \
  --address-file address.json

# Reconcile an order by idempotency key
python3 scripts/client.py query --outer-purchase-id PO202612160001
```

### 2. ERP Idempotent Order Workflow (`examples/erp_idempotent_order.py`)

Runs `product/get` -> `order/render` (with bounded backoff for transient `ISP / ServiceTimeout`) -> budget ceiling check -> `outer_purchase_id` deduplication lookup -> controlled `order/create` (requires `--execute`) -> automatic timeout reconciliation via `orders/query`:

```bash
# Dry-run by default (no order created)
python3 examples/erp_idempotent_order.py \
  --item-id 955611004382 \
  --quantity 1 \
  --outer-purchase-id PO202612160001 \
  --max-amount-fen 15000 \
  --address-file address.json
```

### 3. AI Agent Human-Approval Gate & Anti-Price-Drift (`examples/agent_approval_gate.py`)

Separates read-only quoting from write execution using a deterministic SHA-256 quote fingerprint and a second live `order/render` check right before `order/create` to block upward price drift:

```bash
# Phase 1: Agent fetches a read-only quote and prints an approval fingerprint
python3 examples/agent_approval_gate.py quote \
  --item-id 955611004382 --quantity 1 --address-file address.json

# Phase 2: Execute only after human approves the exact fingerprint and max price (fen)
python3 examples/agent_approval_gate.py execute \
  --item-id 955611004382 --quantity 1 --address-file address.json \
  --outer-purchase-id AG202612160001 \
  --approved-max-fen 7110 \
  --approve-token "<fingerprint_from_phase_1>" \
  --confirm-human-approval
```

---

## Production-Verified Contract Pitfalls Built Into This Skill

Every rule in [`SKILL.md`](./SKILL.md) and [`references/pitfalls-and-errors.md`](./references/pitfalls-and-errors.md) is verified against production and synced with `/openapi.json`:

1. **JSON-string addresses**: `warehouse_address`, `receiver_address`, `receiver`, and `warehouse_address_info` must be serialized with `JSON.stringify` (sending nested objects fails with `InvalidParameter: null#warehouse_address`).
2. **Exact `order/render` casing**: Use snake_case top-level keys (`need_supplychain_service`, **`render_item_List`** with capital `L`, `warehouse_address`, `receiver_address`) and **`mobile_phone`** inside the address string.
3. **Omit `need_supply_chain_service` on `order/create`**: That legacy field is unsupported by upstream.
4. **Standard `User-Agent` header**: Default script UAs (such as stock Python `urllib`) trigger Cloudflare Error 1010 (`403 browser_signature_banned`).
5. **Single active token pair per `seller_id`**: Centralize `/auth/token/refresh` in one coordinator to avoid race-induced `401 IllegalAccessToken`.

---

## Repository Structure

```text
.
├── SKILL.md                           # Main Agent Skill specification (synced with live /SKILL.md)
├── references/
│   ├── endpoints.md                   # All 10 endpoints, verified schemas, and curl templates
│   └── pitfalls-and-errors.md         # Verified contract rules and error troubleshooting matrix
├── scripts/
│   └── client.py                      # Zero-dependency Python 3 client + read-only CLI
├── examples/
│   ├── erp_idempotent_order.py        # ERP dry-run -> approval -> outer_purchase_id -> timeout reconcile
│   └── agent_approval_gate.py         # AI Agent read-only quote -> human approval gate -> price-drift recheck
├── README.md                          # English overview
├── README.zh-CN.md                    # Chinese overview
└── LICENSE                            # MIT
```

---

## Official Guides & Resources

- **Portal & Pricing**: [Home](https://ecommerce-api.shanjing-inc.com/) · [Pricing](https://ecommerce-api.shanjing-inc.com/pricing) · [Developer Console](https://ecommerce-api.shanjing-inc.com/console)
- **Docs & Machine-Readable Specs**: [API Docs](https://ecommerce-api.shanjing-inc.com/docs) · [OpenAPI 3.0.1](https://ecommerce-api.shanjing-inc.com/openapi.json) · [llms.txt](https://ecommerce-api.shanjing-inc.com/llms.txt) · [Pitfalls & Errors Guide](https://ecommerce-api.shanjing-inc.com/docs/guides/pitfalls-and-errors)
- **Engineering Guides**: [ERP Approval Gate & Idempotent Order Workflow](https://ecommerce-api.shanjing-inc.com/guides/erp-idempotent-order-workflow) · [Official Ordering API vs. Scrapers](https://ecommerce-api.shanjing-inc.com/guides/taobao-ordering-api-vs-scrapers)
- **Use Cases**: [Self-Built Procurement CRM](https://ecommerce-api.shanjing-inc.com/use-cases/self-built-procurement-crm) · [AI Agent Taobao Ordering](https://ecommerce-api.shanjing-inc.com/use-cases/ai-agent-taobao-ordering) · [Overseas Sourcing Agency](https://ecommerce-api.shanjing-inc.com/use-cases/overseas-sourcing-agency)
- **Onboarding & Support**: [Become a Developer](https://ecommerce-api.shanjing-inc.com/docs/guides/become-a-developer) · WeChat `dreamdesky` · Email `dream#shanjing-inc.com` (replace `#` with `@`)
