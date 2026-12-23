# AH-2 Goals

**Status:** draft · **Since:** v0.1

**Why.** A coordinator can only choose the next step for a stream if it knows what *done* looks like.
A goal that can't be checked turns every review into an argument about progress.

## What a goal is

A goal is one line of what should be true at the end of the cycle, written so it can be checked by
looking at production: **can it be demoed, yes or no.** The person sets how long a cycle is: a week, a
sprint, a cycle. "Sign-up mails reach new users" is a goal; "work on mail" is not.

## Rules

1. Goals MUST live where every session reads them, in plain text, before the cycle starts.
2. Each goal MUST be checkable as yes or no in production. A goal that can't be MUST be rewritten
   before a stream is started for it. A goal MAY say when it is due, as a date within its cycle; a
   goal that doesn't is due at the cycle's end. A goal that landed shows no due date.
3. Only the person sets, changes or drops a goal. A session MAY propose a change, as a card (AH-3).
4. A goal is done only when it can be demoed in production. Merged, built or "ready" is not done.
5. The coordinator MUST compare each stream with its goal at every check, and for each goal not yet
   done, name the next step that gets it closer, and which stream takes it.
6. The context sessions need to work without asking (how the code is laid out, how to test, what not
   to touch) SHOULD sit beside the goals, so a new session starts from it, not from the person.
7. At the end of the cycle, the app SHOULD show each goal as done or not, with what is left.

## The goals view

The person steers by goals, not by sessions. The first thing they see answers one question: will this
cycle's goals be demoable, and what does each one need now? Every card, stream and report is read
against it.

8. The app's first view MUST be the current cycle's goals. It MAY open on *Your turn* (rule 46),
   which shows what waits on the person under its assignments and goals, with the goals view one tap
   away. In the goals view each goal shows its state, the fact today in one line, the one next step that
   moves it, and who takes that step: a stream, a person, or *nobody*, each goal shown whole and
   opening its own page with one tap (rule 67). ([desktop](../mockups/goals-view-desktop.svg),
   [phone](../mockups/goals-view-phone.svg))
9. A goal's state MUST be one of *demoable* (its scope for this cycle can be shown in production now), *moving*, *waiting on
   you* (a card is open for it, AH-3), *blocked* (with who or what it waits on) or *not checked*. A
   demoable goal stays *demoable* even when it still has next steps: the state says what can be shown
   today, not whether work remains.
10. Green MUST mean *demoable* and nothing else: a goal of the cycle is green only when it is demoable,
    a standing goal only when a check this cycle found it holds (rule 41), an ending line only when it is
    inked (rule 38). A goal that is moving but not demoable yet MUST NOT be green; the app gives it a colour
    of its own. Every screen that shows lights says what each colour means. States MUST be measured, not inferred. Each is read from production and from the goal's streams at
    the time it is shown. Merged is not deployed, deployed is not switched on, and switched on is not
    the demo showing it. A state that could not be checked MUST show as *not checked*, never as
    *demoable*.
