---
name: towardstrust-traffic-audit
description: Audits and summarizes domain traffic, bot/crawler ecosystems, browser TLS/PQC security posture, CVE/exploit probes, and paid advertising fraud using the TowardsTrust MCP server. Use when the user asks about visitor traffic breakdowns, top bots or AI crawlers, static vs. dynamic requests, CVE probes, or ad click quality.
---

# TowardsTrust Traffic Overview & Audit Guide

Use `get_traffic_overview` (across `24h`, `7d`, or `30d` windows) and `get_workspace_status` on the `towardstrust_towardstrust` MCP server to answer questions about a workspace's live traffic composition.

## Interpreting the Six Traffic Dimensions

1. **Traffic Types, Routing & Anonymous Drilldown (`trafficTypes`, `trafficDrilldown`)**:
   - Report both the six-way visitor classification (`human`, `agentic`, `bot`, `automation`, `fraud`, `exploit`) and the network path split (`direct` vs. `proxy` / VPN / relay) with counts and percentages.
   - Use `trafficDrilldown` (`all`, `human`, `agentic`, `bot`, `automation`, `fraud`, `exploit`) when asked for deeper sub-reasons, capture stage, proxy/ASN types, device/OS mix, TLS/PQC posture, or top countries (noting that country cohorts below the `k >= 5` anonymity threshold are intentionally grouped into `belowThresholdCount`).
2. **Static vs. Dynamic Correlation (`staticVsDynamic`)**:
   - Compare `matched` visits (where browser `/identity/:correlationId` claimed a preceding server `/prevent/:correlationId` token) against `staticOnly` `/prevent` hits (search/AI crawlers, link previews, and non-JS HTTP clients) and `identityOnly` sessions.
   - If `totalPrevent` is `0` while `totalIdentity > 0`, note that adding server-side `/prevent` will reveal non-JS crawler and pre-render traffic that browser tags alone never see.
3. **Browsers & Security Posture (`browsersAndPosture`)**:
   - Summarize transport hygiene across `hardened` (modern TLS 1.3 + post-quantum key exchange), `baseline`, `outdated` (legacy TLS or outdated browser builds), and `unknown`, alongside top browser families.
4. **Bots & Crawlers (`bots`)**:
   - Highlight the `verified`, `unverified`, `agentic` (AI assistants/agents), and `spoofed` (impersonating an official crawler UA from unauthorized IP space) breakdown.
   - Present the **Top 5 grouped bot families** (`topFamilies`, rolled up across up to 50 individual crawlers such as `googlebot`, `adsbot-google`, and `google-extended` under **Google**), calling out any `spoofed > 0` counts that warrant blocking.
5. **CVE & Exploit Probes (`cvesAndExploits`) — Calm, Non-Alarmist Framing**:
   - **Important**: Automated internet-wide scanners probe virtually every public domain daily. Frame spotted CVE/exploit signatures calmly as **opportunistic background scanner noise observed at the edge** — *not* evidence that the user's application was breached.
   - Only flag urgency if probe volume spikes sharply or targets stack components the user's repository actually runs. If `enabled` is `false`, mention calmly that CVE signature inspection can be enabled in Console Domain settings when desired.
6. **Advertising Traffic (`advertising`)**:
   - Report whether paid-campaign traffic (`spotted`) was observed and break that specific ad segment into `human`, `bot` (ad verification / preview bots), and `fraud` (invalid / click-farm / spoofed ad traffic) across detected ad networks (`networks`).
   - If `spotted` is `false` and the user runs paid campaigns, check `check_integration_health` (`queryFields`) to confirm landing-page query parameters (`gclid`, `fbclid`, `utm_*`) are being forwarded to `/prevent` or `/identity`.
