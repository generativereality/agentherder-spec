# AH-4 The review page

**Status:** draft · **Since:** v0.1

**Why.** A line in a chat is enough for "merge" or "send", and not for a decision that needs context
to make at a high level. The review page is what lets the herder decide such things quickly, on any
screen, without opening the code.

## What a review page is

A page a session writes for one decision. It opens with the decision and the recommendation, then
gives the herder just enough to agree or disagree. ([mock-up](../mockups/review-page.svg))

## Rules

1. One page per decision, linked from its card (AH-3). Its address MUST stay the same until the card
   is answered.
2. The page MUST open with what is being decided and the recommended answer, in a few lines.
3. It MUST say what was done, what was checked and how (a test that ran, a screenshot, a link to the
   live thing), and what was *not* done. A claim the session did not check MUST be marked as unchecked.
4. When there are options, each MUST be whole: something the herder can pick as it stands, never parts
   to assemble. The recommended one comes first, then two or three real alternatives.
5. Each option SHOULD say what it costs (money, time, what it rules out).
6. The page MUST read well on a phone: narrow screens, images small enough to load on a mobile
   connection, every link full and tappable.
7. The page MUST NOT need the herder to run anything, sign in to a tool or read code to decide.
8. The herder MUST be able to answer the card from the page itself, with the card's answers and the
   card's own box (AH-3 rule 13), and *Something's off?*, which takes a passage selected on the page
   with it, quoted (AH-14 rules 1 and 5). The page MUST stay open while the screen behind it updates
   (AH-8 rule 19).

## Adopting AH-4

means your app's review pages open on the decision, show what was checked, offer whole options, and
work on a phone.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- What should a review page hold for work that is a video, a sound or a running app, rather than text
  and pictures?

## Changes

- v0.13: *Something's off?* on the page, with a selected passage quoted (rule 8, AH-14).
- v0.6: the card is answered from its review page, with the card's own box (rule 8).

- v0.2: open questions.
- v0.1: first draft.
