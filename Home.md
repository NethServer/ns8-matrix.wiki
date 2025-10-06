# Chat Solution – XMPP vs Matrix vs Mattermost

## Context
We need to evaluate a chat solution to be integrated into the NethServer ecosystem.
Three possible options are **XMPP** (already partially in use), **Matrix** (modern alternative), and **Mattermost** (a known, robust alternative).
The choice impacts integration with LDAP/AD, multi-tenancy, branding, NethVoice CTI, and long-term maintainability.

Reference: [GitHub Issue #7648](https://github.com/nethserver/dev/issues/7648)

***

## Decision

We're comparing three possible solutions:

### Option 1 – XMPP (Legacy)

**Pros**
- Existing XMPP server available.
- Existing (though deprecated) Javascript client: [jsxc.org](https://jsxc.org/).

**Cons**
- No support for channels.
- **Poor Multi-Tenancy**: Not available in ejabberd (LDAP roster incompatible) or Openfire. Prosody supports virtual hosts but lacks push notifications compatibility.
- **Complex Networking**: Well-known port dependency; multiple instances require non-standard ports and complex DNS SRV records.
- File transfer issues and limited integration with **Acrobits**.

**Extra**
- ejabberd has oauth2 support: https://docs.ejabberd.im/developer/ejabberd-api/oauth/

***

### Option 2 – Matrix (Modern/Decentralized)

**Pros**
- Based on **HTTP**, simple integration.
- Modern and actively maintained ecosystem.
- **Centralized Authentication Possible**: Authentication can be centralized using **Authentik** (via OIDC) instead of **Dex**.

**Cons**
- New technology.
- More complex architecture than XMPP.

**Suggested Stack**
- **Dex** *or* **Authentik** → LDAP/OIDC authentication.
- **Synapse** → Standard Matrix server.
- **Element** → Official client ([element.io](https://element.io/)) with optional branding.
- **Sygnal** → Push server (may not be strictly required, push notifications work out of the box).

***

### Option 3 – Mattermost + Authentik OIDC (Enterprise/Centralized Auth)

**Pros**
- **Authentik** can act as the sole authenticator for **all services** (Mattermost, CTI, Nextcloud, etc.), promoting a unified SSO experience.
- **Mattermost** is already a known quantity/platform (familiarity) with a feature-rich interface.

**Cons**
- Requires deploying and maintaining **Authentik** (a new component).
- Mattermost is an extensive application, potentially requiring more resources than Synapse.

**Suggested Stack**
- **Authentik** → OIDC authentication for all services.
  - *Reference:* [Authentik Mattermost Integration Guide](https://integrations.goauthentik.io/chat-communication-collaboration/mattermost-team-edition/)
- **Mattermost** → Modern, feature-rich chat server.
- **Mattermost Clients** → Official mobile and desktop clients.
- **[Matterbridge](https://github.com/42wim/matterbridge)** → To integrate with Whatsapp

**Configuration Note**
If **Authentik** is deployed as `auth.gs.nethserver.net`, the following argument must be added to the `mattermost.service` (Mattermost pod service) to ensure the pod can resolve the host:
`--add-host auth.gs.nethserver.net:169.254.1.2`

***

## Consequences (If Matrix is Adopted)

If Option 2 (Matrix) is adopted, the following tasks are required, with the recognition that **Authentik** could replace **Dex** for identity management.

### Element Web
- Hide registration option.
- Enforce [SSO login](https://github.com/element-hq/element-web/blob/develop/docs/config.md#sso-setup).
- Disable `matrix.org` as default server, configure local Synapse instead.
- Apply branding (logo, colors, etc.).

### Dex *(If Dex is chosen over Authentik)*
- Use secure secret keys.
- Apply branding (logo, colors, etc.).
- Export preferred LDAP username to Synapse (currently only email + username).
- Add support for **LDAP groups** and **Active Directory**.
- Migrate from **SQLite** to **Postgres**.

### NethServer Module
- UI: configure the connected User Domain.
- UI: add **Let’s Encrypt** option.

### NethVoice CTI Integration
- Test available Matrix integrations: [Chatterbox](https://github.com/element-hq/chatterbox), [Cactus](https://cactus.chat/), [Matrix Javascript SDK](https://github.com/matrix-org/matrix-js-sdk).
- Implement authentication:
    - **OIDC ID token method**: CTI middleware authenticates via OAuth2 (**Dex** or **Authentik**) and reuses the ID token for Synapse.
    - **LDAP method**: CTI middleware authenticates directly with Synapse using LDAP credentials.

***

## Future Considerations
- Enable [VoIP and Video calls](https://element-hq.github.io/synapse/latest/usage/calls.html) with [Element Call](https://github.com/element-hq/element-call).
- Add bridges (for Matrix): [WhatsApp](https://github.com/mautrix/whatsapp), [Telegram](https://github.com/mautrix/telegram).

***

## Outcome

| Option | Key Features | Centralized Auth | Maintenance Complexity | Alignment |
| :--- | :--- | :--- | :--- | :--- |
| **XMPP** | Legacy, limited features (no channels), poor multi-tenancy. | No | Low (Existing) | Poor |
| **Matrix** | Modern, extensible, HTTP-based, supports federation/bridges. | Yes (via Authentik) | High (New Tech) | Good |
| **Mattermost** | Familiar, feature-rich, enterprise-grade team collaboration. | **Yes (via Authentik)** | Medium/High (New App + Auth) | Excellent |

The choice is between **Matrix** (modern, open standard, extensible) and **Mattermost** (familiar, robust, strong centralized authentication). Both provide a better path forward than XMPP.