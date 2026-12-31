---
name: itsjustmy-mcp
description: Manage itsjustmy.blog through the official MCP server itsjustmy (https://itsjustmy.blog/mcp). Use when the user wants to list or read posts, create or edit drafts, check metrics, read or edit appearance or profile, or (only when they explicitly ask) publish a post. Prefer this skill when the agent can call MCP tools without a terminal. For local image or cover uploads from disk, use the itsjustmy-cli skill.
---

# itsjustmy MCP

The official MCP server for [itsjustmy.blog](https://itsjustmy.blog/mcp) is Streamable HTTP JSON-RPC 2.0 at `https://itsjustmy.blog/mcp`. Auth is `Authorization: Bearer <token>` with the same agent token as the CLI (`itsjustmy_...`). The plugin reads that secret from `ITSJUSTMY_TOKEN`. Nothing to install.

Write and publish actions respect the active plan and the token scopes.

## Rules

1. **Prefer the `itsjustmy` MCP server** to list and read posts, create and edit drafts, check metrics, read and edit appearance and profile, and publish only when the user explicitly asks.
2. **Never publish (`publish_post`) on your own.** Confirm the slug and wait for an explicit user instruction to publish that post.
3. **Never print, paste, log, or commit `ITSJUSTMY_TOKEN`.** Do not echo it, put it in a repository file, or repeat it in chat.
4. **Respect scopes** (`draft`, `publish`, `profile`, `appearance`). If a tool says a scope or the Pro plan is missing, tell the user which one is missing and stop. Do not look for a way around it.
5. **Local images and covers from disk** belong to the `itsjustmy-cli` skill. This MCP server has no tool to upload a file from the local filesystem.
6. **Write in the user's language** and keep their voice. Do not invent facts, quotes, metrics, or links.

## Tools

| Tool | Scope | What it does |
| --- | --- | --- |
| `list_posts` | `draft` | Lists posts (`status`: `all` \| `draft` \| `published`, `limit`). |
| `get_post` | `draft` | Gets a post by id or slug (content, category, tags, public URL). |
| `create_draft` | `draft` | Creates a draft. Never publishes. |
| `update_draft` | `draft` | Edits title, content, category, or tags of a draft. |
| `get_metrics` | `draft` | Views for 7 and 30 days, and the most-read posts. |
| `get_appearance` | `draft` | Current appearance and valid options. |
| `publish_post` | `publish` | Publishes a draft, or creates and publishes. |
| `update_appearance` | `appearance` | Changes layout, theme, tokens, manifesto, toggles, or home blocks. |
| `update_profile` | `profile` | Changes name, bio, tagline, or links. |

Every token includes `draft`. `publish`, `profile`, and `appearance` are optional. If a tool returns an error such as `Scope publish requerido`, name the missing scope and stop.
