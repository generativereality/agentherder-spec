# Agent Herder open spec

The specs behind the Agent Herder app, an app for keeping track of your goals and running AI coding agents towards them: what the herder sees, what they decide and how the agents come to them. It's open spec rather than open source, so there's no source code here and nothing about how it's implemented. Build your own app from it with your own agent, adopt the parts you want in one you already have, and contribute to the specs the way you would to code: open an issue, or send a pull request to the text. Read it on the web at https://agentherder.com/spec, and start with AH-0.

| Id | Spec |
|---|---|
| AH-0 | [What this is](specs/AH-0-what-this-is.md) |
| AH-1 | [Your agents](specs/AH-1-your-agents.md) |
| AH-2 | [Goals](specs/AH-2-goals.md) |
| AH-3 | [The decision card](specs/AH-3-the-decision-card.md) |
| AH-4 | [The review page](specs/AH-4-the-review-page.md) |
| AH-5 | [Answers back](specs/AH-5-answers-back.md) |
| AH-6 | [Queues and briefs](specs/AH-6-queues-and-briefs.md) |
| AH-7 | [Standing approvals](specs/AH-7-standing-approvals.md) |
| AH-8 | [Away from the desk](specs/AH-8-away-from-the-desk.md) |
| AH-9 | [Nightly runs](specs/AH-9-nightly-runs.md) |
| AH-10 | [The check](specs/AH-10-the-check.md) |
| AH-11 | [What comes in](specs/AH-11-what-comes-in.md) |
| AH-12 | [Where your agents run](specs/AH-12-where-your-agents-run.md) |
| AH-13 | [The relay](specs/AH-13-the-relay.md) |
| AH-14 | [Something's off, and Tell us](specs/AH-14-something-off-and-tell-us.md) |
| AH-15 | [The demo, and every deliverable](specs/AH-15-the-demo.md) |
| AH-16 | [Why](specs/AH-16-why.md) |
| AH-17 | [Quota](specs/AH-17-quota.md) |
| AH-18 | [Rulings](specs/AH-18-rulings.md) |
| AH-19 | [The screens](specs/AH-19-the-screens.md) |
| AH-20 | [What every session can do](specs/AH-20-what-every-session-can-do.md) |

One set of skills that follows these specs, for Claude Code, is the `agentherder` plugin in
[generativereality/plugins](https://github.com/generativereality/plugins).

A template for each ability every session needs (AH-20) is in [templates](templates/): what an app's
instructions for that ability have to do, in no tool's terms.

Plain wireframes of the screens the specs describe are in [mockups](mockups/), each linked from the
rules it illustrates.

Version v0.43, all specs draft. Licence: [CC BY 4.0](LICENSE). Contributions: [CONTRIBUTING.md](CONTRIBUTING.md).
