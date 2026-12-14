---
title: 'Evolution, not Revolution: How MCP is Reshaping OAuth - Aaron Parecki, Okta'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=eSPm7I2bm1M
video_id: eSPm7I2bm1M
published: '2026-12-07'
duration: '24:03'
topics:
- mcp-tools
- ai-security
- ux-for-ai
- agents
relevance: 4
status: active
superseded_by: []
---

# Evolution, not Revolution: How MCP is Reshaping OAuth - Aaron Parecki, Okta

[![Evolution, not Revolution: How MCP is Reshaping OAuth - Aaron Parecki, Okta](../assets/thumbs/eSPm7I2bm1M.webp)](https://www.youtube.com/watch?v=eSPm7I2bm1M)

**Agentic AI Foundation** · 2026-12-07 · 24:03 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=eSPm7I2bm1M)

## Summary

Aaron Parecki (Okta, editor of OAuth 2.1 and Client ID Metadata Documents) explains how MCP is pushing OAuth to evolve rather than be replaced for AI agents. He walks through three pressure points: client identification (Dynamic Client Registration vs. Client ID Metadata Documents), dynamic discovery via Protected Resource Metadata (RFC 9728), and enterprise click-through fatigue solved by the Identity Assertion JWT Authorization Grant (ID-JAG). The takeaway is that agents should get scoped, revocable access tokens through existing OAuth patterns, with consent moving to enterprise IdP policy where repeated per-app prompts break down.

## Key insights

- Dynamic Client Registration scales poorly for MCP: every app instance registers separately, creating uncorrelatable, unauthenticated registrations and an ever-growing server database behind a public, unauthenticated endpoint.
  - _Relies on:_ Dynamic Client Registration was used in the first remote MCP spec version; Mastodon uses DCR and has hit operational challenges _(as of 2026-12-07)_
- Client ID Metadata Documents let a client host its own metadata (name, redirect URIs, logo, auth methods) at a URL that serves as its client_id, so one description works with any OAuth server that has never seen it before.
  - _Relies on:_ CIMD brought to IETF OAuth WG in 2024; CIMD is an adopted draft, not yet an RFC; Ideas trace back to OpenID 1 _(as of 2026-12-07)_
- Protected Resource Metadata lets a user add an MCP server by entering a single URL; the client discovers the authorization server from it, which keeps the MCP server separate from the auth server.
  - _Relies on:_ Protected Resource Metadata is RFC 9728; Originally drafted 2016, revived 2022; Published about a month after the remote MCP spec launched; Builds on OAuth Authorization Server Metadata _(as of 2026-12-07)_
- Per-app OAuth consent in enterprises causes click-through fatigue, sometimes daily depending on policy, and leaves an IdP blind spot: the IdP only sees a login to the MCP server, not which client was granted access.
- The Identity Assertion JWT Authorization Grant (ID-JAG) lets an agent signed in via the IdP request a signed JWT from the IdP for each target app and exchange it for an access token with no further user interaction, while the IdP stays in the loop for policy and visibility.
  - _Relies on:_ Built on OAuth Token Exchange and RFC 7523, profiled via the Identity Chaining draft; First draft published March 2024; Shipped as the Enterprise-Managed Authorization extension in MCP; Available in Claude enterprise plans _(as of 2026-12-07)_
- Giving agents passwords repeats the pre-OAuth pattern (for example Yelp asking for email passwords): access can't be revoked without a password change and can't be scoped. Agents should hold scoped access tokens, like a hotel key card, not a skeleton key.
  - _Relies on:_ RFC 6749 core OAuth published 2012 _(as of 2026-12-07)_

## Tools, models & APIs mentioned

- **Model Context Protocol** (protocol)
- **OAuth** 2.1 (protocol)
- **Client ID Metadata Documents** (protocol)
- **Protected Resource Metadata (RFC 9728)** (protocol)
- **Dynamic Client Registration** (protocol)
- **Identity Assertion JWT Authorization Grant (ID-JAG)** (protocol)
- **OAuth Token Exchange** (protocol)
- **Claude** (product)
- **Okta** (product)
- **OpenID Connect** (protocol)
- **SAML** (protocol)

## How this applies to AX / design systems

For AX, this changes where consent happens: design connector and approval UI that distinguishes per-app OAuth consent screens from IdP-managed silent access, and surface which connections an agent holds so users and admins can see and revoke them. A 'connected apps / agent access' component in the AI component library (scoped grants, expiry, revoke) would follow the key-card mental model directly. For developer portals, write a 'connect your MCP server' doc page covering CIMD, RFC 9728 discovery and Enterprise-Managed Authorization, ideally with a flow diagram of the single-URL onboarding.

_Relevance 4/5: Agent authorization, consent screens and click-through fatigue are core AX concerns for delegation and trust, and MCP auth is directly relevant to developer portal docs, though the talk is protocol-level rather than design-level._

## Best moments

- [5:44](https://www.youtube.com/watch?v=eSPm7I2bm1M&t=344s): Hotel key card analogy for access tokens versus identity
- [7:23](https://www.youtube.com/watch?v=eSPm7I2bm1M&t=443s): Why the consent prompt on the authorization server is a key design goal
- [13:27](https://www.youtube.com/watch?v=eSPm7I2bm1M&t=807s): Problems with Dynamic Client Registration at scale
- [15:01](https://www.youtube.com/watch?v=eSPm7I2bm1M&t=901s): How Client ID Metadata Documents work
- [19:05](https://www.youtube.com/watch?v=eSPm7I2bm1M&t=1145s): Enterprise click-through fatigue and the IdP visibility blind spot
