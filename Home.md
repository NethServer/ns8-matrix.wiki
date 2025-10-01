# ADR: Chat Solution – XMPP vs Matrix

## Status
Proposed

## Context
We need to evaluate a chat solution to be integrated into the NethServer ecosystem.  
Two possible options are **XMPP** (already partially in use) and **Matrix** (modern alternative).  
The choice impacts integration with LDAP/AD, multi-tenancy, branding, NethVoice CTI, and long-term maintainability.  

Reference: [GitHub Issue #7648](https://github.com/nethserver/dev/issues/7648)

---

## Decision

We are comparing two possible solutions:  

### Option 1 – XMPP

**Pros**
- Existing XMPP server available.  
- Existing (though deprecated) Javascript client: [jsxc.org](https://jsxc.org/).  

**Cons**
- No support for channels.  
- Multi-tenancy not supported:
  - Not available in ejabberd (LDAP roster incompatible).  
  - Not available in Openfire.  
  - Prosody supports virtual hosts but not compatible with push notifications.  
- Well-known port dependency:
  - Multiple instances require non-standard ports and DNS SRV discovery.  
  - SRV records are complex to configure.  
- File transfer issues.  
- Limited integration with **Acrobits**.  

---

### Option 2 – Matrix

**Pros**
- Based on **HTTP**, simple integration.  
- Modern and actively maintained ecosystem.  

**Cons**
- New technology.  
- More complex architecture than XMPP.  

**Suggested Stack**
- **Dex** → LDAP authentication ([docs](https://dexidp.io/docs/connectors/ldap/)).  
- **Synapse** → Standard Matrix server.  
- **Element** → Official client ([element.io](https://element.io/)) with optional branding.  
  - Alternative client: [Cinny](https://cinny.in/).  
- **Sygnal** → Push server ([repo](https://github.com/element-hq/sygnal) this should not be required).  

---

## Consequences

If we adopt **Matrix**, the following tasks are required:

### Element Web
- Hide registration option.  
- Enforce [SSO login](https://github.com/element-hq/element-web/blob/develop/docs/config.md#sso-setup).  
- Disable `matrix.org` as default server, configure local Synapse instead.  
- Apply branding (logo, colors, etc.).  

### Dex
- Use secure secret keys (avoid hardcoded ones like `synapse-secret`).  
- Apply branding (logo, colors, etc.).  
- Export preferred LDAP username to Synapse (currently only email + username).  
- Add support for **LDAP groups**.  
- Add support for **Active Directory**.  
- Migrate from **SQLite** to **Postgres**.  

### NethServer Module
- UI: configure the connected User Domain.  
- UI: add **Let’s Encrypt** option.  

### NethVoice CTI Integration
- Test available Matrix integrations:
  - [Chatterbox](https://github.com/element-hq/chatterbox)  
  - [Cactus](https://cactus.chat/)  
  - [Matrix Javascript SDK](https://github.com/matrix-org/matrix-js-sdk)  
- Implement authentication:
  - **OIDC ID token method**: CTI middleware authenticates via OAuth2 (Dex or Authentik, with optional 2FA) and reuses the ID token for Synapse.  
  - **LDAP method**: CTI middleware authenticates directly with Synapse using LDAP credentials.  

---

## Future Considerations
- Enable [VoIP and Video calls](https://element-hq.github.io/synapse/latest/usage/calls.html) with [Element Call](https://github.com/element-hq/element-call).  
- Add bridges:
  - [WhatsApp](https://github.com/mautrix/whatsapp)  
  - [Telegram](https://github.com/mautrix/telegram)  

---

## Outcome
- **XMPP**: simpler but limited, poor multi-tenant support, legacy ecosystem.  
- **Matrix**: more complex but modern, extensible, and maybe better aligned with NethServer’s future integration goals.  