11. The view MUST say when every goal in it was last checked. Changing one goal does not move that time;
    only a check of all of them does. When the next check is overdue (no check logged within 30 minutes of when it was due, or the person's own grace), the view MUST say so, and who
    was to run it: a goal that reads *not checked yet* long after a check was due is a fault to show,
    not a state to wait out. When something happens that several goals depend on (a release, a
    merge, a reply), every goal that depends on it MUST be checked again, not only the one the news
    came in on.
12. Cards waiting on the person MUST sit at the top of the view, or in *Your turn* beside it (rule 46),
    each with the goal it serves, so the person answers first what holds the cycle up.
13. A next step taken by *nobody* is a gap. The coordinator MUST close it before its next check ends,
    by sending the step to a stream or by asking the person on a card.
14. Work handed to the person during the cycle, such as an issue a colleague assigns, SHOULD appear in
    the view beside the goals, with the same state, next step and who. The view is everything the
    person answers for in the cycle, not only what was planned when it started.

### Decided by the first build

15. Each cycle has a key the person can read (`2026-W48` for a week). Until the person picks a
    length, a cycle is a week. The person MAY start a cycle by hand, for example at a sprint's
    planning meeting. Cycles SHOULD follow one another with no gaps, but a break between them, such as
    a holiday, is allowed.
16. *Who* takes a next step MUST be one of: a named stream, a named person, the person running the agents, or *nobody*. A
    goal with no one written down counts as *nobody*.
17. A goal is a gap (rule 13) when *nobody* takes its next step, unless it is demoable and has no next
    step left, or it is *waiting on you*: then its next step is the person's answer, on a card that
    already exists. The view MUST show how many gaps the cycle has.
18. The state shown is worked out at the time it is shown, in this order:
    - recorded as *demoable* by a check during the current cycle: *demoable*;
    - a card is open that names the goal: *waiting on you*, even if the goal has not been checked yet,
      since the open card is itself measured when the view is shown;
    - not checked during the current cycle: *not checked*;
    - otherwise the state the last check recorded.
    *Waiting on you* is never recorded by a check; it is read only from the open cards. What a blocked
    goal waits on is kept beside the state, not inside it.
19. Cards that serve no goal of the current cycle MUST still show in the view, below the goals, in
    three groups: a goal from another cycle, a card that says it serves no goal, and a card that does
    not say.

### Commitments

A person who works in a team does not set all of their goals alone. At the start of a cycle the team
agrees a plan, and the person's part of it is a set of **commitments**: goals they promised to others.
A commitment is still a goal, and every rule above applies to it.

20. A commitment MAY come from a plan the team keeps outside the app. The app MUST show where each one
    came from, and MUST read it again from there when the team changes it, rather than keep its own
    copy. Rule 3 holds for the goals the person sets alone; a commitment changes where the team
    changes it.
21. Each commitment MUST say what will be shown at the cycle's demo, and it is fulfilled only when
    that can be shown in production by then (rule 4). The demo is how the cycle ends, and how it
    starts: each commitment's slide is drafted with the cycle's plan and filled with its proof as it
    lands (AH-15).
22. A commitment not fulfilled at the end of the cycle MUST be carried into the next one or dropped
    with its reason, never left out of the next plan silently.

### Gaps that look like progress

23. A next step that only offers ("say if you want me to…"), names an answer the person has already
    given, or says that nobody is on it, MUST count as a gap (rules 13 and 17), the same as *nobody*.
24. A goal that is not *demoable* MUST have, at the end of every check, either a stream working its
    next step that day or a card waiting on the person. One with neither is a gap, even when no card is
    open and nothing appears to be waiting on the person. Every goal of the cycle SHOULD also have a
    session on it, by default one per goal, which measures it and keeps its slide (AH-15) up to date; the
    coordinator MAY be that session for goals small enough.
25. Work handed to the person during the cycle (rule 14) SHOULD be resolved within a working day and
    MUST be resolved within the cycle: done, dropped or rescoped. The one exception is a postponement
    with its reason, written where the work itself lives so that whoever handed it over can read it.
    An item older than a working day with none of these is a gap.

### Assignments

An assignment is a party that expects things of the person: an employer, a client, a company of their
own, or their own life and family. Many people have one: the job. Someone with three contracts has
three; someone employed with a business on the side has two. Each **assignment** has its own people
expecting things, its own rhythm and its own goals. The person running the agents is one
person across all of them.
Roles within one assignment are hats (rules 68 to 72), not assignments.

26. An assignment MUST have a name and say who expects what of the person in it. It MUST have its own
    cycle length (rule 15): a week by default, two weeks or a month where the work runs slower.
27. Every goal MUST belong to one assignment, named on the goal itself or by a heading over a group of
    goals. With one assignment, every goal belongs to it.
28. Each assignment MUST have its own coordinator (AH-1), which acts only on that assignment's goals.
    With one assignment, the one coordinator serves it.
29. An assignment's light MUST be taken from its goals: the reddest light among them, and no light
    while it has no goals. It is never set by hand.
30. The app MUST let the person narrow its views to one assignment, and show all of them together
    (*All*). The switch is the Assignments section of the screen's one filter (AH-8 rule 22): it SHOULD
    show each assignment's light, its cycle length and how many cards wait on the person for it.
31. What the person says to the agents MUST go to the coordinator of the one assignment in view, and to
    the personal session (rule 32) when the screens seen show several assignments or none (AH-8 rule
    15). With *All* picked, that is the personal session; with one assignment picked, its coordinator.

### The personal session

32. Above the assignments the app SHOULD run one **personal session**. It keeps the person's personal
    context: who they are, each assignment and what it expects of them, and what they have said
    across them. It splits what the person says about several assignments at once, briefs each
    assignment's coordinator with its part, and hands work over between assignments. The session splits
    what was said, never the app. It MUST write where each part went where the person can read it, and
    SHOULD let them undo a part; the app MUST NOT hold what was said back for the person to confirm a
    split (AH-8 rule 16).
33. The personal session MUST NOT plan or schedule the person's own time. The app keeps no calendar of
    the person's days: the agents are always working, and the person answers when they can.

### First run

34. The app's first run MUST ask about the person and their work: where they work or who their clients
    are, and what each expects of them. It MUST NOT ask what the agents work on; the app finds the
    sessions already running itself (AH-1). The answer MAY be spoken or typed. Beside the question the
    app SHOULD offer to read the place the team plans in (rule 58). ([mock-up](../mockups/first-run.svg))
35. The answer MUST go to the personal session. Before it writes or asks anything, it MUST look at what
    is already on the computer: the sessions running, the folders they work in, and those folders'
    recent history. Then it writes the personal context, one record per assignment, the current
    phase's ending lines (rule 37) and the cycle's goals, and asks only what a look could not answer.
36. The app MUST play back what was understood as one ordinary card (AH-3): *Are these your three
    assignments?*, with one short row per assignment in its note (what it is, how often it plans and
    where, where its work comes in), what it is unsure of marked, and *Yes, start them* as its answer.
    Any other answer goes to the personal session, which corrects the assignments and asks again on a
    new card, closing the old one. Until the yes, the app MUST show that card and nothing else, on every
    screen, and no assignment's coordinator starts. What a look could not answer comes after the yes,
    as each coordinator's own cards, one at a time. Then the app MUST show the sessions it found, each
    under the goal it works on, and those on no goal apart. Nothing is moved or restarted to do this.

### Phases

37. An assignment MAY have **phases**: stretches of several cycles, each with **ending lines**, what
    will be true at its end. An assignment that plans in no phases has none, and nothing is missing.
38. An ending line MUST show as *in pencil* until it is true in production (rule 4), and then as
    *inked*. Only a check that measured it inks a line.
39. A phase's end date holds; when the work will not fit, scope is cut, and each cut line is kept with
    its reason. Near a phase's end the coordinator SHOULD draft the next phase's ending lines in
    pencil, for the person or their team to agree.

### Standing goals

40. Beside the cycle's goals an assignment MAY hold **standing goals**: levels kept all the time, such
    as quality, how fast issues are answered, or cost. Each MUST name the loop or check that holds it.
41. Standing goals MUST show in the goals view like a theme of the cycle, measured like any goal
    (rule 10). A standing goal that is broken MUST light red. Goals that come back, and goals kept for a while,
    are in the same model (rules 73 to 80).

### The plan for the next cycle

42. Near a cycle's end the coordinator SHOULD draft the next cycle's goals in pencil: what will not
    be done this cycle, the phase's open lines, and new asks. Each drafted goal MUST say where it
    came from: *carried*, *phase line* or *new ask*. The cycle's demo deck is drafted in the same
    pass (AH-15 rule 15).
43. The draft MUST come to the person as one card, with its demo deck (AH-15 rule 15): use this plan and
    this demo for the next cycle? A change is said on that card, not edited in a form. A commitment
    still changes where the team changes it (rule 20). Until the person uses it, a drafted goal is not a
    goal of the cycle: it has no light, raises no gap and no card names it. A plan the team reviews is
    the one exception (rule 86). Using it MUST NOT replace or change a goal the person already set for
    that cycle. A new draft replaces the open card; there is never more than one per assignment and
    cycle. A plan the team reviews as a change of its own follows rules 85 to 91 instead.

### Going over to the next cycle, with a team

Every team goes over to its next cycle in its own way. For example, one talks through what was done at
its demo, drafts the next plan from what was said, and reviews the draft as a change until it is
confirmed. The app does not prescribe that process: it starts it, shows the plan while it is a draft,
and lets the agents work from it until it is confirmed.

85. Closing a cycle MUST start the team's own way of going over to the next one, in a session run by
    the coordinator or briefed by it, which follows the team's own instructions for it.
    The spec does not describe that process. The person is asked only on cards (AH-3), only for what the
    process cannot find out itself, and at the end on one card when the next plan's draft is ready. Where
    the team reviews its plan as a change (for a team on git, a pull request), the draft goes there once
    the person says yes on a card. The agents never confirm it themselves; the team does.
86. *This week* MUST let the person go back and forward through every cycle: past cycles as they were
    confirmed, with how each goal ended; the current cycle; and the next cycle while its plan is a
    draft, marked *draft, not yet confirmed*, with a link to where the draft lives. There is no second
    view beside This week for it. Unlike a draft on the plan card (rule 43), a draft cycle's goals can
    be worked on: a session MAY take a draft goal's next step. Until that cycle begins, its goals raise
    no gap and are not counted with the current cycle's; from the day it begins they are its goals,
    still marked as a draft (rule 87). A phone MAY hold only the latest past cycles, when the rest are
    on the computer. ([this week](../mockups/this-week-navigation-desktop.svg), [a draft
    week](../mockups/this-week-draft-desktop.svg), [a past week](../mockups/this-week-past-desktop.svg))
87. *This week* MUST open on the current cycle. Once the new cycle has begun, it opens on that cycle,
    even while its plan is still a draft, still marked, with one step back to the cycle before.
88. When the team confirms the plan (the change merges), the marking goes, and every check reads the
    plan again from where it is confirmed (rule 60). A correction after that is another reviewed change.
89. Going over to the next cycle MUST be one job for the team, not one per member, with one named lead.
    It starts when the close is kicked off (rule 91), and needs no goal of its own on This week. The
    lead's session runs the close and makes the one draft (one pull request, or whatever the team's
    process makes). Every other member only reviews that draft: their agents create no close goal,
    session or draft of their own, and agents that find the close already kicked off or its draft
    already open where the team plans (rule 60) review it instead of starting another. The job is done
    when the draft is ready where the team reviews it (rule 85) and This week shows the next cycle from
    that draft (rules 86 and 87).
