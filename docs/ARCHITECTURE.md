# Proposed Architecture

**Status:** Initial design proposal. This is not a description of an already implemented system.

## Design goals

- Secure multi-client operation
- Clear separation between reusable platform services and tenant-specific workloads
- Replaceable model and agent-runtime providers
- Human approval for consequential actions
- Observable, cost-controlled execution
- Support for hosted, client-hosted and hybrid deployment where justified

## Logical components

### 1. Client experience
A web portal for onboarding, reports, workflow interaction, configuration and usage visibility. Access must be authenticated and authorised.

### 2. Control plane
Owns tenant lifecycle, user and role management, subscription metadata, provisioning, policy configuration and operational status. It should not need unrestricted access to client content.

### 3. Tenant runtime
A logically and technically isolated execution environment for each client. Isolation boundaries may include separate databases, credentials, storage namespaces, queues, runtime processes or infrastructure, depending on risk and scale.

### 4. Orchestration
Routes tasks to deterministic workflows, tools or specialised agents. The orchestrator enforces policies outside the model. The model must never be the security boundary.

### 5. Knowledge and integrations
Connectors to explicitly approved client sources and business tools. Each connector needs scoped credentials, documented permissions, retention rules and failure behaviour.

### 6. Observability
Privacy-conscious logs, traces, usage and cost metrics, error reporting and audit events. Avoid storing sensitive prompt or document content unless there is a documented need and suitable protection.

## Conceptual request flow

1. A user authenticates to the client workspace.
2. The API verifies tenant membership, role and requested action.
3. A policy layer checks data access, tool permissions and limits.
4. The orchestrator selects a workflow, model and permitted tools.
5. The task runs within the tenant boundary.
6. Consequential actions pause for an authorised human approval.
7. The system records an audit event and returns the result.

## Agent design

Start with one bounded assistant or workflow. Add specialised agents only when separate responsibilities, permissions or measurable performance justify them.

Each agent definition should specify:
- Purpose and non-goals
- Allowed inputs and data sources
- Allowed tools and permission scope
- Output contract and validation
- Human approval requirements
- Time, token, cost and retry limits
- Failure and escalation behaviour
- Evaluation tests

## Security requirements

- Tenant isolation enforced server-side
- Least-privilege service identities and credentials
- Secrets stored in a dedicated secret manager or protected environment
- Encryption in transit and at rest
- Strong authentication and session management
- Explicit consent and scoped connector access
- Input validation and output handling
- Prompt-injection defences for retrieved content and tool results
- Approval gates for external side effects
- Rate limits, quotas and budget controls
- Backups with tested restoration
- Documented retention, export and deletion procedures
- Incident response and access review

## Deployment options

### LABI-hosted
LABI operates the platform and tenant environments. This is likely the simplest initial managed-service model, but requires clear data-processing terms, isolation, operational security and support commitments.

### Client-hosted
The system runs in infrastructure controlled by the customer. This may suit specific data-residency or governance requirements but increases deployment and support complexity.

### Hybrid
Selected services are hosted by LABI while defined data processing or model inference occurs in client-controlled infrastructure. Boundaries and data flows must be explicit.

## Technology selection

Do not lock the project to a specific framework yet. Evaluate candidate technologies against:
- Licence and commercial-use rights
- Security posture and maintenance activity
- Extensibility and provider portability
- Deployment complexity
- Resource consumption
- Observability and testing
- Data handling and isolation
- Total cost of ownership

## Open decisions

- Initial application framework and database
- Tenant isolation level for the first pilot
- Identity provider and authentication model
- Agent runtime and orchestration framework
- Model routing and local-model support
- Hosting provider and deployment automation
- Monitoring, backup and secret-management stack