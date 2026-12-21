# AH-0 What this is

**Status:** draft · **Since:** v0.1

The Agent Herder open spec describes what an app for keeping track of your goals and running AI coding
agents towards them does for the person running it: what they see, what they decide, and how the agents come to them. It holds the UX
and the method. It holds no source code and says nothing about how to build it. Anyone may build an
app that follows it, adopt part of it in an app they already have, or propose a change to it.

## What the app shows is the agents' picture

The goals, the roadmap and the status an app following these specs shows are not the person's plan as
the person holds it. They are what the agents understood: the context its sessions have, written by them
and mirrored back. A large part of the person's work is keeping that picture true: saying *no, you misunderstood
this, the goals this week are these*, and telling the agents when things change, until the picture
matches what is real and the sessions can do their work accurately. So a goal's page and the roadmap
say whose picture they are, who wrote them and when they were last checked. The person corrects them
the way they say everything else: by talking, with the goal or phase open, and the agents rewrite it
and say what changed. Nobody confirms goals one by one; the agents ask only when it is unsure (AH-2
rules 63 to 67).

## The cycle starts with its demo

A cycle's goals are drafted as the demo that will end it: a status slide with every goal, and one
slide per goal saying what will be shown in production. The deck is how the goals' state is shown, so
the agents' loop runs through the goals and the deck together. All through the cycle the agents work to fill
those slides with real proof, and the empty ones are the gaps. At the end the person presents the deck
from the app, and the next cycle's deck is drafted, carrying what didn't land. The same loop
prepares any meeting, slides or material the person asks for: what will be shown is drafted first,
filled with proof up to the deadline, then presented or sent once the person says yes (AH-15).

## The screens

An app that adopts these specs is a handful of screens around one loop: the cycle's goals, shown as the
deck that will be demoed (AH-15), what waits on the person, and what came of what they said. Their order
says what to do first, and AH-19 sets it:

- **Your week:** *This week* (AH-2, AH-15), the main screen: the week's overview, then a slide per
  goal; *Today*, today's meetings and what is due; *Your turn* (AH-2, AH-3), every card waiting on the
  person; *Follow-up* (AH-5, AH-11), what came of everything the person said and
  everything that came in for them, in one list.
- **Why we do it:** *Why* (AH-16), what each goal, card and session serves.
- **Behind the scenes:** *Activity* (AH-1), your agents at work.
- Settings at the bottom, and anything still being tried (a Roadmap, say) under *Experimental*.

A person who wears several hats picks one at the top of the menu, and a meeting followed live shows
there too.

The talk control is on every one of them (AH-8).

## Words

- **Person:** the person keeping track of their goals and running AI coding agents towards them. Every spec is written from their side.
- **Session:** one AI coding agent at work, with its own copy of the files.
- **Work stream:** one line of work towards a goal, carried by one session at a time.
- **Coordinator:** the session that drives the others in one assignment (AH-1, AH-2).
- **Assignment:** a party that expects things of the person: a job, a client, a company of their own,
  or their own life and family, with its own goals and coordinator (AH-2).
- **Personal session:** the one session above every assignment, which holds the person's personal
  context and splits what they say across assignments (AH-2).
- **Cycle:** the stretch an assignment plans in, again and again, each ending with its demo; for many
  teams a week (AH-2, AH-15).
- **Phase:** several cycles of one assignment, with ending lines in pencil until they are true
  (AH-2).
- **Card:** one question from a session to the person (AH-3).
- **Review page:** what a session writes when a card's note is not enough to decide well: the
  recommendation, the evidence, the alternatives and what each answer leads to, opened from the card
  (AH-4).
- **Standing loop:** work a session does again and again to hold a standing goal, on the app's clock
  and woken by forwarded events (AH-9).
- **Check:** one pass by the coordinator over the sessions and their goals, run on a clock (AH-10).
- **Commitment:** a goal the person promised others, as part of a plan their team agreed (AH-2).
- **Source:** a place outside the sessions where work for the person arrives, such as meetings or the team
  chat (AH-11).
