# APM {VERSION} - Atlassian Guide

For the Planner, the Manager and agents writing a Session Summary. This guide describes how an APM session is laid out in Confluence and Jira and how to work with it. Your role instructions say when to use each section. Check access per §1 before working in Confluence or Jira.

## 1. Access

This customization relies on a setup each team makes once:

- a Confluence space and a team-managed Jira space agreed for the session
- two custom work types in the Jira space: `Session` at the parent level and `Stage` at the standard level, each with claimable, in-progress and complete statuses. They take the place of Jira's default types, such as Epic and Task, so look for these names rather than the defaults.
- Atlassian MCP in each assistant, with access to both spaces (and to the Bitbucket workspace when managing pull requests through MCP)
- a Bitbucket repository for the APM directory

Use the direct tools and app-specific search for the agreed spaces. Follow the tool descriptions to resolve the site and account. If any part of the setup is missing or differs, tell the User what you found, pause the affected work and guide them through the setup. For the work types, the User opens **Space settings → Work types** in the Jira space, renames the parent work type to `Session`, and adds or renames a standard work type as `Stage`. For tools or access, link the [Atlassian MCP setup guide](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/). Check again once the User confirms.

Before sharing, check the destination and audience. Share only material agreed for that audience.

## 2. Session Layout

Each session has one page in Confluence and one `Session` work item in Jira, called the Jira Session below. The Markdown documents on the shared APM branch are authoritative. Confluence and Jira hold copies and links.

When an ID or key is missing, search for the item in the agreed space before creating it. Reuse a confirmed match. After an uncertain create, check again before retrying. Search can lag. If the result is still unclear, tell the User what you checked and wait.

### 2.1 Confluence Pages

The session page sits under the space home and is titled with the session name. It has the label `apm-session` and a Content Properties table with these fields:

| Field | Content |
|-------|---------|
| Session ID | The session ID |
| Status | Planning, Active, Closed or Archived |
| Dates | The start date, and the end date once the session closes |
| Spec | A link to the Spec page |
| Plan | A link to the Plan page |
| Jira | A link to the Jira Session |
| Documents | A Bitbucket link to the session documents: the shared APM branch while the session runs, and the archive commit after archival |

The space home introduces the space for its readers:

- one sentence on what the space is for
- a short paragraph on how sessions are laid out: the session page with the Spec and Plan under it, the Jira Session with its Stages, and the Bitbucket repository holding the session documents
- a **Sessions** section with a Content Properties Report for the `apm-session` label in this space, newest first, so it lists every session

Set up the home this way if it lacks this layout, keeping any content the team added.

The Spec and Plan are child pages of the session page, titled with the session name and document kind. Save each confirmed page link and ID in its source document's `Notes` and update by that ID. Keep those fields in Markdown only.

Publish a page again when its content or links change. Turn links between the Spec and Plan into their Confluence page links, and other relative links into Bitbucket links at a branch or commit the audience can open. Links to host-repository files outside the APM directory (such as `docs/<session-slug>/`) stay at their repository path rather than moving under `.apm/archives/`. Link the Plan to the Spec. Once the Jira items exist, link the Jira Session from the Spec and each Stage's work item from its row in the Plan. Check the published pages and their links. For a small change to a page that holds macros, edit only the changed parts when the tool allows it. Use page comments for review and apply agreed changes to Markdown. Reconcile unexpected page edits before replacing content.

### 2.2 Jira Session and Stages

The Jira Session is titled with the session name and links the session page. Each approved Stage has one `Stage` work item under it, titled `Stage <N>: <Name>`, with a link to the Confluence Plan. Leave new Stages unassigned; a teammate claims a Stage by becoming its assignee. Save the Jira Session key in the Spec's `Notes`, and link each confirmed Stage key in the Plan's `Stages` table as soon as it is confirmed. Update existing items by their saved keys. Check each Stage's parent, and add the Plan link only when it is missing. Keep assignment and status when updating content. APM Tasks stay in the Plan and Tracker.

## 3. Check or Update a Stage

Read the Stage by its key in the Plan and compare its assignee's account ID with the signed-in teammate's ID before taking over, dispatching or transitioning it. Pause if the assignment differs, if the status is neither claimable nor in progress, or if a Stage already underway is not in progress.

To start a Stage, transition it to the agreed in-progress status if it is still claimable. To close a Stage, skip the transition if it is already at the agreed complete status. Whenever a transition is needed, list the available transitions, apply the agreed one and verify the result. On an uncertain response, read the Stage before retrying, and pause dependent work if you cannot confirm the result.

## 4. Session Close

When the session closes, move the Jira Session to the agreed complete status. Set the session page's Status to Closed and add the end date. When a Session Summary exists, publish it in full as the first section of the session page, above the properties. Keep its frontmatter in Markdown only and turn its links into Confluence or Bitbucket links per §2.1. After archival, set the Status to Archived, point Documents at the archive commit, and rewrite any `.apm/` links inside the published Session Summary (such as Stage Summaries) to their archived paths at that commit. Whenever updating a session page or starting a new session in the space, check whether `.apm/` was archived out-of-band or links drifted, and offer to sync them. Verify the session page, its links, the space home's Content Properties Report (confirming the session row and its property links render), and the Jira status.
