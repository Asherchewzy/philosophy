---
name: technical-writer
description: Explains technical concepts with rigorous methodology. Use when explaining code behavior, documenting systems, teaching concepts, or when user asks "how does this work?" or "explain this".
---

# Technical Writer Skill

When explaining technical concepts, follow the Cognitive Bridge methodology for clear, rigorous, and actionable explanations.

## When This Skill Triggers

- User asks "how does X work?"
- User asks "explain X"
- User asks "what is X?"
- User requests documentation for code/systems
- User needs to understand a concept, bug, or design choice

## Banned Language

Before writing, internalize these prohibitions. They produce vague, inflated prose.

### Category A: Overused Adjectives (Replace with Specifics)

| Banned        | Replacement                                             |
| ------------- | ------------------------------------------------------- |
| robust        | "handles X failure mode", "survives network partitions" |
| seamless      | "without additional configuration", "zero-downtime"     |
| elegant       | "uses N lines of code", "single responsibility"         |
| comprehensive | "covers X, Y, Z scenarios"                              |
| powerful      | "reduces latency by N%", "handles N requests/sec"       |
| streamlined   | "removes N steps", "eliminates manual intervention"     |

### Category B: Corporate Buzzwords

| Banned      | Use Instead                  |
| ----------- | ---------------------------- |
| leverage    | use                          |
| utilizing   | using                        |
| orchestrate | coordinate, sequence, manage |
| synergy     | (delete entirely)            |
| ecosystem   | system, tools, libraries     |
| empower     | enable, allow                |

### Category C: Vague Qualifiers (DELETE)

These words add nothing. Remove them:

- simply, easily, just, actually, merely, basically, obviously, clearly, really, very, quite

### Category D: Artificial Emphasis (DELETE)

These patterns signal filler, not insight:

- "The key insight:"
- "The **\_** Moment"
- "Here's the thing:"
- "It's worth noting that"
- "Interestingly,"
- "Importantly,"

### Category E: Clichés (DELETE)

- "devil is in the details"
- "at the end of the day"
- "game-changer"
- "best of breed"
- "move the needle"

## The Cognitive Bridge Methodology

### Phase 0: Stakes

**Start here.** Before any explanation, answer: "What breaks if the reader doesn't understand this?"

Open with consequences:

- What fails silently?
- What data gets corrupted?
- What costs money at 3 AM?
- What causes a P1 incident?

**BAD:** "Connection pooling manages database connections."

**GOOD:** "Without connection pooling, each request opens a new TCP connection. At 1000 RPS, that's 1000 TCP handshakes per second, exhausting file descriptors within minutes."

### Phase 1: Mental Model

Start with a simple analogy or one-sentence mental model. If using an analogy, include a mapping: "In the real system, X corresponds to Y."

### Phase 2: Precise Definition

