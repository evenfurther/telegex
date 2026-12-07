# Working on Telegex

Telegex is an Elixir Telegram Bot API client and bot framework. This guide applies
throughout the repository.

## Setup and checks

From the repository root, use a CI-supported Elixir/OTP pair (see
[`.github/workflows/`](.github/workflows/)). On a fresh checkout, create empty
local config files if they do not already exist. Never commit them or bot tokens.

```sh
touch config/dev.secret.exs config/test.secret.exs
mix deps.get
mix format --check-formatted
mix test --exclude telegram_live
```

- Run `mix format` after Elixir changes. Use `mix credo` for linting and
  `mix dialyzer` when changing types or public contracts.
- Put ExUnit regressions in `test/telegex/` beside the corresponding module
  hierarchy. Use deterministic fixtures or stubs for new tests; cover errors as
  well as success. The `telegram_live` adapter tests require a real test bot
  token configured locally and are not part of required CI.
- `examples/echo_bot/` is a separate Mix project with its own dependencies
  and tests. Validate changes to it from that directory.

## Updating the Telegram Bot API

Do not hand-edit `lib/telegex.ex` or `lib/telegex/type.ex`. Run
`mix api.upgrade` to fetch the [official Bot API docs](https://core.telegram.org/bots/api),
parse them into JSON, regenerate both modules and format the output.

- Change the generator under `lib/mix/tasks/gen.*.ex` or the templates under
  `priv/*_template.ex.eex` if the upstream layout or generated output needs a fix.
- Review the generated diff for missing methods or types and unintended signature
  changes. Add targeted regressions. Commit generated modules, not the local
  HTML/JSON snapshots under `priv/`.

## Framework changes

- `lib/telegex/chain.ex` defines the update-processing contract. Preserve the
  distinction between `{:ok, context}` (continue), `{:stop, context}` (stop)
  and `{:done, context}` (handled).
- Polling and webhook handlers live under `lib/telegex/polling/` and
  `lib/telegex/hook/`. Follow the relevant `GenHandler` behaviour and use
  `examples/echo_bot/` as a working reference.
- Keep HTTP and webhook implementation details in their adapters. Preserve
  optional dependencies and existing return shapes. Document public API changes
  with `@doc` and `@spec` where appropriate.

## Pull requests and CI

Target `main`. The merge queue requires the OTP 26, 27 and 28 test jobs.
Keep required workflows runnable on both `pull_request` and `merge_group`
without credentials. For workflow changes, keep third-party actions pinned to
full commit SHAs and check zizmor; Renovate maintains the pins.
