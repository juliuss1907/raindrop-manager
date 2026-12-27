# raindrop-manager

An agent skill that saves, sorts, finds and tidies bookmarks in [Raindrop.io](https://raindrop.io) through its official MCP server.

It has two parts, and every agent needs both: the **skill** (`SKILL.md`, the instructions) and the **Raindrop MCP connection** (the access to your bookmarks).

## What it does

- Saves any link with a clean address, a clear title, a one-sentence note and one to three tags.
- Reads your collections live and picks the best fit. If none fits, it keeps the link in Unsorted and proposes a new collection.
- Checks for duplicates before saving, and finds links you saved earlier.
- Asks before it deletes, renames, moves or merges anything.

The skill is written for Julius's own library: it replies in Vietnamese and writes notes in English. Edit `SKILL.md` to change that.

## Quick install: tell your agent

Paste this line to any agent that can run commands on your machine:

```text
Install the agent skill from https://github.com/juliuss1907/raindrop-manager into your personal skills folder as "raindrop-manager", then add the remote MCP server https://api.raindrop.io/rest/v2/ai/mcp under the name "raindrop" with OAuth browser sign-in, and tell me when I need to sign in.
```

While this repo is private, the machine must be signed in to GitHub first, for example with `gh auth login`.

## Coding and terminal agents

### 1. Install the skill

```bash
npx skills add juliuss1907/raindrop-manager -g -a claude-code
```

Change the last word for another agent, or repeat `-a` for several:

| Agent | Name after `-a` |
| --- | --- |
| Claude Code | `claude-code` |
| Codex | `codex` |
| Cursor | `cursor` |
| Gemini CLI | `gemini-cli` |
| Hermes | `hermes-agent` |
| OpenClaw | `openclaw` |

### 2. Connect Raindrop

Each one opens your browser to sign in. No token is needed.

**Claude Code**, then run `/mcp` to sign in:

```bash
claude mcp add --transport http --scope user raindrop https://api.raindrop.io/rest/v2/ai/mcp
```

**Codex**

```bash
codex mcp add raindrop --url https://api.raindrop.io/rest/v2/ai/mcp
codex mcp login raindrop
```

**Cursor**: type `/add-plugin raindrop` in the chat, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "raindrop": { "url": "https://api.raindrop.io/rest/v2/ai/mcp" }
  }
}
```

**Gemini CLI**, then run `/mcp auth raindrop` to sign in:

```bash
gemini mcp add --transport http --scope user raindrop https://api.raindrop.io/rest/v2/ai/mcp
```

**Hermes**

```bash
hermes mcp add raindrop --url https://api.raindrop.io/rest/v2/ai/mcp --auth oauth
```

**OpenClaw**

```bash
openclaw mcp add raindrop --url https://api.raindrop.io/rest/v2/ai/mcp --transport streamable-http --auth oauth
openclaw mcp login raindrop
```

## Web and personal assistants

| Assistant | Add the skill | Connect Raindrop | Plan |
| --- | --- | --- | --- |
| **Claude** | **Plugins** > **Add** > **Upload plugin**, or **Customize** > **Skills** > **+** > **Create skill** > **Upload a skill**. Upload the ZIP below. | [Raindrop's Claude guide](https://help.raindrop.io/integrations/claude) | Any |
| **Claude Duet** | Nothing to add: it uses the skills in your Claude account. | Uses the connectors in your Claude account. | Paid |
| **ChatGPT** | **Plugins** > **Skills** > **Add** > **Upload from your computer**. No Skills tab? Add `SKILL.md` to a project's files and write "Follow SKILL.md" in its instructions. | [Raindrop's ChatGPT guide](https://help.raindrop.io/integrations/chatgpt) | Raindrop: any. Skills tab: Business, Enterprise, Edu, Healthcare |
| **ChatGPT dots** | Paste `SKILL.md` into the chat and ask your dot to remember it as "raindrop-manager". | **Customize** > **Plugins**, if Raindrop.io is offered there. | Pro, Business, Enterprise |
| **Grok** | Upload `SKILL.md` at [grok.com/skills](https://grok.com/skills). | [grok.com/connectors](https://grok.com/connectors) > **New Connector** > **Custom**, then paste the MCP address. | Connectors: any |
| **Grok Bot** | Paste `SKILL.md` into the chat and ask the bot to save it as a skill called "raindrop-manager". | [Raindrop's Grok Bot guide](https://help.raindrop.io/integrations/grok-bot) | Premium, Super, Ultra |
| **Gemini** | **Customize** > **Skills** > **Create** > **Upload**, then choose `SKILL.md`. | [Raindrop's Gemini guide](https://help.raindrop.io/integrations/gemini). Google limits this to personal accounts in the US, in English. | Not stated |

The MCP address is `https://api.raindrop.io/rest/v2/ai/mcp`. Without the Raindrop connection, an assistant can read the skill but can't save or find anything.

To make the ZIP for Claude, run this inside a clone of this repo:

```bash
git archive --prefix=raindrop-manager/ -o raindrop-manager.zip HEAD SKILL.md
```

## Use

```text
/raindrop-manager save this link https://example.com/article
/raindrop-manager find the PDF tools I saved
/raindrop-manager tidy my Unsorted collection
```

The slash form differs in some agents: use `$raindrop-manager` in Codex, `@` in ChatGPT and `/skill raindrop-manager` in OpenClaw. In Gemini CLI, or anywhere else it doesn't work, just ask: "Use raindrop-manager to save this link ...".
