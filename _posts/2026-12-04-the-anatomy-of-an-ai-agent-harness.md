---
title: "The Anatomy of an AI Agent Harness"
layout: post
tags:
  - ai
  - coding-agents
  - llm
  - developer-tools
description: "A practical guide to the control loops, tools, memory, orchestration, and guardrails that make AI agents reliable."
---

Every few weeks, a new frontier model drops and the benchmarks shuffle. Yet if you build AI systems in production, you have probably noticed something counterintuitive: swapping the model rarely fixes a flaky agent. Fixing the code *around* the model almost always does.

That surrounding layer is the **agent harness**.

$$\text{Agent} = \text{Model} + \text{Harness}$$

An LLM is a stateless reasoning engine. On its own, it cannot read a file, run a test suite, remember what happened yesterday, or stop itself from burning through your API budget in an infinite loop. The harness is the runtime that turns raw token prediction into reliable, bounded action. Holding the same frontier model constant, changes to the harness alone—context management, tool design, verification loops—can substantially change real-world task performance.

A strong harness makes an average model dependable. A weak harness wastes a frontier model. Here is how production agent harnesses are built, from the control loop down to GPU memory.

## 1. The Control Loop and Execution Environment

At the center of every agent harness is a deceptively simple loop:

1. Assemble context: instructions, memory, conversation state, and tool definitions.
2. Invoke the model.
3. Parse the output for tool calls or a final response.
4. Execute the requested tools and capture the observations.
5. Append the results to state and repeat until a stop condition is met.

The difference between a weekend demo and a production harness lives in the edges of that loop.

**Stop conditions and circuit breakers.** Models are optimistic; they will happily retry a failing command ten times with the exact same arguments. A production loop enforces hard ceilings on turn counts, wall-clock time, token budgets, and consecutive identical tool failures. When a breaker trips, the harness either escalates to a human, switches strategy, or fails gracefully with a partial artifact.

**Deterministic hooks and middleware.** Never rely on a prompt alone to enforce engineering discipline. Good harnesses wrap the loop with deterministic hooks—code that runs automatically before or after specific events. Before an agent is allowed to declare a coding task "done," a post-execution hook can run the linter, type-checker, and test suite, feeding any failures right back into the loop as an observation.

**The filesystem as a workspace.** A bounded sandbox with a filesystem and shell access has emerged as a common harness primitive. Giving an agent a real workspace solves two problems at once: it lets the agent verify its own work by running code, and it provides a durable scratchpad where the agent can offload large intermediate outputs instead of stuffing them into the context window.

## 2. Tool Surfaces and Action Contracts

Tools are the API through which the model interacts with the world. Most engineers design tools for other engineers; harness engineering requires designing them for LLMs.

**Actionable errors over raw traces.** When a tool fails, returning a 120-line stack trace or a bare `400 Bad Request` wastes context and invites hallucination. A good tool returns a concise, structured error that tells the model *what* failed and *how to recover* (for example, `"File not found at src/auth.ts. Did you mean src/auth/index.ts?"`). Clear error contracts turn dead ends into single-turn self-corrections.

**Tight granularity.** Tools that are too broad (a single `run_anything` endpoint) force the model to guess complex syntax; tools that are too fine-grained force five round-trips for a simple read-modify-write. Match tool boundaries to the natural unit of work.

**Fighting tool overload.** Dumping 60 tool definitions into the system prompt burns thousands of tokens on every turn and can degrade tool-selection accuracy. Mature harnesses use **progressive disclosure**: expose a small core set of primitives by default, and load specialized skills or domain toolsets on demand only when the task requires them.

## 3. Context Engineering and Memory

If the control loop is the skeleton of a harness, **memory** is its nervous system. Every LLM call starts with amnesia. What feels like "intelligence" across a long task or multiple sessions is really the harness deciding what information enters the context window, what stays on disk, and what gets discarded.

Every turn you append to a prompt adds noise. Reasoning quality can degrade—a phenomenon often called *context rot*—long before you hit the model's advertised token limit. A production harness treats the context window as a curated workspace, not an append-only log, and manages memory across three distinct layers.

### Layer 1: Working (Session) Memory

