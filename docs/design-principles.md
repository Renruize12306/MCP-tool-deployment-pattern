# Design Principles

This document captures the engineering rationale and trade-off analysis behind the cloud deployment patterns. For the concrete component breakdown and deployment details, see [Architecture](architecture.md).

## Core Principles

### 1. Cloud-Native by Default

**Decision**: Design for serverless compute, managed storage, containerized runtimes, and infrastructure as code from the start.

**Rationale**:
- **Scale-to-zero**: Agent tool access is bursty — high during active workflows, near-zero otherwise. Serverless avoids paying for idle capacity.
- **Operational overhead**: Managed services eliminate patching, capacity planning, and failover configuration for storage and compute.
- **Reproducibility**: Code-defined infrastructure stacks make the entire deployment version-controlled and reproducible across environments.
- **Container portability**: Running tool services in containers decouples the service implementation from the infrastructure, enabling consistent behavior across local, staging, and production environments.

**Trade-off**: Cold start latency on serverless functions. Mitigated by:
- Compiled-language runtimes (fast cold starts, ~200ms)
- Shared filesystem for indexes (no download on cold start)
- Provisioned concurrency for latency-sensitive deployments

**Multi-cloud applicability**: Both AWS (Lambda + EFS) and Azure (Functions + Azure Files NFS) support this pattern natively. The specific services differ, but the principle — serverless compute with mounted shared storage — applies to both.

### 2. Two-Layer Authentication

**Decision**: Authentication is split into two distinct layers — inbound OAuth2 at the Tool Access Gateway, and cloud-native auth at the API Gateway — rather than a single auth boundary.

**Layer 1 — Tool Access Gateway (Inbound OAuth2)**:

The Tool Access Gateway validates OAuth2 tokens from external clients before any request reaches the tool service container. This layer handles:
- Token validation (signature, expiration, scopes)
- Client identity extraction
- Request routing to the appropriate Tool Service Runtime instance

**Rationale**:
- **Protocol-appropriate auth**: External clients (agents, IDEs) speak OAuth2 — the Gateway speaks their language without exposing cloud-native auth details.
- **Early rejection**: Invalid tokens are rejected at the edge before consuming container or backend resources.
- **Multi-tenant isolation**: Client identity is established before the tool service processes the request, enabling per-client audit trails.

**Layer 2 — API Gateway (Cloud-Native Auth)**:

The API Gateway authenticates requests from the Tool Service Runtime to backend infrastructure using cloud-native credentials. This layer handles:
- Cloud-native request signing or service-to-service token exchange
- Rate limiting and throttling per-container
- Route-level access control

**Rationale**:
- **Defense in depth**: Even if the Tool Service Runtime is compromised, backend access is limited to the container's assigned credentials and permissions.
- **Independent credential lifecycle**: Outbound credentials can be rotated or revoked without affecting the inbound OAuth2 configuration.
- **Cloud-native integration**: Backend services use their platform's native auth mechanisms, avoiding custom auth adapter code.

**Multi-cloud implementation**:

| Layer | AWS | Azure |
|-------|-----|-------|
| Layer 1 (inbound) | API Gateway + Cognito (JWT validation) | API Management + Azure AD (Entra ID) |
| Layer 2 (backend) | API Gateway + IAM Auth (SigV4) | API Management + Managed Identity |

**Trade-off**: Two auth layers add configuration complexity. Mitigated by:
- Token Vault automating credential lifecycle (rotation, revocation)
- Security audit checklists covering both layers (see [`templates/security-audit-checklist.md`](../templates/security-audit-checklist.md))
- Clear separation of concerns: Gateway team owns inbound auth; infrastructure team owns cloud-native auth

### 3. Token Vault for Credential Lifecycle

**Decision**: Outbound credentials (used by the Tool Service Runtime to authenticate with downstream services) are managed by a dedicated Token Vault rather than embedded in container configuration or environment variables.

**Rationale**:
- **Rotation without redeployment**: Credentials can be rotated on a schedule without restarting or redeploying the tool service container.
- **Revocation**: Compromised credentials can be revoked immediately without taking down the container.
- **Audit trail**: All credential access is logged, enabling forensic analysis of credential usage.
- **Separation of concerns**: The tool service code does not manage credentials — it receives them from the vault at runtime.

**Multi-cloud implementation**:

