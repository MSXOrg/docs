---
title: Workshop Handbook
description: Planning specification and DevOps coverage review for Workshop Handbook v1.
---

# Workshop Handbook

**Proposed outcome: Publish Workshop Handbook v1, the MSX DevOps way of working.**

The [agreed alignment specification](https://github.com/MSXOrg/docs/blob/00a8596d33559560588846260f612f26a8058f7c/planning/Workshop-Handbook.md) is the baseline for [MSXOrg/docs#316](https://github.com/MSXOrg/docs/issues/316). This working draft adds a [DevOps lifecycle](#the-msx-devops-way-of-working) and a [review of gaps in v1](#devops-coverage-for-v1). These proposals do not change the agreed requirements, the delivery backlog, or the published standards.

[Business outcomes](#business-requirements) | [Stakeholder needs](#stakeholder-requirements) | [Requirements](#requirements) | [Acceptance criteria](#acceptance-criteria) | [Capture a request](#from-a-request-to-a-requirement) | [Documentation map](#documentation-map) | [Planning](#from-continuous-testing-to-continuous-planning) | [Recovery](#from-signal-to-verified-recovery) | [Examples](#examples-across-initiatives) | [Alignment](#alignment-with-published-msx-guidance)

## Purpose

A team that starts or takes over a product or service needs to know what to build, how to deliver it, and how to keep it useful and reliable. The first edition should guide that team from discovery to retirement. Testing supplies evidence throughout this work.

MSX products give consumers a way to state what they need. Each product demonstrates that it delivers the agreed result and continues to do so throughout its support period.

## Principles

**You build it, you run it, you improve it.** The team that delivers the product remains responsible for the consumer's outcome. It supports users, restores service, learns from failures and successes, and decides when to replace or retire the product.

**Test behavior, not implementation.** Use the strongest direct evidence of the result the consumer needs.

**Share what works.** Inherit common practices by default. Explain differences where they apply.

**Verify the whole product.** Shorten the wait for evidence without reducing what each change must prove.

**Deliver continuously, release deliberately.** A verified product is ready to ship. Verification alone does not authorize publication or deployment.

**Keep checking after release.** Record what happened, assess it separately, and use the evidence to improve the product.

**Use feedback to guide planning.** Continuous planning defines the intended outcome. Continuous testing checks whether the product delivers it. Consumers can reveal a new need even when every test passes.

## Problem

A team can verify a release and still lack a way to decide which need comes first, who responds to an interruption, or when to end support. A list of practices does not tell a new maintainer what to do in these situations.

A successful build says little about whether a consumer can use the product. Even a successful consumer test establishes a result only for the version, environment, and time examined. A dependency, platform, or service can change after release without a change to the product.

Tests cover known expectations. Using a new version can change how consumers work and reveal a task that the existing requirements do not cover. A process that only collects failures misses these opportunities.

When repositories copy shared rules, a change to the original rule leaves several copies to reconcile. When failures appear only in individual logs, maintainers cannot reliably tell which products stopped working or whether a correction restored service.

## Scope and purpose

MSX is a shared workshop. The **Workshop Handbook** lives in [MSXOrg/docs](https://github.com/MSXOrg/docs). It collects the values, principles, and practices that guide work across projects. An initiative can use different tools and techniques without losing what it shares with the rest of the community.

Practices can travel in both directions. A project can try an approach locally. When it proves useful across projects, the initiative can adopt it. When it applies across initiatives, MSX can make it a shared default. Keep the explanation at the broadest scope where it holds true.

These are open-source practices for one community, not a hierarchy of approval authorities. One maintainer can fill all the roles below. A role identifies the work, not a separate person or team.

**Product:** A set of capabilities that meets a specific need for a customer or consumer. The product includes the software or service, its supported interfaces, and the documentation consumers need to use it.

**Agreed scope:** Standards, documentation, product verification, release decisions, monitoring of supported versions, and the use of test results, operational evidence, and consumer feedback in planning.

**Proposed scope for v1:** Connect the existing guidance into one way of working. Give a team enough information to discover a need, choose an outcome, design and deliver a change, operate and maintain the product, improve it, and end support. Prefer a usable path through the whole lifecycle to detailed instructions for every tool.

**Out of scope:** Prescribing a language, test framework, hosting provider, or monitoring service. The specification does not require products to collect usage data from consumers. The first edition does not require a central compliance platform, a separate operations team, or automation of every decision.

### How standards pass from MSX to repositories

```mermaid
flowchart TD
    msx["MSXOrg<br/>Workshop Handbook"]
    msx --> leftGroup["Initiative"]
    msx --> centerGroup["Initiative"]
    msx --> rightGroup["Initiative"]
    leftGroup --> leftRepos["Project or product<br/>repositories"]
    centerGroup --> centerRepos["Project or product<br/>repositories"]
    rightGroup --> rightRepos["Project or product<br/>repositories"]
```

The arrows show the default inheritance path. Follow them upward to find the sources, then downward to apply the guidance. A product can span several independently released components. Its verification covers the interactions that consumers rely on, not just the contents of one repository.

## The MSX DevOps way of working

Use the existing [Workflow](https://msxorg.github.io/docs/Ways-of-Working/Workflow/) as the path through the handbook. **Continuous** means that the team repeats a practice at appropriate intervals and in response to change. The practices overlap. They are not separate approval stages, and not every decision is automatic.

```mermaid
flowchart TD
    goals["Vision and objectives"] --> discover["Discover a consumer need"]
    discover --> plan["Plan the next outcome"]
    plan --> design["Define the behavior and design a small change"]
    design --> develop["Develop and test"]
    develop --> integrate["Review, integrate and verify"]
    integrate -->|Correction| develop
    integrate -->|Verified| deliver["Keep the product ready to ship"]
    deliver -->|Release authorized| release["Make the version available"]
    deliver -->|Deployment authorized| deploy["Apply the approved change"]
    release --> operate["Operate and support the product"]
    deploy --> operate
    operate --> maintain["Maintain the product"]
    maintain -->|Preventive work| plan
    maintain -->|After the support transition| retire["Retire the product or version"]
    operate -->|Interruption| restore["Restore service and verify the consumer task"]
    restore --> feedback["Assess feedback and impact"]
    operate -->|Service health| feedback
    release -->|Consumer experience| feedback
    integrate -->|Trends| feedback
    feedback --> learn["Learn and improve"]
    learn -->|New needs| discover
    learn -->|Changed priorities| plan
```

**Capture, Refine, and Plan.** Start with a consumer task, an objective, or evidence of a problem. Compare the expected benefit, urgency, risk, and available capacity. State what to do now, what to defer, and what evidence would change the decision.

**Build and Review.** Continuous development connects design, small experiments, behavior-based test-driven development, review, and refactoring. Integrate small changes frequently. Correct a regression in the open change. If the main branch stops working, restore it before adding unrelated changes.

**Ship.** Continuous delivery keeps a verified product ready to ship. Release and production deployment are separate decisions, not two mandatory steps. One review can authorize both when it covers both effects. A package can reach a consumer without the team deploying it. A service can run a change before consumers can use it.

**Operate and improve.** Record failures and missed observations promptly. Restore an interrupted service without waiting for the next planning review. Assess causes separately. Use consumer experience, recurring work, operating costs, and reliability trends to adjust priorities. Plan the transition for affected consumers before support ends.

Security, privacy, compliance, quality, documentation, collaboration, and measurement apply throughout. People and agents use the same guidance. Identify the owner of each decision, what an agent can do, and what needs independent review.

### Six questions for each practice

MSX defines the shared outcome. The initiative describes its usual method. The product identifies its operation, limits, owner, and any local differences. Link to these sources instead of copying them.

| Question | Example: maintain a reliable report service |
| --- | --- |
| Why do we do this? | Consumers need the report before they can complete their daily work. |
| What result do we expect? | Consumers receive a correct report within the agreed time. |
| Who is responsible? | The service team names the maintainer who responds and the contact for escalation. |
| How do we normally do it? | Repeat a safe consumer task on the supported version and review the results over time. |
| What evidence shows that it works? | Compare correct, timely results with the service objective. Show failed and missing observations separately. |
| What happens when it does not work? | Notify the owner, assess impact, restore service, and repeat the task. Bring recurring problems to planning. |

## Business requirements

Business requirements explain why the work matters. The outcome owner agrees on the baseline, target, and observation period before claiming an improvement. The measures below identify what to compare, not results already achieved.

| ID | Intended outcome | Evidence of value |
| --- | --- | --- |
| BR1 | Reuse shared practices without maintaining copies across repositories. | Compare the share of repositories with current assessments. Distinguish intentional local choices from unexplained gaps. |
| BR2 | Shorten delivery time without increasing the risk of a failed change. | Compare time to first failure, complete verification, and delivery alongside the rate of failed changes. |
| BR3 | Reduce interruptions to supported consumer tasks. | Compare time from detection to verified recovery and the share of supported scenarios with current, successful results. |
| BR4 | Invest in changes that solve real consumer problems. | Compare the original task and its agreed measure before and after release. Confirm the result with the affected stakeholders. |

For BR3, count each required combination of scenario, version, and environment. Include missing observations in the total. Report failures, slow operations, and missing evidence separately.

## Stakeholder requirements

Stakeholder requirements state what a person or group needs to accomplish. A suggested feature is one possible solution, not the need itself.

| ID | Stakeholder | Need | Business outcome | Acceptance |
| --- | --- | --- | --- | --- |
| SR1 | Initiative maintainer | Identify which standards apply and which repositories need a correction. | BR1 | [AC1](#ac1) |
| SR2 | Contributor or reviewer | Determine whether the exact proposed change works across the product and see any missing evidence. | BR2 | [AC1](#ac1), [AC2](#ac2) |
| SR3 | Consumer or integrator | Evaluate a preview safely and use matching instructions for any supported release. | BR2, BR3 | [AC2](#ac2) |
| SR4 | Product maintainer | Distinguish an observed failure from a missed check and confirm recovery. | BR3 | [AC3](#ac3) |
| SR5 | Consumer | Describe an unmet need even when the current version works as documented. | BR4 | [AC4](#ac4) |
| SR6 | Product owner | Choose which needs to address and learn whether the delivered change helped. | BR4 | [AC4](#ac4) |

## Requirements

[Functional requirements](#fr1) describe observable behavior. [Non-functional requirements](#nfr1) set measurable quality conditions. Each named scenario illustrates one requirement. [Acceptance criteria](#acceptance-criteria) connect several requirements to a stakeholder outcome.

These requirements describe the proposed MSX defaults. A repository that adopts them can state what it does differently and why. Within the resulting scope, **MUST** identifies what has to be true to claim that the requirement is met. A different choice is not evidence that the original requirement passed.

### Requirement: FR1 - Find the applicable standards {#fr1}

Each participating repository and initiative MUST declare what it inherits. By default, the repository links to its initiative's guidance and the initiative links to MSXOrg/docs. One link to the parent is sufficient when all its defaults apply.

#### Scenario: A contributor starts in a product repository

- **Given** a repository declares its initiative and the initiative declares MSX,
- **When** a contributor or agent follows the links from the repository,
- **Then** the reader can find the source of each applicable practice without a local copy.

### Requirement: FR2 - Distinguish adoption from compliance {#fr2}

The initiative's assessment history MUST distinguish each repository's adopted and latest applicable standards from what was actually checked. Each assessment identifies the repository revision, applicable source revisions, scope, date, result, and evidence. A change to a requirement or relevant product behavior invalidates only the affected evidence.

#### Scenario: A requirement changes after an assessment

- **Given** a repository met the previous requirement,
- **When** the published requirement changes,
- **Then** the previous result remains available with its original scope.
- **And** the changed requirement needs reassessment, not an assumed pass or failure.

### Requirement: FR3 - Verify the consumer's outcome {#fr3}

Each behavioral change MUST start with a test that demonstrates the gap between the observed effect and an independently defined expectation. The test exercises the supported interface. A refactor that preserves the contract requires no change to that expectation.

#### Scenario: The service accepts a request but never delivers the result

- **Given** a consumer expects a completed result,
- **When** the service accepts the request but the result is absent at the agreed deadline,
- **Then** verification fails and identifies the missing result.

### Requirement: FR4 - Run the complete product suite {#fr4}

Every pull request (PR) revision and each merged result MUST run the complete product suite, including all live integrations and documentation checks. Supported scenarios and targets determine coverage, not the files that changed.

#### Scenario: A documentation change exposes an undeclared dependency

- **Given** a PR changes only documentation,
- **When** a live integration fails,
- **Then** the PR remains in draft and identifies the failed interaction.

### Requirement: FR5 - Reserve stable release authority {#fr5}

A new stable release MUST start from a reviewed merge into the protected default branch with a decision to release. A PR run cannot change the stable version that consumers discover. A manual retry can only resume the original approved release.

#### Scenario: A preview passes every check

- **Given** an approved prerelease from an open PR,
- **When** a consumer requests the current stable version,
- **Then** the consumer still receives the previous stable release.

#### Scenario: Publication stops before completion

- **Given** a reviewed merge authorized a stable release and publication failed,
- **When** the maintainer retries after another change has merged,
- **Then** the retry uses the original release decision, version, and source revision, not the new branch tip.

### Requirement: FR6 - Match documentation to the release {#fr6}

Consumers MUST be able to find and use the documentation for each supported version and channel without preview content replacing stable guidance.

#### Scenario: A newer version becomes current

- **Given** an earlier version remains supported,
- **When** a consumer selects that version,
- **Then** its examples and reference information match the selected version.

### Requirement: FR7 - Check supported products after release {#fr7}

Each product MUST exercise its critical consumer scenarios through the published interface at release and at intervals during support. The initiative sets the recurring schedule, retention period, and review practice. The product maintainer identifies the supported versions, environments, expected results, and completion times.

#### Scenario: A dependency changes without a product release

- **Given** a supported version passed its release checks,
- **When** a scheduled operation no longer produces the expected result,
- **Then** the failure is visible against that version and environment.
- **And** the release record retains the original verification result.

### Requirement: FR8 - Record observations without diagnosis {#fr8}

Detection MUST record failures, slow operations, and verification gaps as structured, queryable facts without suppressing the result or delaying urgent notification. Each record identifies the source, occurrence, time, product version or revision, environment, operation, expectation, and observation. Detection does not diagnose causes, prescribe fixes, or open work items.

#### Scenario: A check cannot reach its test environment

- **Given** a required operation cannot start,
- **When** detection records the blocked check,
- **Then** the record identifies what could not run.
- **And** it claims neither success nor a confirmed product defect.

### Requirement: FR9 - Route findings to the responsible owner {#fr9}

A separate triage process MUST review new and unresolved signals, assess impact, and assign an owner and next action. Actionable findings enter the development or operational workflow.

#### Scenario: Several observations describe one failure

- **Given** repeated failures of the same operation,
- **When** triage confirms a common cause,
- **Then** one investigation links the individual occurrences and the corrective work.

### Requirement: FR10 - Use feedback in continuous planning {#fr10}

The product owner MUST record the planning decision and its rationale against relevant test results, operational trends, and stakeholder experience. A finding confined to the current change stays with that work. Neither a signal nor a request automatically sets priority or waives a required check.

#### Scenario: Passing tests reveal a trend

- **Given** the same operation still meets its deadline,
- **When** comparable runs show that completion time continues to increase,
- **Then** the product owner records whether to change the plan and why.
- **And** the decision links to the measurements without changing the original test results.

#### Scenario: A release reveals a new need

- **Given** the released product meets its documented requirements,
- **When** using it reveals another task the consumer cannot complete,
- **Then** the product owner can assess that need without declaring a defect or promising a feature.

### Requirement: FR11 - Explain differences where they apply {#fr11}

An initiative or repository can add, strengthen, replace, or opt out of inherited guidance. Its own documentation MUST identify the affected practice, the scope, the local choice, and the reason. The nearest explicit choice applies within that scope. All other inherited defaults continue to apply.

#### Scenario: One repository needs a different practice

- **Given** two repositories inherit the same initiative guidance,
- **When** one repository documents a different practice and explains why,
- **Then** the difference applies to that repository only.
- **And** both repositories still inherit the other practices.

### Requirement: FR12 - Establish real integration evidence {#fr12}

Integration evidence MUST come from the actual dependency in a suitable test environment when available. Use of a production service requires explicit authorization and isolated, disposable test resources. A justified simulation establishes only how the caller handles the simulated condition.

#### Scenario: A simulated response succeeds

- **Given** the caller handles a simulated rate limit correctly,
- **When** the required live check cannot run,
- **Then** the simulation passes and the integration remains unverified.

### Requirement: FR13 - Apply the same lint rules locally and in CI {#fr13}

Each product MUST use one documented command for the complete lint check locally and in continuous integration (CI). Both runs use the same pinned tools, configuration, rules, exclusions, and inputs. The initiative chooses the runner. A repository documents any alternative and its reason.

#### Scenario: A local lint result can be reproduced

- **Given** the complete local command reports a formatting violation,
- **When** CI runs that command on the same revision and files,
- **Then** it reports the same violation.

### Requirement: FR14 - Require complete evidence for the candidate {#fr14}

Readiness MUST require successful results for all expected checks on the exact candidate. Failed, missing, canceled, skipped, blocked, or empty runs cannot establish a pass.

#### Scenario: Results belong to an earlier revision

- **Given** all checks passed before the last push,
- **When** one required result is absent for the new revision,
- **Then** the PR remains in draft and identifies the missing evidence.

### Requirement: FR15 - Produce usable previews {#fr15}

The same logical delivery pipeline MUST produce a usable, identifiable preview for a verified PR and a shippable product for a verified merge. PR publication is off by default. Explicit authorization permits prerelease publication only.

#### Scenario: A reviewer evaluates an unpublished preview

- **Given** a verified PR with no publication request,
- **When** the reviewer obtains the candidate,
- **Then** the reviewer can use it and identify it as a preview without a public release.

### Requirement: FR16 - Publish the verified artifact {#fr16}

Publication MUST use the exact artifact that passed final verification. A retry can resume an approved release, not assign its identity to different content.

#### Scenario: A stable version is embedded during the build

- **Given** the preview passed verification,
- **When** the stable build changes the artifact,
- **Then** publication waits for the complete suite to pass on the stable artifact.

### Requirement: FR17 - Authorize production deployment {#fr17}

Production deployment MUST have explicit authorization for the target environment and the effect of the change. The release review can provide that authorization when both are clear. Otherwise, stop before production deployment. A PR run cannot deploy to production.

#### Scenario: A package release does not authorize deployment

- **Given** the approved decision covers publication only,
- **When** the package becomes available,
- **Then** the production environment remains unchanged.

#### Scenario: The release review also covers the public site

- **Given** the review identifies the public site and explicitly approves replacing its live content,
- **When** the reviewed change merges and the final site passes verification,
- **Then** the pipeline can publish to that site without a second approval for the same effect.

### Requirement: FR18 - Confirm recovery through the consumer's task {#fr18}

Recovery MUST have fresh evidence that the affected operation works in the relevant version and environment.

#### Scenario: A correction has merged

- **Given** no further failures have been reported,
- **When** the affected consumer operation has not run since the correction,
- **Then** recovery remains unconfirmed.

### Requirement: FR19 - Capture the stakeholder's need {#fr19}

Each product MUST give stakeholders a way to report their experience with a release. The record distinguishes the desired outcome from any proposed solution and preserves the original request.

#### Scenario: A consumer proposes a specific control

- **Given** a consumer requests a "Select all" button,
- **When** the maintainer clarifies the task,
- **Then** the record identifies the need to obtain several reports in one request without prescribing a button.

### Requirement: FR20 - Trace the selected outcome to evidence {#fr20}

For each accepted change, the product owner MUST identify the stakeholder need, intended business outcome, applicable requirements, and how to assess the result after release. Existing sources may be linked instead of restated.

#### Scenario: The feature works but the expected benefit is unknown

- **Given** all acceptance scenarios pass,
- **When** no one has compared the consumer's task with the agreed baseline,
- **Then** the behavior is verified but the business benefit remains unconfirmed.

### Requirement: FR21 - Identify changes to the contract {#fr21}

The change record MUST identify the affected capability and classify each requirement added, modified, removed, or renamed. A change that preserves the contract records no change to the requirements. This does not reduce verification.

#### Scenario: The implementation changes without changing the result

- **Given** a refactor leaves all supported behavior unchanged,
- **When** the change is reviewed,
- **Then** the existing requirement and its expected result remain unchanged.
- **And** the complete product suite still runs.

### Requirement: FR22 - Keep documentation previews separate {#fr22}

Every PR MUST build and verify its documentation. Hosting is on request. Each hosted preview identifies its product, PR, and revision. It expires when the PR closes or the initiative's retention period ends, whichever comes first. Removing a preview does not remove documentation for a supported release or prerelease.

#### Scenario: A hosted preview expires during review

- **Given** a reviewer still needs the documentation for an open PR,
- **When** its hosted preview expires,
- **Then** the reviewer can request a new preview of that revision without changing the published site.

### Requirement: NFR1 - Make missing evidence visible {#nfr1}

No monitored scenario may appear healthy beyond its evidence deadline. Each initiative MUST define when a check or review is overdue and how to notify the maintainer, even when the recorder stops. A reminder to the same maintainer can serve as escalation.

#### Scenario: The scheduled check stops running

- **Given** the previous observation passed,
- **When** its evidence deadline expires without a new result,
- **Then** the scenario shows unknown health and the owner receives a signal.

### Requirement: NFR2 - Protect consumers in shared records {#nfr2}

Shared evidence MUST contain no credentials, secrets, or customer payloads.

#### Scenario: An operation fails while processing a customer request

- **Given** a failed operation has a correlation identifier,
- **When** a maintainer inspects the shared record,
- **Then** the identifier and failure are visible without the customer's payload or credentials.

### Requirement: NFR3 - Preserve one record per occurrence {#nfr3}

Each distinct occurrence MUST remain traceable once by its source and observation ID for the documented retention period. Links to corrective work preserve that identity. A repeated delivery of the same observation is not another failure.

#### Scenario: One observation arrives twice

- **Given** an observation has a unique identifier,
- **When** the recorder receives it twice,
- **Then** the history contains one occurrence for that identifier.

## Acceptance criteria

These scenarios span requirements. The linked requirements own the individual cases.

### AC1 - A shared testing requirement changes {#ac1}

Supports SR1 and SR2. Verifies [FR1](#fr1), [FR2](#fr2), [FR4](#fr4), [FR11](#fr11), and [FR21](#fr21).

- **Given** several products inherit the same testing requirement,
- **When** the initiative updates its shared verification process,
- **Then** each repository has evidence of the required behavior or a recorded gap.
- **And** a repository that already complies needs no source edit.

### AC2 - A consumer adopts a release {#ac2}

Supports SR2 and SR3. Verifies [FR4](#fr4), [FR5](#fr5), [FR6](#fr6), [FR7](#fr7), [FR15](#fr15), and [FR16](#fr16).

- **Given** an approved candidate and matching documentation,
- **When** the verified stable product is released,
- **Then** a consumer in a fresh environment can obtain it and complete the documented operation.
- **And** the result identifies the actual published version.

### AC3 - An operating failure returns to development {#ac3}

Supports SR4. Verifies [FR3](#fr3), [FR7](#fr7), [FR8](#fr8), [FR9](#fr9), and [FR18](#fr18).

- **Given** a supported product stops delivering the promised result,
- **When** detection records the failure and triage confirms a product defect,
- **Then** the owner reproduces it before implementing the correction.
- **And** the released correction passes the original consumer scenario with evidence linked to the observation.

### AC4 - Consumer experience shapes the next release {#ac4}

Supports SR5 and SR6. Verifies [FR3](#fr3), [FR6](#fr6), [FR7](#fr7), [FR10](#fr10), [FR19](#fr19), and [FR20](#fr20).

- **Given** consumers repeat a separate request for each account,
- **When** the product owner prioritizes obtaining several reports in one request,
- **Then** a test demonstrates the missing behavior before implementation.
- **And** a consumer following the updated instructions obtains only the selected reports in one request.
- **And** the owner compares the observed result with the original need.

## Constraints and dependencies

Real integrations require authorized, isolated test environments with sufficient capacity. A product without that access has a verification gap, not permission to use customer resources. Product documentation identifies the support period and links to the initiative's operating guidance. Only local differences need an explanation in the repository.

The specification depends on a known set of supported versions and consumer scenarios, access to the published product, and an owner who can respond to findings. [Repository Governance](https://msxorg.github.io/docs/Capabilities/repository-governance/spec/), [Release Management](https://msxorg.github.io/docs/Capabilities/release-management/spec/), and [Observability](https://msxorg.github.io/docs/Ways-of-Working/Observability/) provide the starting points for those responsibilities.

---

## From a request to a requirement

**Companion notes for applying the specification.** The [OpenSpec default schema](https://openspec.dev/docs/schemas/spec-driven) captures the reason for a change and its impact in the proposal. It does not define separate business and stakeholder requirement types. MSX can make both explicit without adding another set of planning files.

The [IIBA Business Analysis Standard](https://www.iiba.org/globalassets/business-analysis-resources/the-business-analysis-standard/files/the-business-analysis-standard.pdf) distinguishes business, stakeholder, solution, and transition requirements. Functional and non-functional requirements describe the **solution**. They do not replace the reason for the change or the stakeholder's need.

### Capture the need before selecting a solution

Preserve the original request and its source. Record the affected role, task, context, current difficulty, desired result, and impact. Confirm the interpretation with the stakeholder. A request becomes a commitment only after a planning decision.

For example, a reporting analyst asks for a **Select all** button. The figures below illustrate how to make the outcome measurable. They are not MSX targets.

| Requirement | Example | Where to capture it |
| --- | --- | --- |
| Business: why the change matters | Reduce the time analysts spend preparing the monthly report set from 20 minutes to 5 minutes or less. | Link the objective or initiative. Record the outcome, owner, baseline, target, and evaluation period in the relevant planning record. |
| Stakeholder: who needs what | An analyst needs reports for several selected accounts without repeating the request for each account. | Preserve the original feedback. Record the agreed need and acceptance example in the owning issue. |
| Functional: what the product does | One request returns one report for each selected account and none for other accounts. | State the durable behavior in the capability specification with a named scenario. |
| Non-functional: how well it works | For the agreed monthly workload, a request for 10 accounts completes within 30 seconds. | State the measurable quality limit, workload, and observation method with the capability. |
| Transition: what is needed only during adoption | Transfer existing report selections once. Verify the transferred selections before retiring the previous process. | Record the temporary obligation, owner, and exit condition in the delivery work. Put consumer migration steps in the release record. |

The 30-second service result does not prove that the analyst finishes in 5 minutes. Time the complete task with the analyst after release. If the service meets its target but manual preparation still takes 20 minutes, return that finding to planning.

Use `BR` and `SR` identifiers when several requirements or products refer to the same outcome or need. Otherwise, link to the existing objective, issue, or specification. Do not create an Epic, a new document, or a second task list just to populate a category.

### Write scenarios as ordinary Markdown

Use a short requirement name and one independently verifiable obligation. Give each scenario its own heading. Write **Given** for the starting condition, **When** for the action or event, and **Then** for the observable result. Use **And** only for a related condition or result. The examples in [FR10](#fr10) show two distinct scenarios for one decision.

Keep these sentences in the document, not in a code block. A separate executable test can implement the scenario through the real interface. It verifies the outcome, not the wording of the specification. Cross-cutting examples belong once under [Acceptance criteria](#acceptance-criteria).

### Describe the change without copying the specification

Use the existing issue and PR to identify the affected capability, stable requirement ID, reason, consumer impact, and verification evidence. Link the reviewed change to the authoritative text. Keep the current contract in the specification and the change history in Git and the delivery record.

| Change | What to record | Effect on the requirement |
| --- | --- | --- |
| Added | New behavior and the need it meets | Assign the next unused ID and add a named scenario. |
| Modified | Previous and intended outcomes, including compatibility impact | Keep the ID for the same obligation. Review the complete requirement and its scenarios. |
| Removed | Reason, affected consumers, and migration or replacement when needed | Retire the ID. Do not reuse it. |
| Renamed | Old and new names | Preserve the ID and anchor. Classify any behavior change separately. |
| No contract change | Why the current requirement still applies | Keep the expectation. Correct the implementation or improve its tests as needed. |

For a split, retain the original ID for the original obligation. Assign new IDs to independently testable obligations and link them in the change record. For example, [FR4](#fr4) keeps full-suite execution. [FR13](#fr13) covers linting equivalence and [FR14](#fr14) covers the evidence required for review.

### Use only the structure the change needs

- **Small change:** Link the need, identify the affected behavior, and show the scenario and evidence. Reuse an existing design when it still applies.
- **Cross-product or high-impact change:** Identify affected capabilities, owners, compatibility constraints, quality limits, transition work, and combined acceptance criteria. Use the [gap analysis](#assess-the-impact-of-a-standards-change) to identify affected initiatives and repositories.
- **No change to the contract:** Do not manufacture a requirement. A fix for a broken promise needs a regression test. A refactor uses the existing expectations. Neither reduces PR coverage.

### Keep specification checks separate from product evidence

Use [OpenSpec's requirement and scenario headings](https://openspec.dev/docs/schemas/spec-driven#delta-specs-specmd) where they improve readability and tooling. Keep the MSX page and anchor as the stable identity. OpenSpec matches changes by heading name, so a renamed heading needs an explicit mapping even when the MSX ID stays the same.

Check that the expected requirements and named scenarios are present and that references resolve. Missing or empty results do not establish coverage. [OpenSpec validation](https://openspec.dev/docs/cli#openspec-validate) checks structure. It does not verify MSX business outcomes, cross-cutting acceptance, or product behavior. A length warning can prompt review; it is not a reason to remove a necessary condition.

MSX does not require a parallel specification tree, a separate task tracker, or a specific CLI. The shared standard defines the outcome. Each initiative chooses how to demonstrate it.

## Documentation map

Use the [Documentation Model](https://msxorg.github.io/docs/Ways-of-Working/Documentation-Model/) to choose the scope that owns the decision. Then choose the document type that answers the reader's question. The same structure applies to a new initiative without a new set of MSX rules.

### Find and apply inherited guidance

**Discover from the repository outward.** Start with the repository's `README.md` or `AGENTS.md`. Follow its declaration to the initiative. Follow the initiative's declaration to MSXOrg/docs. A missing or broken link leaves the inheritance path unknown. It is not an opt-out.

**Apply from the workshop inward.** Read the applicable MSX defaults first, then the initiative's additions and differences, then the repository's local guidance. Reading a document last does not replace unrelated guidance.

| Scope | Example declaration in the existing documentation |
| --- | --- |
| Initiative | We inherit the [Workshop Handbook](https://github.com/MSXOrg/docs). Our package guides also include an installation example. |
| Repository | We inherit our initiative's guidance. This product runs in a browser, so its getting-started example opens the application instead of installing a package. |

Link the parent in the declaration. Explain only the differences. Ordinary review of the local documentation is sufficient; no separate waiver process is needed. If several repositories make the same adjustment, consider moving it into the initiative's guidance. A documentation choice does not change a platform control or grant permission to act.

This combines the [InnerSource practice of using familiar entry points](https://patterns.innersourcecommons.org/p/base-documentation.md) with the [EditorConfig principle of applying the nearest explicit setting](https://editorconfig.org/#file-location). It keeps the common case short and makes differences discoverable.

### Documentation types and ownership

| Documentation type | What belongs there | Where it belongs |
| --- | --- | --- |
| Vision, principles, and dictionary | Purpose, durable decision rules, and common terms | MSX. Initiatives add only concepts specific to their domain. |
| Ways of Working and standards | Shared outcomes, processes, and defaults | MSX owns the common guidance. Initiatives and repositories explain their own additions and deviations. |
| Initiative overview | Audience, product families, and links to implementation guidance | MSX initiative index and the initiative's canonical documentation entry point. |
| Specification and feature addenda | Consumer needs, requirements, scenarios, and acceptance criteria | With the capability owner. Shared capabilities live centrally; product capabilities stay with the product. |
| Design | How the capability satisfies its specification and why the approach fits | Beside the specification. Shared delivery mechanisms belong to the initiative, not each consumer. |
| Implementation documentation | Exact settings, mappings, controls, and environment details | With the component that implements the design. |
| Guides and runbooks | Steps to use, operate, or recover the product | With the product or shared service that owns the operation. |
| References | Supported inputs, outputs, limits, and compatibility | With the owner of the interface. Guides link to these facts. |
| README, indexes, contribution guidance, and instruction pointers | How to find the applicable sources and local instructions | At each entry point. Link to shared content rather than copying it. |
| Decision records | A lasting choice, alternatives, and accepted consequences | At the scope that owns the choice. A later decision supersedes rather than rewrites the original. |
| Research | Experiments, measurements, and findings at a point in time | With the subject of the investigation. Research informs a decision but does not set policy. |
| Consumer feedback and planning records | The original need, supporting evidence, priority decision, and intended outcome | Keep the original report intact. Link it to the planning issue and the owning specification when the intended behavior changes. |
| Issues, PRs, and release records | One change, its evidence, and version-specific adoption steps | With the work and release, not in evergreen usage guidance. |
| Operational and compliance records | Observations, assessments, documented deviations, findings, and recovery evidence | In queryable records linked to the applicable product, version, and requirement. |

For example, MSX defines the need for evidence after release. An initiative describes how to run a consumer check for its product family. A product specifies the operation, expected result, supported versions, and owner. An observation records what actually happened. A correction belongs in the source that owns the cause.

### Assess the impact of a standards change

Updating a specification changes what the product must do. It does not establish that the product meets the new requirements. Use a [gap analysis](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#plan) to determine what needs to change.

1. Compare the adopted and latest versions of the standard. Use the [change classification](#describe-the-change-without-copying-the-specification) to distinguish changed obligations from editorial edits. If the repository has no known baseline, assess all applicable requirements.
2. Review each initiative's additions, overrides, and shared tools against those requirements. Fix a shared gap once at its source.
3. Review each affected repository against its declared practices. Verify the effects of a change through observed behavior. Record the evidence, explained differences, and remaining gaps separately. Verify each correction.

For example, if MSX requires live API tests on every PR, an initiative might need to change one shared workflow. Check the run history for each repository, including documentation-only PRs. A repository that already meets the requirement needs evidence, not an edit.

### Track adoption separately from compliance

Keep a history of assessments for each repository. Include repositories that have never been assessed in the overview. Report these facts separately:

| Fact | What to record |
| --- | --- |
| Adopted standards | The versions of the MSX and initiative standards the repository uses, including applicable overrides. |
| Latest applicable standards | The latest published versions from both sources. Compare them with the adopted versions to identify pending updates or an unknown baseline. |
| Last assessment | The date, repository revision, exact standards versions assessed, requirements examined, and links to evidence. |
| Compliance result | Which requirements the repository met, which gaps remain, and which requirements could not be verified. Keep documented deviations separate. |

Identify a requirement by its source repository, document path, and stable anchor. Record the full Git commit SHA of each source used for an assessment. A [commit permalink](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) identifies the exact version. The link in the inheritance declaration can still point to the current guidance.

An editorial correction can change the document revision without changing a requirement. Conversely, a product change can invalidate evidence even if the standard has not changed. Keep the previous result and identify what needs reassessment. Missing evidence establishes neither a pass nor a confirmed gap.

### Keep evidence where it is useful

Use common identifiers and fields, not a required storage service. One maintainer can use existing tools for all three purposes.

| Record | Where it belongs | How to find it |
| --- | --- | --- |
| Standards assessment | A durable history maintained by the initiative. MSX can summarize these records without copying them into product repositories. | Initiative and assessment ID, with the exact product and standards revisions. |
| Operational observation | A queryable record of what happened, separate from the assessment. | Source and observation ID. Two deliveries of the same event count once; two failures count twice. |
| Corrective work | The relevant GitHub issue or open PR. Link related observations, the correction, and evidence of recovery. | The issue or PR URL and the linked observation IDs. |

Keep the evidence needed for later review beyond the lifetime of temporary CI logs. The [CloudEvents identity rule](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md#id) and [OpenTelemetry log model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) are useful references, not required tools.

## From continuous testing to continuous planning

**The link is a decision about the evidence.** A test compares what happened with what was expected. Continuous feedback connects that observation to the affected consumer, version, and task. Continuous planning decides whether the evidence changes the priority, scope, or expected outcome of the work.

```mermaid
flowchart TD
    plan["Continuous planning<br/>Choose the next outcome"] -->|Selected work| criteria["Define acceptance criteria"]
    criteria --> change["Develop the change"]
    change --> test["Continuous testing"]
    test -->|Results and trends| feedback["Continuous feedback<br/>Assess consumer impact"]
    test -->|Verified candidate| delivery["Continuous delivery"]
    delivery -->|Approved release| release["Released version"]
    release -->|Repeat supported scenarios| test
    release --> use["Consumers use the new version"]
    use -->|Experience, new needs and requests| feedback
    feedback -->|Within the current change| change
    feedback -->|Broader finding or new need| plan
    goals["Product goals and external changes"] --> plan
```

### Decide where the feedback belongs

| Evidence | What the feedback establishes | What happens next |
| --- | --- | --- |
| A PR introduces a confirmed regression. | The candidate no longer meets an existing expectation. | Correct the change and rerun the test. The PR stays blocked. No new planning item is needed for that correction. |
| Several releases pass, but the same task takes longer each time. | Comparable measurements show a trend that a pass or fail result alone would hide. | Assess the impact before the deadline is missed. Decide whether to investigate, change priorities, or keep monitoring. |
| A supported version stops producing a promised result. | The observed outcome differs from the contract. The cause may still be unknown. | Start the [recovery process](#from-signal-to-verified-recovery) immediately when needed. Bring recurring or shared causes to planning. |
| A consumer completes a task and discovers a new use for the result. | The product works as specified, but the specification does not cover the next task. | Capture the new need. Assess its value without treating the existing release as defective. |

### Apply the MSX planning process

1. **[Capture](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#capture).** Link the observation or original consumer report to the relevant work. Record the version, task, observed result, desired outcome, and impact when known. Check for related work before creating a separate planning item.
2. **[Refine](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#refine).** Compare the evidence with the existing contract. Distinguish a defect, a verification gap, and a new opportunity. Clarify who benefits and what they need to accomplish.
3. **[Plan](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#plan).** Weigh impact, urgency, risk, and product goals. Record the reason to act now, schedule later, investigate, or decline. For deferred work, identify what would prompt reconsideration.
4. **Verify the decision.** If the intended behavior changes, update its specification and acceptance scenarios first. Use them to drive the test and implementation. After release, repeat the consumer task and seek feedback on whether the change met the need. Return remaining gaps or newly discovered needs to Capture.

**Example from testing:** Report generation still passes its time limit, but comparable runs show a slowdown across releases. The maintainer links the measurements to the time consumers spend waiting. The product owner decides whether to prioritize faster reports. If selected, the revised completion target becomes a test criterion. The same measurement after release shows whether the change helped.

**Example from use:** The [reporting request](#capture-the-need-before-selecting-a-solution) illustrates how a suggested button becomes a measurable outcome. [AC4](#ac4) connects that outcome to delivery and review after release.

## From signal to verified recovery

The [continuous practices](https://msxorg.github.io/docs/Ways-of-Working/Continuous-Practices/) also support a shorter response to failures. Observability makes results visible over time. A required correction or urgent recovery does not wait for a planning meeting.

### Define the signal before the change

For each critical consumer operation, define the input, expected effect, deadline, supported environments, and maintainer. The detector can then report a result without deciding why it happened.

The initiative chooses how long consumers can reasonably wait for a problem to be detected and reviewed. Use that limit to set the recurring checks. Keep enough evidence to investigate failures, identify recurring problems, and verify recovery. These choices follow [SRE guidance on monitoring](https://sre.google/workbook/monitoring/), not a fixed interval for every product.

For a single maintainer, one view of unresolved findings and overdue checks can be enough. Notify the maintainer promptly when consumers cannot complete a critical task. Group routine findings for the next review. Separate detection and triage in time or purpose; they do not require separate teams.

| Point in the lifecycle | Evidence to collect | What it establishes |
| --- | --- | --- |
| Development | A controlled failure followed by a passing behavior test | The test detects the intended difference. An expected failing test during development is not a production incident. |
| PR and merge | Results for the complete suite, identified by revision, artifact, and target | The candidate and merged product each meet the tested requirements. |
| Publication or deployment | A consumer in a fresh environment obtains the published version and follows its documentation. | The delivered product is accessible and usable through the actual distribution channel. |
| During support | Repeat critical operations on a schedule and after material dependency or platform changes. Include permitted operating signals and consumer reports. | A released product still works, has degraded, or lacks current evidence. |
| After a correction | Repeat the original operation against the corrected version in the affected environment. | The observed problem is resolved for that version and environment. |

Post-release checks supplement the full PR suite. They exercise supported releases, not a fresh build of the default branch. A controlled consumer can run them without collecting telemetry from installations that other people own.

### Separate detection from diagnosis

```mermaid
flowchart TD
    dev["Development and delivery checks"] --> observe["Observe the consumer outcome"]
    live["Checks of supported releases"] --> observe
    observe --> record["Record facts and return the result"]
    missed["Overdue or missing observation"] --> record
    record --> history["Queryable evidence by version and environment"]
    history -->|Failure, delay, or gap| triage["Review impact and group related observations"]
    triage -->|Correction needed| work["Link work to the responsible owner"]
    triage -->|No product change needed| follow["Record the reason and follow up"]
    work --> verify["Repeat the affected consumer operation"]
    follow --> verify
    verify -->|Still failing or unknown| record
    verify -->|Restored| recovery["Record recovery and retain the regression case"]
    recovery --> history
```

**Detection records facts.** Capture the observation ID, time, product and version or revision, environment, operation, expected and observed results, duration, and a safe link to supporting evidence. Return the actual result to the caller. An alert can notify the owner immediately without waiting for diagnosis.

If the test environment could not start, the product was not checked. If the consumer submitted a request and the product missed its deadline, the consumer experienced a failure. The cause can still be unknown. If the recorder itself stops working, an independent check reports the missing evidence.

**Triage makes decisions.** A separate process reviews new and unresolved observations. It groups related occurrences, evaluates impact and urgency, and distinguishes a product defect from an external change, test fault, or unavailable environment. If the cause is unknown, record that uncertainty. Assign an owner and a next review time. Preserve every occurrence without opening a new issue for each one.

**Development corrects the cause.** A failure in an open PR usually belongs to that change. Link other actionable findings to existing work or route them through [Capture and Refine](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#capture). A confirmed defect starts with a failing regression test. If the requirement is wrong, revise the owning specification first. If the problem is operational, restore the environment and repeat the check. A shared cause belongs with the shared component.

**Recovery needs evidence.** Link the original observation, corrective work, and successful consumer result. A passing replacement version does not make an older affected version healthy. Record the disposition of each affected supported version.

### Examples across initiatives

The examples illustrate the same requirements. They do not prescribe a common implementation.

| Product | During development and PR review | After release, even without a source change |
| --- | --- | --- |
| GitHub Action | Run the candidate from a consumer workflow. Verify its documented outputs and the resulting change to a disposable resource. | Run a clean consumer workflow using the published reference. Record the resolved revision and runner environment. Verify the effect independently of the job status. |
| PowerShell module | Install the preview package in a clean environment. Import it, invoke a public command, and verify its output and effects. | Install the supported version from the consumer's package source in a fresh session. Run the documented example and check the result on supported runtimes. An import alone is insufficient. |
| Service or API | Submit a controlled request to the test service. Follow it to completion and verify the resulting state. | Repeat a safe operation through the supported endpoint. Record availability, completion time, and the observed result. |
| Documentation site | Build the preview and follow a documented task against the matching product preview. | Open the published version as a reader. Follow the task and verify the promised result with the corresponding release. |

For example, a published command can still load after a dependency changes but return an incomplete result. The detector records the missing output. Triage determines whether the cause is the command, the dependency, or the test setup. The maintainer repeats the same operation to establish recovery.

## Testing guidance

### Test behavior, not implementation

Choose the evidence that gives the strongest assurance for the claim. A successful response can prove that a service accepted a request. It cannot, by itself, prove that the consumer received the result.

1. Define the expected outcome from the consumer's need or the published contract before implementation. Do not derive it from the code under test.
2. Use controlled inputs and the same supported interface that the consumer uses.
3. Observe the result independently. If the process continues after the request returns, follow it to completion and verify the final effect.
4. Confirm that the test fails when the expected effect is absent. Record what ran, what you expected, and what you observed.

| Avoid | Prefer |
| --- | --- |
| Search the source for a call to an internal helper. | Run the command with known input. Open the output and verify its contents. |
| Check only that a mock received a request. | Call the real API to change a disposable test record. Read it back independently and verify the change. |
| Check that a workflow file contains a particular step or setting. | Trigger the process through the consumer's normal entry point. Verify that the expected result reaches its destination. |
| Copy a value from a settings file into a test assertion. | Exercise the behavior that the setting controls. Verify the intended effect under both normal and exceptional conditions. |
| Write a product test for indentation or naming. | Run the shared linter or formatter. |

For a change intended to improve an outcome, measure that outcome before and after the change under comparable conditions. For example, if the goal is faster delivery, measure the time until the consumer can use the result, not the time until the request returns. Monitor that measure after release to confirm that the improvement holds.

### Behavior-based test-driven development

Test-driven development (TDD) starts with a change in the behavior a consumer needs, not an edit to a file.

1. **Red.** Add or update a test for the intended behavior. For a bug, reproduce the failure. Run the test before changing the implementation and confirm that it fails for the expected reason.
2. **Green.** Make the smallest change that delivers the behavior. Run the test again and confirm that it passes.
3. **Refactor.** Improve the implementation and rerun the same tests without changing their expectations.

Apply [Don't Repeat Yourself](https://msxorg.github.io/docs/Ways-of-Working/Principles/Software-Design/#dry-with-judgment) to implementation details. A test that copies an internal setting creates two places to maintain one decision. Keep the expected outcome independent of the code that produces it.

For example, suppose a report must now exclude canceled orders. Run the report with one active order and one canceled order. Verify that it contains only the active order. If the filtering method later changes, run the same test unchanged.

### Choose the test environment

1. Exercise the real implementation directly when it can prove the behavior. For example, run a calculation with known inputs and expected results.
2. For an integration, use the actual dependency or API in an isolated test environment or provider sandbox. Test the built package as a consumer would use it.
3. If the provider has no suitable test environment, use its live service only with explicit authorization and isolated, disposable test resources. Use a test identity with minimum permissions. Never use customer resources. Clean up after success and failure, and report anything left behind.
4. Use a mock, stub, or fake only when a real scenario is unsafe or impractical to reproduce. Record why, what it simulates, and what it cannot prove. A simulated response does not verify the external integration.

Unit, integration, and end-to-end tests describe the scope of a test. They do not determine whether it uses real components. For example, simulate a rate limit to verify error handling without exhausting a provider's quota. Keep the real API check.

### Separate verification responsibilities

| Responsibility | Evidence |
| --- | --- |
| Functional tests verify the product. | The observed outcome matches the independently defined expectation. |
| Linters, formatters, and static analysis check mechanical rules. | The tools report violations of the applicable rules. |
| Platform controls enforce mandatory restrictions. | A controlled attempt to perform a prohibited operation is denied. For example, a PR cannot publish a stable release. |
| Agents and reviewers check compliance with standards. | The review compares the change, including workflow and settings files, with the applicable standards and examines the evidence of its effects. |
| Operational checks verify continued behavior. | A supported version still produces the expected outcome within the agreed time. |

If consumers configure the product, test the effect of their choices through the supported interface. If the product detects changes, give it controlled inputs and verify which changes it reports.

### Run the entire suite on every PR

Define the complete product suite from the supported consumer scenarios, integrations, and targets. Include interactions across components. Do not select a smaller suite from the changed files. That would rely on the same assumptions about dependencies that the suite is meant to challenge.

Keep a fast, credential-free local development loop. Contributors and agents can run focused tests while they work. Local runs and scheduled checks supplement the complete PR run. They never replace it.

Treat the test environment as part of the infrastructure the product needs. For a contribution that cannot run protected checks directly, provide an authorized, isolated check of that exact revision. Do not give untrusted code access to privileged credentials. If an approval, service, or test resource is unavailable, report the check as blocked.

Compare the expected suites and targets with the results that actually arrived. One passing job cannot hide a missing suite. A run that examined nothing is not a pass. Keep the PR in draft until the required checks and automated review are complete.

#### Optimize the full run

**Reduce the wait, not the coverage.** Measure the time from each PR update to the complete result, including time in the queue, setup, and cleanup. On failing runs, also measure how soon the contributor learns what failed. Report failures immediately while independent tests continue.

Use the [Performance standard](https://msxorg.github.io/docs/Coding-Standards/Performance/) to identify where the pipeline spends time. For example:

- Build the package once per target and share it across test jobs. Cache pinned dependencies, not test results or live API responses.
- Prepare isolated test resources while the package builds. Start the live checks as soon as both are ready. Clean up the resources even if the build fails.
- Group independent tests by measured duration so the groups finish at about the same time. Limit parallel runs to the available runners and API quotas across all active PRs.

Compare repeated runs of the same revision before and after an optimization. Confirm that the same test cases ran on every required target, including the real integrations. Check runner time, rate limits, and failures unrelated to the change. Track regressions that a file-based selection would have missed without using that selection to skip tests.

## Delivery and documentation guidance

Share the delivery process across PR and default-branch runs. Separate jobs or workflows can isolate permissions and environments without maintaining a second release process. The difference is what the run can publish or deploy, not how thoroughly it verifies the product.

| Stage | Pull request | Reviewed merge to the default branch |
| --- | --- | --- |
| Lint and check formatting | Run the product's full lint command. | Run the same command on the merged revision. |
| Build and package | Create an identifiable preview or prerelease | Prepare the final artifact for the approved release decision |
| Verify the product | Run the complete suite, including live integrations | Run the complete suite against the merged result |
| Build and validate documentation | Match the preview | Match the final product |
| Publish | Off by default. Explicit opt-in permits prereleases only. | Publish only when the release decision permits it. |
| Deploy to production | Never | Deploy only when the reviewed decision covers the production target and effect. |
| Confirm the consumer outcome | Run the preview through the supported interface. | After publication or deployment, exercise the delivered version and start ongoing checks. |

### Run the full lint check the same way

Document or link the initiative's full command in the contribution guidance. Pin the tools and configuration once. A local hook can check staged files for speed, but it does not replace the complete command. CI remains authoritative.

For example, an initiative can use [`pre-commit run --all-files`](https://pre-commit.com/#usage-in-continuous-integration). Another can provide one command that runs the same [pinned Super-Linter container](https://github.com/super-linter/super-linter/blob/4ce20838b8ab83717e78138c5b3a1407148e0918/docs/run-linter-locally.md) locally and in CI. A shared command avoids keeping two lists of linters in sync.

### Separate the artifact from publication

A PR produces a usable preview even when nobody publishes it. For example, a package can identify itself as `2.4.0-preview.17`, never as stable `2.4.0`. A product without an embedded version can use a fixed revision with an explicit preview designation. A preview never advances a stable alias such as `latest`.

Keep the stable release decision with the reviewed merge. A direct push does not authorize a release. Skipping publication does not reduce verification or create a release to retry. A project that needs a different stable branch or a separate manual release process describes that choice and its reason in its own guidance.

Promote the same artifact when its identity is external and the verified contents are unchanged. If the version is embedded, build the stable artifact after merge and verify it again. Publish exactly what passed verification. [SemVer](https://semver.org/#semantic-versioning-specification-semver) defines version immutability and prerelease ordering. [SLSA provenance](https://slsa.dev/spec/v1.2/provenance) connects an artifact to its source. The choice of release branch is an MSX default.

Continuous delivery keeps a verified product ready to ship. Continuous deployment automatically puts it into production. Release makes it available to consumers. Publishing a package does not deploy it to a consumer's environment. Publishing a public site can deploy and release it in the same operation.

Make that effect clear before review. A site can state that an approved merge replaces the live site. A service can stop at a shippable artifact pending a separate deployment decision. [DORA's guidance on change approval](https://dora.dev/capabilities/streamlining-change-approval/) supports reviewing the effect with the change rather than asking twice for the same decision.

### Documentation follows the product

Build and verify the documentation with the product it describes. A consumer who selects a prerelease must be able to find the corresponding documentation without changing what stable users see.

| Space | Content | Lifetime |
| --- | --- | --- |
| Current stable | Default documentation for the current stable product | Until a later stable version becomes current |
| Earlier supported version | Version-specific guidance or an accessible, immutable documentation snapshot | For the support period of that version |
| Prerelease | Documentation for a specific published prerelease | While that prerelease is supported |
| Hosted PR preview | Documentation for a specific product, PR, and revision | Until PR closure or the initiative's expiry date, whichever comes first |

Keep the built documentation as a PR artifact. Host one isolated preview per product and open PR only when someone needs a link. Show the revision on the preview so a reviewer can identify stale content. If the artifact expires, rebuild the requested revision. Keep supported documentation independent of temporary builds.

[Read the Docs](https://docs.readthedocs.com/platform/stable/pull-requests.html) illustrates isolated PR previews. On-demand hosting avoids maintaining a public site for every branch. On a shared site, a selector per product lets a reader preview one product while reading stable documentation for the others. A site-wide selector is simpler when all products share one release cycle.

## Alignment with published MSX guidance

### Current alignment with the testing standard

This comparison describes the [published testing standard](https://msxorg.github.io/docs/Coding-Standards/Testing/), not the compliance of individual repositories.

| Principle | Current alignment |
| --- | --- |
| Test observable behavior through supported interfaces. | Required. Expected results must be independent of the implementation. |
| Write and run the behavior test before changing the implementation. | The standard already calls for test-first development. Clarify that an internal refactor does not require a new failing test. |
| Prefer real implementations and APIs. | Already the default. The proposal puts direct evidence of the consumer's outcome first. |
| Use mocks and other test doubles only as a last resort. | Justified exceptions only. Document what the simulation cannot prove. |
| Avoid tests whose only purpose is to detect source or configuration edits. | Explicitly prohibited for implementation text and structure, including workflows. |
| Use a test environment before a production service. | Partially defined. Make the order of preference explicit. |
| Use only disposable test resources on a production service. | Needs clarification. The standard requires authorization for production writes, isolation, and cleanup, but permits reserved resources. |
| Run the entire suite, including all live integration checks, on every PR. | Policy change. The standard permits protected checks on relevant changes or a risk-based schedule. |
| Keep testing the supported release after publication. | The continuous practices describe this. The testing standard does not yet require a consumer check for each supported release. |

### Changes by owning document

Start with the [reader-facing name](https://github.com/MSXOrg/docs/issues/324) and [how projects inherit the handbook](https://github.com/MSXOrg/docs/issues/321). The name changes in the README, homepage, and site header. The repository name, site address, links, and plugin identities stay the same.

Use the requirement identifiers to review the existing sources. Update the document that owns each rule and link to it elsewhere. Do not distribute copies of this working draft to product repositories. The [GitHub issue tree](https://github.com/MSXOrg/docs/issues/316) records progress. Only an explicit dependency limits which work can proceed in parallel.

| Requirement | Owning documentation | Proposed alignment |
| --- | --- | --- |
| BR1-BR4, SR1-SR6, FR19, FR20 | [Goal Setting](https://msxorg.github.io/docs/Ways-of-Working/Goal-Setting/) and [Issue Planning](https://msxorg.github.io/docs/Ways-of-Working/Issues/Process/Planning/) | Link business outcomes and stakeholder needs to accepted product behavior. Preserve the original request and assess the benefit after release. |
| FR1, FR11 | [Organization Standard](https://msxorg.github.io/docs/Ways-of-Working/Organization-Standard/) and [Repository Standard](https://msxorg.github.io/docs/Ways-of-Working/Repository-Standard/) | Replace conflicting override rules with declared inheritance, local reasoning, and the nearest applicable choice. |
| FR1 | [Agentic Development](https://msxorg.github.io/docs/Capabilities/agentic-development/spec/) and [Evolutionary Development](https://msxorg.github.io/docs/Ways-of-Working/Evolutionary-Development/) | Discover the sources from the repository outward. Apply the guidance from MSX through the initiative to the repository. |
| FR1, FR6, FR22 | [Documentation Model](https://msxorg.github.io/docs/Ways-of-Working/Documentation-Model/) | Identify scope, reader need, and document owner. Separate temporary previews from the documentation for each supported version. |
| FR20, FR21 | [Spec-Driven Development](https://msxorg.github.io/docs/Ways-of-Working/Spec-Driven-Development/) and [templates](https://msxorg.github.io/docs/Ways-of-Working/Spec-Driven-Development-Templates/) | Propose one obligation per stable ID, individually named Markdown scenarios instead of fenced examples, and explicit change classification. Keep the MSX acceptance criteria and separate design. |
| FR2 | [Repository Governance](https://msxorg.github.io/docs/Capabilities/repository-governance/spec/#reconciliation) | Report adoption, assessment coverage, documented deviations, and observed results separately. |
| FR3, FR4, FR12, FR13 | [Testing](https://msxorg.github.io/docs/Coding-Standards/Testing/) and [Pre-Commit](https://msxorg.github.io/docs/Coding-Standards/Pre-Commit/) | Keep behavior-based TDD and the complete suite. Make one reproducible lint command the shared expectation instead of requiring a particular runner. |
| FR4, FR14, FR16 | [Definition of Ready and Done](https://msxorg.github.io/docs/Ways-of-Working/Definition-of-Ready-and-Done/) | Require evidence for the exact candidate. Keep review, merge, publication, deployment, and operational recovery distinct. |
| FR5, FR15, FR16, FR17 | [Continuous Delivery and Release](https://msxorg.github.io/docs/Ways-of-Working/Continuous-Delivery-And-Release/) and [Release Management](https://msxorg.github.io/docs/Capabilities/release-management/spec/) | Make a reviewed default-branch merge the default trigger. Treat other stable branches and manual starts as documented alternatives. Distinguish retries from new releases and name any approved deployment effect. |
| FR3, FR4, FR7 | [GitHub Actions](https://msxorg.github.io/docs/Coding-Standards/GitHub-Actions/), [PowerShell Testing](https://msxorg.github.io/docs/Coding-Standards/PowerShell/Testing/), and [PowerShell on GitHub](https://msxorg.github.io/docs/Capabilities/powershell-on-github/) | Connect the shared testing rule to consumer workflows for actions and clean package installation and invocation for modules. Cover both candidates and supported releases. |
| FR6, FR7 | [Initiatives](https://msxorg.github.io/docs/Initiatives/) | Link each product family to its supported interfaces, verification examples, and operating guidance. Keep exact commands, workflows, and operating limits with the initiative or product. |
| FR7, FR8, NFR1, NFR2, NFR3 | [Continuous Practices](https://msxorg.github.io/docs/Ways-of-Working/Continuous-Practices/) and [Observability](https://msxorg.github.io/docs/Ways-of-Working/Observability/) | Check the published product at release. Let initiatives set the schedule, retention, review, and escalation practices. Identify missed signals as well as failures. |
| FR9, FR18 | [Workflow](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#operate) and [Issues](https://msxorg.github.io/docs/Ways-of-Working/Issues/) | Connect operation to capture through separate triage. Link related occurrences to one investigation and retain evidence of recovery. |
| FR10 | [Continuous Practices](https://msxorg.github.io/docs/Ways-of-Working/Continuous-Practices/), [Planning and Delivery](https://msxorg.github.io/docs/Ways-of-Working/Principles/Planning-and-Delivery/), and [Issue Planning](https://msxorg.github.io/docs/Ways-of-Working/Issues/Process/Planning/) | Show how results and consumer experience reach Capture, Refine, and Plan. Link the decision to acceptance scenarios and evidence from the next release. |
| All | [Dictionary](https://msxorg.github.io/docs/Dictionary/) | Distinguish business, stakeholder, solution, and transition requirements. Align product, preview, delivery, deployment, release, signal, observation, finding, and recovery terms. |

### Practical fit check

The [PR run](https://github.com/MSXOrg/docs/actions/runs/47778065950) skipped publication. The [default-branch run](https://github.com/MSXOrg/docs/actions/runs/47541671770) included it. These records show which jobs ran, not whether readers could use the site.

The [Docs workflow](https://github.com/MSXOrg/docs/blob/1c993677be41cfc3c81d9f8512d7aa0f4d452854/.github/workflows/Docs.yml) cancels superseded PR runs. Its publication job does not wait for the [separate live link check](https://github.com/MSXOrg/docs/blob/1c993677be41cfc3c81d9f8512d7aa0f4d452854/.github/workflows/Cross-Repository-Links.yml). These are concrete differences from FR4 and FR16. The same revision has no root pre-commit configuration to demonstrate the documented local and CI setup.

### Pilot and completion

Use the Workshop Handbook site, one GitHub Action, and one PowerShell module for the [first evaluation](https://github.com/MSXOrg/docs/issues/331). Identify the exact versions, baseline, authorized environment, and verifier before starting. For each product, follow a documented operation from a PR preview to the published version.

In an isolated environment, introduce a controlled failure, repeat it, and miss one scheduled observation. Confirm that each event is visible, repeated symptoms share one investigation, and the original operation demonstrates recovery. Compare verification time, cost, and unrelated failures with the previous process before expanding the approach.

Complete the alignment when each agreed requirement has an authoritative home, all four [combined acceptance scenarios](#acceptance-criteria) have supporting evidence, and the applicable delivery work is complete. Record intentional differences separately from missing evidence. Neither a local build nor a merged documentation change proves adoption by other products.

## DevOps coverage for v1

The December 16, 2026 review compared the agreed specification, six product backlog items (PBIs), and 32 delivery items with the [MSX guidance at the time of review](https://github.com/MSXOrg/docs/tree/1c993677be41cfc3c81d9f8512d7aa0f4d452854/src/docs). The four acceptance cases cover inheritance, adoption of a release, recovery, and a new consumer need. A team could demonstrate all four without showing how it chooses between competing priorities, takes over a service, or retires it.

Some gaps need a better route to existing guidance. Others need a decision or a procedure. For example, [Operate](https://msxorg.github.io/docs/Ways-of-Working/Workflow/#operate) assigns responsibility to the delivery team. The [DevOps Reference](https://msxorg.github.io/docs/Ways-of-Working/DevOps-Reference/) describes incident response, but the [workflow stages](https://msxorg.github.io/docs/Ways-of-Working/Workflow-Stages/) have no equivalent procedure for the maintainer who receives an alert.

Use [Continuous Practices](https://msxorg.github.io/docs/Ways-of-Working/Continuous-Practices/) and the eight [DevOps Dojo capabilities](https://learn.microsoft.com/en-us/training/paths/devops-dojo-white-belt-foundation/) to check breadth. [DORA capabilities](https://dora.dev/capabilities/) and the [SRE Workbook](https://sre.google/workbook/table-of-contents/) supply examples for delivery, maintenance, and operation. They do not prescribe MSX tools or service targets.

### Coverage by practice

**Strong** means the agreed work explicitly addresses the main outcome. **Partial** means it addresses only part of the outcome. **Limited** means the work does not yet tell a team how to apply the practice. These ratings describe planned coverage, not implementation or compliance.

| Continuous practice | Coverage | What to keep or clarify for v1 |
| --- | --- | --- |
| Discovery | Partial | Seek unmet needs before and after release. Test assumptions before committing to a solution. |
| Planning | Partial | Compare feature work, maintenance, and reliability against goals and capacity. Explain what moves out when priorities change. |
| Architecture | Limited | Evolve the design, compare alternatives, and record decisions that are difficult to reverse. |
| Development | Limited | Connect specifications, experiments, behavior-based tests, implementation, and refactoring in small increments. |
| Integration | Partial | Integrate frequently. Identify who restores a broken main branch and how to confirm recovery. |
| Testing | Strong | Keep direct consumer evidence and the complete suite for every PR revision and merged result. |
| Quality | Partial | Include maintainability, accessibility, performance, and independent review alongside functional behavior. |
| Delivery | Strong | Keep a verified product ready to ship with matching instructions. |
| Deployment | Deliberate alternative | Keep continuous delivery as the default. A passing build alone does not authorize production deployment. |
| Documentation | Strong | Keep one authoritative source for each practice and usable instructions for each supported version. |
| Security | Limited | Connect security, privacy, and supply-chain responsibilities from design through support and retirement. |
| Compliance | Strong | Distinguish adoption, current evidence, explained differences, confirmed gaps, and unknown results. |
| Configuration | Limited | Manage environments and infrastructure as code. Compare actual state with approved state and resolve differences. |
| Operations | Limited | Define readiness, ownership, support coverage, escalation, incident communication, and recovery procedures. |
| Observability | Strong | Keep queryable observations and distinguish a failed operation from a missing check. |
| Reliability | Partial | Set objectives for critical tasks. Use them to decide when reliability work takes priority. Demonstrate recovery. |
| Feedback | Strong | Keep both operational evidence and new consumer needs in planning, even when tests pass. |
| Collaboration | Limited | Make responsibilities, decisions, handoffs, and independent review clear to people and agents. |
| Improvement | Partial | Review recurring problems and repetitive work. Compare the result of an improvement with its baseline. |
| Learning | Limited | Share lessons from experiments, incidents, and successes without assigning blame. |
| Maintenance | Limited | Plan dependency updates, technical debt, compatibility, migration, deprecation, and retirement. |
| AI | Partial | Define who authorizes agent actions, how reviewers evaluate results, and when an agent must stop. |

### Six candidate outcomes

These are proposals for discussion, not delivery assignments. Reuse the owning guidance before adding a new page.

| Outcome | What a team should be able to do | Starting point |
| --- | --- | --- |
| Apply the MSX DevOps way of working | Take over a product, find its owners, and identify who can decide, contribute, review, and act. | [Working Agreement](https://msxorg.github.io/docs/Ways-of-Working/Working-Agreement/) and [Workflow](https://msxorg.github.io/docs/Ways-of-Working/Workflow/) |
| Discover and plan valuable work | Validate a need and choose between competing changes. Explain the choice and when to reconsider it. | [Goal Setting](https://msxorg.github.io/docs/Ways-of-Working/Goal-Setting/) and [Planning and Delivery](https://msxorg.github.io/docs/Ways-of-Working/Principles/Planning-and-Delivery/) |
| Design, develop, and integrate changes | Compare designs, deliver the smallest useful change, and keep the main branch working. | [Evolutionary Development](https://msxorg.github.io/docs/Ways-of-Working/Evolutionary-Development/) and [Contribution Workflow](https://msxorg.github.io/docs/Ways-of-Working/Contribution-Workflow/) |
| Build and maintain secure products | Identify data and access responsibilities, review dependencies, and route sensitive findings through the appropriate private channel. | [Security](https://msxorg.github.io/docs/Coding-Standards/Security/) and [Dependency Updates](https://msxorg.github.io/docs/Capabilities/dependency-updates/) |
| Operate reliable services | Decide when a service is ready, measure reliability, respond to incidents, inform consumers, and demonstrate restoration. | [Observability](https://msxorg.github.io/docs/Ways-of-Working/Observability/) and [DevOps Reference](https://msxorg.github.io/docs/Ways-of-Working/DevOps-Reference/) |
| Maintain and retire products | Manage support periods, upgrades, compatibility, and technical debt. Help consumers move before ending support. | [Consumer Upgrades](https://msxorg.github.io/docs/Ways-of-Working/Consumer-Upgrades/) and [Release Management](https://msxorg.github.io/docs/Capabilities/release-management/) |

### Where existing work could cover more

| Existing outcome | Proposed extension |
| --- | --- |
| [Handbook and inheritance](https://github.com/MSXOrg/docs/issues/321) | Use the lifecycle to help a reader find the applicable practice and local instructions. |
| [Specifications](https://github.com/MSXOrg/docs/issues/105) | Trace business outcomes to design decisions, operating requirements, and measurable service quality. |
| [Product verification](https://github.com/MSXOrg/docs/issues/318) | Show how the team evaluates nonfunctional quality without turning implementation details into test expectations. |
| [Delivery and release](https://github.com/MSXOrg/docs/issues/319) | Cover application rollout, environment promotion, stop conditions, and recovery. The [Deployment specification](https://msxorg.github.io/docs/Capabilities/deployment/spec/#scope) covers managed resources, not application releases. |
| [Feedback and planning](https://github.com/MSXOrg/docs/issues/320) | Show how a review of an incident or repeated work leads to a measurable change in how the team works. |
| [Adoption and assessment](https://github.com/MSXOrg/docs/issues/317) | Add a service ownership example to the existing site, action, and module evaluation. |

### How to judge the first edition

Use the six questions above to find gaps in the reader's path. If an existing page answers a question, link to it. If the answer depends on the product, show where the team records it. Leave deeper automation and wider adoption for later decisions.

**Example for discussion: A team takes over a service**

- **Given** the team can deliver one change and has a feature planned,
- **When** reports take longer to arrive but still meet the deadline,
- **Then** a new maintainer can find the service objective, owner, and recent observations. The team can explain whether to proceed with the feature or address the delay first.
- **If** reports stop arriving, the maintainer can follow the recovery instructions, inform consumers, and verify the original task without waiting for a planning meeting. The team can later compare the effect of a preventive change with the earlier evidence.

Use the handbook site as a service example. Demonstrate failure and recovery in isolation. For an action or a module, follow a supported consumer through an upgrade and the end of support for the old version. The same ownership principle applies without requiring every product to operate a hosted service.
