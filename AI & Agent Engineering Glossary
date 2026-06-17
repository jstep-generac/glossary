# AI & Agent Engineering Glossary

A working vocabulary for agent harness engineering. Terms are grouped by what they touch — model fundamentals, multi-agent systems, loops, the harness, context/knowledge, and quality/operations — and where a term has a specific meaning in our practice, that connection is noted inline rather than left abstract.

---

## 1. Model fundamentals

**Token** — The unit a language model reads and writes. Text is split into tokens (roughly ¾ of a word in English, though punctuation, code, and rare words fragment into more). A model has a fixed token budget per request and you pay per token in and out, so token count is at once a cost lever, a latency lever, and a hard capacity limit. Most harness decisions about what goes in context are, underneath, token-budget decisions.

**Context / context window** — Everything the model can see for a single inference: system prompt, conversation history, retrieved documents, tool definitions, and tool results. The context window is the maximum size of that working set, measured in tokens. The model has no memory outside this window — anything not in context effectively does not exist for that turn, which is why durable state has to live on disk and be re-loaded, not assumed to persist.

**System prompt** — The instructions placed at the top of context that set the model's role, constraints, and standing behavior before the user's request. It frames every turn in a session. In agent work the system prompt is part of the harness, not the task: it encodes the conventions and guardrails you want held regardless of the specific ticket.

**Prompt / prompt engineering** — A prompt is the instruction given to the model for one turn; prompt engineering is the craft of wording and structuring that instruction for reliable output. It was the dominant skill for two years. The loop-engineering thesis (§3) is that leverage is shifting from writing individual prompts to designing the system that issues prompts on your behalf.

**Hallucination** — When a model produces fluent, confident output that is wrong or unsupported — an invented API, a non-existent file path, a fabricated citation. It is a property of how models generate, not a bug that gets patched, so the harness response is structural: ground the model in retrieved fact (RAG), constrain it to real interfaces, and verify output mechanically rather than trusting it.

**Tool calling / function calling** — The mechanism by which a model invokes an external function — read a file, query a database, run a test — by emitting a structured request your code executes, with the result fed back into context. This is what turns a text generator into something that can act. Tool definitions and their results both consume context, so tool surface is part of context budgeting.

**Structured output** — Constraining a model to return data in a fixed shape (typically JSON against a schema) instead of free prose, so downstream code can consume it deterministically. This is the seam between probabilistic generation and mechanical processing — the same idea behind our hooks emitting `{rule, file, line, message, suggested_fix}` rather than a paragraph a script has to parse.

---

## 2. Agents & multi-agent systems

**Agent** — A model running in a loop with access to tools, deciding its own next step toward a goal rather than answering once and stopping. The defining feature is the feedback cycle: perceive, reason, act, observe, repeat until a stopping condition. "Agent" versus "chatbot" is exactly this difference — autonomy over the next action.

**Workflow** — A system where models and tools are orchestrated through predefined code paths: the steps and their order are fixed by you, and the model fills in the slots. Contrast with an agent, which decides its own path dynamically. Anthropic's distinction is worth keeping — workflows are predictable and debuggable and should be the default; reserve agentic autonomy for tasks whose path genuinely can't be enumerated in advance. Our YAML-dispatched pipelines are workflows in this sense: fixed stages, model work inside each.

**Subagent** — A separate agent invocation with its own scoped context window, spawned to handle one bounded task and return a result. The point is context isolation — a subagent that sees only what it needs produces better output than one drowning in unrelated code, which is what we mean by a context firewall. It also enables the maker/checker split: the agent that writes code shouldn't be the one that grades it, since a model is a soft grader of its own work. (This is the principle behind Crucible's "critic can't fix" rule.)

**Agentic orchestration** — Coordinating multiple agents or pipeline stages toward an outcome: deciding what runs, in what order, what each one sees, how results hand off, and what happens on failure. This is the layer our thin bash runner occupies, dispatching the Agent / Gate / Human / Transform primitives from a pipeline definition. Orchestration is where most of the reliability engineering actually lives.

