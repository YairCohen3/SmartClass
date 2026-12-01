# SmartClass 2.0: From Class Management to Learning Understanding

**Final Project Proposal**
Yair Cohen, Yaari Meirovich
Extends our Ex2 project: [SmartClass](https://github.com/YairCohen3/OOP-Ex2)

---

## 1. Summary

In Ex2 we built SmartClass, a web app that helps run a class: attendance, Q&A, polls, lecture summaries and homework review. Lecturers can already run several separate courses in it.

For the final project we want to move from **managing** a class to **understanding how well students are learning**. The system will build a **knowledge base for each course** from the course materials: syllabus, slides, lecture recordings, summaries and assignments. That knowledge base powers tools for both sides of the classroom:

1. **For students:** an automatic practice area, a course assistant that answers from the course material, and an optional AI oral exam on their submissions.
2. **For the lecturer:** alerts about topics the class does not understand, suggested polls, and help building and improving presentations.
3. **Presentations** that are built and delivered through the site.

The system is not limited to programming courses. The course material can be anything the lecturer teaches, and the AI works from whatever the course contains.

```
Course materials ──► Course knowledge base ──► Student tools ──► Learning signals ──► Lecturer insights
(syllabus, slides,                            (practice,         (answers, forum      (alerts, suggested
 recordings, summaries,                        assistant,         questions, poll      polls, presentation
 assignments)                                  oral exam)         results)             suggestions)
                        ▲                                                                   │
                        └──────────── lecturer improves the next lesson ◄───────────────────┘
```

---

## 2. The Problem

- **Submitted work does not always show understanding.** With AI tools, a student can hand in good work without fully understanding it, in any kind of course. A grade on the submission alone no longer shows what the student actually knows.
- **The lecturer cannot see what the class did not understand.** Questions are spread across the forum, and there is no time to read all of them and find the pattern.
- **Students have no practice material tied to their own course.** General-purpose AI tools answer outside the course material, and sometimes contradict it.
- **Presentations live outside the system.** The lecturer prepares and presents in a separate tool, while polls and questions live somewhere else.

---

## 3. What We Will Build

### For students

**3.1 Automatic practice area**
- An AI generates practice questions from the course's lecture summaries, syllabus and assignments. The question types depend on the course (for example multiple choice, open questions, problem solving or code).
- The student gets instant feedback and an explanation, linked to the relevant lecture.
- The system tracks which topics each student struggles with and suggests more practice on them.

**3.2 Course assistant**
- A chat that answers **only from what was taught in class**: the syllabus, slides, recordings and summaries.
- Every answer points to its source, for example "Lecture 4, minute 23".
- If the answer is not in the course material, the assistant says so instead of guessing.

**3.3 AI oral exam on submissions (optional, enabled by the lecturer)**
- The lecturer chooses, per assignment, whether to turn it on.
- When it is on, the student answers a few questions from a bot about their own submission after handing it in. For a programming assignment this could be *"Why did you choose the Strategy pattern here?"*. For other courses it is a question about the student's own reasoning, method or conclusions.
- Questions are generated from the submission and the assignment requirements.
- The lecturer sees the answers and a suggested understanding score with an explanation. **The lecturer always makes the final decision.**
- The goal is to check that the student understands what they submitted, not only that it was submitted.

### For the lecturer

**3.4 "Topic not understood" alerts**
- The system reads the Q&A forum, groups questions by topic, and matches them to the course topics.
- It also takes into account practice results and poll results.
- When a topic builds up, the lecturer gets an alert, for example: *"Topic X: 14 forum questions, 38% success rate in practice"*, with example questions.

**3.5 Suggested polls**
- Before or during a lesson, the system suggests ready-made poll questions based on the lesson material and on topics flagged as unclear.
- The lecturer approves, edits or deletes each one, and approved polls open for students in one click.

**3.6 Presentations (optional extension)**
- **Built together:** presentations are created in a hybrid way. The lecturer and the AI build the slides together, using the syllabus and the course materials.
- **AI improvement:** the AI can suggest improvements to an existing presentation, such as clearer structure, missing topics or topics the class struggled with. **Changes are applied only with the lecturer's approval.**
- **Present from the site:** the lecturer presents directly from the site, and students follow the current slide on their phones in real time.
- **Polls inside slides:** polls can be embedded as slides.
- **Feeds the knowledge base:** finished presentations are added to the course knowledge base automatically.

---

## 4. What We Improve in the Existing System

| Today (Ex2) | In the final project |
|---|---|
| Updates by polling every 5 seconds | Real-time updates |
| User list hard-coded in the source | Real sign-up and login, with role-based permissions (lecturer, TA, student) |
| Login code shown on screen (demo only) | Login code sent by email |
| Lecture summary is standalone text | The summary feeds the course knowledge base, which powers practice, the assistant and the alerts |
| Homework review based on the submission | Same review, plus an optional oral exam on the student's understanding, if the lecturer wants it |
| Q&A forum and polls are only displayed | The forum and polls are analysed to show the lecturer which topics need attention |

---

## 5. Scope

**Core:**
1. Per-course knowledge base (syllabus, slides, recordings, summaries, assignments)
2. Automatic practice area
3. Course assistant with source references
4. "Topic not understood" alerts
5. Optional AI oral exam after submission

**If time allows:**
- Presentations: building with AI, AI improvement suggestions with lecturer approval, and presenting from the site
- Suggested polls
- Voice-based oral exam
- Personalized practice based on each student's weak topics

**Out of scope:** Moodle integration, a native mobile app (we stay with a web app), and any automatic final grading without lecturer approval.

---

## 6. Principles

- **The lecturer decides.** The AI suggests grades, questions, polls and presentation changes. The lecturer approves them.
- **Optional by design.** Features like the oral exam and AI presentation help are switched on by the lecturer, per course or assignment.
- **Course material only.** The assistant and the practice area stay within what was taught.
- **Privacy.** We do not store ID numbers, and recordings and answers stay inside their course.
