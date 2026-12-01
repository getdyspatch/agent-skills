# Dyspatch Agent Skills

Build emails, check them before sending, and audit your block library in [Dyspatch](https://www.dyspatch.io). These four skills use the Dyspatch MCP server and ask for your approval before changing anything in your account.

**Choose your installation guide:** [Claude](#claude) · [ChatGPT and Codex](#chatgpt-and-codex) · [Other agents via npm](#other-agents-via-npm) and [use the skills](#use-the-skills)


## What the skills do

| Skill | What it does |
|---|---|
| `create-email` | Builds a new email in Dyspatch from a Word or PDF brief, a Figma frame, a screenshot, pasted copy or a one-line idea, using your existing workspaces, themes, blocks, brand guidelines and image library. It handles personalization, subject and preheader, translations, guardrail fixes and plain text, and can submit the email for approval. |
| `email-qa-checklist` | Runs a QA and proofing pass over an existing email: guardrails, links and images, spelling, accessibility, brand, personalization, localization, performance, compliance and your campaign brief. It reports findings by severity and can post them as comments in Dyspatch or apply fixes once you approve them. |
| `review-block-overrides` | Audits your blocks for hardcoded colours, fonts and borders that override your themes and stop blocks working across themes. It also flags blocks that aren't in any theme or are only in archived themes. Read-only. |
| `block-optimizer` | Analyzes all blocks, chosen themes or a workspace for unused, stale and duplicate blocks; names, descriptions and tag usage; style, accessibility and editability; hotlinked images, ESP tracking links and hardcoded links or HTML. It also checks how well blocks and themes use Dyspatch features: theme logo, variants, mirror layout, `show`, partials, `dys-repeat`, conditionals, block localization, dark mode and Lock Light Mode in Gmail. It reports in Markdown, HTML or PDF, and can apply the fixes you approve. |

The [skill guide](dyspatch-claude-plugin/README.md) covers each workflow in detail.

## Install

For every installation, connect the **Dyspatch MCP server** - `https://app.dyspatch.com/ai/mcp` - in the agent you'll use and sign in with your Dyspatch account. The skills use your existing Dyspatch permissions. Enable code execution if you want to run the bundled preview, link-checking, or block-audit scripts.

### Claude

On a Claude plan with plugins enabled, one upload adds all four skills to your account for Claude on the web, Claude Desktop, and Cowork.

1. Download the [latest `dyspatch.plugin`](https://github.com/getdyspatch/agent-skills/releases/latest/download/dyspatch.plugin).
2. In Claude on the web or Desktop, open [Customize → Plugins](https://claude.ai/customize/plugins).
3. Choose the option to upload a custom plugin and select the downloaded file.

To update, upload the latest file the same way. Earlier versions and release notes are on the [GitHub releases page](https://github.com/getdyspatch/agent-skills/releases).

In Claude, type `/` to browse the installed skills. In Cowork, you can also run a command such as `/dyspatch:create-email`. [Claude plugin guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)

#### Team and Enterprise rollout

A workspace owner can distribute the plugin from [Organization settings → Plugins & skills](https://claude.ai/admin-settings/skills). Upload the plugin and choose whether it is **Available to install**, **Installed by default**, or **Required**. Enterprise owners can also set access by group. If members can't upload or use the plugin, check the organization's skill and plugin settings. [Claude organization setup](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans)

### ChatGPT and Codex

**Codex or a chat with the Codex skill installer.** Paste this into the chat:

```text
$skill-installer getdyspatch/agent-skills
```

The installer can find all four skills in the repository. Once installed, they're available on your next turn. [Codex skill installation guide](https://learn.chatgpt.com/docs/build-skills)

**ChatGPT workspaces with Skills enabled.** If your team has already shared the Dyspatch skills, open **Plugins → Skills**, find them in your workspace library, and select **Install**. To add them yourself, download the repository and zip each folder you want from [the skills directory](dyspatch-claude-plugin/skills/). Keep each skill's `SKILL.md`, scripts, and references together in its own ZIP. In **Plugins → Skills → Add → Upload from your computer**, upload one ZIP per skill. [ChatGPT skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Other agents via npm

If you use an open-source coding agent such as OpenCode, or manage skills alongside a project's source code, use the `skills` CLI. From your project directory, run this with **Node.js 22.20.0 or later**:

```bash
npx skills add getdyspatch/agent-skills
```

Follow the prompts to choose the skills and the agent that should receive them. Use a project installation to share the setup with collaborators, or add `-g` to make the skills available across your projects. [Supported agents and CLI options](https://github.com/vercel-labs/skills)

## Use the skills

Ask for the outcome in a chat with your connected agent. For example:

- “Build an email from this brief using our spring campaign theme.”
- “QA my spring sale email and flag anything I should fix before sending.”
- “Which blocks have hardcoded colours that override my theme?”
- “Which blocks in this workspace are unused or duplicated?”

## Development

The skills and Claude plugin are maintained in [`dyspatch-claude-plugin/`](dyspatch-claude-plugin/). See the [development guide](dyspatch-claude-plugin/README-DEV.md) for build and release instructions.
