# AH-15 The demo, and every deliverable

**Status:** draft · **Since:** v0.16

**Why.** Whenever something has to be shown by a deadline, it goes best the same way: first say what
will be shown at the end, then work until each part of it can be shown for real, check it just before,
and show it. The cycle's demo works like this, and so do a sales meeting, a client meeting, a meeting
with colleagues, a set of slides or material sent to someone. Agents that first ask how the result will
be shown find the vague parts on the first day, not the last, and the deadline becomes showing what is
already there, not a morning of preparing it.

This chapter specifies that loop once (rules 1 to 13). Its main application is the cycle's demo, which
drives every session through every cycle (rules 14 to 20). The person can also start it for any meeting
or deliverable of their own (rules 21 to 25). Every goal rule in AH-2 still holds.

## The loop

1. **Draft.** Before the work starts, the deliverable is drafted as what will be shown: an overview
   slide, and one slide per goal saying what will be shown, with an empty frame for the proof.
2. **Fill.** Every check fills the frames with proof as goals land. The empty frames are the gaps, and
   the coordinator works them until every goal can be shown.
3. **Show.** At the deadline the person presents the deck from the app, or the material made from it
   is sent once the person says yes. Its state is minutes old.
4. **Carry.** What didn't land carries its slide on, or is dropped with its reason.

## Words

- **Deliverable:** something to be shown or sent to an audience by a deadline: the cycle's demo, a
  meeting, slides, a document or other material sent.
- **Deck:** a deliverable's state, as slides: one overview slide, then one slide per goal of the
  deliverable. For material that is sent, the deck is its outline; for a meeting without slides, its
  agenda.
- **Overview slide:** a list of the deliverable's goals, each its light and its name, on one slide. For the
  cycle's demo it is the **status slide**: This week (AH-2 rule 54) shown as a slide.
- **Proof frame:** the part of a goal's slide that holds its proof: empty, shown on a test system, or
  shown in production.
- **Demo deck:** the deck of the cycle's demo, the main application of this loop.

## Rules

### Every deliverable

1. A deliverable MUST say who it is for, when it is shown or sent (its deadline), whether it is
   presented or sent, and its goals: what the audience should see, decide or take away. Each goal of a
   deliverable is a goal (AH-2) due at the deadline.
2. Before work starts on a deliverable, its deck MUST be drafted: the overview slide, then one slide per
   goal. A goal's slide MUST hold the goal's title as it will read when done; in a few words, what will
   be shown (which screen, which number, which flow, which answer is wanted); where it will be shown
   (production, unless the goal says otherwise); and its proof frame, empty until there is proof.
3. A goal whose slide cannot say what will be shown is not checkable yet (AH-2 rule 2). The question
   about it MUST be asked on the card that brings the deck, under that goal, never on a card of its own
   and never left vague.
4. The deck MUST come to the person on one card: *Use this deck for* the deliverable? A change is said
   on that card (AH-2 rule 43).
5. A session writes the slides: the coordinator, or a session that writes decks, briefed and coordinated
   by the coordinator like any other stream (AH-6). That session never takes its work from the person
   directly; what the person says about a deck goes to the coordinator (AH-5 rule 1). Each goal's slide MUST be
   made for that goal: a screenshot, a before and after, a chart, an infographic, a diagram, a few large words,
   or whatever shows it best to the audience. An app or a skill MUST NOT press every goal into one form; the
   deck is kept one family by its type and colours.
6. A deck MUST be kept as one Markdown file per slide in a folder of its own: `00-overview.md`, then one
   file per goal named after it, in the deck's order. A proof is an image or a link in the goal's file,
   with where and when it was taken. Nothing on a slide is live. The goal's file is the slide's record;
   the slide itself SHOULD be made as a web page of its own beside it, with the same name. Until it is
   made the app MAY draw the record in a plain form. Either way the app MUST draw each slide once, as a
   picture of one shape (16:9), and show that same picture everywhere the slide appears: on every device,
   in every size and when presenting. A slide is never laid out again for a screen, so it looks the same
   on all of them. A goal or a link on a slide still opens when it is clicked on the desktop, and the
   slide's words are the picture's description for a screen reader. A slide made with movement shows its
   finished state.
