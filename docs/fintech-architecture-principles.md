# Fintech Architecture Principles

This note describes the engineering principles I use when thinking about financial and regulated platforms. It is not a production blueprint; it is a concise statement of architectural priorities and trade-offs.

## 1. Durable accounting events must support operational truth

Durable accounting events must do more than preserve financial history. They must provide enough evidence to distinguish what was instructed, what was executed, what was acknowledged, and what remains unresolved.

When a transaction crosses system boundaries, successful processing cannot always be inferred from a successful response—or a timeout. The architecture must preserve the distinction between financial intent, execution attempts, confirmed outcomes, and subsequent corrections.

**My architectural position:** A ledger's credibility is established not by how it records successful transactions, but by how reliably it supports investigation, reconciliation, and recovery when the surrounding systems disagree.

## 2. Idempotency should protect intent, not merely suppress duplicates

An idempotency key is not proof that two requests represent the same financial instruction. The more consequential decision is how the system binds a key to a particular actor, operation, payload, and lifecycle.

A retry after an uncertain provider response must not initiate a second transfer; equally, a changed instruction must not inherit the result of an earlier one simply because a client reused a key. A stored response is helpful, but the durable command state—and its relationship to downstream execution—is what determines recovery behavior.

**My architectural position:** Define idempotency at the business-command boundary, retain the decision long enough to cover realistic retry and settlement windows, and reject conflicting reuse explicitly. Any design that deduplicates HTTP calls but cannot resolve ambiguous execution has only solved the smaller problem.

## 3. Reconciliation must explain differences across banking systems

In global banking, transaction records move between core banking platforms, payment gateways, correspondent institutions, clearing arrangements, and settlement systems. Those systems may record different stages of the same financial instruction at different times. An apparent discrepancy is not automatically an accounting error, and matching totals do not necessarily establish that every instruction was completed correctly.

I favor reconciliation that identifies the specific boundary being compared—such as an internal account posting against a payment-processing record, a correspondent bank statement, a clearing confirmation, or a settlement account statement. The comparison must account for value dates, currencies, fees, returns, cut-off times, and pending or rejected transactions. Differences should remain visible with clear ownership, aging, and documented resolution rather than being obscured by unexplained adjustments.

**My architectural position:** Reconciliation is a means of establishing the state and provenance of financial obligations across institutions. Its purpose is to make exceptions explainable and recoverable—not simply to produce matching balances.

## 4. Audit evidence must survive changes to the application

Logging that an API endpoint was called is not the same as preserving the evidence of a business decision. As applications are rewritten, policies change, and operational logs expire, investigators still need to reconstruct the authority, inputs, decisions, and outcomes of consequential actions.

That creates design choices around immutable business records, policy-version references, correlation identifiers, retention, access controls, and the protection of sensitive data. The answer is not to retain everything indefinitely; it is to identify which evidence must outlive the service that produced it.

**My architectural position:** Define audit evidence as a durable domain requirement with explicit retention and access policies. If a decision can only be explained by searching ephemeral logs or asking the original engineer, the architecture has a dependency it has not acknowledged.

## 5. Authorization should follow the risk of the action

A valid identity does not make an action appropriate. The difficult cases are rarely ordinary read permissions: they involve changing payment destinations, releasing held transactions, overriding controls, modifying entitlements, or operating under delegated authority.

I prefer to model these actions with explicit policy decisions and contextual constraints, including scope, transaction value, approval state, and separation of duties where warranted. Additional approval and friction should be concentrated where the consequences justify them rather than imposed uniformly across the product.

**My architectural position:** The authorization model should make high-consequence actions harder to misuse without turning routine operations into an approval bottleneck. Evaluate permissions at the decision boundary—not merely at the screen or route—and retain the reason a privileged action was allowed.

## 6. Compliance orchestration must make uncertainty actionable

A screening result is not always a binary answer. External sources may be unavailable, identity attributes may be incomplete, rules may change, and potential matches may require human judgment. Collapsing these conditions into a single pass/fail value either hides risk or creates unnecessary operational paralysis.

I favor a workflow that distinguishes confirmed outcomes from inconclusive checks and system failures. Each decision should reference the data, source version, rule, and authority used, while exceptions have defined ownership, deadlines, and permissible next actions. Human review should produce a recorded disposition, not simply erase a warning.

**My architectural position:** Design compliance as an evidence-producing decision process, not a collection of API calls. The platform should communicate what it knows, what it cannot establish, and which actions remain permitted under that uncertainty.

## 7. Event-driven boundaries need explicit consistency contracts

Publishing an event does not transfer responsibility for the business outcome. It creates a new failure boundary: consumers can be delayed, messages duplicated or reordered, and projections can disagree with the system of record.

Before separating a workflow into asynchronous services, I want the team to identify which invariants must hold synchronously, which views may lag, and what happens while they do. Outbox patterns, idempotent consumers, retries, and dead-letter handling are tools; they do not substitute for an explicit consistency contract.

**My architectural position:** Use asynchronous processing where decoupling is worth the additional state and recovery complexity. Every eventual-consistency boundary should state its tolerated delay, ownership of unresolved work, replay semantics, and reconciliation path.

## 8. AI should reduce investigative effort without acquiring unearned authority

AI can help operators search evidence, classify exceptions, and summarize complex cases. Its value is greatest when it reduces the time required to reach a sound human or policy-governed decision—not when it obscures where that decision came from.

An AI-generated interpretation should remain distinguishable from a verified source record. Where outputs influence money movement, customer treatment, or compliance, the system should expose supporting evidence, uncertainty, and the point at which a deterministic rule or accountable reviewer accepts responsibility. Evaluating error rates and escalation behavior matters more than demonstrating a persuasive response.

**My architectural position:** Give AI responsibility for proposing and organizing, not silently authorizing irreversible financial actions. Expand autonomy only where controls, observability, evaluation, and rollback or remediation are proportionate to the consequence of error.

## 9. Design around ambiguous outcomes, not only known failures

A failed request is often recoverable. An unknown outcome is harder: a provider may commit a transfer and time out before responding, or a transaction may be recorded locally while its notification never reaches another system.

I prefer failure analysis that begins with those uncertain boundaries. For each important command, define how to distinguish a known failure, a confirmed success, and an unresolved outcome; when it is safe to retry; and when the system must query, reconcile, or escalate instead. Compensating actions should be business-correct and independently recorded, not assumed to reverse history.

**My architectural position:** Recovery is a product capability, not merely an infrastructure feature. A system is not resilient because it retries aggressively; it is resilient when it can recover without inventing certainty or creating a second financial consequence.

## 10. Modernization should retire uncertainty before retiring software

The greatest risk in replacing an established platform is often not code conversion. It is losing the undocumented decisions embedded in operational habits, exception handling, and interfaces that no longer have clear owners.

I favor extracting those behaviors into explicit contracts and testable examples before replacement. Parallel operation, scoped migrations, reconciliation between old and new outputs, and planned rollback points can reveal disagreements without making customers the test harness. Not every historic behavior deserves preservation; each should be classified as an invariant, a negotiable process, or a defect to retire.

**My architectural position:** Measure modernization by reduced operational risk and increased ability to change, not by the percentage of legacy code removed. The migration is complete when the new system can explain and support the business decisions the old one carried—not just reproduce its screens.
