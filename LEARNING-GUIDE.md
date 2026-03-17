# Claude Certified Architect (Foundations) — Complete Learning Guide

> **Passing score:** 720 / 1000 | **Format:** ~42 multiple-choice questions | **Time:** 90 minutes
> Questions are scenario-based — they describe a real situation and ask you to pick the best architectural decision.

## Domain Weight Summary

| Domain | Weight | Task Statements |
|--------|--------|-----------------|
| 1 — Agentic Architecture & Orchestration | 27% | 7 |
| 2 — Tool Use & MCP | 18% | 6 |
| 3 — Claude Code Configuration & Workflows | 20% | 6 |
| 4 — Prompt Engineering & Structured Output | 20% | 6 |
| 5 — Context Management & Reliability | 15% | 6 |

---

# Domain 1: Agentic Architecture & Orchestration (27%)

This is the highest-weighted domain. It covers how to design multi-step, tool-using AI systems that run autonomously with proper control, coordination, and error handling.

---

## 1.1 — Detecting Agentic Loop Completion

### Core Concept
When Claude is running in an agentic loop (calling tools repeatedly), the **only reliable way** to detect that it has finished is to check the `stop_reason` field in the API response. When `stop_reason === "end_turn"`, Claude has decided it's done. When `stop_reason === "tool_use"`, it wants to call another tool.

### Correct Pattern
```python
while True:
    response = client.messages.create(...)
    if response.stop_reason == "end_turn":
        break  # Claude is done
    # Otherwise, execute the tool call and continue
    tool_result = execute_tool(response.content)
    messages.append(tool_result)
```

### Anti-Patterns (Exam Traps)
- **Parsing text content** for phrases like "I'm done" or "Task complete" — unreliable, Claude may say this mid-task
- **Counting tool calls** and stopping after N iterations — arbitrary, may cut off early or run too long
- **Setting a timer** — has nothing to do with task completion
- **Checking if the response is "short enough"** — nonsensical heuristic

### Practice Scenario
> Your agent processes customer support tickets by reading the ticket, searching a knowledge base, and drafting a reply. How should you determine when the agent has finished handling a ticket?

- A) Parse the response text for "Here is the final reply" ← **Wrong:** fragile text matching
- B) Stop after exactly 3 tool calls (read, search, draft) ← **Wrong:** assumes fixed workflow
- C) Check if `stop_reason` equals `"end_turn"` ← **CORRECT**
- D) Set a 30-second timeout ← **Wrong:** time-based, not completion-based

---

## 1.2 — Multi-Agent Coordination (Hub-and-Spoke)

### Core Concept
When multiple Claude instances need to work together, use the **hub-and-spoke** pattern: one coordinator agent decomposes the task, delegates to specialist subagents, and synthesises results. Subagents **never communicate directly** with each other and **do not share memory/context**. If something goes wrong, trace the failure back to the coordinator's task decomposition.

### Correct Pattern
```
Coordinator (hub)
├── Subagent A: Research ← receives explicit context from coordinator
├── Subagent B: Analysis ← receives explicit context from coordinator
└── Subagent C: Writing  ← receives explicit context from coordinator
         ↑ results flow back to coordinator only
```

### Anti-Patterns (Exam Traps)
- **Peer-to-peer** communication between subagents — creates untrackable state
- **Shared memory/context** between subagents — leads to race conditions and confusion
- **Blaming a subagent** for a failure that was caused by poor decomposition — the coordinator owns the plan
- **Having subagents decide** what to delegate to other subagents — only the coordinator delegates

### Practice Scenario
> A multi-agent system analyses legal contracts. Agent A extracts clauses, Agent B assesses risk, Agent C drafts a summary. Agent B produces an incorrect risk assessment. Where should you look first?

- A) Agent B's prompt — it may have a bug ← **Wrong:** this is second-order
- B) The coordinator's task decomposition — did it give Agent B the right context? ← **CORRECT**
- C) Agent A's output — maybe it extracted wrong clauses ← **Wrong:** jumping to upstream blame
- D) Agent C's summary — maybe it misrepresented Agent B ← **Wrong:** downstream issue

---

## 1.3 — Subagent Spawning with the Task Tool

### Core Concept
Use the **Task tool** (Claude Code's subagent mechanism) to spawn subagents. Each subagent receives **explicit context** through structured metadata — they don't inherit the parent's full conversation. For latency-sensitive work, spawn subagents **in parallel**. Each subagent should have a clear, scoped objective.

### Correct Pattern
```python
# Parallel subagent spawning
tasks = [
    Task(prompt="Analyse file auth.py for security issues",
         context={"file_content": auth_code, "focus": "injection"}),
    Task(prompt="Analyse file db.py for security issues",
         context={"file_content": db_code, "focus": "sql_injection"}),
]
results = await asyncio.gather(*[run_task(t) for t in tasks])
```

### Anti-Patterns (Exam Traps)
- **Passing the entire parent conversation** to subagents — wasteful, dilutes focus
- **Running subagents sequentially** when they're independent — unnecessary latency
- **Letting subagents inherit implicit state** — leads to unpredictable behaviour
- **Giving subagents vague objectives** like "help with the project" — no clear stopping condition

### Practice Scenario
> You need to review a 50-file codebase for security vulnerabilities. How should you architect the review?

- A) One agent reads all 50 files sequentially ← **Wrong:** slow, context window issues
- B) Spawn 50 parallel subagents, each reviewing one file, with explicit file content passed as context ← **CORRECT**
- C) Spawn subagents that share a common memory of findings ← **Wrong:** shared state anti-pattern
- D) Have subagents pass findings to each other in a chain ← **Wrong:** peer-to-peer anti-pattern

---

## 1.4 — Guardrails: Programmatic vs Prompt-Based

### Core Concept
**Programmatic enforcement** (code-level checks, validation, allowlists) is for **high-stakes domains**: financial transactions, security operations, compliance, medical, legal. These provide deterministic guarantees — they either pass or fail, no ambiguity.

**Prompt-based guardrails** (instructions in the system prompt) are acceptable for **low-stakes domains** where occasional violations are tolerable: formatting preferences, tone, style.

### Decision Rule
> If a guardrail failure could cause financial loss, security breach, or compliance violation → **programmatic enforcement**.
> If a guardrail failure is merely inconvenient → **prompt-based** is acceptable.

### Correct Pattern
```python
# HIGH-STAKES: Programmatic enforcement for financial operations
def execute_trade(agent_output):
    if agent_output.amount > MAX_TRADE_LIMIT:
        raise GuardrailViolation("Trade exceeds limit")
    if agent_output.asset not in APPROVED_ASSETS:
        raise GuardrailViolation("Unapproved asset")
    # Only proceed if all checks pass
    broker.execute(agent_output)
```

### Anti-Patterns (Exam Traps)
- **Using prompt instructions** for financial/security guardrails — "Please don't exceed $10,000" is not a guarantee
- **Using programmatic checks** for low-stakes formatting — over-engineering
- **Relying on Claude's "judgment"** for compliance decisions — non-deterministic
- **Post-hoc review only** — too late for irreversible actions

### Practice Scenario
> Your agent processes insurance claims and can approve payouts up to $50,000. What guardrail approach should you use?

- A) Add "never approve more than $50,000" to the system prompt ← **Wrong:** prompt-based for high-stakes financial
- B) Implement a code-level validation that rejects any payout above $50,000 before execution ← **CORRECT**
- C) Have a second Claude instance review the decision ← **Wrong:** two non-deterministic checks don't make a deterministic one
- D) Log all decisions for weekly human review ← **Wrong:** post-hoc, damage already done

---

## 1.5 — Hooks vs Prompts for Behavioural Control

### Core Concept
**Hooks** are shell commands that execute automatically before/after tool calls in Claude Code. They provide **deterministic guarantees** — they always run, always enforce. Use them when you need something to happen **every single time without exception**.

**Prompts** provide **probabilistic guidance** — Claude will usually follow them, but might not in edge cases. Use prompts for preferences and soft guidelines.

