---
name: skilltap-why
description: Explain why a file, line, rule or skill instruction is the way it is, from the team's Skilltap learnings and decisions. Use when the user asks "why do we…", "why is this here" or doubts a rule.
tags: [skilltap, learnings, why, decisions]
---

# Why

Answer from the team record, not from guesswork.

1. Pin down the target: the file or line, the rule's wording, or the skill and the
   line in it. If the user gave nothing, ask what they mean.
2. Search the record with `search` and `kind="learning"`:
   - a few words at a time: the path or module, the identifiers, the rule's key
     words. Try two or three different queries before concluding there is nothing.
   - for a line of a skill, pass `skill_slug` to get the learnings attached to it.
   - open the hits that bear on the question with `read` (`kind="learning"`).
3. Check `search` with `kind="skill"` for a skill that covers the area, and open
   it with `read` if it does.
4. Answer in this order:
   - **The reason:** what was learned or decided, with the evidence quote.
   - **When it applies and its exceptions.**
   - **Standing:** say so if a learning is contested or was only captured once.
   - **Sources:** the learning titles and skill names you used.
5. If the record has nothing, say that plainly. You may then look at the
   repository's history (`git log`, `git blame`) and report what it shows, labelled
   as history and not as the team's stated reason. Never present an inference as a
   recorded decision.
6. If the user then gives the real reason, offer once to capture it.