**Routing / router** — A step that classifies an incoming task and directs it to the right handler — a model, a pipeline path, or a tier of compute — based on its type or complexity. Routing lets you spend a strong model on hard cases and a cheap one on easy ones. Model identifiers are configuration here, not code: log which model ran each step so traces stay correlated. (This is the complexity-classification role in Conductor.)

**MCP (Model Context Protocol)** — An open standard, originally from Anthropic and now governed under the Linux Foundation, for connecting an agent to tools and data sources through a uniform interface, so a connector written once works across any MCP-speaking client. It is the agent-to-tool layer: databases, issue trackers, dashboards, Slack. Our Jira, Grafana, and Slack integrations are MCP servers — it's the vertical "plug the agent into your real systems" standard.

**A2A (Agent-to-Agent)** — An open standard, originally from Google and now also under the Linux Foundation, for agents to discover, authenticate with, and delegate tasks to one another across systems and vendors, each agent keeping its own state and reasoning. Where MCP is agent-to-tool (vertical), A2A is agent-to-agent (horizontal); the two are complementary and increasingly layered — A2A for coordination between autonomous agents, MCP for each agent's tool access. Agents advertise themselves via "Agent Cards" for discovery.

---

## 3. Loops (the newest layer)

**Loop / loop engineering** — A loop is an automated, recurring prompt: instead of you typing the next instruction after each response, a small system finds work, hands it to an agent, checks the result, records what's done, and decides the next step — and you let it poke the agent instead of poking it yourself. Loop engineering is designing those systems rather than prompting by hand. In Addy Osmani's framing (he also coined "agent harness engineering"), loops sit one floor above the harness: the same single-agent environment, now running on a trigger, spawning helpers, and feeding itself. The crucial caveat is that an unattended loop is also a loop making mistakes unattended — so verification, not generation, is where your attention goes.

A loop is fundamentally a **trigger** plus (usually) a **verifiable goal** plus **guardrails** that stop it running forever. The four common trigger types:

- **Heartbeat** — A steady, short-interval pulse that keeps an autonomous loop alive and re-evaluating "am I done, what's next?" between beats. This is the continuation mechanism — e.g., a `/loop` that re-runs every few minutes until told to stop. Heartbeat is about liveness.
- **Cron** — A schedule tied to the clock or calendar: fire at a set cadence (daily at 10:15, every Monday), typically to do discovery and triage on a fixed rhythm. Cron is about timing rather than continuous liveness; the line between it and heartbeat is one of cadence and intent more than mechanism.
- **Hook** — Event-triggered: the loop fires when something happens — a PR opens, a file changes, CI completes, a watched page changes, a lifecycle point is reached. It runs only when there's actually something to react to, instead of polling. (This is a broader sense than Claude Code "hooks" in §4, though a Claude Code hook is one way to wire an event trigger.)
- **Goal** — Outcome-triggered: the loop runs until a verifiable stopping condition holds — tests pass, the linter is clean, a rubric is satisfied — with a separate evaluator checking done-ness after each turn so the writer isn't grading itself. Goal loops are the safest to leave running precisely because "done" is defined mechanically. This is where our mechanical-ground-truth stance matters most: a goal condition grounded in an exit code or a schema check is trustworthy; one grounded in an LLM's opinion is not.

**Worktree** — A separate working directory on its own branch sharing a repo's history, so parallel agents edit without colliding — the same fix for two agents touching one file as for two engineers committing to the same lines. Part of the standard machinery for running more than one agent at once.

**Stopping condition / circuit breaker** — The rule that ends a loop: goal met, budget exhausted, an unrecoverable error, or a human intervening. The failure modes loops introduce — infinite loops, goal drift, runaway token cost — are production problems, not edge cases, so an explicit cap (e.g., max consecutive failures → roll back and alert) is mandatory machinery, not a nicety. This is the same gap as our undefined graceful-degradation behavior when an agent fails mid-pipeline.