90. Where the agents keep a cycle, they MUST record whether its plan is a draft or confirmed, and
    where the draft is reviewed. Rules 86 to 88 read it from there.
91. *This week* MUST offer one action that kicks off closing the cycle (rule 85). The action says who
    leads it (rule 89): the person who presses it, unless they name someone else first. The app then
    says it is kicked off, who leads it and when, and that a card comes when it is ready, and shows
    nothing more about it.
92. At each cycle's turn, every person's coordinator MUST put each running session of theirs to them
    once: it is named by a goal of the next cycle (its why, AH-16), or gets a goal of its own (for
    work that comes back, a standing goal or one with a rhythm, rules 40 and 73), or it is closed. All
    of them go on one card (AH-3), never one card per session. A session that is only an empty terminal
    needs nothing. This is where the unlinked sessions of AH-16 rule 10 are talked about.

### People

44. The app MAY offer a view of the cycle by person: each person's goals across hats (rule 68), with
    their lights, so an owner who carries too much stands out.
45. A goal held up by another team or an outside sign-off MUST say so on its row (*outside*), with who
    chases it and since when. While someone chases it, waiting outside is not a gap and its light SHOULD
    say *outside* rather than red; a card waiting on the person still lights it orange. With nobody
    chasing it, it is a gap (rule 13).

