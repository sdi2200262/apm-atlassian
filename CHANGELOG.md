# Changelog

`apm-atlassian` versions its template releases using [Semantic Versioning](https://semver.org/). Entries follow [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## v1.2.1 - 2026-12-19

Patch release on top of `v1.2.0` (upstream APM `v1.4.0`, requires APM CLI `1.1.0` or later).

### Fixed

- **Archival link rewrite and drift check.** Clarified that archiving moves `.apm/` links inside a published Session Summary (such as Stage Summaries) to `.apm/archives/<slug>/`, and added a drift check to detect out-of-band archival and offer to sync links.
- **Space home verification.** Required checking the space home's Content Properties Report after session page updates so missing rows or dropped macro parameters are caught immediately.
- **Supportive documents and Bitbucket MCP access.** Noted that host-repo files outside `.apm/` keep their repository path on archival, and included Bitbucket workspace access in the §1 access check when managing PRs through MCP.

## v1.2.0 - 2026-12-13

Built on top of upstream [APM](https://github.com/sdi2200262/agentic-project-management) `v1.4.0`. Requires APM CLI `1.1.0` or later.

### Breaking Changes

- **CLI v1.1.0 required.** Run `npm install -g agentic-pm@latest` before installing or updating to `v1.2.0`.

### Added

- **Built-in help.** Every target includes help (`apm-help`, or `apm` in single-skill targets) for both core APM and the Atlassian customization, replacing the retired standalone skills.

### Changed

- **Archive preview.** The Session Summary workflow previews archival with `apm archive --dry-run` before moving session files and linked worktrees.
- **APM directory terminology.** Templates call `.apm/` the **APM directory** and adopt the updated startup notes and headings from APM `v1.4.0`.

## v1.1.0 - 2026-12-07

Built on top of upstream [APM](https://github.com/sdi2200262/agentic-project-management) `v1.3.1`. Requires APM CLI `1.0.5` or later.

### Changed

- **Jira Session and Stages.** Each session is a `Session` work item with a `Stage` work item for each Stage. These custom work types replace the Epic per Stage. Set them up under **Space settings → Work types** in the Jira space.
- **Push at Stage boundaries.** The Manager pushes session documents and updates Confluence and Jira at Stage close, handoff and session close.

### Added

- **Session pages.** Each session has a Confluence page with the Spec and Plan under it. The space home lists every session. The Session Summary goes on the session page at close.
- **Setup check.** Agents check the Atlassian setup and guide you through anything missing.
- **Teammates.** The Plan lists the teammates. Coordination documents name the teammate acting as the User and keep their preferences apart.
- **Startup notice.** Agents say at startup that the session uses the Atlassian customization.

### Fixed

- Includes the APM `v1.3.1` fixes.

## v1.0.0 - 2026-11-30

Built on upstream [APM](https://github.com/sdi2200262/agentic-project-management) `v1.3.0`. Requires APM CLI `1.0.5` or later.

### Added

- **Confluence review.** The Planner publishes Spec and Plan drafts to Confluence for team review, links confirmed page IDs in Markdown, and updates pages after agreed planning changes.
- **Jira Stage Epics.** The Planner creates one unassigned Epic per Stage after Plan approval and links Epics to the Confluence Plan and Spec. The Manager checks Epic ownership, transitions the Stage Epic to in progress before dispatch, and closes it after pushing Stage records.
- **Teammate handoffs between Stages.** Outgoing Managers and continuing Workers prepare Handoffs at Stage boundaries and push them to the shared Bitbucket branch. Incoming teammates pull the branch, run `apm restore` if needed, claim the next Epic, and resume from their workspace.
- **Shared Bitbucket session directory.** Keeps `.apm/` in a separate Bitbucket repository via `--session-dir` while installed skills and guides stay local to each teammate's workspace. Session archives are tracked; active and archived linked worktrees stay out of the Bitbucket index.
- **Atlassian guide (`atlassian.md`) and portable path rules.** Added direct Atlassian MCP guidance for the Planner and Manager, plain-English customization orientation in initiation and communication skills, and portable path and credential hygiene rules for shared records.
