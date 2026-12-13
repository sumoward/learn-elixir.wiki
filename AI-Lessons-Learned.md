# AI & Agent Lessons Learned (Elixir)

This page records what we learned about working with AI and autonomous coding agents while building **Learn Elixir** (`sumoward/learn-elixir`, Day 1 of the language-a-day series).

## How AI & Agents Interacted with Elixir

- **Fast, deterministic OTP feedback loops:** Elixir's `mix test`, ExUnit doctests, and zero-dependency OTP primitives (`GenServer`, `Supervisor`, `Task`, `Registry`) gave the coding agent an unusually tight verify-and-iterate loop. Crash recovery and supervision restarts could be tested deterministically in milliseconds without mocking external services or spinning up containers.
- **Readable, auditable code for AI review:** Pattern matching, explicit data pipelines, and immutable structs made the generated implementation easy for a second AI reviewer (Devin Review) to reason about edge cases without getting lost in hidden mutable state.
- **Zero-dependency design reduced drift:** Keeping `deps: []` meant the agent never struggled with outdated Hex packages, version conflicts, or hallucinated third-party APIs — every call targeted stable Elixir/OTP standard library modules.

## What Automated Review & CI Caught

The project went through four merged PRs (#1–#4), which turned into a textbook example of an **agent-builds + agent-reviews** loop:

1. **PR #1 (Initial build):** Delivered the supervised job queue, 10 guided lessons, `mix lesson` CLI, and 17 tests. CI passed, but Devin Review spotted subtle Unicode edge cases in the custom word tokenizer: **Hindi combining marks** and **Greek final sigma**.
2. **PR #2 (Unicode fixes):** Fixed both tokenizer bugs cleanly. On review, Devin Review caught another real edge case: **emoji keycap sequences** (e.g. `1️⃣First first`).
3. **PR #3 (Keycap fix + pushing back on scope):** Fixed keycap sequence handling. Devin Review also flagged `room1️⃣`, which the agent evaluated against the repo's teaching goal and intentionally pushed back on as an out-of-scope nit rather than over-engineering a full UAX #29 Unicode segmenter.
4. **PR #4 (Documenting intentional boundaries):** Explicitly documented the tokenizer's Unicode scope limits in the repo so future readers and agents know what is intentionally excluded.

## Practical Takeaways

- **Pair generation with adversarial AI review:** Even when an agent writes clean tests that pass CI, a separate review pass catches specification edge cases (like Unicode combining characters and emoji sequences) that the builder agent's own tests didn't think to include.
- **Know when to stop and document boundaries:** Autonomous agents will happily chase edge cases forever if unchecked. Explicitly deciding *"this is outside our teaching scope"* and writing that boundary into the docs (PR #4) is a critical human/agent collaboration habit.
- **Teach-by-running beats prose alone:** Pairing markdown lessons (`docs/01-matching.md`–`10-macros.md`) with runnable `mix lesson <name>` tasks and doctests ensures the agent's explanations stay verified against real compiler and runtime output.
