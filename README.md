# Claude Socratic 

![Low resolution image from Socrates statue](./soclaude.webp)

Personal learning environment. The goal is understanding, not shipping code quickly.

```
┌─────────────────────────────────────────────────────────────────┐
│                        LEARNING CYCLE                           │
│                                                                 │
│   CLAUDE.md + KNOWLEDGE.md (starts empty)                       │
│        │                                                        │
│        ▼                                                        │
│   code session                                                  │
│   (Socratic tutor)                                              │
│        │                                                        │
│        ▼                                                        │
│   /log-session ──────► SESSIONS.md                              │
│   (log + session questions)  │                                  │
│                    answer questions                             │
│                              │                                  │
│                              ▼                                  │
│                    /review-session ──────► SESSIONS.md          │
│                    (grade your answers)   (feedback appended)   │
│                              │                                  │
│                              ▼                                  │
│                    /sync-knowledge ──────► KNOWLEDGE.md         │
│                    (update concept map)    (Claude reads this   │
│                              │              next session)       │
│                              ▼                                  │
│                    /improve-claude ──────► CLAUDE.md            │
│                    (fix teaching friction) (teaching rules      │
│                                             get sharper)        │
└─────────────────────────────────────────────────────────────────┘
```

---

## How this works

This repo is a hands-on learning setup where Claude Code acts as a Socratic tutor — not a pair programmer. The methodology is built around three principles:

1. **You write the code.** Claude never edits or writes code files. It guides, questions, and explains.
2. **Understanding over speed.** Every bug and compiler error is a teaching moment.
3. **The system improves over time.** Feedback from each session shapes how Claude teaches going forward.

---

## The Socratic approach (`CLAUDE.md`)

`CLAUDE.md` at the root defines Claude's teaching behavior for this project. Key rules:

- **Never write code directly** — no copy-paste solutions, no file edits
- **Socratic method** — ask leading questions before explaining, help you build the mental model yourself
- **Read docs before teaching** — Claude never explains a library or trait without first fetching the official docs or reading the source
- **Proactively use tools** — Claude searches and reads the codebase itself, never asks you to paste existing code
- **Track your knowledge** — Claude reads `KNOWLEDGE.md` at the start of each session and doesn't re-ask about concepts you've already mastered
- **Know when to give a direct hint** — when you're genuinely stuck, Claude drops the Socratic loop and gives one concrete nudge

`CLAUDE.md` is a living document. When you notice Claude is teaching poorly — asking repetitive questions, being too withholding, or making wrong assumptions about your level — document that feedback and update the rules. The file gets better as the sessions accumulate.

---

## Session workflow

### 1. Work on a project

Build something in one of the subdirectories (e.g. `project`). Claude guides you through it using the Socratic method.

### 2. Log the session — `/log-session`

At the end of a session, run `/log-session`. Claude reads the conversation, then appends a new entry to `SESSIONS.md` inside the project directory with:

- What was concretely built or fixed
- Review questions graded Easy / Medium / Hard, based on what came up in that session
- A blank answer space (`>`) below each question for you to fill in later

Multiple sessions per day are supported (`2026-04-01`, `2026-04-01 (2)`, etc.).

### 3. Answer the review questions

Open `SESSIONS.md` and fill in your answers under each question. Be honest — wrong answers are more useful than blanks.

### 4. Review your answers — `/review-session`

Run `/review-session`. Claude reads your answers and gives targeted feedback per question:

- Correct easy answers are marked solid and skipped
- Shallow answers on harder questions get one follow-up
- Wrong answers get a precise pointer to the gap — not the answer itself

Claude then appends a `### Review feedback` section to the session in `SESSIONS.md` with a concise per-question verdict (`E1 ✅`, `M3 ⚠️`, `H2 ❌`).

### 5. Sync knowledge — `/sync-knowledge`

Run `/sync-knowledge`. Claude reads all sessions and their review feedback, then updates `KNOWLEDGE.md` at the root of the repo.

`KNOWLEDGE.md` tracks your knowledge state per concept area with a dated log:

```
## Iterators

**Status:** ⚠️ Shaky

| Date | Update |
|------|--------|
| 2026-03-31 | ⚠️ Confused about nth() advancing the iterator |
| 2026-04-02 | ✅ Collects into Vec, understands iterator consumption |
```

Statuses: `✅ Solid`, `⚠️ Shaky`, `❌ Struggling`. The log never shrinks — the history is the point.

---

## File structure

```
learning-env/
├── CLAUDE.md          # Claude's teaching rules (edit this as you learn what works)
├── KNOWLEDGE.md       # Your current knowledge state per concept, with history
├── README.md          # This file
├── project-1/
│   ├── SESSIONS.md    # All session logs with Q&A and review feedback
│   └── src/
└── .claude/
    └── skills/        # Source of truth for the three skills (also copied to ~/.claude/skills/)
```

---

## Improving the system

The setup is designed to get better over time.

### `/improve-claude`

At the end of any session where teaching felt off, run `/improve-claude`. Claude reads the current conversation, identifies friction points (stalled Socratic loops, repeated questions, moments you pushed back), and applies minimal targeted updates to `CLAUDE.md`.

Rules are sharpened or consolidated — never duplicated or bloated.

### The full feedback loop

```
session → /log-session → answer questions → /review-session → /sync-knowledge → /improve-claude
```

- `KNOWLEDGE.md` tells Claude what you already know
- `CLAUDE.md` tells Claude how to teach you
- Both get better with each cycle
