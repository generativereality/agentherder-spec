# AH-12 Where your agents run

**Status:** draft · **Since:** v0.6

**Why.** Some herders have nothing installed but the app; others already run their sessions in a
terminal tab manager or an app made for agents, and want to keep it. Some assignments must run under
another account, a client's or a team's, so their work is paid for and seen there. Agents that can only
run in one place, under one account, loses both: the newcomer cannot start, and the engineer has to
give up the setup they work in.

## Words

- **Session host:** where a session runs. The app's own runner is one; a tab or session host the
  herder already uses, such as a terminal tab manager or an app made for running agents, is another.
- **Account:** the account with the AI provider a session runs under. The herder's own, unless an
  assignment names another.

## Rules

### The app is always a place

1. The app MUST be able to run every session itself, with nothing else installed: start it, tell it
   something, read its record and its state. *In the app* is always a place a session can run, the
   default and the fallback.
2. The personal session and every assignment's coordinator (AH-2 rules 28 and 32) MUST run in the app.
   A coordinator already running in another host when the app starts doing this keeps running there
   until it ends, so nothing starts twice; when it starts again, it starts in the app.
3. A session in the app has no terminal of its own, but the herder MUST still be able to read what it
   is doing and what it said, in the app: opening a stream shows its record there. Where the app can
   attach to the session itself, because it runs in the app's own runner or in a terminal
   multiplexer or session host the app can attach to, opening it SHOULD show the session inline, as
   a live terminal the herder can read and type into. *Open in a terminal* is offered only where a
   session's host has one.

### Each assignment picks a place

4. Where an assignment's work sessions run is the assignment's own: in the app, or a host found on this
   computer. There is no one setting for every assignment.
5. The app MUST ask each assignment once, on an ordinary card (AH-3): *Where should Website's agents
   run?* It asks only when a host other than the app can be chosen on this computer, only after the
   first run's yes (AH-2 rule 36), and only one such card at a time. The note says that the
   assignment's coordinator runs in the app and that this is where it starts the assignment's work, and
   lists what was found here, with why a host is not ready in plain words, never a raw error or a
   command. Where the work runs now is the first answer; *Here in the app* is always an answer. With
   nothing else on the computer there is no card, and everything runs in the app. ([mock-up](../mockups/where-your-agents-run.svg))
6. The answer, tapped or in the herder's own words, MUST be written on the assignment, and the card is
   not raised again for it. An answer that names no one place is kept on the card and not acted on.
7. Until the card is answered, the work runs where it ran before, so a herder whose tabs already ran in
   a host sees no change; with nothing else installed, in the app. Agents that read a team's planning (AH-2
   rule 58) run in the app until a place is picked.
8. When the place chosen for an assignment is no longer on the computer, its work MUST run in the app,
   and the assignment's row MUST say so. A host that is installed but not open is opened by the app.
9. A host that needs a small helper the app can install MAY be offered as soon as what it drives is on
   the computer. Choosing it sets the helper up in the background; until it is ready, new work for that
   assignment starts in the app, and starts in the chosen host once it is. A setup that failed MUST show
   on the assignment's row and SHOULD be tried again later, not on every minute.

### Reaching a session wherever it runs

10. The app MUST reach a session by its name wherever it runs: tell it something, read its latest
    record, see whether it is at work, waiting or done. An answer to a card goes back to the session
    that asked (AH-5 rule 1) through the host that session runs in.
11. The agents are one set whatever their hosts: every stream MUST show in the same views, with the same
    states (AH-1 rule 1), whether it runs in the app or in another host.
12. What a coordinator is told about how to start and reach sessions MUST name only the hosts its
    assignment uses: in the app, only the app's own way of telling a session. It MUST NOT name hosts
    the assignment does not use, so a coordinator never starts work in a place the herder did not pick.
13. The app SHOULD ask only the hosts in use for their sessions. A host nobody picked is not polled.

### Accounts

14. An assignment MAY name the account its sessions run under. Its coordinator MUST run under it, and
    its work sessions MUST be started under it. An assignment that names none runs under the herder's
    own account.
15. The app MUST list the accounts signed in on this computer, let the herder pick one per assignment,
    and let them sign in another from the same place: they name it, and the provider's own sign-in
    opens, signed out of the other account first so the right one signs in. Signing in stays the
    herder's own (AH-7 rule 7).
16. An account that is named but not signed in on this computer MUST be shown as such on the
    assignment's row. Until it is signed in, the app MUST NOT pretend its sessions run under it: it
    says which account they run under instead.
17. Where a host keeps accounts of its own, the app SHOULD use the same sign-in, so an account added in
    either works in both.

### The picker

18. The app MUST show, for each assignment, where its work runs and under which account, beside the
    sources it reads (AH-11 rule 1). The herder MUST be able to change either there once the
    assignment's card is answered, and the change MUST be written on the assignment. ([mock-up](../mockups/where-your-agents-run.svg))

## Tools that fit

Not part of the spec, and nothing here is required: open tools a herder may already run sessions in,
each an example of a session host.

- **Terminal tabs:** [cctabs](https://github.com/generativereality/cctabs) runs many coding-agent
  sessions in named terminal tabs from one command line, with accounts of its own per name.
- **Apps made for agents:** Orca and herder each run agent sessions and can be driven from their own
  command lines.

## Adopting AH-12

means your app runs every session itself when nothing else is installed, keeps coordinators in the
app, lets each assignment pick where its work runs and under which account, and reaches every session
by name wherever it runs.

## Open questions

Not decided yet. Proposals welcome, as an issue or a pull request.

- Should a stream that is at work move when its assignment's place changes, or only new work start in
  the new place (AH-1 rule 8)?
- Some hosts always start a session in a fresh copy of the files. How does the app tell the herder
  that work done there is not yet in their own copy?
- Should an assignment also pick its coding agent (one maker's or another's), and should that choice
  sit beside the place and the account?
- Should the coordinators run in the cloud when the herder's own computer sleeps (AH-8)?

## Changes

- v0.9: opening a stream shows its record, and the live session inline where the app can attach
  to it (rule 3).
- v0.6: first draft.
