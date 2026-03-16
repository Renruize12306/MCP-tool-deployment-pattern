# Architecture

This document describes the end-to-end cloud deployment architecture for **agent-facing tool services** — from external agent clients through the Tool Access Gateway and Tool Service Runtime to the cloud infrastructure and backend services. The architecture is **cloud-provider-agnostic**: each component is defined by its architectural role, with concrete multi-cloud mappings provided for reference.

For the engineering rationale behind these choices, see [Design Principles](design-principles.md).

## The Deployment Problem

Agent-based systems depend on tools — external capabilities invoked during multi-step workflows. In prototype settings, these tools run locally as single-user processes. Deploying them as **scalable, shared cloud services** requires solving several infrastructure problems simultaneously:

- **Inbound authentication**: External agents must present credentials; invalid requests must be rejected before consuming backend resources.
- **Outbound credential management**: The tool service must authenticate with downstream cloud resources (APIs, storage) using credentials that can be rotated and revoked independently.
- **Containerized execution**: The tool service must be packaged as a portable, versioned image that behaves consistently across local, staging, and production environments.
- **Serverless backend compute**: Domain-specific logic (search, retrieval) should scale to zero when idle and handle bursts without capacity planning.
- **Data lifecycle**: Indexes and data assets must be stored durably and replicated to low-latency caches for fast access during function invocation.
- **Network isolation**: Backend compute and storage must run in private networks with least-privilege access.

This architecture addresses these problems through a **layered decomposition** where each layer has a single responsibility and can be deployed, updated, and scaled independently.

## System Overview

The deployment architecture consists of four major components connected by a single data flow path:

1. **Tool Access Gateway** — Authentication proxy handling inbound OAuth2, with a Token Vault for outbound credential lifecycle management
2. **Tool Service Runtime** — Managed container environment running a containerized tool service image pulled from a container registry
3. **Cloud Infrastructure** — Multi-layer code-defined infrastructure (Access Control, Processing, Data, Networking) providing serverless compute, managed storage, and networking
4. **Backend Service Layer** — High-performance services implementing domain-specific compute (search, retrieval, data access)

All client traffic flows through a single path:

```
External Agents -> Tool Access Gateway -> Tool Service Runtime -> API Gateway -> Serverless Function -> Backend Services
```

There is no direct storage SDK path — all data access (including retrieval) is routed through the API gateway and serverless function.

## Multi-Cloud Technology Mapping

Each architectural role is defined generically. The table below maps roles to concrete services on **AWS** and **Azure**, demonstrating that the same layered architecture applies across cloud providers.

| Architectural Role | Purpose | AWS Implementation | Azure Implementation |
|-------------------|---------|-------------------|---------------------|
| Tool Access Gateway | Inbound OAuth2 authentication proxy | API Gateway + Cognito | API Management + Azure AD (Entra ID) |
| Token Vault | Outbound credential lifecycle | Secrets Manager (with rotation Lambda) | Key Vault (with rotation policy) |
| Container Registry | Versioned tool service images | ECR | ACR |
| Container Runtime | Managed container execution | ECS on Fargate | Azure Container Instances / AKS |
| API Gateway (backend) | Second auth layer, rate limiting | API Gateway (REST) with IAM auth | API Management with managed identity |
| Serverless Compute | Backend domain logic | Lambda (compiled binary, ARM) | Azure Functions (custom handler, ARM) |
| Object Storage | Durable index storage | S3 (versioned, encrypted) | Blob Storage (versioned, encrypted) |
| Shared Filesystem | Hot cache for compute | EFS (mounted in Lambda) | Azure Files NFS (mounted in Functions) |
| Key-Value Store | Pagination cursors with TTL | DynamoDB (TTL attribute) | Cosmos DB Table API (TTL policy) |
| Data Replication | Sync durable storage to hot cache | DataSync (scheduled task) | AzCopy (scheduled via Logic App) |
| Virtual Network | Isolated private networking | VPC + private subnets + NAT GW | VNet + private subnets + NAT GW |
| Security Groups | Network-level access control | Security Groups | Network Security Groups (NSGs) |
| Execution Roles | Least-privilege compute identity | IAM Roles | Managed Identities |
| Infrastructure as Code | Reproducible deployment | CDK / CloudFormation | Bicep / ARM Templates |

