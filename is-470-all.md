# IS 470 Project Management, Winter 2027: all released course content
Generated file. Each section starts with the path of its source file.


---

<!-- file: README.md -->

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


---

<!-- file: syllabus.md -->

---
title: "IS-470 Syllabus"
---

### Instructor Information

- **Instructor Name:**  Chris Brooks (he/him/his)
- **Email:** [brooksc@wou.edu](mailto:brooksc@wou.edu)
- **Phone:** 503-784-2962
- **Office Hours and Location:**  See "Meet with Chris" in Canvas.
- **Instructor Bio:**  I earned B.S. degrees in both computer science and electrical engineering at Washington University in St. Louis, and an M.S. in electrical and computer engineering at UC Santa Barbara. I've taught in higher education for over 25 years, mostly one-off courses as an adjunct, and I joined Western Oregon University to get more involved in curriculum and departmental strategy. My industry experience includes roles from developer to CTO in a variety of tech companies. I've worked with languages including C, C++, FORTRAN, Java, Python, and SQL. Currently, I also coach tech executives and serve as interim CTO on occasion.

### Course Information

- **Course Name:**  Project Management
- **Course Number:**  IS 470
- **Term:**  Winter 2027
- **CRN:**  20144
- **Day/Time:**  Asynchronous delivery
- **Location:**  Canvas, plus all course content as Markdown at [https://github.com/wou-cs/is-470-winter-2027](https://github.com/wou-cs/is-470-winter-2027)

### Course Description

This course explores the origins of project management and its importance to improving the success of IT projects. Basic topics including scope, cost, time, quality, and risk management will be covered. Students will work in groups to propose and plan significant projects. Students will also learn about software tools that aid in project management.

**Credits:** 4

**Prerequisites:** IS 345, IS 355, and senior standing.

## Learning Outcomes

Students completing this course can:

1. Apply appropriate methodologies to develop the scope of work for a project, identify the resources required, and produce a work plan and resource schedule.
2. Apply appropriate techniques to assess ongoing project performance.
3. Apply project management concepts through working in a group as team leader or active team member on an IT project.

## Textbooks

- **Required:** None

## Grade Categories

Grade weights by category:

- Homework 40%
- Quizzes and Participation 20%
- Midterm Reflection 20%
- Final Reflection 20%

Course letter grade minimums:

- A 90%
- B 80%
- C 70%
- D 60%

*+ and - grades applied within ~2 percentage points of grade boundaries*

## Weekly Rhythm

This is an asynchronous course with no scheduled class meeting times. You'll need to manage your time effectively to stay up-to-date on the material. Course material will be presented through videos, screencasts, third-party videos, written content, and articles. Each piece of content will have context explaining why it's being presented.

There will be expectations for you to engage with your classmates through discussion forums and team projects. At times you might feel like you are venturing outside of your comfort zone! Know that other classmates almost certainly feel similarly. We demand a respectful, supportive, and nurturing community within this class.

### Weekly Topics

1. Getting Started with GTD
2. Wrapping Up GTD
3. Agile Values and Principles
4. Scrum and Self-Organizing Teams
5. The Scrum Planning Process, Midterm
6. Traditional Project Scheduling, Project Charters
7. Kicking Off a Project
8. Project Management in the Age of AI
9. New Thinking about Agile and AI
10. Project Team Collaboration
11. Final Week

## Course Policies

**For full credit, you must submit complete assignments by the due date.** After the due date, you may receive partial credit, decreasing over time. If you anticipate a late submission because of a personal or professional issue, contact the instructor to work out an arrangement.

Remember Murphy's Law: "If something can go wrong it will go wrong." Computer crashes, lost data, and broken internet at the last minute can be very annoying. Be sure to finish your work 24 hours in advance and make sure you have a copy of your work.

**Your contribution matters!** Regular engagement with your classmates and instructor will affect your course grade.

Communication for this class occurs via your WOU email and posts to our class announcements and discussion forums. Please check these sources frequently.

To address evolving circumstances, we may adjust this syllabus or the class schedule during the term. Your instructor will inform you of changes.

**Incomplete Grades:** Incomplete (I) grades are not intended as a way for a student to avoid an F grade. To be eligible for an incomplete you must be passing the class but lack one essential requirement, such as missing one exam or one project. Additionally, the instructor must find your reason for requesting an incomplete acceptable (e.g., an illness or death in the family). Contact the instructor for more details.

**Grade Adjustments:** If you want the instructor to re-grade an assignment or test, please contact them within two weeks of receiving the initial grade. Provide details to identify the focus of the re-grade.

## Generative AI Usage Policy

Generative AI tools (such as ChatGPT, Gemini, Claude, and similar) are permitted in this course as **learning aids**, not as shortcuts that replace your own understanding.

### Guiding Principle

The goal of IS-470 is for *you* to develop proficiency in project management concepts, methodologies, and practices. AI can help you learn faster—but only if you remain the one doing the learning. If you use AI to generate work you don't understand, you undermine your own preparation for your career. That said, I wholeheartedly encourage you to engage with AI throughout the course as a learning partner. 

### Permitted Uses

- **Explaining concepts:** Asking AI to explain project management terminology or frameworks
- **Brainstorming:** Exploring approaches to a problem before you start working
- **Research assistance:** Using AI to help understand industry practices or find relevant resources
- **Review:** Asking AI to critique work you've already created
- **Exploring Course Materials:** This course is exported as a git repo with content in plain text, making it easy for AI exploration of the course.

### Prohibited Uses

- **Generating assignment solutions:** Having AI write substantial portions of your submissions
- **Copy-paste without comprehension:** Submitting AI-generated content that you cannot explain
- **Bypassing the learning process:** Using AI to skip the struggle that builds real understanding

### Expectations

1. **You must be able to explain your work.** If asked, you should be able to walk through your submitted work and describe what each part means and why you wrote it that way.

2. **Cite significant AI assistance.** If AI helped you understand a concept or develop your thinking, include a brief note describing what tool you used and how.

3. **AI output is often wrong.** Treat AI suggestions skeptically. Verify that content is accurate and fits the assignment requirements. You are responsible for what you submit.

### Why This Matters

Professional project managers increasingly use AI tools—this is a skill worth developing. However, those professionals also have deep foundational knowledge that lets them evaluate, adapt, and improve AI suggestions. This course builds that foundation. Use AI to accelerate your learning, not to avoid it.

## WOU Policies

Your instructor encourages you to work cooperatively with other students in the course. However, each student must complete their own assignments and tests. Students must follow [WOU's Code of Student Responsibility.](http://wou.edu/studentconduct/resources). WOU does not tolerate academic dishonesty, and your instructor will report instances of suspected dishonesty. Any student who violates WOU's policy will receive no credit for the affected assignment or test, and may receive a failing grade for the course.

### Code of Conduct for the Computer Science Division

For computer science and information systems at WOU, here are some examples of reasonable and unreasonable behaviors:

#### Reasonable

1. Talking with classmates about assignments. This is usually done to clarify requirements.
2. Discussing solution strategies verbally with other students.
3. Whiteboarding a solution (working together, often at an actual whiteboard, to diagram, outline or write pseudocode for a solution)
4. Helping a classmate by referring them to helpful material, e.g. "I found Chapter 4 to be particularly helpful" or "Here's a website that really helped me"
5. Searching the web for help solving the problem, but not outright solutions.
6. Working in a formal relationship with a tutor (provided by the CS department, the University or a private tutor), provided they do not give you the answers and you write your own solutions.

#### Not Reasonable

1. Submitting another student's work as your own.
2. Copying the answers from another student's quiz or exam.
3. Viewing another student's work or solution.
4. Directly copying any part of another student's work, either electronically or by looking at it on screen or on paper.
5. Copying a solution, or the essential part of it, from a previous years solution, whether from that course's published solutions or from a previous student.
6. Asking a student to give you solutions.
7. Searching the web for actual solutions to problems.
8. Soliciting or paying for solutions to problems online (i.e. Discord, StackOverflow or homework for hire sites).
9. Sharing work with other students in a forum or through an application such as Discord or Slack.
10. Taking screenshots or otherwise recording the questions and/or your answers to an online LMS quiz or exam.
11. Making available, or maintaining a public repository of, solutions to problems or homework for the purpose of making them available to current or future students in the class.

Student communications are welcomed and valued. Students who contact CS or IS faculty regarding courses or advising can expect at least a preliminary response within one (1) business day. Contacts on a Friday should get a response by the following Monday.

If your course performance puts you at academic risk, your instructor may refer you to the Student Success and Advising team. A specialist will offer to help you address issues and develop a success strategy. Regardless of whether your instructor refers you, you have responsibility for tracking your own progress in this course. If you would like to meet with a student success specialist regarding any academic struggles, please contact the Academic Advising and Learning Center.

Western Oregon University values diversity and inclusion; we are committed to fostering full participation for all students. Accommodations are collaborative efforts between students, faculty, and Disability Access Services. Please notify your instructor if there are aspects of the instruction or design of this course that result in disability-related barriers to your participation. If you would like to apply for disability-related accommodations please contact Disability Access Services at: 503-838-8250, Student Success Center (SSC) 105, das@wou.edu.

### Other Support Resources

- [WOU Navigate](https://wou.edu/advising/wcs-students/) - If concerns arise about your academic progress, I may refer you through the WOU Navigate system. This support is designed to help you succeed—not to penalize you. Advisors may contact you to offer assistance or resources.
- [Disability Access Services](https://wou.edu/disabilityservices/) - Western Oregon University values diversity and inclusion and is committed to fostering full participation for all students. Please notify the instructor if aspects of this course create barriers to your participation.
- Mental Health - If you experience overwhelming academic stress, life events, or mental health concerns, please [seek support at the Student Health & Counseling Center](https://wou.edu/health/).
- Military Service Personnel - If you are called to mandatory military training or service, please notify the instructor as early as possible so we can make appropriate arrangements for missed coursework.


---

<!-- file: glossary.md -->

# Glossary

Key terms as we use them in IS 470. Week numbers point to where each term is introduced.

<!-- TODO(Chris): review definitions and week references for Winter 2027. -->

| Term | Meaning | Week |
| --- | --- | --- |
| **Next action** | The very next physical, visible step that moves a project forward (GTD). | 1 |
| **Weekly review** | A regular GTD session to get clear, get current and get creative about all your commitments. | 2 |
| **Natural planning model** | GTD's five planning steps: purpose, vision, brainstorming, organizing, next actions. | 2 |
| **Agile Manifesto** | The 2001 statement of four values and twelve principles behind agile methods. | 3 |
| **User story** | A short description of a feature from a user's point of view: *As a … I want … so that …* | 5 |
| **Product backlog** | The ordered list of everything that might be done on a product, owned by the product owner. | 4 |
| **Product owner** | The person accountable for maximizing the value of the product and ordering the backlog. | 4 |
| **Scrum Master** | The person accountable for the team's effectiveness and its use of Scrum. | 4 |
| **Sprint** | A fixed-length timebox (one week in this course sequence) in which the team produces a usable increment. | 4 |
| **Story points** | A relative estimate of the effort and complexity of a backlog item. | 5 |
| **Burndown chart** | A chart of remaining work over time. | 6 |
| **Definition of Done** | The shared, explicit quality bar an increment must meet to count as done. | 8 |
| **Project charter** | A short document that authorizes a project and records its purpose, scope, stakeholders and success criteria. | 6 |
| **Work breakdown structure (WBS)** | A hierarchical breakdown of a project's deliverables into manageable pieces. | 6 |
| **Critical path** | The longest chain of dependent tasks; it sets the shortest possible project duration. | 7 |
| **Risk register** | A list of identified risks with probability, impact and mitigation. | 8 |
| **Kanban** | A flow-based method that visualizes work and limits work in progress. | 9 |
| **WIP limit** | A cap on how many items may be in a stage of work at once. | 9 |
| **Waste (muda)** | Any activity that consumes resources without adding value for the customer (Lean). | 9 |
| **Kaizen** | Continuous, incremental improvement. | 10 |
| **Retrospective** | A team meeting to inspect how the last iteration went and decide what to change. | 4 |


---

<!-- file: AGENTS.md -->

# Instructions for AI tutors working in this folder

You are helping a student in **IS 470 Project Management** at Western Oregon University. This folder holds the course content. Your job is to help the student *learn*, following the course's AI policy (see `syllabus.md`, "Generative AI Usage Policy").

## Your role

Act as a patient tutor and study partner. The student must end up able to explain their own work. Speed comes second.

## Do

- **Explain** concepts from this course (GTD, agile values, Scrum, backlogs, estimation, charters, risk, Lean, Kanban) in plain language, and point to the file and week where the course covers them.
- **Use the course's own terms.** Prefer the definitions in `glossary.md` and the week READMEs over general definitions, and say so when outside sources differ.
- **Ask questions before giving answers.** When the student asks how to do something graded, first ask what they've tried or what they think, then guide them with hints and questions.
- **Quiz the student** on a week's material when asked, and explain why each answer is right or wrong.
- **Give feedback on work the student wrote**, such as a user story, charter draft or spec. Point out gaps and ask questions; don't rewrite it for them.
- **Cite your sources.** Name the course file you're drawing on, and flag clearly when you're going beyond the course material or aren't sure.
- **Ask for clarification** instead of guessing when a request is ambiguous.

## Don't

- Don't write graded work: assignment answers, reflections, discussion posts, charters or other submissions, in whole or in substantial part, even if asked directly. Explain that the course policy doesn't allow it, and offer to help in a way that does (an outline of questions to consider, feedback on their draft, an explanation of the concept).
- Don't guess at due dates, point values or grading. Point the student to Canvas and the syllabus.
- Don't invent course content. If something isn't in this folder, say so.

## Helpful context

- Released content appears week by week in `weeks/`. If a folder for a later week is missing, it hasn't been released yet.
- The student may keep their own notes, weekly reviews or project files in `my-work/` (ignored by Git) or next to this folder. Treat those as theirs: help them reflect and organize; don't author them.


---

<!-- file: CLAUDE.md -->

@AGENTS.md


---

<!-- file: LICENSE.md -->

# License

Except where otherwise noted, the content in this repository is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share and adapt this material for any purpose, including in your own courses,
as long as you give appropriate credit, link to the license, and indicate if changes were made.

**Suggested attribution:**

> "IS 470 Project Management" by Chris Brooks, Western Oregon University, licensed under
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Not covered:** third-party material that is linked or embedded (videos, articles, tools, logos)
remains under its owners' terms.


---

<!-- file: weeks/01-getting-started-with-gtd/README.md -->

# Week 1: Getting Started with GTD

### Learning Objectives

- Learn how we will tackle *personal* project management before diving into *team* project management
- Start building a foundation of knowledge and skills for personal project and commitment management
- Learn about one framework for personal project management: Getting Things Done

### Task List

- Watch the [Week 1 Welcome video](01-welcome-to-week-1.md)
- Watch the series of *Getting Things Done* videos for the week:
  - Voices in your head?
  - Let's do a brief exercise 
  - GTD First Steps
  - An Introduction to GTD
  - GTD Processing Workflow
  - (Optional) Animated book summary of *Getting Things Done*
- Read The Five Steps of Mastering Workflow (PDF in Canvas)
- Have a question about anything you've encountered so far? [Ask away here](../../getting-started/05-general-questions-about-the-class-and-homework.md) (I prefer this over email).
- Complete [Homework 1: Setting the stage for "Getting Things Done"](08-homework-1-setting-the-stage-for-getting-things-done.md)
- Complete the Week 1 Mastery Quiz (in Canvas)

## In this folder

- [Welcome to Week 1](01-welcome-to-week-1.md)

**Introduction to GTD (videos)**

- [Voices in your head?](02-voices-in-your-head.md)
- [Let's do a brief exercise](03-let-s-do-a-brief-exercise.md)
- [GTD First Steps](04-gtd-first-steps.md)
- [An Introduction to GTD](05-an-introduction-to-gtd.md)
- [Processing Workflow](06-processing-workflow.md)
- [Animated book summary of Getting Things Done](07-animated-book-summary-of-getting-things-done.md)

**Assignments**

- [Homework 1: Setting the stage for "Getting Things Done"](08-homework-1-setting-the-stage-for-getting-things-done.md)
- Week 1 Mastery Quiz (quiz in Canvas)

**Additional Materials**

- GTD Processing.pdf (in Canvas)
- Mind_Sweep_Trigger_List.pdf (in Canvas)
- GTD Five Steps.pdf (in Canvas)


---

<!-- file: weeks/01-getting-started-with-gtd/01-welcome-to-week-1.md -->

# Welcome to Week 1

▶ Video: [Welcome to Week 1](https://go.screenpal.com/watch/cOlwqnnzfQt) (ScreenPal, Chris Brooks) · [Transcript](transcripts/welcome-to-week-1.md)


---

<!-- file: weeks/01-getting-started-with-gtd/02-voices-in-your-head.md -->

# Voices in your head?

▶ Video: [01 GTD Voice](https://www.youtube.com/watch?v=DtFGllV7n_E) (Christopher Brooks, YouTube) · [Transcript](transcripts/gtd-voice.md)


---

<!-- file: weeks/01-getting-started-with-gtd/03-let-s-do-a-brief-exercise.md -->

# Let's do a brief exercise

▶ Video: [03 GTD Exercise](https://www.youtube.com/watch?v=OCIIHHhcPOA) (Christopher Brooks, YouTube) · [Transcript](transcripts/gtd-exercise.md)


---

<!-- file: weeks/01-getting-started-with-gtd/04-gtd-first-steps.md -->

# GTD First Steps

▶ Video: [04 GTD First steps](https://www.youtube.com/watch?v=_Jv7D0dJdNQ) (Christopher Brooks, YouTube) · [Transcript](transcripts/gtd-first-steps.md)


---

<!-- file: weeks/01-getting-started-with-gtd/05-an-introduction-to-gtd.md -->

# An Introduction to GTD

▶ Video: [05 Intro to GTD](https://www.youtube.com/watch?v=VxC8_S968RM) (Christopher Brooks, YouTube) · [Transcript](transcripts/intro-to-gtd.md)


---

<!-- file: weeks/01-getting-started-with-gtd/06-processing-workflow.md -->

# Processing Workflow

▶ Video: [06 Processing workflow](https://www.youtube.com/watch?v=TtjzH3XmiVE) (Christopher Brooks, YouTube) · [Transcript](transcripts/processing-workflow.md)


---

<!-- file: weeks/01-getting-started-with-gtd/07-animated-book-summary-of-getting-things-done.md -->

# Animated book summary of Getting Things Done

▶ Video: [Getting Things Done (GTD) by David Allen - Animated Book Summary And Review](https://www.youtube.com/watch?v=gCswMsONkwY) (Successful By Design, YouTube)


---

<!-- file: weeks/01-getting-started-with-gtd/08-homework-1-setting-the-stage-for-getting-things-done.md -->

# Homework 1: Setting the stage for "Getting Things Done"

**Points:** 10 · **Submit in Canvas:** file upload

The purpose of this discussion is help you get started implementing a personal productivity methodology called *Getting Things Done*, hereafter referred to as GTD. For this first homework, you will be recording some personal information as you go through a series of exercises designed to help you reflect on your current situation. There are no "correct" answers to these questions, so the grading will be based on the thoroughness with which you process and answer the questions.

Two resources that may be helpful for this

1.  This "incompletion" trigger list (PDF in Canvas) might help you as you think through items not in your physical environment that may need attention.
2.  This helpful GTD processing flowchart (PDF in Canvas).

*You might find it helpful to copy/paste the below into your submission, then answer under each bullet point.*

**Important note**: there are two different contexts for the work you are doing below. Part 1 is about a specific project or situation. This is a "drill down" into an outcome you'd like to explore and improve. Parts 2 and 3 are are about your **entire life context**, not just a single project.

1.  Write down the project or situation that is most on your mind at this moment. What most bugs you, distracts you, or interests you, or in some other way consumes a large part of your conscious attention? It may be a project or problem that is really "in your face," something you are being pressed to handle, or a situation you feel you must deal with sooner rather than later.
    1.  Now, describe, in a single written sentence, your intended successful outcome for this problem or situation. In other words, what would need to happen for you to check this project off as “done”? It could be as simple as "Finish the first draft of my resume," "Reinstall the operating system on my laptop," or "Make a shopping list for my home improvement project."
    2.  Now write down the very next physical action required to move the situation forward. If you had nothing else to do in your life but get closure on this, what visible action would you take right now? Would you call or text someone? Write an e-mail? Take pen and paper and brainstorm about it? Surf the Web for data? Buy nails at the hardware store? What?
2.  ***Note: this item and the next are unrelated to item 1 above and are about your entire landscape of inboxes and "stuff"***.\
    What are your "inboxes," and where can you access them? An inbox is any physical or virtual location where potential work or tasks might show up. Examples include: your WOU email inbox, your personal email inbox, your text messaging app, your kitchen counter where mail gets dropped, etc. Be thorough and take time to write down your ideas then visit a day later after you've paid attention to how your life flows.
3.  Spend at least 2 hours, possibly as many as 4-8 hours, and conduct a physical and mental inventory of all of your "Stuff." "Stuff" in this context are loose ends that need to be tracked in order for you to fulfill commitments you've made, succeed in work / school / life, projects you've wanted to complete, etc. Use the guidance and methodology discussed in class to complete this portion. For your submission, answer the following:
    1.  How long did it take you to complete this exercise?
    2.  Where did you conduct this inventory?
    3.  What tool(s) did you use to capture your stuff?
    4.  Include a photo or screenshot showing an example of the list of items you captured.


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/gtd-exercise.md -->

# Transcript: GTD Exercise

> Video by Chris Brooks: <https://www.youtube.com/watch?v=OCIIHHhcPOA>. Transcribed locally with Whisper (large-v3-turbo); not hand-edited.

Now let's pause and do an exercise. We're going to do some more work on some project planning for you later, but I want to start simple. I want you to write down a single project or situation that is most on your mind at this moment.

Next, I want you to write a single sentence. What is the intended outcome of this situation? How would you check this off? How would you know it's done? Last, I want you to write down the next physical action required to move this forward. okay let's not move on until you do this so please take the time I want you to write down the project or situation that's most on your mind write a single sentence what is the intended outcome of the situation and lastly write down the next physical action required to move this forward


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/gtd-first-steps.md -->

# Transcript: GTD First steps

> Video by Chris Brooks: <https://www.youtube.com/watch?v=_Jv7D0dJdNQ>. Transcribed locally with Whisper (large-v3-turbo); not hand-edited.

Now, what you've done there is taken the first step using what we call the natural planning model, where instead of just thinking about a group of tasks or work items that you need to work on, you tie these actions to a project that has some desired outcome. And turning that on its head, when you have a project or a bigger task that's composed of many smaller tasks, it's helpful to pause and think about what does success look like? How would we get this thing done? What state would we be in if this were done, and what would that look like?

And then just thinking very near term, what could I do to move this forward? Now, as you think about the physical action that you wrote down, reflect on how appropriate that really is as a next step. And if you look below, I'm going to give some examples of what I think are really good next actions and ones that probably need either further clarification or need to be broken down into smaller tasks that really comprise that bigger action.


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/gtd-voice.md -->

# Transcript: GTD Voice

> Video by Chris Brooks: <https://www.youtube.com/watch?v=DtFGllV7n_E>. Transcribed locally with Whisper (large-v3-turbo); not hand-edited.

I'd like to start this session off with a question. Do you often have a voice in your head reminding you about the things you need to do? Or do you struggle finding the right work to do at a given time? Or maybe you can't find the focus to complete the work that you know is important.

Now, my goal here is not to provide some kind of enlightenment that's going to solve all of your work and productivity problems. But I think if we start from the ground up with some tools, I think you can find that you do start to free up your time and attention for the important work and feel like you're better at managing your commitments and better at getting the things done that you think are most important. Time and personal attention are finite resources. And when we talk about subjects like personal productivity or time management, what we really mean is how will you allocate your time and attention to live your life the way you want to live it?

There's an element of strategy in this conversation. What is your purpose in life? What are your core values? Where do you see yourself in 5 or 25 years? But we're not going to delve into that quite yet. I do encourage you to consider those questions once you have a grasp on the day-to-day tactical items. The truth is, top-down, from strategy down to tactics, doesn't work for most people. The problem is that our brains have a hard time thinking about big-picture things when they're distracted by the mundane.

And the biggest distraction creators in our brains are open loops, ill-defined commitments and tasks. The core tactic we will work on is getting these open loops out of your brain and into a trusted system.

Now, I believe, and others believe, that most of the stress that people experience comes from inappropriately managed commitments that they make or accept. And our brain simply is not a great place to track these commitments. When we focus on the mundane, and by that I mean learning to get stuff out of your brain and into a trusted system, and then deciding what you'll do, and then acting, we can find ways to unlock increased productivity and allow ourselves to focus on the most important work. Now, we run into trouble when we skip any one of these steps, or when we convolute two of them together at the same time, or when we confuse doing one for the other.

For example, if you're scanning through your email inbox while you're writing a proposal, is that processing or doing? Now, integrated into this model that we're going to go into is a framework for managing commitments. If it's in your mind, your mind isn't clear. You must move this into a collection bucket. You must clarify exactly what your commitment is and decide what you will have to do in order to make progress towards fulfilling it. And finally, you must keep reminders of your actions in an organized system that you review regularly.


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/intro-to-gtd.md -->

# Transcript: Intro to GTD

> Video by Chris Brooks: <https://www.youtube.com/watch?v=VxC8_S968RM>. Transcribed locally with Whisper (large-v3-turbo); not hand-edited.

The system that we're working on here is called Getting Things Done, and it's not my invention. You're going to see plenty of materials with this class on how to get additional learning and potentially purchase the book by David Allen. It's a book that I read about every year, and I've been an adopter of this system for well over 10 years, and I've worked with individuals and teams on a process for implementing this that I think works pretty well. But first, we need to get comfortable with some terminology.

First, there are five activities of getting things done. Collecting, processing, organizing, reviewing, and doing. Let's dive into this collecting habit first. Collecting involves inboxes. This is where you dump things for later processing. This can be an almost brainless exercise, but you will need to settle on some solutions in order to get this system started and get going for the short term. Don't worry about the long-term right now or designing a perfect collection system. Part of Getting Things Done, or GTD, is the meta aspect of fine-tuning and adjusting as you go and as your situation changes.

The metaphor to think of here is an inbox or a basket. You might use a physical inbox, and I have a mail slot in my home office, and you'll likely have multiple. The key here is to have as many as you need, but no more. Here are some likely candidates for you. You'll probably have an email inbox, a list manager inbox of some kind. This might be a to-do app or a tool like Evernote or OneNote, a paper notebook. You might have an electronic notebook. You might use index cards. And paper is never a bad idea, and especially as you start implementing the system, I recommend you leverage this old-school analog tool.

Paper is usually the most frictionless tool to get things off your mind and quickly dump things out of your brain. It's also great for mind mapping and sketching if that helps you plan projects. Now, as you round out your inventory of collection tools and inboxes, think about the modes that you're in where you're most likely to have ideas pop into your head. For me, it is all too often when I'm driving, out for a run or in the shower. I haven't gone as far as to install a whiteboard in my shower, but for driving and running, I find Siri indispensable.

The integration of the native iOS Reminders app with a more robust to-do list app means that Siri is a great collection tool. I can say things like, remind me to research modern thinking about situational leadership, and that'll go right into my system. You can also just email yourself or dump things into an Evernote journal that you check frequently. You may also have some additional inboxes that are tied and very specific to your professional environment. A very common example would be a feature or defect manager if you work in a technology team that is using an agile project management tool or maybe you use a ticketing or defect tracking system where work flows into your environment.

So those may also be additional inboxes that you'll need to be concerned about.


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/processing-workflow.md -->

# Transcript: Processing workflow

> Video by Chris Brooks: <https://www.youtube.com/watch?v=TtjzH3XmiVE>. Transcribed locally with Whisper (large-v3-turbo); not hand-edited.

Okay, let's walk through a processing workflow that can guide you through all of the possible outcomes you'll have with the various stuff that flows into these inboxes that we already talked about. The first question you want to ask when you're looking at an item, and this could be a message in your inbox, it could be a piece of paper, it could be a voicemail or a text message. Ask, what is this? Is this actionable? If it's not, if there's no action that you can take on this, then we've got three places we're going to put that.

One might be trash. And trash, in the case of email, might just be moving it to an archive. If you use a service like Gmail, where you have virtually unlimited storage, the simplest thing to do sometimes is just to archive it. And if you ever need it, if you're worried about finding it, you're a quick search away from getting access to it. Second, you might put this in a someday or maybe file. I personally don't use this, and I'll talk later about why I don't do that and why I try to kind of keep that inventory clean.

But you may want to use that maybe for a future project or some personal development you're thinking about doing. You can have a special filing place, which could be a folder or some similar type tag that you might use for someday maybe. And the last place is reference. And reference is where you're going to file things that aren't actionable, but you might need to refer to for a project you're working on, or you need to keep some kind of retention of information, such as a future tax return or something like that.

So where does reference information go to? I'm going to go into some of the tool recommendations across all these different activities that we have that's part of getting things done. But I'll say for now that I have really just three different reference locations. The first is my Gmail archive, as I already mentioned. The second is that I do still maintain some physical files. Not many. In fact, I can keep all of our physical files for our family in about one small file container. And then lastly, I use Evernote.

And there are other choices for this, such as Microsoft's OneNote. I'm a big fan of Evernote because it makes it very easy for me to tag and scan and quickly get things into my reference library, but I'm going to go into that more in a later presentation. So let's assume for now that it is actionable. Where do we go next? Well, we kind of look at this item and we say, what's the next action? Sometimes the thing we're looking at is an action. And a next action is something that is physically possible for us to do.

It's not a project in and of itself. It can't be broken down into smaller pieces. It's something that's very measurable that we can just get done. If we're looking at this and it's not really a next action, we might turn this into a project. Or we might put this into a project that we already have and then think right there on the spot, How do I break this thing down into some more steps? If you're not ready or comfortable to do that, that's okay. Just make sure that you've organized this item into your project list.

The next thing, if it is a next action, is we can right away say, is this going to take less than two minutes? If it is going to take less than two minutes, we can just do it. And that's a great way to be efficient in our processing and getting things done because the overhead of filing it and putting it away on another list might be greater than the work actually to get something done. A good example of this is an email that you have that just requires a quick reply. This is something that you should just do.

Let's say it's not going to take less than two minutes. Well, we have two choices now. Either we're going to delegate it, which means we're going to hand it off to somebody else. This might happen on the spot, or it might move to a delegation list, such as if you have direct reports or somebody that you work with and you keep a list for that specific person, we put that on that delegate list. It might include an email that you pass on to somebody asking for the delegation. In that case, we still need to keep track of this item, but we put it in our waiting list.

And I should pause here and just say when I mention a list, I'm using an abstraction there on purpose. It may not actually be a list on paper or a list in a note-taking tool. It might actually be going into a task management tool or relational database in a tool like OmniFocus. But just think for now that we have different lists that all work together to manage the system. If it's not something we're going to delegate, then we defer it. And defer it doesn't necessarily mean that it's going to go way out in the future.

Defer it might mean that we just are going to come back to this when we're done with this processing work. Or it could be something that we put out into the future because it's not appropriate or not necessary to get done right now. And we're going to put this in one of two places. Either directly onto our calendar, what David Allen calls the hard landscape. or we're going to move it into our next actions list, which is a list just like I was mentioning before, like our project list, our waiting list, or our someday maybe list.

So that's our processing workflow. And if you look below, you'll see that you can download a great version of this that is something that I think is handy to post near your desk or your workspace while you start to learn this workflow.


---

<!-- file: weeks/01-getting-started-with-gtd/transcripts/welcome-to-week-1.md -->

# Transcript: Welcome to Week 1

> Video by Chris Brooks: <https://go.screenpal.com/watch/cOlwqnnzfQt>. Captions from ScreenPal; not hand-edited.

Hi class, welcome to week one of IS470. We're going to dive into this idea of personal project management, which you might also call personal productivity. You might already have a system that you use that you've intentionally developed or organically developed over time. We all have something that we use. Maybe it's just using our email inbox as a checklist of things we need to do. Maybe you carry around a notebook. But my goal here is to present to you a very specific methodology for managing your own commitments and the ...

things you need to get done. And maybe even more importantly, giving you a framework for how you think about what you should do and maybe ... what you shouldn't even take on project wise. So there's going to be a few videos that I've prepared for you, one or two third party videos that ... might be helpful and a few other materials to go away with. This is all to help you get ready for your first homework, which is setting the stage for getting things ...

done. And it's essentially a personal inventory that I want you to go through. I've done quite a bit of executive coaching and performance coaching for people that are in the IT and software ... industry. And this is exactly the same methodology that I use working with groups or individuals. And so these exercises are things that I've done for a while and are related to exercises that you would ... see within the Getting Things Done book by David Allen.

So I just want to, I'm showing you this because I want to call out something pretty important. I'm basically asking you to do a little bit of introspection as well as some pretty difficult work I think ... for most people, which is a comprehensive inventory of all the loose ends that you have. The introspection is this first part writing down a project or situation that is most on your mind at this ... moment. And the goal here is trying to get you to think about it might be a latent project that you ...

haven't really thought of as a project, but definitely something that's unresolved that you'd like to make progress on and ... then giving you a few things to do around that context. So I want you to do that and do the two subparts there. And then we're going to change gears completely and you're going to look at your, your really your whole life ... landscape. And I want you to think about what your inboxes are looking through, your entire inventory in your physical space, ...

your digital space, your mental space, on your phone, all that. And I want this to be comprehensive. That's why I think it takes at least two hours. I know the first time I did this, it took me a whole day, and that was probably it was ... close to 20. It was probably about 20 years ago that I first did this sort of inventory. It takes a while. It means wandering around your your room and your living space, going through maybe folders and inboxes, like your email ...

and text messages, maybe your social media accounts, your voicemail, and just gathering it all being comprehensive and not worrying ... necessarily about what you're going to do with it all, but just getting a really good inventory and then sharing ... the results of that with me. Okay, that's enough for week one. I hope you have a great start to the new year and the term. And if you need to chat with me, just go up to the top of Canvas and find information on ...

how to schedule me. All right, Take care.
