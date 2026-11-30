# Follow the token

**An interactive walkthrough of Microsoft Entra on-behalf-of (OBO), app-only access and Agent Identities — with an API gateway in the middle.**

▶ **Live demo:** https://larswillrich.github.io/follow-the-token/

> “Which morning is free next week, taking company holidays into account?” — Maya

One user question, four access tokens, two permission paths. The demo follows Maya's request from sign-in through a central gateway to a scheduling agent, which then reads her calendar **on her behalf** (delegated, OBO) and the company holiday list **as itself** (app-only, Agent Identity).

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
    App->>Entra: Sign in and request gateway access
    Entra-->>App: Issue delegated A for the gateway
    App->>Gateway: Submit the question with A
    Gateway->>Entra: Authenticate gateway and exchange A for agent access
    Entra-->>Gateway: Issue delegated B for the agent API
    Gateway->>Agent: Invoke the scheduling agent with B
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

| Token | Access | Acting client | Represented principal | Audience | Permission |
|---|---|---|---|---|---|
| A | Delegated | User app | Maya | Gateway API | `Gateway.Invoke` |
| B | Delegated (OBO) | Gateway | Maya | Agent API · blueprint client ID | `Agent.Invoke` |
| C | Delegated (OBO) | Agent Identity | Maya | Microsoft Graph | `Calendars.Read` |
| D | App-only | Agent Identity | Agent Identity | Holiday API | `Holidays.Read.All` |

**Key takeaways**

- **Maya stays the subject across A → B → C.** The acting client, audience and permission change at every hop; the user context survives only because Entra re-issues a signed token for each audience.
- **The gateway does an OBO exchange**, so each backend gets a token for *its own* audience instead of a forwarded upstream token.
- **The agent has two kinds of authority:** delegated (OBO with B as user assertion) for personal data, app-only (client credentials, no user) for shared company data — and must still check whether Maya may trigger the app-only call.
- **Agent Identity** (Entra Agent ID) is the service principal that acts; the **blueprint** holds credentials and is the audience of B in the hosted multi-instance model.

## Repository contents

| Path | What it is |
|---|---|
| [`index.html`](index.html) | Self-contained interactive sequence diagram (no build, no dependencies, no network calls). Served via GitHub Pages. |
| [`docs/guide.md`](docs/guide.md) | Full written guide: message-by-message walkthrough, token reference, field notes (blueprint / T1 intermediate token, gateway patterns, JWT vs. bearer vs. OBO) and primary sources. |
| [`docs/presenter-notes.md`](docs/presenter-notes.md) | Talk track for running the demo live (German). |

## Run locally

Just open `index.html` in a browser — or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

**How the demo works**

The whole page is the sequence diagram. A short intro sits on top; a welcome card explains the idea in 30 seconds, then a **guided tour** walks through all 16 messages:

- An explanation card **docks next to the active arrow** (Back / Next). Upcoming steps are greyed out, the two involved participants are highlighted, and an animated token chip travels along the arrow.
- **Simple** mode (default) explains everything with a badge analogy — token = badge, Entra = badge office, gateway = front desk. **Expert** mode (or `?mode=expert`) shows the guiding questions, the API's checks and the illustrative OBO / client-credentials requests.
- The bottom bar shows which tokens exist and what Maya's week looks like as the answer builds up; **▶ Play** runs the tour automatically.
- **Tokens** opens a side panel with the four tokens, decoded illustrative JWTs and a comparison table; **Field notes** holds the deeper explanations and sources.
- Keys: **→ / Enter** next, **←** back, **Space** play/pause, **Home** restart. Deep links: `#step-7`.

## Disclaimer

This is an educational simulation. It does not sign anyone in, request real tokens or call any API. Maya, her calendar, the company holidays, the Holiday API and the custom permissions (`Gateway.Invoke`, `Agent.Invoke`, `Holidays.Read.All`) are fictional. Microsoft, Entra and Microsoft Graph are referenced only to explain their documented protocols — see the [primary sources](docs/guide.md#primary-sources).