> **Key insight**: The layer structure and data flow are identical regardless of cloud provider. What changes is the specific service name — not the architectural role or the deployment pattern.

### Cloud-Specific Considerations

**AWS-specific notes**:
- Lambda supports EFS mounts natively, enabling shared filesystem access without cold-start data downloads.
- API Gateway supports IAM authorization (SigV4 request signing) as the second auth layer.
- Secrets Manager supports automatic rotation via Lambda functions.

**Azure-specific notes**:
- Azure Functions supports Azure Files NFS mounts for shared filesystem access.
- API Management supports managed identity authentication for backend-to-backend calls.
- Key Vault supports automatic rotation policies with event-driven triggers.

## Component Breakdown

### 1. Tool Access Gateway

The Tool Access Gateway is the single entry point for all external agent clients. It serves two functions:

**Inbound Authentication**: Validates OAuth2 tokens from external clients (agents, IDE extensions, other platforms). Only authenticated requests are forwarded to the Tool Service Runtime. The Gateway enforces scopes, token expiration, and client identity.

**Token Vault (Credential Lifecycle)**: Manages outbound credentials that the Tool Service Runtime needs to authenticate with downstream cloud infrastructure (API Gateway). The Token Vault handles:
- Credential rotation on a configurable schedule
- Credential revocation for compromised or decommissioned clients
- Outbound token exchange (when downstream services require their own auth tokens)
- Secure storage of credentials (encrypted at rest, audit-logged access)

> The Gateway implements the first layer of the two-layer authentication model. See [Design Principles](design-principles.md) for the rationale.

### 2. Tool Service Runtime

The tool service runs as a containerized process in a managed container environment. The container image is pulled from a container registry at deployment time.

**Key design decisions**:

- **Container registry for image management**: Tool service images are versioned, tagged, and stored in a container registry. This enables reproducible deployments, rollback to previous versions, and consistent image distribution across environments.
- **Managed container runtime**: The container environment provides health checking, auto-restart, resource limits, and log collection without custom orchestration.
- **Credential injection via Token Vault**: The container receives outbound credentials from the Token Vault rather than embedding them in the image or environment variables. This separates the credential lifecycle from the deployment lifecycle.

**Protocol layer**: The tool service exposes a **standardized tool interface** for agent communication. MCP (Model Context Protocol) is one such interface — it provides typed tool schemas, structured inputs/outputs, and transport modes (stdio for local, HTTP/SSE for cloud). Other options include REST APIs, gRPC, or function-calling endpoints. The deployment architecture is the same regardless of which protocol the tool service speaks.

### 3. Backend Service

A high-performance service implementing domain-specific compute (e.g., search, retrieval, data access). This service handles compute-intensive operations and provides cursor-based pagination for large result sets.

The service compiles to a single binary with **dual entry points**: a standalone HTTP server for local development, and a serverless function handler for production. In cloud mode, the serverless function executes the binary directly — the "backend service" is not a separate process but the application logic running inside the function.

> See [`schemas/backend-api-template.yaml`](../schemas/backend-api-template.yaml) for the endpoint template.

**Key design decisions**:

- **Cursor-based pagination** (key-value store with TTL) rather than offset-based, to support stable iteration over changing index data
- **Dual entry points**: Standalone HTTP server for local development; serverless function handler for production (same binary, different entrypoint)
- **Shared filesystem for indexes**: Indexes are large binary files; a shared filesystem provides low-latency access across function invocations without cold-start re-download
- **Structured logging + metrics**: Operational observability built in from the start

### 4. Cloud Infrastructure

Multi-layer deployment organized by resource lifecycle:

| Layer | Resources | Rationale |
|-------|-----------|-----------|
| **Tool Access Gateway** | OAuth2 proxy, Token Vault, request routing | Inbound auth; credential lifecycle management |
| **Tool Service Runtime** | Container environment, container registry, health checks | Tool service execution; image versioning |
| **Access Control** | Token-based authorizer, usage plans, client keys | Access control for external agent platforms |
| **Processing** | API gateway (cloud-native auth), serverless function (compiled binary) | Request plane; second auth layer; scales to zero |
| **Data** | Object storage (durable index), shared filesystem (hot cache), replication task | Data plane; independent scaling |
| **Networking** | Virtual network, subnets, NAT gateway, execution roles, security groups | Shared networking; changes rarely |

**Data flow**: Indexes are built offline and uploaded to object storage. A replication task syncs them to the shared filesystem. The serverless function reads indexes from the shared filesystem at invocation time (no cold-start download).

> See [`schemas/infrastructure-layer-template.yaml`](../schemas/infrastructure-layer-template.yaml) for layer definitions and [`templates/infrastructure-config-template.yaml`](../templates/infrastructure-config-template.yaml) for a configuration skeleton.

## Two-Layer Authentication

The architecture uses two distinct authentication layers:

| Layer | Location | Mechanism | Purpose |
|-------|----------|-----------|---------|
| **Layer 1** | Tool Access Gateway | Inbound OAuth2 | Authenticate external agents and clients |
| **Layer 2** | API Gateway | Cloud-native auth | Authenticate Tool Service Runtime to backend infrastructure |

**Layer 1 (Tool Access Gateway)**: External clients present an OAuth2 bearer token. The Gateway validates the token against the identity provider, checks scopes and expiration, and extracts the client identity. Invalid tokens are rejected before reaching the Tool Service Runtime.

**Layer 2 (API Gateway)**: The Tool Service Runtime authenticates to the cloud API Gateway using cloud-native credentials (managed by the Token Vault). This ensures that even if the Runtime is compromised, it can only access backend services with its assigned permissions — and those credentials can be rotated or revoked independently.

| | AWS Implementation | Azure Implementation |
|---|---|---|
| **Layer 1** | API Gateway + Cognito User Pool (OAuth2 JWT) | API Management + Azure AD (Entra ID) Bearer Token |
| **Layer 2** | API Gateway + IAM Auth (SigV4 request signing) | API Management + Managed Identity |
| **Token Vault** | Secrets Manager + rotation Lambda | Key Vault + rotation policy |

## Data Flow

All traffic follows a single path through the system. There is no direct storage SDK access — retrieval requests also flow through the API gateway and serverless function.

### Request Path (search, retrieval, metadata)

```
[External Agent sends request with OAuth2 token]
         |
         v
[Tool Access Gateway: validate OAuth2, extract identity, route]
         |
         v
[Tool Service Runtime: process request, build backend call]
         |
         v
[API Gateway: cloud-native auth, rate limit, route]
         |
         v
[Serverless Function: read index from shared filesystem, execute search/retrieval, paginate via key-value store]
         |
         v
[Response returned through API Gateway -> Runtime -> Gateway -> Agent]
```

### Index Lifecycle

```
[Indexes built offline] -> [Uploaded to object storage] -> [Replication task syncs to shared filesystem] -> [Function reads at invocation time]
```

### Credential Flow

```
[Token Vault provisions outbound credentials]
         |
         v
[Tool Service Runtime receives credentials for API Gateway auth]
         |
         v
[Runtime uses cloud-native auth to call API Gateway]
```

## Deployment Modes

| Mode | Components Running | Storage | Auth | Typical Use |
|------|-------------------|---------|------|-------------|
| **Local development** | Tool service (stdio) + backend (HTTP) | Local filesystem | None | Individual developer, testing |
| **Cloud production** | Gateway + Runtime + API gateway + serverless function | Object storage + shared filesystem + key-value store | Two-layer: OAuth2 (Gateway) + cloud-native (API Gateway) | Multi-tenant, production agents |
| **Hybrid** | Tool service (stdio, local) -> API gateway (cloud) | Cloud storage | Cloud-native auth only | IDE extension accessing cloud indexes |

> For guidance on designing the tool services that connect to this infrastructure, see the companion project [MCP-tool-server-pattern](../../MCP-tool-server-pattern/).
