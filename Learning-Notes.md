# Learning Notes

## The 10 Guided Lessons

| # | Lesson Guide | Command |
| --- | --- | --- |
| 1 | [Pattern matching and guards](https://github.com/sumoward/learn-elixir/blob/master/docs/01-matching.md) | `mix lesson matching` |
| 2 | [Pipes and immutable data](https://github.com/sumoward/learn-elixir/blob/master/docs/02-pipes.md) | `mix lesson text` |
| 3 | [Recursion, Enum and Stream](https://github.com/sumoward/learn-elixir/blob/master/docs/03-collections.md) | `mix lesson text` |
| 4 | [Structs, protocols and behaviours](https://github.com/sumoward/learn-elixir/blob/master/docs/04-data.md) | `mix lesson data` |
| 5 | [Processes and mailboxes](https://github.com/sumoward/learn-elixir/blob/master/docs/05-processes.md) | `mix lesson mailbox` |
| 6 | [GenServer and process state](https://github.com/sumoward/learn-elixir/blob/master/docs/06-genserver.md) | `iex -S mix` |
| 7 | [Supervision and restarts](https://github.com/sumoward/learn-elixir/blob/master/docs/07-supervision.md) | `mix lesson showcase` |
| 8 | [Concurrent jobs with Task](https://github.com/sumoward/learn-elixir/blob/master/docs/08-tasks.md) | `mix lesson showcase` |
| 9 | [Registry and DynamicSupervisor](https://github.com/sumoward/learn-elixir/blob/master/docs/09-naming.md) | `mix lesson showcase` |
| 10 | [Macros and quoted syntax](https://github.com/sumoward/learn-elixir/blob/master/docs/10-macros.md) | `mix lesson macros` |

## Key Takeaways from `mix lesson showcase`

- **Intentional OTP crash log:** When one queue is crashed deliberately, watch for `Same name, new PID`, `Replacement queue starts empty`, and `Sibling keeps its PID: true`.
- **State vs. process lifecycle:** Supervision restores the *process* cleanly without corrupting sibling queues, while lost in-memory jobs stay gone unless persisted externally.
- **Deliberate scope:** No persistence, retry loops, delivery guarantees, or distribution are added so the BEAM concurrency boundaries remain crystal clear.