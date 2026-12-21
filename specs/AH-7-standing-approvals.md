# AH-7 Standing approvals

**Status:** draft · **Since:** v0.1

**Why.** Asking about everything floods the person; asking about nothing lets a session merge, send or
spend what the person never saw. Standing approvals are how the person decides once, narrowly, so the
same question is not asked fifty times. A standing approval is one kind of ruling (AH-18), kept and
shown with the others.

## The default

Anything that leaves the person's own machine or cannot easily be undone needs a yes on a card
(AH-3): merging to the main branch, deploying to production, sending a message, publishing, deleting
what cannot be restored, and spending money.

## Rules

1. A standing approval MUST name one kind of action and its scope, for example *"merge dependency
   updates that pass the tests, in this repo"*. "Do what you think is best" is not a standing approval.
2. Every standing approval MUST be written down with when it was given and the person's own words.
3. The person MUST be able to see every standing approval in one place and withdraw or narrow any of
   them; the change takes effect at once.
4. Actions taken under a standing approval MUST be logged, and SHOULD be listed to the person at the
   next review.
5. Some actions are never standing: spending money, contacting someone for the first time, and
   anything done in the person's name to people who have not heard from them before. Each needs its
   own yes.
6. When unsure whether an action falls inside a standing approval, a session MUST ask.
7. When a session is refused a step it needs, by the app, the system or another tool, it MUST turn
   that into a card asking for that one step by name, with what it is for. A card MUST NOT ask the
   person to run a command, handle a key or password, or carry out the step themselves. Signing in and
   paying stay the person's, and the card says so in plain words.

## Adopting AH-7

means your app asks before anything leaves the machine or can't be undone, unless the person wrote a
narrow standing approval for it, and shows the person every such approval and what was done under it.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- How far should one approval reach: one session, one stream, every session the person runs?
- What may a session do in a service the person is signed in to, and how does the person see what it did
  there?

## Changes

- v0.23: a standing approval is one kind of ruling (AH-18).
- v0.2: a refused step becomes a card asking for that step, never a command for the herder to run (rule
  7); open questions.
- v0.1: first draft.
