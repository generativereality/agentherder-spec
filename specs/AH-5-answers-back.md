# AH-5 Answers back

**Status:** draft · **Since:** v0.1

**Why.** An answer that does not reach the session that asked is worse than no answer: the herder
believes it is handled. And a herder who answered needs to see what came of it, not what was meant to.

## Rules

1. An answer MUST reach the coordinator of the card's assignment (AH-1), with the card and the stream
   it was asked for. The coordinator MUST get the herder's words, as said, to the stream that owns the
   question, even if that stream has stopped since, or act on them itself. It MAY resume the stream,
   or start a new session with its history. While the coordinator cannot be reached, the card MUST
   show its answer as waiting to be delivered.
2. A typed or spoken answer MUST count the same as a tapped one. A spoken answer travels as its
   recording, and the host turns it into text before the words reach the coordinator (AH-3 rules 24
   and 25). It MUST be kept with the card both as the recording and as its text, and the herder MUST be
   able to play the recording next to the text, so a word heard wrong can be caught.
3. Once answered, the card closes. A change of mind is a new message from the herder, never an edit
   that silently changes what was done.
4. After acting on an answer, the stream MUST report the outcome where the herder will see it: done
   and checked, or not done and why. A failure written only to a log the herder never reads does not
   count as reported.
5. If the answer cannot be carried out as given, the stream MUST say so on a new card with what it
   can do instead, and MUST NOT carry out something else in its place.
6. The herder SHOULD be able to see, for any card, what was answered, when, and what came of it.
7. When the herder says no, or sends a card back, the reason SHOULD be kept where the stream reads it
   before its next piece of similar work, so the same correction is never needed twice. A card sent
   back with *Something's off?* carries its reasons, each with what to do, and the coordinator passes
   them on whole (AH-14 rules 9 to 13).

## Adopting AH-5

means answers always reach the stream that asked, every answer is acted on or refused visibly, and the
herder sees the outcome.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- What should happen to an answer that arrives after the stream has moved on, or after the brief it
  belonged to was dropped?

## Changes

- v0.13: a card sent back with *Something's off?* goes like any answer, with its reasons and what to
  do for each, passed on whole (rule 7, AH-14).
- v0.12: a spoken answer travels as its recording and gets its words on the host (rule 2, AH-3 rules
  24 and 25).
- v0.9: every answer goes to the assignment's coordinator, which gets the herder's words to the
  stream that owns the question (rule 1).
- v0.2: the reasons behind a no are kept for next time (rule 7); open questions.
- v0.2: a spoken answer keeps its recording beside its text.
- v0.1: first draft.
