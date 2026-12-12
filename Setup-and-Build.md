# Setup and Build

## Prerequisites

- **Elixir `~> 1.20.0`** and a compatible **Erlang/OTP** release (tested on **Elixir 1.20.5 + OTP 29.2**)
- No external Hex dependencies (`deps: []` in `mix.exs`)

Using `asdf` (add plugins once):
```sh
asdf plugin add erlang
asdf plugin add elixir
asdf install erlang 29.2
asdf install elixir 1.20.5-otp-29
```

On macOS, `brew install elixir` installs a compatible Elixir + Erlang. Note that older Linux distro packages (such as Ubuntu 22.04's stock `apt install elixir`) are too old for `~> 1.20.0`.

## Run & Test Locally

```sh
git clone https://github.com/sumoward/learn-elixir.git
cd learn-elixir
mix deps.get
mix test
mix lesson showcase
```

### Checks & Formatting

```sh
mix format --check-formatted
mix compile --warnings-as-errors
mix test
```

ExUnit also executes module `iex>` doctests automatically.

### Interactive IEx Session

```elixir
iex -S mix
```
```elixir
LearnElixir.hello()
h LearnElixir.Queue
alias LearnElixir.{Batch, Job, Queue}
{:ok, _pid} = Queue.start(:reading)
:ok = Queue.push(:reading, Job.new(1, "Hello Elixir, hello BEAM"))
Queue.drain(:reading) |> Batch.run()
Queue.stop(:reading)
```

## Continuous Integration

`.github/workflows/ci.yml` (**CI**) runs on every push and pull request on `ubuntu-24.04` via `erlef/setup-beam` (OTP `29.2`, Elixir `1.20.5`):
- `mix format --check-formatted`
- `mix compile --warnings-as-errors`
- `mix test`