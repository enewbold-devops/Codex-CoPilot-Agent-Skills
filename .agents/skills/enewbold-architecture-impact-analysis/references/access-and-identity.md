# Assess access before scaffolding

Use this procedure for protected, mixed, durable or uncertain work. Use the existing Tier 1 assessment alone for clearly public opportunities. Record the result in the consuming solution profile using the [worksheet](access-record.md). For analysis-only requests return the record inline. Keep restricted evidence in its authorized location.

## 1. Split the work into operations

Start with the user outcome and list each read, mutation, transfer, approval, background step and publication separately. Include the sensitivity of query inputs, joins, derived results, logs and destinations. Use stable operation IDs. Split public and protected paths only where data, identity, state and execution really are isolated. Preserve accepted ADRs and surface conflicts.

Choose the candidate [solution profile](../../../../docs/architecture/profiles/README.md) for the intended behavior of each boundary, even if today's exercise is offline.

| Intended behavior | Candidate | Decisive question |
| --- | --- | --- |
| Independent public reads | Tier 1 | Are source rights, permitted inputs, outputs and read semantics all established, with no private identity or durable dependency? |
| Protected request or bounded business write | Tier 2 | Can one authorized request complete the work with only approved integration state? |
| Durable process | Tier 3 | Must the system own pending decisions, asynchronous work, recovery or multi-step effects across requests? |
| Material facts unknown | Unresolved | Which missing fact changes the choice, and who can resolve it? |

Reading an existing decision does not mean operating an approval workflow. An encrypted token store alone does not require Tier 3. A fixture, read-only flag or public front end does not lower a protected target's tier. Record the highest required controls on each shared path and escalate mixed designs for ADR review.

## 2. Set the engineering access limit

Record both requested and evidenced scope per operation and environment. These working labels describe tasks. They confer no permissions and do not imply one another. Intersect the user mandate, documented authority, data-handling rules, actual technical permissions and role limits. A tool being available proves none of the others.

| Scope | Work within that scope | Evidence to check |
| --- | --- | --- |
| Review | Inspect permitted docs and existing artifacts, propose requirements and gaps | Source access and permitted audience. No service calls or code generation for a planning-only request |
| Simulate | Exercise isolated synthetic fixtures offline when requested | Approved fixture scope, fake identities, no live endpoints, secrets, real records or network fallback |
| Sandbox | Test named nonproduction operations | Environment, data, test principal, allowed actions, isolation and cleanup. A sandbox write needs its own scope |
| Observe | Read a bounded live sample | Named owner and authority, exact objects, fields, interval, volume, collection path, output location, retention and stop conditions |
| Change | Execute a specific consequential action, including provisioning, granting access, deployment or release | Explicit action and target authority, operator, preview, impact, recovery or compensation, audit and independent post-check |

Separate editing repository files from exercising a deployed operation. A code change never extends live access. Authorization to observe one source does not permit a second source, export, cross-boundary join, notification or change. Record each transfer separately. If a prerequisite fails, stop that portion, identify the owner and next evidence, and continue only work already in scope. Never promote automatically after tests pass.

## 3. Map identity at every trust boundary

Start with the human or service initiating a request. Trace the client, MCP resource server, host workload, each downstream API, any worker or callback, and the result recipient. Keep developer, build, deployment, reviewer, approver, operator and emergency access distinct from runtime access. Distinguish the subject under review from the collector. Omit irrelevant actors with a reason.

- For each hop name the source of trusted identity, environment, tenant and account binding, target resource, operation, minimum rights, effective grants and enforcement point. Resolve identity from validated context before credential selection. Never trust a prompt, email address, tool argument or UI selection as authority.
- For delegated access check both the caller's object rights and the application's delegated scope. For app-only access verify workload permissions, resource restrictions and who may initiate or consume the result. Recheck authorization on every protected request, resume, callback and result lookup.
- For tokens validate the issuer, signature, audience, lifetime, tenant, subject, authorized client and required scopes or roles as applicable. Obtain separate credentials for downstream resources through an approved mechanism. Never forward the inbound MCP bearer token. Record consent owner, storage, rotation, revocation and loss-of-access behavior without values.
- For an Azure-hosted MCP service, separate inbound authentication, managed identity to Azure dependencies and vendor API access. Verify the ERP edition, configured entity or inquiry, supported grant, tenant/company restrictions, role, version, schema and test authority. Neither a managed identity nor a catalog entry proves vendor acceptance. If unverified, describe an attestation fixture and leave integration blocked.
- Verify cloud, service, region, API version, route, audience, support, licensing, consent, caller visibility and completeness separately. Check Graph, workload REST, audit and external APIs independently. Never substitute a commercial endpoint when a required cloud lacks evidence.

For Microsoft integrations consult current [access models](https://learn.microsoft.com/en-us/graph/auth/auth-concepts), [claim validation](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation), [national clouds](https://learn.microsoft.com/en-us/graph/deployments) and operation-specific documentation. Check [MCP security guidance](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) for token handling. Record version, date, scope and remaining uncertainty.

## 4. Hand off only the bounded work

Route protected identity to tenant security review where applicable, approved Azure dependencies to Azure identity review and material changes to the Principal Engineer. Use the [mission review](mission-review.md) only when reconciling independently owned authority and effective rights.

Return the smallest permitted deliverable, tests, exclusions and next decision. Link each approved operation to its profile, access record and contract revision. Keep unsupported operations in the gap list. Reassess when data, environment, owner, authority, destination, side effects, credentials or durability change. Distinguish architecture approval, operational permission and release readiness.
