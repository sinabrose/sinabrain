# sinabrain-en — sinabrain

A rules-only AI work OS for Claude Code and Codex: a second brain that keeps notes current, role assistants that keep their own context for months, handoffs between them, and operating rules that keep it all light as it grows.

## Install
- Claude Code: `/plugin marketplace add sinabrose/sinabrain`, then `/plugin install sinabrain-en@sinabrose`, then open your work folder and run `/sinabrain-en:setup`.
- Claude desktop app: Plugins → Add → Add marketplace → `sinabrose/sinabrain`, then install **sinabrain-en**.
- Codex: `codex plugin marketplace add sinabrose/sinabrain`, then install **sinabrain-en** from `/plugins`.
- Or paste the prompt from https://sinabrose.com/sinabrain/ (Korean, with videos and a comments section for questions).

## What this plugin runs or changes
- **Runs:** nothing. No hooks, scripts, local MCP servers or executables; every file is Markdown or JSON.
- **Changes, only inside the folder you opened:** adds rule sections to CLAUDE.md and AGENTS.md (existing content is kept; a section with the same heading is updated to the newer version while keeping what you added, changed or removed), creates note folders (notes, personas, hubs, letters, inbox, assets, archive), writes and updates notes from your work, records installed pieces in notes/installed-pieces.md, and saves the original rules to assets/installed-pieces/sinabrain.md for the next update.
- **Does not** touch files outside that folder or Claude's settings and permissions, and sends no data anywhere.

## Example prompts (after installing)
- «From today this chat is my sales assistant. Card sales this month were 12.4 million won.»
- «Pass this on to my tax assistant too; I need it for the VAT return.»
- «What terms did we agree with the coffee bean supplier last week?»
- «Let's do the VAT paperwork next Friday.»

## Source and license
Made by sinabrose · https://sinabrose.com/sinabrain/ · New versions are published there. Licensed under CC BY 4.0 (see LICENSE): free to use and adapt, including commercially, with credit to sinabrose.
