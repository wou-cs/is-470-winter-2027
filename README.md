# IS 470 Project Management (Winter 2027)

Welcome! This repository holds the readings, slides, assignments and video transcripts for IS 470 at Western Oregon University, all as plain Markdown. Canvas is still home base for quizzes, submissions, grades and discussions. This repo gives you the same content in a form you can keep, search, and use with your own tools.

## Getting started

```bash
git clone https://github.com/wou-cs/is-470-winter-2027.git is-470
cd is-470
```

New material is released every **Friday morning** for the coming week. Get it with:

```bash
git pull
```

To see what changed since your last pull, including corrections to earlier weeks, run `git log -p ORIG_HEAD..HEAD` or look at the commit history on GitHub.

Keep your own notes and drafts in a `my-work/` folder inside your copy: Git ignores it, so pulls never touch it. The full walkthrough, including setting up an AI tutor and fixing common Git errors, is in [Working with the course repo](getting-started/06-working-with-the-course-repo.md).

## What's here

| Path | What it is |
| --- | --- |
| [syllabus.md](syllabus.md) | Course policies, grading and the AI policy |
| [getting-started/](getting-started/) | Welcome video, class resources, how to reach Chris |
| [glossary.md](glossary.md) | Key terms as we use them in this class |
| `weeks/` | One folder per week. Start with its README (the week's task list), then the numbered pages in order |
| [AGENTS.md](AGENTS.md) | Instructions for AI tutors (see below) |
| `is-470-all.md` | All released content in one file, for chat-based AI tools |

## Schedule

<!-- BEGIN WEEKS -->
| Week | Topic | Available |
| --- | --- | --- |
| 1 | [Getting Started with GTD](weeks/01-getting-started-with-gtd/) | Fri Jan 1 |
| 2 | Wrapping Up GTD | Fri Jan 8 |
| 3 | Agile Values and Principles | Fri Jan 15 |
| 4 | Scrum and Self-Organizing Teams | Fri Jan 22 |
| 5 | The Scrum Planning Process and Midterm | Fri Jan 29 |
| 6 | Traditional Project Scheduling and Project Charters | Fri Feb 5 |
| 7 | Kicking Off a Project | Fri Feb 12 |
| 8 | Project Management in the Age of AI | Fri Feb 19 |
| 9 | New Thinking about Agile and AI | Fri Feb 26 |
| 10 | Project Team Collaboration | Fri Mar 5 |
| 11 | Final Week | Fri Mar 5 |
<!-- END WEEKS -->

## Studying with an AI tutor

You're welcome to study with AI tools, within the [AI policy in the syllabus](syllabus.md#generative-ai-usage-policy). Two ways to work:

- **Coding agents** (Claude Code, Codex, Copilot and similar): open the agent in this folder. It reads [AGENTS.md](AGENTS.md), which asks it to act as a tutor that explains, questions and gives feedback, not one that writes your graded work.
- **Chat tools** (ChatGPT, Claude, Gemini, NotebookLM): upload `is-470-all.md` and paste in the contents of `AGENTS.md` as your first message.

Either way, you are responsible for what you submit, and you must be able to explain it.

## Found a mistake?

Open an issue on GitHub, or send a pull request with the fix.

## License

Course content by Chris Brooks, Western Oregon University, is licensed under [CC BY 4.0](LICENSE.md). You're welcome to reuse and adapt it with attribution.
