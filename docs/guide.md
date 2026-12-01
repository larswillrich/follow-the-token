# Follow the token

An end-to-end guide to gateway pass-through, Microsoft Entra on-behalf-of (OBO) at the agent, and app-only access.

> “Which morning is free next week, taking company holidays into account?” — Maya

To answer Maya’s question, the agent needs two kinds of authority. It reads her calendar on her behalf and looks up the office holidays using its own application permission. All calendar entries, company holidays and custom API permissions in this example are fictional.

## Purpose and scope

This guide is for people explaining how a user-facing app, a central gateway and an agent can each act under a different identity during one request. The teaching question at each hop is: **Who is calling, on whose behalf, for which API, and who decides whether the call is allowed?**

The scheduling example uses fictional data. The website simulates the sequence locally. It does not sign anyone in, request real tokens, read calendars or call external APIs. The example follows one successful request and assumes the identities, permissions, consent and policies are already configured. The app knows the scheduling API’s delegated scope and calls its route at the central gateway. The gateway validates the token for that route, enforces policy and forwards the original token to the agent. The only delegated OBO exchange in this flow takes place at the agent, for Microsoft Graph.

## Why the request has two permission paths

Maya asks a single question, but the answer depends on two resources with different access rules. Her calendar is personal. The agent calls Microsoft Graph on her behalf, and Graph enforces both the delegated calendar scope and Maya’s own access. The holiday list is shared company data. The agent queries that service under an application role assigned to its own identity. The agent must still decide whether Maya may cause that operation, even though the holiday service receives an app-only token.

The gateway owns routing. It knows that the scheduling agent is the selected backend. It does not need to anticipate that the agent will choose Graph and the holiday service. This separation lets backend routes have their own audiences and permissions while the user app addresses a single gateway.

## How to read and present the sequence

Read downward for time and across for sender and receiver. Messages 1–4 deliver Maya’s request to the agent, 5–8 read her calendar, 9–12 read the holiday schedule, and 13–14 return the answer. The token labels B (agent), C (Graph) and D (holidays) retain their resource meanings from the earlier design. The gateway-specific token A is no longer needed.

