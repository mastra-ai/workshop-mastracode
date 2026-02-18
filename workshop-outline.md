# Build your own Claude Code

## What Is a Harness?

**The engine room of your AI system**

- Manages stateful execution of the agent loop
- Ships with preset config — extensible for specialized agents
- The difference between a demo and a product

> **Talking point:** A harness isn't just a wrapper around an LLM call. It's the infrastructure that makes agents reliable, observable, and steerable.
> 

## System Prompts & Context

**Prompts are dynamic. Tune them constantly.**

- System information shapes behavior: user, directory, git branch
- Prompts should be context-aware at runtime, not static
- Slash commands = macros — forced behaviors for power users
- Charles Proxy is your best friend for understanding what's actually sent (if you wanna peek at others :) )

> **Ref:** [claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts/tree/main/system-prompts)
> 

## Workspace Primitives

**Every harness needs a workspace. Every workspace needs these:**

- **Skills** — what the agent knows how to do
- **AGENTS.MD** / [**CLAUDE.MD](http://CLAUDE.MD)** — behavioral contract in plain text
- **FileSystems & Sandboxes** — safe, isolated execution environments
- **The right tools for the job** — a coding harness needs LSP, good file editing, grep. Not bash-and-pray.

> **Talking point:** Don't skip the primitives. Teams that bolt these on later pay for it in debugging hell.
> 

## Memory: Table Stakes & Achilles Heel

**Memory is what separates toys from products**

- No memory = every session starts from zero
- Memory is often just a file — the magic is in how you manage it
- **Compaction is the killer** — context grows, compression degrades quality
- Caching strategy and memory architecture are two sides of the same coin
- Persistence of messages is the foundation everything is built on

> **Talking point:** Memory is where most harnesses eventually break. Design it deliberately from day one, not after you've already accumulated debt.
> 

## Modes

**Give your harness intent**

| Mode | Purpose |
| --- | --- |
| BUILD | Execute and ship |
| PLAN | Think before acting |
| FAST | Low latency, less reasoning |
| TRIAGE | Assess and route |
| REVIEW | Inspect and critique |
- Modes live or die by their system prompts
- The prompt is the behavioral contract

## Steering: Human-in-the-Loop

**The harness should ask, not just act**

- Q&A flows: planning follow-ups, clarification, option selection
- **Always include Option D** — free-form input to steer the situation
- Users should be able to interrupt, bail, and queue the next message
- Interrupts aren't edge cases — they're core UX

> **Talking point:** The best harnesses feel like a conversation, not a black box. Give users control, especially when things go sideways.
> 

## Protocols, Events & Tasks

**The connective tissue of a real harness**

- **MCP & ACP** — protocols are now load-bearing, design for them early
- **Emit events** — every action, every state change, observable
- **Tasks** are the atomic unit of work, executed by SubAgents
- SubAgents are the future — but they need to be steered

> **Talking point:** If your harness isn't emitting events, you're flying blind. Observability isn't a logging concern — it's architectural.
> 

## Streaming & Multi-Model

**Streaming is the UX. Multi-model is the strategy.**

- Every component should emit events — streaming is not optional
- Resumable by default — interrupts happen, design for them
- Mix models deliberately: Opus for reasoning, Codex for code, Kimi for cost
- Support both API Key and OAuth flows (Claude Max, Codex Plan, Chinese models)
- **Not everything is a coding agent. TUI is not the only form factor.**

## Tool Policies & Cost Awareness

**Parallelism is the norm. Govern it.**

- Define tool approvals and agent-specific tool permissions
- YOLO mode is powerful — and dangerous
- Parallel agents mean parallel side effects — users need to know
- **Track tokens, usage, and costs.** Especially in YOLO mode.

> **Talking point:** Cost is a first-class concern, not an afterthought. If you're not tracking it, you will be surprised.
> 

## What Makes a Harness Production-Ready

**The checklist**

- ✅ Stateful, resumable execution
- ✅ Right workspace primitives + tools
- ✅ Event emission throughout
- ✅ Streaming UX across form factors
- ✅ Multi-model and multi-modal
- ✅ Dynamic, tuned system prompts
- ✅ Real HITL — interrupts, bailing, free-form input
- ✅ Tool policies + cost tracking
- ✅ Memory architecture designed upfront
