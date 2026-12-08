---
name: rezumate-career
description: Use the user's RezuMate career record (accomplishments, goals, timeline, weekly recaps) to write resumes, resume bullets, cover letters, performance review self-assessments, promotion cases, LinkedIn summaries and interview answers grounded in what they actually did. Use when the user mentions RezuMate, their career record, or asks for any of these documents.
---

# RezuMate career record

RezuMate keeps the user's career record on their own computer. The `rezumate`
MCP server gives you read-only access to it. Use it so every claim you write
comes from something the user recorded, not from guesswork.

## Tools

| Tool | Use it for |
|---|---|
| `list_accomplishments` | The raw material: what they did, when, with what result. Filter by `query`, `from`/`to` (YYYY-MM-DD) or `state`. |
| `list_goals` | What they are working toward; frames a review or a cover letter. |
| `get_timeline` | Companies and roles, for resume structure and dates. |
| `get_weekly_recap` | One week in detail (`isoWeek` like `2026-W49`). |

All tools are read-only. Nothing you do here changes the record.

## Rules that matter

1. **Respect provenance.** Every accomplishment has a `state`:
   - `verified` and `user_confirmed`: the user stands behind it. Use freely.
   - `user_authored`: the user wrote it; use it, and prefer ones with evidence.
   - `ai_suggested`, `ai_edited`: an AI proposed it and the user has **not**
     confirmed it. Never present these as facts. Leave them out, or list them
     separately and ask the user to confirm.
   - `needs_review`: ask before using.
2. **Never invent numbers.** Use the metrics in the record. If a bullet needs a
   number the record does not have, write a placeholder like `[X%]` and say so.
3. **Keep it on this computer.** The record is private. Do not paste it into
   web searches, other tools or services unless the user asks you to.
4. **Cite what you used.** After drafting, list the accomplishments you drew on
   (title and date) so the user can check them.

## Common jobs

- **Resume bullets for a role:** `get_timeline` for the role and dates, then
  `list_accomplishments` with that date range. One bullet per accomplishment:
  action, scope, result.
- **Performance review / self-assessment:** `list_accomplishments` for the review
  period, grouped by goal from `list_goals`.
- **Interview answers (STAR):** `list_accomplishments` with `query` set to the
  theme (for example "conflict", "launch", "migration").
- **Tailoring to a job post:** read the post, pull the matching accomplishments
  with `query`, and lead with the closest matches.

## If the tools are missing or fail

The RezuMate app must be installed and opened at least once.
- "No RezuMate vault": ask the user to open RezuMate.
- The server will not start: in RezuMate, open Settings > AI tools and connect
  this tool (no Node needed), or install Node 22.22+ for the plugin's `npx` command.
