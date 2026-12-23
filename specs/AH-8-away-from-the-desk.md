# AH-8 Away from the desk

**Status:** draft · **Since:** v0.1

**Why.** The point of running agents is that they keep moving while the person is not watching. That only works
if the person can review and steer from wherever they are, which is usually a phone, in short moments.

## Rules

1. Everything needed to answer a card (the card, its note, its review page) MUST work on a phone, and
   the review page MUST open from the card there (AH-4 rules 15 to 17).
   Nothing on it may require a desktop, a terminal or a sign-in to another tool. So MUST sending a
   card back with *Something's off?* and telling the makers with *Tell us*, which on a phone works
   even when the host cannot be reached (AH-14 rules 14 and 24).
2. The person MUST be able to answer any card by voice (AH-3 rule 3), on the phone as on the desktop,
   and MUST be able to give a new instruction by voice (rules 7 to 9).
3. Notifications MUST be for what needs the person: a card, or work that has paused because a plan
   reached its limit (AH-17). Progress, finished work and routine reports MUST NOT notify; they are
   there when the person looks.
4. The agents keep running on the host (AH-0) while the person is away. When the host cannot be
   reached, the app MUST say so plainly, and MUST NOT show stale states as current. When the phone and
   the host are on different networks or accounts, a relay carries what passes between them
   ([AH-13](AH-13-the-relay.md)).
5. An answer given away from the desk MUST be acted on exactly as an answer given at the desk (AH-5).
6. The app MUST let the person see the goals view (AH-2) and every session (AH-1) from the phone,
   not only the open cards (rule 18).

## Voice

7. Whatever the person says to the agents, an answer to a card or a new instruction, is recorded on the
   device they speak into (a phone of any kind, a tablet, a watch) and the recording is sent to the
   host. The host turns it into text. The app MUST NOT rely on the device's own speech recognition:
   today, on phones, it is not accurate enough to act on. This rule is about today's phones, and a
   later version may relax it. The host MUST turn speech into text in whatever language the person
   speaks, without being told which, and keep each part in the language it was said, also when one
   recording mixes languages. It MUST NOT translate the words, and MUST NOT drop a part it could not
   place: what it cannot write down is shown as such, with the recording.
8. The recording SHOULD reach no service other than the host, unless the person chooses one for
   turning speech into text.
9. While the host cannot be reached, the device MUST keep the recording and show it as waiting to be
   turned into text. Nothing is acted on until it has been. A recording MUST NOT be lost because the
   device or the host went offline on the way.

## One set of agents, many screens

10. The host holds the agents' state. Every screen the person uses (a phone, a second phone, a tablet,
    the desktop) MUST show the same open cards, and a card answered on one MUST show as answered on all,
    so the same decision is never made twice.
11. The person MUST be able to send the coordinator a new instruction from the phone, spoken (and typed
    where rule 17 allows), not only answer cards: through the talk control (rules 12 to 17).

## Talking from any screen

The person looks at their agents and says what they think about what they see. The talk line is how: one
control on every screen, always there, that sends what they say with what they were looking at.
([mock-up](../mockups/talk-box.svg))

12. Every screen MUST have one talk control, always in view and never covering the cards, and it MUST
    say what it is addressed to: *Hold or tap to talk about* the goal or phase open (AH-2 rule 64),
    else the card, the assignment or the page (*This week · all assignments*). With a card or its review
    page open, it says that what is said answers that card (*Hold or tap to answer card 17*, rule 15). The screens stay usable while the person talks: they can scroll, open an assignment or go to another view, and
    keep talking.
    **This is the point of the talk control:** the person starts talking, moves through the whole app and
    talks about what they see on the way. So the talk control MUST NOT open a sheet, a modal, a pop-up
    or another screen, neither to talk nor to type, and nothing it shows may cover the screens or stop
    them being used. A tap or a hold on the control itself starts the recording, and the recording goes
    on, with the tabs and every view usable, until the person stops it there.
    On a phone the talk control MUST be one of these two, in the same place on every screen, and the
    tabs stay the navigation (AH-19 rule 1):
    - **a mic button in the tab bar** (hold to talk, tap to start and tap again to stop); what is under
      way (listening, the kept recording, the files) shows on one line between the screen and the tab
      bar; or
    - **a box directly above the tab bar**, the steering box: a press on it records, and it MAY take
      typed words as well (rule 17), its placeholder saying what it talks about (*Type or talk about
      Sign-up page is live*). It is part of the screen, never a sheet.
    Either way, the views the tab bar leaves out (Menu) stay one tap away, in the tab bar or at the top of
    every screen.
