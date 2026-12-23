# AH-3 The decision card

**Status:** draft · **Since:** v0.1

**Why.** A person runs more sessions than they can watch. Sessions must therefore come to the person,
and only when the person's judgment is needed. The decision card is that one moment, made small enough
to handle from a phone in under a minute.

## What a card is

([mock-up](../mockups/decision-card.svg))

A card is one question from one session to the person. It has:

- **the ask:** one short line, a question the person can answer. It MUST fit on one line of a phone
  screen (about 100 characters).
- **the note:** what the person needs in order to answer *without opening anything else*: what was
  done, what wasn't, what happens on each answer, and what it cost. It SHOULD be readable in 30
  seconds. Every page it mentions MUST be a full, tappable link. The note is Markdown (paragraphs,
  lists, headings, quotes, bold, italic, code and links); the app MUST show it formatted, never as raw
  marks, and a link in it MUST open in the person's browser.
- **up to three answers:** one-tap replies, the likeliest first. Each MUST be a real answer, so
  pressing it means the same as typing it. Four or more is a form, not a card.
- **a review page:** what the person needs to decide well, opened from the card, whenever the note is
  not enough: the recommendation, the evidence, the alternatives and what each answer leads to. A
  decision that needs one MUST NOT be asked without it (AH-4 rules 9 to 11). A pull request, a ticket
  or a tool's own page is not a review page; it goes in the note, or in the review page, as a link.
- **who asked:** which session or work stream raised it, so the answer can go back (AH-5).
- **the goal it serves** (AH-2), or that it serves none, so the person sees what the answer moves.
- **a number:** unique among the open cards and never used again in the same cycle, so several can
  be answered in one line, and an answer that quotes an old number cannot land on a new card.

## Rules

1. One card per decision. A session MUST NOT send a card that only announces or explains another
   card. A card's review page MUST be about that card's question (AH-4), not a document that only
   bears on it.
2. A card MUST state outcomes, not intentions: "deployed, test passed" or "not done: refused because
   …", never "I'm deploying it now".
3. Every card MUST offer an answer in the person's own words, typed and spoken (AH-8 rules 7 to 9),
   beside the offered answers and always on the card, not behind another tap. The offered answers are
   shortcuts, never the only way to answer. The person can always send a card back with "something's
   off".
4. After asking, the session MUST stop and wait on that decision, and carry on only with work that
   does not depend on it.
5. A card the person dismisses is a no. The session MUST NOT ask it again in other words.
6. The person MUST be able to answer several cards in one message by number, for example
   `176 A, 177 merge, 178 later`. The talk control (AH-8 rule 12) takes it: when every part of what
   is said or typed starts with the number of an open card, it answers those cards, a letter picking
   that offered answer, and anything else goes as talk.
7. A card MUST name its goal or say `none`. An app MAY refuse a card that does neither, or one that
   names a goal the current cycle does not have.
8. Numbers SHOULD stay short. An app MAY start each cycle at 1, above any card still open from the
   last one, or keep one counter that never resets: both keep a number unique among the open cards and
   never reused in a cycle.
9. A session that asks the person something in its own output instead of on a card ("OK to send?")
   has still asked. The coordinator MUST find such questions at its next check (AH-10) and raise each
   one as a card, with the session as the asker, so no question waits where the person is not looking.
10. When the answer is a message or another outward step, the note MUST hold the draft word for word,
    where it goes and who it reaches, so a yes is a yes to exactly that text.

### One card per decision, until the next check

11. An answered card stands for its goal's step until the coordinator checks that goal again (AH-10).
    In the meantime the step it asked MUST NOT be asked again on another card, so the person never
    makes the same decision twice.

### The card whole

12. Wherever a card is shown it MUST be whole, and the same on every screen: its number and how long it
    has waited, the ask, the note, its attachments, the way to its review page when it carries one, the
    answers, the person's own words (rule 3) and *Something's off* (rule 16), as AH-2 rule 51 lays out.
    The assignment and goal it serves are said by the headings above it. Where what it asks came from
    (AH-11 rule 15) is kept with the card, not shown as a line over or under it; one quiet line MAY say
    which session gets the answer. When the session that asked has stopped, the note MUST say so, and
    that the answer will start it again (AH-5 rule 1).
13. The box for the person's own words MUST be the same on every card: type, attach a file or a picture,
    or speak, with what was spoken kept as a recording until it is sent. It is the answer box, and works
    as rules 19 to 26 say. The card and its review page share one box: what was started in one is there
    in the other.

### Cards the app asks itself