- **Host:** the machine the sessions run on, the person's own desktop or one in the cloud. The person's
  phone and other screens reach the sessions through it.
- **Session host:** where on the host a session runs: in the app itself, or a tab or session host the
  person already uses (AH-12).
- **Account:** the account with the AI provider a session runs under (AH-12).
- **Your turn:** the one place the person answers: everything that waits on them, by assignment and
  goal (AH-2).
- **Talk control:** the one control on every screen for speaking to the agents (AH-8).
- **Something's off:** the link on every card that sends it back to the agents with the person's reasons
  (AH-14).
- **Maker:** whoever builds and ships the app the person uses. *Tell us* on every screen reaches them
  with a problem report (AH-14).
- **Deliverable:** something to be shown or sent to an audience by a deadline: the cycle's demo, a
  meeting, slides or material sent. It is prepared as a deck (AH-15).
- **Demo deck:** the state of the cycle's goals, shown as slides: a status slide, then one slide per goal with what will
  be shown and its proof (AH-15).
- **Hat:** a role the person plays within one assignment, with its own goals and sources, sharing the
  assignment's coordinator, cycle and levels (AH-2).
- **Follow-up:** everything the person said to the agents and everything that came in for them from
  other people, in time order, with each step taken on it and whether it is done (AH-5, AH-19).
- **Why:** the view of what every goal, card and session serves, up to the levels the team's own
  documents name (AH-16).
- **Activity:** every session at a glance, and the agents' work as it happens (AH-1).
- **Ruling:** something the person said about how the agents work from now on, kept in their own
  words where every session reads it (AH-18).
- **Picture:** what the app shows of the goals, the roadmap and their state: the agents' understanding,
  which the person corrects by talking with it open (AH-2).

The words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119: a MUST is what adopting a spec
promises, a SHOULD is strong advice, a MAY is left to you.

## The specs