---

## 4. The harness

**Harness** — The full environment around an agent's work: context artifacts, mechanical constraints, verification, and the entropy-fighting automation that keeps output consistent. The harness is the thing you engineer; the code the agent emits is ephemeral output. This is the organizing idea of the whole practice — you improve the harness so output needs less correction, rather than correcting output run by run.

**Inner harness / outer harness** — A useful decomposition (Böckeler / Thoughtworks). The inner harness is the vendor-built environment a single agent runs inside — the model, its tool-use loop, the CLI. The outer harness is everything you build around it: shared runner, invariant library, hook scaffolding, eval harness, observability schema, plus the per-service policy layer (CLAUDE.md files, pipeline and fixture definitions). We split the outer harness further into mechanism (the `ai-harness` repo — the *how*) and policy (consuming repos — the *what*).

**Hooks** — In Claude Code, shell commands that fire automatically at points in the agent's lifecycle — notably PreToolUse and PostToolUse, before and after the agent reads or writes. Hooks are our shift-left enforcement seam: a check that would normally run in CI runs inside the agent's session instead, so the agent gets the failure and a `suggested_fix` immediately rather than after a push. (See the loop "hook" trigger in §3 for the broader event-trigger sense of the word.)

**Skills** — A packaged unit of reusable capability and project knowledge: a folder with a `SKILL.md` (instructions plus metadata) and optional scripts, references, and assets, loaded when the task matches the skill's description (or invoked explicitly). Skills are how you stop re-explaining your project every session — the conventions, build steps, and hard-won "we don't do it this way because of that one incident," written once where the agent reads it every run. A tight, boring description matters, because the description is what triggers the skill.

**Plugins** — The distribution format for skills (and bundled connectors/hooks): how you share a skill across repos or hand a teammate your whole setup in one install instead of having them rebuild it. The skill is the authoring format; the plugin is how it ships. Our `ai-tools` marketplace is exactly this — an org-wide place to install agents, skills, MCP servers, and hooks.

**Gates** — A checkpoint in a pipeline that must pass before work proceeds: a deterministic verification step that either lets the run continue or stops it. In our pipelines this is the Gate primitive — an exit-code check (schema validation, lint, breaking-change detection via Hive `schema:check`) that mechanically decides pass/fail. Gates are where invariants get enforced in the flow.

Two related patterns for where a human sits relative to the automation:

- **Human-in-the-loop** — A human reviews or approves each output before it proceeds. High control, high cost — appropriate for high-stakes or low-trust steps, but it doesn't scale, and per-run shepherding is the manual burden we're trying to reduce.
- **Human-on-the-loop** — The automation runs on its own and the human supervises the system — improving the harness, handling exceptions, spot-checking — rather than gating every output. This is the target posture: concentrate human judgment on intent and verification, not generation.

**Guardrails** — Constraints that keep an agent's behavior within safe, acceptable bounds: input/output validation, allow/deny lists for tools or files, content and scope limits, budget caps. Guardrails are preventive (they stop bad actions) where gates are evaluative (they judge a result); a complete harness uses both.

**Governance** — The policy layer over the whole system: who is accountable for agent-produced changes, what agents are permitted to do, how access and secrets are managed, how decisions are audited. Governance is where the "anyone can ship" question resolves — authorship can broaden (agents writing code) without diluting ownership (a named human accountable for what reaches production).

---

## 5. Context & knowledge

**Context engineering** — Curating exactly what the agent sees — system prompt, CLAUDE.md, specs, decision records, retrieved snippets — so it decides well without being overwhelmed. The discipline is as much about exclusion as inclusion: a confused agent writes confused code, and more context is not better context. This is the active-management counterpart to RAG's retrieval.

