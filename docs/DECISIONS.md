# Architecture and Product Decision Log

This log records decisions so future contributors can understand what was chosen and why. Add new entries rather than silently rewriting history.

## D-001 — Separate LABI from PreceptorOS

**Status:** Accepted  
**Decision:** Maintain LABI as a distinct repository and product identity.  
**Reason:** LABI has a separate customer, commercial purpose and product roadmap.  
**Consequence:** Reusable agent-framework research may be shared conceptually, but product code and client data remain appropriately separated.

## D-002 — Managed-first hybrid business model

**Status:** Proposed direction; validate through pilots  
**Decision:** Begin with managed deployments and use repeated customer needs to guide later productisation.  
**Reason:** This enables early customer learning without prematurely building a broad self-service platform.  
**Consequence:** Prioritise onboarding, repeatability, isolation, monitoring and support before self-service features.

## D-003 — Two complementary product lines

**Status:** Accepted as product direction  
**Decision:** Organise the offer around LABI Visibility and LABI Business OS.  
**Reason:** One improves external discoverability and customer journeys; the other improves selected internal workflows.  
**Consequence:** Keep the product lines independently useful and allow customers to adopt either.

## D-004 — Evidence before outreach

**Status:** Accepted  
**Decision:** Personalised outreach must use verified, dated observations and must not present hypothetical improvements as existing defects.  
**Reason:** Trust and credibility are essential to the sales approach.  
**Consequence:** Audit outputs should retain evidence, source and confidence.

## D-005 — Human approval for consequential actions

**Status:** Accepted design principle  
**Decision:** External side effects such as sending messages, publishing content, changing customer records or deleting data require an authorised approval step.  
**Reason:** Language models can make mistakes and should not independently exercise business authority.  
**Consequence:** Approval is enforced by application policy, not merely by prompt instructions.

## D-006 — Public repository hygiene

**Status:** Accepted  
**Decision:** Keep this repository free of secrets, personal data and confidential client information. Use fictional examples and external secret storage.  
**Reason:** The repository is public and intended for collaboration.  
**Consequence:** Contributors must follow AGENTS.md and SECURITY.md.

## Pending decisions

- First customer segment and pilot use case
- Initial technology stack
- Tenant isolation implementation
- Hosting and data residency
- Agent framework selection after comparative evaluation
- Pricing and service-level commitments