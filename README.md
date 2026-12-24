# ChaiBuilder Skills

Agent skills for [ChaiBuilder](https://chaibuilder.com) projects (Next.js + Payload CMS, powered by `chaipro`). They work with Claude Code, Cursor, Codex, GitHub Copilot and other agents that support the [Agent Skills](https://agentskills.io) format.

## Install

Run this command in the root of your project:

```bash
npx skills add chaibuilder/skills
```

The command asks which agents to install for. To skip the questions, name the agents:

```bash
npx skills add chaibuilder/skills --skill chaibuilder -a claude-code -a cursor -y
```

Add `-g` to install for your user account instead of one project.

While this repository is private, you need read access to it, and Git must be signed in to GitHub on your machine. If the short form fails, use the SSH address:

```bash
npx skills add git@github.com:chaibuilder/skills.git
```

## Use

Ask your agent for the task in plain words, for example "deploy this ChaiBuilder project to Vercel". The agent loads the matching guide.

## What is included

One skill, `chaibuilder`, with these guides:

| Guide | Task |
| --- | --- |
| [deploy-vercel](skills/chaibuilder/references/deploy-vercel.md) | Deploy to Vercel |
| [deploy-cloudflare](skills/chaibuilder/references/deploy-cloudflare.md) | Deploy to Cloudflare Workers |
| [configure-storage-bucket](skills/chaibuilder/references/configure-storage-bucket.md) | Store media in R2, S3 or Supabase |
| [connect-mcp](skills/chaibuilder/references/connect-mcp.md) | Connect an AI client to `/api/mcp` |
| [create-custom-block](skills/chaibuilder/references/create-custom-block.md) | Create a custom block |
| [add-multilingual](skills/chaibuilder/references/add-multilingual.md) | Add languages |
| [toggle-builder-flags](skills/chaibuilder/references/toggle-builder-flags.md) | Turn editor features on or off |
| [upgrade-chaipro](skills/chaibuilder/references/upgrade-chaipro.md) | Upgrade `chaipro` |

## Update or remove

```bash
npx skills update chaibuilder
npx skills remove chaibuilder
```

## Add a skill

Create `skills/<name>/SKILL.md`. The `name` in its frontmatter must match the folder name. Put longer guides in `skills/<name>/references/`. Test it from a clone before you push:

```bash
npx skills add ./ --list
```
