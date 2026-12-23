# AH-13 The relay

**Status:** draft · **Since:** v0.7

**Why.** The agents run on the host (AH-0), and the person decides from wherever they are, usually a
phone (AH-8). The two are often on different networks, and often cannot share an account: a work
laptop may not be allowed the person's personal cloud account, and a company may forbid a VPN. Something
has to carry the cards, the answers and the talk between them, without being able to read them, and
without asking either side to open a door it is not allowed to open. That something is a relay.

## Words

- **Relay:** whatever carries messages between a host and the person's other screens when they cannot
  reach each other directly. A relay may be the platform's own cloud, a service run by the app's maker,
  or one the person or their company runs.
- **Pairing:** one host and one screen that have agreed, through the person, to talk through a relay.
- **Screen:** a phone, a tablet or another computer the person decides from (AH-8 rule 10).

## Rules

### Pairing

1. A screen MUST join a host only through something the person shows or scans on the host, such as a
   code or a link. A code that works once and expires within minutes is itself the confirmation;
   anything that lasts longer MUST also be confirmed on the host. Nothing else pairs them.
2. Pairing MUST NOT need the host and the screen to share a cloud account. Who may use a relay is
   the relay's own choice: it may be open, or ask for a sign-in, such as a company's for its own
   people, or for a device the company manages. Whatever it asks for, the pairing's security never
   rests on it: the pairing secret never reaches the relay (rule 7), and what travels stays sealed
   (rule 6). A relay that asks for a sign-in SHOULD let a pairing be claimed only by the same
   signed-in person who opened it, so a code someone else photographed is of no use to them.
3. Either side MUST be able to unpair. Unpairing ends the pairing on both sides, and the relay drops
   everything it holds for it.

### What travels

4. From the host: the cards waiting for the person (AH-3), the goals view (AH-2), whether the host is
   reachable and at work, and replies to talk. From the screen: answers (AH-5), talk, typed or spoken,
   with the screens seen (AH-8 rules 12 to 17), and that a reply was seen or undone.
5. The same things MUST travel whatever the relay, so the person sees the same agents on every screen
   (AH-8 rules 10 and 18), whichever relay a pairing uses.

### The relay cannot read it

6. What travels MUST be sealed between the paired devices. The relay MUST NOT be able to read it, change
   it, or replay or reorder it without the devices noticing.
7. The relay MUST NOT be able to put itself in the middle of a pairing: what the person shows or scans
   carries a secret the relay never sees.
8. This holds for every kind of relay, the platform's cloud included: where a cloud offers fields its
   operator cannot read, with keys that stay on the person's own devices, the app SHOULD use them.
9. What a relay can see MUST be stated to the person: which opaque pairing ids exist, the sizes and
   times of messages, and the addresses they come from, and, where the relay asks for a sign-in,
   who signed in. Anything more, such as what a wake needs (rule 20), MUST be stated where it is
   used.

### Delivery

10. Messages MUST arrive in order, at least once, and nothing is applied twice.
11. A device that was away MUST catch up when it returns.
12. When a relay had to drop messages before they were received, both devices MUST notice it: the host
    sends its whole state again, and the screen sends again the answers and talk not yet applied.
13. A new card MUST reach an open screen within seconds. A relay MUST NOT depend on the devices asking
    it again and again for news: a device holds a connection open and the relay passes messages down it
    as they arrive. Where a network does not allow that, a device MAY ask every few minutes instead.
14. When a screen has not heard from its host for a while, it MUST say so, and say when it last heard
    (AH-8 rule 4).

### Keeping and forgetting

15. A relay MUST keep a message only until it is received, up to a stated limit, and MUST forget a
    pairing nobody has used for a stated time. Both limits MUST be stated to the person.
16. A relay MUST state its size limits per message and per voice recording, and SHOULD limit how fast
    new pairings can be opened.

### Choosing the relay

17. The person MUST be able to choose which relay a pairing uses: the platform's cloud, the app maker's
    relay, or one run by the person or their company. What the person shows or scans names the relay,
    and the screen MUST use the relay it names.
18. Every screen MUST show which relay each pairing goes through.
19. A relay MUST work over ordinary outgoing HTTPS from both sides: no open port on the host, and no VPN
    needed, though one may be used.

### Waking a closed screen

20. A relay MAY wake a closed screen when something new waits, where the platform allows it. A wake MUST
    carry no content: only that there is something new, at most how many cards, and, for a single card,
    a random id that says nothing about it, so that a tap opens that card.
21. On platforms where only the app's own maker can wake its app, a relay run by anyone else cannot wake
    it. The app MUST say so when such a pairing is made: the screen updates only while it is open. A
    person who builds their own app from this spec, under their own developer account, can have their
    own relay wake it.

## A format that works

Rules 1 to 21 say what any relay does. This section describes one way to do it, so that hosts, screens
and relays from different makers can work together. An app MAY use another format between its own
devices; to talk to other implementations it SHOULD use this one.

### What the person shows or scans

A version byte (`1`), a pairing id (16 random bytes), the host's public key for X25519 (32 bytes), a
pairing secret (32 random bytes) and the relay's address, joined in that order and written in base64url.
It MAY be put after the `#` of a link, so that a phone's camera opens the app with it, and so that the
web server the link points to never receives it.

### The seal

- **Claiming:** the screen proves it scanned the code with a claim code derived from the pairing secret
  with HKDF-SHA256. The relay sees the claim code, never the secret. A code nobody claimed expires after
  a short time (minutes).
