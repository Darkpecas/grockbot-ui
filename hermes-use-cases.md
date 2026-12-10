# Hermes Use Cases — Adapted from "31 Ways To Use Hermes Agent"

Adapted from Sharbel A.'s YouTube video "31 Life-Changing Ways To Use Hermes Agent In 2027".
Selects the 6 use cases that run on Alan's existing VPS infrastructure (Telegram/WhatsApp,
kanban, skills, plug-m, OmniRoute, memory). Rejects hardware-dependent use cases
(Echo Dot, TV, smartwatch, panic buttons) per Trinity review.

## The 6 Implemented Use Cases

| # | Use Case | What It Does | Hermes Implementation |
|---|----------|-------------|----------------------|
| 6 | Family Group Chat Agent | Family coordination in WhatsApp/Telegram | Existing gateway + kanban task routing |
| 13 | A Family Budget In WhatsApp | Track spending via chat messages | hermes-use-cases budget |
| 26 | Move A Card, Get A Brief | Kanban card move triggers summary brief | hermes-use-cases brief |
| 27 | It Remembers Everything | Searchable wiki of past decisions | Hermes memory + kanban history |
| 11 | Sold Out? It Keeps Checking | Product monitoring/restock alerts | hermes-use-cases watch |
| 20 | 82 Messages Into 3 Lines | Long thread → 3-line summary | hermes-use-cases summarize |

## Usage

### 1. Family Budget In WhatsApp

Track spending via chat. Send a message like "spent $25 on groceries" and it records
to kanban with date, amount, category.

```
hermes-use-cases budget add "spent $25 on groceries"
hermes-use-cases budget list --week
hermes-use-cases cases budget report
```

### 2. Move A Card, Get A Brief

When a kanban card moves to a column, generate a brief summary of what changed.

```
hermes-use-cases brief --card <card-id> --column done
hermes-use-cases brief --recent 5
```

### 3. Sold Out? It Keeps Checking

Monitor a product page for stock changes. Polls periodically and alerts via Telegram.

```
hermes-use-cases watch add "https://example.com/product" --name "Widget"
hermes-use-cases watch list
hermes-use-cases watch stop <watch-id>
```

### 4. 82 Messages Into 3 Lines

Summarize a long chat thread or document into 3 lines.

```
hermes-use-cases summarize --thread <thread-id>
hermes-use-cases summarize --file /path/to/chat.txt
hermes-use-cases summarize --text "paste long text here"
```

### 5. It Remembers Everything (Memory Wiki)

Searchable wiki of past decisions, outputs, and workflows. Uses Hermes memory.

```
hermes-use-cases memory store "decision: use SQLite not Postgres for <project>"
hermes-use-cases memory search "how did we handle database migration?"
hermes-use-cases memory list --topic infra
```

### 6. Family Group Chat Agent

Routes family messages through Hermes with context awareness. Uses existing
Telegram/WhatsApp gateways + kanban for task tracking.

```
hermes-use-cases family route --message "Dinner at 7pm?" --from "spouse"
hermes-use-cases family brief --daily
```

## Safety Rules

- Read-only by default for viewing/summarizing
- Budget tracking and product monitoring write to kanban (reversible)
- No production DB changes, no credentials, no deployment beyond skill files
- Free providers only via OmniRoute
- Alan alone approves spending, server changes, outward messages

## References

- Source video: https://youtu.be/a12Gpoowjfs (Sharbel A., Dec 6 2026)
- All 31 prompts: https://sharbel.com/s/v7768
- Trinity review: filed to LeQutis queue (Agenda ID e1771276-2905-5f37-a259-3270fd4d7850)
