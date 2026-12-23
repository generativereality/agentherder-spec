# AH-14 Something's off, and Tell us

**Status:** draft · **Since:** v0.13

**Why.** The person is the first to see when something is wrong, and there are two kinds of wrong. A
card can be off: the session misunderstood, the draft sounds like a machine wrote it, the question is
the wrong one. That goes back to the agents, who must hear why, act on it and not need telling twice.
Or the app itself is broken, and that goes to the people who make it. A person who cannot say either
in a few seconds, from wherever they are, stops saying it, and the same mistakes come back. So every
card has one door back, *Something's off?*, and every screen has one line to the makers, *Tell us*.
Both take the person's words the way every answer does: typed, spoken or with files.

## Words

- **Maker:** whoever builds and ships the app the person uses.
- **Send-back:** what the person sends from a card's *Something's off?*: one or more reasons, and their
  own words if they have any.
- **Problem report:** what goes to the makers about the app: from *Tell us*, or from a send-back with
  *Also send to the makers* on.
- **Report endpoint:** where the makers receive problem reports.

## Rules

### Something's off on a card

1. Every card, and every review page that answers one (AH-4 rule 8), MUST carry *Something's off?*:
   one quiet link, apart from the answers, in the same place on every screen (AH-3 rule 12). It is the
   card's way back, not an answer. A session MUST NOT offer *Something's off* or the same words as one
   of a card's answers, and an app MAY refuse a card that does.
2. A tap opens *What's off?*: the card's question in one line, the reasons (rule 3), the answer box
   (rule 5), *Also send to the makers* (rule 15) and *Send back*. Opening it changes nothing: the card
   stays open and nothing goes until *Send back*, and closing the box without sending keeps the card as
   it was.
3. The person picks one reason or several. Each reason MUST say, on the line under it, what will happen
   when it is sent. An app MUST offer at least these, in this order:
   - **The writing sounds like AI**: it asks what the person would say, then rebuilds the piece from
     their words. Offered only on a card that carries writing meant for other people (a draft, a post,
     a message), because on any other card it means nothing.
   - **It's not good enough**: it explains its reasoning honestly and where it falls short, then does
     better, or says it can't and what would make it possible.
   - **Wrong question**: it asks something better, or withdraws the card.
   - **Already asked**: it finds the card that already asks this, and withdraws this one.
   - **Bring it up to date**: it redoes the card with what it knows now, the person's later answers and
     the latest instructions, or drops it if it is no longer needed.
   - **Not relevant to me**: the card is dropped and the reason remembered.
   - **Something's broken in the app**: the card goes back, and the report goes to the makers.
4. An app MAY offer more reasons. Each MUST say what will happen, and each MUST come with its own
   instruction to the agents (rule 9). Where a card cannot be set aside (AH-2 rule 36, the first run),
   *Not relevant to me* MAY be left out.
5. The person's own words in *What's off?* MUST be optional, and MUST be the answer box (AH-3 rules 19
   to 26): typed, spoken, or with files and pictures, a recording kept until it is sent and turned into
   text on the host. When the box is opened from a review page with a passage selected, the passage
   MUST go with it, quoted.
6. *Send back* MUST work with one reason and no words, and MUST NOT be offered with no reason picked:
   words alone are an answer, and the card's own box takes them.