### Decision Rule
> Must it happen 100% of the time? → **Hook**
> Is it a preference or guideline? → **Prompt/CLAUDE.md**

### Examples
| Requirement | Mechanism | Why |
|------------|-----------|-----|
| Run linter before every commit | Hook | Must happen every time |
| Never commit .env files | Hook | Security, zero tolerance |
| Use descriptive variable names | Prompt (CLAUDE.md) | Style preference |
| Prefer async/await over callbacks | Prompt (CLAUDE.md) | Coding preference |

### Anti-Patterns (Exam Traps)
- **Using prompts** for security-critical requirements (e.g., "never expose API keys") — hooks guarantee it
- **Using hooks** for subjective style preferences — over-engineering, hooks are for deterministic requirements
- **Assuming prompts are reliable** for zero-tolerance policies — they're probabilistic

### Practice Scenario
> Your team requires that all generated code passes TypeScript type checking before being committed. How should you enforce this?

- A) Add "always ensure code is type-safe" to CLAUDE.md ← **Wrong:** probabilistic, not guaranteed
- B) Configure a pre-commit hook that runs `tsc --noEmit` ← **CORRECT**
- C) Ask Claude to run `tsc` before committing ← **Wrong:** Claude might forget
- D) Review code manually after each commit ← **Wrong:** post-hoc, not preventive

---

## 1.6 — Large Codebase Review Strategy

### Core Concept
When reviewing large codebases, a single pass causes **attention dilution** — Claude loses focus as context grows. The solution is **per-file passes** (review each file individually) followed by a **cross-file integration pass** (look for issues that span files, like broken interfaces or inconsistent patterns).

### Correct Pattern
```
Phase 1: Per-file review (parallelisable)
├── Review auth.py → findings_auth
├── Review db.py → findings_db
├── Review api.py → findings_api
└── Review models.py → findings_models

Phase 2: Cross-file integration review
└── Review all findings together for cross-cutting issues
    (broken imports, interface mismatches, inconsistent error handling)
```

### Anti-Patterns (Exam Traps)
- **Single pass through all files** — attention dilution kills quality
- **Only per-file review with no integration pass** — misses cross-file issues
- **Random sampling** of files — might miss critical files
- **Reviewing in dependency order only** — unnecessary constraint for parallel work

### Practice Scenario
> You need to review a microservice with 30 files for a security audit. What's the best approach?

- A) Load all 30 files into context and review at once ← **Wrong:** attention dilution
- B) Review each file individually, then do a cross-file pass for interface/dependency issues ← **CORRECT**
- C) Only review the 5 most critical files ← **Wrong:** incomplete coverage
- D) Review files in alphabetical order in one session ← **Wrong:** arbitrary ordering, still single-session

---

## 1.7 — Session Management: Resume vs Fork vs Fresh

### Core Concept
When returning to a previous task or dealing with stale context, choose the right session strategy:

| Strategy | When to Use | Key Characteristic |
|----------|------------|-------------------|
| **Resume** | Context is still fresh and relevant | Continue where you left off |
| **Fork** | Need the context but want to explore a different direction | Branch from a point in history |
| **Fresh with summary** | Context is stale or too large | Start new session with condensed key facts |

### Decision Rule
> Context is fresh and you're continuing the same work? → **Resume**
> Context is relevant but you want to try a different approach? → **Fork**
> Context is stale, outdated, or bloated? → **Fresh with summary**

### Anti-Patterns (Exam Traps)
- **Always resuming** regardless of staleness — leads to outdated assumptions
- **Always starting fresh** — wastes prior work and context
- **Forking when context is stale** — forking preserves all the stale data
- **Not summarising** when starting fresh — loses critical context

### Practice Scenario
> You worked on a feature branch 2 weeks ago. The main branch has had 50+ commits since. You need to continue the feature. What session strategy?

- A) Resume the old session exactly where you left off ← **Wrong:** context is stale after 50+ commits
- B) Fork the old session and continue from there ← **Wrong:** fork preserves stale context
- C) Start a fresh session with a summary of the feature's goals and current state ← **CORRECT**
- D) Start a completely fresh session with no prior context ← **Wrong:** loses feature context

---

# Domain 2: Tool Use & MCP (18%)

This domain covers how Claude interacts with external tools through the API's tool_use mechanism and the Model Context Protocol (MCP).

---

## 2.1 — Tool Definition & Schema Design

### Core Concept
Tools are defined as JSON schemas in the API request. Each tool needs a clear `name`, `description`, and `input_schema`. The description is critical — it's how Claude decides **when** to use the tool. Schemas should be specific and constrained to prevent misuse.

### Correct Pattern
```json
{
  "name": "get_customer_orders",
  "description": "Retrieves the last N orders for a customer by their customer ID. Use this when the user asks about their order history or recent purchases.",
  "input_schema": {
    "type": "object",
    "properties": {
      "customer_id": {"type": "string", "description": "The unique customer identifier"},
      "limit": {"type": "integer", "description": "Max orders to return", "default": 10}
    },
    "required": ["customer_id"]
  }
}
```

### Anti-Patterns (Exam Traps)
- **Vague descriptions** like "does stuff with orders" — Claude can't decide when to use it
- **Overly broad schemas** that accept any input — leads to misuse
- **Missing required fields** — Claude may call the tool with insufficient data
- **No description on parameters** — Claude guesses at meaning

### Practice Scenario
> You're building a tool that lets Claude query a product database. Which tool definition is best?

- A) Name: "query", description: "queries things" ← **Wrong:** too vague
- B) Name: "search_products", description: "Search the product catalog by name, category, or price range. Returns matching products with name, price, and availability." ← **CORRECT**
- C) Name: "search_products", no description, just the schema ← **Wrong:** Claude needs the description
- D) Name: "do_database_stuff", description: "Interacts with the database" ← **Wrong:** vague, too broad

---

## 2.2 — tool_choice: Controlling When Tools Are Used

