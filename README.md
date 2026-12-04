<p align="center">
  <a href="https://tovtech.org">
    <img src="assets/tov-learn-banner.png" alt="Tov-learn" width="250"/>
  </a>
</p>

# Tov-learn

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built for Claude Code](https://img.shields.io/badge/Built%20for-Claude%20Code-blueviolet)](https://claude.ai/code)
[![Spaced Repetition](https://img.shields.io/badge/Learning-Spaced%20Repetition-green)](https://en.wikipedia.org/wiki/Spaced_repetition)

**Learn AI development inside Claude Code, the tool you're learning to use — with a tutor that teaches, quizzes, and remembers what you've covered.**

Most AI courses are videos you watch once and forget. Tov-learn is an interactive tutor that runs as a Claude Code skill: it teaches each lesson as a conversation, ties every concept to your own project, and uses spaced repetition to bring lessons back right before you'd forget them.

- 🎓 **Interactive lessons** — the tutor asks what you already know, then teaches section by section and checks your understanding before moving on
- 🧩 **Uses your own code as the example** — scans your project and builds an architecture map, so concepts land on real work, not toy samples
- 🔁 **Spaced repetition** — quiz scores set your next review date (2 / 13 / 34 / 89 days)
- 🧭 **Smart resume** — type `/learn` and it tells you what's overdue, what's in progress, and what's next
- 📊 **Progress dashboard** — one command generates an HTML view of every lesson, score, and due review
- 🗣️ **Hebrew or English, with optional voice** — pick a session language and read-aloud TTS

Ships with the **AI Dev** course (Claude Code, Claude API, agents, MCP). Anyone can add lessons or whole courses — see [Contributing](#contributing).

> Built and maintained by [TovTech](https://tovtech.org)

⭐ **If this project helps you learn, please star the repo** — it helps us reach more developers and grow the community!

---

## Getting Started

### Step 1 — Prerequisites

- [Claude Code](https://claude.ai/code) installed (Pro plan or higher)
- Git

### Step 2 — Clone and open

```bash
git clone https://github.com/TovTechOrg/Tov-learn.git
```

Open the cloned folder in Claude Code.

### Step 3 — Run setup

```
/learn setup
```

This will:
- Ask for your preferred session language (Hebrew / English)
- Let you pick a course — the active course is **AI Dev** (default)
- Optionally configure a TTS voice
- Optionally install `/learn` globally so it works in other projects (off by default — most learners keep it repo-local)

That's it. Type `/learn 0.1` to start the first lesson.

> **Courses:** the active course is **AI Dev** (`courses/ai-dev/`). The older **AI Engineer** course has been archived under `courses/_archive/ai-engineer/`; to use it, choose a custom path at setup (`courses/_archive/ai-engineer/lessons`).

---

## Usage

```
/learn setup        — configure language, TTS, and course path (run once)
/learn              — smart resume: shows what to do next based on your progress
/learn 0.1          — start lesson 0.1 directly
/learn status       — generate a visual progress dashboard (HTML)
```

### Choosing a lesson

Lessons are numbered by module and index — `0.1`, `0.2`, `1.1`, etc. Browse available lessons in `courses/ai-dev/COURSE.md`, which lists all modules and their topics.

To start a lesson:
```
/learn 0.1
```

The tutor loads the script, greets you, asks what you already know, and walks through each section interactively. At any point you can type `quiz me` to test yourself, or `stop` to end the session and get a next-step recommendation.

### Analyzing your own project

If you want the tutor to help you understand how a concept applies to a project you're building, open Claude Code inside that project and run:

```
/learn
```

Choose **project analysis** from the menu. The tutor will:
1. Silently scan your codebase (package.json, folder structure, config files)
2. Ask you 5 short questions about the project's purpose, users, and pain points
3. Generate a visual architecture map saved as an HTML file you can open in a browser

This is useful before starting a lesson — the tutor uses your project as a concrete example throughout the session.

### Smart Resume — `/learn`

Typing `/learn` with no arguments doesn't just ask "what do you want to do?" — it reads your actual progress and tells you:

- Which lessons are **overdue** for review (spaced repetition)
- Which lessons are **in progress**
- What the **next new lesson** is

Example output after a few sessions:
```
Welcome back. Here's where things stand:

🔁 Due for review: Lesson 0.2 — מבוא ל-AI (3 days overdue)
📖 Continue: Lesson 1.1 — מבוא ל-Vibe Coding (in progress)
📖 Next new: Lesson 1.2 — Few-shot and Chain of Thought
🔍 Project analysis

What would you like to do?
```

### Progress Dashboard — `/learn status`

Generates an HTML file at `~/skill-tutor-tutorials/dashboard.html` showing all lessons color-coded by status (complete / in progress / not started), quiz scores, and what's due for review. Open it in a browser.

### Commands during a session

| Command | Action |
|---------|--------|
| `continue` | Move to the next slide (one slide per message) |
| `help` / `עזרה` | List every command (this table is generated from `learn.md`, which is the source of truth) |
| `quiz me` | 4 multiple-choice + 1 open question on the slides covered so far |
| `quiz me full` | 8 + 1 questions on the whole lesson. Needed to mark a lesson as Mastered |
| `explain again` | Re-explain current section from a different angle |
| `explain the code` / `הסבר את הקוד` | Explain the last code or technology line by line |
| `summary` | Bullet-point recap of what was covered |
| `summaries` / `סיכומים` | Open your running lesson-summaries file |
| `exercises` | Show this lesson's exercises (they are mandatory at the end of every lesson) |
| `detail 1` / `detail 2` / `detail 3` | Brief / standard / full-depth explanations |
| `standard` / `diagnostic` / `socratic` | Explain-then-ask / quiz-first / question-led (Hebrew: `הסבר לי` / `בחן אותי` / `הדרך אותי`) |
| `english only` / `רק אנגלית` | Teach fully in English (helps with Hebrew/English direction in the terminal) |
| `slides` | Read the lesson script slide by slide |
| `stop` | End session — shows what's covered, what's left, next recommendation |
| `read aloud` | Speak the last response (on-demand TTS, Windows only) |
| `settings` | Show current language, TTS, and course path |

Top-level commands: `/learn` (smart resume), `/learn X.Y` (a lesson), `/learn status`, `/learn project`, `/learn deploy`, `/learn security`, `/learn export`, `/learn import`, `/learn setup`, `/learn help`.

---

## What the Tutor Does

Every section is taught using the **Journey Format**:
1. **The problem** — why this matters
2. **The insight** — what experts understand that beginners don't
3. **In your project** — connects the concept to your actual work
4. **Question** — one thinking question before moving on

After quizzes, the tutor tracks your score and tells you when to review the lesson again (spaced repetition: 2 / 13 / 34 / 89 days based on score).

---

## Course Content Structure

Lessons live in `courses/[course-name]/lessons/`:

```
courses/
  ai-dev/
    COURSE.md
    lessons/
      00-ai-fundamentals/
        0.1-mental-model-llms/
          0.1_script.txt       ← lesson script (split by [מעבר שקף])
          0.1_exercises.md     ← exercises
      01-claude-code/
        ...
```

The tutor auto-detects lesson files by number — `/learn 0.1` finds `0.1_script.txt` automatically.

---

## Files Created at Runtime

All learner data is saved to `~/skill-tutor-tutorials/` (outside the repo):

```
~/skill-tutor-tutorials/
├── settings.json           — language, TTS config, course path
├── learner_profile.md      — background, current project, learning style
├── tutorials/              — per-lesson notes, key insights, Q&A
├── progress/               — quiz scores and next review dates
├── topics/knowledge_map.md — full map of mastered vs. in-progress topics
└── architectures/          — HTML architecture diagrams (from project analysis)
```

---

## Project Structure

```
.claude/commands/
  learn.md                  ← entry point + routing
  learn/
    setup.md                ← first-run configuration
    teaching.md             ← lesson loop + Journey format
    quiz.md                 ← quiz format + spaced repetition
    progress.md             ← saving tutorials and knowledge map
    project-analysis.md     ← codebase scan + architecture map
    display.md              ← visual formatting conventions
courses/
  ai-dev/                   ← active course content
  _archive/                 ← archived courses (e.g. ai-engineer)
CLAUDE.md                   ← architecture overview for contributors
```

---

## Adding a New Module

1. Create `.claude/commands/learn/[module-name].md`
2. Add a row to the modules table in `CLAUDE.md`
3. Add a routing entry in `learn.md` (Step 2 — Route table)
4. Update the global install command in `setup.md`

---

## Contributing

Contributions are welcome — new lessons, whole courses, skill-module improvements, and bug fixes. Lesson scripts are plain text files, so you don't need to write code to add content. See [CONTRIBUTING.md](CONTRIBUTING.md) for the lesson format and workflow, and open an issue before larger changes so we can align.

---

## Requirements

- Claude Code (Pro plan or higher)
- Windows, Mac or Linux for learning. Some extras are **Windows-only** because they are written in PowerShell:
  - TTS voice (`read aloud`, auto TTS)
  - The slide viewer and slide server (`slides` falls back to reading in the chat)
  - The hooks, which skip silently on Mac/Linux:
    - auto-save (Stop): progress is still saved by the tutor itself
    - lesson order (PostToolUse on Read): the tutor checks the order itself, from the progress files (`order.md`)
    - stuck detection (UserPromptSubmit): the learner can still type "נתקעתי" / "stuck"
  - On Windows, the hooks run through Git Bash (installed with [Git for Windows](https://git-scm.com/downloads/win)). Without Git Bash, Claude Code runs hooks in PowerShell, where they show an error instead of running.

## License

MIT

---

Inspired by [skill-tutor](https://github.com/Nitzan94/claude-code-skills/tree/master/skills/skill-tutor) by Nitzan94.