13. The talk control is the answer box (AH-3 rules 19 to 26). The person MUST be able to hold it to
    talk, or tap it to start and tap again to stop. Stopping keeps the recording; it does not send it.
    With a recording kept, the person MUST be able to play it back, *Add more* (the new part joined onto
    the end, so one recording goes), attach a file, a picture or *This screen*, type, *Discard* it, or
    send it. Cancelling while recording more throws away only the new part.
14. What goes MUST be the one recording, the files attached, and every screen seen from the first
    press to the send, each once, named in one line (*Your turn · Website · cards 17, 15 → Roadmap ·
    Website · Phase 2*), so that "this one" and "that phase" mean something to whoever reads it.
15. Where it goes MUST be decided on the host, from the screens seen: when they show exactly one
    assignment, its coordinator; when they show several, or none (the overview, settings), the personal
    session (AH-2 rule 32). When the talk starts with a goal's page or a phase open, it is about that
    goal or phase, and goes to its assignment's coordinator (AH-2 rule 64) even when the person moves on
    to other screens while talking; the screens seen go along (rule 14). No button addresses the
    control. When every screen seen from the first press to the send was one card or that card's review
    page (AH-4), and the card is still open, what was said MUST be that card's answer: a spoken answer,
    kept with its recording (AH-3 rules 24 to 26), and the receipt says so (*Answered card 17*). Talk
    that passed through any other screen stays talk, and goes as this rule says.
16. What the person said MUST go as it was said: the app does not split it, rewrite it or show it back
    for a check before or after it goes. What goes is the recording; it is turned into text on the host
    (rule 7) before the words reach anyone, and kept beside its text (AH-5 rule 2).
17. On a screen with a keyboard the talk control MUST also take typed words, and they go the same way,
    alone or with a recording (AH-3 rules 19 and 24). On a phone it MAY take voice and files only: there
    it sits over the tabs, and a keyboard would cover what the person is talking about. A card keeps its
    own box for answering it (AH-3 rule 13), and that box always takes typed words. On every screen, the
    phone included, the talk control shows the microphone's level while recording and never sends
    silence as the person's words (AH-3 rules 29 and 30).

## The same on every screen

18. The phone and the desktop MUST show the same views with the same grouping and order, the menu of
    AH-19 rule 1 (Your turn by assignment and goal, AH-2 rules 46 to 53), and the talk control. A wider
    screen MAY show more at once, side by side, but nothing is only on the phone or only on the desktop
    except what a device cannot do. A phone app is not a smaller app: it MUST offer every view, every
    control and every way of answering that the desktop offers: the talk control on every screen, a voice answer on every card, the review
    page, *Something's off?* and *Tell us*. What differs is only how it gets there: it reaches the host
    through the relay when they are apart (AH-13), what is said is recorded on the phone and turned into
    text on the host (rule 7), and what a device cannot do (a terminal, for one).
19. The card the person has open MUST stay open while the screen updates around it: new, answered or
    reordered cards move only the others. A card answered elsewhere while it is open stays, marked as
    answered, until the person moves on. An update MUST NOT stop a recording the person is making.

## A phone in someone else's hand

20. On a phone or tablet the app MUST ask for the device's own biometrics (or its passcode) every time
    it opens, and again when it comes back after being away longer than the person chose: right away, or
    after some minutes (five until they choose). The person MAY turn the lock off. Locking later, or not
    at all, MUST itself ask for the biometrics or passcode first, so someone holding an unlocked device
    cannot loosen the lock.