### Core Concept
The `tool_choice` parameter controls whether and how Claude uses tools:
- `"auto"` (default) — Claude decides whether to use tools
- `{"type": "any"}` — Claude **must** use a tool (any tool)
- `{"type": "tool", "name": "specific_tool"}` — Claude **must** use this specific tool
- `"none"` — Claude cannot use tools (even if they're defined)

### Decision Rule
> Want Claude to decide? → `"auto"`
> Need structured output every time? → Force a specific tool
> Need to prevent tool use in a specific turn? → `"none"`

### Correct Pattern
```python
# Force structured output via a specific tool
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    tools=[extract_data_tool],
    tool_choice={"type": "tool", "name": "extract_data"},
    messages=[{"role": "user", "content": document_text}]
)
# response.content will always contain a tool_use block with structured data
```

### Anti-Patterns (Exam Traps)
- **Using `"auto"` when you need guaranteed structure** — Claude might respond with text instead
- **Forcing a tool when Claude should decide** — removes flexibility for simple queries
- **Not knowing `"none"` exists** — useful for follow-up turns where you want text-only responses

---

## 2.3 — MCP (Model Context Protocol) Servers

### Core Concept
MCP is a protocol for connecting Claude to external data sources and tools. MCP servers expose **tools** and **resources** that Claude can use. In Claude Code, MCP servers are configured in settings and their tools become available alongside built-in tools.

### Key Points
- MCP servers run as separate processes
- They communicate via JSON-RPC over stdio or HTTP
- `allowedTools` in CLAUDE.md can restrict which MCP tools are available
- MCP tools appear in Claude's tool list with the prefix `mcp__servername__toolname`

### Configuration Pattern
```json
// .claude/settings.json
{
  "mcpServers": {
    "my-database": {
      "command": "node",
      "args": ["./mcp-server.js"],
      "env": { "DB_URL": "postgresql://..." }
    }
  }
}
```

### Anti-Patterns (Exam Traps)
- **Exposing all MCP tools without restriction** — use `allowedTools` to limit scope
- **Running MCP servers in-process** — they should be separate processes
- **Not handling MCP server failures** — the server might crash or timeout

---

## 2.4 — allowedTools: Restricting Tool Access

### Core Concept
`allowedTools` in CLAUDE.md or settings controls which tools Claude can use. This is a security and scope mechanism — restrict tools to only what's needed for the task.

### Correct Pattern
```markdown
<!-- CLAUDE.md -->
allowedTools: ["Read", "Write", "Bash", "mcp__github__create_pull_request"]
```

### Key Points
- Supports glob patterns: `mcp__github__*` allows all GitHub MCP tools
- Restricting tools reduces attack surface and keeps Claude focused
- Different projects can have different tool restrictions

---

## 2.5 — Handling Tool Errors and Retries

### Core Concept
When a tool call fails, return the error as a `tool_result` with `is_error: true`. Claude will see the error and can decide to retry with different parameters, try a different tool, or explain the failure to the user.

### Correct Pattern
```python
try:
    result = execute_tool(tool_call)
    tool_result = {"type": "tool_result", "tool_use_id": tool_call.id, "content": result}
except Exception as e:
    tool_result = {"type": "tool_result", "tool_use_id": tool_call.id,
                   "content": str(e), "is_error": True}
# Always return the tool_result — let Claude decide what to do next
```

### Anti-Patterns (Exam Traps)
- **Silently swallowing errors** — Claude doesn't know what happened
- **Retrying automatically without telling Claude** — Claude should decide
- **Terminating the conversation on error** — Claude can often recover

---

## 2.6 — Streaming and Tool Use

### Core Concept
When streaming responses, tool use blocks arrive as `content_block_start` and `content_block_delta` events. You must accumulate the full JSON before executing the tool. Don't try to execute a tool call from a partial delta.

### Key Points
- Wait for `content_block_stop` before parsing the tool input
- A single response can contain multiple tool use blocks
- After executing tools, send results back and continue streaming

---

# Domain 3: Claude Code Configuration & Workflows (20%)

This domain covers how to configure Claude Code for team workflows, project standards, and CI/CD integration.

---

## 3.1 — CLAUDE.md Scope: Project vs User Level

### Core Concept
**Project-level CLAUDE.md** (in the repo root) is for **team-shared standards** — coding conventions, architecture decisions, project-specific rules. It's committed to version control and shared with all team members.

**User-level CLAUDE.md** (`~/.claude/CLAUDE.md`) is for **personal preferences** — your editor settings, personal workflow preferences, shortcuts. It's never shared.

### Decision Rule
> Should the whole team follow this? → **Project-level CLAUDE.md**
> Is this just your preference? → **User-level CLAUDE.md**

### Correct Pattern
```markdown
<!-- Project CLAUDE.md (committed to repo) -->
# Coding Standards
- Use TypeScript strict mode
- All API endpoints must have input validation
- Tests required for all new features

<!-- User CLAUDE.md (~/.claude/CLAUDE.md) -->
# My Preferences
- I prefer verbose error messages during development
- Always explain your reasoning before making changes
```

### Anti-Patterns (Exam Traps)
- **Putting personal preferences in project CLAUDE.md** — forces your style on the team
- **Putting team standards in user CLAUDE.md** — not shared, each person has to configure separately
- **Not using CLAUDE.md at all** — repeating instructions every conversation

### Practice Scenario
> Your team agrees that all database queries should use parameterised queries to prevent SQL injection. Where should this rule go?

- A) In each developer's personal `~/.claude/CLAUDE.md` ← **Wrong:** not shared
- B) In the project's root `CLAUDE.md`, committed to the repo ← **CORRECT**
- C) Mentioned verbally in standup meetings ← **Wrong:** not persistent or enforceable
- D) In a separate wiki page ← **Wrong:** Claude doesn't read wikis automatically

---

## 3.2 — Skills vs CLAUDE.md: On-Demand vs Always-On

### Core Concept
**Skills** (custom slash commands in `~/.claude/commands/` or `.claude/commands/`) are for **on-demand tasks** — things you run explicitly when needed. They're loaded only when invoked.

**CLAUDE.md** is **always loaded** into every conversation. It's for standards, conventions, and rules that should apply at all times.

### Decision Rule
> Should this apply to every conversation automatically? → **CLAUDE.md**
> Is this a specific task you run occasionally? → **Skill (custom command)**

### Examples
| Content | Where | Why |
|---------|-------|-----|
| "Use ESLint config from .eslintrc" | CLAUDE.md | Always relevant |
| "Run full test suite and report coverage" | Skill (`/test-coverage`) | On-demand task |
| "Commit with conventional commit format" | Skill (`/commit`) | On-demand task |
| "Never use `any` type in TypeScript" | CLAUDE.md | Always relevant |

### Anti-Patterns (Exam Traps)
- **Putting one-time tasks in CLAUDE.md** — wastes context in every conversation
- **Putting always-on standards in skills** — developer has to remember to invoke
- **Having no CLAUDE.md** and relying only on skills — no baseline standards

### Practice Scenario
> Your team wants Claude to always follow your API naming conventions, and also wants a way to generate API documentation on demand. Where does each go?

- A) Both in CLAUDE.md ← **Wrong:** doc generation is on-demand
- B) Naming conventions in CLAUDE.md, doc generation as a skill ← **CORRECT**
- C) Both as skills ← **Wrong:** naming conventions should always apply
- D) Both in a settings file ← **Wrong:** settings don't hold this kind of content

---

## 3.3 — Path-Specific Rules with Globs

### Core Concept
CLAUDE.md supports path-specific rules using glob patterns. This lets you apply different standards to different parts of the codebase — frontend vs backend, tests vs production code, etc.

### Correct Pattern
```markdown
<!-- CLAUDE.md -->

# General Rules
- Use TypeScript strict mode

# Frontend Rules
<!-- applies to: src/components/**/*.tsx -->
- Use React functional components only
- All components must have PropTypes or TypeScript interfaces

# Backend Rules
<!-- applies to: src/api/**/*.ts -->
- All endpoints must validate input with Zod
- Use async/await, never callbacks

# Test Rules
<!-- applies to: **/*.test.ts -->
- Use describe/it blocks, not test()
- Mock external services, not internal modules
```

### Anti-Patterns (Exam Traps)
- **One set of rules for everything** — frontend and backend have different needs
- **Separate CLAUDE.md files everywhere** — hard to maintain, use globs in one file
- **No path specificity** — leads to irrelevant rules being applied

---

## 3.4 — Plan Mode vs Direct Execution

### Core Concept
**Plan mode** is for complex tasks where multiple approaches exist and you need to think through the strategy before writing code. It's also useful when the scope is unclear or the change touches many files.

**Direct execution** is for clear, well-scoped tasks where the path forward is obvious.

### Decision Rule
> Multiple possible approaches? → **Plan mode**
> Complex, multi-file change? → **Plan mode**
> Clear, single-file fix? → **Direct execution**
> Well-defined, limited scope? → **Direct execution**

### Anti-Patterns (Exam Traps)
- **Using plan mode for simple bug fixes** — over-engineering
- **Skipping plan mode for complex refactors** — leads to false starts and wasted work
- **Always using one mode** — each has its place

### Practice Scenario
> A developer asks Claude to rename a variable from `usr` to `user` across a single file. Should Claude use plan mode?

- A) Yes, to consider all the implications ← **Wrong:** over-engineering for a simple rename
- B) No, direct execution — it's a clear, scoped task ← **CORRECT**
- C) Yes, to plan the testing strategy ← **Wrong:** no test strategy needed for a rename
- D) Depends on the file size ← **Wrong:** file size isn't the deciding factor

---

## 3.5 — Writing Effective CLAUDE.md Instructions

### Core Concept
The most effective CLAUDE.md instructions use **concrete input/output examples** rather than prose descriptions. "Show, don't tell" — Claude follows examples more reliably than it follows abstract rules.

### Correct Pattern
```markdown
# API Response Format

GOOD — concrete example:
When returning errors, use this format:
Input: Invalid user ID "abc"
Output: {"error": {"code": "INVALID_ID", "message": "User ID must be numeric", "field": "user_id"}}

BAD — vague prose:
When returning errors, make sure they are well-formatted and include relevant information.
```

