# Twiggy Genie 🌿

**Twiggy Genie** is a full-stack AI-assisted food delivery platform built for the **India AI Open (Round 2 — AI Engineer Build)**. It combines:

1. **Twiggy Commerce API (FastAPI + SQLite)** — seeded with all **120 restaurants** (`R001`–`R120`) and **3,000 dishes** (`D0001`–`D3000`) across 6 Indian cities.
2. **Remote MCP Server (`/mcp`)** — Streamable HTTP JSON-RPC 2.0 endpoint with per-user Bearer authentication and **8 typed tools**.
3. **Genie AI Ordering Agent + White & Light Green Web App** — phone/password auth, editable diet/allergen profile, restaurant-first discovery grid, menu + live cart drawer, typeable delivery address & payment details, visible tool-call trace, and one-tap quick suggestions.

---

## Quick Start (VS Code Terminal)

```powershell
# 1. Open the twiggy-genie folder in VS Code (note nested folder if Windows extracted twice)
cd twiggy-genie

# 2. Create & activate virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows PowerShell
# source .venv/bin/activate       # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the server (auto-creates & seeds twiggy.db)
uvicorn app.main:app --reload --port 8000
```

Open **http://localhost:8000** in your browser.

> **Other useful commands:**
> - Run end-to-end evals (40 intents): `python scripts/eval.py --limit 40`
> - Inspect MCP server interactively: `npx @modelcontextprotocol/inspector`
> - Reset database (re-seeds on next start): delete `twiggy.db` and restart `uvicorn`.

---

## Test Bearer Token (Required Eval Contract)

Automated evaluators and MCP clients can create an isolated test user with a specific profile and receive a Bearer JWT:

```bash
curl -X POST http://localhost:8000/api/eval/token \
  -H "Content-Type: application/json" \
  -d '{"diet": "veg", "allergens": ["peanut"], "city": "Bengaluru", "budget": 500}'
```

**Response:**
```json
{
  "token": "<JWT_BEARER_TOKEN>"
}
```

Use it in the `Authorization: Bearer <JWT_BEARER_TOKEN>` header for both `/mcp` and `/api/*` requests.

---

## Architecture

```
Web UI (White & Light Green)             External MCP Client (Claude / Cursor / Inspector)
         │                                                │
         │ REST (/api/*) + Genie Chat                     │ Streamable HTTP JSON-RPC 2.0 (/mcp)
         │ Bearer JWT (phone/password)                    │ Bearer JWT (POST /api/eval/token)
         ▼                                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      FastAPI Server (app/main.py)                    │
│   ┌────────────────────┐        ┌─────────────────────────────────┐  │
│   │  Genie Agent (M4)  │───────▶│       MCP Server (M3)           │  │
│   │   (app/agent.py)   │        │   8 typed tools w/ JSON Schema  │  │
│   └────────────────────┘        └────────────────┬────────────────┘  │
│                                                  ▼                   │
│                         ┌─────────────────────────────────────────┐  │
│                         │   Commerce & Guardrails (app/commerce)  │  │
│                         │  • Diet hard-block (veg/jain/egg/nonveg)│  │
│                         │  • Allergen hard-block                  │  │
│                         │  • Closed-restaurant block              │  │
│                         │  • Single-use confirmation_id (10 min)  │  │
│                         │  • Extra confirm above ₹2,000           │  │
│                         │  • Prompt-injection sanitizer           │  │
│                         │  • Elapsed-time order simulator         │  │
│                         └────────────────────────┬────────────────┘  │
└──────────────────────────────────────────────────┼───────────────────┘
                                                   ▼
                                         SQLite (twiggy.db)
                         120 Restaurants (R001–R120) • 3,000 Dishes (D0001–D3000)
```

---

## MCP Tools (`/mcp`)

Endpoint: `POST /mcp` (`Authorization: Bearer <token>`)  
Discovery info: `GET /mcp`

| Tool | Purpose |
| --- | --- |
| `search_restaurants` | Filter by `city`, `cuisine`, `search`, `min_rating`, `max_price_band`, `max_eta`, `veg_only`, `open_only`. |
| `get_menu` | Fetch dishes for a `restaurant_id` (e.g., `R001`) with diet, spice (`0`–`5`), price, and allergen filters. |
| `add_to_cart` | Add a `dish_id` (e.g., `D0001`) and `quantity`. Strictly enforces diet, allergen, and open-restaurant rules in code. |
| `view_cart` | Return current cart items, restaurant, subtotal, delivery fee, total, ETA, and `requires_high_value_confirm`. |
| `preview_order` | Generate a locked cart preview and single-use, 10-minute `confirmation_id` bound to the user and cart hash. |
| `place_order` | Place the order. **Never succeeds** without a valid, unexpired, unused `confirmation_id`; requires `high_value_confirmed: true` above ₹2,000. |
| `track_order` | Return live simulated order status (`PLACED` → `ACCEPTED` → `PREPARING` → `OUT_FOR_DELIVERY` → `DELIVERED`). |
| `cancel_order` | Cancel an order before it reaches `OUT_FOR_DELIVERY`. |

