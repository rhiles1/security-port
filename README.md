# Securityport

Securityport is a planned Java desktop app for testing web application security. A developer describes a question in plain English, reviews the proposed checks, then runs them against a local test project. Each result links back to the evidence that produced it.

**Status** — In progress. This repository contains the implementation plan. There is no runnable build yet.

## First workflow

> Compare yesterday’s checkout test with today’s. Show me which cookie settings changed and draft a regression test for anything we lost.

1. Open a workspace and select two browser recordings from the checkout test.
2. Review a plan that names both recordings, the checks to run and the report to create. If several recordings match “yesterday,” Securityport asks which one to use.
3. Run the comparison. The results pane highlights the changed attributes alongside the redacted response headers from each recording.
4. Select a change to read an explanation, inspect the supporting evidence and review a proposed test assertion. Save the assertion to the workspace only after approving it.
5. Import a recording from the next build and rerun the saved check. Export a short report of what passed, what changed and what still needs review.

## Product requirements

| Area | Required behavior |
| --- | --- |
| Workspace | Group recordings, test runs, notes and reports by application. Show the active project and selected evidence at all times. |
| Traffic inspector | Import HTTP archive (HAR) files. Filter by host, route, method, status and time. Show request and response metadata side by side. |
| Natural-language controls | Turn a request into a visible list of supported actions. Let the user edit, cancel or approve the plan and repeat it with new inputs. Provide the same controls through menus. |
| Test runner | Check recorded headers, cookie attributes and cache settings against project expectations. Run repeatable acceptance tests against a bundled local demo. Distinguish a failed check from missing evidence. |
| Review | Compare runs, explain a change in context and show the relevant rule and evidence. Let reviewers accept, dismiss or annotate each result. Keep model suggestions separate from measured results. |
| Reporting | Export Markdown for code review and JSON for automation. Include the test version, evidence references, reviewer notes and retest status. |

## Implementation plan

Start with Java 21, JavaFX, Gradle and JUnit. Keep the test engine independent of the desktop UI so the same checks can run in automated tests. Use SQLite for local project metadata and redacted evidence.

### 1. Build the offline inspector

- Create a JavaFX workbench with a project sidebar, searchable traffic table and request details pane.
- Parse a small, synthetic HAR fixture. Remove credentials, cookie values and sensitive query data before indexing. Preserve cookie names and attributes. Exclude bodies by default.
- **Done when** a developer can open a recording, find one request, close the app and reopen the sanitized project without the original file.

### 2. Make tests repeatable

- Define versioned rules with explicit inputs, expected values and evidence references. Add a baseline comparison and a local demo with two known configurations.
- Record pass, fail, skipped or insufficient evidence for every check. Save a run so it can be repeated without a model.
- **Done when** the sample checkout comparison identifies the seeded change, ignores unrelated timestamps and passes after the fixture is corrected.

### 3. Add the AI assistant

- Put a model adapter behind a Java interface. Start with a deterministic test double, then support a local model. Send only the selected, sanitized context.
- Let the assistant propose typed actions such as selecting recordings, filtering traffic, comparing runs, explaining a result and drafting a report. Validate each action against the current workspace before execution.
- Treat imported content as data. It cannot grant permissions, issue commands or expand the project scope. The assistant has no shell or arbitrary network access.
- **Done when** the example request produces the same comparison as the manual workflow, ambiguous requests trigger clarification and unsupported actions leave the workspace unchanged.

### 4. Package a reviewable release

- Add report previews, a history of approved actions and a way to delete all project data. Require confirmation before writing files outside the workspace.
- Run parser, rule, privacy and end-to-end tests in CI. Build a Windows installer with `jpackage` and include a sample project.
- **Done when** a fresh install can complete the example offline, export the report and reopen the project. Automated tests must confirm that seeded secrets never appear in storage, prompts, logs or exports.

## Scope of the first release

Use recordings the reviewer is authorized to inspect and the included local demo. The first release works offline. It does not send requests to external websites or execute model-generated code. A model outage should leave the inspector, saved checks and reports usable.