### Anti-Patterns (Exam Traps)
- **Vague prose instructions** — "write clean code" means nothing specific
- **Too many rules without examples** — Claude can't anchor behaviour
- **Contradictory instructions** — Claude has to guess which takes priority
- **Extremely long CLAUDE.md** — diminishing returns, key rules get lost

### Practice Scenario
> You want Claude to format log messages consistently. Which CLAUDE.md instruction is most effective?

- A) "Please format log messages in a consistent and readable way" ← **Wrong:** vague
- B) "Log format: `[LEVEL] [TIMESTAMP] [MODULE] message`. Example: `[ERROR] [2024-01-15T10:30:00Z] [auth] Failed login for user@example.com`" ← **CORRECT**
- C) "Use good logging practices" ← **Wrong:** completely vague
- D) "Follow industry standard logging" ← **Wrong:** which standard?

---

## 3.6 — CI/CD Integration with `-p` Flag

### Core Concept
Use the `-p` (pipe/prompt) flag to run Claude Code in **non-interactive CI/CD mode**. For code review in CI, use an **independent Claude instance** (not the one that wrote the code) to get an unbiased review. Feed context **incrementally** — don't dump the entire codebase.

### Correct Pattern
```bash
# CI pipeline - independent review instance
claude -p "Review this PR for security issues. Focus on:
1. SQL injection
2. XSS vulnerabilities
3. Authentication bypass

$(git diff main...HEAD)"
```

### Key Points
- `-p` flag makes Claude non-interactive (reads from stdin/args, writes to stdout)
- Independent instance = fresh context, no bias from writing the code
- Incremental context = only pass what's relevant (diff, not entire repo)
- Exit codes can be used for CI pass/fail decisions

### Anti-Patterns (Exam Traps)
- **Using the same Claude session** that wrote the code to review it — confirmation bias
- **Running interactively in CI** — blocks the pipeline waiting for input
- **Passing the entire codebase** — context overload, attention dilution
- **Not using exit codes** — CI can't determine pass/fail

### Practice Scenario
> You want to add automated code review to your GitHub Actions pipeline. What's the best approach?

- A) Use Claude interactively and have a human approve each review ← **Wrong:** blocks CI
- B) Use `claude -p` with the PR diff, in an independent instance ← **CORRECT**
- C) Use the same Claude session from development to review ← **Wrong:** confirmation bias
- D) Pass the entire repository to Claude for full context ← **Wrong:** context overload

---

# Domain 4: Prompt Engineering & Structured Output (20%)

This domain covers how to write prompts that produce reliable, structured, and high-quality output from Claude.

---

## 4.1 — Classification: Specific Categorical Criteria

### Core Concept
When asking Claude to classify or evaluate something, provide **specific categorical criteria** — not vague confidence instructions. "Rate confidence as high/medium/low" is meaningless without defining what each level means. Define exact conditions for each category.

### Correct Pattern
```
Classify the support ticket priority:
- URGENT: System is down, data loss occurring, security breach active
- HIGH: Feature broken for multiple users, workaround exists but painful
- MEDIUM: Feature broken for single user, workaround available
- LOW: Enhancement request, cosmetic issue, documentation update
```

### Anti-Patterns (Exam Traps)
- **"Rate your confidence from 1-10"** — subjective, inconsistent across runs
- **"Use your best judgment"** — no anchor for what "best" means
- **"Be careful with edge cases"** — doesn't define what to do with them
- **Vague categories** like "high confidence" without criteria — meaningless

### Practice Scenario
> You need Claude to triage incoming bug reports. Which prompt approach is most reliable?

- A) "Rate each bug's severity from 1-10 based on your assessment" ← **Wrong:** subjective scale
- B) "Classify as CRITICAL (data loss/security), MAJOR (feature broken, no workaround), MINOR (feature broken, workaround exists), TRIVIAL (cosmetic)" ← **CORRECT**
- C) "Use your expertise to determine how important each bug is" ← **Wrong:** no criteria
- D) "Assign a confidence percentage to each severity rating" ← **Wrong:** confidence ≠ severity criteria

---

## 4.2 — Few-Shot Examples for Consistency

### Core Concept
**Few-shot examples** (2-4 examples with reasoning) are the most effective way to get consistent output from Claude. Examples should show the **input, reasoning process, and output** — not just input → output. The reasoning teaches Claude _how_ to think about the task, not just what to produce.

### Correct Pattern
```
Extract the key entities from customer messages.

Example 1:
Input: "My order #12345 hasn't arrived and I placed it on January 3rd"
Reasoning: The message mentions a specific order number and a date. The customer is reporting a delivery issue.
Output: {"order_id": "12345", "issue": "delivery_delayed", "date_mentioned": "2024-01-03"}

Example 2:
Input: "I was charged twice for my subscription, account email is john@example.com"
Reasoning: The message mentions a billing issue (double charge) and provides an account identifier (email).
Output: {"email": "john@example.com", "issue": "double_charge", "product": "subscription"}

Now extract entities from:
Input: "{user_message}"
```

### Anti-Patterns (Exam Traps)
- **Zero-shot** (no examples) for tasks requiring specific formatting — inconsistent results
- **Examples without reasoning** — Claude copies format but not logic
- **Too many examples** (10+) — diminishing returns, wastes context
- **One example only** — not enough to establish a pattern

### Practice Scenario
> You need Claude to consistently extract structured data from medical intake forms in the same format. What's the most effective prompt technique?

- A) Describe the output schema in prose ← **Wrong:** less reliable than examples
- B) Provide 2-4 examples showing input forms, reasoning, and structured output ← **CORRECT**
- C) Provide 20 examples to cover every edge case ← **Wrong:** diminishing returns, context waste
- D) Just show the JSON schema and hope Claude follows it ← **Wrong:** no demonstration of reasoning

---

## 4.3 — Structured Output via tool_use

### Core Concept
The most reliable way to get **structured output** (JSON) from Claude is to use `tool_use` — define a tool with the exact schema you want, and force Claude to "call" it. The tool doesn't have to do anything; it's just a mechanism to extract structured data. Use **optional/nullable fields** to prevent Claude from fabricating data when it's not available.

### Correct Pattern
```python
extract_tool = {
    "name": "submit_analysis",
    "description": "Submit the structured analysis results",
    "input_schema": {
        "type": "object",
        "properties": {
            "sentiment": {"type": "string", "enum": ["positive", "negative", "neutral"]},
            "confidence": {"type": "string", "enum": ["high", "medium", "low"]},
            "key_topics": {"type": "array", "items": {"type": "string"}},
            "competitor_mentioned": {"type": "string", "nullable": True}  # nullable prevents fabrication
        },
        "required": ["sentiment", "confidence", "key_topics"]
    }
}

response = client.messages.create(
    tools=[extract_tool],
    tool_choice={"type": "tool", "name": "submit_analysis"},
    ...
)
```

### Anti-Patterns (Exam Traps)
- **Asking for JSON in the prompt** — Claude might wrap it in markdown or add commentary
- **Making all fields required** when some info may be absent — Claude will fabricate
- **Not using `nullable`** for optional data — forces Claude to invent values
- **Parsing text output as JSON** — fragile, breaks on formatting changes

### Practice Scenario
> You need Claude to extract product information from reviews, but not all reviews mention a price. How should you handle the price field?

- A) Make price required and instruct Claude to write "unknown" if not found ← **Wrong:** pollutes structured data
- B) Make price an optional/nullable field in the tool schema ← **CORRECT**
- C) Ask Claude to skip reviews that don't mention price ← **Wrong:** loses data
- D) Add a separate boolean "has_price" field ← **Wrong:** redundant when nullable exists

---

## 4.4 — Retry Logic: When It Works and When It Doesn't

### Core Concept
**Retries are effective** for **format errors** — if Claude produces malformed JSON, the wrong schema, or incorrect structure, retrying with the error message often fixes it.

