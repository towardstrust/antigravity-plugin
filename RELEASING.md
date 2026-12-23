# Developing and releasing the TowardsTrust plugin

## Local installation

Clone the repository and run the validation and installation commands from its
root:

```sh
git clone https://github.com/towardstrust/antigravity-plugin.git
cd antigravity-plugin
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

If you already have a local checkout, run `agy plugin validate --strict .` and
`agy plugin install .` from its root; no additional clone is needed.

After installation, follow the account connection steps in [README.md](README.md).

## Package

- `plugin.json`: plugin identity, starter prompts, and marketplace metadata.
- `mcp_config.json`: the hosted TowardsTrust Streamable HTTP MCP connection
  (`https://mcp.towardstrust.io/mcp`).
- `assets/logo.svg`: the TowardsTrust geometric mark with transparent padding
  and light/dark theme support.
- `skills/towardstrust-integration/SKILL.md`: progressive `/prevent` +
  `/identity` (+ optional `/telemetry` and `/assessment`) rollout workflow.
- `skills/towardstrust-traffic-audit/SKILL.md`: six-part traffic, bot ecosystem,
  browser/PQC security posture, CVE probe, and advertising quality audit guide.
- `LICENSE`: MIT license.

The MCP server implementation and credentials are not part of this package.

## Release validation

Before publishing a new version:

1. Run `agy plugin validate --strict .` and install the package locally. Confirm
   the logo, display name, and three starter prompts render cleanly on both
   light and dark themes.
2. Complete a fresh TowardsTrust OAuth 2.1 + PKCE sign-in as an Organization
   Owner and verify that all five TowardsTrust MCP tools appear.
3. Ask Antigravity to check your workspace and domain integration health, and
   verify the reported domains, Anycast DNS records, and traffic counts against
   TowardsTrust Console.
4. Restart Antigravity and repeat a read call. Revoke the minted MCP token in
   **Console → Organization settings → Security**, reconnect in Antigravity, and
   verify clean sign-in recovery.
5. Increment `"version"` in `plugin.json` for subsequent published updates so
   installed clients detect the new release cleanly.
