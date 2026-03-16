# Deployment Checklist

Step-by-step checklist for deploying an agent-facing tool service to a cloud environment. This checklist covers all layers — Tool Access Gateway, Tool Service Runtime, and the cloud infrastructure layers. Adapt terminology to your cloud provider and infrastructure framework.

> **Multi-cloud note**: This checklist is cloud-provider-agnostic. See `docs/architecture.md` for the AWS/Azure service mapping for each layer.

## Pre-Deployment

- [ ] **Index preparation**: Data indexes are built and uploaded to durable object storage
  - [ ] Index format validated
  - [ ] Object storage versioning enabled
  - [ ] Encryption at rest confirmed

- [ ] **Infrastructure configuration reviewed**
  - [ ] Infrastructure configuration values set for target environment (account, region, network CIDR)
  - [ ] Serverless function memory and concurrency limits appropriate for expected load
  - [ ] API gateway throttling limits configured
  - [ ] TTL enabled on pagination key-value store

- [ ] **Tool Access Gateway configuration reviewed**
  - [ ] OAuth2 identity provider URL and client IDs configured
  - [ ] Allowed scopes defined
  - [ ] Token Vault rotation schedule set
  - [ ] Token Vault credential types configured for downstream API Gateway auth

- [ ] **Tool Service Runtime configuration reviewed**
  - [ ] Tool service container image built, tagged, and pushed to container registry
  - [ ] Container resource limits (CPU, memory) set appropriately
  - [ ] Health check endpoints configured

- [ ] **Security review completed** (see [Security Audit Checklist](security-audit-checklist.md))

- [ ] **Execution roles follow least privilege**
  - [ ] Compute role: only object storage read, key-value store read/write (pagination), filesystem mount
  - [ ] API gateway: only invoke compute function
  - [ ] Tool Service Runtime: only call API Gateway endpoints, read Token Vault credentials
  - [ ] Tool Access Gateway: only validate tokens with OAuth2 provider, route to Tool Service Runtime
  - [ ] No wildcard resource identifiers

## Networking Layer Deployment

- [ ] Deploy `NetworkingLayer`
  - [ ] Virtual network created with expected CIDR and availability zone count
  - [ ] NAT gateway reachable from private subnets
  - [ ] Security groups created (compute SG, filesystem SG)
  - [ ] Verify filesystem SG allows mount protocol from compute SG only

## Data Layer Deployment

- [ ] Deploy `DataLayer`
  - [ ] Object storage created with versioning and lifecycle rules
  - [ ] Shared filesystem created with encryption at rest
  - [ ] Filesystem mount targets in each private subnet
  - [ ] Replication task created and tested
    - [ ] Manual replication execution succeeds
    - [ ] Files appear on shared filesystem at expected mount path
    - [ ] Schedule configured (e.g., hourly)

## Processing Layer Deployment

- [ ] Deploy `ProcessingLayer`
  - [ ] Serverless function deployed (compiled binary, ARM architecture)
  - [ ] Function attached to virtual network (private subnets, compute SG)
  - [ ] Shared filesystem access point mounted at configured path
  - [ ] Environment variables set (`INDEX_PATH`, `PAGINATION_TABLE`, `LOG_LEVEL`)
  - [ ] API gateway deployed with cloud-native authentication enabled (second auth layer)
  - [ ] All routes mapped to function integration (search + retrieval — no direct storage path)

- [ ] **Smoke test: health checks**
  - [ ] `GET /livez` returns 200
  - [ ] `GET /readyz` returns 200 (index loaded)

- [ ] **Smoke test: search and retrieval**
  - [ ] `POST /search` with a known query returns results
  - [ ] Pagination cursor works (request page 1, use cursor for page 2)
  - [ ] Content retrieval endpoint returns data (routed through API gateway, not direct storage)

## Access Control Layer Deployment (if applicable)

- [ ] Deploy `AccessControlLayer`
  - [ ] Token authorizer function deployed and configured
  - [ ] Usage plan created with appropriate rate limits
  - [ ] Client keys generated for each consumer
  - [ ] Test token exchange flow end-to-end

## Tool Service Runtime Deployment

- [ ] Deploy `ToolServiceRuntimeLayer`
  - [ ] Container registry accessible and image present with correct tag
  - [ ] Container image scanned for vulnerabilities (no critical findings)
  - [ ] Container runtime environment configured
    - [ ] CPU and memory limits set
    - [ ] Health check endpoint (`/healthz`) responding
    - [ ] Restart policy configured (on-failure)
  - [ ] Token Vault credentials injected (not embedded in image or env vars)
  - [ ] Container can authenticate to API Gateway using cloud-native credentials
  - [ ] Structured logging configured and logs flowing to centralized collector