**CLAUDE.md / AGENTS.md** — A file checked into the repo that gives the agent standing project context: conventions, architecture, build and test commands, things to avoid. CLAUDE.md is Claude Code's name; AGENTS.md is the cross-tool equivalent. It's context engineering, not orchestration logic — state and conventions the agent should read, not control flow. (Note that lazy on-access loading of subdirectory files is historically unreliable; an explicit index in the top-level file beats counting on file-access side effects.)

**Memory** — Information an agent retains across turns or runs. Because the model forgets everything outside its context window, "memory" is really an external store — a markdown file, a board, a database, a knowledge graph — written during a run and re-loaded later. The agent forgets; the repo doesn't. Durable, on-disk state is what lets a long-running loop pick up where it left off.

**RAG (Retrieval-Augmented Generation)** — Fetching relevant documents at query time and placing them in context so the model answers from real source material rather than its parametric memory. It's the primary structural defense against hallucination and the way you give an agent knowledge too large or too current to fit in a prompt.

**Knowledge base** — The corpus a retrieval system draws from: docs, runbooks, past tickets, code, decision records. Its quality bounds what RAG can do — retrieval over stale or contradictory material produces confidently wrong answers, so curating the knowledge base is itself harness work. (Our IRM/runbook interface and Graphiti exploration are both moves to make institutional knowledge retrievable.)

**Embeddings / vector store** — An embedding is a numeric representation of text that places similar meanings near each other in vector space; a vector store indexes embeddings so you can retrieve by semantic similarity rather than exact keywords. This is the usual retrieval mechanism under RAG — the knowledge base is chunked, embedded, and queried by closeness to the question.

**Knowledge graph** — A structured representation of entities and the relationships between them, queried by traversing connections rather than by similarity. It captures knowledge that's inherently relational — who owns what, what depends on what, which decision led to which outcome — in a form an agent can reason over. (This is what we're exploring with Graphiti for institutional-knowledge preservation.)

---

## 6. Quality, evaluation & operations

**Evals** — Repeatable tests of model or agent behavior against known inputs and expected outcomes — the unit and integration tests of the agentic layer. Without them you can't tell whether a prompt or harness change helped or quietly regressed something. Our prioritization is invariant evals first (cheapest, most visible), then context-firewall evals, then pipeline-level evals; mechanism lives in `ai-harness`, fixtures register as policy per pipeline.

**Prompt versioning / regression testing** — Treating each (step, model, prompt) as a versioned artifact and re-running evals whenever any of them changes, so behavior changes are detected rather than discovered in production. This is the discipline that makes the harness improvable with confidence: change a prompt, run the suite, see what moved.

**LLM-as-judge** — Using a model to evaluate another model's output against a rubric. Useful for genuinely subjective qualities (tone, helpfulness) where no mechanical check exists, but unreliable as ground truth for anything a deterministic check can cover. Our stance: prefer mechanical verification — linters, schema validators, exit-code gates — wherever the property is mechanically decidable, and reserve LLM judgment for the residue that truly isn't. Convergence grounded in mechanical truth is the differentiator.

**Determinism / non-determinism** — A deterministic step gives the same output for the same input every time (a linter, a schema check, a test); a model is non-deterministic by nature. The core architectural move of the practice is to push as much of the "is this correct?" decision as possible onto deterministic checks, and to let the non-deterministic model operate inside a frame those checks define.

**Observability / tracing** — Instrumentation that makes an agent run inspectable after the fact: a trace records each step, tool call, model, token count, latency, and outcome, tied together by a run identifier. Every run should be observable and reproducible — you can't debug, cost-attribute, or improve what you can't see. We standardize on OpenTelemetry as the wire protocol with consistent tagging (`pipeline_run_id`, `stage_name`, `primitive_type`, `harness_version`), Langfuse as the LLM-native backend, and Grafana over the top.