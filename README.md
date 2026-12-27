# Twiggy Genie — Food Delivery API, MCP Server & AI Ordering Agent

Built with **FastAPI**, **SQLite**, **Streamable HTTP MCP (`/mcp`)**, and a **White & Light Green Web UI** pre-seeded with all **120 restaurants** (`R001`–`R120`) and **3,000 dishes** (`D0001`–`D3000`).

## Run in VS Code Terminal (30 seconds)

```bash
# 1. Open the extracted twiggy-genie folder in VS Code, then open a Terminal (Ctrl + `)
python -m venv .venv

# 2. Activate virtual environment
# On Windows (PowerShell):
.venv\Scripts\Activate.ps1
# On macOS / Linux:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the server (auto-creates twiggy.db and seeds 120 restaurants & 3,000 dishes)
uvicorn app.main:app --reload --port 8000
```

Open **http://localhost:8000** in your browser.

## Get a Test Bearer Token (Eval Contract)

```bash
curl -X POST http://localhost:8000/api/eval/token \
  -H "Content-Type: application/json" \
  -d '{"diet": "veg", "allergens": ["peanut"], "city": "Bengaluru", "budget": 500}'
```

Response: `{"token": "<JWT>"}` — pass it as `Authorization: Bearer <JWT>` to `/mcp`.

## Connect an MCP Client (`/mcp`)

Endpoint: `http://localhost:8000/mcp` (Streamable HTTP JSON-RPC 2.0, Bearer Auth).

Tools exposed:
- `search_restaurants`
- `get_menu`
- `add_to_cart`
- `view_cart`
- `preview_order` (returns single-use, 10-min `confirmation_id`)
- `place_order` (requires valid `confirmation_id`; requires `high_value_confirmed: true` above ₹2,000)
- `track_order`
- `cancel_order`

Test with MCP Inspector:
```bash
npx @modelcontextprotocol/inspector
```

## Run Evals (M6)

```bash
python scripts/eval.py --limit 40
```

Results are saved to `evals/results.json`.

## Features Included
- **M1 Auth & Profile:** Signup/Login with phone number & password, editable profile (address, city, diet `veg|jain|eggetarian|nonveg`, allergens, default budget).
- **M2 Commerce API:** Restaurant filters (city, cuisine, rating, open-only, veg-only), ETA calculation, closed-restaurant blocking (`R013`, `R026`, `R039`, `R052`, `R065`, `R078`, `R091`, `R104`, `R117`), and elapsed-time order lifecycle (`PLACED → ACCEPTED → PREPARING → OUT_FOR_DELIVERY → DELIVERED`).
- **M3 Remote MCP Server:** All 8 required tools with JSON Schema inputs and per-user Bearer token isolation.
- **M4 Genie Web Agent:** Multi-turn chat drawer with visible tool-call trace badges, clarifying questions, live cart sync, and preview-before-order confirmation.
- **M5 Hard Guardrails in Code:** Allergen blocking, diet enforcement, >₹2,000 extra confirmation, confirmation-ID check, and prompt-injection sanitization for `R007`, `R023`, `R041`, `R058`, `R077`, `R096`, `R111`, `R118`.
- **UI:** White & light green theme, real-world cuisine/dish imagery with offline SVG fallback, front page showing **only restaurants**, inside restaurant page with **menu + live cart**, typeable **delivery address**, and **payment details** (`UPI`, `Card` demo, `COD`).
