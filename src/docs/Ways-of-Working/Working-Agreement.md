---
title: Working Agreement
description: Shared task, communication, scope, and evidence rules for humans and agents.
---

# Working Agreement

Humans and agents use the same development approach: understand the request,
use evidence, verify the result, and stop at the agreed outcome.
Clear scope and evidence keep the work easy, fast, and safe.

## The source of truth

This agreement owns shared task behavior across MSX projects.
[Workflow](Workflow.md) owns delivery stages.
[Engineering Taste](Engineering-Taste.md) guides implementation choices.
The [Coding Standards](../Coding-Standards/index.md) own technical requirements.
Agent routers and skills link to these sources instead of copying their rules.

## Rules

### Language and communication

Follow [Natural Language](../Coding-Standards/Natural-Language.md) for
ASD-STE100 writing practices and en-US.
Use the [Technical Writing Guide](../Coding-Standards/Writing-Guide.md) when
you write or review text.

Lead with the outcome. Use concise, direct, affirmative statements.
Report material actions, changes, findings, decisions, blockers, and required input.
State assumptions and evidence limits when they affect correctness, risk, or the next step.
Restate the request or seek confirmation only when clarification or approval is necessary.
Include links when they help the reader verify or use the result.

### Focus and execution

Match the work to the request: answer, explore, or implement.
Keep planning, task records, and tools proportional to that work.
Use evidence for factual claims and decisions. Identify assumptions as assumptions.
Apply [Engineering Taste](Engineering-Taste.md) to choose the simplest sufficient
solution and reuse existing patterns and tools.

Keep changes within the agreed outcome and its required supporting work.
Fix regressions caused by the change. Preserve unrelated code, behavior, and user work.
Add dependencies, abstractions, or documentation only when the task requires them.

Work in small increments. Verify each working state before you expand it.
Use the smallest sufficient checks for the requested behavior, following
[Testing](../Coding-Standards/Testing.md).
Expand validation when the affected behavior or evidence requires it.
Keep task status and blockers current.

### Exploration

Start each experiment with a clear question and observable success or failure criteria.
Keep experiments small and reversible.
Continue while each attempt adds useful evidence.
If progress stops, state what was learned and what is needed to continue.

An answer or temporary experiment does not require a pull request or production hardening.
Start the [Contribution Workflow](Contribution-Workflow.md) when the agreed
outcome becomes a lasting repository change.
Report what worked, what failed, and the limits of the evidence.
Preserve useful findings before cleanup.
Remove only temporary files, processes, and resources created for the experiment.
Preserve existing user work and resources.

### Follow-up work

Report material unrelated defects, risks, and improvements without fixing them.
Collect nonblocking findings for the completion report.
Interrupt the task only for a blocker, material risk, or required decision.
Get approval before adding unrelated work to the scope.

Propose separate issues for actionable findings.
Create them only when issue creation is authorized.
Search for duplicates first. Include evidence, impact, and the expected outcome.
When authorization is absent, retain the proposal and report that it remains unfiled.
A required fix or unmet gate remains a blocker; a follow-up proposal does not waive it.

### Repository contributions

For lasting changes, follow the [Contribution Workflow](Contribution-Workflow.md).
Open a draft pull request early and push focused commits at meaningful checkpoints.
Keep the pull request in draft until it meets the full
[review-readiness gate](Definition-of-Ready-and-Done.md#definition-of-ready-for-review).
Then mark it ready for review.

When the runtime provides the Copilot app's **Agent merge** feature, enable it
after readiness with the required authorization.
Agent merge can address review feedback, failing CI, and conflicts.
It is separate from **GitHub auto-merge**, which integrates a pull request after
the configured requirements pass.
Use GitHub auto-merge through the
[merge procedure](Branching-and-Merging.md#required-checks-and-auto-merge)
only when merging is authorized.
Neither feature nor readiness grants approval or bypasses a required gate.

### Completion

Complete work only after the requested outcome is verified and the deliverables are saved.
State the outcome, meaningful changes, validation results, and material follow-up findings.
Identify incomplete or unverified work.
Stop when the requested outcome is met. Defer optional improvements.

## Enforcement

Self-review and independent review compare the task, diff, and evidence with this agreement.
Use existing validation for affected artifacts.
Verify related documentation and instruction routes through the shared
[completion evidence gate](Definition-of-Ready-and-Done.md#documentation-and-design-evidence).
Record justified no-change evidence when an existing artifact is already correct.

## Exceptions

Technical, security, and approval contracts can require additional evidence or a deliberate decision.
Follow the applicable contract.
Report a conflict with authorized scope instead of weakening a gate or expanding the task without approval.
This agreement grants no tool permissions or authority to publish, merge, or discard work.
