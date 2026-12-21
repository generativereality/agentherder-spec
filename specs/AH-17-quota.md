# AH-17 Quota

**Status:** draft · **Since:** v0.20

**Why.** Every session runs on a plan, and a plan has limits: so much use in a short window of
hours, so much in a longer window of days. A person with one plan meets them less often than one with
several, but both meet them, and when one is reached every session on that plan stops at once, often in
the middle of the work that mattered that day. The person can still choose: wait for the reset, move
work to another plan, make sessions smaller, or put some to sleep. Only if they know in time, and know
when the window resets.

## Words

- **Plan:** what a session's use is counted against: a subscription or an account. A person may have
  one or several.
- **Window:** a cycle a plan's use is counted over, short (hours) or long (days), each with its own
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

3. The app MUST warn the person before a plan reaches a limit, early enough to act on: at the share of
   a window the person set for that plan (about seventy per cent until they set one), or sooner when use
   climbs fast. The person MUST be able to set that share for each plan and window. The warning MUST say the reset time and
   when, at the current rate, the limit will be reached, so the person can choose between waiting and
   moving work. A warning is a card (AH-8 rule 3) only when there is a choice to make.
4. When every plan is near its limit, the app MUST say that nothing can be moved, with the earliest
   reset.

### What it may do by itself

5. The app SHOULD compact idle sessions whose context is high, largest first, as soon as a plan's use
   starts to climb, each after a handoff. It MUST NOT compact a session that is mid-step, has text typed
   and not sent, or is suspended (AH-1 rule 13), and MUST leave the coordinator to compact on the
   person's word. A session that fails to compact twice MUST be reported, not tried a third time.
6. Where the person has more than one plan, the app SHOULD move idle sessions off a plan near its long
   window's limit, one at a time: keeping text typed and not sent, keeping the sessions' order, and
   checking that the session really runs on the new plan once moved.
7. The app MAY run the handoff by itself every time a session compacts, whoever started it.

### What it asks

8. The app MUST NOT answer a consent prompt for the person: moving a session's history to another
   account, or trusting a folder a session has not run in before, is the person's own keystroke or a
   card. One card MAY cover several moves of the same kind.
9. The app SHOULD offer, as one card listing them, to suspend sessions whose schedules keep spending
   use without serving a current goal (AH-16).

### Nothing lost at a limit

10. A message to a session that answers with a usage-limit notice instead of acting on it MUST be
    treated as not delivered, shown as such (AH-1 rule 13, *queued*), and sent again after the reset.
11. Whatever watches the plans runs on a plan too. It MUST run where its own use is safe, or the person
    MUST be told plainly that it has stopped.

### Pacing the loops

12. A standing loop (AH-9 rule 10) SHOULD run only as often as what it watches changes, and wait on a
    forwarded event rather than run on the clock wherever the app can forward one (AH-9 rule 12).
13. When a plan will run short before its long window resets, the app MUST offer, as one card (AH-3),
    to thin the loops: fewer runs in working hours, and none at night or at weekends, except a run a goal
    needs in that time, which is kept and named. The app holds the loops (AH-9 rule 10), so it thins
    them itself and restores them when the window resets or the person says so.
14. A session moved to another plan (rule 6) MUST keep its loops: the app sends their runs to it once it
    runs on the new plan.
15. The person MUST hear that a plan will run short while there is still a choice (rule 3), never only
    once it has: a limit reached without a warning first is a fault the app reports.

### Several apps on one computer

16. Where several apps run sessions for the same person in the same place (a shared folder, say), each
    app's Quota and its notice of paused work MUST show that app's own work only: the sessions it
    started, the assignments and coordinators it keeps, and the tabs it herds. Another app's work MUST
    NOT be listed, counted as running, or offered to be moved there. A move or *continue on another
    plan* pressed in an app MUST move that app's work only.
17. A host app (AH-19 rule 12) MAY see every app's work there. It MUST group it by app, under each
    app's name, and its moves MUST be able to act on one app's work, on any part of it, or on all of it.
    Each move MUST be carried out by the app whose work it is, so a session is never moved by an app that
    did not start it.
18. A plan is shared by every app whose work runs on it, so its use and reset time (rule 1) are the
    plan's whole use, never one app's part of it. When a plan is near or at its limit mostly from another
    app's work, the app MUST say so once, beside that plan, and name the app: *sam: 100% this week (most of
    it Revenue Magnet's work)*. It MUST NOT be said where no one app's work is most of the use.
19. The phone MUST show the same split: each app's phone shows its own work and its own pause, the
    host app's every app's. Where one app writes these for the phone on behalf of the others, it MUST
    write each app's apart, so no app's phone shows another app's work.

## Adopting AH-17

means the person sees each plan's use and reset time, is warned while there is still time to choose,
and loses no message to a limit.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- What can a handoff before compacting make a session do, and should it replace a watcher that sends
  compact on its own?

## Changes

- v0.47: several apps on one computer (rules 16 to 19): each app's Quota and paused notice show its own
  work and its moves move only its own; a host app sees every app's, grouped by app, and each move is
  made by the app whose work it is; a shared plan's fullness is said once, naming the app whose work
  fills it; the phone splits the same way.
- v0.34: pacing the loops (rules 12 to 15): each loop as often as what it watches changes, on events
  where it can; the app thins its loops on a card when a plan will run short, none at night or at
  weekends, and restores them; a moved session keeps its loops; a limit reached without a warning first is a fault.
- v0.20: first draft; the warning's share is the herder's to set per plan (rule 3), from a herd that ran several plans for a week and hit a short window's limit with
  every session paused.
