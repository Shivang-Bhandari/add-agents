# ADHD Engineering Agents

Four [Claude Code](https://code.claude.com/docs/en/sub-agents) subagents that offload specific cognitive loads of the **predominantly inattentive presentation of ADHD** (what older usage calls "ADD") onto tooling — scoped to real engineering workflows: git, pull requests, CI, diffs, and stashes.

> **Not medical.** These tools do not treat, diagnose, or manage ADHD. They are a workflow-scaffolding layer. If your symptoms affect daily life, see a qualified clinician.
>
> **Grounded, not validated.** Each agent targets a mechanism with published research support (see [`docs/RESEARCH.md`](docs/RESEARCH.md)). None has been tested on actual inattentive-ADHD engineers. Whether people keep using them — adherence — is the open question.

---

## Why

Junior engineering skews toward bounded, novel, heads-down work — relatively friendly to an inattentive brain. Seniority inverts it: the highest-leverage work (reviewing PRs, design docs, unblocking others, estimating) is low-reward and ambiguous, which is exactly the condition under which an inattentive brain fails to start. Agentic tooling can make it worse by rewarding context-switching — the "ten terminals, nothing shipped" sprawl.

These agents take the few loads software can legitimately carry, and are explicit about the ones it can't (motivation, judgment, the disorder itself).

## The agents

| Agent | Load it offloads | Operates on | Auto-delegates? |
|---|---|---|---|
| [`next-move`](agents/next-move.md) | Task initiation | git status, branches, PR review queue, failing CI → **one** startable action as an if-then plan | Yes (proactive) |
| [`context-rescue`](agents/context-rescue.md) | Working memory / goal neglect | branch diff, last commit, issue link, TODOs → durable `RESUME.md` breadcrumb | Yes (proactive) |
| [`scope-clock`](agents/scope-clock.md) | Time blindness / scope creep | estimate-vs-elapsed, files touched outside intended scope | No (explicit only) |
| [`single-thread`](agents/single-thread.md) | Context-switch fragility | stashes, dirty trees, branch sprawl → one active thread, rest parked reversibly | No (explicit only) |

`next-move` and `context-rescue` fight the things you can't self-start, so they lean proactive. `scope-clock` and `single-thread` are explicit-invocation on purpose — four agents firing unprompted would become the attention-spam that worsens switch fragility.

## Install

You run this — clone the repo, then copy the agent files into your Claude Code agents directory:

```bash
# personal scope (available in all your projects):
cp agents/*.md ~/.claude/agents/

# or project scope (wins on name collision):
# cp agents/*.md .claude/agents/
```

Verify with `/agents` inside Claude Code. Invoke explicitly with e.g. `Use the single-thread subagent`, or let Claude auto-delegate the proactive ones.

## Optional: the ambient layer

Subagents are request-response — they don't run unprompted. The inattentive profile's core failure is *remembering the tool exists*, so for the one moment that must be ambient (session start), use a hook. A starting example is in [`hooks/settings.example.json`](hooks/settings.example.json); it surfaces last session's breadcrumb and nudges `next-move` when a session opens.

> Verify the hook field names against the current [Claude Code hooks docs](https://code.claude.com/docs/en/hooks) before relying on it — the hooks schema changes more often than the subagent format.

## Repository layout

```
.
├── agents/                 # the four subagents (copy these into ~/.claude/agents/)
│   ├── next-move.md
│   ├── context-rescue.md
│   ├── scope-clock.md
│   └── single-thread.md
├── hooks/
│   └── settings.example.json   # optional SessionStart hook for the ambient layer
├── docs/
│   ├── RESEARCH.md         # problem → engineering impact → agent, with citations
│   └── medium-article.md   # longer writeup / announcement
├── .gitignore              # ignores user-generated RESUME.md / scope-clock.json
└── LICENSE
```

## Design principles

- **Ambient beats on-demand.** A tool you must summon loses to the deficit it treats.
- **One action, never a menu.** Choice is the enemy of initiation.
- **Externalize, don't memorize.** State lives in files, not your head.
- **Don't offload work back onto the user.** No config rituals, no maintenance tax.
- **Don't become the noise you're fighting.** Restraint (not auto-firing everything) is a feature.

## Honest limitations

- **Heterogeneity.** "Inattentive ADHD" is not one phenotype. What helps one person may annoy another. Fork these; don't treat them as a prescription.
- **Adherence is the real test.** Digital ADHD tools fail because people stop opening them, not because features are bad. The most useful feedback is "I stopped using it after two weeks — here's why."
- **Self-measurement, not self-diagnosis.** The artifacts these agents leave behind (`RESUME.md`, `scope-clock.json`) accumulate your own estimate-vs-actual and abandoned-thread data over time. That is workflow data about *you* — not a diagnosis, and no substitute for a clinician.
- **Evidence varies by agent.** Implementation intentions (`next-move`) have the firmest support; time perception (`scope-clock`) is the weakest link and is built to be the quietest.

## Contributing

Issues and PRs welcome, with two ground rules: no medical or efficacy claims that the research doesn't support, and no "fix your broken brain" framing — the stance here is accommodation, not correction. Real usage reports (including failures) are more valuable than feature requests.

## License

[MIT](LICENSE). Set the copyright holder in the `LICENSE` file before publishing.

---

*Nothing in this repository is medical advice.*
