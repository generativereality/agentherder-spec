# AH-15 The demo

**Status:** draft · **Since:** v0.16

**Why.** A goal is only done when it can be shown in production (AH-2 rule 4). A herd that first asks
how its goals will be shown at the end of the period finds the vague ones on the first day, not the
last. It gives the coordinator one target for the whole period: every goal's slide full of real proof.
The end of the period then becomes presenting what is already there, not a morning of preparing it.

The deck is not a report made from the goals. It is how the goals' state is shown, so the herd's core
loop runs through the goals and the deck together: a goal and its slide change as one. It has a
chapter of its own so it can be read and adopted as one piece; every goal rule in AH-2 still holds.

## The period is one loop

1. **Plan.** The period's goals are drafted as the demo that will end it: a status slide with every
   goal, and one slide per goal saying what will be shown, with an empty frame for the proof.
2. **Work.** Every check fills the frames with proof as goals land. The empty frames are the gaps,
   and the coordinator works them until every goal can be shown.
3. **Demo.** The herder presents the deck from the app. Its state is minutes old.
4. **Next plan.** What didn't land carries its slide into the next period's deck, or is dropped with
   its reason.

## Words

- **Demo deck:** the state of the period's goals, shown as slides: one status slide, then one slide
  per goal.
- **Status slide:** every goal of the period with its light and one line, on one slide. It is This
  week (AH-2 rule 54) shown as a slide.
- **Proof frame:** the part of a goal's slide that holds its proof: empty, shown on a test system, or
  shown in production.

## Rules

### Drafting the deck

1. When a period's goals are drafted (AH-2 rule 42), the coordinator MUST have the period's demo deck
   drafted in the same pass, by itself or by a session it briefs for the deck (rule 7): the status
   slide, then one slide per goal in This week's order (AH-2 rule 54).
2. A goal's slide MUST hold the goal's title as it will read when done; in a few words, what will be
   shown (which screen, which number, which flow); where it will be shown (production, unless the goal
   says otherwise); and its proof frame, empty until there is proof.
3. A goal whose slide cannot say what will be shown is not checkable yet (AH-2 rule 2). Before the
   period starts, the coordinator MUST ask one card about it, never leave the slide vague.
4. The deck MUST come to the herder on the plan card (AH-2 rule 43), as part of the plan: *Use this
   plan and this demo for the next period?*

### The deck is the goals

5. A goal's slide shows that goal. When the goal changes, the coordinator MUST have its slide changed
   before the check ends, and the herder corrects a slide the way they correct a goal: by talking
   with it open (AH-2 rule 64).
6. The status slide MUST show every goal of the period with its light and one line, grouped: the goals
   of the period's plan, the goals that wait on something outside (AH-2 rule 45), then the work handed
   to the herder during the period (AH-2 rule 14). Standing goals (AH-2 rule 40) sit with the plan's
   goals.
7. A session writes the slides: the coordinator, or a session that writes decks, briefed and
   coordinated by the coordinator like any other stream (AH-6). That session never takes its work
   from the herder directly; what the herder says about the deck goes to the coordinator (AH-5
   rule 1). The app shows the slides the session wrote, and keeps each beside its goal.
8. The goals view MUST be able to show the deck: the status slide as its overview, and each goal's
   slide at the top of the goal's page (AH-2 rule 67), with the working parts (streams, cards, the next
   step) below it, never on the slide.

### Filling it

9. A proof frame MUST be one of: *empty*; *shown on a test system*, which names the system; or *shown
   in production*. Only proof shown in production makes the goal *landed* (AH-2 rule 57). A filled
   frame MUST say where and when its proof was taken.
10. At every check (AH-10) the coordinator MUST compare each slide with what is real and have its
    frame filled or updated. A slide still empty, with no stream on its goal that day and no card waiting,
    is a gap (AH-2 rule 24).
11. The herd MUST keep off every slide what the herder has said must not be shown to the audience (for
    example prices, customer figures or personal data), and SHOULD use made-up data in a screenshot
    where real data would show it.

### Presenting it

12. The app MUST be able to present the deck full screen, in order, from the goals view on the
    desktop. A slide MUST NOT show cards, sessions, who takes a step or why a stream is stuck (AH-2
    rule 57). A goal that didn't land shows as carried, or as having no proof yet.
13. In the hour before the demo, the coordinator MUST run one check that measures every goal again
    and has every light and every frame updated (AH-10 rule 27). A slide MUST NOT show a state older than
    that check.
14. The herder's rulings on the deck (its order, its groups, what a slide shows or must not show) MUST
    be kept where the herd reads them, and applied to every later deck.

### After the demo

15. The deck MUST be kept as the period's record, as it was presented.
16. A goal that didn't land MUST carry its slide into the next period's deck, marked as carried, or be
    dropped with its reason (AH-2 rule 22).
17. A deck for another audience (a client, the whole company, a recording) is ordinary work: a session
    makes it from the period's deck and asks the herder before it goes to anyone. The app sends no deck
    to anyone.

## Adopting AH-15

means your herd drafts the period's demo before the work starts, through its coordinator, your app
shows the goals as that deck and presents it, every check fills the deck with proof as goals land, and what didn't land carries on.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- How should a slide show work that is a video, a sound or a running app?
- When a team holds one shared demo, how do several herders' decks become one?
- Should a goal's slide be able to show a before and an after, for work that changes something already
  in production?

## Changes

- v0.16: first draft: the period as one loop that starts with its demo (rules 1 to 4); the deck is the
  goals, written by a session the coordinator briefs and shown by the app (5 to 8); filling it at every check (9 to 11); presenting it from the app
  (12 to 14); after the demo (15 to 17).