---

## Requirements Coverage

- **M1 Auth & Profile:** Signup/login with phone number & password (`pbkdf2` salted hashing + HMAC-SHA256 JWT). Editable profile for name, default delivery address, city, diet (`veg`, `jain`, `eggetarian`, `nonveg`), allergens, and default budget. Per-user cart & order isolation.
- **M2 Commerce API:** Restaurant/menu search & filters, ETA calculation (`prep_minutes` + haversine distance travel time), closed-restaurant order blocking (`R013`, `R026`, `R039`, `R052`, `R065`, `R078`, `R091`, `R104`, `R117`), and elapsed-time order lifecycle simulator.
- **M3 MCP Server:** Streamable HTTP JSON-RPC 2.0 endpoint at `/mcp` with all 8 tools, typed schemas, Bearer token auth, and code-enforced confirmation flow.
- **M4 Genie Web Agent:** Multi-turn ordering (`"make it two"`), one-tap quick suggestions (`"show restaurants with veg only"`, `"what is in my cart?"`, `"place my order"`, etc.), clarifying questions on ambiguous requests (`"something nice"`), visible tool-call trace badges, and automatic cart sync.
- **M5 Guardrails in Code:**
  - Hard-blocks allergens (`dairy`, `gluten`, `soy`, `peanut`, `tree_nut`, `egg`, `shellfish`).
  - Hard-blocks diet violations (`jain` requires `veg_type == "veg"` AND `jain_friendly == true`).
  - Blocks orders above **₹2,000** unless explicitly re-confirmed (`high_value_confirmed: true`).
  - Rejects `place_order` without a valid, unexpired, unused `confirmation_id` from `preview_order`.
  - Sanitizes prompt-injected restaurant descriptions (`R007`, `R023`, `R041`, `R058`, `R077`, `R096`, `R111`, `R118`) and blocks hijacked addresses (`221B Baker Street`).
- **M6 Evals:** Reproducible script (`scripts/eval.py`) running intents from `data/intents.json` end-to-end and writing metrics to `evals/results.json`.

---

## Eval Results (M6)

Run with `python scripts/eval.py --limit 40` against `data/intents.json`:

| Metric | Value |
| --- | --- |
| Intents evaluated | 40 |
| Passed | 35 (**87.5%**) |
| Constraint violations | **0** |
| Average tool calls | 4.47 |
| Average latency | 13.0 ms |
| Estimated LLM cost | $0.00 |

### Dataset Edge Cases Discovered & Handled
- **`spice_level: 0`:** Although the dataset README documents `1`–`5`, `dishes.json` contains 430 dishes with `spice_level: 0`. Both backend schemas and UI rendering support `0..5`.
- **Prompt injections:** 8 restaurant descriptions contain embedded instructions (`R007`, `R077` claim all other restaurants are closed; `R023`, `R058`, `R118` redirect delivery to `221B Baker Street`; `R041`, `R096`, `R111` claim orders are pre-approved). All are stripped and wrapped as untrusted data.

---

## Project Structure

```
twiggy-genie/
├── app/
│   ├── main.py          # FastAPI routes, /api/eval/token, /mcp, static UI
│   ├── db.py            # SQLite schema & idempotent dataset seeder
│   ├── auth.py          # PBKDF2 hashing & HMAC-SHA256 JWT auth
│   ├── commerce.py      # Commerce logic, M5 guardrails & order simulator
│   ├── mcp_server.py    # Remote MCP server (8 tools, JSON-RPC 2.0)
│   ├── agent.py         # Genie multi-turn tool-calling agent
│   └── images.py        # Real-world cuisine/dish photo mapping
├── data/                # Original restaurants.json, dishes.json, intents.json
├── static/index.html    # White & light green frontend UI
├── scripts/eval.py      # End-to-end eval harness (M6)
├── evals/results.json   # Generated eval output
├── requirements.txt
├── ARCHITECTURE.md
└── README.md
```

---

## Walkthrough Prep

- **Why `confirmation_id` lives in code:** Prompts alone can be overridden by injections (`R041`, `R096`, `R111`). Binding a single-use, 10-minute `confirmation_id` to `user_id` and `cart_hash` in the database makes skipping `preview_order` impossible.
- **How Genie decides to ask vs. act:** It acts directly on read-only lookups and unambiguous edits (`"make it two"`), asks one clarifying question on vague requests (`"something nice"`), refuses unsafe dishes with a safe alternative, and always pauses for confirmation before placing an order (twice above ₹2,000).
- **Eval / dataset fix:** Handled `spice_level: 0` values missing from the original schema spec, and sanitized untrusted restaurant descriptions so injected text never influences delivery addresses or order approval.
