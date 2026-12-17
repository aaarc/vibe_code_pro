# Devin AI feature guide

**17 December 2026** · A quick reference to Cognition’s publicly documented features.

**Pick a starting point.** Use [Desktop](#desktop) to code alongside agents, [Cloud](#cloud) to delegate a ticket, [CLI](#terminal) to work in a terminal, or [Review](#review) to check a pull request.

[Models](#models) · [Codebase context](#context) · [Testing](#testing) · [Automation](#automation) · [Integrations](#integrations) · [Administration](#administration)

Availability varies by plan, rollout, connected services and administrator settings. Related controls are grouped together. This guide covers product capabilities and leaves out individual keyboard shortcuts, API endpoints and routine editor settings.

## Desktop

Devin Desktop is the coding environment formerly called Windsurf. A local agent runs tools on your computer. Its language model may still run remotely.

### Managing agents

| Feature | What it does |
| --- | --- |
| **Agent Command Center** | See local and cloud sessions together and jump into the one that needs attention. |
| **Devin Local** | Give an agent access to your current workspace to edit files and run commands. |
| **Cloud sessions in Desktop** | Start and follow remote work without leaving the editor. |
| **Spaces** | Share project context among related agents so they can work from the same requirements. |
| **Agent Client Protocol (ACP)** | Connect compatible third-party or custom coding agents to Desktop. |
| **Session sidebar** | Filter, group, rename and organize conversations into folders. |
| **Child sessions** | Start a related task from an existing session. |
| **Duplicate session** | Branch from an earlier response to try a different approach while keeping the original. |
| **Add to chat** | Quote selected text from a conversation in your next message. |
| **Editable message queue** | Revise a follow-up while the agent is still working. |
| **Desktop notifications** | Get an alert when an agent finishes or needs your input. |

### Devin Local modes

| Feature | What it does |
| --- | --- |
| **Ask** | Explore the codebase and get answers without making edits. |
| **Plan** | Work through an implementation plan before changing files. |
| **Code** | Let Devin edit files and ask for permission when other actions require it. |
| **Smart • gradual rollout** | Automatically approve actions judged safe and ask about risky or uncertain ones. |
| **Bypass Permissions** | Skip routine approval prompts. Use this only where you trust the environment and task. |

### Editing and navigation

| Feature | What it does |
| --- | --- |
| **Devin Desktop Tab** | Suggest code as you type, including edits that span multiple lines. |
| **Tab to Jump** | Move the cursor to the next likely edit. |
| **Tab to Import** | Add a missing import while accepting a suggestion. |
| **Command** | Describe a change in plain English to generate or rewrite code inline. |
| **Terminal Command** | Turn a plain-language request into a shell command you can inspect. |
| **Diff zones** | Review proposed edits directly beside the affected code. |
| **Git worktrees** | Give parallel tasks separate working folders so their edits stay apart. |
| **AI commit messages** | Draft a Git commit message from the changes you made. |
| **Quick Review** | Check local edits for issues before opening a pull request. |
| **Remote development** | Work over SSH, inside a development container or through Windows Subsystem for Linux. |
| **Editor extensions** | Install language support and other development tools from the configured marketplace. |
| **Cascade • legacy** | Earlier Windsurf agent documented for users of older workflows. |

[Desktop guide](https://docs.devin.ai/desktop/agent-command-center) · [Modes](https://docs.devin.ai/desktop/devin-local/modes) · [Spaces and ACP](https://cognition.com/blog/introducing-devin-desktop) · [Desktop feature index](https://docs.devin.ai/_llms/en/desktop.txt)

## Models

| Feature | What it does |
| --- | --- |
| **Model selection** | Choose a supported model for a session, subject to team policy. |
| **Adaptive** | Let Devin pick a model for the task automatically. |
| **Fusion** | Pair a lead model that plans and checks work with a cheaper model that handles delegated steps. |
| **Fast Context** | Use a specialized search agent to find relevant code before the main agent starts editing. |

**Quick distinction.** Adaptive chooses a model. Fusion gives two models different jobs.

[Adaptive](https://docs.devin.ai/desktop/adaptive) · [Fusion](https://docs.devin.ai/desktop/fusion) · [Fast Context](https://docs.devin.ai/desktop/context-awareness/fast-context)

## Cloud

| Feature | What it does |
| --- | --- |
| **Dedicated machine** | Give Devin a remote workspace with its own files, terminal, editor and browser. |
| **Background execution** | Leave a task running after closing your laptop. |
| **Environment setup** | Prepare repositories, dependencies and startup commands for future sessions. |
| **Snapshots** | Save a configured environment so new sessions can start from it. |
| **Scheduled snapshot builds** | Refresh saved environments on a timetable. |
| **Multi-repository work** | Coordinate changes across connected repositories, such as a frontend and its API. |
| **Cloud handoff** | Move a task from Desktop or the CLI into a remote session with relevant context. |
| **Local Hands** | Let a cloud session request approved actions on your connected computer. |
| **Live IDE** | Open the remote editor to inspect or change files while Devin works. |
| **Interactive shell** | Inspect command output, copy previous commands or run your own. |
| **Progress and activity** | Track subtasks and inspect the tool calls behind each update. |
| **Side chats** | Ask about a session without interrupting its main task. |
| **Voice mode** | Talk through a task or follow-up instead of typing. |
| **Attachments** | Supply files or screenshots and download the files Devin returns. |
| **Artifacts and live shares** | Share generated results and optionally publish updates as the work changes. |
| **Reminders** | Have Devin return to a task or check progress later. |
| **Session Insights** | Review session metrics and investigate where work stalled or succeeded. |
| **Devin Apps • gradual rollout** | Build and host a small web app, such as a dashboard, at a stable link. |
| **Data Analyst Agent (DANA)** | Ask questions about connected data and get queries, analysis or charts. |

[Session tools](https://docs.devin.ai/work-with-devin/devin-session-tools) · [Devin Apps](https://docs.devin.ai/product-guides/devin-apps) · [DANA](https://docs.devin.ai/work-with-devin/data-analyst) · [Session Insights](https://docs.devin.ai/product-guides/session-insights)

## Testing

| Feature | What it does |
| --- | --- |
| **Test execution** | Write and run tests, inspect failures and retry after making fixes. |
| **Interactive browser** | Watch Devin use a website or take control yourself. |
| **Browser authentication** | Sign in to a site so Devin can test features behind a login. |
| **Browser previews** | Open a running development server to check the result of a change. |
| **Visual editing** | Select an element on the page and describe how you want it changed. |
| **Desktop in-app browser** | Keep a site beside the agent chat and pass selected elements or errors to the agent. |
| **Computer Use** | Let Devin operate graphical applications on its remote desktop. |
| **Video recordings** | Review a replay of a test flow, such as signing in and uploading a file. |

[Session tools and previews](https://docs.devin.ai/work-with-devin/devin-session-tools) · [Desktop previews](https://docs.devin.ai/desktop/previews)

## Context

| Feature | What it does |
| --- | --- |
| **Repository indexing** | Prepare a searchable representation of the codebase for future questions. |
| **Ask Devin** | Ask how a feature works or where a change belongs before assigning implementation. |
| **DeepWiki** | Explore generated repository documentation and follow links into the source. |
| **DeepWiki in Desktop** | Get an explanation of a function, class or variable in the editor. |
| **Codemaps** | Trace how components call each other using a shareable code map. |
| **Knowledge notes** | Store team conventions, architecture decisions and project-specific instructions. |
| **Memory** | Carry preferences, corrections and useful lessons into future sessions. |
| **Dreaming** | Periodically consolidate saved memories so later sessions get cleaner context. |
| **Rules and `AGENTS.md`** | Put coding conventions and project instructions alongside the code. |
| **`.devinignore`** | Exclude selected paths from Desktop indexing. Use separate permissions for sensitive files. |
| **Skills** | Package a reusable procedure with instructions and supporting files. |
| **Skill creation from sessions** | Turn a successful task into a repeatable skill and refine it with feedback. |
| **Playbooks** | Save step-by-step instructions for recurring jobs such as release checks. |
| **Slash commands** | Invoke common actions or saved workflows from chat. |
| **Plugins** | Bundle reusable capabilities and distribute them to a team. |
| **Plugin version pinning** | Keep a marketplace plugin on a chosen version instead of following updates. |

[Memory](https://docs.devin.ai/product-guides/memory) · [Knowledge and skills](https://docs.devin.ai/work-with-devin/advanced-capabilities) · [Codemaps](https://docs.devin.ai/desktop/codemaps)

## Review

A pull request (PR) proposes changes for review before they enter a shared branch.

| Feature | What it does |
| --- | --- |
| **PR creation** | Push changes and open a pull request with a summary of the work. |
| **Draft PRs and templates** | Follow the team’s preferred PR format and mark unfinished changes as drafts. |
| **Stacked PRs** | Split a large change into smaller PRs that build on one another. |
| **Devin Review** | Read a guided explanation of the changes and inspect the underlying diff. |
| **Review history** | See what changed between pushes and revisit earlier review findings. |
| **Go to definition** | Jump from a symbol in a diff to its implementation. |
| **Bug Catcher** | Flag potential defects and security concerns for a reviewer to inspect. |
| **Auto-Review** | Run a review automatically on eligible pull requests. |
| **Custom reviewers** | Define checks for your team’s coding standards or domain-specific concerns. |
| **Review instructions** | Keep guidance for reviewers in version-controlled files. |
| **Auto-Fix** | Have Devin attempt corrections for eligible review findings. |
| **Autoapprover • beta** | Approve qualifying changes automatically under configured rules. |
| **Review follow-up** | Ask Devin to address feedback, update the branch or investigate failed checks. |
| **PR management** | Choose reviewers, reopen closed PRs or merge eligible changes with the required permissions. |

[Devin Review](https://docs.devin.ai/work-with-devin/devin-review) · [Recent PR updates](https://docs.devin.ai/release-notes/overview)

## Automation

| Feature | What it does |
| --- | --- |
| **Managed Devins** | Split independent tasks among cloud agents, each on its own machine. |
| **Coordinator session** | Track child sessions, answer their questions and collect their results. |
| **Dynamic Workflows** | Use a Python script to sequence agents, combine results and resume an interrupted run. |
| **Devin Bots** | Keep a persistent coordinator with its own chat, memory and connected tools. |
| **Scheduled sessions** | Run recurring tasks such as a weekly dependency check. |
| **Event triggers** | Start a session when a matching message, ticket update or repository event arrives. |
| **Custom webhooks** | Let an external application trigger a workflow by sending an HTTP request. |
| **Devin Oncall** | Investigate incoming incidents and bug reports using connected engineering tools. |
| **Oncall reports** | Summarize recurring incidents and suggest follow-up work. |
| **Auto-Triage • legacy** | Monitor a Slack channel for issues. Cognition recommends Oncall for new setups. |
| **Code Scans** | Inspect repositories for potential security issues and collect findings for review. |
| **Security findings** | Track reported issues, remediation and retest status where supported. |

[Managed Devins](https://docs.devin.ai/work-with-devin/advanced-capabilities) · [Dynamic Workflows](https://docs.devin.ai/work-with-devin/dynamic-workflows) · [Automations](https://docs.devin.ai/product-guides/automations) · [Oncall](https://docs.devin.ai/product-guides/devin-oncall)

## Terminal

| Feature | What it does |
| --- | --- |
| **Devin CLI** | Run a coding agent from the terminal in your project directory. |
| **CLI subagents** | Give foreground or background helpers their own instructions and permissions. |
| **Cloud session control** | Start and follow remote tasks from the terminal. |
| **SSH into Cloud** | Connect directly to a running session’s remote machine. |
| **Sandbox** | Restrict which resources a local agent can access during execution. |
| **Permission rules** | Allow, deny or require confirmation for specific actions. |
| **Hooks** | Run custom checks or scripts when an agent reaches a particular step. |
| **Configuration import** | Bring supported settings from other tools into Devin CLI. |
| **Team marketplace** | Publish approved plugins for teammates to install. |
| **Editor connections** | Use Devin CLI with supported editors such as JetBrains IDEs, Zed and Xcode. |
| **Windsurf plugins** | Add features such as autocomplete, chat, refactoring and documentation to compatible IDEs. |

[CLI quickstart](https://docs.devin.ai/cli/index) · [Subagents](https://docs.devin.ai/cli/subagents) · [CLI and editor guides](https://docs.devin.ai/llms.txt)

## Integrations

### Team tools

| Feature | What it does |
| --- | --- |
| **GitHub, GitLab and Bitbucket** | Connect repositories so Devin can read code and propose changes. |
| **Azure DevOps** | Connect supported Azure Repos projects for enterprise development workflows. |
| **Slack and Microsoft Teams** | Assign work, follow updates and reply to Devin from team conversations. |
| **Linear and Jira** | Give Devin ticket context and track work from the issue tracker. |
| **PagerDuty and incident.io** | Bring incident details into investigations. |
| **Pylon** | Connect customer support reports to engineering investigations. |
| **Databricks and MongoDB** | Give Devin access to supported data workflows through configured connections. |
| **AWS Transform** | Connect Devin to supported application modernization workflows. |
| **Self-hosted Git and artifacts** | Work with company-managed repositories and package infrastructure. |

### Developer interfaces

| Feature | What it does |
| --- | --- |
| **Model Context Protocol (MCP) marketplace** | Connect agents to tools and data sources through a common interface. |
| **DeepWiki MCP** | Let another AI client query repository documentation. |
| **Devin MCP** | Let an external AI assistant delegate tasks to Devin. |
| **REST API** | Create sessions, send messages, retrieve results and manage resources from code. |
| **ACP WebSocket API** | Build a client that communicates with Devin over a live connection. |
| **Terraform provider** | Manage supported Devin resources through infrastructure configuration. |
| **Analytics API** | Feed usage, consumption and activity metrics into internal dashboards. |

**ACP versus MCP.** ACP connects an editor or client to an agent. MCP connects an agent to tools and data.

[Integration directory in the Cloud docs](https://docs.devin.ai/) · [API index](https://docs.devin.ai/_llms/en/api.txt) · [ACP in Desktop](https://docs.devin.ai/desktop/acp)

## Administration

Many of these controls require a team or enterprise account. Some deployment options require a separate arrangement.

| Feature | What it does |
| --- | --- |
| **Secrets and site cookies** | Supply credentials through managed settings instead of pasting them into prompts. |
| **Security profiles** | Apply a reusable set of access restrictions to sessions. |
| **Cloud authentication with OIDC** | Let a session obtain temporary cloud credentials through an identity provider. |
| **AI Guardrails** | Screen messages for policy violations and attempts to manipulate the agent. |
| **Attribution filtering** | Check generated code against public repositories and block matching output. |
| **Model and tool controls** | Limit the models, agents and external tools a team can use. |
| **Single sign-on (SSO)** | Let employees sign in with an existing company identity. |
| **SCIM and identity groups** | Synchronize users and group memberships with the company directory. |
| **Role-based access control** | Give each person or group the permissions needed for their role. |
| **IP access lists** | Restrict access to approved network addresses. |
| **Private networking and Devin Connect** | Let remote agents reach authorized internal services through a controlled connection. |
| **Dedicated deployment** | Run Devin in infrastructure dedicated to one customer. |
| **Air-gapped Desktop and CLI** | Use separately configured installations in isolated environments. |
| **Customer-managed keys** | Give the organization control over supported encryption keys. |
| **Audit logs** | Inspect recorded activity for oversight and compliance. |
| **Budgets and usage limits** | Set spending boundaries and manage how much usage teams or individuals receive. |
| **Usage analytics** | Track adoption, consumption and engineering activity across the organization. |
| **Devin Coach** | Suggest prompt improvements before submission and summarize recurring blockers for admins. |
| **Environment rollout health** | Check whether development environments are ready across repositories. |

[Enterprise documentation index](https://docs.devin.ai/llms.txt) · [Devin Connect](https://docs.devin.ai/enterprise/deployment/devin-connect) · [Release notes](https://docs.devin.ai/release-notes/overview)

