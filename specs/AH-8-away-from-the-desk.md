# AH-8 Away from the desk

**Status:** draft · **Since:** v0.1

**Why.** The point of running agents is that they keep moving while the herder is not watching. That only works
if the herder can review and steer from wherever they are, which is usually a phone, in short moments.

## Rules

1. Everything needed to answer a card (the card, its note, its review page) MUST work on a phone, and
   the review page MUST open from the card there (AH-4 rules 15 to 17).
   Nothing on it may require a desktop, a terminal or a sign-in to another tool. So MUST sending a
   card back with *Something's off?* and telling the makers with *Tell us*, which on a phone works
   even when the host cannot be reached (AH-14 rules 14 and 24).
2. The herder MUST be able to answer any card by voice (AH-3 rule 3), on the phone as on the desktop,
   and MUST be able to give a new instruction by voice (rules 7 to 9).
3. Notifications MUST be for cards only: something that needs a decision. Progress, finished work and
   routine reports MUST NOT notify; they are there when the herder looks.
4. The agents keep running on the host (AH-0) while the herder is away. When the host cannot be
   reached, the app MUST say so plainly, and MUST NOT show stale states as current. When the phone and
   the host are on different networks or accounts, a relay carries what passes between them
   ([AH-13](AH-13-the-relay.md)).
5. An answer given away from the desk MUST be acted on exactly as an answer given at the desk (AH-5).
6. The app MUST let the herder see the goals view (AH-2) and every session (AH-1) from the phone,
   not only the open cards (rule 18).

## Voice

7. Whatever the herder says to the agents, an answer to a card or a new instruction, is recorded on the
   device they speak into (a phone of any kind, a tablet, a watch) and the recording is sent to the
   host. The host turns it into text. The app MUST NOT rely on the device's own speech recognition:
   today, on phones, it is not accurate enough to act on. This rule is about today's phones, and a
   later version may relax it. The host MUST turn speech into text in whatever language the herder
   speaks, without being told which, and keep each part in the language it was said, also when one
   recording mixes languages. It MUST NOT translate the words, and MUST NOT drop a part it could not
   place: what it cannot write down is shown as such, with the recording.
8. The recording SHOULD reach no service other than the host, unless the herder chooses one for
   turning speech into text.
9. While the host cannot be reached, the device MUST keep the recording and show it as waiting to be
   turned into text. Nothing is acted on until it has been. A recording MUST NOT be lost because the
   device or the host went offline on the way.

## One set of agents, many screens

10. The host holds the agents' state. Every screen the herder uses (a phone, a second phone, a tablet,
    the desktop) MUST show the same open cards, and a card answered on one MUST show as answered on all,
    so the same decision is never made twice.
11. The herder MUST be able to send the coordinator a new instruction from the phone, spoken (and typed
    where rule 17 allows), not only answer cards: through the talk control (rules 12 to 17).

## Talking from any screen

The herder looks at their agents and says what they think about what they see. The talk line is how: one
control on every screen, always there, that sends what they say with what they were looking at.
([mock-up](../mockups/talk-box.svg))

12. Every screen MUST have one talk control, always in view and never covering the cards, and it MUST
    say what it is addressed to: *Hold or tap to talk about* the goal or chapter open (AH-2 rule 64),
    else the card, the assignment or the page (*This week · all assignments*). The screens stay usable while the herder talks: they can scroll, open an assignment or go to another view, and
    keep talking.
13. The talk control is the answer box (AH-3 rules 19 to 26). The herder MUST be able to hold it to
    talk, or tap it to start and tap again to stop. Stopping keeps the recording; it does not send it.
    With a recording kept, the herder MUST be able to play it back, *Add more* (the new part joined onto
    the end, so one recording goes), attach a file, a picture or *This screen*, type, *Discard* it, or
    send it. Cancelling while recording more throws away only the new part.
14. What goes MUST be the one recording, the files attached, and every screen seen from the first
    press to the send, each once, named in one line (*Your turn · Website · cards 17, 15 → Roadmap ·
    Website · Chapter 2*), so that "this one" and "that chapter" mean something to whoever reads it.
15. Where it goes MUST be decided on the host, from the screens seen: when they show exactly one
    assignment, its coordinator; when they show several, or none (the overview, settings), the
    personal session (AH-2 rule 32). With a goal's page or a chapter open, that goal or chapter is
    what was on screen, so the words go to its assignment's coordinator (AH-2 rule 64); no button
    addresses the control.
16. What the herder said MUST go as it was said: the app does not split it, rewrite it or show it back
    for a check before or after it goes. What goes is the recording; it is turned into text on the host
    (rule 7) before the words reach anyone, and kept beside its text (AH-5 rule 2).
17. On a screen with a keyboard the talk control MUST also take typed words, and they go the same way,
    alone or with a recording (AH-3 rules 19 and 24). On a phone it MAY take voice and files only: there
    it sits over the tabs, and a keyboard would cover what the herder is talking about. A card keeps its
    own box for answering it (AH-3 rule 13), and that box always takes typed words.

## The same on every screen

18. The phone and the desktop MUST show the same views with the same grouping and order, the menu of
    AH-19 rule 1 (Your turn by assignment and goal, AH-2 rules 46 to 53), and the talk control. A wider
    screen MAY show more at once, side by side, but nothing is only on the phone or only on the desktop
    except what a device cannot do. A phone app is not a smaller app: it MUST offer every view, every
    control and every way of answering that the desktop offers: the talk control on every screen, a voice answer on every card, the review
    page, *Something's off?* and *Tell us*. What differs is only how it gets there: it reaches the host
    through the relay when they are apart (AH-13), what is said is recorded on the phone and turned into
    text on the host (rule 7), and what a device cannot do (a terminal, for one).
19. The card the herder has open MUST stay open while the screen updates around it: new, answered or
    reordered cards move only the others. A card answered elsewhere while it is open stays, marked as
    answered, until the herder moves on. An update MUST NOT stop a recording the herder is making.

## A phone in someone else's hand

20. On a phone or tablet the app MUST ask for the device's own biometrics (or its passcode) every time
    it opens, and again whenever it comes back after leaving the screen. Someone holding an unlocked
    device MUST NOT be able to read a card, answer one, or speak to the agents.
21. The app MUST show none of its content in the device's app switcher or recent-apps view.

## Several computers

22. With several computers, every screen MUST show all of them by default, and the herder MUST be able
    to narrow any screen with one filter: a button at the top right of every screen, the screen's title
    staying at its left. The filter has a section per kind: Computers, Assignments (AH-2 rule 30), Hats
    when the herder wears more than one (AH-19 rule 3), and *Show every card* (AH-2 rule 50). While any
    of it narrows the screen, the button MUST name what it shows (*Work laptop*, *1 of 2 computers · 2 of
    3 assignments*). With every computer shown, a card or goal from a computer other than this one MUST
    carry that computer's name, and the herder names each computer once. The same filter holds on every
    screen; no screen has a narrowing control of its own.

## Adopting AH-8

means a herder can do all of their deciding from a phone, and is interrupted only when a decision is
needed.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- When the host is the herder's own laptop and it sleeps, what should the phone show, and should the
  agents move to a machine in the cloud on its own?
- Which devices' own speech recognition, if any, is good enough to rely on (rule 7), and how would an
  app know?
- Should the herder be able to answer while both the phone and the host are offline, and how is that
  answer carried later?

## Changes

- v0.31: with several computers, one filter on every screen, top right: computers, assignments, hats
  and *Show every card*; a card from another computer carries its name (rule 22).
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
