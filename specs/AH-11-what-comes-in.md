# AH-11 What comes in

**Status:** draft · **Since:** v0.5

**Why.** Much of what moves a person's goals does not start with the agents: a decision in a meeting, a
colleague's question in the team chat, a reply on a ticket, a bug someone reported. If the coordinator
reads only the streams, the person learns of these late or never, and a goal waits on an answer that
arrived days ago.

## Sources

A **source** is a place outside the sessions where work for the person arrives: meeting transcripts, the
team chat, the issue tracker, other teams' tickets, a feedback form, an error log. The person names
the sources the coordinator reads.

## Rules

### Every source

1. The person MUST be able to list the sources the coordinator reads, add or remove one, and see when
   each was last read.
2. The coordinator MUST read each source at its checks (AH-10 rule 5), or brief a session to read it
   for it, which hands each item on as rule 5 says, and act on what the app's watchers forward from a
   source (AH-9 rule 12). It reads from where it last read up to,
   and keep that mark so nothing is read twice or skipped.
3. Anything that asks the person something MUST become a card (AH-3) whose note quotes it word for
   word, with who asked, where (a full link) and when, and, where a reply is expected, a drafted reply
   and where it would go. Nothing is sent without the person's yes.
4. Anything that changes a goal's state MUST be applied to that goal, and to every other goal that
   depends on the same thing (AH-2 rule 11).
5. Anything that belongs to a stream MUST go to the stream that owns that work, as a fact with its
   source, never as the coordinator's reading of it.
6. A source that could not be read MUST show as not read, with the reason. An empty read is not
   proof that nothing arrived.

### Meetings

7. A transcript SHOULD be read by the stream working on what the meeting discussed, as input to that
   work, not as a separate documentation task.
8. Only a question put and answered, or an owner saying they will do something, counts as a decision.
   An offer, an agreement in passing or a condition is a proposal, and MUST be recorded as one, with
   who offered what.
9. A name the transcript does not match to a known person MUST be treated as someone not yet known,
   not snapped to the nearest known name. Speech-to-text mishears names, and a confident wrong name is
   worse than a role.

### The team chat

10. The coordinator MUST find what is addressed to the person, not only what notifies them: direct
    messages, mentions, and replies under the person's own messages even when they do not name the
    person.
11. A report of a fault or a request from someone without access to the issue tracker SHOULD become an
    issue, once it is checked not to be one already, and the reporter SHOULD be told where it went.

### Tickets and issues

12. Replies on tickets the person raised with other teams MUST be read like messages, since a
    ticket's own notifications often say only that something changed.
13. Issues handed to the person are work handed over in the cycle (AH-2 rules 14 and 25).

### Sources the app watches

14. A source MAY be a folder the person names, where meeting transcripts or chat exports land. The app
    MAY notice new or changed files there and hand their paths to the coordinator of the assignment the
    source belongs to, or to the person's personal session when it belongs to none. It MUST NOT read them
    into the app, and MUST NOT write to the chat or the meeting tool.
15. A card raised from a source MUST keep the source and the file it came from with it, so the person
    can be told where it came from when they ask. The card does not show it as a line (AH-2 rule 51).

### A source that can't be read

16. A source the coordinator cannot read MUST NOT become a card asking the person to read it, or to say
    what it says. Rule 6 applies on the goals that depend on it: each MUST show the source as not read,
    since when, and why (*Team chat not read since 13:07 · access refused*), on the goal's row and its
    page.
17. The coordinator MUST try to get the access back at every check: first the way that last worked,
    which it MUST keep with the source or its watch (AH-10 rule 21), because a check may start with no
    memory of the last one; then any other way it has. It MUST NOT conclude from an earlier check's
    report that a source cannot be read without trying it again. Once it reads, the line goes and the
    way that worked is kept.
18. Only when the fix needs the person's own hand, such as a permission to allow or a sign-in, MAY the
    coordinator raise one card for that fix, saying exactly what to allow and where. Never a card for
    what the source says.

### What came in, shown

19. The app MUST show in Follow-up, in time order with what the person said (AH-19 rule 9), every
    message to the person the coordinator read (each direct message, each
    mention, each email that concerns them): when it came, from whom, one line of it in their words, a
    link to open it, and what happened to it: who took it up, and whether it became a card, a watch, a
    brief to a stream, a reply, or nothing needed and why. One not taken up yet MUST show as waiting,
    with how long, and the view MUST say when each source was last read.

### Following a meeting live

