---
name: skilltap-onboard
description: Build a reading path for someone new to a repository, area or role, ordered by what the team gets corrected on most in Skilltap. Use when the user is new to an area or is onboarding someone.
tags: [skilltap, learnings, onboarding]
---

# Onboard

Build a short path through what a newcomer most needs to know.

1. Take the scope from the text given with this command: a repository, a product
   area or a role. If there is none, use this repository.
2. Gather:
   - `search` with `kind="learning"` for the scope and `order="most_evidence"`.
     A learning with more evidence has come up more often. Open the top ones with
     `read`.
   - `search` with `kind="skill"` for the skills that apply in the scope.
3. Write the path:
   - **Start here:** the skills to read first, in order, with one line on what
     each is for.
   - **The ten things people get corrected on:** most evidence first. Each one
     gets the rule, the reason and the skill that covers it, if any.
   - **Still unsettled:** contested learnings, so the newcomer knows what is not
     agreed.
4. Use fewer than ten when the record has fewer. Do not fill the list with general
   advice.
5. Offer to walk through any item, or to run it again later to see which ones
   still caused corrections.
