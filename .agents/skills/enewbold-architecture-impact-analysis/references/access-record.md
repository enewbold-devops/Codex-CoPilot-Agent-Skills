# Access and identity worksheet

Copy applicable tables into the consuming solution profile or return inline for review. Reuse existing records by reference. Use synthetic aliases in shared artifacts. Keep protected details in the approved evidence system. Blank evidence never means PASS.

**Decision requested** — outcome, audience, exclusions, requested work now, target behavior later.

**Boundary** — system and mission owner, environment, cloud and region, tenant or subscription where relevant, information owner and handling decision, permitted storage and exchange, inherited controls and customer responsibilities.

**Baseline** — framework revision, approved ADRs, proposed deviations, effective date and review date.

## Operation scope

| Operation ID and boundary | Source → recipient, data and purpose | Side effects and state | Target tier and reason | Requested / evidenced access now | Allowed deliverable and exclusions |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## Identity and enforcement

Repeat for each trust hop, including delivery and asynchronous paths. Record the actor, subject and decision owner separately.

| Operation and hop | Actor, mode, trusted binding | Resource, action, environment | Required vs observed grant | Enforcement and negative test | Credential lifecycle owner |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## Gate evidence

Use PASS, FAIL, BLOCKED, NOT VERIFIED or justified N/A. Mark an untested capability NOT VERIFIED and its dependent step BLOCKED. Do not infer incident findings from either status.

| Operation and gate | Authority and scope | Source reference, version and date | Validity, coverage and gap | Status and reason | Owner, next evidence and due date |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**Handoff** — current disposition, safe next task, blocked tasks, applicable skills and tests, contract and decision references, independent reviewer, escalation and reclassification triggers.

## Example of a planning-only handoff

A reviewer asks for the requirements to compare a supplier assignment with an owner decision. Only fictional examples are in scope.

| Operation | Target | Work now | Next evidence |
| --- | --- | --- | --- |
| read_assignment | Tier 2 candidate, private request | Review the fixture shape only | Supplier owner confirms the configured read operation, account scope and grant |
| read_decision | Tier 2 candidate, existing decision | Describe the owner and time window | Resource owner confirms delegation and completeness |
| compare_right | Tier 2 candidate, request-bound join | Outline synthetic cases | Data owners confirm join and output handling independently |
| track_approval | Tier 3 candidate only if durable follow-up is required | Excluded | Process owner confirms persistence, approval, expiry and recovery requirements |

| Operation and hop | Identity and enforcement requirement | Example negative check |
| --- | --- | --- |
| read_assignment, client → MCP | Authenticate the reviewer and client for this API. Bind the tenant from trusted context. The worker is the subject | A reviewer in the same tenant requests another owner's record |
| read_assignment, service → supplier | Establish a separate approved credential for the target company. Vendor owner confirms supported authorization mode and rotation | A valid host identity has no supplier grant |
| read_decision, service → owner records | Bind the read to the receiving owner, object and date. Confirm the collector can see relevant alternatives | A limited listing omits an independent decision |
| compare_right, service → reviewer | Require separate permission to combine sources and show minimized results | An approved reader attempts to export to an unapproved audience |

The exact identity modes and actual grants are NOT VERIFIED. Live comparison is BLOCKED. Return requirements and test expectations only.
