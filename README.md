# claude-browser-routing

> A decision framework for choosing the **cheapest** browser-automation layer for
> each task when working with Claude Code — instead of defaulting to the most
> token-expensive option every time.

Most Claude Code setups have several ways to drive a browser (a lightweight
inspection MCP, a headless Playwright CLI, an authenticated in-browser
extension, full computer-use). They differ in token cost by **4x or more**. This
doc is a routing tree that picks the right one per task.

## Rule zero

Before any browser action, classify the task into exactly one of the four layers
below. When torn between two, **pick the cheaper one**
(order: Inspection MCP < Playwright CLI < In-browser extension < Computer-use).

## Decision tree

```
Does the task need a logged-in session on a SaaS platform?
├── YES → Is it repetitive (will run more than once)?
│   ├── YES → LAYER 2: Playwright CLI (with a saved auth state.json)
│   └── NO  → LAYER 3: In-browser extension (inherits your logged-in browser)
│
└── NO → Is it just quick inspection / reading?
    ├── YES → LAYER 1: Inspection MCP
    └── NO  → Is it multi-step or structured (scrape, E2E test)?
        ├── YES → LAYER 2: Playwright CLI
        └── NO  → LAYER 1: Inspection MCP
```

## Layer 1 — Inspection MCP

Fast DOM/screenshot/console access with no login.

- **Use for:** inspecting a page, clicking/filling simple public forms, quick debug of a URL, tasks under ~5 actions.
- **Cost:** lowest available (~5k tokens/session).

## Layer 2 — Playwright CLI (run via shell, outside the LLM context)

A small runner that executes Playwright specs from the command line.

- **Use for:** repetitive tasks, multi-step flows (>5 actions), structured scraping, new-environment setup, E2E tests.
- **Cost:** ~27k tokens/task — roughly **4x cheaper** than driving Playwright through an in-context MCP (~114k), because the browser runs outside the model's context window.

A reusable template layout that works well:

| Template | Category | Variables |
|---|---|---|
| `dev-test` | Validate a landing page / dev app | `TARGET_URL` |
| `scrape-list` | Extract a structured list | `TARGET_URL`, `SELECTOR`, `MAX_ITEMS` |
| `saas-config` | Inspect/screenshot an authenticated SaaS | `TARGET_URL`, `ACTION=inspect\|screenshot` |
| `form-edit` | Edit content in a rich-text web editor | `TARGET_URL`, `NEW_BODY`, `SUBJECT` |

For authenticated flows, create a saved `state.json` once (a login runner), then
every subsequent run reuses it.

## Layer 3 — In-browser extension (authenticated, one-shot)

Drives your already-logged-in browser.

- **Use for:** one-off tasks that need a login (configure a webhook, tweak a dashboard by hand), tasks with a CAPTCHA (it pauses for you), cases where building a Playwright template isn't worth it.
- **Cost:** medium (~40k tokens), but removes all login friction.

## Layer 4 — Computer-use (last resort)

- **Use for:** native (non-web) apps, or cross-app workflows that copy from web into a native app.
- **Don't use for:** ordinary websites — those belong in Layers 1–3.

## Anti-patterns

1. **Don't default to an in-context Playwright MCP.** It's ~4x more expensive than the CLI. Only reach for it when you genuinely need an interactive loop inside the model's context.
2. **Don't use computer-use to drive a browser.** Browsers are usually read-only under computer-use tiers; use the extension or the inspection MCP.
3. **Don't do volume scraping through Layer 3.** Each interaction ships the whole page into context. Use Layer 2 (CLI) or Layer 1.
4. **Don't invent platform URLs.** Confirm them before automating.

## Standard flow for a new task

1. Classify via the tree → pick a layer.
2. If Layer 2: check for an existing template; if none, copy the closest spec and adapt it.
3. If it needs login: run the login/auth step once (the saved state persists).
4. Execute. On failure, investigate; on success, report tersely.

---
Built by **Leandro Manique** · lean operations with AI · [ZEITH Co.](https://zeithco.com)