### Your turn

*Your turn* is the one place the person answers: everything that waits on them, under the assignment
and goal it belongs to, each card whole. It is the same on every screen (AH-8 rule 18). The card's
question is the only loud thing on it.

46. Your turn MUST hold every open card, and nothing else. The app never makes a card of its own out
    of a goal's next step (rule 52).
47. It MUST open with every card shown whole (rule 50). With *Show every card* off it is an overview,
    under the screen's title and nothing else (no count or order line under it): for each assignment
    with something waiting, its name as a small label; under it, one row per goal with something
    waiting, with its light, its title and how many cards wait on it. The overview MUST NOT add a count
    per assignment or the coordinator's newest step. A card that names no goal sits under the assignment
    whose plan or coordinator asked it; a card no assignment claims sits under *Other cards*, last.
    ([desktop](../mockups/your-turn-overview-desktop.svg),
    [phone](../mockups/your-turn-overview-phone.svg))
48. Its order MUST be This week's order (rule 54): assignments in the switch's order, goals in the
    order This week shows them, and the cards under each goal by number; then *Other cards*, the
    app's own asks last (AH-3 rule 15). Your turn MUST NOT reorder by urgency, so a goal sits in the
    same place in Your turn as in This week.
49. An assignment's label MUST open its page: its cards under their goals, each card whole (AH-3 rule
    12), to read, talk about and answer right there. A goal's row narrows the page to that goal. The
    person moves between cards by scrolling: a card MUST NOT show where it sits among the others
    (*2 of 5*) nor offer a *Next* button. ([mock-up](../mockups/assignment-page-phone.svg))
50. A *Show every card* switch MUST sit in the screen's one filter (AH-8 rule 22), on until the person
    turns it off. On, it shows every card whole, by assignment then goal, in the order of rule 48, in
    one scroll. Your turn is narrowed by that filter and in no other way: no picker of its own and no
    *Only this*.