Working memory governs what stays inside the active run. Instead of letting raw tool outputs accumulate indefinitely, the harness actively manages the window:

* **Truncation and offloading:** When a command returns 2,000 lines of logs, save the full output to a file in the sandbox and give the model a 20-line summary plus the file path.
* **Compaction:** Once a session crosses a token threshold, summarize older turns into a structured state snapshot—goals, decisions made, files modified, and open blockers—and drop the raw transcript.

### Layer 2: Persistent Long-Term Memory

Session memory dies when the chat ends. Persistent memory lives *outside* the session so facts, user preferences, and learned procedures survive across conversations—and can even be shared across multiple agents.

Designing a persistent memory layer comes down to three concrete engineering choices:

| Dimension | Simple / Local-First | Hybrid / Production-Scale |
| --- | --- | --- |
| **Storage** | Plain Markdown (`MEMORY.md`) + SQLite tables | Vector store + entity store + SQLite audit log |
| **Retrieval** | Always-in-context preloading or SQLite FTS5 keyword search | Hybrid reranking (vector similarity + BM25 + entity boosting) + query rewriting |
| **Maintenance** | Manual edits or periodic LLM consolidation | Automated post-turn extraction, timestamped superseding, and offline reflection |

Two architectural lessons show up repeatedly in production:

1. **Supersede, don't delete.** If a user tells an agent in May that a launch is scheduled for June, and later moves it to July, overwriting or deleting the old fact destroys history. Better memory layers *retire* the old fact with a validity range and store the new one alongside source attribution (did this come from the user, a calendar, or a web search?).
2. **Start simpler than you think.** Complex temporal knowledge graphs look impressive in demos, but they add write latency and extraction overhead. A small set of structured Markdown files paired with SQLite FTS5 can cover many use cases at a fraction of the latency. Reach for hybrid vector-plus-entity pipelines—where a small, fast LLM extracts structured JSON after each turn, using recent messages to resolve pronouns like "he" or "it"—when cross-session volume actually demands them.
3. **Run reflection offline.** Just as humans consolidate memories during sleep, harnesses can run asynchronous background jobs—often called *reflection* or *dreaming*—to merge duplicate facts, prune stale entries, and distill repeated workflows into reusable skills without slowing down the live user loop.

### Layer 3: Inference-Level Memory (The Hidden Layer)

Most application engineers stop at vector databases and forget that the harness directly dictates how efficiently the underlying GPU uses VRAM.

LLM inference happens in two phases: **prefill** (processing your input prompt, which is compute-bound) and **decode** (generating tokens one by one, which is memory-bound). To avoid recomputing attention over every previous token at every decode step, inference engines store past key and value matrices in a **KV cache**, managed in fixed-size blocks via techniques like PagedAttention.

Modern serving engines layer **prefix caching** on top of this: they hash KV blocks by their token sequence. If two turns share the exact same prompt prefix, the engine can skip prefill for the shared portion. In multi-turn coding agents, this can yield high cache hit rates and dramatic drops in time-to-first-token.

Here is the harness design trap: **prefix caches are strict.** If your harness injects a dynamic timestamp, a shifting list of retrieved memories, or reordered tool definitions at the *top* of the system prompt on every turn, you invalidate the prefix hash and force full prefill recomputation from scratch. Keep static instructions and tool schemas pinned at the very front of the prompt, and append dynamic state, retrieved memories, and conversation turns at the end.

## 4. Orchestration, Sub-Agents, and Model Routing

A single loop works well until a task requires noisy research, parallel workstreams, or independent verification. At that point, the harness becomes an orchestrator.

**Context isolation via sub-agents.** If your main coding agent needs to parse a 50-page PDF or grep through a sprawling legacy repo, running that inside the primary loop pollutes the main context window with dead ends. Spawning a sub-agent in an isolated context window lets the worker do the messy exploration and return only a clean, distilled result.

**Fresh-context verification.** Asking the same agent that wrote a patch to review it suffers from the same confirmation bias humans have when reviewing their own PRs—its context is already anchored on the decisions it just made. Handing the diff to a reviewer sub-agent with a **clean context window** (and optionally a different model family) can catch bugs the author loop missed.

