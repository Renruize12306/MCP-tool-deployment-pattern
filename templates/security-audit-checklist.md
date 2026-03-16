# Security Audit Checklist

Security review checklist for agent-facing tool service deployments. This checklist covers the two-layer authentication model, Tool Access Gateway, Token Vault, Tool Service Runtime, and cloud infrastructure security concerns. Adapt terminology to your cloud provider.

> **Multi-cloud note**: This checklist applies to both AWS and Azure deployments. See `docs/architecture.md` for the specific service mapping.

## Tool Access Gateway Authentication (Layer 1)

- [ ] **Inbound OAuth2 validation**
  - [ ] OAuth2 identity provider configured and reachable
  - [ ] Token signature validation enabled (RS256 or equivalent)
  - [ ] Token expiration enforced (expired tokens rejected)
  - [ ] Scope validation enforced (requests without required scopes rejected)
  - [ ] Audience claim validated (tokens intended for other services rejected)
  - [ ] Client identity extracted and propagated to Tool Service Runtime

- [ ] **Gateway endpoint security**
  - [ ] TLS enforced (HTTP requests rejected or redirected to HTTPS)
  - [ ] No unauthenticated endpoints exposed through Gateway
  - [ ] Gateway error responses do not leak internal architecture details
  - [ ] Rate limiting at Gateway level (pre-auth) to prevent token brute-forcing

- [ ] **Gateway configuration hardening**
  - [ ] OAuth2 provider URL is not user-configurable at runtime
  - [ ] Gateway routing rules cannot be modified without redeployment
  - [ ] Gateway logs include client identity, source IP, and auth outcome

## Token Vault Security

- [ ] **Credential storage**
  - [ ] All credentials encrypted at rest
  - [ ] Access to Token Vault requires authentication and authorization
  - [ ] No credentials stored in plaintext (environment variables, config files, container images)

- [ ] **Credential lifecycle**
  - [ ] Rotation schedule active and verified (credentials rotate on schedule)
  - [ ] Rotation does not cause downtime (overlapping validity window)
  - [ ] Revocation is immediate (revoked credentials rejected within seconds, not minutes)
  - [ ] Credential access is audit-logged (who accessed, when, which credential)

- [ ] **Outbound credential scoping**
  - [ ] Each Tool Service Runtime instance receives only the credentials it needs
  - [ ] Credentials are scoped to specific API Gateway endpoints (not wildcard)
  - [ ] Credential permissions follow least privilege

## API Gateway Authentication (Layer 2)

- [ ] **Cloud-native auth configured**
  - [ ] Cloud-native auth enabled for all API Gateway routes
  - [ ] No unauthenticated endpoints (except health checks, if intentional)
  - [ ] Health check endpoints (`/livez`, `/readyz`) assessed: do they expose sensitive info?

