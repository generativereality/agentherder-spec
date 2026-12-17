# AH-4 The review page

**Status:** draft · **Since:** v0.1

**Why.** A line in a chat is enough for "merge" or "send", and not for a decision that needs context
to make at a high level. The review page is what lets the herder decide such things quickly, on any
screen, without opening the code.

## What a review page is

A document a session writes for one decision, in Markdown, kept with the sessions' files beside its card.
It opens with the decision and the recommendation, then gives the herder just enough to agree or
disagree. The live things it rests on (a pull request, the running site, a dashboard) are links inside
it, never the page itself. ([mock-up](../mockups/review-page.svg))

It is the session's work as much as the work it asks about. A card says what is asked; the review page
holds everything needed to answer it well: the recommendation, the evidence and context behind it, the
alternatives, and what each answer leads to. The herder opens it from the card, wherever they are, and
answers there.

## Rules

1. One page per decision, linked from its card (AH-3). It MUST stay the same document until the card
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

### When a decision needs one

9. When a decision needs more than the card's note to be taken well, the session MUST write a review
   page before it asks, and the card MUST carry it. That is at least: approving a plan, a draft, a
   message or a page for others, or a piece of finished work; choosing between options; a choice built
   on a comparison or a table; and anything the herder would otherwise have to go and look at
   somewhere else (a pull request, a branch, a file, a filled-in form, a live site) in order to judge.
10. A link to a pull request, a branch, a file or a folder is not a review page. The page MUST carry
    what the herder needs from it (what changed, the text, the screenshot), with the link beside it for
    anyone who wants to go further.
11. A card that asks such a decision without a review page is a defect, like a card without its
    question. An app SHOULD refuse such a card when it is asked, saying what is missing, for example
    when its note holds a table or is too long to read in 30 seconds (AH-3). The coordinator MUST raise
    one it finds at its next check (AH-10) and have the session ask again with a page.

### What it holds

12. Beyond rules 2 to 5, the page MUST hold the context the decision rests on, not only point to it:
    the facts and numbers, the source's own words quoted with where they came from, screenshots or
    pictures of what is judged. A link takes the herder further; it is never the only way to see the
    evidence.
13. The page MUST say what each answer the card offers leads to: what the agents do next on it, what it
    costs, and what cannot be undone.
14. The page SHOULD hold only what bears on the decision. Logs, full diffs, raw research and earlier
    versions go last, under their own heading, or behind links, so the decision never depends on
    reading them.

### Reaching it from the card

15. The review page MUST open from its card in one step, on every screen where the card is shown, the
    phone included: in Your turn, on a goal's page, and from a notification that opens the card. How it
    is shown (a sheet or modal over the card, a view inside the app, its own window, or a web page) is
    the app's choice. It MUST NOT need a browser sign-in, a file path or a desktop to open. The app
    MUST show the page itself, formatted, never a live site in its place; a link inside it opens in the
    herder's browser while the card stays open to be answered.
16. The page travels with its card, the way the card's other parts do: through the platform's cloud, a
    relay (AH-13) or the host itself, with the pictures it shows, within rule 6's sizes. A screen that
    has the card but not its page yet MUST say the page is on its way, not show the card as if it had
    none. Once on a screen, the page MUST still open while the host cannot be reached, for as long as
    the card is shown there (AH-8 rule 4).
17. Everything rule 8 offers on the page (the card's answers, its box, *Something's off?* with a
    selected passage quoted) MUST be there on every screen the page opens on, the phone included.

## An example

One way for a session to write review pages is
[review-md](https://github.com/generativereality/review-md), an open-source skill and command for
agents: the session writes the page as Markdown beside its work, and review-md turns it into one
self-contained page that reads on a phone, with pictures, diagrams and callouts. For work with
options to pick from, the content studio skill's
[guide to showing work for a pick](https://github.com/generativereality/content-studio/blob/main/skills/content-studio/references/review.md)
is one take on rules 4 to 6 and 12: one finished recommendation first, a few whole alternatives, each
sample labelled with what it cost, images small enough for a phone. Neither is required. Any way of
writing and showing the page that keeps these rules is as good.

## Adopting AH-4

means your sessions write a review page whenever a decision needs one, and your app's review pages open
on the decision, show what was checked and what each answer leads to, offer whole options, open from
the card on every screen, and work on a phone.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- What should a review page hold for work that is a video, a sound or a running app, rather than text
  and pictures?
- When a session revises the page while its card is open, should the open card take the new version
  (and say so), or should the session ask a new card?

## Changes

- v0.15: a review page is a Markdown document kept with the herd's files, with the live things it
  rests on as links inside it (rule 1); the app shows the page itself, formatted, and its links open
  in the browser while the card stays open (rule 15).
- v0.14: when a decision needs a review page, and that a card without one is a defect (rules 9 to 11);
  the context and what each answer leads to (12 to 14); opening it from the card on every screen, the
  phone included, however the app shows it, with the card offline and over a relay (15 to 17); an
  example way to write one.
- v0.13: *Something's off?* on the page, with a selected passage quoted (rule 8, AH-14).
- v0.6: the card is answered from its review page, with the card's own box (rule 8).

- v0.2: open questions.
- v0.1: first draft.
