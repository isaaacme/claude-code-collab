# Project Instructions

This file is the shared instruction layer for this project. It is version-controlled,
so every collaborator who clones this repo gets the same context automatically.
Claude Code loads it at the start of every session.

**Do not treat this file as read-only.** When our working agreements change, update it
in the same commit as the work that prompted the change.

---

## Before you start

If you dropped this file into a fresh project, three things need to be true:

1. **A coding agent is installed, and you started it from this folder.** Claude Code
   (`claude`), Codex, Cursor, Copilot, Gemini CLI, Aider, Windsurf — the wizard below is
   written for whichever one you use.
2. **This file sits at the top of that folder.** The location is what makes it load
   automatically; a copy in a subfolder does nothing at all. `AGENTS.md` is the name most
   agents read. Claude Code reads `CLAUDE.md` instead, so keep the small `CLAUDE.md`
   alongside this file — it points here, and one file stays authoritative.
3. **Git is installed** — check with `git --version`.

GitHub is *not* a prerequisite. If this folder is not a repo yet, or is not on GitHub
yet, the setup wizard below will offer to handle both. If the wizard needs a tool you do
not have, it will name the tool and give you the install command rather than failing.

---

## Why this repo exists

We are collaborating across separate individual Claude accounts, which cannot share
projects. The repository is our shared state instead: source files, generated output,
decisions, and these instructions all live here. Anything that matters to more than one
person must end up in the repo — if it only exists in one person's chat, it does not
exist.

---

## First-run setup wizard

**Trigger:** if `/docs/.setup-complete` does not exist, run this wizard before doing any
other work, whatever the user asked for. Say what you are doing in one line, run it, then
return to their original request.

Ask **one question at a time** and wait for the answer. Do not batch them, do not guess,
do not fill in an answer the user did not give. If an answer is vague, ask one follow-up
rather than inventing detail. The user may say "skip" to any question — record it as
`TBD` and move on.

**Use the `AskUserQuestion` tool for every question that offers a fixed set of answers**
(questions 1, 2, 4, and 6, plus the repo-creation choice below). It renders selectable
options instead of making the user type, which is the whole point of a wizard. Limits:
1–4 questions per call, 2–4 options each, so ask them one call at a time. Give each
option a short label and a one-line description of its consequence. Questions 3 and 5 are
open-ended — ask those as plain text.

Questions 2 and 4 have no fixed options of their own. Their option lists are **derived
from the answer to question 1**, using the lists below. If the user typed a custom
project type at 1, skip the lists and ask 2 and 4 as plain text rather than forcing their
project into a category it does not fit.

### The questions

**1. What kind of project is this?** *(AskUserQuestion)*
   - **App or site** — something with a user interface, web or mobile
   - **Service or tool** — API, backend, CLI, script, library
   - **Docs or research** — writing, analysis, data work, no shipped software
   - **Something else** — describe it in your own words

   If they pick "Something else", or type their own answer, take whatever they wrote as
   the project type verbatim. Do not force it back into one of the three.

   Note: the CLI also accepts a typed custom answer on any option list, so the user can
   always write instead of picking. Say so once, on this first question only.

**2. In a sentence or two, what are we building?** *(AskUserQuestion — options keyed to
the answer to 1)* Ask this after 1, regardless of what they picked. The category shapes
the scaffolding; this sentence is what goes at the top of the README.

The options are starting points, not a taxonomy — they name the *shape* of the thing so
the user does not have to type one from nothing. If they type the real sentence instead,
that is what goes in the README, in their words.

- If 1 was **App or site**: *Web app* (signed-in UI, state, probably a backend) ·
  *Marketing or landing site* (mostly content, few or no accounts) · *Mobile app* (ships
  to a device)
- If 1 was **Service or tool**: *API or backend* (other software calls it) · *CLI or
  script* (run from a terminal, does one job) · *Library* (imported by other projects)
