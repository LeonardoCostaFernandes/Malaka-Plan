# AGENTS.md — Instructions for AI contributors

## Mission

Help build LABI as a secure, maintainable product for business visibility and personalised AI workflow systems. Optimise for verified customer value, not feature count or agent complexity.

## Mandatory working rules

1. Read README.md, ROADMAP.md and relevant documents in docs/ before changing architecture or product behaviour.
2. Treat documented proposals as proposals, not implemented facts. Clearly label assumptions, experiments, decisions and completed work.
3. Do not invent customer findings, search rankings, performance improvements, testimonials, integrations or benchmark results.
4. Do not copy code from third-party repositories without reviewing the exact licence, notices, dependencies and compatibility. Record findings in research/.
5. Keep secrets, credentials, personal data and client-confidential material out of source control, logs, prompts, examples and test fixtures.
6. Use fictional or explicitly sanitised data in examples and tests.
7. Design tenant isolation from the beginning. Never rely on a client_id filter alone as the only security boundary.
8. Apply least privilege to agents, tools, credentials and data access. Separate read-only operations from write operations.
9. Require explicit human approval for consequential external actions, including sending messages, publishing content, changing customer records, spending money or deleting data.
10. Do not allow an agent to grant itself permissions, bypass approval, alter audit records or access another tenant.
11. Prefer small, reviewable changes. Add tests and update documentation with behaviour changes.
12. Do not introduce paid services, telemetry, external data transfers or new infrastructure dependencies without documenting their purpose, costs, privacy implications and alternatives.
13. Do not claim a task is complete unless the relevant implementation and verification have actually succeeded.

## Architecture guidance

- Keep the client experience separate from orchestration and infrastructure concerns.
- Keep tenant-specific configuration and secrets outside the public repository.
- Make model providers, agent runtimes and integrations replaceable behind clear interfaces.
- Treat agent output and retrieved web content as untrusted input.
- Validate tool arguments and enforce permissions outside the language model.
- Record operational events with privacy-conscious audit logs.
- Provide timeouts, retry limits, rate limits, budget limits and safe failure behaviour.
- Design backup, restore, deletion and data-retention processes before production use.

## Definition of done

A change is ready for review when:
- its scope and acceptance criteria are met;
- relevant tests or manual verification are recorded;
- security and privacy implications are considered;
- documentation is updated;
- no secrets or real client data are included;
- limitations and unfinished work are stated honestly.

## Communication

Use clear English in project documentation. Explain trade-offs and distinguish verified facts from assumptions. Prefer a simpler, testable solution over a speculative multi-agent design.