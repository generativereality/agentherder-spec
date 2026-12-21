# AH-20 What every session can do

**Status:** draft · **Since:** v0.34

**Why.** The agents work the way these specs describe only if their sessions can do certain things:
ask the person, go over to the next cycle, keep the work moving, pace themselves, and keep what they
learned. Most of these already have rules in other chapters. This chapter lists them in one place,
each pointing to the rules that hold it, so a team can check its own setup against one list. It says
what a session can do, never how. An app gives its sessions these abilities in the instructions it
gives them (AH-18 rule 12), and a team adds what is its own.

## Rules

### What every session can do

1. Every session MUST be able to do each of these, by itself or by handing the work to a session that
   can:
   - **Ask the person, and act on the answer:** a card (AH-3), carried back to the session that asked
     (AH-5).
   - **Go over to the next cycle:** one kick-off of the team's own process, led by one member, and
     the next plan shown until it is confirmed (AH-2 rules 42, 43 and 85 to 92; AH-10 rule 20).
   - **Keep the work moving, never approving for a person:** a stream on every goal that has a next
     step (AH-2 rules 81 and 82), within the standing approvals (AH-7; AH-10 rule 9).
   - **Move to the roadmap's next phase** (AH-2 rules 37 to 39).
   - **Pace itself on quota** (AH-17).
   - **Follow a meeting and act on it** (AH-11 rules 20 to 30).
   - **Show the cycle's work** as its demo deck (AH-15).
   - **Keep the person's rulings** (AH-18).
   - **Keep what it learned** (rule 2).

### Keeping what it learned

2. Before a session compacts or ends, it MUST write what the next session would otherwise lose (a
   trap that cost time, a ruling, a correction to its own instructions) to files the next session
   reads, never only in its own history. Where each part goes is decided as AH-18 rules 11 and 12 say.

### A team's own context

3. A team MUST be able to add its own context to each ability in rule 1 without changing the app's
   instructions: one file per ability, in the team's own repository, that every session reads beside
   the app's instructions for that ability. Each file MUST name the version of the app's instructions
   it was written for. A team adds its own standing loops the same way (AH-9 rule 13).
4. Once a cycle, the coordinator MUST compare each team file's version with the app's instructions
   installed, and put one card to the person (AH-3) when the app's instructions changed under a team
   file.

### Templates

5. Each ability in rule 1 has a template in [templates](../templates/): when it starts, the steps its
   rules require, what it must never do, and where a team's own file plugs in (rule 3). An app's
   instructions for an ability SHOULD be built from its template and keep every step and every *Never*
   in it. Where a template and a chapter disagree, the chapter holds.

## Adopting AH-20

means every session in your agents can do what the other chapters ask of it, keeps what it learned in
files rather than in its history, and your team adds its own context in files of its own that say
which version of the app's instructions they were written for.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a team be able to turn an ability off, and how does the app then say which rules it no longer
  keeps?

## Changes

- v0.41: a template for each ability, in `templates/` (rule 5).
- v0.34: first draft: the abilities every session needs, each pointing to its rules (rule 1); keeping
  what it learned in files before compacting (2); a team's own context in files of its own, checked
  against the app's instructions once a period, and its own loops added there (3, 4).
