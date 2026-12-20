---
name: skilltap-capture
description: Save a rule, correction or decision to the team's Skilltap learnings. Shows exactly what would be uploaded and sends only what the user approves. Use when the user says "capture this", "remember this for the team" or "save that to Skilltap".
tags: [skilltap, capture, learnings]
---

# Capture

The user wants to save something for the team. Nothing leaves the machine until
they have seen the exact text and approved it.

1. Work out what to save from the text given with this command. If there is no
   text, do not pick something yourself: ask the user what they want to capture.
   You may list up to three recent rules, corrections or decisions from this
   conversation in the host's question picker, or as numbered options in chat.
2. If you have not read the Skilltap skill this session, read it:
   `read(kind="skill", id="skilltap")`. Its result lists the user's workspaces.
3. Draft each learning:
   - `title`: a short headline.
   - `body`: the complete learning in Markdown. Keep the names, paths and
     commands someone needs to use it. Include a reason, condition or exception
     when the user gave one. Preserve the scope of the original finding.
   - `evidence`: the user's own words.
   - `skill_slugs`: the skills it changes, if any.
   - `workspace_id`, when the user has several workspaces: the workspace of the
     skill it is about, otherwise the one this project belongs to. Ask only when
     you cannot tell.
4. Show every draft at once, numbered, under the heading "Skilltap: about to
   upload". For each, show the workspace, the complete Markdown body and the evidence.
   Use the Skilltap skill's “Ask for a decision” instructions to open the
   host's picker for this preview. Show any revised wording for approval.
5. Call `capture_learning` for each item the user explicitly chose to save.
   Send nothing they did not approve. Do not ask again.
6. Reply once with what was saved: the workspace and the exact statements.

Never send credentials or secrets. If the text contains one, leave it out and say so.
