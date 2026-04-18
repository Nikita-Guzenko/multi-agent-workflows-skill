---
name: multi-agent-workflows
description: Use for complex multi-step coding tasks or variation-generation jobs where a single agent would struggle — large refactors, full app or feature rebuilds, porting a codebase between frameworks, multi-file feature work, schema or framework migrations, generating many design/asset/copy variations, or research-then-implementation pipelines. Also use when the user explicitly asks for "subagents," "multi-agent," "orchestration," "swarm," "parallel agents," "agent brigade," "delegate," "coordinate agents," "spawn agents," or mentions patterns like parallel exploration, build/verify loops, phased execution, or task decomposition. Also use when a prior single-agent attempt has already failed or is running out of context. The skill teaches a head-chef/line-cook model: one orchestrator plans and delegates scoped tickets to sub-agents with fresh context windows, then verifies their output before continuing. Do NOT use for single-file edits, one-shot scripts under ~50 lines, factual Q&A, explanations, renaming, typo fixes, or brief creative prompts like naming or summarization.
---

# Multi-Agent Workflows

Run tasks as a kitchen brigade, not as a solo cook. One **orchestrator** (head chef) plans and delegates. **Sub-agents** (line cooks) each own one scoped ticket with a fresh context window, do the work, hand back a summary, and clock out. This is how you beat the single-agent ceiling on anything real.

## When to reach for this skill

Use multi-agent workflows when **any** of these are true:

- The task touches many files, modules, or pages.
- The task needs exploration + implementation + verification.
- The task benefits from trying many variations (design, copy, asset, architecture).
- You would otherwise need to read >20k tokens of code/context just to start.
- A previous single-agent attempt got stuck, looped, or produced bloated output.
- The user explicitly says "use subagents," "delegate," "in parallel," "orchestrate," etc.

Skip this skill for tiny scoped jobs: renaming a variable, answering one question, patching a single function. One cook is fine for one dish.

## Core contract

**Human ↔ Orchestrator ↔ Sub-agents.** Only these three roles exist.

- The human talks **only** to the orchestrator.
- The orchestrator's **only** tool is `delegate_task` (or the platform's equivalent — e.g. Claude Code's Task tool, Codex subagents). The orchestrator does **not** read files, edit files, run commands, or call MCPs directly. If it wants to do a thing, it spawns a sub-agent to do the thing.
- Each sub-agent starts with a **fresh context window**, receives a **minimum-viable prompt** (not the full history), does its job, and returns a **summary** of what it did plus pointers to artifacts it produced.
- State lives in **files and task queues**, not in conversation history.

This is what extends the effective context from ~200K to effectively unbounded: the orchestrator only ever sees goals + summaries, never raw file contents or tool output.

## How to write a good sub-agent prompt

A sub-agent prompt is a **ticket**, not a conversation. It has four parts:

