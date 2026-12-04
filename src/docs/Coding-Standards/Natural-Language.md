---
title: Natural Language
description: Language choice and en-US writing for user and developer interactions, documentation, comments, issues, pull requests, help, messages, and agent-facing text.
---

# Natural Language

Natural language gives humans and agents instructions and information. It serves user and developer interactions, issues, pull requests, documentation, prompts, comments, help, error messages, and release notes. Write it with the same care as code: clear, testable, consistent, and easy to change.

The project dialect is **American English (`en-US`)**.

Reader-facing English MUST follow [ASD-STE100 Issue 9](https://doi.org/10.5281/zenodo.23666006) writing practices and use American English (`en-US`).

The [Technical Writing Guide](Writing-Guide.md) links the official explanations and artifact format owners. MSX applies STE's clarity principles to technical text and collaboration text. Each artifact keeps its required format and interface contracts.

## Write artifacts in English

Repository artifacts are written in English. A repository artifact is anything read to build, review, operate, or maintain the repository:

- code and identifiers, including parameter and flag names;
- comments;
- commit messages and branch names;
- issue and pull request titles and bodies, and review comments;
- in-repository documentation such as `README.md`, `AGENTS.md`, specs, and designs;
- workflow, job, and step names;
- log and error output;
- agent-facing instructions.

Technical and collaboration interactions with users, developers, reviewers, and agents use the same English writing policy. This includes conversational replies and support explanations, not only text saved in a repository.

Delivered content is written in the language of its audience. Content an organization publishes for readers outside the repository — member letters, meeting minutes, public notices — reaches people who are not maintaining the repository, so it is written in the language those people read.

Material reproduced verbatim is never translated. A codified external source keeps the publisher's language and wording, because the copy exists to be compared against the original. The tooling that fetches, converts, and verifies that source is English.

The language policy applies to each artifact, not to the repository as a whole. A repository that serves a Norwegian audience still has English scripts, English workflows, and English pull requests next to its Norwegian source documents and published letters.

| Prefer | Avoid |
| --- | --- |
| `scripts/Test-Link.mjs` | `scripts/Test-Lenker.mjs` |
| `Update-Source.ps1 -Offline` | `Update-Source.ps1 -Frakoblet` |
| `Source not found: <path>` | `Kilden finnes ikke: <path>` |
| `Broken links no longer reach main` | `Brutte lenker stoppes` |

Contributors, reviewers, and agents do not necessarily share a first language. Repository artifacts also serve tools built for English. Mixed-language automation uses different terms for the same operation: `-Frakoblet` and `-Offline` are the same switch. This prevents consistent reuse of shared standards, linters, and scripts across repositories.

## Use American English

Use American spelling and vocabulary in all new and changed English prose, including direct user and developer interactions.

| Use | Avoid |
| --- | --- |
| behavior | behaviour |
| color | colour |
| customize | customise |
| organization | organisation |
| organize | organise |
| license | licence |
| labeled | labelled |
| serializes | serialises |
| center | centre |
| analyze | analyse |
| optimize | optimise |
| artifact | artefact |

Do not edit unrelated text only to change spelling. Update nearby text when you are already editing it, and keep new pages internally consistent.

## Be direct and specific

Use short sentences with a clear subject and consistent terms. Prefer concrete nouns and active verbs.
State rules and contracts as declarations. Write procedure steps as commands.
State necessary prohibitions directly.

These two forms express the same [protected-branch rule](../Ways-of-Working/Branching-and-Merging.md#pull-requests-only):

- **Rule:** Changes to protected branches require a pull request.
- **Procedure:** Open a pull request for a change to a protected branch. Do not push directly to that branch.

Prefer specific, observable language over vague intent.

| Prefer | Avoid |
| --- | --- |
| The workflow fails when the release decision is missing. | There may be some issues with labels. |
| On a release-managed route, add `release:skip` if the full range leaves the artifact and its supported consumer contracts unchanged. | Make sure docs PRs are handled correctly. |
| The agent reads `AGENTS.md` before editing files. | The agent should probably look at the instructions. |

Use **MUST**, **SHOULD**, and **MAY** only when a sentence is intentionally normative. If a rule is optional, say what trade-off decides it.

## Use inclusive, impersonal language

Use language that keeps focus on the work.

- Prefer `the user`, `the contributor`, `the maintainer`, or `the agent` when a role matters.
- Use `you` in guides and instructions when it makes action clearer.
- Avoid blame language. Say what failed and what fixes it.
- Avoid idioms that are hard to translate or parse literally.

## Write evergreen prose

Follow [Evergreen and evolutionary](../Ways-of-Working/Documentation-Model.md#evergreen-and-evolutionary)
for the boundary between the intended contract and delivery records.

Good:

> The docs repository owns organization-wide standards.

Avoid:

> We recently moved organization-wide standards into the docs repository.

## Write for the next reader

Assume the reader has competence but no local context. The reader may be a human contributor, a maintainer reviewing a PR, or an agent resolving task context.

- Lead with the point.
- State one idea per paragraph.
- Use examples when they shorten the explanation.
- Remove words that do not change meaning.

## Keep pages small

Follow [subject-focused content](../Ways-of-Working/Documentation-Model.md#subject-focused-content)
and [concise by default](../Ways-of-Working/Documentation-Model.md#concise-by-default) for page scope and reuse.
If a page has more than one primary purpose, split it and add links from the nearest index.

## Make agent-facing text executable

Instructions for agents should be ordered, scoped, and verifiable. A good instruction tells the agent where to start, what to load, what not to do, and how to know it is done.

Prefer:

```markdown
Before editing:

1. Resolve the host, organization, repository, path, and task.
2. Read the designated organization documentation source entry index.
3. Read the repository README and local instructions.
4. Apply path-specific instructions for files being changed.
```

Avoid:

```markdown
Understand the project and follow the right process.
```

## Error messages and warnings

Error messages are documentation at the failure boundary. They should help the reader recover.

A good error message includes:

1. what failed;
2. why it failed, when known;
3. what to do next.

Prefer:

```text
Release decision cannot be resolved for this managed route. Correct the invalid DefaultBump setting or conflicting release labels. A valid effective default supplies the bump without a per-PR bump label; one release:patch, release:minor, or release:major label overrides it, and release:skip selects no release. Prerelease mode uses release:prerelease and the resolved bump. This required CI check must pass before merge.
```

Avoid:

```text
Invalid labels.
```

## Pull requests and release notes

PR titles and descriptions are written for the user of the change first, then the reviewer. Describe the outcome, not the internal implementation.

| Prefer | Avoid |
| --- | --- |
| `Agentic development guidance defines the framework` | `Update framework docs` |
| `Agents segment project context before loading standards.` | `Refactor AGENTS.md instructions.` |

Put implementation evidence in the result's
[`Technical details` block](../Ways-of-Working/PR-Format.md#add-result-details-in-order).
Identify the result or interface the evidence supports.

## Prompts

A prompt is a scoped request. It names the desired outcome, scope, and constraints.

Prefer:

```text
Create a spec and design for org-scoped agent documentation in MSXOrg/docs. Follow the existing spec/design documentation model and use American English.
```

Avoid:

```text
Make something for agents.
```

## Where this connects

- [Documentation](Documentation.md) — where documentation lives and what it explains.
- [Markdown](Markdown.md) — Markdown syntax and linted formatting rules.
- [Agentic Development](../Capabilities/agentic-development/index.md) — how agents consume the same docs as humans.
- [README-Driven Context](../Ways-of-Working/Readme-Driven-Context.md) — how the README defines repository context.