14. The app MAY ask cards of its own: the first run's (AH-2 rule 36), where an assignment's agents run
    (AH-12 rule 5), a favour (rule 15). They are ordinary cards, with the same parts and answers, in the
    same Your turn, and they serve no goal unless they say one.
15. The app MAY ask the person a favour, such as feedback, a problem report or telling someone who runs
    agents too. It MUST NOT ask before the person has used the app for a week, MUST leave at least 30
    days between two asks, and MUST NOT ask while the first run's card is open. The card MUST say first
    that it comes from the app's makers and is not about the person's goals: among the sessions' own
    cards, a favour that reads like one of them is taken for a question about the work. The favour card
    serves no goal, blocks nothing, and sits after every card of the work. The app MUST keep what it
    asked, so the same favour is not asked again, and MUST have a switch that turns the asking off; once
    off, it is never asked again until the person switches it back on. An app MAY offer the switch only
    to people who pay for it, and then MUST say so where the switch is.

### Something's off, and telling the makers

16. *Something's off* (rule 3) MUST be on every card, and send the card back with the person's reasons
    and words, the way every answer goes (AH-5 rule 1). The person MAY send the same words to the app's makers
    at the same time. What a tap opens, the reasons, and what the agents get back are in
    [AH-14](AH-14-something-off-and-tell-us.md) rules 1 to 16.
17. The person MUST be able to tell the app's makers about a problem with the app itself from every
    screen they use, the phone included (*Tell us*), typed or spoken. A spoken report goes as its
    recording and the makers write it down. The report says what goes with it, such as the app's
    version and its recent log, and the person SHOULD be able to see the reports they sent. How it
    works, and the endpoint that receives it, are in [AH-14](AH-14-something-off-and-tell-us.md) rules
    17 to 33.

### Not a card

18. A question a source the coordinator reads can answer (has someone replied, did something happen) is
    not a decision and MUST NOT be a card: it is a watch on the goal (AH-10 rules 21 to 26), and a card
    comes only with the answer or at the nudge time. A card asking the person to read a source for the
    coordinator, or to say what it says, MUST NOT be sent (AH-11 rule 16).

### The answer box

([mock-up](../mockups/talk-box.svg))

The box on every card (rule 13) and the talk control on every screen (AH-8 rules 12 to 17) are one
box, and work the same way. What the person sends from it is what they made in it: their words as
typed, their voice as recorded, and the files they attached. Turning the voice into text is the host's
job, after the answer has gone.

19. The answer box MUST always be a text field the person can type into, with the microphone and the
    paperclip beside it, in every state: empty, while recording, with a recording kept, and with files
    attached. The one exception is the talk control on a phone, which MAY take voice and files only
    (AH-8 rule 17).
20. The person MUST be able to hold the microphone to talk and let go to stop, or tap it once to start
    and tap it again to stop. Either way, stopping keeps the recording in the box. It does not send it,
    and it does not turn it into text in the field.
21. With a recording kept, the box MUST show it as a recording, with its length and a way to play it
    back, and MUST offer:
    - **Add more:** record again and join the new part onto the end, so one recording goes. Cancelling
      while adding more throws away only the new part.
    - **Discard:** throw the recording away. What was typed and attached stays.
    - attaching a file or a picture, and typing;
    - **Send.**
22. The control that throws a recording away MUST say *Discard*, or the same word in the person's
    language, not *Record again* or *Say it again*: it says what happens to what was said, and
    recording again is what the microphone is for.
23. The person MUST be able to attach files and pictures to any answer, typed or spoken, at any point
    before it is sent: before recording, while recording, and while a recording is kept. Attaching
    never discards a recording, and recording or discarding never drops a file.
24. What is sent is what the box holds, as one answer: the recording as it was recorded, the words
    typed and the files attached, any of them alone or together. The screen MUST NOT turn the recording
    into text before it goes, and MUST NOT make the person wait for text before Send works. A spoken
    answer is the recording, not a transcript of it.
25. The host that receives the answer turns the recording into text (AH-8 rule 7) and only then hands
    the words to the coordinator (AH-5 rule 1): what was typed first, then what was said, with the
    files named. The files are kept on the host, and each is named by where the coordinator can read
    it there. This MUST be the same whichever screen sent it: the desktop app on the host itself, a
    phone or tablet through the platform's cloud, or any screen through a relay (AH-13). No screen sends
    the session words the host has not written from the recording, and none sends the session a
    recording.
