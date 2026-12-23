---
name: towardstrust-integration
description: Guides progressive TowardsTrust visitor & risk intelligence integration into web applications and APIs using the TowardsTrust MCP server. Use when the user wants to set up, implement, debug, or verify TowardsTrust DNS records, server-side /prevent pre-scoring, client /identity tokens, optional /telemetry (/cs.js), or backend /assessment/:id checks.
---

# TowardsTrust Progressive Integration Runbook

Use the `towardstrust_towardstrust` MCP server tools (`get_workspace_status`, `check_integration_health`, `get_implementation_guide`, and `verify_recent_requests`) to inspect the user's live workspace and implement TowardsTrust incrementally.

## Core Rollout Philosophy: Start Lightweight

Do **not** force a monolithic four-endpoint integration upfront unless the user explicitly asks to gate backend actions right away. Recommend and implement the **progressive rollout** in two clean phases:

1. **Phase 1 — Traffic Visibility (`/prevent` + `/identity`, plus optional `/telemetry`)**:
   - **Server-side `POST https://token.<domain>/prevent/:correlationId`** on HTML document requests (authenticated with `Authorization: Bearer <TT_API_TOKEN>` from an environment variable), forwarding the observed visitor IP, User-Agent, HTTP method/URI/query, and a per-request `correlationId`.
   - **Browser `GET https://token.<domain>/identity/:correlationId`** using the **same `correlationId`** and forwarding `window.location.search` so static crawlers, AI agents, ad click IDs (`gclid`, `fbclid`, `msclkid`, `utm_*`), and dynamic browser visits correlate under a single request credit.
   - **Optional client signals (`https://token.<domain>/cs.js` → `POST /telemetry/:id`)**: load `/cs.js` (`defer`) and post `await window.__tt_telemetry(identity.challenge)` to `https://token.<domain>/telemetry/${identity.id}` for deeper browser, WebGL, and automation hygiene signals.
   - This immediately unlocks all **6 Console Traffic Overview breakdowns** (human/bot/fraud/exploit & direct/proxy, static vs. dynamic correlation, browser & TLS/PQC posture, top grouped bot ecosystems, CVE/exploit probes, and paid advertising traffic).
2. **Phase 2 — Action Decisioning (Optional `/assessment/:id`)**:
   - Add server-to-server `POST https://token.<domain>/assessment/:id` (or session/user rollup assessments) only on high-value mutations such as signup, login, checkout, or promo redemption.

## Step-by-Step Procedure

### Step 1: Discover Workspace & DNS Status
1. Call `get_workspace_status` and `check_integration_health` on the `towardstrust_towardstrust` MCP server.
2. Confirm the exact `token.<domain>` first-party edge hostname and check whether `dnsStatus` is green (`verified`).
   - If DNS `A`, `AAAA`, or `HTTPS` records are unverified or partial, display the exact Anycast records returned by `get_workspace_status` so the user can add them at their DNS provider while you scaffold the code.

### Step 2: Inspect the Project Stack & Fetch Tailored Snippets
1. Detect the workspace framework (`nextjs`, `nuxt`, `node`, `go`, `python`, `php`, or `generic`) from `package.json`, `go.mod`, `pyproject.toml`, or `composer.json`.
2. Call `get_implementation_guide` with `stage: "quickstart"` (or `"full"` if the user asked for `/assessment` gating) and the detected `stack` and `domain`.

### Step 3: Implement Safely
Follow these invariants whenever writing integration code:
- **Never hardcode secrets**: Read the TowardsTrust workspace Bearer token (`tt_...`) exclusively from server-side environment variables (e.g. `process.env.TT_API_TOKEN` or `os.Getenv("TT_API_TOKEN")`), and never expose `TT_API_TOKEN` in client-side bundles (`NEXT_PUBLIC_*`, `NUXT_PUBLIC_*`, `VITE_*`).
- **Fail-open with tight timeouts on SSR**: Keep server-side `/prevent` timeouts tight (e.g. 150–400 ms) and fail open gracefully so page rendering never blocks if edge DNS is still propagating.
- **Preserve `correlationId` & query string**: Mint a URL-safe random `correlationId` per document render, pass it to `/prevent/:correlationId`, inject it into the page, and call `/identity/:correlationId` in the browser with `window.location.search` appended.

### Step 4: Live Verification
After the user starts their dev/staging server and loads a page (once `token.<domain>` DNS is verified):
1. Call `verify_recent_requests` and `check_integration_health` to confirm live `/prevent` and `/identity` observations arrived and correlated properly.
2. Summarize which Integration Health checks turned green and remind the user that `/telemetry` and `/assessment` remain optional progressive upgrades.
