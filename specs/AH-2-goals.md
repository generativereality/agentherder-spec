# AH-2 Goals

**Status:** draft · **Since:** v0.1

**Why.** A coordinator can only choose the next step for a stream if it knows what *done* looks like.
A goal that can't be checked turns every review into an argument about progress.

## What a goal is

A goal is one line of what should be true at the end of the period, written so it can be checked by
looking at production: **can it be demoed, yes or no.** The herder sets how long a period is: a week, a
sprint, a cycle. "Sign-up mails reach new users" is a goal; "work on mail" is not.

## Rules

1. Goals MUST live where every session reads them, in plain text, before the period starts.
2. Each goal MUST be checkable as yes or no in production. A goal that can't be MUST be rewritten
   before a stream is started for it.
3. Only the herder sets, changes or drops a goal. A session MAY propose a change, as a card (AH-3).
4. A goal is done only when it can be demoed in production. Merged, built or "ready" is not done.
5. The coordinator MUST compare each stream with its goal at every check, and for each goal not yet
   done, name the next step that gets it closer, and which stream takes it.
6. The context sessions need to work without asking (how the code is laid out, how to test, what not
   to touch) SHOULD sit beside the goals, so a new session starts from it, not from the herder.
7. At the end of the period, the app SHOULD show each goal as done or not, with what is left.

## The goals view

The herder steers by goals, not by sessions. The first thing they see answers one question: will this
period's goals be demoable, and what does each one need now? Every card, stream and report is read
against it.

8. The app's first view MUST be the current period's goals. Each goal shows its state, the fact today
   in one line, the one next step that moves it, and who takes that step: a stream, a person, or
   *nobody*.
9. A goal's state MUST be one of *demoable* (it can be shown in production now), *moving*, *waiting on
   you* (a card is open for it, AH-3), *blocked* (with who or what it waits on) or *not checked*. A
   demoable goal stays *demoable* even when it still has next steps: the state says what can be shown
   today, not whether work remains.
10. States MUST be measured, not inferred. Each is read from production and from the goal's streams at
    the time it is shown. Merged is not deployed, deployed is not switched on, and switched on is not
    the demo showing it. A state that could not be checked MUST show as *not checked*, never as
    *demoable*.
11. The view MUST say when every goal in it was last checked. Changing one goal does not move that time;
    only a check of all of them does. When something happens that several goals depend on (a release, a
    merge, a reply), every goal that depends on it MUST be checked again, not only the one the news
    came in on.
12. Cards waiting on the herder MUST sit at the top of the view, each with the goal it serves, so the
    herder answers first what holds the period up.
13. A next step taken by *nobody* is a gap. The coordinator MUST close it before its next check ends,
    by sending the step to a stream or by asking the herder on a card.
14. Work handed to the herder during the period, such as an issue a colleague assigns, SHOULD appear in
    the view beside the goals, with the same state, next step and who. The view is everything the
    herder answers for in the period, not only what was planned when it started.

### Decided by the first build

15. Each period has a key the herder can read (`2026-W48` for a week). Until the herder picks a
    length, a period is a week. The herder MAY start a period by hand, for example at a sprint's
    planning meeting. Periods SHOULD follow one another with no gaps, but a break between them, such as
    a holiday, is allowed.
16. *Who* takes a next step MUST be one of: a named stream, a named person, the herder, or *nobody*. A
    goal with no one written down counts as *nobody*.
17. A goal is a gap (rule 13) when *nobody* takes its next step, unless it is demoable and has no next
    step left, or it is *waiting on you*: then its next step is the herder's answer, on a card that
    already exists. The view MUST show how many gaps the period has.
18. The state shown is worked out at the time it is shown, in this order:
    - recorded as *demoable* by a check during the current period: *demoable*;
    - a card is open that names the goal: *waiting on you*, even if the goal has not been checked yet,
      since the open card is itself measured when the view is shown;
    - not checked during the current period: *not checked*;
    - otherwise the state the last check recorded.
    *Waiting on you* is never recorded by a check; it is read only from the open cards. What a blocked
    goal waits on is kept beside the state, not inside it.
19. Cards that serve no goal of the current period MUST still show in the view, below the goals, in
    three groups: a goal from another period, a card that says it serves no goal, and a card that does
    not say.

### Commitments

A herder who works in a team does not set all of their goals alone. At the start of a period the team
agrees a plan, and the herder's part of it is a set of **commitments**: goals they promised to others.
A commitment is still a goal, and every rule above applies to it.

20. A commitment MAY come from a plan the team keeps outside the app. The app MUST show where each one
    came from, and MUST read it again from there when the team changes it, rather than keep its own
    copy. Rule 3 holds for the goals the herder sets alone; a commitment changes where the team
    changes it.
21. Each commitment MUST say what will be shown at the period's demo, and it is fulfilled only when
    that can be shown in production by then (rule 4). The demo is how the period ends: the app SHOULD
    let the herder run it from the goals view, with each goal's place in production and what to show.
22. A commitment not fulfilled at the end of the period MUST be carried into the next one or dropped
    with its reason, never left out of the next plan silently.

### Gaps that look like progress

23. A next step that only offers ("say if you want me to…"), names an answer the herder has already
    given, or says that nobody is on it, MUST count as a gap (rules 13 and 17), the same as *nobody*.
24. A goal that is not *demoable* MUST have, at the end of every check, either a stream working its
    next step that day or a card waiting on the herder. One with neither is a gap, even when no card
    is open and nothing appears to be waiting on the herder.
