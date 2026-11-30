# Follow the token

An end-to-end guide to Microsoft Entra on-behalf-of (OBO) and app-only access.

> “Which morning is free next week, taking company holidays into account?” — Maya

To answer Maya’s question, the agent needs two kinds of authority. It reads her calendar on her behalf and looks up the office holidays using its own application permission. All calendar entries, company holidays and custom API permissions in this example are fictional.

## Purpose and scope

This guide is for people explaining how a user-facing app, a central gateway and an agent can each act under a different identity during one request. The teaching question at each hop is: **Who is calling, on whose behalf, for which API, and who decides whether the call is allowed?**

The scheduling example uses fictional data. The website simulates the sequence locally. It does not sign anyone in, request real tokens, read calendars or call external APIs. The guide follows one successful request and assumes the relevant identities, permissions, consent and policies are already configured.

## Why the request has two permission paths

Maya asks a single question, but the answer depends on two resources with different access rules. Her calendar is personal. The agent calls Microsoft Graph on her behalf, and Graph enforces both the delegated calendar scope and Maya’s own access. The holiday list is shared company data. The agent queries that service under an application role assigned to its own identity. The agent must still decide whether Maya may cause that operation, even though the holiday service receives an app-only token.

The gateway owns routing. It knows that the scheduling agent is the selected backend. It does not need to anticipate that the agent will choose Graph and the holiday service. This separation lets backend routes have their own audiences and permissions while the user app addresses a single gateway.

## How to read and present the sequence

Read downward for time and across for sender and receiver. Messages 1–6 bring Maya’s question to the agent. Messages 7–10 read her calendar. Messages 11–14 read company holidays. Messages 15–16 return the combined answer through the gateway.