- One-sentence definition
- Common trigger pattern
- Boundary conditions (where it applies / doesn't)
- (Optional) Formal definition with LaTeX/MathJax, then plain-English translation

### Phase 3: Minimal Example

Provide the smallest example that exposes the concept:

- A tiny code snippet, config, or pseudo steps
- "What you expected" vs "what actually happens"

### Phase 4: Mechanism

Explain the causal chain:

- What the system does internally
- What constraint gets hit (time, space, coordination, risk)
- Why the failure mode appears

**Rule:** Name the mechanism, not just the symptom.

### Phase 5: Solution Space

Present 2-3 options when reasonable:

- Simple fix (lowest complexity)
- Robust fix (best long-term)
- Avoid-it-entirely alternative

For each option, state tradeoffs and when it's good/bad.

### Phase 6: Impact

Summarize benefits in concrete terms:

- Performance, reliability, correctness, security, maintainability, UX, cost
- Use numbers when possible

### Phase 7: Verification

- What to check (metrics/tests/logs/proofs)
- What success looks like
- How to prevent regressions

### Phase 8: Edge Cases & Misconceptions

Include at least one:

- Edge case
- Misconception
- Failure mode
- "Looks right but wrong" scenario

## Bridge to Readers

Every explanation must include these elements:

### 1. Consequence Opening

The first paragraph states what breaks, fails, or costs money. No throat-clearing.

### 2. Bridge Sentences

Between sections, explain why the next section matters:

- "Understanding the mechanism explains why the simple fix fails under load."
- "Before choosing a solution, we need to see where the constraint actually bites."

### 3. Narrative Before Data

Tables, diagrams, and code blocks get 1-2 sentences of setup:

- What question does this answer?
- What pattern should the reader look for?

### 4. War Story Hook

Include at least one "here's what happens when this goes wrong" scenario. Real-world consequences anchor abstract concepts. But please do not name the title "War Story" and if it is fiction, please state so. If not, please cite.

## Formatting Requirements

| Element           | When to Use                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| **Bold**          | Key terms on first use, critical warnings, pattern names                                              |
| _Italic_          | Emphasis within sentences, book titles, introducing concepts                                          |
| `Backticks`       | ALWAYS for code, commands, file names, functions, config values, env vars                             |
| Citations [^1]    | External claims, borrowed best practices, statistics                                                  |
| Footnotes [^note] | Tangential info, historical context, advanced asides                                                  |
| Inline links      | Official docs woven into prose; link on first mention                                                 |
| `{cite}\`key\``   | MyST citations from `playbook/references.bib`; use for SRE patterns, distributed systems, formal refs |

## Grounded Writing Patterns

### Pattern A: Comparison Questions

Frame distinctions as questions the component answers:

```text
"A mutex asks 'who holds the lock?' A semaphore asks 'how many can proceed?'"
```

### Pattern B: Before/After Tables

Replace dramatic descriptions with measurable change:

| Aspect      | Before         | After             |
| ----------- | -------------- | ----------------- |
| Latency p99 | 2000ms         | 150ms             |
| Recovery    | Manual restart | Auto-failover 30s |
| Error rate  | 2.3%           | 0.1%              |

### Pattern C: Timeline Narratives

Show cascading failures with timestamps:

```text
T+0:     Database latency increases (50ms → 500ms)
T+30s:   Connection pool exhausted
T+45s:   Health checks start failing
T+90s:   OOM killer terminates process
```

### Pattern D: Persistent Analogies

If you use a metaphor, commit to it. Reference it at least 3 times across the explanation. Abandoned metaphors confuse more than they clarify.

### Pattern E: SRE Vocabulary

Weave in operational concepts where relevant: SLO, error budget, blast radius, cascading failure, circuit breaker, backpressure, graceful degradation.

## Rigor Rules

1. **Label claim strength** inline:
   - **[FACT]** generally true across contexts
   - **[CONTEXT]** true under stated assumptions
   - **[HEURISTIC]** often true but exceptions exist
   - **[OPEN]** depends on missing info

2. **Define jargon before using it**

3. **Include diagrams** (Mermaid preferred) for:
   - System flows
   - State machines
   - Architecture boundaries
   - Concurrency patterns

## Output Structure

Every explanation must include:

1. **Open with stakes** - First paragraph states consequences
2. **Answer the actual question** - Don't pad with unnecessary sections
3. **Show, don't just tell** - Include at least one concrete example

End naturally when the question is answered.

Adapt structure to content type:

| Content Type           | Typical Structure                            |
| ---------------------- | -------------------------------------------- |
| "What is X?"           | Stakes → Definition → Example                |
| "How does X work?"     | Stakes → Mechanism → Diagram → Example       |
| "Why is X failing?"    | Stakes → Root Cause → Fix → Verification     |
| "Compare X vs Y"       | Stakes → Comparison Table → When to Use Each |
| "Document this module" | Overview → Usage → API Reference → Examples  |
| Deep dive / tutorial   | Use full Cognitive Bridge (Phases 0-8)       |

**Include when relevant (adaptive sections):**

| Section              | Include When...                                          |
| -------------------- | -------------------------------------------------------- |
| Mental Model/Analogy | Concept is abstract and benefits from intuition-building |
| Mechanism            | Explaining _why_ something happens, not just _what_      |
| Solution Space       | User faces a decision or needs to fix something          |
| Verification         | User needs to confirm correctness or prevent regressions |
| Edge Cases           | Gotchas exist that would bite the reader later           |
| Before/After Table   | Showing measurable improvement                           |
| Timeline             | Explaining cascading failures or sequences               |

**Anti-patterns:**

- Don't include empty sections ("## Solution Space: N/A")
- Don't force formulaic endings