7. A goal's slide shows that goal. When the goal changes, the coordinator MUST have its slide changed
   before the check ends, and the person corrects a slide the way they correct a goal: by talking with
   it open (AH-2 rule 64).

### Filling it

8. A proof frame MUST be one of: *empty*; *shown on a test system*, which names the system; or *shown
   in production*. Only proof shown in production makes the goal *landed* (AH-2 rule 57). A filled
   frame MUST say where and when its proof was taken.
9. Until the deadline, every check (AH-10) MUST compare each slide with what is real and have its frame
   filled or updated. A slide still empty, with no stream on its goal that day and no card waiting, is a
   gap (AH-2 rule 24).
10. The agents MUST keep off every slide what the person has said must not be shown to the audience (for
    example prices, customer figures or personal data), and SHOULD use made-up data in a screenshot
    where real data would show it.

### Showing it

11. In the hour before the deadline, the coordinator MUST run one check that measures every goal of the
    deliverable again and has every light and every frame updated (AH-10 rule 27). A slide MUST NOT
    show a state older than that check.
12. A deck that is presented: the app MUST be able to present it full screen, in order, from the
    desktop, and SHOULD from the phone (rule 18). Presenting MUST keep the talk control and any
    recording going (AH-8 rule 12), so the person can talk about a slide while showing it. A slide MUST
    NOT show cards, sessions, who takes a step or why a stream is stuck (AH-2 rule 57). A goal that
    didn't land shows as carried, or as having no proof yet. A deliverable that is sent: a session makes
    the material from the deck (a document, a PDF, a mail) as ordinary work and asks the person before
    it goes to anyone. The app sends nothing to anyone.
13. After the deadline the deck MUST be kept as the deliverable's record, as it was shown or sent. The
    person's rulings on a deck (its order, its groups, what a slide shows or must not show) MUST be kept
    as rulings (AH-18), and applied to every later deck of the same kind.

### The cycle's demo

14. Every cycle ends with its demo, a deliverable whose goals are the cycle's goals and whose audience
    is the person and whoever they show it to. Its deadline is the cycle's end, unless the plan card
    names a time or the team's planning the agents read gives one (AH-2 rules 20 to 22).
15. When a cycle's goals are drafted (AH-2 rule 42), the coordinator MUST have the cycle's demo deck
    drafted in the same pass (rule 2), and the deck MUST come on the plan card (AH-2 rule 43): *Use this
    plan and this demo for the next cycle?* A goal whose slide is vague is asked there, under the goal
    (rule 3).
16. Each assignment has its own demo deck, drafted and filled by its coordinator, kept beside the cycle's
    goals of that assignment. Its status slide MUST be only a list: every goal of the cycle, the standing
    goals (AH-2 rule 40) with them, each its light in colour and then its name, in two or three columns,
    in letters that read at a phone's width, in This week's order (AH-2 rule 54). It MUST NOT show
    pictures, numbers of a goal or a second line under a name: those are the goal's own slide. A goal held
    up outside is marked on its own row in This week (AH-2 rule 45), and never shown as *blocked* while
    someone chases it. A slide of every assignment's goals MAY name the assignments over their goals.
