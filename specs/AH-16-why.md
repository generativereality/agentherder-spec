# AH-16 Why

**Status:** draft · **Since:** v0.18

**Why.** Agents can be busy all week on work nobody would choose if they saw what it serves. The goals
view says whether the period's goals will be demoable; it does not say why those goals and not others.
The levels above them (what the company, the unit, the team's initiatives and its current chapter want)
are already written down by the team, for people. When the agents read them and link every goal, card
and session up to them, the herder can see in one place why each piece of work exists, and which work
has no why at all. That is where steering starts: a session with no why is a thing to talk about, or to
stop.

## Words

- **Levels:** what the work serves, above the period's goals, as the team names them: for example the
  company's priorities, a business unit's, the team's initiatives, the current chapter's lines and the
  team's own goals for the period. The names and the number of levels are the team's, not the app's.
- **Serves:** the link from one thing to the one level above it that it is for.
- **Unlinked:** a goal of the period, or a running session, that serves nothing.

## Rules

### Where the levels come from

1. The levels MUST be read from the team's own documents, in the team's place (AH-2 rules 58 to 61),
   the way the period's goals are: the coordinator finds them by what is in them, and needs no file of
   the app's own there. What it read is the agents' picture of the levels, kept in the herder's own place
   (AH-2 rule 1) beside the goals, and each level in it MUST say the line it was read from: the
   document, the section and the version read.
2. The herder MUST NOT have to write the levels themselves. Every teammate's agents read the same
   documents, so every teammate's app shows the same levels without anyone adding them.
3. The coordinator MUST read the levels from the team's main line by default, and MAY read them from a
   working copy the herder picks, to see an edit in progress. The view MUST say which, and when it was read: *from main,
   abc1234, 10 min ago*, or *from your working copy, with changes not on main*.
4. A level that no document names MUST NOT be made up by the agents. Where the team has written nothing
   for a level, the view shows it empty, and says so.
5. While a session is working out a level (reading a meeting's slides, say), the view SHOULD show it on
   that level, with the session.

### The links

6. Every goal of the period MUST say what it serves, one level up. So does every level, up to the top.
   The coordinator writes the links when it drafts the period's goals (AH-2 rule 42), and every check
   (AH-10) finds the goals and levels that serve nothing, or name what is not there.
7. Cards serve their goal (AH-3 rule 7) and sessions serve the goals that name them (AH-1 rule 11); they
   need no link of their own.
8. Standing goals (AH-2 rule 40) sit beside the levels, not under them. Each says the loop or check that
   holds it in place of what it serves. One that does serve a level MAY say so. A standing goal is never
   unlinked: it serves nothing above by design.

### The view

9. The app MUST offer a *Why* view (AH-19 rule 10): one tree from the top level down through the period's goals to
   their open cards and the sessions working on them. Selecting any card shows its whole chain up to the
   top.
10. Every running session MUST show in Why. A session no goal names shows as unlinked, under its own
    heading, and so does every goal that serves nothing: both are things for the herder to talk about,
    or to stop.
11. Selecting anything in the view MUST open its details beside the tree, without leaving it: a card
    whole and answerable as in Your turn, with its review page (AH-3 rule 12); a goal's page (AH-2 rule
    67); a session's record (AH-1 rule 7); a level's source.
12. The tree MUST stay readable however many sessions there are: each box over what serves it, boxes of one
    width that never overlap, and zoom out to the whole tree.
13. The talk control works on Why as on every screen (AH-8 rule 12), and talks about what is selected.

### Several assignments, and hats

14. Each assignment reads the levels from its own place (AH-2 rule 30). When an assignment's goals or
    levels serve a level read from another assignment's place, they MUST name it by that place and the
    line it was read from, never by copying it. A level read once is shown once, with everything that
    serves it under it.
15. What is read from a private place stays in the herder's own place, and MUST NOT show to anyone
    without access to that place (AH-2 rule 72).

## Adopting AH-16

means your agents read what their work is for from the team's own documents, link every goal up to it,
and shows the herder why each piece of work exists, and which has no why.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When a team has no written levels at all, should the agents propose a first draft for the team to
  adopt, as a card, or leave the levels empty until someone writes them?
- Should a goal be able to serve two things above it, or should that always be split into two goals?

## Changes

- v0.25: every app has the *Why* view (rule 9, AH-19).
- v0.18: first draft: where the levels come from (rules 1 to 5), the links (6 to 8), the view (9 to 13),
  several assignments and hats (14 and 15).