In the interactive version, select an arrow to highlight its participants and read the explanation, or use **Next**, **Back** and **Restart**. Select a participant to inspect its role. **Tokens** shows the three access tokens as illustrative decoded JWTs; **Field notes** holds the deeper explanations. The numbered walkthrough below provides the same information in a plain Markdown reader. [Interactive sequence diagram](https://larswillrich.github.io/follow-the-token/)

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

## Message walkthrough

1. **User app → Entra · Request agent access.** Maya signs in. The app requests the scheduling API’s delegated scope. It can use the gateway URL without knowing the backend’s network address.

2. **Entra → User app · Issue B.** B represents Maya, identifies the user app as the client and targets the scheduling API. For this hosted multi-instance agent, its audience is the blueprint client ID.

3. **User app → Gateway · Submit the question with B.** The gateway validates B against the configured audience for the scheduling route, checks the tenant and required scope, and applies its inbound policies. A denial ends the request here. It records the policy outcome using the audit fields described below.

4. **Gateway → Agent API · Forward the original B.** On approval, the gateway sends the question and the same bearer token through the protected backend connection. The agent validates B, requires `Agent.Invoke` and checks whether Maya may trigger the calendar and holiday lookups. The gateway’s transport identity, if used, is separate from the user app identified in B.

5. **Agent API → Entra · Authenticate agent and exchange B for Graph access.** The agent authenticates as its Agent Identity and supplies B as Maya’s user assertion. It requests previously consented calendar access to Graph. The blueprint credential and child-bound intermediate token are explained in Field notes.

6. **Entra → Agent API · Issue delegated C for Microsoft Graph.** Entra issues a delegated Graph token to the agent under the configured calendar scopes, consent and policies. Maya remains the represented user.

7. **Agent API → Graph · Read Maya’s calendar with C.** The agent calls Microsoft Graph. Graph validates C, checks Calendars.Read and enforces Maya’s access to the requested calendar.

8. **Graph → Agent API · Tuesday and Wednesday mornings are open.** Graph returns two open mornings from the fictional calendar, Tuesday and Wednesday.

9. **Agent API → Entra · Request holiday access as the agent.** The agent uses its own client authentication to request app-only access to the holiday API. This client credentials request contains no user assertion.

10. **Entra → Agent API · Issue app-only D for the holiday API.** Entra issues D for the holiday service using the agent’s explicitly assigned application permission. The agent is both actor and subject.

11. **Agent API → Holiday API · Read company holidays with D.** The holiday API validates D, requires Holidays.Read.All and applies its business rules. The agent has already checked whether Maya may trigger this lookup.

12. **Holiday API → Agent API · Tuesday is a company holiday.** The holiday service returns Tuesday as a company holiday for Maya’s office. The agent removes Tuesday from the two available mornings.

13. **Agent API → Gateway · Return Wednesday morning.** The agent tells the gateway that Wednesday morning is free. The response contains the combined result of the delegated and app-only lookups.

14. **Gateway → User app · Display the answer to Maya.** The gateway returns the result to the app. Maya sees “Wednesday morning is free.” The downstream access tokens stay with their callers.

## Token reference

Microsoft Entra ID issues three resource access tokens in this example. The audience identifies the intended API. B and C carry issuer-confirmed context for Maya. D represents the agent.

| Token | Access | Client that obtained it | Represented principal | Audience | Permission |
|---|---|---|---|---|---|
| B | Delegated | User app | Maya | Agent API · blueprint client ID | `Agent.Invoke` |
| C | Delegated | Agent Identity | Maya | Microsoft Graph | `Calendars.Read` |
| D | App-only | Agent Identity | Agent Identity | Holiday API | `Holidays.Read.All` |

Forwarding B preserves its issuer, audience, client, subject, scopes and expiry. The gateway’s decision to allow the request does not add claims or permissions. During the B-to-C exchange, the agent authenticates to Entra as the requesting client. Entra issues C under the applicable delegated permissions, consent and policy. Graph enforces Maya’s calendar access. A username attached to an app-only request would provide no issuer-confirmed evidence of delegation.

## Where policies and privacy checks run

| Decision or control | Enforcement in this example |
|---|---|
| May this caller use the scheduling route? | The gateway binds each route to its expected backend audience and required scope. Before forwarding, it checks the token signature, issuer, tenant, lifetime, audience and delegated scope. It also enforces any configured caller restrictions, request-size limits and rate limits. |
| What goes into the gateway audit trail? | Record an allow or deny decision with a timestamp, route, policy or reason code, and correlation ID. Exclude bearer tokens, prompts, raw calendar data and response bodies from routine logs. Apply the same exclusions to diagnostic traces. Use the correlation ID to connect gateway decisions with tool-level audit events at the agent. |
| What data may enter or leave through the gateway? | Apply configured input validation on the request and output checks on the returning answer. The gateway sees only traffic routed through it. It cannot inspect the agent’s direct request to Graph or the raw calendar response. |
| May Maya trigger this tool, and how much data may the agent retrieve? | The agent authorizes the operation before using either tool and limits the calendar query to the dates and fields needed. Graph enforces Maya’s resource access and the delegated permission. The holiday API checks the agent’s application role and its own business rules. |

**Make the gateway mandatory.** The app holds a token valid at the agent. If it can reach the agent directly with that token, a direct request can bypass the gateway’s checks and audit trail. Restrict backend ingress to the gateway, for example using private networking with explicit network access rules, or require mutual TLS at the agent with an authorized gateway certificate. The agent still validates B on every request. [API Management policies](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) · [Private backend connectivity](https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts)

## Participants

- **User app.** Maya asks a scheduling question in this fictional app. The app signs her in with Entra and presents a delegated access token to the gateway.

- **Gateway.** One public entry point routes requests to independently authorized backends. It applies the selected route’s policies, records its decision and forwards the backend-audience token unchanged.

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

This expands the token acquisition in messages 5–6 and 9–10. Both lifelines are existing participants. The agent runtime makes the requests, first authenticating its blueprint and then acting as the selected child identity. T1 is an intermediate client assertion. B, C and D are resource access tokens.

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

The current design uses one public gateway URL and a distinct audience for each independently protected API. A client requesting agent access obtains B directly. Microsoft documents this transparent-proxy pattern and supports gateway-side token validation. Multiple backends, audit logging and central policies can all coexist with pass-through. [API Management authorization scenarios](https://learn.microsoft.com/en-us/azure/api-management/authentication-authorization-overview#oauth-20-authorization-scenarios-in-api-management)

Gateway OBO is an alternative if clients should request one gateway audience and the gateway must call a separately protected backend on the user’s behalf. In that design the gateway validates its inbound token, authenticates to Entra and requests a delegated token for the selected backend. This adds client credentials, delegated permission configuration and token acquisition at the gateway. A resource API must reject a token intended for a different audience. [OAuth Security Best Current Practice, section 2.3](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.3) · [Microsoft Entra OBO](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)

### Can an access token be used again?

Yes. Access tokens have limited lifetimes and can authorize multiple matching calls while valid. A token library can reuse a cached token for the same user or application, audience and permissions when appropriate. The diagram shows logical acquisition steps. A cache hit can avoid a trip to Entra.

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
