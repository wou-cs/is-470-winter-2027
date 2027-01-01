# Working with the course repo

▶ Video: [screencast by Chris Brooks](https://go.screenpal.com/watch/cOlUq8nzVrd) (ScreenPal) · [Transcript](transcripts/working-with-the-course-repo.md)

### Here's what I want you to do

Set up a copy of the course repository on your own computer, get in the habit of pulling new material each week, and (if you want) connect an AI tutor to it.

### Here's why I want you to do it

Canvas is where you submit work and take quizzes. Everything you *read* in this class (assignments, readings, video transcripts, the glossary) also lives in a public Git repository: https://github.com/wou-cs/is-470-winter-2027

Having your own copy gives you three things:

- **It's yours to keep.** Plain Markdown files open in any editor and still work after the term ends.
- **It's searchable.** Looking for where we covered "definition of done"? Search the folder instead of clicking through Canvas modules.
- **It works with AI tools.** An AI tutor that can read the actual course content gives much better help than one guessing from general knowledge.

It's also practice for the capstone and for your career: almost every software team keeps its work in Git and pulls changes from its teammates every day.

### Here's how to do it

## 1. One-time setup

**Install Git.**

- **Windows:** install [Git for Windows](https://git-scm.com/downloads), keeping the default options. Use the *Git Bash* or *PowerShell* window for the commands below.
- **macOS:** open Terminal and run `git --version`. If Git isn't installed, macOS offers to install it for you.
- **Linux:** use your package manager (for example `sudo apt install git`).

Prefer not to use the command line? [GitHub Desktop](https://desktop.github.com/) does everything on this page with buttons: use *File → Clone repository → URL*, and later *Fetch origin* then *Pull origin*.

You don't need a GitHub account to read or clone the course repo. You need one only to [report a mistake](#found-a-mistake).

**Clone the repo.** Pick a place for your school work, then run:

```bash
git clone https://github.com/wou-cs/is-470-winter-2027.git is-470
cd is-470
```

You now have a folder called `is-470` with the course content in it. Start with `README.md`.

**Make a folder for your own work.** Inside `is-470`, create a folder called `my-work`:

```bash
mkdir my-work
```

Put your notes, weekly reviews, drafts and anything else *you* write in `my-work/`. The course repo is set up to ignore that folder, so your files are never touched when you pull, and you never have to deal with merge conflicts.

**Don't edit the course files themselves.** If you change a file the course also changes, your next pull will stop with an error. (If it happens anyway, see [Troubleshooting](#troubleshooting).) Want to annotate a reading? Copy it into `my-work/` first.

## 2. Every week: pull the new material

New material is released every **Friday morning** for the coming week. Make pulling part of your weekly review (you'll learn about weekly reviews in week 2):

```bash
cd is-470
git pull
```

Git lists the files that changed. To see exactly what changed, including corrections to earlier weeks:

```bash
git log --stat ORIG_HEAD..HEAD     # which files changed in this pull
git log -p ORIG_HEAD..HEAD         # the changes themselves
```

Then open the new week's `README.md` in `weeks/` for that week's task list.

A few habits that help:

- **Pull before you start anything**, especially an AI tutor session, so you're never studying an old version of an assignment.
- **If a week's folder isn't there yet,** it hasn't been released. Canvas has the same schedule.
- **Corrections show up as pulls too.** If I fix a typo or clarify an assignment mid-week, `git pull` gets it.

## 3. Studying with an AI tutor

You're welcome to use AI tools to study, within the [AI policy in the syllabus](../syllabus.md#generative-ai-usage-policy). The repo includes `AGENTS.md`, a set of instructions that asks an AI to act as a **tutor**: explain, quiz you, ask questions and give feedback on your drafts, but not write your graded work. Read it so you know what the AI has been asked to do.

**Option A: a coding agent (recommended).** Tools like Claude Code, Codex, Gemini CLI, or Copilot in VS Code can read every file in the folder. Open the agent *in the `is-470` folder* so it picks up `AGENTS.md` (Claude Code reads it through `CLAUDE.md`). It can also see your `my-work/` folder, so it can give feedback on your notes and drafts.

**Option B: a chat tool.** For ChatGPT, Claude, Gemini, NotebookLM and similar, upload `is-470-all.md` (all released content in one file) and paste the contents of `AGENTS.md` as your first message. That file grows every week, so **upload it again after each pull**.

**Things to try:**

- "Quiz me on week 3. One question at a time, and tell me which file each answer comes from."
- "What's the difference between the product backlog and the sprint backlog, as this course defines them?"
- "I just pulled. Summarize what's new and what's on this week's task list." (A coding agent can run `git log` itself.)
- "Here's my draft user story in `my-work/backlog-notes.md`. What's unclear or missing? Don't rewrite it."
- "Explain the week 7 sprint planning homework back to me, then ask me questions until you're sure I understand it."

**Keep in mind:**

- You're responsible for anything you submit, and you must be able to explain it.
- AI tools make mistakes. If an answer doesn't match the course files, trust the files (and tell me if the files are wrong).
- Don't paste other people's personal information (classmates' names, teammates' work, anything from your team's private channels) into an AI tool.

## Troubleshooting

**"Your local changes to the following files would be overwritten by merge."** You edited a course file. Move anything you want to keep into `my-work/`, then throw away your changes to the course files and pull again:

```bash
git restore .
git pull
```

**"You have divergent branches" or a merge conflict.** You committed something in the course repo. Copy anything you want to keep into `my-work/`, then reset your copy to match the course:

```bash
git fetch
git reset --hard origin/main
```

This erases changes to course files, but leaves `my-work/` alone.

**Starting over.** Copy `my-work/` somewhere safe, delete the `is-470` folder, clone again, and put `my-work/` back. Nothing in the course repo can be lost: it's all on GitHub.

**Still stuck?** Ask in the *General questions* discussion in Canvas. Paste the exact error message.

## Found a mistake?

Open an issue on the course repo on GitHub, or send a pull request with the fix. That's real-world Git practice, and I appreciate it.

## Optional: back up your own work

`my-work/` lives only on your computer. To back it up, make it a Git repository of its own and push it to a **private** GitHub repo:

```bash
cd my-work
git init
git add .
git commit -m "My IS 470 notes"
```

Then create an empty private repository on GitHub and follow its instructions to push. The course repo ignores `my-work/`, so the two never interfere.