26. Until the words exist, the card MUST show that it was answered with a recording and that its words
    are being written, with the recording's length (*Answered · 1:42 recording · writing it down*), and
    the person MUST NOT be able to answer it a second time. If the recording cannot be turned into text
    and nothing was typed, the card MUST open again and say why, with the recording still there to play.
    A recording kept in a box but not yet sent SHOULD survive the box closing and the app quitting, until
    it is sent or discarded.

### Steps the agents take

27. A card MUST NOT ask the person to carry out a step the agents can take themselves, such as pressing a
    button, merging, marking something ready or sending. It asks whether the agents may take it (AH-7
    rule 7), and they take it on a yes. Signing in and paying stay the person's (AH-7 rule 7).

### Taking a card back

28. A session MAY withdraw a card nobody needs answered any more, for example one a newer card
    replaces, saying why. It leaves Your turn, keeps its number, and shows in Follow-up as withdrawn,
    with why (AH-5 rule 6). The card records when and why it was withdrawn, and by which session. An
    answered card cannot be withdrawn.

### Hearing nothing

29. While recording, the answer box MUST show what the microphone hears, as a level that rises and falls
    with the sound (a meter, or a waveform), so the person sees that it is working. The phone shows
    the same. When the microphone has given nothing at all for a few seconds after recording starts,
    the box MUST say so while it is still recording (*The microphone hears nothing*), not only after it
    stops. The note MUST wait out the moment a microphone takes to start giving sound, and a pause in
    speech never brings it.
30. A recording, or a part added to one (rule 21), that was silent all through MUST NOT be sent as the
    person's words: the box keeps nothing of it and says why. When the host's text for a recording is
    only what a transcriber writes for silence or noise (one short phrase, such as *Thank you.*, alone or
    said over and over), it MUST NOT go to the coordinator as the person's words either: the card opens
    again with the recording still there to play, and says why (rule 26).

### A recording that survives

31. While recording, the device recording it MUST write the audio to disk as it goes, so a quit, a
    crash or a restart loses at most the last few seconds. On the next start, a take that was being
    recorded MUST come back in its box as a recording kept (rule 21: its length, play, *Add more*,
    *Send* and *Discard*), marked that it was cut off when the app stopped. A take that cannot be read
    back MUST NOT stop the box from sending: the box says it could not be read, keeps the file, and
    still sends what was typed and attached. The app MUST NOT restart itself, for an update or anything
    else, while a recording is being made.

## Adopting AH-3

means your app shows cards with these parts and keeps these rules. How you store, sync or notify is
yours.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a card be able to expire, or say by when it needs an answer, and what happens when that passes?
- Is This week's order (AH-2 rule 48) the right order for cards, or should the person be able to put
  their own priority on a card?

## Changes

- v0.55: the favour is asked after a week of use and then at least 30 days apart, and an app may offer
  the switch that turns it off to people who pay (rule 15); a card may say which session gets the answer
  (12).
- v0.46: the microphone's level may be shown as a meter that rises and falls with the sound, not only
  as a waveform moving sideways (rule 29).
- v0.39: the box shows what the microphone hears as a waveform moving sideways while recording, and
  says when the microphone has given nothing at all for a few seconds after it starts (rule 29); silence, or a transcriber's phrase for it, is never sent as the herder's words (30); a take being recorded survives a quit, a crash or a restart,
  and the app never restarts itself mid-recording (31). From three
  spoken answers that were silence all through, one written down as *Thank you.* and delivered.
- v0.18: a card's review page is about its question (rule 1); a card never asks the herder to take a
  step the herd can take (27); withdrawing a card nobody needs answered (28).
- v0.15: the note is Markdown, shown formatted, its links opening in the browser; a pull request, a
  ticket or a tool's page is not a review page; an answer's files are named by where the coordinator
  reads them on the host (rule 25).
- v0.14: a card carries a review page whenever its decision needs one (AH-4 rules 9 to 11), not
  only for a draft; rule 12 shows it whenever the card carries one.
- v0.13: *Something's off* and *Tell us* are spelled out in AH-14 (rules 16 and 17 point to it); a
  spoken report goes as its recording and the makers write it down, instead of the host writing it into
  the box before it goes (rule 17).
- v0.12: the answer box (rules 19 to 26): always a text field; hold, or tap to start and tap to stop;
  a finished recording is kept as a recording, with *Add more*, *Discard* (not *Record again*),
  attach and Send; files with any answer, a recording kept or not; what goes is the recording, and the
  host writes its words before the coordinator gets them, from the desk or through the relay alike.
  Rule 13 points to it.
- v0.11: no step's card any more (AH-2 rule 52): rules 11 and 16 speak of cards only.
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