21. The app MUST show none of its content in the device's app switcher or recent-apps view.

## One filter

22. Every screen MUST show everything by default, and the person MUST be able to narrow it with one
    filter: a button at the top right of every screen, the screen's title staying at its left. The
    filter has a section per kind: Computers when there are several, Assignments (AH-2 rule 30), Hats
    when the person wears more than one (AH-19 rule 3), and *Show every card* (AH-2 rule 50). While
    computers, assignments or hats are narrowed, the button MUST name what the screen shows (*Work
    laptop*, *1 of 2 computers · 2 of 3 assignments*). With every computer shown, a card or goal from a
    computer other than this one MUST carry that computer's name, and the person names each computer
    once. The same filter holds on every screen; no screen has a narrowing control of its own.

## Adopting AH-8

means a person can do all of their deciding from a phone, and is interrupted only when a decision is
needed.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When the host is the person's own laptop and it sleeps, what should the phone show, and should the
  agents move to a machine in the cloud on its own?
- Which devices' own speech recognition, if any, is good enough to rely on (rule 7), and how would an
  app know?
- Should the person be able to answer while both the phone and the host are offline, and how is that
  answer carried later?

## Changes

- v0.55: one filter at the top right of every screen: computers, assignments, hats and *Show every card*
  (rule 22); the app also notifies when work is paused by a limit (3); the phone locks again after a
  time the person chooses (20); talk that starts on a goal or phase goes to that goal's coordinator
  (15).
- v0.52: talk with only a card or its review page open answers that card, and the control says so
  (rules 12 and 15).
- v0.39: the talk control shows the input level and never sends silence, on the phone too (rule 17,
  AH-3 rules 29 and 30).
- v0.38: the talk control never opens a sheet or a modal: the herder talks while moving through the
  whole app; on a phone it is a mic in the tab bar or a box directly above it (rule 12).
- v0.25: the same views are the menu of AH-19 (rule 18).
- v0.23: the host writes down speech in any language the herder speaks, mixed languages
  included, without translating it or dropping a part (rule 7).
- v0.19: the phone is the same app (rule 18): every view, control and way of answering the desktop has;
  voice answers, new instructions, the goals view and the whole herd are MUSTs there too (rules 2, 6, 11).
- v0.18: the views every screen shows include Follow-up, Why and Activity (rule 18).
- v0.14: the review page opens from the card on the phone (rule 1, AH-4).
- v0.13: *Something's off?* and *Tell us* work on the phone, *Tell us* even without the host (rule 1,
  AH-14).
- v0.12: the talk control is the answer box of AH-3 (rules 13, 16, 17): the button that throws a kept
  recording away says *Discard*; what goes is the recording, written down on the host; typing is a
  MUST on a screen with a keyboard, and the phone's talk control MAY stay voice and files only.
- v0.9: the phone locks: biometrics to open and on every return, nothing in the app switcher
  (rules 20, 21).
- v0.7: the talk control says what it is addressed to, and with a goal's page or a chapter open it
  goes to that one's coordinator (rules 12 and 15, AH-2 rule 64).
- v0.7: how a phone reaches a host on another network is now [AH-13 The relay](AH-13-the-relay.md);
  the open question is closed.
- v0.6: talking from any screen: one talk control on every screen, stop keeps the recording, every
  screen seen goes with it, the coordinator of the assignment in view or else the personal session,
  never split by the app (rules 12 to 17); the same views on the phone and the desktop (rule 18); the
  open card stays open while the screen updates (rule 19).

- v0.3: answering a card by voice is a MUST (rule 2).
- v0.3: the goals view on the phone too (rule 6).
- v0.2: one state on every screen (rule 10); new instructions from the phone (rule 11); open questions.
- v0.2: spoken input, answers and new instructions alike, is recorded on the device and turned into
  text on the host, not by the phone's own speech recognition (rules 2, 7 to 9); rule 4 names the host.
- v0.1: first draft.