In the interactive version, select an arrow to highlight its participants and read the explanation, or use **Next**, **Previous** and **Restart**. Select a participant to inspect its role. For messages carrying a token, **Inspect token** shows the issuer, audience, acting client, represented principal and permission. The numbered walkthrough below provides the same information in a plain Markdown reader. [Interactive sequence diagram](https://larswillrich.github.io/follow-the-token/)

## Sequence diagram

Read from top to bottom. Each vertical line belongs to one participant. Solid arrows show requests and dashed arrows show replies. The numbers match the walkthrough below.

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

## Message walkthrough

1. **User app → Entra · Sign in and request gateway access.** Maya signs in through the user app. The app requests delegated access to the gateway. This arrow summarizes the interactive sign-in flow.

2. **Entra → User app · Issue delegated A for the gateway.** Entra issues the app a signed access token for the gateway, carrying Maya’s user context.

3. **User app → Gateway · Submit the question with A.** Gateway middleware validates A and checks Gateway.Invoke and Maya’s access to the scheduling route. The gateway selects the agent backend.

4. **Gateway → Entra · Authenticate gateway and exchange A for agent access.** The gateway authenticates with its own application identity and submits A as a user assertion. It requests delegated access to the agent API.

5. **Entra → Gateway · Issue delegated B for the agent API.** Entra evaluates the gateway credential, user assertion, configured delegated permissions, consent and policy. The audience of B is the blueprint client ID in this hosted multi-instance model.

6. **Gateway → Agent API · Invoke the scheduling agent with B.** The gateway forwards the question with B. Agent middleware validates B, requires Agent.Invoke and authorizes which tools Maya may trigger. The agent chooses the calendar and holiday services.

7. **Agent API → Entra · Authenticate agent and exchange B for Graph access.** The agent authenticates as its Agent Identity and supplies B as Maya’s user assertion. It requests previously consented calendar access to Graph. The blueprint credential and child-bound intermediate token are explained in Field notes.

8. **Entra → Agent API · Issue delegated C for Microsoft Graph.** Entra issues a delegated Graph token to the agent under the configured calendar scopes, consent and policies. Maya remains the represented user.

9. **Agent API → Graph · Read Maya’s calendar with C.** The agent calls Microsoft Graph. Graph validates C, checks Calendars.Read and enforces Maya’s access to the requested calendar.

10. **Graph → Agent API · Tuesday and Wednesday mornings are open.** Graph returns two open mornings from the fictional calendar, Tuesday and Wednesday.

11. **Agent API → Entra · Request holiday access as the agent.** The agent uses its own client authentication to request app-only access to the holiday API. This client credentials request contains no user assertion.

12. **Entra → Agent API · Issue app-only D for the holiday API.** Entra issues D for the holiday service using the agent’s explicitly assigned application permission. The agent is both actor and subject.

13. **Agent API → Holiday API · Read company holidays with D.** The holiday API validates D, requires Holidays.Read.All and applies its business rules. The agent has already checked whether Maya may trigger this lookup.

14. **Holiday API → Agent API · Tuesday is a company holiday.** The holiday service returns Tuesday as a company holiday for Maya’s office. The agent removes Tuesday from the two available mornings.

15. **Agent API → Gateway · Return Wednesday morning.** The agent tells the gateway that Wednesday morning is free. The response contains the combined result of the delegated and app-only lookups.

16. **Gateway → User app · Display the answer to Maya.** The gateway returns the result to the app. Maya sees “Wednesday morning is free.” The downstream access tokens stay with their callers.

## Token reference

Microsoft Entra ID issues all four access tokens. An audience identifies the API that accepts the token. A, B and C each carry issuer-confirmed context for Maya and their own target audience. The gateway keeps A upstream. The agent receives B and uses it to request C. D represents the agent itself.

| Token | Access | Acting client | Represented principal | Audience | Permission |
|---|---|---|---|---|---|
| A | Delegated | User app | Maya | Gateway API | `Gateway.Invoke` |
| B | Delegated | Gateway | Maya | Agent API · blueprint client ID | `Agent.Invoke` |
| C | Delegated | Agent Identity | Maya | Microsoft Graph | `Calendars.Read` |
| D | App-only | Agent Identity | Agent Identity | Holiday API | `Holidays.Read.All` |

### What survives an exchange?

Across A, B and C, Maya remains the represented user. The acting client, target API and permitted operation can change at each hop. An API can rely on the user context after validating the signed token intended for it. Attaching Maya’s name to an app-only request would supply no issuer-confirmed evidence of delegation.

In messages 4–6, the gateway first talks to Entra to obtain B, then presents B to the agent as a bearer token. In messages 7–9, the agent repeats that pattern using B as its user assertion to obtain C for Graph. Entra issues each downstream token under the applicable permissions and policy. An upstream scope for one API does not grant arbitrary rights at the next API.

## Participants

- **User app.** Maya asks a scheduling question in this fictional app. The app signs her in with Entra and presents a delegated access token to the gateway.

- **Gateway.** One public entry point routes requests to independently authorized backends. It authenticates with its own application identity when requesting a downstream token.

- **Entra.** Microsoft Entra ID authenticates principals, evaluates applicable policies and issues access tokens for a particular audience.

- **Agent API.** The scheduling backend validates the incoming request, selects tools and enforces which operations Maya may trigger. In the hosted multi-instance example, its inbound audience is the blueprint client ID.

- **Graph.** Microsoft Graph serves Maya’s calendar according to her access and the delegated calendar permission.

- **Holiday API.** A fictional, Entra-protected business-data service returns company holiday dates to applications assigned its read role.

## Field notes

### What does each receiving API validate?

API middleware verifies the signature with trusted Entra public keys, the issuer and tenant, the intended audience, and the validity period. It then checks delegated scopes or application roles and business authorization. The language model does not perform these checks. Signature verification uses public keys. A confidential backend uses its own credential to acquire tokens. An ordinary bearer API call over TLS needs no additional private-key proof.

### How does the Agent Identity blueprint fit in?

An Agent Identity is a special Entra service principal representing the acting agent and its permissions in policy and audit. It adds no server hop. The blueprint supplies protocol configuration and credentials. For hosted multi-instance OBO, B must target the blueprint client ID. The blueprint authenticates and obtains an intermediate token bound to the selected child. The child presents that token as its client assertion and B as its user assertion to request C. To request D, the child uses its client assertion without B. In this hosted OBO model, configure inheritable delegated permissions and admin consent on the blueprint. A single-instance agent shares the blueprint client ID and authenticates directly without that intermediate step.

#### Detail view of the multi-instance exchange

This expands the token acquisition in messages 7–8 and 11–12. Both lifelines are existing participants. The agent runtime makes the requests, first authenticating its blueprint and then acting as the selected child identity. T1 is an intermediate client assertion. A–D are resource access tokens.

```mermaid
sequenceDiagram
    participant Agent as Agent runtime
    participant Entra as Microsoft Entra ID
    Agent->>Entra: Authenticate blueprint and identify the child agent
    Entra-->>Agent: Return child-bound intermediate token T1
    alt Calendar lookup for Maya
        Agent->>Entra: OBO with T1 as client assertion and B as user assertion
        Entra-->>Agent: Return delegated C for Graph
    else Holiday lookup as the agent
        Agent->>Entra: Client credentials with T1 as client assertion
        Entra-->>Agent: Return app-only D for the holiday API
    end
```

Each token request takes the branch for its target. The scheduling example uses both branches in succession. In the calendar branch, B has the blueprint client ID as its audience, while T1 identifies the child for client authentication. In the holiday branch, the assigned application role authorizes the child to read shared holiday data. [Hosted agent OBO](https://learn.microsoft.com/en-us/entra/agent-id/agent-on-behalf-of-oauth-flow) · [Agent app-only flow](https://learn.microsoft.com/en-us/entra/agent-id/agent-autonomous-app-oauth-flow)

### When does the gateway need an exchange?

Here one external audience serves independently protected backends. An exchange gives each backend a token for its own audience and permissions, at the cost of another confidential client, consent configuration and token acquisition. A pass-through gateway can forward an existing token when it already targets the backend or a shared logical API. The gateway needs to know only the selected backend. The agent chooses its own downstream tools.

### Can an access token be used again?

Yes. Access tokens have limited lifetimes and can authorize multiple matching calls while valid. A token library can reuse a cached token for the same user or application, audience and permissions when appropriate. The tour shows logical acquisition steps. A cache hit can avoid a trip to Entra.

### How do JWT, bearer and OBO relate?

JWT stands for JSON Web Token. RFC 7519 defines the format. Signing protects integrity and authenticity, while encryption protects confidentiality. Bearer (RFC 6750) describes how possession authorizes presentation. RFC 7523 defines JWT assertions for OAuth grants and client authentication, without universally requiring client authentication for every grant. Entra OBO uses the JWT-bearer grant with requested_token_use=on_behalf_of, a user assertion for the requesting middle tier and confidential client authentication. RFC 8693 specifies a separate OAuth token exchange protocol.

### Is Agent Identity required?

A classic registered application and its service principal can also use OBO and client credentials and can be managed individually. Agent ID adds agent classification, blueprint-based instance identities, targeted policies, audit, sponsorship and lifecycle management. API access still depends on permissions, consent and authorization.

## Primary sources

- [Gateway authorization patterns](https://learn.microsoft.com/en-us/azure/api-management/authentication-authorization-overview)
- [Microsoft Entra OBO](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)
- [Hosted agent OBO](https://learn.microsoft.com/en-us/entra/agent-id/agent-on-behalf-of-oauth-flow)
- [Agent app-only flow](https://learn.microsoft.com/en-us/entra/agent-id/agent-autonomous-app-oauth-flow)
- [Agent service principals](https://learn.microsoft.com/en-us/entra/agent-id/agent-service-principals)
- [Access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
- [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)
- [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750.html)
- [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523.html)
- [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html)
