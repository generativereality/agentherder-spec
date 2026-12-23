# AH-9 Nightly runs

**Status:** draft · **Since:** v0.1

**Why.** Agents can work while the person sleeps, and the morning should start with decisions, not with
finding out what happened.

## What a nightly run is

A session started at a set time with a written instruction and a scope, without the person present.

## Rules

1. Each scheduled run MUST have a written instruction (what to do and why) and a scope (which
   repos, streams or sources it may touch).
2. A run MUST NOT go beyond the standing approvals in force (AH-7). Anything that needs a yes becomes a
   card (AH-3) and waits for the morning.
3. A run that fails or is stopped MUST say so on the morning report, with why. A missing report is
   itself reported.
4. Each night's runs MUST end in one morning report: what was done and checked, the cards waiting, and
   anything that failed. It SHOULD be readable in a minute.
5. A nightly run MUST NOT notify the person overnight, except for something the person has said should
   wake them.
6. The person MUST be able to see every scheduled run, change its instruction or time, and turn it
   off.
7. Besides the nightly runs, a session MAY set a run for itself at a set time: a check the day after a
   deploy, a follow-up on a date it promised. Such a run keeps rules 1 to 5 and MUST appear among the
   person's scheduled runs (rule 6).
8. A schedule MUST outlive the session that set it, or the app MUST show it as gone the moment that
   session stops, restarts or is moved. A run that silently stopped firing looks exactly like a quiet
   night.
9. The instruction a scheduled run follows SHOULD be kept apart from its time, so the person or a
   session can change what the run does without setting the schedule again.

### Standing loops

A **standing loop** is work a session does again and again to hold a standing goal (AH-2 rule 40): the
coordinator's check, a stream taking its goal's next step, pacing on quota. The app holds the loops and
their clock, and the sessions do the work. Sessions that each keep a clock of their own spend quota
looking for things that have not happened, and stop without a word when a session moves.

10. The app MUST hold every standing loop, written down where it survives any session: its name, the
    session that does its work, the standing goal it holds, when it runs, which events wake it (rule
    12), its instruction or where that is (rule 9), and its last and next run. A standing loop keeps
    rules 1 to 9 like any scheduled run.
11. The clock MUST be the app's. At a loop's time the app sends its session one short line, the loop's
    name and where its instruction is, and the session does the work. A session at work still gets the
    line: it waits, queued, until the turn ends, so it never interrupts the work (AH-10 rule 10). At most
    one line waits per loop; a loop that is behind adds nothing more. Only text typed in the session's
    box, by the person or anyone, holds a line back, and it is tried again at the loop's next time. A
    session MUST NOT keep a clock of its own for a standing loop; a short watch inside one task stays
    its own (rule 7). A loop that reaches people keeps the person's quiet hours (AH-10 rule 15).
12. Events MUST be forwarded, not polled. The app watches, with no model in the watching, for the events
    a loop waits on, and when one happens sends one line to that loop's session, the coordinator's
    unless the loop names another. It MUST watch what it sees itself: the person's answers and talk
    (AH-5, AH-8), a session stopping, starting or moving, a file arriving in a folder the person named
    (AH-11 rule 14), and a plan's use crossing the person's warning share (AH-17 rule 3). It MAY watch
    what it is given access to, such as a pull request or issue changing, new mail or chat addressed to
    the person, or a meeting starting (AH-11). A watcher only notices and forwards: it never decides,
    answers, or sends anything beyond the agents.
13. These loops MUST be held by every app that adopts this spec, each for the goals and assignments it
    serves: the coordinator's check, started by the app itself (AH-10 rule 13), each goal's stream (AH-2 rule 82), going over to the next
    cycle (AH-2 rule 89), pacing on quota (AH-17), and following meetings (AH-11 rules 20 to 30). A
    team MAY add loops of its own for its own work, in its team files (AH-20 rule 3), with the same
    structure, clock and view; the spec does not name them.
14. The coordinator MUST make sure every loop is set up and running: each check reads every loop's last
    run (AH-10 rule 28), and a loop that missed its run, or has no session, is put right or comes to the
    person as a card (AH-3).
15. A loop MUST show as gone the moment its session stops, restarts or moves, until it has a session
    again (rule 8).
16. A loop whose line is not taken up within three of its times, or within an hour, whichever comes
    first, is **stuck**. The app MUST show it as stuck, with its session and since when (AH-1 rule 18),
    and send the coordinator an event (rule 12), which wakes the session, briefs another, or puts a card
    to the person (rule 14).

## Adopting AH-9

means your app's unattended runs stay within their instruction and the standing approvals, turn
decisions into cards, and report once in the morning.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should this spec become *Scheduled runs*, now that runs are not only nightly?
- What counts as urgent enough to wake the person (rule 5), and who sets it?

## Changes

- v0.54: the coordinator's check is started by the app itself (rule 13, AH-10 rule 13).
- v0.34: standing loops (rules 10 to 16): the app holds every loop and its clock and sends the
  session one line at its time, queued while it is at work, one waiting per loop; a loop not taken up
  within three of its times or an hour is stuck, shown and handed to the coordinator (16); events are forwarded by watchers with no model in them, not polled; the
  loops every app holds, and a team's own; the coordinator makes sure each ran; a loop without a
  session shows as gone.
- v0.5: a schedule outlives its session or shows as gone (rule 8); a run's instruction is kept apart
  from its time (rule 9).
- v0.2: runs a session sets for itself at a set time (rule 7); open questions.
- v0.1: first draft.
