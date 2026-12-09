# AH-3 The decision card

**Status:** draft · **Since:** v0.1

**Why.** A herder runs more sessions than they can watch. Sessions must therefore come to the herder,
and only when the herder's judgment is needed. The decision card is that one moment, made small enough
to handle from a phone in under a minute.

## What a card is

([mock-up](../mockups/decision-card.svg))

A card is one question from one session to the herder. It has:

- **the ask:** one short line, a question the herder can answer. It MUST fit on one line of a phone
  screen (about 100 characters).
- **the note:** what the herder needs in order to answer *without opening anything else*: what was
  done, what wasn't, what happens on each answer, and what it cost. It SHOULD be readable in 30
  seconds. Every page it mentions MUST be a full, tappable link.
- **up to three answers:** one-tap replies, the likeliest first. Each MUST be a real answer, so
  pressing it means the same as typing it. Four or more is a form, not a card.
- **a review page** (optional): the finished work or plan, for when the note is not enough (AH-4).
- **who asked:** which session or work stream raised it, so the answer can go back (AH-5).
- **the goal it serves** (AH-2), or that it serves none, so the herder sees what the answer moves.
- **a number:** unique among the open cards and never used again in the same period, so several can
  be answered in one line, and an answer that quotes an old number cannot land on a new card.

## Rules

1. One card per decision. A session MUST NOT send a card that only announces or explains another
   card.
2. A card MUST state outcomes, not intentions: "deployed, test passed" or "not done: refused because
   …", never "I'm deploying it now".
3. Every card MUST offer an answer in the herder's own words, typed and spoken (AH-8 rules 7 to 9),
   beside the offered answers and always on the card, not behind another tap. The offered answers are
   shortcuts, never the only way to answer. The herder can always send a card back with "something's
   off".
4. After asking, the session MUST stop and wait on that decision, and carry on only with work that
   does not depend on it.
5. A card the herder dismisses is a no. The session MUST NOT ask it again in other words.
6. The herder MUST be able to answer several cards in one message by number, for example
   `176 A, 177 merge, 178 later`. The talk control (AH-8 rule 12) takes it: when every part of what
   is said or typed starts with the number of an open card, it answers those cards, a letter picking
   that offered answer, and anything else goes as talk.
7. A card MUST name its goal or say `none`. An app MAY refuse a card that does neither, or one that
   names a goal the current period does not have.
8. Numbers SHOULD stay short. An app MAY start each period at 1, above any card still open from the
   last one, or keep one counter that never resets: both keep a number unique among the open cards and
   never reused in a period.
9. A session that asks the herder something in its own output instead of on a card ("OK to send?")
   has still asked. The coordinator MUST find such questions at its next check (AH-10) and raise each
   one as a card, with the session as the asker, so no question waits where the herder is not looking.
10. When the answer is a message or another outward step, the note MUST hold the draft word for word,
    where it goes and who it reaches, so a yes is a yes to exactly that text.

### One card per decision, until the next check

11. An answered card stands for its goal's step until the coordinator checks that goal again (AH-10).
    In the meantime the step it asked MUST NOT come back as a card of its own, nor be asked again on
    another card, so the herder never makes the same decision twice.

### The card whole

12. Wherever a card is shown it MUST be whole, and the same on every screen: its number and how long it
    has waited, the ask, the note, its attachments, the review page's link when it carries a draft, the
    answers, the herder's own words (rule 3) and *Something's off* (rule 16), as AH-2 rule 51 lays
    out. The assignment and goal it serves are said by the headings above it. Where what it asks came
    from (AH-11 rule 15) and the session that asked are kept with the card, not shown as lines over or
    under it. When the session that asked has stopped, the note MUST say so, and that the answer will
    start it again (AH-5 rule 1).
13. The box for the herder's own words MUST be the same on every card: type, attach a file or a picture,
    or speak, with what was spoken kept as a recording until it is sent (AH-8 rule 13). The card and its
    review page share one box: what was started in one is there in the other.

### Cards the app asks itself

14. The app MAY ask cards of its own: the first run's (AH-2 rule 36), where an assignment's agents run
    (AH-12 rule 5), a favour (rule 15). They are ordinary cards, with the same parts and answers, in the
    same Your turn, and they serve no goal unless they say one.
15. The app MAY ask the herder a favour, such as feedback, a problem report or telling someone who
    runs agents too. It MUST ask at most once a month, only about a month that has ended and in which
    the period's goals were checked, never before the herder has used the app for 30 days, never while
    the first run's card is open, and never for the same month twice. The card MUST say first that it
    comes from the app's makers and is not about the herder's goals: among the herd's own cards, a
    favour that reads like one of them is taken for a question about the work. The favour card serves
    no goal, blocks nothing, and sits after every card of the work. The app MUST keep
    what it asked, so the same favour is not asked again, and MUST let the herder switch the asking off;
    once off, it is never asked again until the herder switches it back on.

### Something's off, and telling the makers

16. *Something's off* (rule 3) MUST be on every card and every step's card, and send the card back to
    the session that asked (or, for a step, to the personal session) with the herder's reasons and
    words. The herder MAY send the same words to the app's makers at the same time.
17. The herder MUST be able to tell the app's makers about a problem with the app itself from every
    screen they use, the phone included (*Tell us*), typed or spoken. A spoken report SHOULD be turned
    into text on the host (AH-8 rule 7) and shown in the box before it goes. The report SHOULD say what
    goes with it, such as the app's version and its recent log, and the herder SHOULD be able to see the
    reports they sent.

### Not a card

18. A question a source the coordinator reads can answer (has someone replied, did something happen) is
    not a decision and MUST NOT be a card: it is a watch on the goal (AH-10 rules 21 to 26), and a card
    comes only with the answer or at the nudge time. A card asking the herder to read a source for the
    coordinator, or to say what it says, MUST NOT be sent (AH-11 rule 16).

## Adopting AH-3

means your app shows cards with these parts and keeps these rules. How you store, sync or notify is
yours.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a card be able to expire, or say by when it needs an answer, and what happens when that passes?
- Is This week's order (AH-2 rule 48) the right order for cards, or should the herder be able to put
  their own priority on a card?

## Changes

- v0.9: answering several cards by number goes through the talk control (rule 6).
- v0.8: the card whole is laid out by AH-2 rule 51: number and age inside its top, no line over it
  saying where it came from and no footer naming the session that asked; both are kept with the card
  (rule 12). A question a source can answer is a watch, not a card, and no card asks the herder to read
  a source (rule 18).
- v0.6: an answered card stands for its goal's step until the next check (rule 11); every card whole,
  and the same box on every card and its review page (12, 13); cards the app asks itself, the favour
  at most once a month (14, 15); *Something's off* and *Tell us* (16, 17).

- v0.5: a question asked outside a card is raised as one at the next check (rule 9); a card for an
  outward step holds the draft word for word (rule 10).
- v0.4: a card names its goal or says none (rule 7); numbers stay short, by either of two ways (rule 8).
- v0.3: every card offers an answer in the herder's own words, typed and spoken, with the offered
  answers as shortcuts beside it (rule 3).
- v0.3: a card names the goal it serves; numbers are not reused within a period.
- v0.2: open questions.
- v0.1: first draft.
