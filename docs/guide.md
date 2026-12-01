# Follow the token

An end-to-end guide to gateway pass-through, Microsoft Entra on-behalf-of (OBO) at the agent, app-only access, an MCP tool server and agent-to-agent (A2A) delegation.

> “Which morning is free next week, taking company holidays into account? Please book a quiet room for it.” — Maya

To answer Maya’s request, the agent needs several kinds of authority. It reads her calendar on her behalf, looks up the office holidays using its own application permission, searches for a room through an MCP tool server in Maya’s name, and hands the booking to a second agent. All calendar entries, holidays, rooms, agents and custom API permissions in this example are fictional.

## Purpose and scope

This guide is for people explaining how a user-facing app, a central gateway and an agent can each act under a different identity during one request. The teaching question at each hop is: **Who is calling, on whose behalf, for which API, and who decides whether the call is allowed?**

The scheduling example uses fictional data. The website simulates the sequence locally. It does not sign anyone in, request real tokens, read calendars or call external APIs. The example follows one successful request and assumes the identities, permissions, consent and policies are already configured. Maya operates the user app, a confidential client application with its own credential. The app knows the scheduling API’s delegated scope and calls its route at the central gateway. The gateway validates the token for that route, enforces policy and forwards the original token to the agent. All delegated OBO exchanges take place at the agent: for Microsoft Graph, for the MCP server and for the facilities agent.

## Why the request has several permission paths

Maya asks a single question, but the answer depends on resources with different access rules. Her calendar is personal. The agent calls Microsoft Graph on her behalf, and Graph enforces both the delegated calendar scope and Maya’s own access. The holiday list is shared company data. The agent queries that service under an application role assigned to its own identity. The agent must still decide whether Maya may cause that operation, even though the holiday service receives an app-only token. The room search runs through an MCP server — a tool server that is an OAuth resource server in its own right — so the agent obtains a delegated token for that server. The booking is delegated to another agent over A2A; that agent receives its own delegated token and sees both Maya and the calling agent.

The gateway owns routing. It knows that the scheduling agent is the selected backend. It does not need to anticipate that the agent will choose Graph and the holiday service. This separation lets backend routes have their own audiences and permissions while the user app addresses a single gateway.

## How to read and present the sequence

Read downward for time and across for sender and receiver. Messages 1–6 take Maya’s request from her to the agent, 7–10 read her calendar, 11–14 read the holiday schedule, 15–18 search a room through the MCP server, 19–22 delegate the booking to the facilities agent, and 23–25 return the answer to Maya. The token labels B (agent), C (Graph), D (holidays), E (MCP server) and F (facilities agent) name their resources. The gateway-specific token A is no longer needed.