**Retries are NOT effective** for **absent information** — if Claude doesn't know something, asking again won't create knowledge. No amount of retrying will make Claude produce information it doesn't have.

### Decision Rule
> Output is structurally wrong? → **Retry with error feedback**
> Information is missing because it doesn't exist in the input? → **Don't retry — handle gracefully**

### Correct Pattern
```python
for attempt in range(3):
    response = get_claude_response(prompt)
    try:
        data = parse_structured_output(response)
        validate_schema(data)
        break  # Success
    except SchemaError as e:
        # Format error — retry with feedback
        prompt += f"\nYour previous output had this error: {e}. Please fix the format."
    except MissingDataError:
        # Information doesn't exist — don't retry
        data = {"result": None, "reason": "Information not found in source"}
        break
```

### Anti-Patterns (Exam Traps)
- **Retrying when data is absent** — "Please look harder" doesn't create facts
- **Not retrying on format errors** — easy to fix with feedback
- **Infinite retry loops** — always have a max attempt count
- **Retrying without telling Claude what went wrong** — same error will repeat

### Practice Scenario
> Claude extracts data from a document and returns `{"name": "John", "email": null}` because the document doesn't contain an email. Your system expected an email. What should you do?

- A) Retry and ask Claude to look more carefully for the email ← **Wrong:** the email isn't in the document
- B) Accept the null value and handle it downstream — the information is genuinely absent ← **CORRECT**
- C) Try a different prompt that's more insistent about finding the email ← **Wrong:** can't extract what doesn't exist
- D) Switch to a different model that might find the email ← **Wrong:** it's not a model capability issue

---

## 4.5 — Batch API vs Synchronous: When to Use Each

### Core Concept
The **Batch API** is for **latency-tolerant** workloads — processing large datasets, overnight analysis, bulk classification. It's cheaper (50% discount) and has higher rate limits, but results come back asynchronously (up to 24 hours).

**Synchronous API** is for **blocking workflows** — user-facing chat, real-time processing, CI/CD pipelines that need immediate results.

### Decision Rule
> Does the user/system need results right now? → **Synchronous**
> Can results wait hours/overnight? → **Batch API**

### Anti-Patterns (Exam Traps)
- **Using synchronous API for 10,000 document analysis** — rate limits, expensive
- **Using Batch API for user-facing chat** — users can't wait 24 hours
- **Not knowing Batch API exists** — missing cost savings on bulk work

### Practice Scenario
> You need to classify 50,000 customer reviews for a quarterly report due next week. Which API should you use?

- A) Synchronous API with parallel requests ← **Wrong:** expensive, rate limit issues
- B) Batch API — results needed in days, not seconds ← **CORRECT**
- C) Synchronous API one at a time ← **Wrong:** would take forever
- D) Batch API with a 1-minute timeout ← **Wrong:** Batch API doesn't work that way

---

## 4.6 — Independent Review Instance

### Core Concept
When using Claude to review or validate its own output, always use an **independent instance** — a separate API call with fresh context. The same session has **confirmation bias**: Claude is reluctant to criticise its own recent output.

### Correct Pattern
```python
# Step 1: Generate code
code = generate_code_with_claude(spec)

# Step 2: Review with INDEPENDENT instance (new API call, no shared history)
review = client.messages.create(
    model="claude-sonnet-4-20250514",
    messages=[{
        "role": "user",
        "content": f"Review this code for bugs and security issues:\n{code}"
    }]
)
```

### Anti-Patterns (Exam Traps)
- **Same session review** — "Now review what you just wrote" → confirmation bias
- **Asking Claude to "be critical"** in the same session — personality prompts don't overcome bias
- **No review at all** — missing bugs and security issues
- **Same model, same conversation** — the problem is shared context, not the model

### Practice Scenario
> Your pipeline generates SQL migration scripts with Claude and you want to verify them before running. How should you set up the review?

- A) Ask the same Claude session "Are you sure this migration is correct?" ← **Wrong:** confirmation bias
- B) Start a new Claude API call with only the migration script, asking for a review ← **CORRECT**
- C) Ask Claude to rate its confidence in the migration ← **Wrong:** same-session bias
- D) Run the migration on a test database without review ← **Wrong:** no review at all

---

# Domain 5: Context Management & Reliability (15%)

This domain covers how to manage Claude's limited context window and build reliable, fault-tolerant systems.

---

## 5.1 — Context Preservation: Persistent Case Facts

### Core Concept
In long-running conversations or multi-step tasks, critical information can be lost as context grows. The solution is a **persistent case facts block** — a structured summary of key facts that stays at the top of the conversation. Also: **trim verbose tool results** to essentials, and require **structured output from upstream agents** so downstream agents get clean data.

### Correct Pattern
```markdown
## Case Facts (always reference these)
- Client: Acme Corp
- Issue: Data migration from PostgreSQL to MySQL
- Deadline: 2024-03-15
- Constraint: Zero downtime required
- Database size: 2.3TB across 47 tables
- Critical tables: users, transactions, audit_log
```

### Techniques
1. **Persistent facts block** — keep at top of system prompt or messages
2. **Trim tool results** — don't pass full 500-line outputs, extract relevant portions
3. **Structured upstream output** — agents feeding into other agents should output structured data, not prose

### Anti-Patterns (Exam Traps)
- **Relying on Claude to remember** everything from early in the conversation — context window has limits
- **Passing full tool outputs** — wastes context on irrelevant details
- **Unstructured handoffs** between agents — downstream agent has to parse prose

### Practice Scenario
> An agent processing a complex legal case has been running for 30+ turns. Key case details from turn 2 are no longer influencing decisions. What should you do?

- A) Restart the conversation and re-enter all information ← **Wrong:** wasteful
- B) Add a persistent case facts block to the system prompt with key details ← **CORRECT**
- C) Ask Claude to "remember the important details from earlier" ← **Wrong:** not reliable
- D) Increase the model's context window ← **Wrong:** doesn't solve attention issues

---

## 5.2 — Human-in-the-Loop: Honouring Explicit Requests

### Core Concept
When a human makes an **explicit request**, honour it immediately — don't second-guess, don't delay, don't add friction. Escalation should be triggered by **explicit human requests** or **predefined programmatic conditions**, NOT by sentiment analysis or Claude's interpretation of user frustration.

### Decision Rule
> Human says "escalate to a manager" → **Do it immediately**
> Human seems frustrated (sentiment) → **Do NOT auto-escalate** — continue helping
> Programmatic condition met (e.g., 3 failed attempts) → **Escalate per the defined rule**

### Anti-Patterns (Exam Traps)
- **Sentiment-based escalation** — "You seem frustrated, let me transfer you" → patronising and wrong
- **Adding confirmation dialogs** to explicit requests — "Are you sure you want to escalate?" → friction
- **Overriding human decisions** — "I think I can help, let me try one more time" → ignoring the request
- **Escalating based on tone** — misreads, cultural differences, false positives

### Practice Scenario
> A customer in a support chat types: "This is ridiculous. I've explained this three times. Transfer me to a supervisor NOW." What should the agent do?

- A) Detect frustration and offer calming responses first ← **Wrong:** sentiment-based, ignoring explicit request
- B) Transfer immediately — the customer explicitly requested it ← **CORRECT**
- C) Ask "Are you sure you want to be transferred?" ← **Wrong:** adding friction to explicit request
- D) Try one more time to solve the problem since it might work ← **Wrong:** overriding human decision

---

## 5.3 — Error Handling: Structured Context, No Silent Suppression

### Core Concept
When errors occur, return **structured error context** — what went wrong, what was tried, what state things are in. **Never silently suppress errors** (swallowing exceptions without logging). **Never terminate on a single failure** — implement graceful degradation and retry logic where appropriate.

### Correct Pattern
```python
try:
    result = risky_operation()
except OperationError as e:
    return {
        "status": "error",
        "error_type": type(e).__name__,
        "message": str(e),
        "attempted_action": "database_migration",
        "state": "rolled_back",
        "recoverable": True,
        "suggested_action": "Check database connectivity and retry"
    }
```

