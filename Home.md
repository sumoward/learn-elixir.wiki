Welcome to the learn-elixir wiki!
# Learn Elixir: a little job queue — Wiki

Welcome to the documentation Wiki for **Learn Elixir** (`:learn_elixir`), a dependency-free **Elixir / OTP** Mix project that builds a supervised concurrent word-counting job queue alongside 10 progressive interactive lessons.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — learning Elixir, BEAM lightweight processes, OTP supervision trees, `Task`, `Registry`, and macros by building a real tiny system.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Elixir 1.20.5 / OTP 29.2 prerequisites (`asdf` / Homebrew), running `mix lesson showcase`, IEx usage, and CI checks
- **[Topics and Structure](Topics-and-Structure)** — Supervision tree Mermaid diagram, `lib/` modules, 10 `docs/` lessons, Mix tasks, and ExUnit tests
- **[Learning Notes](Learning-Notes)** — All 10 guided lessons (`01-matching.md` through `10-macros.md`), what OTP crash recovery actually demonstrates, and intentional boundaries
- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — How AI agents interacted with Elixir/OTP, what automated review caught across PRs #1–#4, and when to document scope boundaries

## What Was Explored Here

- Giving two named queues text jobs, processing word counts concurrently in short-lived `Task` workers, and crashing one queue intentionally to observe supervisor restart under the same `Registry` name
- Keeping the Mix application **100% dependency-free** (`deps: []`) so all behavior relies purely on Elixir and Erlang/OTP standard libraries
- Pairing readable markdown lessons (`docs/01-matching.md`–`10-macros.md`) with runnable `mix lesson <name>` commands and ExUnit doctests