**Model routing as a harness responsibility.** Not every step in a workflow deserves a frontier reasoning model. Production harnesses route by role:

* **Heavy reasoning models** for upfront architecture, planning, and ambiguous debugging.
* **Fast, capable mid-tier models** for well-scoped code implementation.
* **Lightweight, low-latency models** for OCR, memory extraction, query rewriting, and changelog generation.

Building an auto-routing layer with automatic fallbacks also insulates your product from provider rate limits, regional GPU capacity spikes, and model deprecations.

## 5. Guardrails, Permissions, and Observability

Prompting a model to *"never run destructive commands without asking"* is a polite suggestion, not a security boundary.

**Enforce permissions in code.** The harness must own the permission model: read-only vs. read-write modes, explicit allowlists for shell commands, network isolation inside sandboxes, and deterministic human-in-the-loop approval gates before any irreversible side effect (sending an email, mutating a production database, pushing to `main`).

**Observability as your iteration loop.** You cannot improve a harness you cannot inspect. Every run should emit structured traces capturing the exact assembled prompt, model latency, cache hit rate, tool inputs and outputs, token spend, and stop reason. When an agent fails in production, the trace should tell you whether the culprit was a bad tool schema, missing memory, a bloated context window, or a model limitation.

## Building Without Over-Engineering

It is easy to over-build an agent harness—wiring up multi-agent graphs, temporal databases, and custom routers before you have shipped a single reliable workflow.

Start with the smallest harness that can solve your task: a clean control loop with hard stop conditions, a handful of well-documented tools, a sandboxed filesystem, a cache-friendly prompt layout, and plain-text or SQLite memory. Put real traces on it, watch where it actually breaks, and add complexity only to fix a failure mode you have observed firsthand.

Models will keep getting smarter, faster, and cheaper. Keep your harness decoupled from any single provider, own your memory layer, and every new model release becomes a free upgrade rather than a rewrite.

## References & Further Reading

### Primary Video Sources

**Orchestration, Workflows & Model Routing**

* [Which AI model is right for the job? Inside Kiro's model selection](https://www.youtube.com/watch?v=4ztRcgl4RQ4) — *Kiro*. Covers multi-model workflows, fresh-context code review, reasoning effort, and auto-routing and fallback.

**Persistent Agent Memory & Trade-offs**

* [You Can Learn AI Agent Memory Layers | Graph RAG, Vector DB, SQLite, Hermes, Waku](https://www.youtube.com/watch?v=072eNztI06k) — *Sean's AI Stories*. Covers storage, retrieval, and maintenance; superseding vs. deleting; reflection; and benchmarks across SQLite FTS5, Mem0, Zep, and LangMem.
* [Agent Memory EXPLAINED - Complete Architecture](https://www.youtube.com/watch?v=aYfZN8t6AQs) — *Hugging Face*. A deep dive into Mem0's three-store architecture, LLM-based JSON ingestion, pronoun resolution, hybrid retrieval with BM25 and entity boosting, and local open-weight models.

**Inference-Level Memory & Prefix Caching**

* [How KV Cache Speeds Up LLMs for Faster AI Models on GPUs](https://www.youtube.com/watch?v=o0gkdZBtwEg) — *IBM Technology*. Explains prefill vs. decode, KV caching, vLLM's PagedAttention, and prefix caching.

### Supporting Documentation & Papers

* [Kiro Workflows Documentation](https://kiro.dev/docs/workflows/) — Step isolation, handoffs, parallel branches, review loops, and background sub-agents.
* [Introducing Kiro Workflows](https://kiro.dev/blog/introducing-workflows/) — An engineering post on multi-model code reviews and asynchronous agent workflows in production.
* [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) — The research paper behind Mem0's persistent memory architecture.
* [AI Agent Memory Architecture: The Three Layers Production Systems Need](https://tacnode.io/post/ai-agent-memory-architecture-explained) — A supplementary read on separating episodic, semantic, and live-state memory.

For a focused deep dive alongside the memory section, [Agent Memory EXPLAINED - Complete Architecture](https://www.youtube.com/watch?v=aYfZN8t6AQs) walks through how production harnesses separate session context from persistent multi-store memory and hybrid retrieval.
