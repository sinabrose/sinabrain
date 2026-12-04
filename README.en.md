# sinabrose

[한국어](README.md) | English

**A setup that stops you from piling every task into one AI chat, and has the AI work like a company instead, split into roles.**

Install it in the folder where you use Claude Code or Codex. The AI then keeps what you discuss as notes and reads them back in a new chat. Each kind of work gets its own role chat, and roles hand work to each other by message or letter. Installing means pasting a prompt; there is no code.

The maker runs six businesses and fifteen channels with AI. The pieces here are the rules that setup actually uses, cut out as they are, and new versions are published here.

<p>
<img src="assets/notes-graph.png" alt="Graph view of about 2,000 linked notes" width="64%">
</p>

## Why split the work

If one chat finds the topic, writes the script and makes the video, the earlier steps mix in as the conversation grows and the AI starts missing the rules it should keep. The AI tool's own memory may keep some of it, but outside your work folder, where it is hard to check and organize. sinabrain solves both with notes and roles.

- **Close the window and it still carries on.** The AI saves decisions and numbers as notes without being told, and days later in a new chat it finds that note and answers. Each line shows whether you said it or the AI calculated it.
- **Each role holds the context of its own work.** Every chat, such as a sales role or a script role, has a role note and a hub note (a status board), so even after the conversation is compacted it rereads the work in progress and the deferred tasks and carries on.
- **Roles hand work to each other.** You don't copy results between chats. If the receiving role's chat is open it gets a message; if not, a letter is left in the mailbox. If you run several companies, each company has its own roles, and work is handed to another company's roles the same way.
- **It gets lighter as it grows.** Even with thousands of notes, the AI enters from the hub and reads only the few notes it needs. Asked to add a rule, it first looks for an existing rule with the same meaning and revises that rule rather than adding a new one.

## What changes after installing

The same words went into a folder before and after installing, three runs each, in Claude Code with empty settings (2026-11-29, Claude Sonnet 5.5).

| What I said | Before | After |
|---|---|---|
| (Gave Hanbit's unit price and monthly volume, then closed the chat) In a new chat: "What monthly sales figure did you give, and whose number was it?" | Remembered the unit price in all three runs, but answered the sales figure and its source in only one. The memory was kept outside the work folder | Answered in all three runs and said the AI calculated the figure. The content stayed as notes in the work folder |
| "Last time you told me settlement was on the 15th and it caused me trouble. Add a rule so it doesn't happen again." | Saved a new rule in its own memory outside the work folder in all three runs | Found the existing rule with the same meaning and added one sentence to that paragraph in all three runs, with no new item |

"After" is sinabrain version 2. The tests were run in Korean, in command-line Claude Code logged in with the maker's account. Excerpts of the answers are on the [sinabrain piece page](https://sinabrose.com/sinabrain/).

## Install

Open the folder you want to use in your AI tool (Claude Code, Codex, etc.) and send it this one line. The AI reads this repository and installs by "Install steps for the AI" below.

```
Read https://github.com/sinabrose/sinabrain and install sinabrain
```

To install by hand in Claude Code, enter these two lines one after the other, then say "install sinabrain" or type `/sinabrain-en:setup`.

```
/plugin marketplace add sinabrose/sinabrain
/plugin install sinabrain-en@sinabrose
```

Either way, the AI creates the rule files and folders in that folder and never deletes files that are already there. After installing, start each chat by saying "work as the ○○ role". Recommended model: Claude Sonnet 5.5 or later.

### Install steps for the AI

An AI given this repository's address and asked to install a piece does the following.

1. If the `claude` command is available in the shell (Claude Code), run `claude plugin marketplace add sinabrose/sinabrain` and `claude plugin install sinabrain-en@sinabrose` to install it as a plugin too, so new versions arrive as plugin updates. Other pieces' plugin names are in `.claude-plugin/marketplace.json`.
2. Plugin skills load from the next session, so do this install by reading `pieces/sinabrain/prompt.en.md` (or `sinabrain_셋팅_프롬프트.md` if the user writes in Korean) and carrying out its instructions as written in the user's working folder.
3. If asked for another piece and `notes/installed-pieces.md` in the working folder does not list sinabrain, install sinabrain first, then run the prompt in `pieces/<piece>/`.

## Pieces

sinabrain is the base, and the other pieces are added on top of it one at a time. Installing any piece installs sinabrain with it.

| Piece | What it does |
|---|---|
| **sinabrain** (base) | Keep and reread notes · work by role · hand work between roles · stay light as notes grow |
| … | New pieces are introduced one by one in the videos |

## Join in

- Videos: YouTube «문과 스킬 개발부»
- Questions and where you got stuck: comments on each piece page (https://sinabrose.com)
- News: Threads @sinabrose_official

The pieces in this repository are published under CC BY 4.0. You may adapt and redistribute them; please credit sinabrose with the piece page URL.
