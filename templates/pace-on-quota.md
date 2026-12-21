# Template: pace itself on quota

Follows AH-17 and AH-9 rules 10 to 16.

## Starts when

A plan's use climbs toward a limit, or crosses the herder's warning share (AH-17 rule 3); and whenever
a session moves to another plan.

## Steps

1. **Know each plan's use and reset time.** Where a reset time cannot be read, say so instead of guessing
   it (AH-17 rule 1).
2. **Warn the herder while there is still a choice**: the reset time, and when at the current rate the
   limit will be reached. Make it a card only when there is a choice to make (AH-17 rules 3 and 15).
   When every plan is near its limit, say nothing can be moved, with the earliest reset (rule 4).
3. **Make sessions smaller.** Compact idle sessions whose context is high, largest first, each after a
   handoff (AH-17 rules 5 and 7, and *keep what it learned*).
4. **Move work.** Where there is more than one plan, move idle sessions off a plan near its long
   window's limit, one at a time, keeping what was typed and not sent (AH-17 rule 6). A moved session
   keeps its loops (rule 14).
5. **Slow the loops.** Offer on one card to thin the standing loops: fewer runs by day, none at night or
   at weekends except a run a goal needs then. The app thins them and restores them when the window
   resets or the herder says so (AH-17 rules 12 and 13).
6. **Offer to suspend sessions whose schedules spend use without serving a current goal**, as one card
   (AH-17 rule 9).
7. **Lose nothing at a limit.** A message answered with a usage-limit notice was not delivered: show it
   as queued and send it again after the reset (AH-17 rule 10).

## Never

- Answer a consent prompt for the herder: moving a session's history to another account is the
  herder's own keystroke or a card (AH-17 rule 8).
- Compact a session that is mid-step, has text typed and not sent, or is suspended (AH-17 rule 5).
- Let a limit be reached with no warning first (AH-17 rule 15).
- Keep a clock of its own for a loop: the app holds the loops (AH-9 rules 10 and 11).

## The team's own file

The plans and accounts the team's sessions run on, the warning share the herder set for each, and any
hours the team wants left free of loops.

## Done when

No plan reaches a limit unwarned, and every message refused at a limit is delivered after the reset.