7. Sending closes the card. With any reason but *Not relevant to me* it is answered, and its answer
   reads as what the person did (*Something's off: Wrong question. I sell to firms, not founders.*).
   *Not relevant to me* alone dismisses it, which is a no (AH-3 rule 5). The reasons MUST be kept with
   the card, by name, so how often each comes up can be counted.
8. The card MUST then show a receipt in place of the answers: *Sent back.*, what will happen for each
   reason picked, and whether it went to the makers. If it did not reach them, the receipt MUST say so
   and why. The send-back itself MUST NOT wait on the report, or fail because the report failed.

### What the agents get back

9. A send-back goes the way every answer goes (AH-5 rule 1): to the coordinator of the card's
   assignment, or, for a card of no assignment, to the session that asked. What goes MUST carry:
   - the question, and that the card is closed, so anything the stream needs from the person now goes
     on a new card;
   - each reason picked, by name, with its instruction: what the stream is to do about it (rule 3, at
     more length);
   - the person's words as said, and the passage they quoted.
10. The coordinator MUST pass all of it, unchanged, to the stream that owns the question, or act on it
    itself (AH-5 rule 1). Passing on the words without the reasons and their instructions does not
    count as passing it on.
11. The stream MUST act on each reason as its instruction says before it asks the person about the
    same thing again. Its next card on it MUST show that it heard: *Here's what I understood: … Is that
    right?*, the person's own lines marked in a rebuilt draft, or why it withdrew the card. It MUST NOT
    be the same card again in other words (AH-3 rule 5).
12. For *Something's broken in the app*, the stream MUST NOT try to fix the app, and MUST NOT repeat the
    step that failed the same way. The card stays closed: the stream MUST NOT redraft it or ask it
    again, and carries on with what does not depend on it.
13. What was off and what the stream will do differently SHOULD be written where the agents read it
    before similar work (AH-5 rule 7), in the person's words, so the same send-back is never needed
    twice.
14. A send-back from a phone or another screen MUST reach the host and the agents exactly as one sent at
    the desk (AH-8 rule 5), through the platform's cloud or a relay (AH-13). A spoken one travels as its
    recording, and the host writes its words before the coordinator gets them (AH-3 rule 25).

### Also send to the makers

15. *Also send to the makers* (named for the app: *Also send to the Agent Herder team*) MUST start off,
    and start on when *Something's broken in the app* is picked. The person can switch it either way.
    Under it, one line MUST say what goes: the card, the reasons and words, and the log of the work
    behind the card.
16. With it on, a problem report goes as well (rules 18 to 27), carrying the card as it was, the reasons
    picked, the person's words and the quoted passage, and the recent log of the session's work on it.
    The words go once the host has written them; the report MAY carry the recording too.

### Tell us: a problem with the app

17. Every screen the person uses, the phone included, MUST end with one quiet line to the makers:
    *Something wrong here? Tell us*, a bug or an idea. It MUST NOT be hidden in a menu, and MUST NOT
    cover the cards or the talk control. Where the line cannot fit, one short *Report a problem* MAY
    stand for it.
18. The line opens the report box: what happened, in the answer box (typed, spoken, files and pictures);
    an optional address for a reply; and a picture of the screen it was opened from, taken before the
    box covered it, which goes only when the person ticks it, off every time the box opens, and is shown
    before *Send*. Which screen it was opened on goes with it.
19. A spoken report goes as its recording, as any answer does (AH-3 rule 24): the box MUST NOT make the
    person wait for text before *Send* works. The makers turn it into text at their end (rule 30), so a
    report can still be spoken when the host is what is broken. The box MUST say that the recording goes
    to the makers (AH-8 rule 8).
20. Before *Send* the box MUST say what will leave the device, as a list worked out from what will
    actually be sent, never written by hand, and SHOULD let the person see the whole of it. A part of
    the report the list does not recognise MUST be listed, not hidden: saying less than leaves is the
    failure that matters.
21. A report SHOULD carry, so the makers can find the fault without asking: the app's name, version and
    build; the device and its system; a recent slice of the app's log and of the host's; the app's
    settings with every secret taken out; counts, not contents, of what the agents hold; and an
    anonymous id for the install.
22. Details that say something about the person's work (assignment names, what the sessions are doing,
    the coordinator's last check) MUST go only when the person ticks *Include these details*, which is
    off every time the box opens and never remembered.
23. A report MUST NOT carry: a password, key, token or any setting whose name says it is secret (each
    is replaced by *redacted*); the person's files or the sessions' work beyond the log slice; cards
    other than the one sent back; anything at all before the person presses *Send*.
24. *Tell us* MUST work when the usual way is down. The phone sends to the report endpoint itself, not
    through the host, so a host that cannot be reached can still be reported. The desktop app MUST be
    able to send when a helper it depends on has not started: the fault most worth reporting is the one
    that stops the usual path.
25. After *Send* the box MUST say the report went, with a short reference the person can quote. If it
    did not go, the box MUST say why and keep everything in it (words, recording, files) to try again.
    Nothing is lost silently.
26. The person SHOULD be able to see the reports sent from the device, and what the makers say about
    each: received, handled, fixed in which version, and any reply. The app MAY follow a report by a
    secret token that stays on the device, sending the makers only a hash of it, so only that device
    can ask about that report.
27. The app MAY offer, with a report, to let a session on the host look into the fault locally. It
    MUST start off, and start only after the report went, so the report is never held up by it.

### The report endpoint

28. An app following this spec MUST give its reports somewhere to go. A report endpoint over HTTPS is
    recommended. Email MAY stand in for it, or be the fallback when it cannot be reached: the app opens
    a message to the makers' address with the report in it, the person sends it from their own mail,
    and the box says so. A report MUST NOT be written only to a log nobody at the makers reads.
29. A report endpoint MUST:
    - take reports only over HTTPS;
    - take only reports from the maker's own app, for example signed with a key built into the app,
      with a time a few minutes from now at most, so an old report cannot be sent again;
    - limit how many reports it takes from one place in an hour;
    - cap what a report may carry: its words, its log slice, its picture, its recording;
    - keep each report, and answer with its reference (rule 25);
    - keep each app's reports apart: one product's reports MUST NOT land in another product's store.
30. A recording MUST be kept in storage only the makers can read, never public and never inside the
    report's row. It is turned into text at the makers' end, and deleted once the text is kept with the
    report. The endpoint SHOULD NOT turn recordings into text itself with a paid service: anyone can
    post to a public endpoint, and the bill would be theirs to run up. If a recording cannot be kept,
    it MUST go to the makers some other way, such as attached to the notification (rule 31), so no
    spoken report is lost.
31. Each report MUST reach a person at the makers, for example by mail: its words, its reference, and
    what came with it. If that notice fails, the report MUST record that it failed, so a report nobody
    was told about can be found.
32. Each report SHOULD carry a status the makers set (new, handled, fixed in a version, the same as
    another) and a reply meant for the person, kept apart from the makers' own notes. Only the status,
    the version and the reply go back to the app (rule 26).
33. The makers MUST read what comes in on a clock: at least daily, and after each release is installed.
    The check writes waiting recordings down, reads every new report, and turns each into work or a
    reply. A report line nobody reads is worse than none: the person believes they were heard.

### A report as an issue

34. A report the person sends MAY also go to the makers as an issue in their issue tracker. When it does,
    the app MUST NOT open the issue itself with a fixed command: it hands the report to the person's own
    coordinator (AH-1), which opens the issue as an agent. The coordinator:
    - looks first for an open issue about the same problem, and adds to that one instead of opening
      another;
    - adds what it knows of the person's setup and of what they were doing when it went wrong;
    - leaves out anything private to the person's work (rules 22 and 23);
    - asks the person on a card (AH-3) only when what went wrong is unclear.

    The report is kept on the person's device either way, with what was sent and where (rule 26).

## Infrastructure

What a maker needs to run this. None of it is a rule on how to build it; any parts that keep rules 28
to 33 will do.

- **A report endpoint:** one HTTPS function, such as a serverless function beside the app's website,
  that checks the signature, the time and the rate, and keeps the report.
- **A place for reports:** a table with the words, the reference, what came with them, the transcript,
  the status, the version a fix shipped in, the reply to the person and the makers' own notes.
- **Private storage** for recordings until they are written down.
- **A mail sender** and an address at the makers that is read, for the notice on each report.
- **Speech to text at the makers' end**, run by the makers, for example on their own machine, so no
  paid service sits behind a public address.
- **A daily check** that writes recordings down, deletes them once written, reads new reports and files
  each as work or a reply (rule 33).
- **A status endpoint** for the reports a device follows (rule 26), answering only for the tokens it
  is given.
- **The signing key** in every build of the app and on the endpoint. A build made without it MUST say
  it cannot send reports, rather than fail at the endpoint.

Agent Herder's own app does it this way: each report goes to a function on the app's own website,
recordings wait in private storage, a mail goes to the makers on every report, and a check on the
makers' side every morning writes recordings down with speech recognition on their own computer and
reads what came in.

## Adopting AH-14

means every card has a way back that tells the agents why and what to do, every screen has a way to the
makers, and every report reaches a person who reads it.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should the reasons be one list for every app that follows the spec, so a person moving between apps
  reads the same reasons, or is the list in rule 3 a floor each app builds on?
- Should the person see how often each reason came up, per assignment or per session, as a sign of
  where the agents keep going wrong?
- When a person's company runs its own tracker, should *Tell us* be able to file there instead of, or
  as well as, with the makers (AH-11 rule 11)?
- A problem may lie with the coding agent a session runs, not the app. Should a report be able to go
  on to that agent's makers, and who decides?

## Changes

- v0.55: *Already asked* replaces *You misunderstood me* as a reason (rule 3); a card sent back as
  broken is not asked again (12); the picture of the screen goes only when the person ticks it (18).
- v0.51: a report that goes to the makers as an issue is opened by the person's coordinator as an
  agent, never by the app with a fixed command (rule 34).
- v0.13: first draft: *Something's off?* on every card (rules 1 to 8), what the herd gets back through
  the coordinator (9 to 14), *Also send to the makers* (15, 16), *Tell us* from every screen (17 to 27),
  the report endpoint (28 to 33), and what a maker needs to run it.
