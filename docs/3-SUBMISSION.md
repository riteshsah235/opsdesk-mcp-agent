# Build Verse submission — prepared answers

**Status: prepared for review. Nothing has been submitted.** Copy these into the
Commudle submission form when it opens. Edit freely before submitting.

- **Event:** Build Verse (Tech4hack x GraftCode), Commudle
- **Track:** PS11 — AI Agents & MCP
- **Repository:** https://github.com/riteshsah235/opsdesk-mcp-agent (public)

---

## Project name

Ops Desk MCP Agent

## Tagline

An autonomous support-desk agent that works refund tickets by calling plain
Python business logic as MCP tools — no handwritten MCP server, no tool
wrappers, no API glue.

## Short description

Ops Desk reads a customer refund ticket, looks up the order, checks stock and
decides APPROVE, DENY or NEEDS_HUMAN. The backend is one ordinary Python class.
The GraftCode Gateway (`gg`) hosts that class and exposes each public static
method as an MCP tool at `/mcp`, with schemas generated from the Python
signatures and docstrings. The agent is a generic MCP client plus an LLM
(gpt-oss-20b on Groq): it discovers the tools at run time, hands them to the
model as function schemas, and executes whatever the model chooses. The repo
contains no MCP server and no tool definitions — that is the point of the
project.

Refunds are simulated on seeded demo data; no money moves.

## How GraftCode was used

1. We wrote ordinary Python: `service/ops_desk.py`, class `OpsDesk` with four
   public static methods (`get_order`, `list_customer_orders`, `check_stock`,
   `evaluate_refund`). No decorators, no framework imports.
2. We run the GraftCode Gateway with `gg --modules ./service/`. It analyses the
   module and serves GraftCode Vision plus an MCP endpoint (`POST /mcp`,
   protocol `2025-06-18`). `tools/list` returns one tool per public method with
   input/output schemas generated from the Python signatures. A real capture is
   in `docs/tools-list.json`.
3. A generic MCP client (`agent/mcp_client.py`) connects to that endpoint. The
   agent converts the discovered tools into LLM function schemas at run time.
4. With a GraftCode Project Key from the Portal, the same module publishes to
   the project registry (generated client packages for npm, NuGet, pip, Maven,
   gem and Composer).

## How to run (judge instructions)

Requirements: Linux with unprivileged user namespaces, Python 3, a free Groq
API key, a GraftCode Project Key.

```sh
curl -fsSL grft.dev/get/gg | sh        # install the gateway (gg)
cp .env.example .env                    # add GROQ_API_KEY and GC_PROJECT_KEY
GG=/path/to/gg sh demo.sh               # 4 tickets, live model, results table
GG=/path/to/gg sh demo.sh --offline     # same, no key needed (scripted model)
GG=/path/to/gg sh dashboard.sh          # local dashboard on http://127.0.0.1:8765
GG=/path/to/gg sh run_tests.sh          # 39 checks: unit, env, dashboard, integration
```

`sh agent/preflight.sh` checks the machine and prints one fix line per problem.

## What to try in the demo

1. `demo.sh` runs four seeded orders and prints decision vs expected, tools
   called and reason. All four match.
2. The dashboard shows one ticket at a time: pick a sample, choose Scripted
   (no key) or Live model, run it. The page shows the decision and the trace of
   real MCP tool calls — tool name, arguments, the backend's result and
   duration — recorded where the agent calls the gateway.
3. Sample orders: A1001 approves (in window, under $100), A1002 denies (41
   days), A1003 denies (not delivered), A1004 goes to a human ($189 > $100
   auto-approve limit).

## Engineering worth noting

- **Contained by default.** `gg` binds `0.0.0.0` with no bind-address option,
  so the launchers run it inside a private Linux network namespace
  (`unshare -rn`). No gateway port appears on any host interface; MCP traffic
  crosses the namespace boundary over a stdin/stdout relay. Verified by test.
- **Credential isolation.** The Groq key is stripped from the gateway process
  environment; only the agent process holds it. Checked by
  `agent/test_env.py` (variable names only, never values).
- **Hardened agent loop.** Bounded retries with `Retry-After`, 45 s gateway
  timeout, 8-step / 120 s budgets, ticket and argument limits, a
  credential-pattern guard, redacted logs, clear single-line errors with exit
  codes, `RESULT:` line per run.
- **Tested from a fresh clone.** 21 unit tests, 2 environment tests, 16
  dashboard tests, a gateway integration test and the offline demo.

## Honest limitations (also in the README)

Hardened demo, not a production service: no call authentication on the gateway,
seeded in-memory data, simulated refunds, no deployment. Refund policy is a
demo policy. Containment is verified on Linux only.

## Environment / key handling

`.env` is git-ignored; `.env.example` documents the two keys. No key is stored
in the repo or its history. The development Project Key was revoked. Judges
create their own free keys (links in the README).
