---
title: "LLMs, Generative AI & Prompt Engineering"
weight: 4
description: "The 2026 foundation-model landscape, practical prompt engineering techniques, and how to design and ship a generative AI product responsibly."
---

By mid-2026 the question is no longer whether to build on a large language model, it's which one, at what reasoning effort, and with what guardrails around it. The frontier has kept moving fast enough that techniques and model choices from even a year ago are already dated, and teams building on public data face an added wrinkle: much of the highest-value public data is in Korean, multilingual, or domain-specific formats that stress-test a model's multilingual and grounding capabilities in ways generic benchmarks don't capture. This guide covers the current model landscape, the prompt engineering techniques that actually move accuracy, and the practical steps to ship a generative AI product without it becoming a cost or safety liability.

## Why It Matters

Model selection and prompt design are no longer academic exercises — they are cost and latency decisions with direct P&L impact. A poorly chosen model tier can 10x your inference bill for a task a smaller model handles adequately; a poorly structured prompt can double token usage through unnecessary verbosity or force retries through unreliable structured output. For public-data products specifically, hallucination risk is a trust risk: a civic-tech or policy-analysis tool that confidently fabricates a statistic sourced from "공공데이터" destroys credibility faster than almost any other failure mode, which is why evaluation and guardrails deserve as much engineering attention as the prompt itself.

## Core Concepts

**Foundation models** in 2026 are typically offered across a small number of capability/cost tiers from each vendor (e.g., a top-tier reasoning model, a balanced mid-tier model, and a fast/cheap model), and the central architectural decision for most products is not "which vendor" but "which tier, and can the task be routed dynamically between tiers depending on complexity."

**Prompt engineering** is the practice of structuring instructions, context, and examples so a model reliably produces the intended output — it spans few-shot examples (showing the model 2-5 worked examples of the input-output pattern you want), chain-of-thought (asking the model to reason step by step before answering, which measurably improves accuracy on multi-step reasoning tasks), structured output (constraining the response to a JSON schema or XML shape so it can be parsed reliably by downstream code), and agentic tool-use patterns (giving the model access to functions/APIs and letting it decide when to call them as part of a reasoning loop).

**Guardrails** are the layered safety and quality checks wrapped around a raw model call — input filtering (PII, jailbreak detection), output filtering (toxicity, faithfulness/hallucination checks), and business-rule validation — each of which adds latency and cost, so guardrail design is inherently a tradeoff exercise, not a one-time checkbox.

## Current Landscape (2025-2026)

The proprietary frontier in mid-2026 is led by Anthropic's Claude family (Opus for maximum capability, Sonnet as the balanced default — Claude Sonnet 5 became the default model across the Claude apps in mid-2026 — and Haiku for high-throughput, low-latency tasks), OpenAI's GPT-5 series (which unified general-purpose and coding-focused lines and pushed context windows past one million tokens, with configurable reasoning effort as a first-class API parameter), and Google's Gemini 3 family (Pro for maximum context and reasoning, Flash for near-Pro intelligence at much lower latency and cost, and now the default across Google's consumer surfaces). All three vendors converged on the same core lever: letting the caller dial reasoning effort/thinking budget per request, trading latency and cost for accuracy on harder problems rather than forcing a single fixed behavior.

The open-weight tier has closed much of the gap with proprietary frontier models. Meta's Llama 4 line, Alibaba's Qwen 3.x, DeepSeek's V4 generation, and Mistral's small-and-efficient releases are all now credible production choices, particularly for teams that need on-premises deployment for data-residency reasons (a real constraint for Korean public-sector projects handling sensitive citizen data) or that want to fine-tune on domain-specific corpora without sending data to a third-party API. Mixture-of-Experts (MoE) architecture is now the norm at the frontier of open-weight models — activating only a fraction of total parameters per token — which is why models with hundreds of billions of total parameters can still run at manageable inference cost.

On technique, chain-of-thought prompting remains a reliable double-digit-percentage accuracy lift on multi-step reasoning benchmarks over naive zero-shot prompting, and most current-generation models now have some form of extended/native reasoning mode that internalizes this rather than requiring the caller to ask for it explicitly. For structured output, native JSON-schema-constrained generation (available across Claude, GPT-5, and Gemini APIs) has mostly replaced fragile "please respond in JSON" prompting plus manual parsing. For agentic tool use, the ReAct pattern (Reason → Act → Observe, looped) remains the conceptual backbone of most tool-calling implementations, now typically orchestrated through frameworks like LangGraph rather than hand-rolled loops.