In the interactive version, select an arrow to highlight its participants and read the explanation, or use **Next**, **Back** and **Restart**. Select a participant to inspect its role. **Tokens** shows the three access tokens as illustrative decoded JWTs; **Field notes** holds the deeper explanations. The numbered walkthrough below provides the same information in a plain Markdown reader. [Interactive sequence diagram](https://larswillrich.github.io/follow-the-token/)

## Sequence diagram

Read from top to bottom. Each vertical line belongs to one participant. Solid arrows show requests and dashed arrows show replies. The numbers match the walkthrough below.

```mermaid
sequenceDiagram
    autonumber
    actor Maya as Maya
    participant App as User app
    participant Gateway as Gateway
    participant Entra as Entra
    participant Agent as Agent API
    participant Graph as Graph
    participant Holiday as Holiday API
    participant MCP as Rooms MCP server
    participant Fac as Facilities agent
    Maya->>App: Ask for a free morning and a quiet room
    App->>Entra: Redirect Maya to sign in for agent access
    Maya->>Entra: Authenticate and consent
    Entra-->>App: Issue delegated B for the agent API (code redeemed with app credential)
    App->>Gateway: Submit question with B on the scheduling route
    Note over Gateway: Validate B for this route, enforce policy and audit decision
    Gateway->>Agent: Forward question with the same B
    Note over Agent: Validate B and authorize Maya's requested operations
    Agent->>Entra: Authenticate agent and exchange B for Graph access
    Entra-->>Agent: Issue delegated C for Microsoft Graph
    Agent->>Graph: Read Maya’s calendar with C
    Graph-->>Agent: Tuesday and Wednesday mornings are open
    Agent->>Entra: Request holiday access as the agent
    Entra-->>Agent: Issue app-only D for the holiday API
    Agent->>Holiday: Read company holidays with D
    Holiday-->>Agent: Tuesday is a company holiday
    Agent->>Entra: Exchange B for access to the Rooms MCP server
    Entra-->>Agent: Issue delegated E for the MCP server
    Agent->>MCP: Call tool find_rooms with E
    MCP-->>Agent: Room Eifel is free on Wednesday morning
    Agent->>Entra: Exchange B for access to the facilities agent
    Entra-->>Agent: Issue delegated F for the facilities agent
    Agent->>Fac: A2A task "book room Eifel for Maya" with F
    Fac-->>Agent: Booking confirmed
    Agent-->>Gateway: Return Wednesday morning, room Eifel booked
    Gateway-->>App: Pass the answer back
    App-->>Maya: Display the answer
```

## Message walkthrough

1. **Maya → User app · Ask the question.** Maya types her request into the scheduling application she operates.

2. **User app → Entra · Redirect Maya to sign in.** The app sends Maya’s browser to Entra with an authorization request for the scheduling API’s delegated scope. It can use the gateway URL without knowing the backend’s network address.

3. **Maya → Entra · Authenticate and consent.** Maya signs in at Entra — credentials, MFA, Conditional Access — and consents where required. Her credentials never reach the app, the gateway or any agent.

4. **Entra → User app · Issue B.** The app redeems the authorization code with its own client credential. B represents Maya, identifies the user app as the client and targets the scheduling API. For this hosted multi-instance agent, its audience is the blueprint client ID.

5. **User app → Gateway · Submit the question with B.** The gateway validates B against the configured audience for the scheduling route, checks the tenant and required scope, and applies its inbound policies. A denial ends the request here. It records the policy outcome using the audit fields described below.

6. **Gateway → Agent API · Forward the original B.** On approval, the gateway sends the question and the same bearer token through the protected backend connection. The agent validates B, requires `Agent.Invoke` and checks whether Maya may trigger the calendar, holiday, room-search and booking steps. The gateway’s transport identity, if used, is separate from the user app identified in B.

7. **Agent API → Entra · Authenticate agent and exchange B for Graph access.** The agent authenticates as its Agent Identity and supplies B as Maya’s user assertion. It requests previously consented calendar access to Graph. The blueprint credential and child-bound intermediate token are explained in Field notes.

8. **Entra → Agent API · Issue delegated C for Microsoft Graph.** Entra issues a delegated Graph token to the agent under the configured calendar scopes, consent and policies. Maya remains the represented user.

9. **Agent API → Graph · Read Maya’s calendar with C.** The agent calls Microsoft Graph. Graph validates C, checks Calendars.Read and enforces Maya’s access to the requested calendar.

10. **Graph → Agent API · Tuesday and Wednesday mornings are open.** Graph returns two open mornings from the fictional calendar, Tuesday and Wednesday.

11. **Agent API → Entra · Request holiday access as the agent.** The agent uses its own client authentication to request app-only access to the holiday API. This client credentials request contains no user assertion.

12. **Entra → Agent API · Issue app-only D for the holiday API.** Entra issues D for the holiday service using the agent’s explicitly assigned application permission. The agent is both actor and subject.

13. **Agent API → Holiday API · Read company holidays with D.** The holiday API validates D, requires Holidays.Read.All and applies its business rules. The agent has already checked whether Maya may trigger this lookup.

14. **Holiday API → Agent API · Tuesday is a company holiday.** The agent removes Tuesday; Wednesday morning remains.

15. **Agent API → Entra · Exchange B for access to the Rooms MCP server.** To search rooms in Maya’s name, the agent runs a second OBO exchange with the MCP server as the target resource. The MCP authorization specification requires the token to be requested for exactly this server (RFC 8707 resource indicator; in Entra, the server’s scope).

16. **Entra → Agent API · Issue delegated E for the MCP server.** E represents Maya, names the Agent Identity as the client and targets the Rooms MCP server.

17. **Agent API → Rooms MCP server · Call the tool `find_rooms` with E.** The agent acts as MCP client and sends a `tools/call` request over HTTP with E as bearer token. The MCP server validates that E was issued for it, checks `Rooms.Read` and applies Maya’s site and room permissions. It must not pass E through; for its own backend it acquires a separate token.

18. **Rooms MCP server → Agent API · Room Eifel is free.** The tool result lists a quiet room, Eifel, as free on Wednesday morning.

19. **Agent API → Entra · Exchange B for access to the facilities agent.** Booking belongs to another agent with its own Agent Identity and blueprint. The scheduling agent runs a third OBO exchange for the facilities agent’s audience.

20. **Entra → Agent API · Issue delegated F for the facilities agent.** F represents Maya and names the scheduling agent’s identity as the client.

21. **Agent API → Facilities agent · Delegate the booking over A2A with F.** The scheduling agent sends an A2A task (`SendMessage`) with F in the HTTP Authorization header. The facilities agent declared this security scheme in its Agent Card. It validates F, authorizes the calling agent and checks that the room may be booked for Maya.

22. **Facilities agent → Agent API · Booking confirmed.** For its own downstream calls — the booking system — the facilities agent obtains its own tokens. F is not forwarded.

23. **Agent API → Gateway · Return the answer.** Wednesday morning is free and room Eifel is booked. The gateway can run its configured output checks.

24. **Gateway → User app · Pass the answer back.** The downstream access tokens C, D, E and F stay with the agent.

25. **User app → Maya · Display the answer.** Maya sees “Wednesday morning is free — room Eifel is booked.”

## Token reference

Microsoft Entra ID issues five resource access tokens in this example. The audience identifies the intended API or agent. B, C, E and F carry issuer-confirmed context for Maya. D represents the agent.

| Token | Access | Client that obtained it | Represented principal | Audience | Permission |
|---|---|---|---|---|---|
| B | Delegated | User app | Maya | Agent API · blueprint client ID | `Agent.Invoke` |
| C | Delegated | Agent Identity | Maya | Microsoft Graph | `Calendars.Read` |
| D | App-only | Agent Identity | Agent Identity | Holiday API | `Holidays.Read.All` |
| E | Delegated | Agent Identity | Maya | Rooms MCP server | `Rooms.Read` |
| F | Delegated | Agent Identity (scheduling) | Maya | Facilities agent · blueprint client ID | `Agent.Invoke` |

Forwarding B preserves its issuer, audience, client, subject, scopes and expiry. The gateway’s decision to allow the request does not add claims or permissions. During the B-to-C exchange, the agent authenticates to Entra as the requesting client. Entra issues C under the applicable delegated permissions, consent and policy. Graph enforces Maya’s calendar access. A username attached to an app-only request would provide no issuer-confirmed evidence of delegation.

## Where policies and privacy checks run

| Decision or control | Enforcement in this example |
|---|---|
| May this caller use the scheduling route? | The gateway binds each route to its expected backend audience and required scope. Before forwarding, it checks the token signature, issuer, tenant, lifetime, audience and delegated scope. It also enforces any configured caller restrictions, request-size limits and rate limits. |
| What goes into the gateway audit trail? | Record an allow or deny decision with a timestamp, route, policy or reason code, and correlation ID. Exclude bearer tokens, prompts, raw calendar data and response bodies from routine logs. Apply the same exclusions to diagnostic traces. Use the correlation ID to connect gateway decisions with tool-level audit events at the agent. |
| What data may enter or leave through the gateway? | Apply configured input validation on the request and output checks on the returning answer. The gateway sees only traffic routed through it. It cannot inspect the agent’s direct request to Graph or the raw calendar response. |
| May the MCP server accept this token, and may it reuse it? | The MCP server accepts only tokens issued for itself and rejects all others. It never forwards E; for its own backend it acts as an OAuth client with a separate token. |
| May this agent ask the facilities agent to act for Maya? | The facilities agent validates F and authorizes both identities in it: the calling agent (client) and Maya (subject). Its own downstream calls use its own tokens. |
| May Maya trigger this tool, and how much data may the agent retrieve? | The agent authorizes the operation before using either tool and limits the calendar query to the dates and fields needed. Graph enforces Maya’s resource access and the delegated permission. The holiday API checks the agent’s application role and its own business rules. |

**Make the gateway mandatory.** The app holds a token valid at the agent. If it can reach the agent directly with that token, a direct request can bypass the gateway’s checks and audit trail. Restrict backend ingress to the gateway, for example using private networking with explicit network access rules, or require mutual TLS at the agent with an authorized gateway certificate. The agent still validates B on every request. [API Management policies](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) · [Private backend connectivity](https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts)

## Participants

- **Maya.** The human user. She operates the user app and authenticates herself at Entra; her credentials never reach the app or any agent.

- **User app.** The application Maya operates — here a backend web application acting as a confidential client with its own credential. It obtains the delegated token B for Maya and presents it to the gateway.

- **Gateway.** One public entry point routes requests to independently authorized backends. It applies the selected route’s policies, records its decision and forwards the backend-audience token unchanged.

- **Entra.** Microsoft Entra ID authenticates principals, evaluates applicable policies and issues access tokens for a particular audience.

- **Agent API.** The scheduling backend validates the incoming request, selects tools and enforces which operations Maya may trigger. In the hosted multi-instance example, its inbound audience is the blueprint client ID.

- **Graph.** Microsoft Graph serves Maya’s calendar according to her access and the delegated calendar permission.

- **Holiday API.** A fictional, Entra-protected business-data service returns company holiday dates to applications assigned its read role.

- **Rooms MCP server.** A fictional MCP server exposing a `find_rooms` tool over HTTP. It is an OAuth resource server, accepts only tokens issued for it and must not pass them through.

- **Facilities agent.** A second, fictional agent with its own Agent Identity. It accepts A2A tasks from other agents, publishes its security requirements in its Agent Card and books rooms.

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

### How does the MCP server fit in?

An MCP server that runs over HTTP is an OAuth resource server. The MCP authorization specification requires clients to request tokens for exactly that server (RFC 8707 resource indicators) and the server to validate that a token was issued for it. Clients discover the authorization server through the server’s Protected Resource Metadata (RFC 9728), announced in the `WWW-Authenticate` header of a 401 response. Token passthrough is forbidden: the MCP server must not forward the token it received. If it calls its own backend, it acts as an OAuth client and obtains a separate token. Local stdio servers take credentials from their environment instead. [MCP authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) · [MCP security best practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) · [Secure MCP servers with API Management](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers)

### What changes with agent-to-agent (A2A)?

The calling agent is a client, the remote agent a resource server — the same rules as for any API. The remote agent declares its security schemes in its Agent Card; credentials travel in HTTP headers, and requests with missing or invalid credentials are rejected. With a delegated token such as F, the receiving agent sees two identities: the user as subject and the calling agent as client, so it can decide both “may this agent ask?” and “may this be done for Maya?”. It must not forward F; for its own downstream calls it performs its own exchange, which keeps each hop separately auditable. [A2A protocol specification](https://a2a-protocol.org/latest/specification/)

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
- [MCP authorization (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [MCP security best practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices)
- [A2A protocol specification](https://a2a-protocol.org/latest/specification/)
- [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html)
- [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728.html)