- [ ] **Smoke test: Tool Service Runtime**
  - [ ] Container starts successfully and passes health checks
  - [ ] Container can reach API Gateway endpoint
  - [ ] Cloud-native auth from container to API Gateway succeeds

## Tool Access Gateway Deployment

- [ ] Deploy `ToolAccessGatewayLayer`
  - [ ] Gateway endpoint deployed with TLS (HTTPS only)
  - [ ] OAuth2 token validation configured
    - [ ] Valid tokens accepted (correct scopes, not expired)
    - [ ] Invalid tokens rejected with appropriate error codes
    - [ ] Expired tokens rejected
    - [ ] Insufficient scope tokens rejected
  - [ ] Token Vault operational
    - [ ] Outbound credentials provisioned for Tool Service Runtime
    - [ ] Rotation schedule active
    - [ ] Audit logging enabled for all credential access
  - [ ] Request routing to Tool Service Runtime confirmed

- [ ] **Smoke test: Gateway end-to-end**
  - [ ] External client with valid OAuth2 token can reach tool service through Gateway
  - [ ] Request flows: Client -> Gateway -> Runtime -> API Gateway -> Function
  - [ ] Response returns through the full chain
  - [ ] Invalid token is rejected at Gateway (does not reach Runtime)

## End-to-End Verification

- [ ] **Full data path test**
  - [ ] External agent authenticates with OAuth2 token at Tool Access Gateway
  - [ ] Gateway validates token and routes to Tool Service Runtime
  - [ ] Runtime processes tool call
  - [ ] Runtime authenticates to API Gateway with cloud-native credentials
  - [ ] Serverless function executes search/retrieval and returns results
  - [ ] Response propagates back through Runtime -> Gateway -> Agent

- [ ] **Local mode (stdio)**
  - [ ] Tool service starts without errors
  - [ ] All tools listed in tool discovery response
  - [ ] Each tool returns expected output with test input

- [ ] **Cloud mode (HTTP)**
  - [ ] Tool calls routed through full path: Gateway -> Runtime -> API Gateway -> Function
  - [ ] Responses match local mode output for same inputs
  - [ ] Two-layer auth confirmed working (OAuth2 at Gateway, cloud-native at API Gateway)

## Rollback Plan

- [ ] **Infrastructure rollback procedure documented**
  - [ ] Previous layer versions identified (diff run before deploy)
  - [ ] Layers should be rolled back in reverse dependency order: Gateway -> Runtime -> Access Control -> Processing -> Data -> Networking

- [ ] **Gateway rollback**
  - [ ] Previous Gateway configuration available
  - [ ] Token Vault credentials for previous version still valid

- [ ] **Tool Service Runtime rollback**
  - [ ] Previous container image tag identified in registry
  - [ ] Rollback to previous image tag tested

- [ ] **Compute rollback**
  - [ ] Previous function version/alias available for instant rollback
  - [ ] If using provisioned concurrency, verify rollback target has capacity

- [ ] **Data rollback**
  - [ ] Object storage versioning allows restoring previous index versions
  - [ ] Pagination store can be cleared (cursors are ephemeral)
  - [ ] Re-run replication task to restore previous index from object storage

- [ ] **Traffic cutover**
  - [ ] Gateway can be repointed to previous Tool Service Runtime instance
  - [ ] API gateway stage can be repointed to previous function version
  - [ ] DNS or client config can revert to previous endpoint if needed

## Post-Deployment

- [ ] **Monitoring configured**
  - [ ] Log groups created for Gateway, Tool Service Runtime, and serverless function
  - [ ] Metrics endpoint accessible (if applicable)
  - [ ] Alerts set for error rate thresholds (at both auth layers)
  - [ ] Alerts set for latency P99 thresholds
  - [ ] Alerts set for Token Vault rotation failures
  - [ ] Alerts set for container health check failures

- [ ] **Documentation updated**
  - [ ] Gateway endpoint URL recorded
  - [ ] OAuth2 provider configuration documented
  - [ ] Container image tag and registry URL recorded
  - [ ] API Gateway endpoint URLs recorded
  - [ ] Client key distribution documented
  - [ ] Runbook for common operational scenarios created

- [ ] **Tag release**
  - [ ] Git tag created (e.g., `v1.0.0`)
  - [ ] CHANGELOG updated
