# AH-1 Your agents

**Status:** draft · **Since:** v0.1

**Why.** Past a handful of sessions, a herder who goes from one session to the next, reading and
nudging each one, becomes the slowest part of the system: the work moves only as fast as they go
round. A herder looks at all of their agents at once and decides; the moving along is done by something else.

## The parts

- **Work streams.** Each stream has one goal it serves (AH-2), or is marked as upkeep. One session
  carries it at a time, in its own copy of the files, so two streams never edit the same checkout.
- **The coordinator.** One session over all the streams. It checks each stream and whatever else the
  goals depend on (builds, open pull requests, replies), compares where things are against the goals,
  decides each stream's next step, and sends it there. It is the session the herder talks to.
- **Hands-on streams.** A few streams need the herder in front of them: a dev server they are clicking
  through, a browser run they are watching, a problem they are working through in conversation.

## Rules

1. The app MUST show every work stream at a glance with: its goal, its state (*working*, *waiting on
   you*, *done*, *stopped*), the last thing it did, and what it is waiting on, if anything.
2. *Waiting on you* MUST mean a card is open for it (AH-3). A stream that is only quiet is not waiting
   on the herder.
3. The herder MUST be able to mark a stream hands-on. The coordinator MUST NOT send a hands-on stream
   steps of its own; it MAY report on it.
4. The coordinator MUST NOT decide what only the herder may decide (AH-7); it turns those into cards.
5. The herder SHOULD be able to start, stop and hand a stream to a new session without losing its
   history: the brief, what was done, and the answers given (AH-6).
6. A stream whose session stopped without finishing, or will not start, MUST show as *stopped* with
   the reason, never as *working*. The app SHOULD start it again from its history (rule 5). It MUST NOT
   leave starting it to the herder by hand: a stream that cannot be started is a fault the app reports.
7. A stream's state MUST be read from what the stream itself recorded (its history: what it said, what
   it ran, when), never from how its screen looks. A screen shows the last thing drawn, which can be
   stale, half-typed, or text addressed to someone else.
8. A stream started again, after a restart of the host or a move to a new session, MUST start in the
   same place its history was made: the same copy of the files, the same account. When the app's
   record of where a stream ran disagrees with its history, the app MUST say so and MUST NOT start it
   in either place until the herder or the history settles it.
9. When the herder closes streams, the app SHOULD keep a list of them, with each one's goal, place and
   history, from which any one can be opened again.
10. The coordinator is a stream like the others and MUST be watched the same way. A coordinator whose
    checks have stopped running (AH-10) MUST show as *stopped*, not as *working*. A coordinator the
    herder talks to directly is waiting on the herder when it is quiet, and that quiet MUST NOT be
    treated as a fault.
11. The app MUST find the sessions already running, in every place the agents run (AH-12), and show
    each under the goal that names it. A session no goal names MUST show apart, with how many there
    are, never guessed onto the nearest goal.
12. Streams MAY run in different places and under different accounts (AH-12). They are still one set of agents:
    every stream MUST show in the same views with the same states, wherever it runs.

### Activity

13. The app MUST offer *Activity* (AH-19 rule 11), every session at a glance, as rule 1 asks: one box per session,
    the most recently active first, each with what it last said, when it last did something and how
    many steps it took in the last hour (which tells a busy session from one that only talks), how much
    of its context it has used,
    the cards it has waiting on the herder, a loop if it runs one, text typed into it and not sent,
    whether it is *suspended* (asleep until a message wakes it), the folder it runs in, the plan it runs
    on (AH-17) and the goals that name it. Opening a box shows what it said and was told lately,
    formatted, newest last, and tells what it was *told* and took up from what is only *queued*: sent
    while it was at work and not read yet.
14. Activity SHOULD also show the same activity as one running feed across all sessions, as it
    happens. What came in to the herder is in Follow-up (AH-11 rule 19, AH-19 rule 9).
15. Activity is for seeing the agents at work. What needs the herder still comes as cards in Your turn.
16. Context used MUST be read from the session's latest step and measured against the window of the
    model that session runs. A figure from before the session last compacted or moved MUST show as
    stale, never as current.
17. Below the boxes, Activity SHOULD list the sources the coordinators read (AH-11), when each was
    last read, and why a read failed.
18. Activity MUST show the standing loops (AH-9 rules 10 to 16): each with its session, the goal it
    holds, its times and events, its last and next run, a line waiting for a session at work, a loop that is
    stuck with since when (AH-9 rule 16), and a loop with no session as gone. The herder MUST be able to change a loop's time or instruction or turn it
    off, by talking or in its row, and slow every loop at once (AH-17 rule 13).

## Adopting AH-1

means your app shows your agents as streams with these states, keeps hands-on streams out of the
coordinator's hands, and lets the coordinator ask rather than decide.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When the host sleeps or restarts, should streams that were working pick up on their own, and how many
  failed restarts before the herder is asked?
- How does the coordinator tell a stream that is stuck from one that is slow?

## Changes

- v0.36: what came in to the herder moves to Follow-up (rule 14).
- v0.34: Activity shows the standing loops, and the herder changes or turns one off there (rule 18).
- v0.25: every app has *Activity* (rule 13, AH-19).
- v0.21: the title is *Your agents*, was *The herd*; wording only.
- v0.20: Activity shows each session's folder, plan and goals, told against queued, the sources read
  (rules 13, 17); context used is measured against the session's own model and marked when stale
  (rule 16).
- v0.18: Activity, every session at a glance and as it happens, suspended sessions shown as such
  (rules 13 to 15).
- v0.6: sessions already running are found and placed under the goal that names them, never guessed
  (rule 11); streams may run in different places and accounts, and are still one herd (rule 12).

- v0.5: state is read from a stream's history, never its screen (rule 7); a restarted stream starts
  where its history was made, or not at all (rule 8); closed streams can be reopened (rule 9); the
  coordinator is watched like any stream (rule 10).
- v0.2: a stopped or failed stream shows as stopped, with the reason, and is restarted by the app (rule
  6); open questions.
- v0.1: first draft.