51. A card MUST NOT be shown without its context, as a short row that cannot be answered where it
    stands; the overview's rows are a way to a card, not a list of cards. A card shows, in this order:
    its number and how long it has waited as one quiet line inside its top (*#17 · since Wed*); the
    question; the note (why); its attachments; *Open review* when it carries a review page (AH-4); the
    answers; its own box for the person's words, spoken or typed (AH-3 rule 13); and *Something's off?*
    (AH-3 rule 16, AH-14). It MUST NOT show a line over it saying where it came from, its position among
    the cards or a *Next* button; one quiet line MAY say which session gets the answer; the goal's light
    is on the goal's row, not beside the number. The type stays quiet: a serif only for the screen's
    title and a card's question, one size of sans for everything else, nothing bold but the answers, and
    grey for all but the question and the answers. An assignment's name is a small grey label in
    capitals, not a heading.
52. The app MUST NOT make a card out of a goal's next step. A step that needs the person shows on its
    goal's row in This week (**you**, rule 54), and is never handed to the person as a chore: the
    session first does what it can of it itself, and asks the person on an ordinary card (AH-3) only
    when it truly needs them, as a question with real answers. Work shared with the person is written
    as *we* (*Shall we prepare Friday's session together now?*); work the session already did says so
    (*I've prepared Friday's session. Go through it now?*). A step and a card are written in plain
    words for the person: no cycle keys (*W51*), no notes the session wrote to itself (*carry into*,
    *per the invite*), and days as days.
93. A goal's next step MUST NOT ask the person to type, click or run something: such a step belongs to
    a session. A decision only the person can take goes on a card (AH-3), with the step among its
    answers, and the session takes the step on the answer.
53. The count on Your turn MUST count everything waiting, whatever the screen is narrowed to.

### This week and the Roadmap

54. The goals view (*This week*) is the cycle's demo deck (AH-15 rule 17); its status slide is the
    overview this rule describes. It SHOULD show one block per assignment, in the switch's order, an
    assignment with no goal this cycle included; each goal one row, shown whole: its light, its title
    never cut short, the fact today, its next step and who takes it (**you** on a step that waits on
    the person, *no agent on it* when nothing moves it, or what it waits on outside), how many cards
    wait on it, and whether it has a proof (rule 57). The row MUST say it is a goal and when it is due
    before the title, so the goal is never read as what has happened. Each line under the title says
    what it is (*Now*, *Waits on*, *Next*, *Working*, *Cards*, *Proof*) and starts at the same indent.
    One sans for all of it, the title the only larger text, no boxed or bold words but the title, and
    the person's colour only on **you**. This week MAY also be shown as the demo deck's status slide
    (AH-15 rules 16 and 17). A tap on the row opens the goal's page (rule
    67). The lines the agents write under a goal (the fact, the next step, a watch's line, the proof)
    are Markdown, shown formatted like a card's note (AH-3). A banner MUST say how many next steps
    nobody takes (rule 17). Blocks stand side by side, three at most, then wrap downwards, never sideways. A goal's place
    in its block MUST be kept with the goal, where it lives (rule 1), and kept when the goal is
    rewritten (rule 64), so Your turn and This week show it in the same place.
55. The phases (rule 37) MAY show as a *Roadmap*, under *Experimental* until it is useful (AH-19 rule 1): one lane per assignment, months across the top,
    today as a line, the current phase as a solid bar and a drafted next phase as a dashed one. A
    phase whose end is not said fades out instead of stopping, and offers *Say when it ends*, which
    goes to the assignment's coordinator. Goals that come back mark their rounds on it (rule 83).
    ([mock-up](../mockups/roadmap-desktop.svg))
56. File names, paths and citations the sessions write for each other MUST NOT show on a screen meant
    for the person. They are for the agents. A card is named by its number, which opens it, never by
    its file name.

### Proof

57. Each goal SHOULD hold its proof: where it shows in production, and a screenshot or a link. A goal
    has *landed* when it is demoable and has a proof. The demo (rule 21) plays the goals that landed,
    then lists the rest as carried or with no proof yet. The proof is the agents' evidence, and it fills
    the goal's slide in the cycle's demo deck (AH-15 rule 8). The app shows each proof on its slide
    and presents the deck; it sends nothing to anyone. When the work needs showing to another audience
    (a client, the whole company, a recording), that is a deliverable of its own, prepared the same way
    and taking its slides from the deck (AH-15 rules 21 to 24); nothing goes to anyone before the person
    says yes (AH-15 rule 12). What is shown to others MUST NOT show
    cards, sessions, reasons or who takes a step.

### Reading the team's planning

A person who works in a team does not plan alone: the team already plans somewhere, in files of its own
(a weekly plan with each person's goals, a roadmap, objectives, sprint notes), in a synced folder or a
repository. The agents read that place, and write to it the way a teammate does: as changes for the
team to review. What the agents understood from it is their
picture (rule 63), kept in the person's own place (rule 1), and each part of it says the line it was
read from. No invite is needed, and the first on a team does the same as everyone after.

58. The first run SHOULD offer to read the place the team plans in: the person picks any folder (in a
    synced drive, or a repository already on the computer) or gives the address of the team's
    repository, which the app copies to the computer. Any folder MUST be accepted; none is refused for
    lacking a layout of the app's.
59. The agents MAY write to the team's place as a teammate would: a change for the team to review (in
    a repository, a pull request; in a synced folder, the edited file), each on the person's yes on a
    card (AH-3), or under a yes they gave for that kind of change (AH-7). The app MUST NOT require a
    folder, a file or a layout of its own there: how the team plans is the team's business. It MUST NOT
    push to the team's main line or merge its own change; the team does. A copied repository is
    brought up to date by the app regularly, only where that needs no merge. The next cycle's plan
    (rule 85) and a correction (rule 62) are two such changes. The agents' goals, assignments, phases,
    proof and the person's own records stay in the person's own place (rule 1).
60. The app MUST find which files the team plans in by what is in them (weeks or sprints, goals,
    objectives, a roadmap, next steps), not by fixed names, and ask the person once, as one ordinary
    card (AH-3), naming those files: *Your team plans in these files: … Read your week's goals from
    here?* The answer is kept as where the team plans; any other answer goes to the personal session,
    which keeps the files the person named. Every check MUST read those files again, so what a
    teammate changes there reaches the agents by the next check.
61. Every goal, phase or assignment taken from the team's files MUST say the line it was read from
    (the file, and whose or which section: *read from plan.md, Mia, week 50*), kept with it, and
    the agents' picture line SHOULD show it (rule 63).
62. When the person corrects something read from the team's files (rule 64), the agents MUST put their
    own picture right and SHOULD offer the matching change to the team's file as one card: the file,
    and the change in the file's own format. On the person's yes the agents make it as a change for the
    team to review (rule 59). Assignments read from a team's place run in the app until the person picks a
    place for each (AH-12 rule 7).

### Correcting the picture

The goals, the Roadmap and every state on them are written by the agents: they are what the sessions
understood, not what the person holds in their head (AH-0). The person's main way to steer is to say
where that picture is wrong. They say it by talking, with the goal or phase open, the way they say
everything else (AH-8 rule 12); no goal carries buttons of its own for it.
([goal's page](../mockups/goal-page-phone.svg), [correcting by talking](../mockups/goal-page-talking-phone.svg))

63. A goal's page (rule 67), and each phase on the Roadmap, MUST show one quiet line: that it is the
    agents' picture, who wrote it, and when it was last checked (*The agents' picture · written by the
    coordinator · checked 10:48 today*), or that it has not been checked yet. The app MUST NOT present
    the agents' picture as the person's own words, and MUST NOT ask the person to confirm goals or
    phases one by one: no *Looks right* or *That's not right* under a goal or a phase.
64. With a goal's page or a phase open, the talk control MUST say it is about that goal or phase (*Hold
    or tap to talk about Sign-up mails reach new users*), and what the person says goes to the
    coordinator of that goal's assignment (rule 31), with that goal or phase as what was on screen, when
    the talk started there, whatever else the person looked at while talking (AH-8 rule 15). The
    coordinator MUST take the person's words as how it really is: rewrite the goal or phase to match
    where it lives (rule 1), put right what rested on the old picture (next steps, streams, open cards,
    ending lines), and say what changed, on the goal. When it cannot tell what the person means, it asks
    one card. A correction is the person changing their own goal (rule 3), so it needs no further card
    to be agreed, and nothing asks the person to check the rewrite: if it is still wrong, they talk
    again.
65. The agents ask about a goal only when they are unsure the goal still holds, for example when the
    team's plan and the goals disagree, or a goal has lost its reason. It asks one ordinary card in Your
    turn, under that goal (*Is "Reports page loads in 2 s" still this week's goal?*), with what it saw.
    It MUST NOT raise a card asking whether all the goals are right, nor ask about a goal it has no
    doubt about. ([mock-up](../mockups/your-turn-goal-question-phone.svg))
66. Who wrote a goal or a phase MUST be kept with it: the coordinator, the person, the personal
    session or a named session. With nothing kept, the line leaves the writer out; the app never
    guesses one.

### A goal's page

67. Every goal MUST open its own page with one tap, on every screen (AH-8 rule 18). The page opens with
    the goal's slide (AH-15 rule 17), or a deliverable's with its overview slide (AH-15 rule 23), and
    shows, under it, its state and assignment and the quiet line (rule 63): what done looks like; why it
    matters this cycle; its state now as measured, and when it was checked (rule 10); the next step and
    who takes it; the streams on it, each of which opens as AH-12 rule 3 says; its open cards, each of
    which can be opened to answer it; its proof (rule 57); and where it came from (the cycle's plan,
    carried over, a phase's line or a new ask). A section the goal's files say nothing about MUST be
    left out, never filled in by the app; only a missing proof is said (*No proof yet*).
    ([phone](../mockups/goal-page-phone.svg), [desktop](../mockups/goals-view-desktop.svg))

### Hats

Within one assignment, one position, the person may play several roles: a team's product manager who
also does leadership work, an engineer who also mentors. These are hats. Assignments stay apart, one per
job or client (rules 26 to 31); hats share one.

68. An assignment MAY hold **hats**. A hat has a name, its own goals and its own sources and places, and
    shares the assignment's coordinator, its cycle and the levels above it (AH-16). A goal with no hat
    belongs to the first one.
69. The app MUST let the person narrow This week, Your turn and Why to one hat, or show all of them,
    the way the switch narrows to one assignment (rule 30).
70. Same position, same employer and the same levels above: a hat. A different client or employer, or
    a line of confidence the team itself must not cross: an assignment, however small.
71. A hat's sessions read and write its own places, and are briefed from them.
72. A hat MAY be private. What is read from a private hat's places MUST NOT go into the team's place
    (rule 59), nor into a brief, card, pull request, message or slide that reaches a session or a person
    outside that hat, nor into a deck for an audience (AH-15 rule 10). Its work runs in sessions of that
    hat only. The coordinator holding it in its own context is the person's own session, and what it
    writes out is what this rule governs.

### Rhythms: goals that come back

Some goals are not one cycle's. The books are ready for the accountant every month, the tax return is
filed every year, the newsletter goes out every week, and some levels are kept all the time or only
for a while. They are goals in the same model as the cycle's, with one more line: how often they
come back.

73. Every goal MUST have a **rhythm**: `week` (the cycle's own goal; the default, so a cycle file
    from before rhythms reads unchanged), `month`, `quarter`, `year`, `always`, `as it comes` (kept like
    `always`, for what comes up when it comes up), or `until <date>` (kept until that day, then over).
74. A goal that comes back (`week`, `month`, `quarter`, `year`) MUST say when each **round** is due
    inside its week, month, quarter or year (`due`: *Fri*, *10th*, *last*, *March*, *15 April*,
    *Q-end*); one that says nothing is due on the last day. It MAY say what each round is called
    (*{last month}'s books are ready*); else a round is called by its cycle and the goal (*December:
    the books are ready*).
75. Goals that come back, and those kept `always` or `until` a date, MUST live in one plain-text file
    beside the cycle's goals, read by every session like them (rule 1): one heading per goal, the
    same lines as a cycle's goal, plus `rhythm`, `due` and the optional lines below.
76. When the cycle that holds a round's due date has come, or the round is late, the app MUST write
    that round into the cycle's goals as an ordinary goal, linked to the goal it came from and with its
    due date, and MUST write it exactly once: it records the last round written beside the goal, and a
    cycle that already holds the round gets it no second time. From then on the coordinator checks it
    like any goal of the cycle (rules 4, 5, 10). Rounds are the app's to write, never a session's.
77. An `always` or `as it comes` goal, and an `until` goal before its day, MUST be measured at every full check in place,
    like a standing goal (rules 40, 41). An `until` goal past its day MUST NOT be shown or checked.
78. Removed in v0.47. The number is not used again.
79. A goal MAY say where it came from (`from`): `ticked` on a list of what the person wants help with,
    `said` by the person, or `carried` from a cycle before (rule 42).
80. The goals view SHOULD group goals by rhythm where it lists more than the cycle's own: *This week*,
    *Every month*, *Every quarter*, *Every year*, *All the time*, *As it comes*, *Until <date>*. A round written into
    the cycle carries its rhythm, so a cycle's row MAY say it comes back (*Every month*).

The file, as the reference app writes it (`Notes/goals/standing.md`):

```markdown
## The books are ready for the accountant
- id: books-ready
- rhythm: month
- due: 10th
- round: {last month}'s books are ready
- assignment: Own company
- from: ticked
- last_round: 2026-12

## The tax return is filed
- rhythm: year
- due: April 30
- from: said

## Make the world a better place
- rhythm: always
- from: ticked
```

and the round it writes into the week's file in the week of 10 January:

```markdown
## December's books are ready
- id: books-ready-2027-01
- rhythm: month
- due: 2027-01-10
- standing: books-ready
- assignment: Own company
- from: standing
```

### Moving without being asked

81. When no stream is working a goal's next step, the coordinator MUST brief one to take it at that
    check, without waiting for the person to name it. Only when the next step cannot be worked out from
    the goal, its why (AH-16) and the person's rulings (AH-18) does it ask the person, on a card asking
    what the next step is.
82. A stream on a goal SHOULD have its own standing loop, on the app's clock (AH-9 rules 10 and 11): take the goal's next step, record it (AH-5
    rule 8), and put a card to the person when it is blocked or its next step is unclear.

### Rounds on the Roadmap

83. Where an app shows the Roadmap (rule 55), it SHOULD mark, on each assignment's lane, the due day of
    every upcoming round of that assignment's goals that come back; a `week` goal shows as one repeating
    mark, not one per week. Each mark is named as its round is named (rule 74), and a tap opens the
    goal's page (rule 67) once the round is written into a cycle (rule 76); before that the mark says
    only what is due and when. Between rounds, a goal that comes back shows nowhere else: no list of its
    own on This week or Your turn, until its round is written into a cycle (rule 76) and shows there as
    an ordinary goal.

## Adopting AH-2

means your app keeps goals as checkable yes-or-no lines that only the person changes, judges progress
against them in production, and opens on them: each goal with its measured state, its next step and who
takes it, each opening its own page, shown as the agents' picture that the person corrects by talking
with the goal open, and asked about only when the agents are unsure.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Is a week the right cycle for every kind of work, and how do goals that span several cycles break
  down?
- When several people share a team, should each see the others' goals, and who may move a goal from
  one person to another?
- Should an assignment's phases follow the team's own phases when the team has them, and how is a
  phase that starts with a vote shown before the vote is in?
- Is a working day the right clock for handed-over work (rule 25) everywhere, or should the person set
  it per source?
- What would an invite to a team carry that pointing at the team's folder or repository does not
  (rules 58 to 62)? Should teammates share anything beyond the team's own files (who took which
  stream), and where, beyond the changes they offer the team to review (rule 59)?
- When the agents are unsure about several goals at once (rule 65), should they still ask one card per goal,
  or one card for the cycle?

## Changes

- v0.55: Your turn opens with every card whole, and *Show every card* and the assignment switch sit in
  the screen's one filter (rules 30, 47 and 50, AH-8 rule 22); a card may say which session gets the
  answer (51); what holds for the goals of a draft cycle (43 and 86); closing a cycle is one job, not a
  goal (89); a goal's page says when there is no proof yet (67); talk that starts on a goal is about
  that goal (64); what a round on the Roadmap opens (83).
- v0.54: a next step never asks the person to type, click or run something; a decision only they can
  take goes on a card with the step among its answers (rule 93).
- v0.47: a goal no longer names an app (rule 78 is gone), and the assignment switch is the app's own
  (rule 30): this spec covers this app only.
- v0.46: the agents write to the team's place the way a teammate does: changes for the team to review
  (a pull request, or the edited file in a synced folder), on the person's yes or a standing yes for
  that kind of change; never a layout of the app's own, never a push to the team's main line, never
  merging their own change (intro, rule 59); a correction is offered as such a change (62), and the next
  cycle's draft is one case of it (85), no longer the exception. Life and family stays one example of
  an assignment; rule 84 and the no-cycle exception in rule 26 are gone.
- v0.44: an assignment is any party that expects things of the person, their own life and family
  included (rules 26, 84); life may have no cycle: its goals come back or are kept, its rounds land in
  the week of their due date, and what is read for it stays out of work places like a private hat's.
- v0.43: the Roadmap marks the due day of each upcoming round of a goal that comes back, named as the
  round is, a weekly goal as one repeating mark; a tap opens the goal's page, and between rounds the
  goal shows nowhere else (rule 83, pointed to from 55); the Roadmap itself stays optional (55).
- v0.41: at each cycle's turn, every running session is put to the person once, on one card: named by
  a goal of the next cycle, given a goal of its own, or closed (rule 92).
- v0.35: *cycle* for the repeating stretch (was *period*), *phase* for a step of the roadmap (was
  *chapter*), in every rule.
- v0.34: a stream's loop is a standing loop on the app's clock (rule 82, AH-9).
- v0.32: going over to the next period (rules 85 to 91): one action in This week kicks off the team's
  own process for it, and a card comes when the next plan's draft is ready (85, 91); the draft offered as
  a change for the team to review on the herder's yes, shown in This week as one more period to step to,
  marked *draft, not yet confirmed*, and worked on, read again once confirmed (86 to 88); going over is
  itself one standing goal for the team, with one lead who makes the one draft while the others review
  it (89, 91), and each period records whether its plan is a draft (90);
  the exception in rule 59, and rule 43 points to it.
- v0.25: the Roadmap is offered under *Experimental*, not as a main screen (rule 55, AH-19).
- v0.23: a goal nobody moves gets a stream briefed at once, and a card only when its next step
  can't be worked out (rule 81); each stream runs its own loop (82).
- v0.21: one goals model (rules 73 to 80): every goal has a rhythm (week, month, quarter, year,
  always, until a date); a goal that comes back says when each round is due, and the app writes each
  round into the period's goals once, which the coordinator then checks like any goal; a goal may say
  where it came from. Standing goals point to it (rule 41).
- v0.18: hats within one assignment (rules 68 to 72); demoable means this period's scope in production,
  and only demoable is green (9, 10); an overdue check is shown, with who was to run it (11); a session on
  every goal (24); This week is the deck (54, AH-15); the view by person is optional, across hats (44).
- v0.16: the demo deck is drafted with the period's plan and comes on its card (rules 21, 42, 43);
  This week may show as the deck's status slide (54); the proof fills the goal's slide, and the app
  presents the deck, and showing to another audience is a deliverable of its own (57); a goal's page
  opens with its slide (67). The loop is in AH-15.
- v0.15: a goal may say when it is due, else the period's end (rule 2); a goal's lines are Markdown,
  shown formatted (rule 54).
- v0.14: a card shows *Open review* whenever it carries a review page, not only a draft (rule 51,
  AH-4).
- v0.11: the app makes no card out of a goal's next step; Your turn holds only cards (rules 46, 48).
  A step that needs the herder is asked by the session, on an ordinary card, only when it truly needs
  them, after doing what it can itself; shared work is *we*, and steps and cards are in plain words
  (rule 52).
- v0.10: a goal's row says it is a goal, its state and when it is due before the title, and names
  each line under it (*Now*, *Waits on*, *Next*, *Working*, *Cards*, *Proof*) at one indent, in one
  font (rule 54); a card is named by its number, never its file name (rule 56); the app makes and
  sends no proof page: the herd makes what the work needs from each goal's proof and asks first
  (rules 21, 57).
- v0.9: a goal keeps its place in its block when rewritten (rule 54); a stream on a goal's page
  opens as AH-12 rule 3 says (rule 67).
- v0.8: *Your turn* redone (rules 47 to 51): the card's question is the only loud thing; it follows
  This week's order, not most urgent first; the overview shows a small label per assignment and one
  row per goal with how many wait, and no per-assignment count or coordinator's line; *Show every
  card* sits at the bottom of the screen; no assignment picker, *Only this*, position or *Next*; a
  card shows its number and age inside its top, and no source line or footer.
- v0.7: reading the team's planning (rules 58 to 62) replaces joining a team: the team's folder or
  repository is read, never written; the files the team plans in are found by what is in them and
  confirmed on one card; each goal says the line it was read from; a correction offers the matching
  change to the team's file as a card. The first run offers it beside its question (rule 34).
- v0.7: correcting the picture (rules 63 to 66): a goal's page and each chapter say it is the herd's
  picture, who wrote it and when it was last checked; no goal or chapter carries *Looks right* or
  *That's not right*; the herder corrects one by talking with it open, which goes to its coordinator,
  who rewrites it and says what changed; the herd asks one card about a goal only when unsure. A goal's
  page (rule 67); goals shown whole in the list (rules 8, 54).
- v0.6: *Your turn*, by assignment and goal, every card whole (rules 46 to 53); This week and the
  Roadmap (54 to 56); proof (57); joining a team with no invite (58 to 62); the first view may be Your
  turn (rule 8); talk goes to the coordinator of the assignment in view (31); the personal session
  splits what was said, never the app (32); first run offers joining a team, looks at the computer
  first, and plays back on one ordinary card (34 to 36).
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