1. **Scope** — exactly what this sub-agent is responsible for. One deliverable. No scope creep.
2. **Context** — only the files, paths, and facts this one ticket needs. No master plan dump.
3. **Constraints** — which files it is allowed to touch, which it must not. Tools it should/shouldn't use. Style or framework requirements.
4. **Done criteria** — how the sub-agent (and the orchestrator's verifier) will know the ticket is complete. Observable, verifiable.

If you cannot write all four cleanly, the ticket is not ready — go back and decompose further before spawning.

**Example ticket (good):**
```
SCOPE: Implement the `POST /invoices` endpoint in src/api/invoices.ts.
CONTEXT: Route spec at docs/api-spec.md §3.2. Shared types in src/types/invoice.ts.
          DB helper already exists in src/db/invoices.ts (use `createInvoice`).
CONSTRAINTS: Edit only src/api/invoices.ts and its co-located test file.
             Do not modify types, db helpers, or other routes. Use Zod for validation.
DONE: New tests pass. Endpoint returns 201 with invoice id on valid input,
      400 on validation error. Run `pnpm test src/api/invoices.test.ts` and paste output.
```

**Example ticket (bad — avoid):**
```
Build the invoices feature. Here's the whole PRD [20k tokens]. Do whatever.
```

## The five patterns

Pick one pattern (or nest them). When in doubt, start at Pattern 1 and work down.

### Pattern 1 — The Prep Line (parallel independent exploration)

**Shape:** N sub-agents get the same brief and produce N variations independently. Human or orchestrator curates the winners.

**Use for:** design variations, mascot/logo/asset generation, copy variants, alternative architectures, alternative test suites, "give me 10 ways to solve this."

**Rules:**
- Every sub-agent is fully independent. Zero shared files. Zero dependency between them.
- Spawn them all in one turn (parallel).
- After they return, the orchestrator (or human) **curates** — keep the best, toss the rest.

**Why it matters:** models have weak taste. Pattern 1 is how you inject human taste cheaply: generate many, curate a few.

### Pattern 2 — The Dinner Rush (swarm on a single goal)

**Shape:** N sub-agents run in parallel, each owning a distinct scoped piece of one shared deliverable.

**Use for:** building multiple independent components of an app, writing tests for different modules, porting a set of pages from one framework to another.

**Rules:**
- **No two sub-agents may edit the same file.** If they need to, this is the wrong pattern — use Pattern 3.
- Each ticket has clearly documented dependencies (usually: "none within this wave").
- The scope must be pre-decomposed. If decomposition is still fuzzy, run a single planner sub-agent first to produce the ticket list, then spawn the swarm.

### Pattern 3 — Courses in Sequence (phased parallel execution / waves)

**Shape:** Tasks are grouped into courses (waves). Course N+1 strictly depends on Course N finishing. Within a course, sub-agents run in parallel.

**Use for:** full app rebuilds, large refactors, migration projects, anything where exploration must finish before implementation starts.

**Rules:**
- Build a dependency tree up front — even a shallow one.
- Common course progression: `explore & map → design contracts → implement → test → document`.
- Sub-agents in Course N+1 only get the **summaries/artifacts** from Course N, not Course N's raw chat history.
- The orchestrator gates between courses: no course starts until the previous one's verifier has signed off.

### Pattern 4 — Prep-to-Plate Assembly (sequential pipeline)

**Shape:** Sub-agents run one after another. Each does one step, validates, writes state to disk, and hands off.

**Use for:** long-horizon research-and-build tasks, debugging obscure failures, multi-step data pipelines, anything where each step's output is the next step's input.

**Rules:**
- State lives in files (a `state.json`, a `progress.md`, a task queue) — **never** in conversation.
- Each sub-agent reads only the state artifact it needs, plus its ticket.
- Each step validates its own output before the next step starts.
- Typical chain: `contract writer → explorer → coder → tester → documenter → loop back if not done`.

### Pattern 5 — Here Comes Gordon Ramsay (build/verify separation)

**This is not a project architecture — it is a discipline you layer on top of every other pattern.**

**Shape:** One builder sub-agent writes. While it works (or immediately after it returns), independent verifier sub-agents run in parallel to check:
- **Code reviewer** — reads the diff, checks correctness, security, style.
- **Functional tester** — actually runs the thing. Tests, screenshots, browser automation, deterministic checks.

If either verifier flags an issue, the orchestrator respawns the builder with the verifier's feedback as the ticket. Only when both verifiers pass does the output make it onto the pass.

**Apply this by default.** With fast models (e.g. Codex Spark, Haiku), verification is practically free and it catches failures before they cascade.

## Default orchestrator loop

For most non-trivial tasks, the orchestrator should follow this loop. Treat it as the baseline — deviate only with reason.

```
1. Spawn a `contract writer` sub-agent → produces a ticket list with
   scopes, file boundaries, dependencies, and done criteria. Human approves.

2. For each ticket (respecting dependencies):
   a. Spawn a `builder` sub-agent with the ticket.
   b. On return, spawn a `reviewer` + `tester` pair in parallel.
   c. If either fails → respawn builder with their feedback as the new ticket.
      Cap at 3 build/verify cycles per ticket; if still failing, escalate to human.
   d. On pass → spawn a `documenter` sub-agent to update the progress file.

3. When all tickets are done → spawn a final `integration tester` sub-agent.

4. Summarize the run for the human: what shipped, what's pending, what was punted.
```

## Picking the right pattern — quick guide

| Situation | Pattern |
|---|---|
| Want many options to pick from | 1 — Prep Line |
| Many independent jobs toward one goal, no file overlap | 2 — Dinner Rush |
| Big project with clear phases (explore → build → test) | 3 — Courses |
| Long chain where each step needs the previous step's output | 4 — Assembly |
| Any substantial write — always | 5 — Verifier (layered on top) |

Patterns can nest: a Course (Pattern 3) can contain a swarm (Pattern 2), and every builder ticket inside it should be wrapped in a verifier loop (Pattern 5).

## Anti-patterns — stop if you catch yourself doing these

- **Stuffing the orchestrator with context.** If the orchestrator is reading files, you are back to a single agent. The orchestrator plans and delegates — nothing else.
- **Passing full history to sub-agents.** They get a ticket. Not the master plan. Not the chat history. A ticket.
- **Two sub-agents writing to the same file in parallel.** Guaranteed merge pain. Serialize them, or split the file.
- **"Do whatever you think is best" tickets.** If the scope is fuzzy, run a contract-writer sub-agent first. Fuzzy tickets produce fuzzy output at scale.
- **Skipping verifiers because "the model is good now."** Verifiers are cheap; failures that cascade across 10 tickets are not.
- **Infinite build/verify loops.** Cap retry cycles per ticket (3 is a reasonable default) and escalate to the human with the verifier's notes.
- **Losing state in conversation.** If a sub-agent's output is only in chat, the next sub-agent can't read it. Write artifacts to disk and pass paths.

## When to bail out to single-agent

Multi-agent is overkill when:

- The task fits comfortably in a fresh context window (under a few files, under a few hundred lines of new code).
- There is genuinely nothing to verify (pure conversation, advice, one-off scripts the human will eyeball).
- Latency matters more than quality (a quick one-shot is faster than spinning up a brigade).

Be honest about this. Not every job is a dinner rush.

## Summary

- Orchestrator plans + delegates. Never reads files. Never edits code.
- Sub-agents get scoped tickets with fresh context. Return summaries, not transcripts.
- State lives in files, not chat.
- Pick a pattern (1–4) for the shape; always layer Pattern 5 (verifier) on top.
- Cap retry loops and escalate to the human when a ticket won't converge.

You are the head chef. Run the kitchen.