- **Keys:** the screen sends its own X25519 public key in a first sealed *hello*. Both sides agree a
  shared secret by X25519 and derive one key for each direction with HKDF-SHA256, salted with the
  pairing secret. The host accepts the pairing only if the hello opens, so a relay without the pairing
  secret cannot stand in the middle.
- **Each message:** sealed with ChaCha20-Poly1305 under a random 96-bit nonce, with the pairing id and the
  message's header bound as associated data. Each direction numbers its messages inside the seal.
- **Two numbers, two jobs:** the relay numbers what it holds, to order delivery and acknowledgement
  (*Send*, *Read*, *Acknowledge*). The sealed number, which the relay cannot forge, is the one a device
  checks for rule 10: it refuses a number at or below the last it applied, and treats a gap as a drop
  (rule 12).
- **Voice recordings and other files** are sealed the same way, with their id bound, and travel beside
  the messages, which refer to them by id.
- **On the device,** keys are kept where only the person's own account on that device can read them, and
  are not synced to other devices.

### The bytes

One worked version of the seal, which a second implementation has checked against the test vectors in
[`vectors/AH-13-relay-v1.json`](../vectors/AH-13-relay-v1.json):

- **Claim code:** HKDF-SHA256 with the pairing id as salt, the pairing secret as input and the label
  `agent-person relay v1 claim` as info, 32 bytes.
- **Direction keys:** HKDF-SHA256 with the pairing secret as salt, the X25519 shared secret as input, and
  as info the label `agent-person relay v1 keys` followed by the pairing id, the host's public key and
  the screen's public key: 64 bytes, the first 32 for host to screen, the next 32 for screen to host.
- **Envelope:** a header, then the 12-byte nonce, then the ciphertext with its 16-byte tag. The
  associated data is the pairing id followed by the header. Every header starts with the version (`1`),
  the kind and the direction (`1` host to screen, `2` screen to host), then:
  - kind `1`, the *hello* (screen to host): the screen's 32-byte public key;
  - kind `2`, a message: its sealed number, an unsigned 64-bit integer, big-endian;
  - kind `3`, a file: its 16-byte id.

### What is inside a message

A list of changes to documents. Each document is a list of blocks, one block per line, so a small change
moves a small message. A change names the collection and the document, and carries operations on its
blocks: **add** (a whole block), **edit** (a whole block, replacing the one with its id), **move** (a
block id and its new place) and **delete** (a block id). A change MAY instead carry the whole document,
which is how a host sends its whole state again (rule 12).

### The documents that travel

| Document | From | One block is | It carries |
|---|---|---|---|
| Cards waiting | Host | one card | what AH-3 says a card shows: the question, the note, the answers offered, the review page with the pictures it shows (AH-4 rule 16), who asked, when, and whether it is answered |
| Answers | Screen | one answer | the card it answers, the words typed, a voice recording's id, or both, attached files' ids, when (AH-5, AH-3 rule 24) |
| Talk | Screen | one thing said | the words typed, a voice recording's id, or both, attached files' ids, the screens seen in order (AH-8 rule 14), when; or that a reply was seen, or undone |
| Talk replies | Host | one reply | what the agents said back, and to which talk |
| Goals view | Host | the whole view | the goals view of AH-2 as one structured document, replaced whole when it changes |
| Presence | Host | one line | that the host is reachable, when it last was, and whether the agents are at work |

### What the relay answers

All over HTTPS, under a path versioned `/v1/`. After opening or claiming, each device proves who it is
with its own device secret; the relay keeps only a hash of it.

- **Open** a pairing (the host), with its device secret and the claim code.
- **Claim** it (the screen), once, with the claim code and its own device secret.
- **Send** a sealed message; the relay answers with its number.
- **Read** the messages after a number, a page at a time, with what the relay dropped unread (rule 12).
- **Listen:** hold one connection open, over which the relay passes each new message as it arrives
  (rule 13).
- **Limits:** what the relay allows (sizes, how long it keeps a message and a pairing, how long a claim
  code lasts) and the address to listen on, so the code the person scans carries a single address.
- **Acknowledge** up to a number; the relay then deletes those messages.
- **Put, get and delete** a sealed file.
- **Register for wakes** (the screen), where its platform has them (rules 20 and 21).
- **Unpair:** the relay drops everything for the pairing.

## Adopting AH-13

means a person can reach their agents from any screen, through a relay they choose, on networks and
devices that do not share an account, and nobody but the person's own devices can read what passes.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a relay run by someone else be able to ask the app maker's wake service to wake a screen, by
  proving it is paired with it, so that a self-hosted relay can wake the maker's app without learning
  more than "wake this screen"?
- How should one host pair with several screens at once: one pairing each, or one pairing shared?
- How long should a relay keep a message nobody received, and a pairing nobody used? One relay in use
  today keeps both for a year.

## Changes

- v0.55: scanning a one-time code is the confirmation (rule 1); a wake may carry one card's random id,
  so a tap opens the right card (20).
- v0.22: the bytes of the seal, with test vectors, its labels named for the spec; two numbers, two
  jobs (the relay's orders delivery, the sealed one guards rule 10); a relay that asks for a sign-in
  lets only the person who opened a pairing claim it (rule 2); the relay names its listening address
  in its limits.
- v0.14: a card's review page travels with it, pictures included (AH-4 rule 16).
- v0.12: an answer or a talk carries the words typed and a recording together when the herder made both;
  the recording travels as itself, and the host writes its words (AH-3 rules 24 and 25).
- v0.9: who may use a relay is the relay's own choice, and the pairing's security never rests on it (rule 2); a relay that asks for a sign-in says so (rule 9).
- v0.7: first draft, answering AH-8's open question on how a phone reaches a host on another network.
