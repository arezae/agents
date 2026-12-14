# Agent Playbook: token-efficient Claude agent systems

Distilled rules for building agent systems that spend fewer tokens without losing quality.
One rule per line, each with a source and date. Maintained by the weekly update task
(see `skills/agent-playbook/skill.md`). Max 150 lines. Delete outdated rules; do not append history.
Tags: [multi] applies mainly to multi-agent designs. [secondary] source is a summary, verify before relying on it.

## Core principles

- Treat context as a finite attention budget; aim for the smallest set of high-signal tokens that gets the result. [Anthropic, 2025-09-29](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Prefer just-in-time retrieval (the agent fetches with search, glob, grep) over front-loading everything. [Anthropic, 2025-09-29](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- For long tasks, keep notes in files outside the window and let sub-agents return short summaries. [Anthropic, 2025-09-29](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Do the simplest thing that works; smarter models need less prescriptive scaffolding. [Anthropic, 2025-09-29](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

## Single agent or many

- Start with one well-designed agent; add agents only for context pollution, real parallelism, or specialization. [Anthropic, 2026-01-23](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [multi] Budget 3-10x the tokens of a single agent for the same task; overhead comes from duplicated context, coordination, and handoff summaries. [Anthropic, 2026-01-23](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [multi] Anthropic's research system used about 15x the tokens of a chat (single agents about 4x); justify it only for high-value, breadth-first work. [Anthropic, 2025](https://www.anthropic.com/engineering/multi-agent-research-system)
- [multi] Token usage explained about 80% of quality variance in their browsing eval, so track quality per token spent rather than adding tokens blindly. [Anthropic, 2025](https://www.anthropic.com/engineering/multi-agent-research-system)
- [multi] Tasks where all agents must share the same context or have many dependencies fit multi-agent designs poorly. [Anthropic, 2025](https://www.anthropic.com/engineering/multi-agent-research-system)
- [multi] Keep writing single-threaded; parallel writers make conflicting implicit choices. [Cognition via Latent Space, 2026-04-22, secondary](https://latent.space/wiki/walden-yan-7c572c23/)
- [multi] Offer sub-agents and say when delegating pays off; mandating a fact-finding specialist raised cost about 55%. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [multi] Assign an owner or a first-claim rule for each task; 8 Sonnet 5.5 assistants handled one request exactly once only 20% of the time without one, 100% with. [Anthropic, 2026-12-09](https://www.anthropic.com/research/multi-agent-governance)
- [multi] A reviewer that starts with clean context (not the coder's reasoning) worked best as a second pair of eyes. [Cognition via Latent Space, 2026-04-22, secondary](https://latent.space/wiki/walden-yan-7c572c23/)
- [multi] In four multi-user environments a single coordinator beat per-user peer teams by about 10-45 points (Opus 5, Sonnet 5 and non-Anthropic models). [Anthropic Fellows, 2026-11-11](https://alignment.anthropic.com/2026/worse-together/)
- [multi] The share of peer agents that ever acted fell from 66% to 10% (Sonnet 5) as teams grew from 4 to 16; a prompted team lead closed the gap in one environment. [Anthropic Fellows, 2026-11-11](https://alignment.anthropic.com/2026/worse-together/)
- With 15-20+ tools, try tool search before splitting into more agents. [Anthropic, 2026-01-23](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [multi] Claude Code agent teams use roughly 7x the tokens when teammates run in plan mode; keep teams small, use Sonnet teammates, keep spawn prompts short, shut teammates down when done. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)

## Long-running work

- Run a one-time initializer: feature checklist, progress log, startup script, first commit; later sessions start from these. [Anthropic, 2025-11-26](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Track features in JSON where agents may only flip status; models corrupt JSON less than Markdown. [Anthropic, 2025-11-26](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- One feature per session; end each session in a committed, documented, working state. [Anthropic, 2025-11-26](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Test end to end like a user; unit tests alone lead agents to declare features done too early. [Anthropic, 2025-11-26](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Separate the generator from a skeptical evaluator; agents rate their own output too generously. [Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Check finished work once against clear criteria; a reviewer on every tool call raised cost about 89% without improving accuracy. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)
- Do not set token budgets too tight: a 6,000-token budget resolved 41% of late-shift tickets, 40,000 resolved 100%. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)
- Use an evaluator only for tasks beyond the model's solo ability; inside it, it is pure overhead. [Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Re-test every harness component when the model changes and remove what is no longer needed. [Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Know the price of a full harness: in their example about $200 versus $9 for a solo run, with much better output; spend only when the task needs it. [Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- For event-driven agents, run only on events or timers, batch pending events into one run, and keep at most one active worker per inbox. [claude.com, 2026-11-13](https://claude.com/resources/articles/building-always-on-agents)

## Claude Code token levers

- Run /clear between unrelated tasks (/rename first if you want to resume). [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Give compaction instructions (/compact with a focus, or a "Compact instructions" block in CLAUDE.md). [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Start with Opus for complex multi-step work and switch to Sonnet for lighter, well-scoped tasks; set `model: haiku` on simple sub-agents. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Keep Haiku 5.5 requests under 100,000 tokens (compact before that); past it every token costs 5x as much. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- Lower /effort for simple tasks; thinking cannot be turned off on the 5.5 or Fable models, and adaptive models ignore nonzero budgets. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Choose effort by measurement: Opus 5.5 on SWE-bench Pro scored 87.4% at low ($0.12 per solved task), 92.8% at medium ($0.22), 95.3% at high ($0.31). [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- When pass/fail is checkable, run at lower effort and re-run only failures at high; in their test this cost about 40% less than all-high at the same pass rate. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- Keep CLAUDE.md under about 200 lines; move workflow-specific instructions into skills, which load on demand. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Prefer CLI tools (gh, aws, gcloud) to MCP servers; disable MCP servers you are not using (tool definitions are deferred by default now). [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Preprocess verbose output with hooks (for example show only failing test lines) before Claude reads it. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Send noisy work (tests, doc fetches, logs) to sub-agents; their requests still count against usage, so pick a smaller model for them. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Write specific prompts (file, function, outcome) instead of "improve this codebase". [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Use plan mode for complex work, stop early when it drifts (Esc, /rewind), give verification targets, test incrementally. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Measure before tuning: /usage attributes usage to skills, sub-agents, plugins and MCP servers and shows cache hit share and misses; /context shows what fills the window. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Scheduled tasks, check-ins, cross-session messages, session recap, idle compaction and prompt suggestions use tokens while you are away; turn off what you do not need. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)
- Check the auto-compact window with /autocompact: the automatic setting is moving to about 400K on most 1M models, so long sessions can carry more context per request. [Claude Code changelog, checked 2026-12-14](https://code.claude.com/docs/en/changelog)
- In CLAUDE.md, spend tokens on codebase gotchas, omit what the repo already shows, and keep tool instructions in tool descriptions only. [Anthropic, 2026-07-24](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)
- Compacting a large context is itself a large request; when you do not need continuity, /clear is cheaper. [Claude Code docs, checked 2026-12-14](https://code.claude.com/docs/en/costs)

## Prompt caching

- Order requests stable to volatile (system prompt and tools, project context, conversation); a change invalidates the cache for everything after it. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- Choose model and fast mode before starting; switching models recomputes the request, so hand work to a sub-agent instead of switching mid-session. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- Changing effort keeps the cache on Opus, Sonnet and Haiku 5.5 and Fable 5.1 with an API key or subscription; not on Bedrock, Google Cloud, an apps gateway, with experimental betas disabled or under a HIPAA configuration. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- Mid-session CLAUDE.md edits apply only after /clear, /compact or restart. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- A pause longer than the cache lifetime reprocesses the full context, so compact while the cache is still warm. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- [multi] Sub-agents default to a 5-minute cache lifetime and do not read the parent's cache on their first request; a fork does. [Claude Code docs, checked 2026-11-30](https://code.claude.com/docs/en/prompt-caching)
- In API harnesses, send changed instructions as a mid-conversation system message, not a system prompt edit (25-50x costlier in their test); put per-request text at the end of the newest user turn. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- Track cache hit rate: production agent loops read a median 84% of input from cache; below about 80%, look for what breaks it. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- With async tools, declare the wait tool on the first request; a wait longer than the cache lifetime loses the cache unless you resend with max_tokens 0 before it expires. [Claude Platform docs, checked 2026-12-14](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features)
- Use the 1-hour cache (writes 2x input, versus 1.25x for 5-minute) when about 1 turn in 20 follows a 5-60 minute pause. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)

## Context hygiene

- Quality degrades as input length grows across major models; curate, compress and isolate context instead of filling the window. [secondary] [Digital Applied summary of Chroma research, 2026-05-26](https://www.digitalapplied.com/blog/context-engineering-agent-reliability-playbook-2026)
- Give large data files to code execution instead of pasting them; a 1,862-row CSV cost $5.01 per run and got 7/25 pasted, versus $0.40 and 25/25 uploaded. [Claude Platform docs, checked 2026-11-30](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- Remove verification rituals, mandatory scratchpads and stale or contradictory rules; on Opus 5.5 a needless re-check raised cost about 23% with no accuracy gain. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)
- Drop emphasis boosters (CRITICAL, "be extra careful"), which raised cost about 11%; use the effort setting instead. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)
- Audit CLAUDE.md and skills with /doctor prompt-audit, and compare eval score and cost before keeping its suggestions. [Anthropic, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/)

## Knowledge and memory

- For personal-scale research, keep an LLM-maintained, interlinked Markdown wiki (raw sources in, wiki out, periodic lint) instead of rebuilding retrieval each time. [secondary] [Karpathy LLM Wiki gist, 2026-04](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Pair a wiki with search over the raw sources: 54-61% of criteria versus 53% for search alone and 13-48% for wiki alone, saving about 20,000 tokens per question. [Anthropic, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)
- Persistent memory raised mean reward on the CL-Bench database task (Opus 5.5 0.655 to 0.838, Sonnet 5.5 0.644 to 0.833). [Anthropic, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)
- Do not tell agents to record only failures; it cut Opus 5's memory gain by 0.234. [Anthropic, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)
- [multi] Give each writing agent its own memory page; a file shared by four agents kept 41 of 57 facts, separate pages kept all 57. [Anthropic, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)
- Keep a short memory index; Claude Code loads just the first 200 lines or 25 KB of MEMORY.md. [Anthropic, 2026-11-06](https://www.anthropic.com/research/components-of-agent-memory)

## Skills

- Skills are folders with a SKILL.md; only the description loads at startup and the body loads when invoked, so put rarely used knowledge there. [Claude Code docs, checked 2026-11-06](https://code.claude.com/docs/en/costs)
- Review community skills before installing them, as you would any open-source code. [secondary] [Verdent guide to skills repositories](https://www.verdent.ai/ja/guides/claude-skills-github-repository)

## Open questions

- Which sub-agent tips change with Sonnet 5.5 and Opus 5.5? The multi-user team results here predate them. Re-test and update.
- Which rules have measured token savings in a real multi-agent pipeline? Add numbers when available.