## Playbook

{{% steps %}}

### Step 1: Route by task complexity, not by habit
Default to the cheapest/fastest model tier that meets your accuracy bar, and reserve top-tier reasoning models for the subset of requests that actually need them. A simple complexity classifier (even a small model) in front of the router pays for itself quickly at any real production volume.

### Step 2: Structure prompts for reliability, not cleverness
Use clear role/task framing, provide 2-5 concrete few-shot examples for any task with a specific output format, and use the model's native structured-output mode instead of asking it to format JSON in prose.
```text
System: You classify Korean public-data requests into one of: [housing, transit, health, other].
Respond only with the JSON schema provided. Do not add commentary.
```

### Step 3: Add chain-of-thought only where reasoning is the bottleneck
For classification or extraction tasks, explicit step-by-step reasoning often adds latency without improving accuracy. Reserve it for genuinely multi-step analytical tasks (e.g., "compare these two policy datasets and identify inconsistencies").

### Step 4: Design tool-use loops around real data access
For a public-data product, give the model narrowly scoped tools (a search-the-dataset function, a call-this-specific-API function) rather than broad code execution, and log every tool call for auditability — this matters for both debugging and for any eventual public-sector procurement review.

### Step 5: Build an evaluation set before you trust any prompt change
Score every prompt or model change against a held-out set of representative queries with known-good answers before shipping. Treat prompt changes with the same rigor as code changes — a regression in a prompt is still a regression.

### Step 6: Layer guardrails proportional to risk
For a public-facing civic-data tool, at minimum: input PII/jailbreak filtering, output faithfulness checking against retrieved source data (see the RAG guide), and a refusal/escalation path for out-of-scope questions. Budget the added latency (each guardrail layer typically adds 150ms-1s) into your SLA from the start rather than discovering it after launch.

### Step 7: Monitor cost and latency as product metrics, not just engineering metrics
Track cost-per-request and p95 latency per model tier in the same dashboard as accuracy/satisfaction metrics — cost and quality are a single tradeoff surface, not two separate concerns.

{{% /steps %}}

{{< callout type="warning" >}}
Do not assume benchmark leaderboard rankings transfer directly to Korean-language or domain-specific public-data tasks. Multilingual and long-tail-domain performance varies significantly between models even when general English benchmarks look similar — always validate on your own representative evaluation set.
{{< /callout >}}

## Common Pitfalls

- Defaulting every request to the most capable (and most expensive) model tier "to be safe," which is rarely necessary and directly inflates cost.
- Skipping an evaluation set and judging prompt quality by spot-checking a handful of outputs, which misses regressions that only show up at scale.
- Asking a model to produce JSON via prose instructions instead of using native structured-output/schema-constrained generation, causing avoidable parse failures.
- Treating chain-of-thought as free — it materially increases token usage and latency, so apply it selectively.
- Under-scoping tool access for agentic features, giving a model broad file/code access when a narrow, purpose-built function would be safer and easier to audit.
- Shipping without a faithfulness/hallucination check on any answer that claims to be sourced from real data.

## Tools & Frameworks

| Category | Tools | Notes |
|---|---|---|
| Proprietary model APIs | Claude (Anthropic), GPT-5 (OpenAI), Gemini 3 (Google) | Tiered by capability/cost; all support adjustable reasoning effort |
| Open-weight models | Llama 4 (Meta), Qwen 3.x (Alibaba), DeepSeek V4, Mistral | For on-prem/data-residency needs and fine-tuning |
| Agent orchestration | LangGraph, native agent SDKs | ReAct-style reason/act/observe loops |
| Evaluation | DeepEval, TruLens, Confident AI, Galileo | LLM-as-judge and rule-based evaluation pipelines |
| Guardrails | Lakera Guard, Azure AI Content Safety, Patronus Glider | Inline (low-latency) vs. LLM-judge (higher-latency) tradeoffs |

## References

- [Claude Platform Docs — Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [Claude Platform Docs — Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Anthropic Academy — Build with Claude](https://www.anthropic.com/learn/build-with-claude)
- [OpenAI API documentation](https://platform.openai.com/docs)
- [Google Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- [NIA AI-Hub — Korean AI training data](https://www.nia.or.kr/)
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
