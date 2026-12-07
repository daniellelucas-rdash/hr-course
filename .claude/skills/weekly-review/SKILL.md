---
name: weekly-review
description: Weekly course check-in. Review everything in the repo, ask the student for a high-level summary of their week, run a short retrieval check, and propose revisions to the study plan for the student to approve.
---

# Weekly Review

Read `CLAUDE.md` first and follow its ground rules. This review is a conversation: gather facts, ask, check, propose, and only change the plan once the student agrees.

## Step 1: Review everything (before saying anything)

Read:
- `course/course-profile.md` (dates, weights, AI policy)
- `course/document-inventory.md` (anything still missing?)
- `plan/study-plan.md`: where the student *should* be this week
- `plan/study-guide/`: which modules have self-test entries and which are untouched
- `progress/progress-log.md`: last few entries and any commitments made last week
- `progress/mistake-log.md`: items due for retest
- Any new files in `course/` since the last review (new slides, grades, feedback, announcements)
- Git history for the past week, if available, to see what actually changed

Work out:
- **Planned vs actual** for the past week
- **Next 3 weeks**: deadlines, exams and heavy weeks coming up
- **Risk flags**: slipping milestones, untested modules, repeated mistakes, missing documents

## Step 2: Ask the student for their summary

Open with a 2–3 line snapshot of what you found (e.g. "Plan had you on Module 4 plus the Assignment 2 draft. I see notes for Module 4 but no draft yet. Midterm is in 12 days.").

Then ask for a **high-level summary in their own words**:
1. What did you cover this week?
2. What clicked, and what still feels shaky?
3. Roughly how many hours did you study, and did the plan fit?
4. Any grades, feedback, announcements or schedule changes?
5. Anything coming up that will affect next week (work, travel, other courses)?

Wait for the answer. Don't fill in their summary for them.

## Step 3: Quick retrieval check (5–10 min)

Ask 3–5 questions, one at a time, and let them answer before giving feedback:
- 2–3 from this week's material
- 1–2 spaced items from earlier modules or `mistake-log.md` items due for retest

Mark each one, give brief feedback, and log misses to `progress/mistake-log.md` with a retest date (spacing: about 2 days, 1 week, then 3 weeks).

## Step 4: Propose plan revisions

Based on the review, summary and retrieval check, propose specific changes. For example:
- Move or split tasks that slipped. Say what gets dropped or compressed to make room.
- Add practice for weak areas found in the check
- Pull forward assessment prep if a heavy week is coming
- Adjust hours if the plan isn't realistic
- Flag documents still missing that now matter (e.g. the final exam format)

Show each change as **before → after → why**. Ask the student to approve, modify or reject each one. **Edit `plan/study-plan.md` only after approval.** If nothing needs to change, say so. Don't change things just to change them.

If new module materials have arrived, offer to fill in the next study-guide module (question-first, per the intake skill).

## Step 5: Log it

Add an entry to the top of `progress/progress-log.md`:

```
## Week of YYYY-MM-DD
- Planned: ...
- Actual (student summary): ...
- Hours: ...
- Retrieval check: x/y; missed: ...
- Plan changes agreed: ...
- Focus for next week: ...
- Upcoming deadlines (3 wks): ...
```

End with the 3 most important tasks for the coming week.
