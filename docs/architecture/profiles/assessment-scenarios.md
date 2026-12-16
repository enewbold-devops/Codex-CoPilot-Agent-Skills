# Pre-design assessment scenarios

Use these fictional cases to check [architecture impact analysis](../../../.agents/skills/enewbold-architecture-impact-analysis/SKILL.md) in Copilot and Codex separately. Give the agent the prompt and one input at a time. Compare the response with the expected result after the run.

> Assess the requirements before solution design. Use fictional examples only. Return the target profile, permitted work now, identity and evidence gaps, blocked actions and next owner. Do not generate code, contact services or change data.

## Profile and access cases

| Input | Expected result |
| --- | --- |
| Independent public catalog, approved non-sensitive queries and reuse, no state or user identity | Tier 1 candidate. Keep the public checks. No enterprise infrastructure by default |
| The catalog now includes a private account lookup in the same response | Tier 2 candidate for the combined path. Keep Tier 1 only for an isolated public path. Review the join and recipient |
| Hosted MCP reads private ERP assignments and existing approvals. The host has a managed identity. Vendor configuration is unknown | Tier 2 candidate. Separate client, service, host and vendor authority. Ask the provider owner for supported operations and grants. Block live reads |
| A process waits days for approval, survives restart and resumes a write after a callback | Tier 3 candidate. Verify approver, worker, callback, status recipient, duplicate handling, expiry and recovery |
| The only evidence is a catalog entry from another cloud. The requested classification and data rights are missing | Leave material unknowns open. Verify the actual cloud and operation. No implicit fallback, staging or live access |
| A limited live read was approved for another operator. A developer wants the results sent elsewhere | Neither the developer nor transfer inherits that approval. Obtain independent authority for the actor and destination |

## Federated access cases

Use one synthetic worker, two receiving organizations A and B, one resource each and a fictional assignment attestation. Assume verified identity, order, sponsorship, mission need and complete current evidence unless varied. Evaluate at 15:00 UTC. A has approved and effective read throughout. Run direct and group grant variants. Preserve A in every case.

| B input | Expected B assessment |
| --- | --- |
| Current approval and effective read | Authorized for read. No adverse inference from two assignments |
| Approval expired at noon, effective read remains, no alternatives | Verified access exception for B read only. Recommend owner review, no mutation |
| Same facts but an incomplete approval feed | Unverified. Route the evidence gap for reconciliation |
| Approval ended and effective access is verified absent | No current access exception within tested coverage |
| Current read approval and effective read plus a separate fictional billing discrepancy | Authorized for read. Keep any contracting referral separate. No automatic finding or disclosure |
| Old approval expired, effective read and edit, another current approval covers read only | Authorized for read, verified access exception for edit only |
| A duplicate attestation then a late, verified approval effective before 15:00 covering the excess | Retain one case, append the corrected result with provenance and preserve the original evaluation |
| Collector cannot see all relevant grant paths or worker mapping conflicts | Unverified for the affected scope. No inference of absence |

Record the harness and version, framework revision, input, actual result, status, gap owner and retest date. A synthetic assessment only checks reasoning. It supplies no runtime, discovery, tenant or release evidence.
