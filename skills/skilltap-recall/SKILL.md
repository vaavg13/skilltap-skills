---
name: skilltap-recall
description: Catch up on, or be taught, what the team knows about a topic from Skilltap — what was decided, how it is done and why, what was tried and failed, and what is still contested. Use when the user says "catch me up on…", "teach me…", "how do we do…", or before starting work in an unfamiliar area.
tags: [skilltap, learnings, recall, catch-up, teach, explain]
---

# Recall

Brief the user on a topic from the team record, with the reasons.

1. Take the topic from the text given with this command. If there is none, use
   the area the current work is in. If the user asked to be taught and you cannot
   tell what they already know, ask one question when it would change the answer.
2. Gather:
   - `search` with `kind="learning"` and a few words at a time; try the topic,
     its synonyms and the paths or systems involved. Follow `next_offset` while
     results stay relevant, and open the relevant hits with `read`.
   - `search` with `kind="skill"` for skills on the topic. Open the ones that
     apply with `read`.
   - the code or documents the skills point to, when the explanation needs them.
3. Brief the user under these headings, leaving out any that are empty:
   - **What it is for:** the job this area does, in two or three sentences. Only
     when the user asked to be taught or is new to the area.
   - **How we do it:** the steps, from the skills, naming each skill.
   - **Decided:** rules and decisions in force, each with its recorded reason.
   - **Tried and failed:** corrections, most repeated first, and what replaced the
     failed approach.
   - **Contested:** learnings marked contested, with both sides.
   - **Recent:** what changed lately, with dates.
4. Keep each point short. Name the learning or skill behind it so the user can
   open it. Say which parts come from the team record and which are your own
   reading of the code; never present general practice as the team's rule.
5. If the record has little or nothing, say so. Do not pad the briefing with
   general knowledge.
6. When teaching, end with the three things most worth remembering, and offer to
   go deeper on one part.
