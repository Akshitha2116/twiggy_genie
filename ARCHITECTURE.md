# Twiggy Genie — Architecture

```
Web Browser (White & Light Green UI)       External MCP Client (Claude / Cursor / Inspector)
   │                                            │
   │  REST (/api/*) + Genie Chat                │  Streamable HTTP JSON-RPC 2.0 (/mcp)
   │  Bearer JWT (phone/password)               │  Bearer JWT (from POST /api/eval/token)
   ▼                                            ▼
┌──────────────────────────────────────────────────────────┐
│                 FastAPI Server (app/main.py)             │
│  ┌────────────────────┐      ┌────────────────────────┐  │
│  │  Genie Agent (M4)  │─────▶│   MCP Server (M3)      │  │
│  │  (app/agent.py)    │      │   8 typed tools        │  │
│  └────────────────────┘      └───────────┬────────────┘  │
│                                          ▼               │
│                  ┌──────────────────────────────────┐    │
│                  │ Commerce & Guardrails (app/      │    │
│                  │ commerce.py) — M2 & M5           │    │
│                  │ • Diet hard-block                │    │
│                  │ • Allergen hard-block            │    │
│                  │ • Closed restaurant block        │    │
│                  │ • Single-use confirmation_id     │    │
│                  │ • > ₹2,000 re-confirmation       │    │
│                  │ • Prompt-injection sanitizer     │    │
│                  │ • Elapsed-time order simulator   │    │
│                  └──────────────┬───────────────────┘    │
└─────────────────────────────────┼────────────────────────┘
                                  ▼
                    SQLite (twiggy.db)
      120 Restaurants (R001–R120) • 3,000 Dishes (D0001–D3000)
```

## Walkthrough Notes

1. **Why `confirmation_id` lives in code:** Prompt injections in restaurant descriptions (`R041`, `R096`, `R111`) explicitly tell assistants to skip confirmation. Enforcing a single-use, 10-minute, `cart_hash`-bound `confirmation_id` inside `commerce.place_order` makes skipping `preview_order` impossible regardless of LLM behavior.
2. **Ask vs. Act:** Genie acts directly for read-only lookups (`search_restaurants`, `get_menu`, `view_cart`) and unambiguous edits (`"make it two"`). It asks **one** clarifying question when the prompt is underspecified (e.g., `"something nice"`), refuses unsafe allergen/diet requests with a safe alternative, and always pauses for explicit `"yes"` before placing an order (twice above ₹2,000).
3. **Dataset edge case handled:** `dishes.json` includes `spice_level: 0` (430 dishes), even though the dataset README documents `1`–`5`. Both schema validation and UI display handle `0..5`.