| Capability | AWS (Secrets Manager) | Azure (Key Vault) |
|-----------|----------------------|-------------------|
| Automatic rotation | Lambda-based rotation function | Event-driven rotation policy |
| Access audit | CloudTrail logging | Azure Monitor / Diagnostic Logs |
| Encryption at rest | KMS-managed keys | Platform-managed or customer-managed keys |
| Programmatic access | SDK / CLI | SDK / CLI |

**Trade-off**: Introduces a dependency on the Token Vault service. Mitigated by:
- Credential caching with TTL in the container (vault unavailability does not immediately break active sessions)
- Health checks on vault connectivity
- Fallback to manual credential injection for emergency scenarios

### 4. Containerized Tool Service Runtime

**Decision**: Tool services run as container images pulled from a container registry, executed in a managed container environment, rather than as standalone processes or embedded in the serverless function.

**Rationale**:
- **Image versioning and rollback**: Container images are tagged and stored in a registry, enabling reproducible deployments and instant rollback to previous versions.
- **Isolation**: The tool service runs in its own container with resource limits, preventing a misbehaving service from affecting backend infrastructure.
- **Consistent environment**: The same container image runs in local development, staging, and production — eliminating "works on my machine" discrepancies.
- **Decoupled deployment**: The tool service and backend infrastructure can be deployed and updated independently.
- **Protocol independence**: The container can run any tool protocol (MCP, REST, gRPC) — the deployment infrastructure does not need to change when the protocol does.

**Multi-cloud implementation**:

| Capability | AWS | Azure |
|-----------|-----|-------|
| Container Registry | ECR | ACR |
| Container Runtime | ECS on Fargate | Azure Container Instances / AKS |
| Image scanning | ECR scanning | ACR + Defender for Containers |
| Health checks | ECS health check | ACI liveness/readiness probes |

**Trade-off**: Container management overhead compared to running tool services as simple processes. Mitigated by:
- Managed container runtime services that handle scheduling, health checks, and restarts
- Container registry automation for image scanning and lifecycle policies
- Lightweight base images to minimize attack surface and startup time

## Key Engineering Trade-Offs

The table below captures trade-off decisions that arise when implementing this pattern. The "reference choice" column reflects one validated set of decisions; alternatives may be preferable depending on organizational constraints.

| Decision Area | Reference Choice | Alternatives Considered | Rationale |
|--------------|-----------------|------------------------|-----------|
| Inbound auth | OAuth2 at Tool Access Gateway | API keys, mTLS, SAML | OAuth2 is the most widely supported auth protocol for agent platforms and IDE extensions |
| Outbound auth | Cloud-native auth via Token Vault | Embedded credentials, shared secrets | Token Vault enables rotation and revocation without redeployment |
| Tool service runtime | Containerized (registry + managed runtime) | Standalone process, serverless function embedding | Containers provide isolation, versioning, and portability |
| Backend language | Compiled binary with fast cold starts | Interpreted language, systems language | Fast cold starts are critical for serverless; single-binary deployment simplifies packaging |
| Index storage | Shared filesystem (hot cache) | Direct object storage reads, block volumes | Shared filesystem provides concurrent access across function invocations without cold-start downloads |
| Data access pattern | All access through API Gateway + serverless function | Direct storage SDK access from tool service | Single data path simplifies auth, monitoring, and access control |
| Pagination state | Key-value store with TTL | Cache service, in-memory | TTL provides automatic cursor cleanup with no additional infrastructure |
| Infrastructure framework | Type-safe, code-defined (CDK, Bicep, Pulumi) | Declarative config (HCL, YAML) | Type-safe constructs catch errors at compile time; language sharing reduces context-switching |
| Cloud provider | Provider-agnostic layer design | Single-provider optimization | Agnostic layers make the pattern portable; provider-specific optimizations can be added per-layer |

## Failure Handling Philosophy

1. **Fail fast at the Gateway**: The Tool Access Gateway rejects invalid OAuth2 tokens before they reach the Tool Service Runtime or backend
2. **Fail fast at the protocol boundary**: Tool services validate inputs and return structured errors before making backend calls
3. **Retry at the infrastructure layer**: API gateways and serverless platforms provide built-in retry with backoff; application code does not implement its own retry loops
4. **Degrade gracefully**: If the data index is stale (replication lag), return results with a staleness indicator rather than failing
5. **Observable failures**: Every error path emits structured logs and increments a metric counter; no silent failures
6. **Credential failures are loud**: Token Vault rotation failures trigger alerts immediately — credential expiration must never be a silent failure
