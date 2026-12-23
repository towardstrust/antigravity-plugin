<p align="center">
  <a href="https://towardstrust.io" target="_blank" rel="noopener noreferrer">
    <img width="64" src="assets/logo.svg" alt="TowardsTrust logo">
  </a>
</p>
<h1 align="center">
  TowardsTrust for Antigravity
</h1>
<h3 align="center">
  Bring your TowardsTrust workspace into Antigravity
</h3>
<p align="center">
  Verify Anycast DNS, roll out progressive <code>/prevent</code> and <code>/identity</code> protection, and audit live traffic.<br/>
  Connect your codebase directly to visitor and risk intelligence in TowardsTrust.
</p>

## Overview

The TowardsTrust plugin connects Antigravity to your TowardsTrust organization.
Inspect domain and Anycast DNS health, generate framework-tailored `/prevent` and
`/identity` snippets, verify live correlation requests, and review aggregate human,
bot, CVE, and advertising traffic without leaving your development workflow.

The plugin connects to [TowardsTrust's hosted MCP server](https://towardstrust.io/en/docs)
(`https://mcp.towardstrust.io/mcp`) and bundles specialized skills for progressive
integration and traffic auditing. Sign in with your TowardsTrust account as an
**Organization Owner** to get started. No manual API key copying or local server is
required.

## Quick start

### 1. Install from the marketplace

Open **Customizations → Plugins** in Antigravity, find **TowardsTrust** in the
marketplace, and click **Install**.

You can also install directly from GitHub with the Antigravity CLI:

```sh
agy plugin install https://github.com/towardstrust/antigravity-plugin
```

### 2. Connect your TowardsTrust account

**Installing the plugin is the first step. Connect your account before using
TowardsTrust tools.**

1. Open **Agent settings → Customizations** (`Cmd+,` on macOS).
2. Click **Authenticate** next to the plugin's TowardsTrust MCP server.
3. Sign in to TowardsTrust Console in your browser as an **Organization Owner**,
   select the organization workspace to connect, and click **Authorize**.
4. If Antigravity displays an authorization code in the browser callback, copy
   the code, return to Antigravity settings, paste it into the authentication
   field, and click **Submit**.

Paste any callback code into settings, not agent chat. Approval issues a
dedicated, revocable read-only MCP token that you can inspect or revoke anytime
under **Console → Organization settings → Security**.

### 3. Try it out

Ask Antigravity:

> Check my TowardsTrust domain DNS and progressive /prevent + /identity integration health.

Once Antigravity retrieves your workspace and domain status from TowardsTrust,
you're connected. You can also try:

- Implement TowardsTrust `/prevent` and `/identity` in this project and verify live requests arrive.
- Summarize my site's 7-day traffic overview across bots, security posture, CVEs, and ad clicks.
- Check which top crawler families and AI agents hit our domain over the last 30 days.
- Audit whether paid advertising traffic (`gclid`, `fbclid`, `utm_*`) shows bot or fraud activity.

## Troubleshooting

### Installed, but TowardsTrust tools are unavailable

Check that the plugin is enabled, then open **Agent settings → Customizations**
and authenticate its TowardsTrust MCP server. Installation does not sign you in
automatically.

### Browser sign-in finished, but Antigravity is still waiting

If the browser callback shows an authorization code, copy it from the browser,
return to the authentication field in Antigravity settings, and click **Submit**.
This manual handoff is part of
[Antigravity's OAuth flow](https://antigravity.google/docs/mcp#oauth).

### My organization cannot be authorized or the connection stopped working

Only **Organization Owners** can authorize MCP agents for a TowardsTrust
workspace. If an existing connection was revoked under **Console → Organization
settings → Security** or expired, refresh or reconnect the TowardsTrust MCP
server in Antigravity and complete authentication again. For integration and
endpoint reference details, see the
[TowardsTrust documentation](https://towardstrust.io/en/docs).

## Development

For local installation, package details, and release validation, see
[RELEASING.md](RELEASING.md).