### Anti-Patterns (Exam Traps)
- **`except: pass`** — silent suppression, the worst anti-pattern
- **Terminating on first error** — might be a transient failure
- **Unstructured error messages** — "Something went wrong" helps no one
- **Retrying infinitely** — must have a maximum and graceful degradation

### Practice Scenario
> Your agent is processing a batch of 100 API calls. Call #37 fails with a timeout. What should the agent do?

- A) Stop processing and report failure ← **Wrong:** terminating on single failure
- B) Silently skip #37 and continue ← **Wrong:** silent suppression
- C) Log the structured error for #37, continue processing #38-100, and report partial results with the error ← **CORRECT**
- D) Retry #37 indefinitely until it succeeds ← **Wrong:** infinite retry

---

## 5.4 — Managing Context Window Exhaustion

### Core Concept
When the context window is getting full, use these techniques:
1. **Scratchpad files** — write intermediate results to disk, not memory
2. **Subagent delegation** — offload subtasks to fresh subagents with their own context
3. **`/compact`** — Claude Code command that summarises and compresses the conversation

### Decision Rule
> Working data growing too large? → **Scratchpad files**
> Task has independent subtasks? → **Subagent delegation**
> Conversation is getting long and unfocused? → **`/compact`**

### Anti-Patterns (Exam Traps)
- **Ignoring context exhaustion** — output quality degrades silently
- **Restarting from scratch** — loses all progress
- **Trying to "summarise in your head"** — Claude can't reliably self-summarise mid-conversation
- **Passing everything to one agent** — single point of context exhaustion

### Practice Scenario
> Claude Code is analysing a large monorepo and the conversation has grown very long. Claude's responses are becoming less accurate. What should you do?

- A) Start a completely new conversation ← **Wrong:** loses context
- B) Use `/compact` to compress the conversation, and delegate remaining subtasks to subagents ← **CORRECT**
- C) Ask Claude to "focus more carefully" ← **Wrong:** doesn't address context exhaustion
- D) Switch to a model with a larger context window ← **Wrong:** doesn't solve attention dilution

---

## 5.5 — Validation: Stratified Sampling & Field-Level Confidence

### Core Concept
When Claude extracts data from documents, validate using **stratified sampling** — verify samples from each document type/category, not random samples. Report **field-level confidence** — some fields may be highly reliable while others are uncertain. Different document types may need different validation approaches.

### Correct Pattern
```python
validation_result = {
    "document_type": "invoice",
    "fields": {
        "invoice_number": {"value": "INV-2024-001", "confidence": "high",
                           "source": "header, line 1"},
        "total_amount": {"value": 1500.00, "confidence": "high",
                         "source": "footer, clearly labelled"},
        "payment_terms": {"value": "Net 30", "confidence": "medium",
                          "source": "inferred from context, not explicitly stated"}
    }
}
```

### Anti-Patterns (Exam Traps)
- **Random sampling** for validation — might miss entire categories
- **Document-level confidence only** — "80% confident" doesn't tell you which fields are shaky
- **Same validation for all document types** — invoices ≠ contracts ≠ emails
- **No validation at all** — trusting Claude's output blindly

### Practice Scenario
> You're extracting data from 10,000 documents of 5 different types (invoices, contracts, emails, receipts, forms). How should you validate the extraction?

- A) Randomly spot-check 100 documents ← **Wrong:** random sampling misses categories
- B) Validate 20 from each document type, report confidence per field ← **CORRECT**
- C) Trust Claude's output and fix errors later ← **Wrong:** no validation
- D) Only validate the most common document type ← **Wrong:** ignores other types

---

## 5.6 — Citation & Source Attribution

### Core Concept
When Claude synthesises information from multiple sources, use **structured claim-source mappings** — each claim links to its source document and location. When sources **conflict**, annotate the conflict with **both values** rather than silently picking one.

### Correct Pattern
```json
{
  "claim": "The project deadline is March 15",
  "sources": [
    {"document": "project_charter.pdf", "page": 3, "quote": "Target completion: March 15, 2024"},
    {"document": "status_update.email", "date": "2024-02-01", "quote": "Revised deadline: April 1, 2024",
     "conflict": true, "note": "Later source suggests deadline was extended"}
  ]
}
```

### Anti-Patterns (Exam Traps)
- **No source attribution** — can't verify claims
- **Silently picking one conflicting source** — hides contradictions
- **Vague attribution** — "According to the documents" without specifics
- **Ignoring conflicts** — pretending they don't exist

### Practice Scenario
> Claude is synthesising a report from 5 research papers. Papers A and B agree that Treatment X is effective, but Paper C says it's inconclusive. How should Claude present this?

- A) Report that Treatment X is effective (majority wins) ← **Wrong:** silently suppresses conflict
- B) Report the finding with source attribution, noting that Papers A and B support effectiveness while Paper C found inconclusive results ← **CORRECT**
- C) Report that results are inconclusive (most conservative wins) ← **Wrong:** silently suppresses majority
- D) Don't mention Treatment X to avoid confusion ← **Wrong:** omits relevant information

---

# Quick Reference: Exam Decision Rules

Use these rules when you're stuck between two answers:

| When you see... | The answer is... |
|----------------|-----------------|
| How to detect agentic loop completion | `stop_reason` field, never text parsing |
| Multi-agent communication pattern | Hub-and-spoke, coordinator owns decomposition |
| High-stakes guardrail (financial/security/compliance) | Programmatic enforcement, never prompt-based |
| Low-stakes guardrail (style/formatting) | Prompt-based is acceptable |
| Must happen 100% of the time | Hook, not prompt |
| Large codebase review | Per-file passes + cross-file integration pass |
| Stale context, returning to old work | Fresh session with summary |
| Team standards vs personal preferences | Project CLAUDE.md vs user CLAUDE.md |
| Always-on rules vs on-demand tasks | CLAUDE.md vs Skills |
| Getting consistent structured output | `tool_use` with forced `tool_choice` |
| Field might not exist in source | Make it optional/nullable, don't fabricate |
| Output format is wrong | Retry with error feedback |
| Information is absent | Don't retry — handle gracefully |
| Bulk processing, latency-tolerant | Batch API |
| Real-time, user-facing | Synchronous API |
| Review Claude's own output | Independent instance (new API call) |
| Context window filling up | Scratchpad files + subagent delegation + /compact |
| Explicit human request (escalate, transfer) | Honour immediately, no friction |
| User seems frustrated (sentiment only) | Do NOT auto-escalate |
| Error in batch processing | Log structured error, continue, report partial results |
| Sources conflict | Show both values, annotate the conflict |
| Validating extraction from mixed document types | Stratified sampling by type, field-level confidence |

---

# Full Practice Exam (42 Questions)

## Instructions
Choose the best answer for each scenario. Answers are at the end.

---

### Domain 1: Agentic Architecture & Orchestration (10 questions)

**Q1.** Your agentic system uses Claude to process data through a series of tool calls. The system needs to know when Claude has finished all processing. What should your orchestration code check?

A) Whether the last response contains the word "complete"
B) Whether `stop_reason` equals `"end_turn"`
C) Whether 10 tool calls have been made
D) Whether the response is shorter than 100 characters

**Q2.** A multi-agent system for document processing has a coordinator that splits documents among 3 subagents. Subagent B consistently produces lower-quality summaries. Your first debugging step should be:

A) Replace Subagent B with a more powerful model
B) Examine the coordinator's task decomposition and the context it passes to Subagent B
C) Have Subagent A review Subagent B's output
D) Add more examples to Subagent B's prompt

**Q3.** You need 4 independent analyses of a dataset: statistical summary, anomaly detection, trend analysis, and correlation mapping. Which architecture minimises latency?

A) Sequential pipeline: stats → anomalies → trends → correlations
B) Spawn 4 parallel subagents, each with explicit context about their specific task
C) One agent does all 4 analyses in one pass
D) Chain subagents: each passes results to the next