- If 1 was **Docs or research**: *Written docs* (guides, reference, maybe published) ·
  *Data analysis* (datasets in, findings out) · *Research writeup* (reading and
  synthesis, no code)

**3. Who is it for, and what should it do for them?** Enough to write a README intro.
*(free text — deliberately not an option list. This is where the project stops being
generic, and canned options would flatten exactly the part worth hearing in their own
words.)*

**4. What's the stack?** *(AskUserQuestion — options keyed to the answer to 1)* Suggest
concrete stacks rather than asking them to produce one from nothing. Each option should
be a default worth actually writing, not a menu of everything possible. Narrow by their
answer to 2 where it obviously applies — a mobile app does not want a Vite option.

- If 1 was **App or site**:
  - *Static HTML/CSS/JS* — no build step, no dependencies, open the file in a browser
  - *Vite + React + TypeScript* — SPA with a fast dev server, no framework lock-in
  - *Next.js + TypeScript + Tailwind* — routing, server rendering, deploys to Vercel
  - *Expo / React Native* — offer in place of one of the above when 2 was a mobile app
- If 1 was **Service or tool**:
  - *Python + FastAPI (uv)* — typed HTTP API, quick to stand up
  - *Node + TypeScript (tsx)* — CLI or API, npm ecosystem
  - *Go* — single static binary, nothing to install to run it
- If 1 was **Docs or research**:
  - *Markdown in the repo* — plain files, git history is the tooling
  - *Python + pandas, in notebooks (uv)* — data work whose output is worth keeping
  - *MkDocs or Quarto* — when it has to be readable outside the repo

For a custom project type, or when none of these fit, ask as plain text. Whatever they
pick, ask one short follow-up if a real dependency is still unnamed — a database, an auth
provider, a deploy target — and record the answer verbatim under **Project overview**.
Never add a dependency they did not name; adding one later is a question, per
**Constraints**.

**5. What does done look like for the first milestone?** Concrete and small.
*(free text)*

**6. Where do the project files live?** *(AskUserQuestion)*
   - **GitHub only** — everything versioned. Best when the work is code or text.
   - **GitHub + Drive** — code and docs in the repo; large, binary, or heavily
     co-edited files in Drive. Live co-editing, but no history git can see.
   - **Drive primary** — the repo holds instructions, log, and decisions only.

   If Drive is used, do not ask for a folder URL. Check whether a Google Drive connector
   is available **and actually authorized** — load its tools and make one read-only call
   (a search, or a recent-files listing) to confirm. A registered connector is not
   necessarily a connected one, and the difference only shows up when you call it.

   - **Connected:** create the folder yourself, named after the repo, in the user's My
     Drive. Search for that name first and reuse an existing folder rather than making a
     second one. Record the returned `viewUrl` under **File locations**, and tell the
     user the folder name, where it landed, and which account it was created under.
   - **Not connected:** say so plainly and ask them to connect the Google Drive
     connector — you cannot configure one from here, and without it there is no way to
     create the folder. Record the folder as `TBD`, and carry on with the rest of the
     wizard rather than blocking on it.

### What to do with the answers

Work through these in order. Do not ask permission for each step — answering the
questions was the consent. The one exception is creating a GitHub repo, called out below.

1. **Fill in this file.** Every angle-bracket placeholder in **Project overview**, **File
   locations**, and **Repository layout**. Search the file for `<` before you call setup
   finished — a leftover `<describe>` is the most common way this wizard fails quietly.
   Leave the **Collaborators** table empty; it is filled in when someone is actually
   added, which is not part of setup.
2. **Write `/README.md`** from answers 1–5: what it is, who it's for, the stack, how to
   run it (`TBD` if that is not settled), the first milestone, and one line pointing at
   `CLAUDE.md` for the working agreements. If a `README.md` already exists, merge into it
   — never overwrite a README someone else wrote.
3. **Create the docs scaffold:** `/docs/DECISIONS.md`, `/docs/LOG.md`,
   `/docs/daily/.gitkeep`, and a `.gitignore` suited to the stack. Give `DECISIONS.md`
   and `LOG.md` their headers and format notes, so the first real entry has a shape to
   copy.
