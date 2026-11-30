# Changelog

`apm-atlassian` versions its template releases using [Semantic Versioning](https://semver.org/). Entries follow [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## v1.0.0 - 2026-11-30

Built on upstream [APM](https://github.com/sdi2200262/agentic-project-management) `v1.3.0`. Requires APM CLI `1.0.5` or later.

### Added

- **Confluence review.** The Planner publishes Spec and Plan drafts to Confluence for team review, links confirmed page IDs in Markdown, and updates pages after agreed planning changes.
- **Jira Stage Epics.** The Planner creates one unassigned Epic per Stage after Plan approval and links Epics to the Confluence Plan and Spec. The Manager checks Epic ownership, transitions the Stage Epic to in progress before dispatch, and closes it after pushing Stage records.
- **Teammate handoffs between Stages.** Outgoing Managers and continuing Workers prepare Handoffs at Stage boundaries and push them to the shared Bitbucket branch. Incoming teammates pull the branch, run `apm restore` if needed, claim the next Epic, and resume from their workspace.
- **Shared Bitbucket session directory.** Keeps `.apm/` in a separate Bitbucket repository via `--session-dir` while installed skills and guides stay local to each teammate's workspace. Session archives are tracked; active and archived linked worktrees stay out of the Bitbucket index.
- **Atlassian guide (`atlassian.md`) and portable path rules.** Added direct Atlassian MCP guidance for the Planner and Manager, plain-English customization orientation in initiation and communication skills, and portable path and credential hygiene rules for shared records.
