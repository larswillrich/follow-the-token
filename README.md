# Follow the token

**An interactive walkthrough of gateway pass-through, Microsoft Entra on-behalf-of (OBO) at the agent, and app-only access with Agent Identities.**

▶ **Live demo:** https://larswillrich.github.io/follow-the-token/

> “Which morning is free next week, taking company holidays into account?” — Maya

One user question, three access tokens, two permission paths. The demo follows Maya's request from sign-in through a central gateway to a scheduling agent. The gateway validates Maya's token for the route, enforces policy, audits its decision and forwards the **same** token. The agent then reads her calendar **on her behalf** (delegated, OBO) and the company holiday list **as itself** (app-only, Agent Identity).

At every hop the question is the same:

> **Who is calling, on whose behalf, for which API, and who decides whether the call is allowed?**

## The flow at a glance

```mermaid
sequenceDiagram
    autonumber
    participant App as User app
    participant Gateway as Gateway
    participant Entra as Entra
    participant Agent as Agent API
    participant Graph as Graph
    participant Holiday as Holiday API
    App->>Entra: Sign in and request agent access
    Entra-->>App: Issue delegated B for the agent API
    App->>Gateway: Submit question with B on the scheduling route
    Note over Gateway: Validate B for this route, enforce policy and audit decision
    Gateway->>Agent: Forward question with the same B
    Note over Agent: Validate B and authorize Maya's requested operation
    Agent->>Entra: Authenticate agent and exchange B for Graph access
    Entra-->>Agent: Issue delegated C for Microsoft Graph
    Agent->>Graph: Read Maya’s calendar with C
    Graph-->>Agent: Tuesday and Wednesday mornings are open
    Agent->>Entra: Request holiday access as the agent
    Entra-->>Agent: Issue app-only D for the holiday API
    Agent->>Holiday: Read company holidays with D
    Holiday-->>Agent: Tuesday is a company holiday
    Agent-->>Gateway: Return Wednesday morning
    Gateway-->>App: Display the answer to Maya
```

| Token | Access | Client that obtained it | Represented principal | Audience | Permission |
|---|---|---|---|---|---|
| B | Delegated | User app | Maya | Agent API · blueprint client ID | `Agent.Invoke` |
| C | Delegated (OBO) | Agent Identity | Maya | Microsoft Graph | `Calendars.Read` |
| D | App-only | Agent Identity | Agent Identity | Holiday API | `Holidays.Read.All` |

**Key takeaways**

- **The gateway is a pass-through policy enforcement point.** It validates B against the audience configured for the route, checks tenant and scope, applies caller, size and rate limits, and records an allow/deny decision with a correlation ID — never the token, the prompt or calendar data. It forwards B unchanged and requests no tokens itself.
- **The gateway must not be bypassable.** The app holds a token valid at the agent, so restrict backend ingress to the gateway (private networking or mutual TLS). The agent still validates B on every request.
- **The only delegated exchange is B → C at the agent.** The Agent Identity authenticates itself and presents B as Maya's user assertion; Maya stays the subject.
- **The agent has two kinds of authority:** delegated (OBO) for personal data, app-only (client credentials, no user) for shared company data — and must still check whether Maya may trigger the app-only call.
- **Agent Identity** (Entra Agent ID) is the service principal that acts; the **blueprint** holds credentials and is the audience of B in the hosted multi-instance model.
- **Gateway OBO remains an alternative** when clients should request a single gateway audience — see the field note *When does the gateway need an exchange?*

## Repository contents

| Path | What it is |
|---|---|
| [`index.html`](index.html) | Self-contained interactive sequence diagram (no build, no dependencies, no network calls). Served via GitHub Pages. |
| [`docs/guide.md`](docs/guide.md) | Full written guide: message-by-message walkthrough, token reference, where policies and privacy checks run, field notes (blueprint / T1 intermediate token, when the gateway needs an exchange, JWT vs. bearer vs. OBO) and primary sources. |
| [`docs/presenter-notes.md`](docs/presenter-notes.md) | Talk track for running the demo live (German). |

## Run locally

Just open `index.html` in a browser — or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

**How the demo works**

The whole page is the sequence diagram — no overlay on load.

- **Hover a line** (the stroke itself) and its explanation appears next to it: the two participants light up and the token travels along the arrow. Leave the stroke and it disappears.
- **Click a line** to pin its explanation (📌). It stays put wherever the mouse goes — hovering other lines changes nothing — until you click another line; clicking the same line again (or **Esc**) releases it.
- **Lines are colored by token:** B teal, C orange, D violet; messages without a token (sign-in, data replies) are grey.
- **Guided tour:** **→ / Enter**, the card's **Next**, or **▶ Play** walk through all 14 messages with the card pinned.
- **Simple** mode (default) explains everything with a badge analogy — token = badge, Entra = badge office, gateway = front desk. **Expert** mode (or `?mode=expert`) shows the guiding questions, the API's checks and the illustrative OBO / client-credentials requests.
- The bottom bar shows which tokens exist and what Maya's week looks like as the answer builds up; **▶ Play** runs the tour automatically.
- **Tokens** opens a side panel with the three tokens, decoded illustrative JWTs and a comparison table; **Field notes** holds the deeper explanations (policy and audit placement, mandatory gateway, blueprint/T1, gateway OBO as alternative) and sources.
- Keys: **→ / Enter** next, **←** back, **Space** play/pause, **Home** restart. Deep links: `#step-7`.

## Disclaimer

This is an educational simulation. It does not sign anyone in, request real tokens or call any API. Maya, her calendar, the company holidays, the Holiday API and the custom permissions (`Agent.Invoke`, `Holidays.Read.All`) are fictional. Microsoft, Entra and Microsoft Graph are referenced only to explain their documented protocols — see the [primary sources](docs/guide.md#primary-sources).
