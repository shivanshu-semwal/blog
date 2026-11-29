---
title: "Inside Kiro Crew: AI Harnesses, Model Selection, and Persistent Agents"
layout: post
tags:
  - ai
  - coding-agents
  - kirocrew
  - llm
  - developer-tools
description: "A practical tour of Kiro Crew's AI harness architecture, how model choices reach a session, and how to use local or hosted models."
---

An AI coding agent is more than a model. The model generates text and tool calls, but something else has to manage the conversation, run tools, preserve sessions, connect credentials, and decide what happens when the agent needs help.

That surrounding runtime is often called an **agent harness**. [Kiro Crew](https://github.com/kirodotdev/KiroCrew) is an open-source workspace that puts a persistent gateway around these harnesses. It can keep work running across chats and schedules, while letting you choose which runtime—and, where supported, which model—handles a session.

This article explains the pieces and follows a model choice from the dashboard to the agent. Kiro Crew is changing quickly, so treat the project’s current [documentation](https://github.com/kirodotdev/KiroCrew/tree/main/docs) as the authority for exact support and configuration.

## First, separate the model, harness, and orchestrator

These terms are related, but they describe different layers:

- **Model:** the language model that reasons and generates responses, such as a hosted model or one served locally by Ollama.
- **Harness:** the runtime that talks to the model and executes its tools. Examples include Kiro’s KAS engine, kiro-cli, Claude Code, Codex, OpenCode, Pi, and goose.
- **Kiro Crew:** the gateway and workspace around the harness. It routes chats and background work, maintains sessions and memory, exposes tools, and applies its own policy and approval controls.

A useful mental model is that Kiro Crew is the **dispatcher and control plane**, while the harness is the **agent runtime**. The runtime owns the model connection and the mechanics of tool use; Kiro Crew coordinates when and where that runtime is used.

Kiro Crew connects to harnesses through the [Agent Client Protocol (ACP)](https://agentclientprotocol.com). Its provider setting remains `acp`; the harness is selected separately with `agent.acp_backend`. In other words, changing from KAS to OpenCode changes the runtime behind ACP, not Kiro Crew’s overall orchestration layer.

At a high level, a message travels like this:

```text
Dashboard, CLI, or messaging channel
                 ↓
          Kiro Crew Gateway
     routing · sessions · memory · policy
                 ↓ ACP
       Selected agent harness
                 ↓
       Model and tool execution
```

The gateway can also start sessions for scheduled jobs, long-running tasks, and subagents. These are still agent sessions, but their purpose and model defaults may differ from an interactive chat.

## What does “model selection” actually select?

A model picker is not necessarily a universal list of every model on the internet. It presents models that the active harness knows how to run, in the identifier format that harness expects.

For example, OpenCode might advertise an identifier such as `ollama/llama3.2:3b`; another runtime can use a different naming scheme. Kiro Crew asks the configured backend for its available models and uses that backend’s identifiers. If a harness has not reported its list yet, the picker can initially show **Auto** and the configured default; the list becomes more complete once a session reports the harness’s options.

The model option is session-specific: choosing a model in a chat tells that chat’s harness which model to use. It does not mean that Kiro Crew itself has taken over the provider connection. With OpenCode, Pi, and goose, those harnesses retain their own provider configuration and credentials; Kiro Crew starts the harness and passes it the selected model.

## The default: Auto and inherited choices

Kiro Crew’s global `agent.model` default is `auto`. In practical terms, **Auto means defer rather than hard-code one model ID**. The active runtime can choose its own default, subject to what that runtime and the signed-in account can actually use.

That matters because availability is not universal. Model access can vary by account, region, provider, or entitlement. A model identifier that works for one person may fail for another. Kiro Crew’s model-selection design therefore avoids assuming that a specific model is available everywhere; where it has enough information, it resolves choices against the active harness’s advertised models.

A simplified way to think about the choice for a new chat is:

1. A model picked for that chat is the most direct instruction for the session.
2. If the chat is inheriting, the selected agent or its configured template can provide a model pin.
3. Otherwise, Kiro Crew’s global `agent.model` setting is the default.
4. If that setting is Auto or no explicit model applies, the harness chooses its own default.

The exact precedence has a few special cases for agents, templates, and backends, so the [configuration reference](https://github.com/kirodotdev/KiroCrew/blob/main/src/kiro_crew/docs/configuration.md) is worth consulting before relying on a particular pin. The important distinction is between a **specific model choice** and **inheritance**: clearing a chat’s model lets it follow the configured defaults again.

For Kiro-family runtimes, the picker is based on the models that Kiro and the account make available. For harnesses such as OpenCode, Pi, or goose, the runtime advertises its own model list. That is why the same model may be spelled differently—or may not appear at all—after switching harnesses.

## Chat models and worker models are not always the same

A background task should not automatically inherit the cost profile of an interactive chat. Kiro Crew has role-specific model settings for work such as background jobs, subagents, lightweight subagents, and optimization. These roles default to Auto and deliberately do not simply inherit the chat’s chosen model.

This separation is useful in two ways:

- **Cost and latency:** routine or narrow tasks can use a different model policy from a complex conversation.
- **Predictability:** changing the model for one chat does not silently change every unattended worker that runs later.

Where supported, role model pins can be configured under `agent.role_models`. A role left at Auto follows the backend’s normal selection behavior; a role explicitly pinned to a model uses that choice only when the relevant harness can run it. A crew member’s worker setup has its own rules, so it is best not to assume every kind of subagent inherits the parent chat’s model.

## Choosing a harness for local or hosted models

Kiro Crew supports several ACP harnesses, but they do not all configure models in the same way. The model provider and credentials often live in the harness’s own settings—not in Kiro Crew.

The project’s [local and hosted models guide](https://github.com/kirodotdev/KiroCrew/blob/main/docs/guides/local-and-hosted-models.md) walks through OpenCode, Pi, and goose with providers such as LM Studio, OpenRouter, and Ollama. The general workflow is:

1. Install the harness on the machine that runs the Kiro Crew gateway.
2. Configure the provider and sign-in in that harness, following its own documentation.
3. Select the harness in Kiro Crew’s **Settings → Agent Harness**, or set `agent.acp_backend` in the configuration.
4. Start a **new chat**, then pick one of the model IDs the harness advertises—or leave the model on Auto to use the harness default.

For instance, an Ollama setup might have Ollama serving a local model and OpenCode configured to use that endpoint. Kiro Crew then drives OpenCode over ACP. It does not need to hold an Ollama key or independently call Ollama for that chat.

A local model still needs to be capable enough for the job. Agent runtimes often rely on tool/function calling, and Kiro Crew’s tools can consume a meaningful portion of the model’s context window. A model that can produce fluent text but cannot reliably call tools—or cannot fit the prompt and tool definitions—may be a poor agent model even if it works well in a simple chat interface.

Also consider where the gateway runs. The harness reads its own configuration on that host, and `localhost` refers to that host. If the model server is on another machine, the harness needs a reachable endpoint; the network exposure and authentication of that endpoint are your responsibility.

## What Kiro Crew contributes beyond model routing

Model choice explains only one part of the system. Kiro Crew is designed to keep work available across surfaces and sessions:

- **Persistent sessions:** conversations and task state can survive beyond one terminal window or chat visit.
- **Multiple entry points:** work can start from the dashboard, CLI, or connected messaging surfaces.
- **Memory and learning:** context, preferences, and lessons can carry into later work, depending on the session and memory configuration.
- **Orchestration:** scheduled jobs, long-running tasks, and subagents can open their own sessions.
- **Visibility and control:** the dashboard exposes activity, tools, approvals, and session state.

The harness still matters. Different runtimes do not necessarily support identical model selection, session resume, subagent behavior, or tool capabilities. Kiro Crew uses backend capabilities rather than assuming every harness behaves exactly like KAS. Existing chats also stay on the backend they started with; a harness change applies to new sessions, so start a fresh chat after switching.

## A practical way to choose

When deciding how to configure Kiro Crew, start with the actual workload:

| Question | What to consider |
| --- | --- |
| Do I want the simplest setup? | Start with the default Kiro/KAS path and Auto, then change settings only when you have a reason. |
| Do I need a particular model? | Configure or sign in to a harness that serves it, start a new chat, and select the harness’s advertised model ID. |
| Do I want local inference? | Use a compatible harness and local endpoint, and check tool calling, context size, and hardware requirements. |
| Do background jobs need the same model as chat? | Review role-specific model settings instead of assuming they inherit the interactive choice. |
| Did a model disappear after I switched runtimes? | Check whether the new harness advertises that ID; model names and available catalogs are backend-specific. |

The key idea is that **Kiro Crew separates orchestration from inference**. You can keep the gateway’s sessions, memory, and coordination layer while choosing a harness that fits the model, credentials, and workflow you want. Auto is a sensible starting point; explicit pins are there when you need more control.

## Further reading

- [Kiro Crew on GitHub](https://github.com/kirodotdev/KiroCrew)
- [Architecture overview](https://github.com/kirodotdev/KiroCrew/blob/main/docs/architecture/overview.md)
- [Using local and hosted models through OpenCode, Pi, or goose](https://github.com/kirodotdev/KiroCrew/blob/main/docs/guides/local-and-hosted-models.md)
- [Kiro Crew configuration reference](https://github.com/kirodotdev/KiroCrew/blob/main/src/kiro_crew/docs/configuration.md)
- [Agent Client Protocol](https://agentclientprotocol.com)
