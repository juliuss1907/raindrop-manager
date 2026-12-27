# raindrop-manager

An agent skill that saves, sorts, looks up and tidies bookmarks in [Raindrop.io](https://raindrop.io) through its official MCP server. It works with any agent that reads `SKILL.md`, including Claude Code and Codex.

## What it does

- Saves any link with a clean address, a clear title, a one-sentence note and one to three tags.
- Reads your collections live and picks the best fit. If none fits, it keeps the link in Unsorted and proposes a new collection.
- Checks for duplicates before saving.
- Finds links you saved earlier.
- Asks before it deletes, renames, moves or merges anything.

The skill is written for Julius's own library: it replies in Vietnamese and writes notes in English. Edit `SKILL.md` to change that.

## What it needs

The official Raindrop MCP server: `https://api.raindrop.io/rest/v2/ai/mcp`. You sign in through the browser, so no token is needed.

Claude Code:

```bash
claude mcp add --transport http --scope user raindrop https://api.raindrop.io/rest/v2/ai/mcp
```

Then run `/mcp` inside Claude Code and sign in.

Codex:

```bash
codex mcp add raindrop --url https://api.raindrop.io/rest/v2/ai/mcp
codex mcp login raindrop
```

## Install

While this repo is private, sign in to GitHub on your machine first, for example with `gh auth login`.

### Both agents at once

```bash
npx skills add juliuss1907/raindrop-manager -g -a claude-code -a codex
```

### With git

Claude Code reads personal skills from `~/.claude/skills`:

```bash
git clone https://github.com/juliuss1907/raindrop-manager ~/.claude/skills/raindrop-manager
```

Codex reads personal skills from `~/.agents/skills`:

```bash
git clone https://github.com/juliuss1907/raindrop-manager ~/.agents/skills/raindrop-manager
```

Run `git pull` in that folder to update. Restart the agent if the skill doesn't show up.

## Use

Send the agent a link and ask it to save it, or ask for something you saved before. For example: "Lưu link này vào Raindrop".