20. The coordinator SHOULD list each day's meetings at its first check with, for each, the goals it
    concerns and which stream follows it: the stream whose goal it is, or the coordinator for a meeting
    about the whole assignment. The person MUST see the list in a view of its own, such as Today or a
    calendar, never in place of This week (AH-2 rule 54), and be able to change who follows a meeting,
    switch one off, or start one on the spot by talking.
21. The app starts the follow at the meeting's start, on its clock as it starts checks (AH-10). Several
    meetings MAY be followed at once, each by its own stream. A stream that cannot get the meeting from
    its source (rule 30), such as a bot that is not let in or a live transcript that is switched off,
    says so as a step on the meeting, and the person is not asked to join it for the agents.
22. A following stream MUST only listen, whatever the source: it MUST NOT speak, write in the meeting's
    chat, or act in the meeting tool (rule 14).
23. The person chooses how their agent is present in a meeting: **as themselves**, through their own
    signed-in account, which is the default, since an invited person is let in without anyone approving
    it and the meeting is not disturbed; or **as a participant of its own**, under a name that says whose
    agent it is. Joined as the person, or from a source that adds no one to the meeting (the meeting
    tool's own live transcript, a recording on the person's device), the others cannot see that an agent
    is listening. The app MUST tell the person so before the first meeting followed that way, and that
    telling the others, where their workplace or the law asks for it, is theirs to do. An agent MUST NOT
    turn on a recording or a transcript for the whole meeting without the person's yes.
24. It MUST follow only meetings the person is invited to, only where the meeting allows recording or
    transcription, and MUST stop when the meeting ends, when the person stops it, or when anyone in the
    meeting asks it to. Stopping ends the source too: a bot leaves the meeting, a recording on the
    device stops, and the live transcript is no longer read.
25. A meeting with people from outside the person's organisation SHOULD be followed only on the person's
    yes for that meeting, or a standing approval for that series (AH-7), whatever the source.
26. While it listens, the stream acts with its own context as it would on a transcript afterwards (rules
    7 to 9): it corrects its goal, briefs other streams, and raises a card only for what needs the
    person. Every step MUST name the meeting and the time in the transcript it came from.
27. The person MUST be able to see each meeting being followed as it happens, the words so far beside
    the steps the agents took from them, and stop it from there.
28. The transcript, and any recording the source made, MUST be kept like any other meeting transcript
    the sessions read, and no longer. The pass after the meeting (rule 7) still runs on the whole of it.
29. A session MUST NOT send what it heard to anyone but the person, except as an ordinary draft on a
    card (AH-3 rule 10).
30. A meeting MAY be followed from any source that gives a live transcript or live sound of it, for
    example the meeting tool's own live transcript or captions, a bot that joins the meeting, a
    recording on the person's device, or a transcript file that grows while the meeting runs. These
    are examples, not a closed list: this spec does not limit how a meeting is heard, only what the
    app does once it follows one. The app MUST say which source each followed meeting uses, in the
    list of the day's meetings (rule 20) and in the view of the meeting (rule 27).

## Adopting AH-11

means your coordinator reads the sources the person names, turns every question for the person into a
card with its exact words, applies what changes a goal to every goal that depends on it, and says on the
goal when a source could not be read, and why, while it gets the access back, never asking the person
to read it instead.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a source be able to wake the coordinator (a message arriving starts a check), or is a check on
  a clock enough?
- When a meeting's transcript arrives late, which of the goals checked since then must be checked
  again?

## Changes

- v0.56: the person chooses whether their agent joins a meeting as themselves, the default, or as a
  participant of its own; the app says once when the others cannot see it (rule 23, which asked for the
  agent to be seen always).
- v0.42: what came in is shown in Follow-up, beside what the person said (rule 19, AH-19 rule 9).
- v0.34: a source may be read by a session the coordinator briefs, and what the app's watchers forward
  arrives the same way (rule 2).
- v0.30: a meeting can be followed from any source that gives a live transcript or sound, such as the
  meeting tool's own live transcript, a bot that joins, or a recording on the herder's device (rule
  30), and the app says which; rules 21 to 25 and 28 no longer assume a bot: the meeting is told
  whatever the source, and stopping ends the source.

- v0.24: following a meeting live (rules 20 to 29): the stream whose goal it is joins and only
  listens, seen by everyone, where recording is allowed, and leaves when asked; several at once; the
  herder sees each live, in a view of its own.
- v0.18: every message read for the herder shown with who took it up and what came of it (rule 19).
- v0.8: a card keeps its source with it instead of showing it as a line (rule 15); a source that can't be
  read shows on its goals and is never a card asking the herder to read it, and the coordinator keeps
  the way in that worked (rules 16 to 18).
- v0.6: sources the app watches (rules 14, 15).
- v0.5: first draft.