17. The goals view (*This week*) MUST be the demo deck: the status slide is the screen, and below it each
    goal's slide in order, to scroll through. Selecting a goal on the status slide goes to its slide.
    Under each slide, as a presenter's notes, are what to say about it (the slide's own notes) and the
    working parts: the fact now, the next step and who
    takes it, what it waits on, the sessions on it, its open cards (answerable there, as in Your turn),
    and when it was last checked and by whom. They are never on the slide. The talk control talks about
    the slide on screen. A goal's page (AH-2 rule 67) opens with the same slide. ([desktop](../mockups/demo-status-slide-desktop.svg),
    [goal's page, phone](../mockups/goal-page-phone.svg))
18. The phone MUST show the same deck (AH-8 rule 18): the status slide as This week's overview and each
    goal's slide small at the top of its page. Turning the phone sideways SHOULD present the slides full
    screen (rule 12), and turning it back ends it.
19. Every check through the cycle fills the demo deck (rule 9; AH-10 rule 27).
20. A goal that didn't land MUST carry its slide into the next cycle's deck, marked as carried, or be
    dropped with its reason (AH-2 rule 22).
26. The app MUST name, at every check (AH-10) and on its own clock between checks, each cycle of an
    assignment, the current one and the next, whose goals have no drafted deck, and each goal of a
    cycle's plan that has no slide, and tell the session that drafted those goals, once, so the deck is
    drafted in the same pass as the goals (rule 15). A standing goal (AH-2 rule 40) needs no slide of its
    own: it shows on the status slide (rule 16).
27. When the person asks for the cycle's slides, or to update them, without naming other slides, they
    mean the cycle's demo deck: it never starts a separate deliverable (rule 21). That deck's first
    version exists from the day the goals do, and it is what the work aims at all through the cycle.

### A meeting, slides, or anything else to show

21. The person MAY start the loop for any deliverable by saying so, wherever they talk to the agents:
    *prepare the client meeting on Thursday*, *slides for the board*, *the summary we send the client on
    Friday*. The agents MUST NOT start one on their own; they MAY suggest one on a card they are already asking,
    never on a card of their own.
22. The deliverable MUST come back on one card with its deck drafted (rules 2 to 4), asking only what
    the person's words leave open: who it is for, the deadline, and what the audience should see, decide
    or take away.
23. Once used, the deliverable shows in the goals view of its assignment as one goal, due at its
    deadline (AH-2 rule 2), whose page opens with its overview slide. Its own goals are on its slides;
    they get streams, cards and gaps like any goal, and are not added to the cycle's demo.
24. A deliverable's deck MAY take slides and proof from the cycle's demo deck: a client meeting that
    shows what landed this week points to those slides and does not copy them. What a slide must not show
    to this audience (rule 10) is decided for this deck.
25. For a meeting, the deck is what the person brings: what to show, what to say and the answer wanted,
    one slide per goal of the meeting. What the meeting decided comes back in through its transcript
    (AH-11 rule 7) and moves the goals like any other source.

## Adopting AH-15

means your agents prepare anything you show the same way: before the work starts it drafts what will be
shown, through its coordinator; every check fills it with proof as goals land; your app shows it and
presents it; what didn't land carries on. It runs every cycle as the demo, and on any meeting, slides
or material you ask it to prepare.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- How should a slide show work that is a video, a sound or a running app?
- When a team holds one shared demo, how do several people's decks become one?
- Should a goal's slide be able to show a before and an after, for work that changes something already
  in production?
- Should the app present a deck for a meeting held on a call by sharing one window, or only full screen?

## Changes

- v0.57: each goal's slide is made for that goal, never pressed into one form (rule 5), as a page beside
  the goal's file, which is its record (rule 6); the status slide is only a list of the goals' names and
  lights, with no groups, pictures or second lines (rule 16).
- v0.55: a slide may be made as a web page before it is drawn as a picture (rule 6); the status slide
  may show each goal's proof small (16); turning the phone sideways presents the slides (12 and 18).
- v0.53: the app names a cycle whose goals have no deck, or a plan goal with no slide, and tells
  whoever drafted them (26); asking for the cycle's slides means its demo deck, never a separate one (27).
- v0.50: a slide is drawn once, as a picture, and is the same picture on every device (rule 6).
- v0.23: the herder's rulings on a deck are kept as rulings (rule 13, AH-18).
- v0.18: This week is the deck, its slides scrolled with presenter's notes under each (rule 17);
  the status slide's groups are the plan, standing, blocked and handed, with no group for waiting
  outside (16); presenting keeps the talk control (12).
- v0.16: first draft: one loop for anything shown by a deadline (rules 1 to 13): drafted first, one
  Markdown file per slide, the vague goal asked on the card that brings the deck, filled at every check,
  checked in the hour before, presented or sent; its main application, the period's demo, one deck per
  assignment, its deadline the period's end unless the plan names a time, shown on the phone too (14 to
  20); and any meeting, slides or material the herder asks for (21 to 25).