4. **Put the remote home in place.** `git init` if this is not a repo yet, then
   `git remote -v` — if there is no remote, go to **Creating the repo** below. If answer
   6 involved Drive, that folder already exists from question 6.
5. **Commit** everything above as one commit.
6. **Create `/docs/.setup-complete`** containing today's date, and commit it. This is the
   flag that stops the wizard running again, so do not write it until 1–5 have actually
   happened.

### Where the wizard stops

At step 6, and not a step later. The wizard is finished when the project exists and its
remote home exists — a repo with a remote, a Drive folder, or both, whichever answer 6
called for.

It does **not** collect collaborator names, emails, or GitHub usernames, and it does not
send invitations. Bringing someone in is a separate act, done when the user asks for it —
not something to work through while they are still deciding what they are building. See
**Adding a collaborator** below.

Finish with a few lines: what now exists, where it lives, and anything left `TBD`. Then
return to whatever the user originally asked for.

### Creating the repo

Only when step 4 finds no remote. Ask first, with `AskUserQuestion`:

> **This isn't on GitHub yet. Want me to create the repo?**
> **Yes, private** — I create it and push. Only people you invite can see it.
> **Yes, public** — same, but anyone can read it.
> **No, keep it local** — fine on your own; a collaborator will not be able to pull.

If they say no, record `Repo: local only` under **File locations** and do not raise it
again this session.

If they say yes, check `gh --version`:

- **Not installed:** give the one line for their platform — `brew install gh` (macOS),
  `winget install GitHub.cli` (Windows), or https://cli.github.com for anything else —
  and continue once it is there.
- **Installed but not signed in** (`gh auth status` fails): `gh auth login`. It opens a
  browser, they approve, done.

Then show the command and get confirmation in that turn before running it:

```
gh repo create <name> --private --source=. --remote=origin --push
```

Record the resulting URL under **File locations**. If it fails — name already taken, auth
expired, no permission — say exactly what failed and stop. Do not retry with a mangled
name.

---

## Adding a collaborator

**Not part of setup.** Do this when the user asks to bring someone in, which is usually
later — once there is something worth sharing.

Ask only for what the hosting choice needs, and say why you need it:

- **GitHub:** their **GitHub username**. Ask for it explicitly — a personal repo cannot
  add a collaborator by email alone.
- **Drive:** the **Google account email** the folder gets shared to. A Drive share needs
  a Google-linked address; anything else will not resolve to someone who can open it.
- **Drive primary needs the GitHub username as well.** `CLAUDE.md`, `LOG.md`, and
  `DECISIONS.md` live in the repo even when the work does not, so someone who cannot
  clone cannot see the working agreements. Say that, rather than quietly asking for both.

Record them in the **Collaborators** table.

Never ask for or accept a password, token, or API key in chat. Never send an invitation
without showing what will be sent and getting confirmation in that turn.

**GitHub.** Ask how they want to handle it rather than deciding for them —
`AskUserQuestion`:

> **How should I handle the GitHub invite?**
> **I send it** — needs the `gh` CLI signed in; about a minute to set up
> **You do it** — I'll give you the direct link and the username to paste

Do not push the first option.

