# apm-atlassian

A team customization of [APM](https://github.com/sdi2200262/agentic-project-management). Review the Spec and Plan in Confluence, then claim Stages in Jira. Hand off to another teammate between Stages and share APM session documents through Bitbucket.

Run APM from the workspace that holds your working repositories, and keep `.apm/` in a separate Bitbucket repository using `--session-dir`. Installed skills and guides stay local to each teammate's workspace.

```text
workspace/
  .agents/          # Installed locally (or .claude/ for Claude Code)
  AGENTS.md         # Workspace instructions
  my-project/       # Working repository
  my-project-apm/   # Bitbucket repository holding .apm/
    .git/
    .apm/
```

Each team sets up Confluence, Jira, Atlassian MCP and Bitbucket once before its first session.

<details>
<summary>Setup</summary>

1. Choose a Confluence space and a team-managed Jira space.
2. In the Jira space, open **Space settings → Work types**. Rename the parent work type (Epic) to `Session`, and add or rename a standard work type as `Stage`. Keep the To Do → In Progress → Done workflow. APM uses only these two types, so remove the others or add your own as you like. See [Set up work types in team-managed spaces](https://support.atlassian.com/jira-software-cloud/docs/set-up-issue-types-in-team-managed-projects/).
3. Set up [Atlassian MCP](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) in each assistant, with access to both spaces.
4. Create a Bitbucket repository for `.apm/` and give teammates access to it.

The Planner checks this setup when it starts. If the Planner or Manager finds something missing, it pauses and guides you through it.

</details>

Requires APM CLI `1.1.0` or later. Initialize the session from the workspace:

```sh
apm custom -r sdi2200262/apm-atlassian --session-dir my-project-apm --name "My Session"
```

Teammates clone or pull the shared Bitbucket branch, then restore the workspace instructions from session metadata:

```sh
apm restore --session-dir my-project-apm
```

Every target includes built-in help (`apm-help`, or `apm` in single-skill targets), so you can ask your agent about APM, Atlassian setup or migration in a new chat or during a session.

See upstream APM's [customisation reference](https://github.com/sdi2200262/agentic-project-management/blob/main/CUSTOMISATION.md), [security policy](https://github.com/sdi2200262/agentic-project-management/blob/main/SECURITY.md) and [contributing guide](https://github.com/sdi2200262/agentic-project-management/blob/main/CONTRIBUTING.md) for template development and custom-repository security rules.
