# Topics and Structure

## OTP Supervision & Concurrency Flow

```mermaid
flowchart TD
    APP["LearnElixir.Application"] --> SUP["Supervisor Tree"]
    SUP --> REG["Registry (Named Queues)"]
    SUP --> DYN["DynamicSupervisor (Queue Workers)"]
    DYN --> Q1["LearnElixir.Queue (:reading)"]
    DYN --> Q2["LearnElixir.Queue (:sibling)"]
    Q1 -->|Drain Job structs| BATCH["LearnElixir.Batch (Task workers)"]
    BATCH --> PROC["LearnElixir.Processor / WordCount"]
```

## Repository Layout

| Path | Responsibility |
| --- | --- |
| `mix.exs`, `.formatter.exs` | Mix project (`:learn_elixir`, `elixir: "~> 1.20.0"`, `deps: []`, `LearnElixir.Application`) |
| `lib/learn_elixir.ex` | Top-level entry module and doctests |
| `lib/learn_elixir/application.ex` | OTP `Application` booting `Registry` and `DynamicSupervisor` |
| `lib/learn_elixir/queue.ex` | Named `GenServer` queue holding in-memory jobs |
| `lib/learn_elixir/job.ex`, `processor.ex`, `word_count.ex`, `batch.ex` | `Job` struct, processor behaviour, pure word-counting pipeline, and concurrent `Task` batch runner |
| `lib/learn_elixir/showcase.ex` | End-to-end crash-and-restart demonstration (`mix lesson showcase`) |
| `lib/learn_elixir/lessons/` & `lib/mix/tasks/lesson.ex` | Interactive `mix lesson <name>` Mix task and lesson runners |
| `docs/01-matching.md` – `10-macros.md` | 10 progressive Elixir/OTP reading guides |
| `test/` (`learn_elixir_test.exs`, `lesson_test.exs`, `queue_test.exs`, `test_helper.exs`) | ExUnit tests and doctests |