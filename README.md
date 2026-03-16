# Cloud Deployment Reference Architecture for Agent-Facing Tool Services

## Introduction

You have a tool server — an [MCP](https://modelcontextprotocol.io/) server, a REST API, a gRPC service — running locally on your machine. It works: agents can call it, get results back, and use those results in their workflows. But it only serves one user at a time, on one machine.

**This repository shows you how to take that local tool server and deploy it to the cloud as a scalable, shared service** that multiple agents and users can access over the network, with proper authentication, credential management, and operational safeguards.

It provides a **cloud deployment abstraction** — not tied to any single cloud provider. Each architectural component is defined by its role (e.g., "inbound auth gateway", "credential vault", "serverless compute"), with concrete mappings to both **AWS** and **Azure** so you can see exactly which services to use on each platform.

## What This Repository Contains

This is a **design reference**, not a runnable codebase. It includes:

- **Architecture documentation** — a layered deployment model showing how traffic flows from external agents through authentication, containerized tool runtime, and serverless backend compute to storage
- **Multi-cloud mapping** — side-by-side AWS and Azure service mappings for every component
- **Infrastructure templates** — parameterized YAML schemas for backend APIs and infrastructure layers
- **Operational checklists** — step-by-step deployment and security audit checklists

## The Problem

Agent-based and multi-agent systems depend on **tools** — external capabilities that agents invoke to search, retrieve, analyze, or transform data. In research and prototype settings, these tools typically run as local, single-user processes. Moving a tool from a local prototype to a **scalable cloud shared service** introduces deployment challenges:

- **Authentication**: How do external agents authenticate? How does the tool service authenticate with downstream cloud resources?
- **Containerization**: How is the tool service packaged for reproducible, portable deployment?
- **Scalability**: How does the service handle concurrent requests from multiple agents or users?
- **Credential management**: How are secrets rotated and revoked without redeploying the service?
- **Multi-cloud portability**: How does the same deployment pattern adapt to different cloud providers?

This repository addresses these challenges through a **layered deployment abstraction** where each layer has a single responsibility and maps cleanly to services on either AWS or Azure.

## Repository Structure

```
MCP-tool-deployment-pattern/
  README.md                               <- You are here
  LICENSE                                 <- Apache License 2.0
  NOTICE                                  <- Copyright notice
  docs/
    architecture.md                       <- Layered architecture, multi-cloud mapping, data flow
    design-principles.md                  <- Two-layer auth, containerization, Token Vault, trade-offs
  schemas/
    backend-api-template.yaml             <- Backend service API template
    infrastructure-layer-template.yaml    <- Cloud infrastructure layer template
  templates/
    deployment-checklist.md               <- Step-by-step cloud deployment checklist
    security-audit-checklist.md           <- Security review checklist for tool service deployments
    infrastructure-config-template.yaml   <- Infrastructure configuration skeleton
  assets/
    architecture-overview.svg             <- High-level architecture diagram (rendered)
    architecture-overview.mmd             <- Mermaid source for the diagram
```

## Architecture Overview

![Architecture Overview](assets/architecture-overview.svg)

> Diagram source: [`assets/architecture-overview.mmd`](assets/architecture-overview.mmd) (Mermaid)

## Multi-Cloud Mapping

A key design goal is that the deployment pattern is **not tied to a single cloud provider**. The table below maps each architectural role to concrete services on AWS and Azure, demonstrating that the same pattern can be implemented on either platform.

| Architectural Role | Purpose | AWS | Azure |
|-------------------|---------|-----|-------|
| **Tool Access Gateway** | Inbound authentication proxy for external agents | API Gateway + Cognito (OAuth2) | Azure API Management + Azure AD (Entra ID) |
| **Token Vault** | Outbound credential lifecycle (rotation, revocation) | Secrets Manager | Azure Key Vault |
| **Container Registry** | Store/distribute versioned tool service images | ECR (Elastic Container Registry) | ACR (Azure Container Registry) |
| **Container Runtime** | Run tool service containers with health checks | ECS/Fargate | Azure Container Instances / AKS |
| **API Gateway (backend)** | Second auth layer, rate limiting, routing | API Gateway (REST/HTTP) | Azure API Management (backend policy) |
| **Serverless Compute** | Execute backend logic (search, retrieval) | Lambda | Azure Functions |
| **Object Storage** | Durable index/data storage | S3 | Azure Blob Storage |
| **Shared Filesystem** | Low-latency hot cache for compute | EFS (Elastic File System) | Azure Files (NFS) |
| **Key-Value Store** | Pagination cursors with TTL | DynamoDB | Cosmos DB (Table API) |
| **Virtual Network** | Isolated network with private/public subnets | VPC | Azure VNet |
| **Infrastructure as Code** | Reproducible, version-controlled deployment | CDK / CloudFormation | Bicep / ARM Templates |

> This mapping is illustrative, not exhaustive. Other cloud providers (GCP, self-hosted) can implement the same roles with their equivalent services.

## Artifact Index

| Artifact | Type | Description |
|----------|------|-------------|
| [Architecture](docs/architecture.md) | Documentation | Layered deployment architecture, multi-cloud mapping, data flow |
| [Design Principles](docs/design-principles.md) | Documentation | Two-layer auth, containerization, Token Vault, cloud-native rationale |
| [Backend API Template](schemas/backend-api-template.yaml) | Schema | Backend service REST API endpoint template (two-layer auth model) |
| [Infrastructure Layer Template](schemas/infrastructure-layer-template.yaml) | Schema | Six-layer cloud infrastructure template (Gateway through Networking) |
| [Deployment Checklist](templates/deployment-checklist.md) | Template | Step-by-step cloud deployment checklist |
| [Security Audit Checklist](templates/security-audit-checklist.md) | Template | Security review checklist (Gateway auth, Token Vault, Container Runtime) |
| [Infrastructure Config Template](templates/infrastructure-config-template.yaml) | Template | Infrastructure configuration skeleton (all layers) |

## Pattern Summary

The deployment architecture decomposes into layers organized by **resource lifecycle and change frequency**:

| Layer | Role | Key Characteristics |
|-------|------|-------------------|
| **Tool Access Gateway** | Inbound authentication proxy, Token Vault | Two-layer auth: Gateway handles inbound OAuth2 from agents; Token Vault manages outbound credentials (rotation, revocation) |
| **Tool Service Runtime** | Containerized tool service execution | Pulls tool service image from container registry; runs in managed container environment |
| **Backend Services** | Domain-specific compute (search, indexing, retrieval) | Single-binary, dual-entrypoint (local/serverless) |
| **Access Control** | Token authorizer, usage plans, client keys | Per-client rate limiting; external agent platform support |
| **Processing** | Serverless function, API gateway (cloud-native auth) | Scale-to-zero; compiled binary for fast cold starts; second auth layer |
| **Data** | Object storage, shared filesystem, replication | Independent scaling; hot-cache for low-latency access |
| **Networking** | Virtual network, subnets, NAT, roles, security groups | Shared networking; changes rarely |

## How to Use This Reference

This repository is a **design reference**, not a runnable codebase. Suggested usage:

1. **Start with the architecture** — Read [`docs/architecture.md`](docs/architecture.md) to understand the layered decomposition and multi-cloud mapping. Identify which layers apply to your deployment and which cloud services map to your environment.
2. **Review the design principles** — [`docs/design-principles.md`](docs/design-principles.md) explains the trade-offs behind each infrastructure decision. Use this to evaluate whether the same trade-offs apply in your environment.
3. **Choose your cloud mapping** — Use the multi-cloud mapping table to select the concrete services for your target cloud provider. The architecture is designed so that swapping one provider for another changes the service implementation but not the layer structure.
4. **Adapt the templates** — The YAML templates under `schemas/` define parameterized backend API and infrastructure contracts with `{{placeholders}}`. Fork these and fill in environment-specific values.
5. **Use the checklists for operations** — The deployment and security checklists under `templates/` are directly usable as operational runbooks. Copy and customize for your infrastructure.

## Related Work

For guidance on designing the tool servers that connect to this infrastructure (tool contract schemas, thin server patterns, dual-mode transport), see the companion project **[MCP-tool-server-pattern](../MCP-tool-server-pattern/)**.

## De-identification Notice

This repository contains **generalized cloud deployment patterns, infrastructure templates, and operational checklists** informed by experience in industrial cloud environments. All employer-specific system names, internal URLs, proprietary configurations, and sensitive operational data have been removed. The patterns demonstrated here are applicable to any organization deploying agent-facing tool services on cloud infrastructure.

## License

Apache License 2.0. See [LICENSE](LICENSE).
