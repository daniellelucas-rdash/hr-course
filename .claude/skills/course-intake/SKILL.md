---
name: course-intake
description: Set up the course study system. Gather all course documents first, build a course profile, then collaboratively draft the study plan and study guide. Use at the start of the course, or when major new course documents arrive.
---

# Course Intake → Plan → Study Guide

Work through the phases in order. **Do not start Phase 3 until Phase 1 is complete** (every required document received, or the student has confirmed it doesn't exist). Read `CLAUDE.md` first and follow its ground rules throughout.

## Phase 1: Gather documents

1. List what is already in `course/` and check it against the checklist below. Create or update `course/document-inventory.md` with each item marked **Received**, **Missing**, or **N/A (student confirmed)**.
2. Ask the student for everything that's missing **in one message**, grouped and prioritised. Make it easy: say they can drop files into `course/`, paste text, or say "doesn't exist".

### Required (needed to plan)
- [ ] Syllabus / course outline (learning outcomes, topics by week)
- [ ] Course schedule with all due dates and exam dates
- [ ] Assessment descriptions with weights (assignments, quizzes, midterm, final, participation)
- [ ] Rubrics / marking guides for each assessment
- [ ] AI use / academic integrity policy (course-level, and the institution's if different)
- [ ] Required textbook(s) and reading list

### Strongly recommended
- [ ] Lecture slides or notes (as available, ongoing)
- [ ] Past exams, sample questions, practice problems, or quiz banks
- [ ] Exam format details (length, question types, open/closed book, formula sheets)
- [ ] Instructor announcements or expectations (LMS posts, welcome email)
- [ ] Any feedback or grades already received in this course

### About the student (ask directly)
- Start and end dates of the course; any weeks they'll be unavailable
- Realistic study hours per week, and preferred study days/times
- Prior knowledge of the subject (none / some / solid), and topics they're worried about
- Target grade
- How they learn best, and what hasn't worked for them before

3. Repeat until nothing required is outstanding. Don't nag about recommended items. Note them and move on.

## Phase 2: Build the course profile

Read every document and write `course/course-profile.md`:
- **Learning outcomes**, numbered (LO1, LO2, ...)
- **Topic/module map**: modules → weeks → which outcomes they serve
- **Assessment table**: name | type | weight | due date | format | which LOs | rubric criteria summary
- **AI / integrity rules**: quote the exact permitted and prohibited uses. Flag anything ambiguous for the student to clarify with the instructor.
- **Key dates**: a single chronological list
- **Gaps and questions**: anything unclear or contradictory across documents

Show the student a short summary. Ask them to confirm it's accurate, especially the dates, weights and AI policy.

## Phase 3: Draft the study plan WITH the student

Draft `plan/study-plan.md`, but present it as a **draft for discussion**, not a finished product.

Build it like this:
- **Backwards from assessments.** For each assessment, set start, draft and review milestones with buffer before the due date.
- **Weight effort** by assessment weight × the student's self-rated weakness.
- **Week-by-week table**: week | course topic | study tasks | technique (retrieval / spaced review / practice set / explain-back) | assessment milestones | est. hours
- **Spaced review slots** every week for earlier material, not just the current topic.
- **Exam prep phase** that starts early enough, using interleaved mixed practice and full mock exams under timed conditions.
- **Fit the hours** the student said they have. If the plan doesn't fit, say so and discuss trade-offs. Don't quietly overload it.

Then ask targeted questions, for example:
- "Week 6 has the midterm and an assignment due. Do you want to start the assignment a week early?"
- "Is X hours/week realistic in weeks with work deadlines?"
- "Which topics do you expect to be hardest? I'll add extra practice there."

Revise until the student says it's approved. Record the approval date at the top of the plan.

## Phase 4: Build the study guide

Create `plan/study-guide/` with one file per module (e.g. `01-<topic>.md`). Build **skeletons for all modules now**, and fill each one in about a week before it's taught (or when its materials arrive).

Each module file is **question-first** so it supports retrieval, not passive re-reading:
- **Learning outcomes covered**
- **Key questions**: the concepts written as questions the student must answer from memory, with a pointer to the source (slide/page), but *not* the answer
- **Explain-back prompts**: "Explain X to a classmate who missed the lecture"
- **Worked example → faded example → independent problem** (for problem-based subjects)
- **Common pitfalls / misconceptions**
- **Links to related modules** (for interleaving)
- **Self-test log**: date | score | what to revisit

The student writes their own answers and summaries into the guide. Claude checks and challenges them but doesn't write them.

## Finish

- Create empty `progress/progress-log.md` and `progress/mistake-log.md` with headers.
- Tell the student the weekly review is set up and what it will ask them each week.
- Summarise: documents received/missing, key dates, and the first week's tasks.