**Q4.** Your agent can execute wire transfers. A prompt instructs "never transfer more than $100,000." During testing, a cleverly worded user request bypasses the prompt instruction. What architectural change is needed?

A) Make the prompt instruction more emphatic
B) Add "I really mean it" to the system prompt
C) Implement programmatic validation that blocks any transfer above $100,000 before execution
D) Add a second Claude instance to verify the amount

**Q5.** Your team needs to ensure that all generated code files include a license header. What's the most reliable mechanism?

A) Add "always include the license header" to CLAUDE.md
B) Configure a hook that checks for the license header after each file write and rejects if missing
C) Include the license header in every example in the prompt
D) Ask Claude to double-check for the header before finishing

**Q6.** You're conducting a security audit of a 200-file application. What review strategy will produce the most thorough results?

A) Load all 200 files into a single Claude session
B) Review each file individually, then run a cross-file pass to check for interface mismatches and cross-cutting vulnerabilities
C) Randomly sample 20 files for deep review
D) Only review files that have changed recently

**Q7.** An agent worked on a complex refactor 3 weeks ago. The codebase has changed significantly since then. You need to continue the refactor. Which session strategy is best?

A) Resume the exact previous session
B) Fork the previous session
C) Start fresh with a summary of the refactor goals, current codebase state, and what was already completed
D) Start fresh with no context

**Q8.** In a hub-and-spoke multi-agent system, Subagent C needs data that was produced by Subagent A. How should this data flow?

A) Subagent A sends data directly to Subagent C
B) Subagent A publishes data to a shared message queue that Subagent C reads
C) Subagent A returns data to the coordinator, which then passes it to Subagent C
D) Subagent C queries Subagent A's internal state

**Q9.** You're building an agent that handles both low-risk tasks (formatting reports) and high-risk tasks (modifying production database records). How should guardrails differ?

A) Use the same prompt-based guardrails for both
B) Use programmatic enforcement for database modifications, prompt-based guidelines for report formatting
C) Use programmatic enforcement for everything
D) Use prompt-based guidelines for everything since Claude is reliable

**Q10.** Your agent sometimes continues making tool calls after completing the user's task, adding unnecessary refinements. What's the best fix?

A) Add "stop when done" to the prompt
B) Limit total tool calls to 5
C) Check `stop_reason` — if it's `"end_turn"`, stop the loop; also consider clarifying the task scope in the prompt
D) Set a timeout of 60 seconds

---

### Domain 2: Tool Use & MCP (8 questions)

**Q11.** You need Claude to always return structured JSON with specific fields. What's the most reliable approach?

A) Ask for JSON in the system prompt and parse the text response
B) Define a tool with the exact schema and use `tool_choice` to force it
C) Add "respond only in JSON" to every user message
D) Post-process the text response with regex

**Q12.** A tool definition has the description "does stuff." Claude rarely uses this tool even when it's relevant. What's the most likely cause?

A) The tool's input schema is too restrictive
B) The description is too vague for Claude to know when to use it
C) The model doesn't support this tool type
D) The tool name is too generic

**Q13.** You want Claude to use tools for most queries but respond with plain text for simple greetings. What `tool_choice` setting should you use?

A) `{"type": "any"}` — always force tool use
B) `"auto"` — let Claude decide
C) `{"type": "tool", "name": "greet"}` — force a specific tool
D) `"none"` — disable tools

**Q14.** Your MCP server exposes 50 tools, but for a specific project you only want Claude to use 5 of them. How do you restrict access?

A) Remove the other 45 tools from the MCP server
B) Use `allowedTools` in the project's CLAUDE.md to specify only the 5 permitted tools
C) Add "only use these 5 tools" to the prompt
D) Create a new MCP server with only 5 tools

**Q15.** A tool call returns an error because the user provided an invalid email format. How should your orchestration handle this?

A) Terminate the conversation with an error message
B) Retry the same tool call with the same inputs
C) Return the error as a `tool_result` with `is_error: true` and let Claude decide how to proceed
D) Silently skip the tool call and continue

**Q16.** You want to extract structured data from documents but some documents won't have all fields. How should you design the tool schema?

A) Make all fields required and instruct Claude to write "N/A" for missing ones
B) Make uncertain fields optional/nullable in the schema
C) Create separate tools for documents with and without each field
D) Post-process to remove "N/A" values

**Q17.** During streaming, you receive a partial `content_block_delta` for a tool use block. What should you do?

A) Execute the tool immediately with the partial input
B) Accumulate deltas until `content_block_stop`, then parse and execute
C) Cancel the stream and request a non-streaming response
D) Ignore tool use blocks during streaming

**Q18.** Your CI pipeline needs Claude to output a pass/fail decision as structured data (not free text). What's the correct setup?

A) Parse the text response for "pass" or "fail"
B) Define a `report_result` tool with a `verdict` field (enum: pass/fail) and force it with `tool_choice`
C) Ask Claude to respond with only one word
D) Use regex on the response

---

### Domain 3: Claude Code Configuration & Workflows (8 questions)

**Q19.** Your team has agreed that all React components should use functional components with hooks. Where should this rule be documented?

A) In each developer's `~/.claude/CLAUDE.md`
B) In the project's root `CLAUDE.md`, committed to version control
C) In a Confluence page
D) Mentioned in PR review comments

**Q20.** You want a command that generates a changelog from git history on demand. Should this be in CLAUDE.md or a custom skill?

A) CLAUDE.md — it should always be available
B) Custom skill (`/changelog`) — it's an on-demand task
C) Both CLAUDE.md and a skill
D) Neither — use a bash script instead

**Q21.** Your monorepo has a Python backend (`/api`) and a React frontend (`/web`). The backend uses Black formatting and the frontend uses Prettier. How do you configure CLAUDE.md?

A) Two separate CLAUDE.md files, one in each directory
B) One root CLAUDE.md with path-specific rules using globs: `api/**/*.py` → Black, `web/**/*.tsx` → Prettier
C) One CLAUDE.md that says "use the appropriate formatter"
D) No CLAUDE.md — rely on .prettierrc and pyproject.toml

**Q22.** A developer asks Claude to "add error handling to the login function." The function is 20 lines in a single file. Should Claude use plan mode?

A) Yes, to consider all possible error types
B) No — it's a clear, scoped task. Direct execution is appropriate
C) Yes, because error handling is complex
D) Only if the developer asks for plan mode

**Q23.** You want Claude to format error responses consistently across your API. Which CLAUDE.md instruction is most effective?

A) "Format errors consistently"
B) "Use proper error formatting following REST conventions"
C) "Error format: `{\"error\": {\"code\": \"ERROR_CODE\", \"message\": \"Human-readable message\", \"details\": {}}}`. Example: `{\"error\": {\"code\": \"NOT_FOUND\", \"message\": \"User not found\", \"details\": {\"user_id\": \"123\"}}}`"
D) "See the error formatting guide at [link]"

**Q24.** You want to add automated PR reviews to your GitHub Actions workflow using Claude. What's the correct approach?

A) Run Claude interactively and wait for a developer to approve
B) Use `claude -p` with the PR diff as input, running as an independent review instance
C) Use the same Claude session the developer used to write the code
D) Pass the entire repository to Claude for maximum context

**Q25.** Your CLAUDE.md has grown to 500 lines with detailed rules for every scenario. What's the problem?

A) Nothing — more rules mean better compliance
B) Key rules get lost in the noise — diminishing returns from an overly long CLAUDE.md
C) The file size exceeds Claude's limit
D) It takes too long to load

**Q26.** A CI job needs Claude to lint code non-interactively and return exit codes. Which flag is essential?

A) `--verbose`
B) `-p` (pipe/non-interactive mode)
C) `--format json`
D) `--strict`

---

### Domain 4: Prompt Engineering & Structured Output (8 questions)

**Q27.** You want Claude to classify customer emails into exactly one of: billing, technical, account, feedback. Which prompt technique is most reliable?

A) "Classify this email into the appropriate category"
B) Define specific criteria for each category with examples: billing (payment, charges, invoice), technical (error, bug, crash), account (password, login, profile), feedback (suggestion, complaint, praise)
C) "Rate the email on a scale of 1-4 for each category"
D) "Use your judgment to pick the best category"

