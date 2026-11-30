# AH-3 The decision card

**Status:** draft · **Since:** v0.1

**Why.** A herder runs more sessions than they can watch. Sessions must therefore come to the herder,
and only when the herder's judgment is needed. The decision card is that one moment, made small enough
to handle from a phone in under a minute.

## What a card is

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
   `176 A, 177 merge, 178 later`.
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

## Adopting AH-3

means your app shows cards with these parts and keeps these rules. How you store, sync or notify is
yours.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a card be able to expire, or say by when it needs an answer, and what happens when that passes?
- How are cards ordered when many are open: oldest first, by what waits on them, or by the herder's own
  priority?

## Changes

- v0.5: a question asked outside a card is raised as one at the next check (rule 9); a card for an
  outward step holds the draft word for word (rule 10).
- v0.4: a card names its goal or says none (rule 7); numbers stay short, by either of two ways (rule 8).
- v0.3: every card offers an answer in the herder's own words, typed and spoken, with the offered
  answers as shortcuts beside it (rule 3).
- v0.3: a card names the goal it serves; numbers are not reused within a period.
- v0.2: open questions.
- v0.1: first draft.