- [ ] **Auth separation verified**
  - [ ] API Gateway does NOT accept OAuth2 tokens (that is the Tool Access Gateway's job)
  - [ ] Tool Access Gateway does NOT use cloud-native auth (that is the API Gateway's job)
  - [ ] The two auth layers are independent — compromising one does not compromise the other

- [ ] **Token authorizer (if using Access Control Layer)**
  - [ ] Token validation logic reviewed
  - [ ] Token expiration enforced
  - [ ] Scopes properly restrict access (e.g., `search:read` cannot write)
  - [ ] Client credentials rotated on a schedule

## Tool Service Runtime Security

- [ ] **Container image security**
  - [ ] Container image scanned for vulnerabilities (no critical or high findings)
  - [ ] Base image is minimal (no unnecessary packages, shells, or tools)
  - [ ] Image is pinned by digest (not just tag) in production
  - [ ] Image is pulled from a trusted, access-controlled container registry
  - [ ] Image build is reproducible from source in CI

- [ ] **Container runtime isolation**
  - [ ] Container runs as non-root user
  - [ ] Resource limits (CPU, memory) configured to prevent resource exhaustion
  - [ ] Filesystem is read-only where possible
  - [ ] No privileged capabilities granted
  - [ ] Container cannot access host network or other containers directly

- [ ] **Credential handling in containers**
  - [ ] No credentials embedded in container image layers
  - [ ] No credentials in environment variables (injected from Token Vault at runtime)
  - [ ] Credential injection mechanism is authenticated (only authorized containers receive credentials)
  - [ ] Credentials are not logged or exposed in health check responses

- [ ] **Container lifecycle security**
  - [ ] Health check failures trigger restart (not indefinite unhealthy state)
  - [ ] Container logs do not contain sensitive data (credentials, tokens, PII)
  - [ ] Old container images are cleaned up by lifecycle policy

## Transport Security

- [ ] **HTTP mode uses TLS**
  - [ ] Gateway enforces HTTPS for all inbound connections
  - [ ] Tool Service Runtime to API Gateway communication uses TLS
  - [ ] No self-signed certificates in production

- [ ] **Local mode (stdio) only used in local/trusted environments**
  - [ ] No credentials embedded in tool service configuration files

## Authorization

- [ ] **Compute execution role follows least privilege**
  - [ ] Object storage: read-only access to index bucket only
  - [ ] Key-value store: read/write to pagination table only
  - [ ] Shared filesystem: mount + read only (no write to index data)
  - [ ] No wildcard resource identifiers
  - [ ] No role-assumption permissions unless explicitly needed

- [ ] **API gateway resource policies**
  - [ ] Source IP restrictions applied (if applicable)
  - [ ] Cross-account access explicitly denied unless needed
  - [ ] Web application firewall rules attached (if applicable)

- [ ] **Per-client rate limiting**
  - [ ] Usage plans enforce per-client request quotas
  - [ ] Burst limits prevent single-client saturation

## Data Protection

- [ ] **Encryption at rest**
  - [ ] Object storage: encryption enabled
  - [ ] Shared filesystem: encryption at rest enabled
  - [ ] Key-value store: encryption at rest enabled
  - [ ] Token Vault: credentials encrypted at rest
  - [ ] Container registry: images encrypted at rest

- [ ] **Encryption in transit**
  - [ ] All API calls over HTTPS/TLS (Gateway -> Runtime -> API Gateway -> Function)
  - [ ] Filesystem mount uses encryption in transit
  - [ ] Replication transfers encrypted
  - [ ] Token Vault communication encrypted in transit

- [ ] **Sensitive data handling**
  - [ ] Indexes do not contain secrets (credentials, API keys, tokens)
  - [ ] Search results do not leak sensitive content to unauthorized clients
  - [ ] Pagination cursors are opaque (do not encode query details)
  - [ ] Function environment variables do not contain long-lived secrets (use Token Vault)
  - [ ] OAuth2 tokens are not logged in full (redact or hash in logs)

## Network Security

- [ ] **Network isolation**
  - [ ] Serverless function runs in private subnets (no public IP)
  - [ ] Filesystem mount targets in private subnets only
  - [ ] NAT gateway for outbound access (if needed)
  - [ ] Tool Service Runtime network access scoped to API Gateway endpoints only

- [ ] **Security group rules**
  - [ ] Filesystem SG: ingress only from compute SG on mount port
  - [ ] Compute SG: egress only (no ingress from internet)
  - [ ] No overly permissive rules (0.0.0.0/0 ingress)

- [ ] **API gateway endpoint type**
  - [ ] Regional or private endpoint (not edge-optimized, unless intentional)
  - [ ] Private network endpoint for internal access (if applicable)

## Operational Security

- [ ] **Logging**
  - [ ] Tool Access Gateway access logs enabled (auth outcomes, client identity)
  - [ ] Tool Service Runtime logs collected (request processing, errors)
  - [ ] API gateway access logs enabled
  - [ ] Function execution logs collected
  - [ ] Token Vault audit logs enabled
  - [ ] Log retention policy set (not infinite)
  - [ ] No sensitive data in log output (query content assessed, tokens redacted)

- [ ] **Monitoring and alerting**
  - [ ] 4xx/5xx error rate alerts configured (at both Gateway and API Gateway)
  - [ ] Unusual traffic patterns detectable (spike in requests from single client)
  - [ ] Function throttling alerts
  - [ ] Token Vault rotation failure alerts
  - [ ] Container health check failure alerts
  - [ ] OAuth2 token validation failure rate alerts (potential attack indicator)

- [ ] **Incident response**
  - [ ] Client OAuth2 tokens can be revoked at the identity provider
  - [ ] Token Vault credentials can be revoked immediately
  - [ ] Client keys can be revoked quickly
  - [ ] Container can be stopped or replaced with a known-good image
  - [ ] Function concurrency can be set to zero to halt traffic
  - [ ] Runbook exists for "compromised OAuth2 client" scenario
  - [ ] Runbook exists for "compromised container image" scenario
  - [ ] Runbook exists for "compromised outbound credentials" scenario
  - [ ] Runbook exists for "unauthorized data access" scenario

## Tool-Specific Security Risks

- [ ] **Tool response injection**
  - [ ] Tool outputs do not contain unescaped content that could manipulate agent behavior
  - [ ] Retrieved content is treated as data, not instructions, by the consuming agent
  - [ ] Document content is sanitized or flagged if it contains prompt-like patterns

- [ ] **Tool input validation**
  - [ ] All tool inputs are validated against their schema before backend calls
  - [ ] Regex patterns in search queries are bounded (no catastrophic backtracking)
  - [ ] Path inputs are sanitized (no path traversal: `../`, absolute paths)

- [ ] **Tool enumeration and discovery**
  - [ ] Tool list does not expose internal system architecture to unauthorized clients
  - [ ] Tool descriptions do not leak sensitive operational details

- [ ] **Agent-to-agent isolation**
  - [ ] One agent's session cannot access another agent's pagination cursors
  - [ ] Rate limiting is enforced per-agent-identity, not just per-IP

## Supply Chain

- [ ] **Dependencies reviewed**
  - [ ] Backend dependencies: checksums verified, no unvetted packages
  - [ ] Tool service dependencies: pinned versions, no known CVEs
  - [ ] Infrastructure framework constructs: pinned to known-good versions
  - [ ] Container base images: from trusted registries, pinned by digest
  - [ ] Tool Access Gateway dependencies: pinned and scanned

- [ ] **Build pipeline**
  - [ ] Function binary built from source in CI (not downloaded pre-built)
  - [ ] Container images built from source in CI with reproducible builds
  - [ ] Infrastructure deployment runs from a locked dependency set
  - [ ] Deployment requires approval for production environment
  - [ ] Container images scanned on push to registry