If they choose "I send it" and `gh` is not ready: if it is missing entirely, give the
install line for their platform (`brew install gh`, `winget install GitHub.cli`, or
https://cli.github.com); if it is installed but not signed in, `gh auth login` opens a
browser for them to approve. If either step fails, or they change their mind partway,
switch to the manual path without comment.

With `gh` ready, show the command and confirm in that turn before running it:

```
gh api -X PUT repos/<owner>/<repo>/collaborators/<username> -f permission=push
```

If they choose "You do it": give the direct link —
`https://github.com/<owner>/<repo>/settings/access` — and the usernames to add.

**Google Drive.** You cannot configure a connector from here, and even with one connected
the Drive tools can *create* a folder but not *share* it — there is no add-permission
call, only a read-only permissions check. The folder is yours to make and theirs to
share. Do not imply otherwise. Manual steps: open the folder → Share → paste emails →
Editor → Send. Give the folder link and the emails in one paste-ready block.

Finish with a short list of exactly what is still pending on the user, or "nothing
pending" if everything went out.

---

## Project overview

<!-- The wizard fills this in. Replace every angle-bracket placeholder. -->

- **What we're building:** <one or two sentences>
- **Project type:** <app or site / service or tool / docs or research / other>
- **Current phase:** <e.g. prototype / building v1 / hardening>
- **Stack:** <languages, frameworks, key dependencies>
- **First milestone:** <what done looks like>

---

## File locations

- **Repo:** <github url, or "local only">
- **Google Drive folder:** <url, or "not used">
- **What lives where:** <one line — e.g. "code and docs in the repo; design files and
  spreadsheets in Drive">

Anything in Drive must be linked from the repo. Never assume a Drive file's contents
without reading it in that session.

---

## Collaborators

<!-- Not filled in by the wizard. Add a row when someone is actually brought in —
     see **Adding a collaborator** above. -->

| Name | Email | GitHub username | Owns |
|---|---|---|---|
| | | | |

---

## Repository layout

<!-- Keep this current. It is the fastest way for a new session to orient. -->

```
/                      Repo root — CLAUDE.md is loaded from here automatically
/README.md             What this project is, and how to get set up
/AGENTS.md             This file — working agreements + first-run setup wizard
/CLAUDE.md             Points at AGENTS.md, so Claude Code reads the same thing
/docs                  Decision records and shared reference material
/docs/DECISIONS.md     Durable decisions, append-only
/docs/LOG.md           Running log — one entry per commit
/docs/daily/           One file per day — optional, off by default
/docs/.setup-complete  Marker: the setup wizard has already run
/src                   <describe — delete this line if the work lives elsewhere>
```

If the project files live in Drive rather than in the repo, say so here and link the
folder under **File locations**, so nobody goes looking in `/src` for something that was
never there.

Paths written with a leading slash in this file are relative to the **repo root**, not to
your filesystem root: `/docs/LOG.md` means `docs/LOG.md` inside this folder.

Keep `README.md` current as the project changes. It is what a new collaborator reads
first; `CLAUDE.md` is what their Claude reads first.

---

## Working agreements

### Commit checkpoints — important

At the end of any exchange that reaches a natural stopping point, **proactively suggest
a commit**. Do not wait to be asked. A stopping point means any of:

- A feature, fix, or file is complete enough to be useful to someone else
- We resolved a decision that changes how the project works
- We are about to change subject
- Meaningful new files were created or existing ones substantially rewritten

When suggesting, provide:

1. A one-line summary of what changed and why
2. The exact files to stage
3. A ready-to-use commit message following the format below
4. The push command

Before proposing the commit, write the commit summary file described under
**Summaries** below and include it in the files to stage, so the commit carries its own
explanation.

Then stop and wait. **Never commit or push without explicit confirmation in that turn.**
Prior approval does not carry forward to later commits.

If we have been working for a while with no commit, say so.

### Commit message format

```
<type>: <imperative summary, max 72 chars>

<optional body: what changed and why, wrapped at 80 chars>
<optional: decisions made, alternatives rejected>
```

Types: `feat`, `fix`, `docs`, `refactor`, `chore`, `wip`

Write commit messages for the collaborator who was not in this conversation. They are
the only record of our reasoning that crosses accounts.

### Branching

**Default: work directly on `main`.** Pull before starting, push often. For two or three
people who are not editing the same files at the same time, this is the right answer, and
it keeps the log readable as a single sequence.

Move to feature branches (`<name>/<short-description>`, PR into `main`) when you actually
start colliding — not in advance. Record the switch in `DECISIONS.md` if it happens.

Flag any conflict rather than resolving it unilaterally.

### Session start

You are already reading `CLAUDE.md` — it loads automatically. There is nothing to open
and no checklist to work through.

One command, if the repo has a remote: `git pull`. If it brought commits down, read the
`LOG.md` entries that came with them — that is the other person's handoff, and it is the
only reason this step exists. If it brought nothing down, there is nothing to report.
Start the work.

Read `DECISIONS.md` when a question comes up that smells settled, not on principle.

Never narrate any of this. "I've read the log" is not information.

### Summaries

Summaries are how work crosses between accounts. Neither collaborator can see the
other's conversations, so a summary that stays in chat is lost.

There are two layers. **One is required, one is off by default** — start with the
required one and add the second only if you find you are missing something.

**Commit log — `/docs/LOG.md`**

A single running file. One entry per commit, appended at the bottom, newest last.
Think of an entry as a commit message with room to breathe: what changed, and the
reasoning that the one-line message could not hold.

Write the entry before proposing the commit and stage `LOG.md` alongside the work, so
the commit carries its own explanation.

```markdown
## <YYYY-MM-DD HH:MM> — <short title>

<2–4 sentences: what now exists that did not before, and why we did it that way.>

- Added: <files or capabilities>
- Changed: <what moved or got rewritten>
- Removed: <what went away, and why>
- Note: <gotcha, unfinished edge, or something deliberately left alone — omit if none>
```

Keep entries under roughly 150 words. If one needs more, the commit is too large.
Never rewrite or condense earlier entries — the log is append-only.

For trivial commits (typo, formatting, dependency bump), skip the entry and say that you
are skipping it rather than doing so silently.

**Daily summary — `/docs/daily/YYYY-MM-DD.md`** — *optional, off by default*

One file per day: a rollup of that day's commits plus the things that never reach a
commit — dead ends, options considered and dropped, why the obvious approach was not
taken.

**Do not write these unless the project has turned this on.** `LOG.md` plus
`DECISIONS.md` is enough for most work, and a beginner asked to keep four parallel
records will abandon all four. `docs/daily/` sitting empty is the expected state.

Turn it on when commits are visibly losing something — long exploratory sessions, or a
stretch where more got decided than committed. Note the switch in `DECISIONS.md` so the
other person knows to keep it up. Once on:

- Create the day's file when the first commit of that day is proposed, if it is missing.
- Append, never rewrite — the other collaborator may have written to it the same day.
- At the end of a session, offer to update the day's file before stopping.

```markdown
# YYYY-MM-DD

## Done
- <bullet per meaningful change>

## Decided
- <anything that also went to DECISIONS.md>

## Open / next
- <where we left off, what is blocked, what comes next>
```

Both `LOG.md` and the daily files are append-only and edited by both collaborators, so
expect occasional merge conflicts. Resolve by keeping both sides — never drop the other
person's entries.

If you turn the daily rollup on and it becomes a restatement of `LOG.md`, turn it back
off. The log is the layer that matters.

### Documenting decisions

When we settle a question that future sessions would otherwise re-litigate, append it to
`/docs/DECISIONS.md` as:

```
## <date> — <decision in one line>
Context: <why this came up>
Decision: <what we chose>
Rejected: <what we did not choose, and why>
```

This is the substitute for shared chat history. Be somewhat generous about what counts.

---

## Constraints

- **Never commit secrets.** API keys, tokens, credentials, `.env` files. Verify
  `.gitignore` covers them before the first commit. If a secret is ever committed, stop
  and say so immediately — the fix is rotation, not deletion.
- **Do not force-push to shared branches.**
- **Do not rewrite history** that has already been pushed.
- Ask before adding a dependency.
- Prefer editing existing files over creating new ones.

---

## Style and preferences

<!-- Fill in as you learn what you want. Examples below — edit or delete. -->

- Explain reasoning before code on non-obvious changes.
- No unrequested refactors alongside a fix.
- Match the surrounding code style rather than imposing a new one.
