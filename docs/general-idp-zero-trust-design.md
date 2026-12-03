# Zero Trust Identity Platform

Architecture notes and problem and solution catalog.

One platform for authentication and authorization of external users (SSO), internal services and AI agents. Short-lived credentials everywhere, mTLS between workloads, Envoy sidecars for coarse enforcement and a Zanzibar-style store (SpiceDB) for fine-grained permissions.

**Contents**

1. [Scope and requirements](#1-scope-and-requirements)
2. [Architecture](#2-architecture)
3. [Where the authorization check runs](#3-where-the-authorization-check-runs)
4. [Zookies, ZedTokens and the new enemy problem](#4-zookies-zedtokens-and-the-new-enemy-problem)
5. [Tokens, sessions and revocation](#5-tokens-sessions-and-revocation)
6. [AI agents and delegation](#6-ai-agents-and-delegation)
7. [How the pieces work](#7-how-the-pieces-work)
8. [Problems and solutions](#8-problems-and-solutions)
9. [Open decisions](#9-open-decisions)
10. [Glossary](#10-glossary)
11. [Sources](#11-sources)

---

## 1. Scope and requirements

The platform authenticates callers, issues short-lived credentials and answers "may this subject do this action on this object" for every request, internal or external. No request is trusted because of where it came from.

**External users.** Humans signing in through SSO.

- OIDC authorization code flow with PKCE
- SAML for enterprise customers
- Browser or mobile clients

**Internal and machine callers.** Service to service and batch jobs, no human present.

- Workload identity (SPIFFE) and mTLS inside the mesh
- OAuth client credentials for external machines

**AI agents.** Act for a user or on their own, with unpredictable call patterns.

- Own workload identity
- Delegated, narrowed token when acting for a user

> **Core requirement.** No long-lived authorization. Every credential expires in minutes to hours, and every permission decision can be traced to a fresh enough view of the permission data.

| Caller | Credential | Typical lifetime | Renewal |
|---|---|---|---|
| External user | Access token (JWT) | 5 to 15 minutes | Refresh token grant, rotated on use |
| External user | Refresh token (opaque) | Hours to days, with idle and absolute limits | Rotation on every use, or sender-constrained with DPoP or mTLS (RFC 9700 requires one of the two for public clients) |
| Service in the mesh | SPIFFE X.509 SVID | 1 h (SPIRE default) to 24 h (Istio default) | Automatic, at about half of the lifetime |
| External machine | Client-credentials access token | 5 to 10 minutes | New grant, no refresh token |
| AI agent | Delegated token from token exchange | 2 to 5 minutes | New exchange per task or step |

Values are typical starting points. Tune them per risk class. Shorter lifetimes shrink the revocation window and raise load on the issuer. SPIRE and Istio both renew at half the lifetime; SPIRE's JWT-SVID default is 5 minutes.

**Hardest constraint.** An authorization decision on every hop, so decision latency, decision availability and revocation speed pull against each other. Every design choice below trades among these three.

**Non-goals for this page.** Product choice for the identity provider, UI flows, billing and tenant onboarding. The focus is the control and data path of identity and authorization.

---

## 2. Architecture

Requests enter through an ingress gateway, move between pods over mTLS, and are authorized in two layers: the Envoy sidecar for coarse service-level rules and the application for object-level checks against SpiceDB.

```mermaid
flowchart LR
  subgraph untrusted["Untrusted network"]
    U["External user<br/>browser, OIDC / SAML"]
    M["Machine client"]
    A["AI agent"]
  end
  GW["Ingress gateway<br/>TLS termination<br/>JWT check with cached JWKS<br/>in-memory deny list<br/>rate limit, WAF"]
  IDP["Identity provider<br/>OIDC and SAML SSO<br/>token and JWKS endpoints<br/>session and refresh store"]
  BUS["Revocation events<br/>Kafka or NATS"]
  CA["SPIRE and istiod CA<br/>issues and rotates SVIDs"]
  subgraph mesh["Service mesh (Istio): mTLS between all pods"]
    subgraph podA["Pod: orders"]
      EA["Envoy sidecar<br/>mTLS, coarse policy, ext_authz"]
      AA["Application<br/>object-level Check<br/>ZedToken per row"]
    end
    subgraph podB["Pod: payments"]
      EB["Envoy sidecar"]
      AB["Application<br/>ZedToken per row"]
    end
  end
  AZ["Authorization service<br/>ext_authz gRPC, optional OPA<br/>decision and audit log"]
  SP["SpiceDB cluster<br/>Zanzibar model, dispatch and cache"]
  DB[("Datastore<br/>Postgres or CockroachDB")]

  U --> GW
  M --> GW
  A --> GW
  GW <-.login, token, JWKS.-> IDP
  IDP -.revoke.-> BUS
  BUS -.push deny list.-> GW
  BUS -.to sidecars.-> mesh
  CA -.SVID certs.-> mesh
  GW -->|mTLS| EA
  EA -->|"mTLS + SPIFFE"| EB
  EA -->|ext_authz| AZ
  AZ -->|Check| SP
  AA -->|"Check + ZedToken"| SP
  AB -->|"Check + ZedToken"| SP
  SP --> DB
```

Each application keeps its own ZedToken next to its own data. SpiceDB is the single timeline of permission changes. Applications never synchronize with each other.

### What each component owns

| Component | Owns | Does not own |
|---|---|---|
| Ingress gateway | TLS termination, first authentication (JWT signature, expiry, audience), rate limits, deny-list lookup. In Istio, istiod fetches the JWKS (every 20 minutes by default) and pushes it into proxy config. | Object-level permissions |
| Identity provider | SSO (OIDC, SAML), login sessions, token issuance, refresh tokens, token exchange, JWKS, back-channel logout | Authorization of business objects |
| SPIRE / istiod | Workload attestation and short-lived SVID certificates for mTLS | User identity |
| Envoy sidecar | mTLS termination, service-level allow rules, ext_authz callout, telemetry | Knowledge of object IDs and content versions |
| Authorization service | Translates request attributes into a check, applies policy, writes decision logs. The OpenID AuthZEN Authorization API 1.0 (Final, 2026) standardises this request and response. | Relationship data |
| SpiceDB | Relationship graph, schema, check and lookup APIs, consistency tokens | Application content |
| Application | Object-level checks, storing the ZedToken with each content version | Identity proofing |
| Revocation bus | Fan-out of deny entries to gateways and sidecars | Source of truth for sessions (that is the IdP) |

### Trust boundaries

**Boundary 1: internet to edge.** Nothing is trusted. Users prove identity through SSO, machines through client authentication. The gateway validates the token before anything enters the mesh.

**Boundary 2: every pod hop.** Mesh traffic is mTLS with a SPIFFE ID per workload. Network location grants nothing. The sidecar enforces which service may call which.

**Boundary 3: application to data.** Object-level permission is checked in SpiceDB by the application that owns the content, using the token stored with that content.

---

## 3. Where the authorization check runs

Three placements were compared. The platform uses the hybrid.

| Option | Strength | Weakness | Effect at scale |
|---|---|---|---|
| 1. Sidecar only (ext_authz) | One enforcement point. No code change in services. Uniform. | Envoy sees path, method, headers and token, not the object or its content version. No zookie available. | Every request becomes a call to the authz service. Load and tail latency grow with all mesh traffic. |
| 2. Application only | Exact object, batched checks, list queries, zookie available. | Every team must do it right. One missed check is a hole. | Checks only where needed. Scales well. Hard to audit. |
| 3. Hybrid (chosen) | Platform enforces coarse rules. Apps enforce object rules with full context. | Policy lives in two places. | Most requests never leave the pod for coarse checks. Fine checks hit SpiceDB only where objects are involved. |

| Layer | Question it answers | Mechanism | Data needed |
|---|---|---|---|
| Gateway | Is the token valid and not revoked? | JWT validation, deny list | JWKS, deny entries |
| Sidecar, local | May service A call service B at all? | Istio AuthorizationPolicy on SPIFFE principal, method, path | Mesh config only |
| Sidecar, ext_authz | May this user use this route? (coarse) | CUSTOM policy to authz service, minimize-latency check. One CUSTOM provider per workload; set the timeout explicitly (Istio default 600 s). | User principal, route |
| Application | May this subject do this action on this object, as of the content version? | CheckPermission with at_least_as_fresh(stored ZedToken) | Object ID, stored ZedToken |

> **Gap in the middle.** A user-level check made in ext_authz has no zookie, so it runs at default consistency and may be a few seconds stale. Treat it as a first filter only. The application's zookie-backed check is the authoritative one for sensitive content.

---

## 4. Zookies, ZedTokens and the new enemy problem

Permission data is replicated and replicas lag. A permission check that is older than the content it guards can leak that content. Zanzibar calls the token that prevents this a zookie. SpiceDB calls it a ZedToken.

```mermaid
sequenceDiagram
  participant P as Permission service
  participant S as SpiceDB
  participant D as Document service
  participant B as Bob (browser)
  P->>S: 1 remove bob as viewer of doc:42
  S-->>P: 2 ZedToken revision 500
  D->>S: 3 Alice saves doc, get a token
  S-->>D: 4 ZedToken revision 502
  Note over D: 5 One transaction: store body and zedtoken 502
  B->>D: 6 GET /docs/42
  Note over D: 7 Load the row, read stored zedtoken 502
  D->>S: 8 Check bob view doc:42, at least revision 502
  S-->>D: 9 DENIED, sees removal at 500
  D-->>B: 10 403 Forbidden
  Note over S: A replica still at revision 498 would answer ALLOW. The stored token rules it out.
```

**Case 1: folder.** Alice removes Bob from a folder, then puts a secret document in it. A stale check still sees Bob as a member and shows him the new document.

**Case 2: document.** Alice removes Bob from a document's access list, then edits it with sensitive content. A stale check lets Bob read the new version.

**The rule.** A check must run against data at least as new as the content version it protects. The token stored with the content carries that minimum.

### What a ZedToken is, and is not

1. It is a point in time of the whole permission dataset, not a version of one object. Any SpiceDB response can return one.
2. It is a minimum, not an exact state. A check "at least as fresh as 500" may be answered at 500, 501 or later, never earlier.
3. Each application stores the latest token it received next to its own content. Nothing is stored centrally and applications never exchange tokens.
4. When content is saved again, overwrite the old token. A newer token already covers everything before it.
5. Write requests have no token field. They always apply to the latest state and return a new token (`written_at`). Use preconditions for read-modify-write.
6. The server chooses the consistency mode. With at_least_as_fresh, a token is only a lower bound, so even an old client-supplied token cannot make a check staler. The risk is letting a client pick at_exact_snapshot, which evaluates at an old revision. Keep the token server-side with the content.

#### Go: save content, keep the token

```go
w, err := spicedb.WriteRelationships(ctx, &v1.WriteRelationshipsRequest{
    Updates: updates,
})
token := w.WrittenAt.Token          // ZedToken for this moment

// same transaction as the content
tx.Exec(`UPDATE documents
         SET body = $1, zedtoken = $2, version = version + 1
         WHERE id = $3 AND version = $4`,
        body, token, id, ver)
```

#### Go: read content, check at least as fresh

```go
row := loadDocument(ctx, id)        // includes zedtoken

resp, err := spicedb.CheckPermission(ctx, &v1.CheckPermissionRequest{
    Consistency: &v1.Consistency{
        Requirement: &v1.Consistency_AtLeastAsFresh{
            AtLeastAsFresh: &v1.ZedToken{Token: row.ZedToken},
        },
    },
    Resource:   obj("document", id),
    Permission: "view",
    Subject:    subj("user", userID),
})
allowed := resp.Permissionship ==
    v1.CheckPermissionResponse_PERMISSIONSHIP_HAS_PERMISSION
```

### Consistency modes

| Mode | Meaning | Use for | Cost |
|---|---|---|---|
| minimize_latency | Any cached or nearby snapshot. Default for reads; writes always run fully consistent. Quantization defaults to 5 seconds, and real staleness can be a little more (10% max staleness, plus a follower-read delay on CockroachDB and Spanner). | Coarse filters in Envoy, list pages where staleness is acceptable | Lowest |
| at_least_as_fresh(token) | Never older than the token. Most checks still hit cache. | Reading content protected by the token stored with it | Low |
| at_exact_snapshot(token) | Exactly that revision, no newer. | Paging through lookup results so pages stay consistent | Low. A token older than the GC window fails (default 24 h; on CockroachDB the zone TTL, which can be much shorter). |
| fully_consistent | Latest revision, skips cache. | Refunds, door unlock, admin actions, anything right after a revocation | Highest. Loads the datastore. On CockroachDB it does not guarantee read-after-write; use a token there. |

> **Tokens protect content, not actions.** A token helps when there is content written after a permission change. An action such as "issue a refund" or "unlock a door" has no content to attach a token to. Use fully consistent checks for it, or publish the revocation token and use it as a per-user floor.

### Three worked examples

**Shared document.** Carol removes an intern at revision 500 through the sharing screen. Alice pastes salary data a minute later through the editor, which saves token 502. The intern opens the document. The editor checks "at least 502", which includes Carol's removal, so the answer is no. The two services never talked to each other.

**Payments dashboard.** A finance manager loses access to the refunds page. A large refund is posted and stored with its token. When the ex-manager refreshes, the check uses that token and denies. Older refunds are a different matter: a slightly stale check might still show those for a second or two. "Can this person issue a refund" should therefore be fully consistent.

**Smart building.** A tenant moves out and door access is revoked. Opening a door has no content to attach a token to, so tokens do not help. The door check must be fully consistent, or the revocation must push an immediate cache flush to the edge.

---

## 5. Tokens, sessions and revocation

Access tokens are stateless and checked everywhere. Refresh tokens are stateful and checked only at the identity provider. Revocation happens at that stateful point, plus a pushed deny list for speed.

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Gateway / Envoy
  participant I as Identity provider
  participant S as Session store
  C->>I: 1 login: authorization code + PKCE verifier
  I-->>C: 2 access JWT (5 min) + refresh token
  C->>G: 3 API call + access JWT
  Note over G: 4 Local checks, no network hop: signature (cached JWKS), exp, aud, in-memory deny list
  C->>I: 5 refresh_token grant (access token expired)
  I->>S: 6 atomic: mark old used, insert new
  S-->>I: 7 ok, or reuse detected
  I-->>C: 8 new access JWT + rotated refresh token
  Note over C,I: An old refresh token replayed: revoke the active refresh token, force a new login
```

> **What the standard and the product actually do.** RFC 9700 requires public-client refresh tokens to be rotated or sender-constrained (DPoP, mTLS). On reuse, the server revokes the active refresh token; "kill the family" is a design choice, not RFC wording. In Keycloak, rotation is off by default ("Revoke Refresh Token"), and reuse ends only that client's session. The SSO session and access tokens already issued survive.

### Revocation: windows and costs

| Mechanism | Exposure window | Cost | Notes |
|---|---|---|---|
| Short access token only | Up to the token lifetime (for example 5 min) | None | Simplest. Matches the "everything short" requirement. |
| Kill refresh token and session | Remaining access-token lifetime | One write at the IdP | User cannot renew. Combine with the others. |
| Pushed deny list at gateway and Envoy | Event propagation time, about a second | In-memory set per node, reliable event delivery | Entries expire with the token. Prefer "user X, reject tokens issued before T". |
| Introspection, no cache | About zero | One IdP call per request, IdP on the hot path | RFC 7662. Opaque tokens. |
| Introspection, cached | The cache TTL | Fewer calls | Brings a small window back. |
| Fully consistent SpiceDB check | Zero for permission changes | Datastore load | Does not stop a still-valid token from authenticating. |

> **A fired employee is stopped twice.** Their token stops working (session killed, deny entry pushed) and their permission checks return no (relationship removed, revocation token propagated as a per-user floor, sensitive actions fully consistent).

### Two state models compared

|  | A: stateless JWT access, stateful refresh | B: opaque access token, state on every request |
|---|---|---|
| State hops per API request | 0. Signature, expiry and deny list checked in process. | 2 (gateway to IdP, IdP to session store), less with a cache. |
| State hops per refresh | 1 IdP call and 1 datastore round trip, about once per token lifetime per session. | Not applicable. |
| Datastore load | About 7,000 ops/s for 2 million active sessions with 5 min tokens (2,000,000 / 300 s). | The full API rate, for example 50,000 ops/s. About 7 times more, and it grows with traffic. |
| Scales with | Users | Traffic |
| Revocation window | Deny-list propagation (seconds), or the token lifetime without a deny list | Zero, or the cache TTL |
| Availability | IdP outage only blocks new logins and refreshes | IdP outage blocks every request |
| Token leaks claims | Yes, readable by the holder | No |

> **Middle ground: phantom token.** External clients hold opaque tokens. The gateway introspects once, with a cache, and swaps the token for a short internal JWT. Services downstream never touch session state. This is a vendor pattern (Curity), not a standard. For browser apps the standard answer is a backend-for-frontend (RFC 10017, 2026).

### Sizing the refresh-token store

**Storage.** 10 million users with about 3 devices is 30 million session rows of a couple of hundred bytes each. That is single-digit gigabytes. Storage is not the problem.

**Traffic.** 2 million active sessions refreshing every 5 minutes is about 7,000 point lookups per second. A single atomic statement per refresh keeps it to one round trip.

**Design.** One row per device session with the current token hash and a rotation counter. Partition by user ID. Expire with absolute and idle TTLs. Keep sessions in the user's home region.

#### SQL: atomic rotation with reuse detection

```sql
UPDATE sessions
SET    prev_hash   = refresh_hash,
       refresh_hash = $new_hash,
       rotation     = rotation + 1,
       rotated_at   = now()
WHERE  id = $session_id
  AND  refresh_hash = $presented_hash
  AND  expires_at > now()
  AND  revoked = false
RETURNING user_id;

-- 0 rows: compare $presented_hash with prev_hash.
--   equal and rotated_at within the grace window -> retry, return the same new token
--   otherwise -> reuse detected, revoke the whole family
```

---

## 6. AI agents and delegation

An agent is a third kind of caller. It has its own identity and often acts for a user. The authorization decision must consider both.

```mermaid
flowchart LR
  U["User<br/>signs in through SSO<br/>access token, sub = user"]
  AG["AI agent<br/>own workload identity<br/>holds the user token"]
  EX["IdP token exchange<br/>RFC 8693<br/>may this agent act for this user?"]
  DT["Delegated token<br/>sub = user, act = agent<br/>narrow scope, 2 to 5 minutes"]
  TS["Tool service<br/>Envoy: mTLS + token<br/>app: SpiceDB check for user and for agent"]
  U --> AG --> EX --> DT --> TS
```

#### Token exchange request

```http
POST /oauth/token
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token=<user access token>
subject_token_type=urn:ietf:params:oauth:token-type:access_token
actor_token=<agent workload JWT>
actor_token_type=urn:ietf:params:oauth:token-type:jwt
audience=tool-service
scope=documents:read
```

#### Resulting claims

```json
{
  "iss": "https://idp.example.com",
  "sub": "user:alice",
  "act": { "sub": "spiffe://corp/ns/agents/sa/summarizer" },
  "aud": "tool-service",
  "scope": "documents:read",
  "iat": 1764770000,
  "exp": 1764770180,   // 3 minutes
  "jti": "b1f0c8e2-..."
}
```

> **Product and spec check.** Only the outermost `act` may be used for access control (RFC 8693). Keycloak 26.8 issues `act` only through its preview delegation feature: two feature flags, user consent, and an access token with no refresh token. Its GA token exchange keeps `sub` = user and emits no `act`. Agents that call tools over MCP follow the MCP authorization spec (2026-07-28), which requires RFC 9728 metadata and RFC 8707 resource indicators.

---

## 7. How the pieces work

Reference configuration for the main technologies. Values are examples.

**Istio and Envoy.**

- `PeerAuthentication` STRICT forces mTLS between sidecars.
- `RequestAuthentication` validates JWTs against a JWKS and sets the request principal. It rejects invalid tokens but allows requests with no token, so pair it with an ALLOW policy.
- `AuthorizationPolicy` actions: ALLOW, DENY, AUDIT, CUSTOM. CUSTOM delegates to an external provider through Envoy's ext_authz filter.
- Ambient mode (GA since 1.24) splits the work: ztunnel handles mTLS and L4 policy, waypoint proxies handle L7 policy. Without a waypoint, an L7-only DENY bound by selector is silently ignored.
- `istio.io/dry-run` is Alpha and works for ALLOW and DENY only.

**Envoy ext_authz.**

- The filter sends a gRPC or HTTP check request with source and destination identity, method, path and headers.
- The response allows, denies, or allows with headers added or removed.
- `context_extensions` pass per-route data, such as which route parameter is the object ID. They work only with the gRPC service, and Istio's API cannot set them (it needs an EnvoyFilter). With the HTTP provider, pass route data in headers.
- Envoy calls it `failure_mode_allow`. Istio calls it `failOpen`. Both default to false; keep it false for protected routes. Istio's default timeout is 600 s, so always set one.

**SPIFFE and SPIRE.**

- SPIFFE ID, for example `spiffe://corp/ns/orders/sa/orders`, is the workload name.
- SVID is the short-lived X.509 certificate or JWT that proves it.
- SPIRE attests a workload (for example through the Kubernetes service account token) before issuing an SVID. No static secrets.
- Istio's own CA is a simpler alternative inside one mesh.

**SpiceDB.**

- Schema defines object types, relations and permissions. Relationships are the data.
- APIs: CheckPermission, BulkCheckPermission, LookupResources, LookupSubjects, WriteRelationships, ReadRelationships, Watch.
- Datastores: PostgreSQL for one region, CockroachDB or Spanner for several; MySQL is not recommended. Revisions map to transaction IDs or timestamps.
- Requests are dispatched across nodes by consistent hashing so caches stay warm.
- Alternatives: OpenFGA (CNCF Incubating) offers only "minimize latency" or "higher consistency" and has no consistency token; Permify has one; Ory Keto's is not implemented.

#### Istio: strict mTLS, JWT at the gateway, service allow rule

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: istio-system }
spec:
  mtls: { mode: STRICT }
---
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata: { name: jwt, namespace: istio-system }
spec:
  selector: { matchLabels: { istio: ingressgateway } }
  jwtRules:
  - issuer: "https://idp.example.com"
    jwksUri: "https://idp.example.com/.well-known/jwks.json"
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: orders-callers, namespace: orders }
spec:
  selector: { matchLabels: { app: orders } }
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/gateway/sa/ingress
        - cluster.local/ns/checkout/sa/checkout
    to:
    - operation: { methods: ["GET","POST"], paths: ["/orders/*"] }
```

#### Istio: ext_authz provider and CUSTOM policy

```yaml
# mesh config
meshConfig:
  extensionProviders:
  - name: authz-service
    envoyExtAuthzGrpc:
      service: authz.platform.svc.cluster.local
      port: 9000
      timeout: 0.1s      # default is 600s
      failOpen: false

---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ext-authz
  namespace: orders
  # istio.io/dry-run does not apply to CUSTOM
spec:
  selector: { matchLabels: { app: orders } }
  action: CUSTOM
  provider: { name: authz-service }
  rules:
  - to:
    - operation: { paths: ["/orders/*"] }
```

#### SpiceDB schema

```
definition user {}
definition agent {}

definition group {
  relation member: user
}

definition folder {
  relation owner: user
  relation viewer: user | group#member
  permission view = viewer + owner
}

definition document {
  relation parent: folder
  relation owner: user
  relation viewer: user | group#member
  permission edit = owner
  permission view = viewer + owner + parent->view
}
```

#### Write with a precondition

```go
resp, err := client.WriteRelationships(ctx,
  &v1.WriteRelationshipsRequest{
    Updates: []*v1.RelationshipUpdate{{
      Operation:    v1.RelationshipUpdate_OPERATION_DELETE,
      Relationship: rel("document:42", "editor", "user:carol"),
    }},
    OptionalPreconditions: []*v1.Precondition{{
      Operation: v1.Precondition_OPERATION_MUST_MATCH,
      Filter: &v1.RelationshipFilter{
        ResourceType:     "document",
        OptionalResourceId: "42",
        OptionalRelation: "owner",
      },
    }},
  })
// precondition fails if no owner relationship exists:
// remove Carol only while the document still has an owner
token := resp.WrittenAt
```

---

## 8. Problems and solutions

Each entry names a problem the platform runs into, explains why it hurts and gives the solution. Grouped by topic. Entries marked extended go beyond what was discussed and cover related failure modes.

### Requirements and trust

#### P1. Credentials must be short-lived for every caller, but renewal adds load, latency and an issuer dependency

**Problem.** Users, services and agents all need credentials that are short-lived. Every expiry means renewal, which puts load and a hard availability dependency on the issuer. Authorization on every hop also adds latency.

**Solution.** Use tiered lifetimes (see the table in Scope): minutes for user and agent tokens, about an hour for workload certificates renewed at half life. Treat decision latency, decision availability and revocation speed as the three constraints, and design caching and failure modes around them.

#### P2. The identity provider goes down for a few minutes

**Problem.** Short lifetimes turn the IdP into a hard dependency. A long outage means every token and certificate eventually expires.

**Solution.**
- JWT validation is local with cached JWKS, so existing access tokens keep working until they expire. Only new logins, refreshes and token exchanges fail.
- Mesh traffic is unaffected because SVIDs come from SPIRE or istiod, not the IdP.
- Renew certificates at half life, so the tolerance is about half the lifetime.
- Run the IdP multi-AZ with a replicated session store. Serve JWKS with stale-if-error. Clients retry refresh with jittered backoff.

**Trade-off.** Shorter lifetimes mean less outage tolerance. Set the lifetime against your outage budget, per risk class.

#### P3. Network location grants implicit trust

**Problem.** Implicit trust from network location lets one compromised pod reach everything.

**Solution.**
- Internet to edge: SSO and token validation for users, client authentication for machines.
- Between pods: mTLS with a SPIFFE identity, enforced by Istio STRICT mode.
- Application to data: an object-level SpiceDB check by the owning application.
- Add Kubernetes NetworkPolicy as defense in depth, not as the control.

### Where checks run

#### P4. Sidecar-only checks are blind to objects, application-only checks depend on every team

**Problem.** Sidecar only is uniform but blind to objects and zookies. Application only is precise but depends on every team getting it right.

**Solution.** Hybrid. The sidecar enforces mTLS identity, token validity and which service may call which. The application enforces object-level checks with its stored token. See "Where the authorization check runs" for the comparison.

#### P5. Policy lives in two places in the hybrid model

**Problem.** Drift between Istio policy and SpiceDB rules, and gaps where each layer assumes the other covers a case.

**Solution.**
- State the split as a rule: Istio answers "which service may call which", SpiceDB answers "who may touch which object".
- Default deny in both layers.
- Generate Istio policies from a service catalog instead of writing them by hand.
- Roll out new ALLOW and DENY policies with the `istio.io/dry-run` annotation (Alpha) and compare decision logs. CUSTOM has no dry-run.
- Test the SpiceDB schema in CI with assertions and relationship fixtures.

#### P6. Envoy cannot identify the object a request targets

**Problem.** The object ID may be in the path, the body or only in the database. The sidecar also has no content version, so no zookie.

**Solution.**
- For clean routes such as `/docs/{id}`, tell the authz service which route matched so it can map it to a resource and run a coarse check: `context_extensions` with gRPC ext_authz (needs an EnvoyFilter in Istio), or a header with the HTTP provider.
- Do not parse request bodies in Envoy. Leave anything that needs the body or the content version to the application.

#### P7. ext_authz adds latency and an availability risk to every request *(extended)*

**Problem.** The authz service is on the hot path of all mesh traffic. Its tail latency shows on every hop and its outage can stop everything.

**Solution.**
- Enable CUSTOM only on routes that need it. Use local ALLOW rules for the rest.
- Short timeout (for example 100 ms; Istio's default is 600 s) and fail closed on protected routes.
- Run the authz service close to the pods (node-local or per-namespace), autoscaled, with a circuit breaker.
- Cache decisions briefly, keyed by principal and route. Use `minimize_latency` for these coarse checks.
- Use BulkCheckPermission when one request needs several checks.

**Trade-off.** Every cache adds staleness. Keep cached decisions for coarse questions only and keep object-level checks uncached or token-backed.

### Zanzibar and SpiceDB consistency

#### P8. A stale permission check leaks new content (the new enemy problem)

**Problem.** Permission checks and content changes can be evaluated out of order. Alice removes Bob, then adds secret content. If Bob's check hits a lagging replica that still lists him, he sees the new content.

**Solution.** Evaluate each check at a snapshot at least as new as the content. That is what the zookie provides. It does not require every check to be fully up to date.

#### P9. Reading the latest data is slow, reading any replica is unsafe

**Problem.** Always reading the latest data is slow and overloads the primary. Reading from any replica is fast but unsafe.

**Solution.**
- On content save, get a token (from the write or from a check) and store it with the content version.
- On read, send the stored token with the check. Zanzibar, or SpiceDB with at_least_as_fresh, evaluates at a snapshot no older than the token.
- A replica already past the token answers at once. A replica behind it waits, or the request goes to a fresher one. There is no fixed delay.
- Zanzibar rounds evaluation timestamps up to a coarse step (1 or 10 seconds) while still respecting the zookie, so many requests share cached results. SpiceDB does the reverse: it rounds down, then uses the newer of that revision and the token.

#### P10. Several applications hold different ZedTokens and it looks like they must be synchronized

**Problem.** It is tempting to think each application has its own copy of the database state and that these must be synchronized.

**Solution.**
- A token is a point on the one timeline of the whole SpiceDB dataset. Revision 500 and 501 are two points on the same line, not two competing versions.
- It is a minimum. An application holding an older token is not on an old database. It may get a slightly fresher answer than the token requires, never an older one.
- Store it per content row, in the application's own database. Overwrite on each save. Nobody hands tokens to other applications.
- For shared content, the token lives with the content itself. Whoever saves last writes the newest token.

#### P11. The sidecar checks before the app loads the content, so it has no zookie

**Problem.** The token lives in the application database next to the content. The sidecar sees only Bob's request.

**Solution.**
- Do the authoritative check in the application after it loads the row and reads the token.
- Let ext_authz do a coarse check at default consistency as a first filter.
- Never let the client choose the consistency mode. A client token used as at_least_as_fresh is only a lower bound and cannot make a check staler; a client-chosen at_exact_snapshot could evaluate at an old revision.

#### P12. Two applications change permissions on the same object

**Problem.** Application two holds an old token and writes after application one already changed the object.

**Solution.**
- Write requests have no token field. They always apply to the latest state and return a fresh token.
- Writes are relationship-level ("add Bob as viewer"), not whole-object replacements, so independent changes both apply.
- For read-modify-write, use preconditions (MUST_MATCH or MUST_NOT_MATCH). A failed precondition tells application two to re-read and decide.
- CREATE fails if the relationship exists, which signals a concurrent change. TOUCH is an upsert. DELETE of a missing relationship is a no-op. With expiring relationships use TOUCH, because CREATE fails on an expired relationship that has not been garbage-collected yet.
- Conflicts on the content itself are the application database's job. Use optimistic locking there.

#### P13. Fully consistent everywhere overloads the datastore, minimize_latency everywhere leaks

**Problem.** Using fully consistent everywhere overloads the datastore. Using minimize_latency everywhere leaks.

**Solution.**
- minimize_latency for coarse Envoy filters.
- at_least_as_fresh with the stored token for reading protected content.
- at_exact_snapshot for paginated lookups.
- fully_consistent for actions with no content, and right after revocations.

#### P14. A fired employee must lose access across every service at once

**Problem.** at_least_as_fresh only helps if the service holds a token from after the revocation. Other services stored older tokens and would answer at a revision before the firing.

**Solution.**
- Fully consistent for sensitive actions.
- Or propagate the revocation token: HR's write returns a token, publish it on the event bus, and services keep it as a per-user floor ("for this user, check at least this token"). Cheap and correct.
- In parallel, kill the session and refresh tokens and push a deny entry (see P18 to P20), because the existing access token is still valid until it expires.

#### P15. SpiceDB cost grows with hot objects, deep nesting and large lookups *(extended)*

**Problem.** Hot objects (a group with millions of members), deeply nested relations, and large lookups can dominate cost. Cache stampedes follow a popular write.

**Solution.**
- Rely on consistent-hash dispatch and the shared cache so repeated sub-checks are computed once. The Zanzibar paper hedges calls to its storage and its Leopard index, not calls between its own servers.
- Flatten deep hierarchies where you can. Avoid unbounded nesting in the schema.
- For "list everything I can see", follow the official order: LookupResources while results stay small (about 10,000), then CheckBulkPermissions to filter database pages, then a precomputed permission index (AuthZed Materialize, managed offering only). A home-built index fed by the Watch API is possible but must re-implement the schema's graph expansion.
- Tokens older than the datastore GC window cannot be used with at_exact_snapshot. at_least_as_fresh still works because a newer revision satisfies it.
- Version the schema and migrate relationships in steps. Test with fixtures before rollout.

### Tokens, sessions and revocation

#### P16. Access tokens must be short-lived without frequent logins

**Problem.** Access tokens must be short-lived without making the user log in every few minutes.

**Solution.**
- Login (authorization code with PKCE) returns an access JWT (about 5 minutes) and an opaque refresh token (hours to days).
- API calls carry the access token. The gateway validates it locally.
- On expiry, the client sends the refresh token to the IdP. The IdP checks the session store: token valid, session alive, user still active.
- The IdP issues a new access token and a new refresh token, and invalidates the old one. On reuse, RFC 9700 says to revoke the active refresh token; this design revokes the whole family. In Keycloak, rotation must be switched on, and reuse ends that client's session only.

#### P17. Refresh tokens for tens of millions of users become a state problem

**Problem.** Every device login creates state, and state means database hops at scale.

**Solution.**
- Size it first: 30 million rows is single-digit gigabytes, and 2 million active sessions is about 7,000 refreshes per second of point lookups.
- Store sessions, not tokens: one row per device session with a rotation counter, updated in place.
- Partition by user ID so "log out everywhere" and "disable this employee" touch one partition. Postgres partitions or Citus, DynamoDB, Cassandra or Redis Cluster all fit.
- Expire with absolute and idle TTLs.
- Keep sessions in the user's home region.
- One atomic statement per refresh, so one round trip.

#### P18. JWTs are stateless but revocation needs state

**Problem.** A database lookup on every request turns JWTs back into opaque tokens. Five-minute tokens still leave a five-minute window.

**Solution.**
- Short access tokens plus refresh and session revocation. Window equals the token lifetime.
- A deny list pushed to gateways and sidecars. Window is event propagation time.
- Introspection (RFC 7662) for high-risk routes only, such as payments or admin actions.

**Trade-off.** Every option has a window. Short JWTs plus a pushed deny list is the usual answer for high-traffic systems. Instant revocation everywhere costs a state hop on every request.

#### P19. The deny list may grow to millions of entries in memory

**Problem.** A huge list loaded into every Envoy and gateway becomes a memory problem.

**Solution.**
- It cleans itself. Each entry stores the token's expiry. After that the token is dead anyway, so the entry is evicted. With 5-minute tokens the list holds only the last 5 minutes of revocations.
- Revoke by user: store "user X, reject tokens issued before time T". One entry covers every token and session of that user.
- A Bloom filter holds millions of entries in a few megabytes. A hit means "maybe revoked", confirm with introspection. A miss is definitely clean. This is a design option, not a standard practice; the IETF track for compact revocation lists is the Token Status List draft.
- Shard by tenant or region so each node holds only what it serves.
- On a missed event, resync on startup and publish periodic full snapshots.

#### P20. Opaque tokens give instant revocation but put the IdP on every request

**Problem.** Opaque tokens give instant revocation but put the IdP on every request.

**Solution.**
- The token is a random ID. The resource server asks the IdP "is this active, and who is it?". The IdP answers from its session store.
- Cache the answer for seconds to cut load, which restores a small window.
- Phantom token pattern (vendor pattern): opaque outside, introspect once at the gateway with a cache, swap for a short internal JWT, and keep the interior stateless. For browsers, prefer a BFF (RFC 10017).

#### P21. Legitimate refresh retries are flagged as token theft *(extended)*

**Problem.** Rotation with strict reuse detection punishes legitimate retries. The first request succeeded at the server, the response was lost, and the retry presents an already-used token.

**Solution.**
- Keep the previous token hash. If the old token is presented again within a short grace window (for example 10 to 30 seconds), return the same new token pair instead of flagging reuse.
- Outside the window, treat it as reuse: revoke the family and force login.
- Log both cases separately for detection.

#### P22. Stateless access tokens with stateful refresh, or state on every request

**Problem.** Model A scales with users and Model B scales with traffic, with opposite revocation behavior.

**Solution.** See the comparison table in "Tokens, sessions and revocation". A fits high-speed traffic. B fits cases where instant revocation outweighs latency and IdP dependency. The phantom token pattern (a vendor pattern) combines them; for browsers, a BFF (RFC 10017) keeps tokens out of the browser and uses model A behind it.

#### P23. A stolen bearer token works for anyone *(extended)*

**Problem.** Bearer tokens work for anyone who holds them. Short lifetime limits the damage but does not remove it.

**Solution.**
- Sender-constrained tokens: DPoP (RFC 9449) or mTLS-bound tokens (RFC 8705), so the token is useless without the client's key.
- For browsers, a backend-for-frontend that holds tokens and gives the browser an HttpOnly, SameSite cookie. RFC 10017 (2026) strongly recommends it.
- Restrict the audience (`aud`) so a token for one service cannot be replayed at another.
- For high-risk endpoints, keep a short-lived `jti` replay cache.
- Never log tokens. Redact the Authorization header in access logs.

#### P24. Signing keys must rotate without breaking validation *(extended)*

**Problem.** Gateways cache JWKS. A key swap invalidates tokens or leaves a compromised key trusted.

**Solution.**
- Publish the new key in JWKS before using it, then sign with it, then remove the old key after the last old token expires. Use `kid` to select the key. This is vendor practice on top of OIDC Core, not a standard. With Istio, wait at least istiod's JWKS refresh (20 minutes by default).
- Pin allowed algorithms. Reject `none` and any HMAC use of a public key.
- Cache JWKS with a bounded TTL and refetch once on an unknown `kid`, with rate limiting.
- For a compromised key, remove it at once and accept that tokens signed with it fail.

#### P25. Clock skew breaks short-lived token validation *(extended)*

**Problem.** With 5-minute tokens, a node a minute off rejects fresh tokens or accepts expired ones.

**Solution.** Run NTP or chrony everywhere, validate `exp`, `nbf` and `iat` with a small leeway (no standard sets one; FAPI 2.0 caps it at 60 seconds), and alert on drift.

### Single sign-on

#### P26. Enterprise SAML and internal OIDC must coexist *(extended)*

**Problem.** Enterprise customers bring SAML identity providers. Internal applications want OIDC and JWT. SAML parsing has a history of signature bugs.

**Solution.**
- The platform's IdP brokers: it accepts SAML or OIDC upstream and, as a policy, issues OIDC tokens downstream, with claims mapped to one internal schema. Keycloak sets the downstream protocol per client.
- Validate SAML responses strictly: signature over the right element, Audience, Recipient, `NotOnOrAfter`, and `InResponseTo` to stop replay. Use a hardened library to prevent XML signature wrapping.
- Prefer SP-initiated flows. Treat IdP-initiated login as higher risk.
- Provision with SCIM or just-in-time creation, and deprovision through SCIM.

#### P27. Logout and deprovisioning must reach every application *(extended)*

**Problem.** Front-channel logout depends on the browser. SAML single logout is fragile. Applications keep sessions after the user is gone.

**Solution.**
- OIDC back-channel logout: the IdP posts a logout token to each client in that session that registered a back-channel URL, and the client kills its session.
- The same event drives the revocation bus: session kill plus a deny entry.
- For continuous evaluation, use the Shared Signals Framework and CAEP (Final 1.0, 2025) between transmitters and receivers, for example the IdP and its relying parties. Keycloak's SSF support is experimental and transmit-only.
- SCIM deactivation on the identity side triggers all of the above.

### Machines and agents

#### P28. Machines need identity without static secrets

**Problem.** Shared secrets and API keys leak, never expire and cannot be tied to one workload.

**Solution.**
- Inside the mesh: SPIFFE identities issued by SPIRE or istiod after workload attestation, used for mTLS and as the principal in AuthorizationPolicy.
- External machine clients: OAuth client credentials with `private_key_jwt` or mTLS client authentication, never a shared secret (FAPI 2.0 requires this; RFC 9700 recommends it). Short access tokens, no refresh token.
- Inside Kubernetes, Keycloak 26.6+ accepts the pod's service-account token as the client assertion (federated client authentication), so workloads need no client secret.
- Rotate keys automatically and scope each client to the minimum audiences.

#### P29. An agent acts for a user and the check must pick an identity

**Problem.** Checking only the user lets an over-permissive agent act with full user rights. Checking only the agent loses accountability and the user's limits (the confused deputy problem).

**Solution.**
- Both. Use OAuth token exchange (RFC 8693): the IdP verifies the agent may act for this user and issues a delegated token with `sub` = user and `act` = agent. Only the outermost `act` counts. In Keycloak this needs the preview delegation feature.
- Narrow the scope and audience to the task and keep the lifetime at 2 to 5 minutes.
- In the application, require both checks to pass: the user may do it and the agent is allowed to do it for this user.
- Log both identities.

#### P30. Agents behave unpredictably and can be steered by prompt injection *(extended)*

**Problem.** An agent can be tricked into calling tools the user never intended. Call volume and patterns are not like human traffic.

**Solution.**
- Least privilege per tool and per task. New tools start denied.
- Ephemeral identity or token per run, not a standing credential.
- Per-agent rate limits and call budgets at the gateway, with circuit breakers.
- Require human confirmation for high-risk actions (payments, deletes, permission changes).
- Alert on unusual call patterns and keep a full trace of tool calls per user and agent.

### Operations

#### P31. Components fail and each needs a fail-open or fail-closed rule *(extended)*

| Component down | Keeps working | Fails | Mitigation |
|---|---|---|---|
| Identity provider | Existing JWT validation, mesh mTLS | Login, refresh, token exchange | Multi-AZ, replicated sessions, stale-if-error JWKS, tune TTL to the outage budget |
| SpiceDB or authz service | Local Envoy rules | Object-level and ext_authz checks | Fail closed on protected routes. Brief cached decisions only for low-risk reads if the business accepts it |
| Revocation bus | Everything else | Deny-list propagation | Short TTL bounds the window. Resync on reconnect, periodic snapshots |
| SPIRE or istiod | Existing certificates until expiry | New pods, rotation | HA control plane, renew at half life |
| Session store | Access-token validation | Refresh | Replication, regional placement |
| SpiceDB datastore | Short-lived cached answers | Writes, fully consistent checks | HA datastore, multi-AZ, tested backups |

#### P32. Cross-region latency and permission visibility *(extended)*

**Problem.** Cross-region reads add latency. A permission change in one region must be visible to checks in another before it matters.

**Solution.**
- Keep each user's sessions and refresh tokens in a home region.
- Use a globally consistent datastore for SpiceDB (Spanner or CockroachDB) so tokens are meaningful across regions, or keep one write region with read replicas and rely on tokens for correctness.
- Replicate the deny-list stream to every region.

#### P33. Audit after an incident without leaking secrets *(extended)*

**Problem.** After an incident you must show who accessed what and on what basis, without leaking secrets.

**Solution.**
- Decision log per check: subject (and actor for agents), action, object, result, consistency mode, revision or token used, policy version, request ID.
- Propagate trace context through Envoy and the authz service (OpenTelemetry).
- Record issuance, refresh, reuse detection and revocation events at the IdP.
- Redact tokens. Store logs immutably with retention that matches your compliance needs.

#### P34. A wrong policy locks everyone out or silently opens access *(extended)*

**Problem.** A wrong policy either locks everyone out or silently opens access.

**Solution.**
- Keep the SpiceDB schema and test relationships in version control with assertions ("bob cannot view doc:42") run in CI.
- Roll mesh to STRICT in steps: PERMISSIVE first, watch plaintext traffic fall to zero, then STRICT.
- Use dry-run annotations (ALLOW and DENY only) and AUDIT actions (which need an audit plugin) to compare decisions before enforcing.
- Canary new policy to one namespace. Keep rollback as a config revert.
- Add negative tests for the revocation path: fire a test user and assert denial within the expected window.

---

## 9. Open decisions

Choices that were raised but left to the platform owner. Options are listed with what each costs.

**State model for access tokens.**

- **A:** stateless JWT, stateful refresh, pushed deny list. Best for high traffic. Window of about a second with the deny list.
- **B:** opaque tokens with introspection. Instant revocation, IdP on every request.
- **Phantom token:** opaque outside, JWT inside. More moving parts; a vendor pattern, not a standard.
- **BFF for browsers:** tokens stay on the server, the browser holds a cookie. Recommended by RFC 10017.

**Access-token lifetime.**

- 5 minutes keeps load low and the window small.
- Shorter lifetimes shrink the window and raise refresh traffic and outage sensitivity.
- The deny list can allow a longer lifetime for low-risk routes.

**Check for the "fired employee" case.**

- Fully consistent on sensitive actions only.
- Per-user revocation floor published on the bus.
- Both, with the floor for everyday checks and fully consistent for the sensitive ones.

**Failure policy of ext_authz.**

- Fail closed everywhere. Safest, an authz outage is a platform outage.
- Fail closed on writes and sensitive reads, serve a short cached decision for low-risk reads.

**Issuer outage budget.**

- Decide the longest IdP outage that must not interrupt users.
- Set access-token and certificate lifetimes and the refresh retry policy from that number.

**Worked examples to review.**

- Shared document, payments dashboard and smart building cases in the consistency section. Review each against your own data model.

---

## 10. Glossary

| Term | Meaning |
|---|---|
| Zookie / ZedToken | Opaque consistency token that marks a point on the permission data timeline. Used as a minimum freshness for checks. |
| New enemy problem | A stale permission check lets a removed subject see content written after the removal. |
| Zanzibar | Google's global authorization system. Stores relationship tuples and answers check requests with external consistency. SpiceDB is an open-source implementation of the model. |
| SPIFFE / SVID | Standard workload identity name and its short-lived certificate or JWT. |
| SPIRE | Reference implementation that attests workloads and issues SVIDs. |
| JWKS | JSON Web Key Set. The public keys a verifier uses to check token signatures. |
| jti | Unique token ID claim. Used for deny entries and replay detection. |
| PKCE | Proof Key for Code Exchange. Binds an authorization code to the client that requested it. |
| ext_authz | Envoy filter that asks an external service to allow or deny each request. |
| Token exchange (RFC 8693) | Swapping one token for another with different subject, actor, audience or scope. |
| Introspection (RFC 7662) | Asking the IdP whether a token is active and who it belongs to. |
| DPoP (RFC 9449) | Proof-of-possession for access tokens at the application layer. |
| Phantom token | Opaque external token swapped at the gateway for an internal JWT. A vendor pattern (Curity), not a standard. |
| BFF | Backend for frontend. A server that holds tokens for a browser app. Strongly recommended by RFC 10017 (BCP 212). |
| SCIM | Protocol for provisioning and deprovisioning users across systems. |
| CAEP / SSF | Continuous Access Evaluation Profile and Shared Signals Framework. Events such as "session revoked" sent from a transmitter to receivers. Final 1.0 since 2025. |
| Transaction token | A short-lived token carrying user, workload and authorization context along a call chain inside one trust domain. IETF draft, near completion. |
| AuthZEN | OpenID Authorization API 1.0 (Final, January 2026). A standard request and response between an enforcement point, such as ext_authz, and a decision service. |
| RFC 9700 | OAuth 2.0 Security Best Current Practice (2025): PKCE, no password grant, audience restriction, sender-constrained or rotated refresh tokens. |

---

## 11. Sources

Facts on this page were checked on 3 December 2026 against the standards and official documentation below. Versions at that date: Istio 1.32, Keycloak 26.8, SPIRE 1.16, SpiceDB 1.57.

| Topic | Source |
|---|---|
| OAuth security, refresh tokens, PKCE | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) |
| Browser apps and BFF | [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html) |
| Token exchange and `act` | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html), [Keycloak token exchange](https://www.keycloak.org/securing-apps/token-exchange) |
| DPoP, mTLS-bound tokens, introspection | [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449.html), [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705.html), [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662.html) |
| Logout and shared signals | [OIDC Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html), [SSF, CAEP, RISC](https://openid.net/wg/sharedsignals/specifications/) |
| JWT validation and key handling | [RFC 8725 (JWT BCP)](https://www.rfc-editor.org/rfc/rfc8725.html), [OIDC Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), [Duende key management](https://docs.duendesoftware.com/identityserver/v6/fundamentals/keys/), [Entra signing-key rollover](https://learn.microsoft.com/en-us/entra/identity-platform/signing-key-rollover) |
| Revocation lists | [Token Status List draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) |
| SAML risks | [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) |
| Authorization API | [AuthZEN Authorization API 1.0](https://openid.net/authorization-api-1-0-final-specification-approved/) |
| Client authentication, clock skew | [FAPI 2.0](https://openid.net/specs/fapi-security-profile-2_0-final.html) |
| Agents and tools | [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization), [Transaction Tokens draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/) |
| Istio JWT, ext_authz, dry-run, ambient | [RequestAuthentication](https://istio.io/latest/docs/reference/config/security/request_authentication/), [mesh config](https://istio.io/latest/docs/reference/config/istio.mesh.v1alpha1/), [dry-run](https://istio.io/latest/docs/tasks/security/authorization/authz-dry-run/), [ambient L4 policy](https://istio.io/latest/docs/ambient/usage/l4-policy/) |
| Envoy ext_authz | [ext_authz API](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/ext_authz/v3/ext_authz.proto) |
| SPIRE defaults | [SPIRE server reference](https://github.com/spiffe/spire/blob/v1.16.0/doc/spire_server.md) |
| Zanzibar | [USENIX ATC 2019 paper](https://www.usenix.org/conference/atc19/presentation/pang) |
| SpiceDB consistency and datastores | [Consistency](https://authzed.com/docs/spicedb/concepts/consistency), [Datastores](https://authzed.com/docs/spicedb/concepts/datastores), [Protecting a list endpoint](https://authzed.com/docs/spicedb/modeling/protecting-a-list-endpoint) |
| OpenFGA consistency | [OpenFGA consistency](https://openfga.dev/docs/interacting/consistency) |
| Keycloak refresh, logout, federated client auth | [Server administration guide](https://www.keycloak.org/docs/latest/server_admin/index.html), [Federated client authentication](https://www.keycloak.org/2026/01/federated-client-authentication), [DPoP](https://www.keycloak.org/securing-apps/dpop) |

---

*Notes from a design review session on zero trust authentication and authorization. Lifetimes, limits and defaults vary by product and version; the sources above give the versions checked.*
