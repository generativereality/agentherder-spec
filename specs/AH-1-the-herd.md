# AH-1 The herd

**Status:** draft · **Since:** v0.1

**Why.** Past a handful of sessions, a herder who goes from one session to the next, reading and
nudging each one, becomes the slowest part of the system: the work moves only as fast as they go
round. A herder looks at the whole herd and decides; the moving along is done by something else.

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

## Tools that fit

Not part of the spec, and nothing here is required: open tools a herder can run streams with today,
each an example of one part of AH-1.

- **Sessions side by side:** [cctabs](https://github.com/generativereality/cctabs) runs many Claude
  Code sessions in named tabs from one command line, so the coordinator can start a stream, send it a
  step and read what it did.
- **Browser runs:** [browser-automation](https://github.com/generativereality/browser-automation) lets
  many sessions use the herder's own signed-in Chrome at once, each in its own tab, without taking over
  the screen: the browser run a herder watches as a hands-on stream, or one a stream does on its own.

## Adopting AH-1

means your app shows the herd as streams with these states, keeps hands-on streams out of the
coordinator's hands, and lets the coordinator ask rather than decide.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When the host sleeps or restarts, should streams that were working pick up on their own, and how many
  failed restarts before the herder is asked?
- How does the coordinator tell a stream that is stuck from one that is slow?

## Changes

- v0.6: tools that fit, as examples outside the rules: cctabs for sessions, browser-automation for
  browser runs.
- v0.5: state is read from a stream's history, never its screen (rule 7); a restarted stream starts
  where its history was made, or not at all (rule 8); closed streams can be reopened (rule 9); the
  coordinator is watched like any stream (rule 10).
- v0.2: a stopped or failed stream shows as stopped, with the reason, and is restarted by the app (rule
  6); open questions.
- v0.1: first draft.