25. Work handed to the herder during the period (rule 14) SHOULD be resolved within a working day and
    MUST be resolved within the period: done, dropped or rescoped. The one exception is a postponement
    with its reason, written where the work itself lives so that whoever handed it over can read it.
    An item older than a working day with none of these is a gap.

### Assignments

Most herders work for more than one party: an employer and a side client, or several clients. Each is
an **assignment**, with its own people expecting things, its own rhythm and its own goals. The herder
is one person across all of them.

26. An assignment MUST have a name and say who expects what of the herder in it. It MUST have its own
    period length (rule 15): a week by default, two weeks or a month where the work runs slower.
27. Every goal MUST belong to one assignment, named on the goal itself or by a heading over a group of
    goals. With one assignment, every goal belongs to it.
28. Each assignment MUST have its own coordinator (AH-1), which acts only on that assignment's goals.
    With one assignment, the one coordinator serves it.
29. An assignment's light MUST be taken from its goals: the reddest light among them, and no light
    while it has no goals. It is never set by hand.
30. The app MUST let the herder narrow its views to one assignment, and show all of them together
    (*All*). A switch at the top SHOULD show each assignment's light, its period length and how many
    cards wait on the herder for it.
31. What the herder says to the app with *All* picked MUST go to the personal session (rule 32). With
    one assignment picked, it MUST go to that assignment's coordinator.

### The personal session

32. Above the assignments the app SHOULD run one **personal session**. It keeps the herder's personal
    context: who they are, each assignment and what it expects of them, and what they have said
    across them. It splits what the herder says about several assignments at once, briefs each
    assignment's coordinator with its part, and hands work over between assignments. It MUST show the
    herder where each part went, and MUST let them undo a part.
33. The personal session MUST NOT plan or schedule the herder's own time. The app keeps no calendar of
    the herder's days: the agents are always working, and the herder answers when they can.

### First run

34. The app's first run MUST ask about the herder and their work: where they work or who their clients
    are, and what each expects of them. It MUST NOT ask what the agents work on; the app finds the
    sessions already running itself (AH-1). The answer MAY be spoken or typed.
35. The answer MUST go to the personal session, which writes the personal context, one record per
    assignment, the current chapter's ending lines (rule 37) and the period's goals.
36. The app MUST play back what was understood, one assignment at a time, and mark what it is unsure
    of or was not told. The herder confirms it, or corrects it by saying what is wrong. Then the app
    MUST show the sessions it found, each under the goal it works on, and those on no goal apart.
    Nothing is moved or restarted to do this.

### Chapters

37. An assignment MAY have **chapters**: stretches of several periods, each with **ending lines**, what
    will be true at its end. An assignment that plans in no chapters has none, and nothing is missing.
38. An ending line MUST show as *in pencil* until it is true in production (rule 4), and then as
    *inked*. Only a check that measured it inks a line.
39. A chapter's end date holds; when the work will not fit, scope is cut, and each cut line is kept with
    its reason. Near a chapter's end the coordinator SHOULD draft the next chapter's ending lines in
    pencil, for the herder or their team to agree.

### Standing goals

40. Beside the period's goals an assignment MAY hold **standing goals**: levels kept all the time, such
    as quality, how fast issues are answered, or cost. Each MUST name the loop or check that holds it.
41. Standing goals MUST show in the goals view like a theme of the period, measured like any goal
    (rule 10). A standing goal that is broken MUST light red.

### The plan for the next period

42. Near a period's end the coordinator SHOULD draft the next period's goals in pencil: what will not
    be done this period, the chapter's open lines, and new asks. Each drafted goal MUST say where it
    came from: *carried*, *chapter line* or *new ask*.
43. The draft MUST come to the herder as one card: use this plan for the next period? A change is said
    on that card, not edited in a form. A commitment still changes where the team changes it (rule
    20). Until the herder uses it, a drafted goal is not a goal of the period: it has no light, raises
    no gap and no card names it. Using it MUST NOT replace or change a goal the herder already set for
    that period. A new draft replaces the open card; there is never more than one per assignment and
    period.

### People

44. The app SHOULD offer a view of the period by person: each person's goals across themes, with their
    lights, so an owner who carries too much stands out.
45. A goal held up by another team or an outside sign-off MUST say so on its row (*outside*), with who
    chases it and since when. While someone chases it, waiting outside is not a gap and its light SHOULD
    say *outside* rather than red; a card waiting on the herder still lights it orange. With nobody
    chasing it, it is a gap (rule 13).

## Adopting AH-2

means your app keeps goals as checkable yes-or-no lines that only the herder changes, judges progress
against them in production, and opens on them: each goal with its measured state, its next step and who
takes it.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Is a week the right period for every kind of work, and how do goals that span several periods break
  down?
- When several herders share a team, should each see the others' goals, and who may move a goal from
  one herder to another?
- Should an assignment's chapters follow the team's own phases when the team has them, and how is a
  phase that starts with a vote shown before the vote is in?
- Is a working day the right clock for handed-over work (rule 25) everywhere, or should the herder set
  it per source?

## Changes

- v0.6: assignments (rules 26 to 31), the personal session (32, 33), first run (34 to 36),
  chapters (37 to 39), standing goals (40, 41), the plan for the next period (42, 43) and people (44,
  45).
- v0.5: commitments, goals that come from a team's plan (rules 20 to 22); gaps that look like progress
  (rules 23 to 25).
- v0.4: decided by the first build: periods and their keys (rule 15), who takes a step (16), what a
  gap is (17), how the shown state is worked out (18), and where cards for no current goal go (19).
- v0.3: the goals view, the app's first view, with each goal's state measured in production, its
  next step and who takes it (rules 8 to 14); the herder sets how long a period is.
- v0.2: open questions.
- v0.1: first draft.
