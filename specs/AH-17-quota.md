# AH-17 Quota

**Status:** draft · **Since:** v0.20

**Why.** Every session runs on a plan, and a plan has limits: so much use in a short window of
hours, so much in a longer window of days. A herder with one plan meets them less often than one with
several, but both meet them, and when one is reached every session on that plan stops at once, often in
the middle of the work that mattered that day. The herder can still choose: wait for the reset, move
work to another plan, make sessions smaller, or put some to sleep. Only if they know in time, and know
when the window resets.

## Words

- **Plan:** what a session's use is counted against: a subscription or an account. A herder may have
  one or several.
- **Window:** a period a plan's use is counted over, short (hours) or long (days), each with its own
  limit and its own reset time.
- **Use:** how much of a window's limit is spent, as a share.
- **Compacting:** a session replacing its long history with a summary, so each step costs less.
- **Handoff:** a session writing down what it holds before it compacts, so nothing it needs is lost.

## Rules

### Seeing it

1. The app MUST read each plan's use in each of its windows, and the time each window resets. Where the
   reset time cannot be read, it MUST say so, not guess it as fact.
2. Activity (AH-1 rule 13) MUST show, for each session, the plan it runs on; and, once for all sessions, each
   plan's use per window with its reset time.

### Warning in time

3. The app MUST warn the herder before a plan reaches a limit, early enough to act on: at the share of
   a window the herder set for that plan (about seventy per cent until they set one), or sooner when use
   climbs fast. The herder MUST be able to set that share for each plan and window. The warning MUST say the reset time and
   when, at the current rate, the limit will be reached, so the herder can choose between waiting and
   moving work. A warning is a card (AH-8 rule 3) only when there is a choice to make.
4. When every plan is near its limit, the app MUST say that nothing can be moved, with the earliest
   reset.

### What it may do by itself

5. The app SHOULD compact idle sessions whose context is high, largest first, as soon as a plan's use
   starts to climb, each after a handoff. It MUST NOT compact a session that is mid-step, has text typed
   and not sent, or is suspended (AH-1 rule 13), and MUST leave the coordinator to compact on the
   herder's word. A session that fails to compact twice MUST be reported, not tried a third time.
6. Where the herder has more than one plan, the app SHOULD move idle sessions off a plan near its long
   window's limit, one at a time: keeping text typed and not sent, keeping the sessions' order, and
   checking that the session really runs on the new plan once moved.
7. The app MAY run the handoff by itself every time a session compacts, whoever started it.

### What it asks

8. The app MUST NOT answer a consent prompt for the herder: moving a session's history to another
   account, or trusting a folder a session has not run in before, is the herder's own keystroke or a
   card. One card MAY cover several moves of the same kind.
9. The app SHOULD offer, as one card listing them, to suspend sessions whose schedules keep spending
   use without serving a current goal (AH-16).

### Nothing lost at a limit

10. A message to a session that answers with a usage-limit notice instead of acting on it MUST be
    treated as not delivered, shown as such (AH-1 rule 13, *queued*), and sent again after the reset.
11. Whatever watches the plans runs on a plan too. It MUST run where its own use is safe, or the herder
    MUST be told plainly that it has stopped.

### Pacing the loops

12. A loop a session runs on a clock (AH-2 rule 82, AH-9 rule 7) SHOULD run only as often as what it
    watches changes, not on one rate for every loop.
13. When a plan will run short before its long window resets, the app MUST offer, as one card (AH-3),
    to thin the loops: fewer runs in working hours, and none at night or at weekends, except a run a goal
    needs in that time, which is kept and named. Before a loop is thinned, its schedule MUST be written
    down where it survives the session moving, and it MUST be restored from there when the window resets
    or the herder says so.
14. A session moved to another plan (rule 6) MUST keep its loops: they are written down before the move
    and set again once it runs on the new plan.
15. The herder MUST hear that a plan will run short while there is still a choice (rule 3), never only
    once it has: a limit reached without a warning first is a fault the app reports.

## Adopting AH-17

means the herder sees each plan's use and reset time, is warned while there is still time to choose,
and loses no message to a limit.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- What can a handoff before compacting make a session do, and should it replace a watcher that sends
  compact on its own?

## Changes

- v0.34: pacing the loops (rules 12 to 15): each loop as often as what it watches changes; loops
  thinned on a card when a plan will run short, none at night or at weekends, written down and restored;
  a moved session keeps its loops; a limit reached without a warning first is a fault.
- v0.20: first draft; the warning's share is the herder's to set per plan (rule 3), from a herd that ran several plans for a week and hit a short window's limit with
  every session paused.