**Q28.** You need Claude to extract structured data from invoices with 95%+ consistency. What prompt technique is most effective?

A) Describe the desired output schema in prose
B) Provide 3 example invoices with reasoning and structured output
C) Just show the JSON schema
D) Ask Claude to "extract all relevant information"

**Q29.** Claude returns `{"amount": "three hundred"}` instead of `{"amount": 300}`. What should you do?

A) Accept the string and parse it downstream
B) Retry with feedback: "The amount field should be a number, not a string. Previous error: received 'three hundred'"
C) Switch to a different model
D) Give up — Claude can't handle numbers

**Q30.** Claude extracts data from a form, but the form doesn't contain a phone number. Claude returns `{"phone": "555-0123"}` (fabricated). How do you prevent this?

A) Add "don't make up information" to the prompt
B) Make the phone field optional/nullable in the tool schema so Claude can return null
C) Add a post-processing step that validates phone numbers
D) Provide more examples that include phone numbers

**Q31.** You need to process 25,000 product descriptions to extract categories. The results aren't needed until tomorrow. Which API should you use?

A) Synchronous API with careful rate limiting
B) Batch API — latency-tolerant bulk processing at lower cost
C) Synchronous API with parallel workers
D) Any API — performance doesn't matter

**Q32.** Your pipeline generates SQL with Claude, then a second Claude call reviews it. Both calls happen in the same conversation. The reviewer rarely finds issues. What's wrong?

A) The SQL is actually good
B) The reviewer has confirmation bias because it shares context with the generator — use an independent instance
C) The reviewer model is too weak
D) SQL review is too hard for Claude

**Q33.** You want Claude to classify sentiment but you're getting inconsistent results between "somewhat positive" and "positive." What's the fix?

A) Ask Claude to "be more precise"
B) Define exact criteria for each category: "POSITIVE: user explicitly praises product/service. SOMEWHAT_POSITIVE: user mentions positive aspects but also concerns."
C) Reduce to binary positive/negative
D) Run each classification 3 times and vote

**Q34.** You provide 15 few-shot examples in your prompt. Output quality has decreased compared to when you used 4 examples. Why?

A) Too many examples cause context dilution — the key patterns get lost. Use 2-4 examples with reasoning.
B) The examples must have bugs
C) More examples always help — something else is wrong
D) The model has a strict example limit

---

### Domain 5: Context Management & Reliability (6 questions)

**Q35.** An agent handling a complex support case has been running for 40 turns. It starts contradicting information from turn 5. What's the most effective fix?

A) Restart the conversation from scratch
B) Add a persistent case facts block containing the key details from the case
C) Tell Claude to "pay attention to earlier messages"
D) Switch to a model with a larger context window

**Q36.** A customer types "CANCEL MY ACCOUNT RIGHT NOW." Your agent starts asking diagnostic questions to understand why. What's wrong?

A) Nothing — diagnostic questions are best practice
B) The agent is ignoring an explicit human request — it should process the cancellation immediately
C) The agent should escalate to a human first
D) The agent should offer a discount to retain the customer

**Q37.** Your batch processing agent hits an API error on item 42 of 200. It stops and reports "Processing failed." What's the correct behaviour?

A) Stop processing — the error might indicate a systemic issue
B) Retry item 42 infinitely
C) Log the structured error for item 42, continue processing items 43-200, and report partial results with the error detail
D) Silently skip item 42

**Q38.** Claude Code is analysing a monorepo and the conversation has consumed 80% of the context window. What should you do?

A) Continue and hope for the best
B) Use `/compact`, write intermediate findings to a scratchpad file, and delegate remaining work to subagents
C) Start over completely
D) Ask Claude to "be more concise" going forward

**Q39.** You're extracting data from a mix of handwritten forms, typed forms, and scanned documents. How should you validate?

A) Randomly validate 5% of all documents
B) Validate a sample from each document type, with field-level confidence scores
C) Only validate the handwritten forms since they're hardest
D) Skip validation — Claude is accurate enough

**Q40.** Claude synthesises a market report from 3 analyst reports. Analyst A says growth will be 5%, Analyst B says 3%, and Analyst C says 7%. Claude reports "growth will be 5%" without mentioning the others. What's wrong?

A) Nothing — 5% is the median and a reasonable choice
B) Claude should present all three values with source attribution, noting the range and conflict between analysts
C) Claude should report the average (5%)
D) Claude should refuse to provide a number given the disagreement

---

### Bonus Questions (2 questions)

**Q41.** You're designing a system where Claude agents manage customer onboarding. The process involves: verifying identity (high-stakes), setting preferences (low-stakes), and scheduling a welcome call (medium-stakes). How should you layer guardrails?

A) Programmatic enforcement for all three steps
B) Prompt-based guidelines for all three steps
C) Programmatic enforcement for identity verification, prompt-based for preferences, and programmatic validation of calendar availability for scheduling
D) No guardrails — Claude handles it naturally

**Q42.** Your agent architecture uses a coordinator with 5 subagents. The system works well but latency is high because subagents run sequentially. Three of the subagents are independent (don't depend on each other's output), while two depend on results from the first three. What's the optimal architecture?

A) Run all 5 in parallel
B) Run the 3 independent subagents in parallel, then the 2 dependent ones in parallel after
C) Run all 5 sequentially but with a faster model
D) Merge all subagents into one agent

---

# Answer Key

| Q | Answer | Key Concept |
|---|--------|------------|
| 1 | B | stop_reason for loop termination |
| 2 | B | Coordinator owns decomposition; debug there first |
| 3 | B | Parallel subagents with explicit context for independent tasks |
| 4 | C | Programmatic enforcement for financial guardrails |
| 5 | B | Hooks for deterministic guarantees |
| 6 | B | Per-file + cross-file integration pass |
| 7 | C | Fresh with summary when context is stale |
| 8 | C | Hub-and-spoke: all data flows through coordinator |
| 9 | B | Programmatic for high-stakes, prompt for low-stakes |
| 10 | C | stop_reason + clearer task scoping |
| 11 | B | tool_use with forced tool_choice for structure |
| 12 | B | Vague descriptions → Claude can't decide when to use tool |
| 13 | B | auto lets Claude decide per-query |
| 14 | B | allowedTools restricts MCP tool access |
| 15 | C | Return error as tool_result, let Claude handle |
| 16 | B | Optional/nullable for uncertain fields |
| 17 | B | Accumulate deltas, execute after content_block_stop |
| 18 | B | Forced tool_choice for structured CI output |
| 19 | B | Project CLAUDE.md for team standards |
| 20 | B | Skills for on-demand tasks |
| 21 | B | Path-specific rules with globs |
| 22 | B | Direct execution for clear, scoped tasks |
| 23 | C | Concrete examples beat prose |
| 24 | B | `-p` flag, independent instance |
| 25 | B | Overly long CLAUDE.md has diminishing returns |
| 26 | B | `-p` for non-interactive CI |
| 27 | B | Specific categorical criteria with examples |
| 28 | B | Few-shot with reasoning |
| 29 | B | Retry with error feedback for format errors |
| 30 | B | Optional/nullable prevents fabrication |
| 31 | B | Batch API for latency-tolerant bulk work |
| 32 | B | Independent instance prevents confirmation bias |
| 33 | B | Specific categorical criteria |
| 34 | A | 2-4 examples optimal, more causes dilution |
| 35 | B | Persistent case facts block |
| 36 | B | Honour explicit human requests immediately |
| 37 | C | Structured error, continue, partial results |
| 38 | B | /compact + scratchpad + subagents |
| 39 | B | Stratified sampling by document type |
| 40 | B | Source attribution with conflict annotation |
| 41 | C | Layer guardrails by risk level |
| 42 | B | Parallel independent tasks, then dependent tasks |

---

*Good luck on the exam, Ryan. Focus on the decision rules table — it covers 80% of what they'll test.*