| Id | Spec | Status |
|---|---|---|
| AH-0 | [What this is](AH-0-what-this-is.md) | draft |
| AH-1 | [Your agents](AH-1-your-agents.md) | draft |
| AH-2 | [Goals](AH-2-goals.md) | draft |
| AH-3 | [The decision card](AH-3-the-decision-card.md) | draft |
| AH-4 | [The review page](AH-4-the-review-page.md) | draft |
| AH-5 | [Answers back](AH-5-answers-back.md) | draft |
| AH-6 | [Queues and briefs](AH-6-queues-and-briefs.md) | draft |
| AH-7 | [Standing approvals](AH-7-standing-approvals.md) | draft |
| AH-8 | [Away from the desk](AH-8-away-from-the-desk.md) | draft |
| AH-9 | [Nightly runs](AH-9-nightly-runs.md) | draft |
| AH-10 | [The check](AH-10-the-check.md) | draft |
| AH-11 | [What comes in](AH-11-what-comes-in.md) | draft |
| AH-12 | [Where your agents run](AH-12-where-your-agents-run.md) | draft |
| AH-13 | [The relay](AH-13-the-relay.md) | draft |
| AH-14 | [Something's off, and Tell us](AH-14-something-off-and-tell-us.md) | draft |
| AH-15 | [The demo, and every deliverable](AH-15-the-demo.md) | draft |
| AH-16 | [Why](AH-16-why.md) | draft |
| AH-17 | [Quota](AH-17-quota.md) | draft |
| AH-18 | [Rulings](AH-18-rulings.md) | draft |
| AH-19 | [The screens](AH-19-the-screens.md) | draft |
| AH-20 | [What every session can do](AH-20-what-every-session-can-do.md) | draft |

Plain wireframes of the screens the specs describe are in [mockups](../mockups/). They show what is on
a screen and where, not how it should look.

## Versions

The whole set has one version: v0.1, v0.2, and so on. Each spec has a status, **draft** (it may still
change in any way) or **stable** (it changes only by adding, or by a new major version), and its own
list of changes at the end. A spec's id never changes and is never reused.

## Adopting

You adopt a spec by saying which specs your app follows, at which version, for example *"follows AH-3
and AH-5 of the Agent Herder open spec v0.1"*. That is a promise to keep every MUST in those specs.
How you store, sync, notify or draw anything is yours. Instructions your app gives its sessions
SHOULD name the version they follow (AH-18 rule 12). You may adopt one spec or all of them.

## Contributing

Open an issue to report something unclear, wrong or missing, or to propose a new spec. Send a pull
request to change the text. A new spec starts as an issue, so its scope is agreed before it is written.
Each spec ends with *Open questions*: what it has not decided yet, and a good place to start.
By contributing you agree that your contribution is published under this spec's licence.

## Licence

[CC BY 4.0](../LICENSE). You may copy, adapt and use the specs for any purpose, in a paid or closed app
too, as long as you credit *"Agent Herder open spec, https://agentherder.com/spec"*.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- How should an app say it keeps only part of a spec (some rules of AH-3, not all)? By rule number, or
  should specs be split smaller?
- Is a self-check per spec worth having (a list a builder can test their app against), and should apps
  that adopt the spec be listed somewhere?
- Can several people share one set of agents, and what changes when they do (whose card is it, who may set
  goals)?

## Changes

- v0.47: several apps on one computer: each app's Quota and paused work are its own, a host app sees
  every app's grouped by app, a shared plan's fullness names the app whose work fills it (AH-17 rules 16 to 19).
- v0.46: the agents write to the team's place as a teammate does, as changes for the team to review
  (AH-2 rule 59); life and family stays one example of an assignment, with no rule of its own (AH-2);
  the microphone's level may be shown as a meter (AH-3 rule 29).
- v0.44: an assignment can be the person's own life and family (AH-2 rule 84).
- v0.42: Follow-up holds what came in as well as what the person said; Activity is the agents at work.
- v0.41: templates for the abilities every session needs (AH-20 rule 5).
- v0.40: plainer words: *the person* (was *the herder*) and *the agents* (was *the herd*), across every
  spec; *the person running the agents* where another person is named beside them. The name Agent
  Herder stays.
- v0.35: the words *cycle*, for the repeating stretch (was *period*), and *phase*, for a step of the
  roadmap (was *chapter*), across every spec and mock-up.
- v0.34: AH-20 in the table; the word *standing loop*.
- v0.25: the screens are the intended design, set by AH-19, no longer a suggested menu; AH-19 in the
  table.
- v0.23: adds AH-18 *Rulings* and the word *ruling*; an app's instructions to its sessions name
  the version they follow.
- v0.21: AH-2 one goals model: rhythms (week, month, quarter, year, always, until a date), rounds of a goal
  that comes back written into the period once, `app` and `from` (rules 73 to 80; Fred, 17 Dec 2026).
- v0.21: "the herd" is gone from the spec's wording: the sessions, the agents or the coordinator
  are named instead, *picture* is the agents' picture, AH-1 is *Your agents* and AH-12 *Where your agents
  run* (Fred, 17 Dec 2026). No rule changes.
- v0.20: AH-17 Quota in the table.
- v0.18: the screens, and the words *hat*, *Follow-up*, *Why* and *Activity*; AH-16 in the table.
- v0.16: the period starts with its demo, and the same loop prepares any deliverable; the words
  *deliverable* and *demo deck*; AH-15 in the table.
- v0.14: the word *review page* says what one holds and that it opens from the card.
- v0.13: adds AH-14 *Something's off, and Tell us*, and the words *Something's off* and *maker*; the
  table lists AH-13.
- v0.7: what the app shows is the herd's picture, not the herder's plan, corrected by talking; the
  word *picture*.
- v0.6: adds AH-12 *Where the herd runs*, the words *session host*, *account*, *Your turn* and *talk
  control*, and wireframe mock-ups.
- v0.6: the words *assignment*, *personal session* and *chapter*; a coordinator is per
  assignment.
- v0.5: adds AH-10 *The check* and AH-11 *What comes in*, and the words *check*, *commitment* and
  *source*.
- v0.3: the goals view is in AH-2, so the first view is named.
- v0.2: open questions.
- v0.2: adds the word *host*.
- v0.1: first draft.
