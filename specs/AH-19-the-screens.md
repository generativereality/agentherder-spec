# AH-19 The screens

**Status:** draft · **Since:** v0.25

**Why.** The person works backwards from the demo. The main screen is the week's demo overview: the
plan, the standing goals, what is blocked, and whether each goal is demoable in production, with the
agents drafting the slides the week will fill. Everything else on the menu is in the order of the loop
around it: what waits on the person, what came of what they said, then why the work is done, then the
agents at work. These screens are the intended design, not a suggestion: they come from an app run that
way every day, where they worked.

## Rules

### The menu

1. The app MUST offer these screens, in this order, under these groups:
   - **Your week:** *This week*, *Today*, *Your turn*, *Follow-up*.
   - **Why we do it:** *Why*.
   - **Behind the scenes:** *Activity*.

   Settings sits at the bottom, out of the way. A screen still being tried (a Roadmap, say, AH-2 rule
   55) MAY be offered, under a group of its own named **Experimental**, below the others.
2. The phone and the desktop MUST show the same menu, in the same order and groups (AH-8 rule 18), and
   the talk control is on every screen (AH-8 rule 12).

### Wearing

3. When the person wears more than one hat (AH-2 rule 68), a picker headed **Wearing** MUST sit at the
   top of the menu, offering all hats or one. Picking a hat narrows *This week*, *Your turn* and *Why*
   to that hat's goals (AH-2 rule 69), and *This week* shows that hat's own deck (AH-15 rule 16). With
   one hat, no picker shows.
4. A private hat (AH-2 rule 72) MUST be marked *(private)* in the picker, and its goals and deck appear
   only on the person's own screen. Its deck reaches anyone else only by being pushed to the hat's own
   private place (AH-2 rule 71), and only after the person says yes on a card (AH-3), each time.

### Live

5. While a meeting an agent follows is in progress (AH-11), the menu MUST show it at the top as
   *● Live: <meeting>*, and opening it opens that meeting in *Today*.

### Your week

6. *This week* is the main screen: the deck's slides first, one per goal with its notes (what is true
   now, and the next step), then the week's overview (the plan, the standing goals, what is blocked, and
   what was handed over, each goal a dot in its light). *Present* runs it full screen. It is the cycle's demo deck
   (AH-2 rule 54, AH-15 rules 12, 16 and 17).
7. *Today* shows today's meetings and what is due today.
8. *Your turn* shows the cards waiting on the person, in *This week*'s order (AH-2 rules 46 to 53).
9. *Follow-up* is one list, in the order things happened, of everything the person said or answered
   (AH-5 rules 6 and 8) and everything that came in for them from other people: a message, a mail, a
   mention the agents read (AH-11 rule 19). Each shows what came of it, until every one has an action.
   The phone's Follow-up is the same list (rule 2).

### Why we do it

10. *Why* is the tree from the company's goals down to the cycle's goals, their cards and the sessions
    on them (AH-16).

### Behind the scenes

11. *Activity* shows every session at a glance (AH-1 rules 13 to 15). What came in is in *Follow-up*
    (rule 9), not here.

### Inside another app

12. An app that carries the person's work among other things (a host app: a household app with a
    *Your work* part, say) MAY replace the assignment switch (AH-2 rule 30) with its own navigation,
    such as a sidebar or a phone menu, when that navigation offers *All* and each assignment, with the
    assignment's light and how many cards wait on the person for it.
13. Inside one assignment, a host app MAY show these screens as tabs across the top instead of a menu,
    in the order of rule 1, with *Present* on *This week*. The hats picker (rule 3) then MAY sit at the
    top right, and shows only when that assignment has more than one hat. Everything else here holds:
    the same screens on the phone and the desktop (rule 2), the talk control on every screen, and what
    the person says going to the coordinator of the assignment in view (AH-2 rule 31).

## Adopting AH-19

means your app is laid out around the week's demo: the deck first, then today, what waits on the
person and what came of what they said; why the work is done and the agents at work after that; anything
still being tried kept apart until it is useful.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When should a screen leave *Experimental*, and who says it has?

## Changes

- v0.48: This week shows the slides first, the overview after them (rule 6, AH-15 rule 17).
- v0.45: inside another app (rules 12 and 13): a host app may replace the assignment switch with its
  own navigation, and show the screens as tabs inside an assignment.
- v0.42: Follow-up is one list in time order of what the person said and what came in for them from
  other people (rule 9); Activity is sessions only (11).
- v0.25: first draft, the screens of an app run this way every day, written in as the intended design.
