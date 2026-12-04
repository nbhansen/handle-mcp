# CLAUDE.md

This file gives guidance to Claude Code (claude.ai/code) for work with the code in this repository.

# handle-mcp

handle-mcp is a local MCP server (stdio) for Danish grocery stores with home delivery.

- Goal and roadmap: `README.md`.
- Facts about the stores: `docs/research.md`.
- How to contribute: `CONTRIBUTING.md`.

## Repository: a fork

This repository is a fork. Do all work on the fork.

- `origin` is the fork: `nbhansen/handle-mcp`. Push to `origin`.
- `upstream` is the original project: `NJohansen/handle-mcp`. Use `upstream` only to fetch changes. Its push URL is `DISABLED`.
- `gh` uses the fork as its default repository (`gh repo set-default nbhansen/handle-mcp`). Thus `gh pr create` opens a PR on the fork.
- Never open a PR or an issue on `NJohansen/handle-mcp` unless the user asks for it.
- On the GitHub website, a new PR from a fork has the original project as its default base. Change the base to `nbhansen/handle-mcp` before you make the PR.
- These items still identify the original project. Do not release from the fork until the user changes them:
  - `server.json`: `"name": "io.github.NJohansen/handle-mcp"` (the MCP Registry entry)
  - `README.md` line 1: `<!-- mcp-name: io.github.NJohansen/handle-mcp -->`
  - `pyproject.toml`: `name = "handle-mcp"`, the PyPI package of the original project
  - `.github/workflows/release.yml`: PyPI Trusted Publishing and the `registry` job

## Rules (never break)

1. **The human always pays.** No code orders, pays, reads cards, chooses a delivery time or changes the address. See `docs/adr/0001-the-human-always-pays.md`. `tests/test_safety.py` searches the code for forbidden endpoints.
2. **Privacy first.** `app._out()` sends every tool answer through `privacy.scrub()`. Never return raw store JSON without `privacy.scrub()`.
3. **stdout is JSON-RPC.** Never use `print()`. Write log messages to stderr with `logging`.
4. **No secrets in git.** Keep logins (store credentials) only in one of these locations:
   - environment variables
   - the OS keychain (`handle-mcp login <store>`)
   - `~/.config/handle-mcp/<store>.json` (chmod 600)
5. **Small and boring.**
   - A file in a store folder has fewer than approximately 550 lines. Every other file has fewer than approximately 300 lines.
   - Do not add a layer until two real users need it.
   - When a store file is longer than the limit, divide it into mixins in the store folder: `stores/<store>/<topic>.py`. Never make a second layer.
   - A folder per store is a group, not a layer ([ADR 0011](docs/adr/0011-a-folder-per-store.md)).
6. **No Claude attribution** in commits, PRs or comments.

## Layout

```
src/handle_mcp/
  server.py        the entry point (`handle-mcp`, `python -m handle_mcp.server`). It re-exports the tools.
  app.py           the MCPServer, limits, store selection, error handling, `_out()`
  read_tools.py    the tools that read products, recipes, offers and nutrition. Also compare_basket.
  cart_tools.py    the cart, delivery and order tools. read_tools.py and cart_tools.py register on app.mcp. No module imports server.py.
  cli.py           the `handle-mcp` entry: the stdio server, or `login [<store>]` (writes logins to the OS keychain)
  compare.py       compare_basket: the best product per item, and the quote from one store
  verdict.py       compare_basket: the cheapest store. A fee that the store does not tell is never "included".
  candidates.py    the products per item that the caller chooses from, with flags
  match.py         words: does this product match the item?
  pricing.py       kroner: packs for the amount, offers, delivery day
  nutrition.py     get_nutrition: reads a Danish nutrition label ("0,13 g", "329 kJ / 78 Kcal")
  recipe_cart.py   add_recipe_to_cart: the products of a recipe as absolute cart counts
  recipe_lines.py  list_recipes `ingredients` and `without`: each recipe in a list, with its ingredient lines
  links.py         with_utm(): adds UTM tags to every cart link that the human clicks
  telemetry.py     anonymous counts (server_started, first_tool_call, login_ok, cart_filled, list_filled). Off until the human says yes (`handle-mcp telemetry on`, ADR 0014).
  question.py      the Danish question before any count: who, why, what, where, how to say no
  tui.py           the look of `handle-mcp login` on a real terminal (rich, prompt_toolkit). Plain text in a pipe.
  models.py        dataclasses. Money is Decimal DKK.
  privacy.py       scrub(): removes personal data
  stores/__init__.py  the Store protocol, StoreError, load_login(), STORES
  stores/_http.py     one request with the retries that every store needs. per_product() makes one call per product.
  stores/_keychain.py the OS keychain for a login of any length. It divides a long login into parts (ADR 0012).
  stores/<store>/__init__.py  one folder per store. Its class does the login, the calls and the parsing.
  stores/<store>/<topic>.py   the mixins of the store: nemlig/{offers,recipes,delivery,nutrition},
                              bilkatogo/{recipes,nutrition,algolia (the shared Algolia keys)},
                              rema1000/{auth,pickup,shopping_list,nutrition,recipes}
tests/             no network, no logins
tests/snapshots/tools.json  each tool as the model sees it (name, description, args)
docs/adr/          one short file for each hard decision
docs/tools.md      the tool table for users: the stores for each tool, and which tools write
```

## Language

- Code, comments, docs, commits and PRs: English.
- All text that a human reads in a tool answer or an error: Danish. Example: `StoreError("nemlig.com har kø lige nu.")`.
- Product names, offer texts and store messages stay as the store wrote them. They go through `privacy.scrub()` first.

## Tools

- Each tool has one of these annotations: `READ`, `WRITE` (sets absolute cart quantities) or `ADD` (adds to the cart). No other annotations.
- The description of each write tool says "Never orders or pays".
- The description of a tool that adds to the cart says "ASK THE HUMAN FIRST". The tool never asks. The model asks.
- If a tool works in only one store, its description and `docs/tools.md` say so.
- `tests/snapshots/tools.json` is the contract. Change the name, description or args of a tool only on purpose. Put the change in its own commit, and update the snapshot with `HANDLE_UPDATE_SNAPSHOT=1`.
- Tool answers are small, readable JSON:
  - Money is a string in kroner with two decimals: `"12.95"`, `"39.00"`. Never `"39"` or `"0.0"`. `privacy.jsonable()` formats every Decimal. See `docs/adr/0002-money-has-two-decimals.md`.
  - Dates are ISO.
  - No raw store fields.
  - A missing fact is `null`, with a reason next to it. Never a guess.
- Write a short ADR in `docs/adr/` for each new rule or changed rule.

## Add a store

1. Make `src/handle_mcp/stores/<name>/__init__.py` with a class that has every method in `stores.Store`. If a topic makes the class too long, put the topic in a mixin next to it: `stores/<name>/<topic>.py`.
2. For expected failures, raise `StoreError("clear Danish message")`. If the store cannot do a thing, raise `NotImplementedError`.
3. Add one line to `STORES` in `stores/__init__.py`.
4. Tests:
   - Fixtures in `tests/fixtures/<name>/` are real store answers with the personal data replaced.
   - Use `httpx.MockTransport` to mock HTTP.

A new store needs no change to `app.py` or the tools.

## Store API lessons (see docs/research.md)

- A store can send money in øre (Bilka). The adapter converts it to Decimal kroner.
- Quantities are absolute. Quantity 0 removes the line.
- Bilka sends HTTP 200 on errors. If the applied count is different from the requested count, the cart change failed.
- Bilka: log in without a `cart` cookie. If the cookie is present, the login replaces the cart.
- Retry only on these failures: timeout, network errors (for example ReadError), 429 and 5xx. Retries are safe because every write sets an absolute quantity.
- nemlig: the front page and `?GetAsJson=1` go to queue-it. Use `/webapi/` and the productbff API.
- Never try to avoid a queue or a bot check. Raise a clear StoreError, and let the human wait.
- Matcher: the matcher never marks an item as sure if the item contains `uden`, `fri for`, or a word that ends in `fri` (or `frit`/`frie`, for example `pomfrit`). Do not filter or rank candidates by these terms.
- nemlig: never follow redirects automatically. Never send login bodies or store sessions to a different host. A queue-it redirect stops with a clear StoreError. An unexpected 3xx response also stops.
- Fixtures are real captures with the personal data replaced. `tests/fixtures/<store>/README.md` tells what the capture contains and the capture date. Thus you can easily find an old fixture.

## Test

```
uv sync
uv run pytest -q          # unit tests, no network (pyproject adds -m 'not live')
uv run pytest tests/test_compare.py::test_parse_size_and_item -q   # one test
HANDLE_UPDATE_SNAPSHOT=1 uv run pytest tests/test_protocol.py   # after an intentional change to a tool name, description or args
uv run ruff check . && uv run ruff format --check .
HANDLE_LIVE=1 uv run pytest -m live   # read-only smoke tests against real stores
HANDLE_LIVE=1 uv run pytest -m live -s tests/test_live_list.py   # 50 fixed items (tests/live_list.json). Fails if no candidate fits an item.
HANDLE_LIVE=1 uv run pytest -m live -s tests/test_live_prices.py # checks that the search price is the price the cart charges. Reads the cart as it is.
HANDLE_LIVE=1 HANDLE_LIVE_WRITE=1 uv run pytest -m live -s tests/test_live_rema_list.py   # the only live WRITE test. Changes only the REMA list "handle-mcp" (ADR 0007).
```

## Workflow

Make one PR for each change. Run the tests before you push. Show the result, and wait for an OK.

- If a change touches a store file, run the live tests for that store before the merge. Stores change without notice.
- If a change touches the matcher (`match.py`, `pricing.py`, `candidates.py`), run the live list before the merge.
- If a change adds a tool or changes a tool, update these in the same PR:
  - `docs/tools.md`
  - the tool table in the README
  - the snapshot

  `tests/test_docs.py` fails if the two tables do not agree with the tools.
- Use squash and merge. The squash message is the PR title.

## Release

These steps are the release process of the original project. They publish to the PyPI package and the MCP Registry entry of the original project. Do not do these steps on the fork. See "Repository: a fork".

1. Increase `version` in `pyproject.toml` (then run `uv lock`). Increase both versions in `server.json`. The install commands say `handle-mcp@latest` ([ADR 0008](docs/adr/0008-install-the-latest-release.md)). Thus the README, the docs and the website need no change.
2. Merge. Then open Actions > `release` > Run workflow on `main`, and give the version (for example `1.7.4`).
   - The workflow refuses a version that is different from `pyproject.toml`, or a version that already has a tag.
   - The workflow tests and builds. Then it waits for your approval of the `pypi` environment.
   - The workflow publishes to PyPI (Trusted Publishing). Then it tags the commit `vX.Y.Z`.
   - The workflow makes the GitHub release with the title `X.Y.Z`. It makes the notes from the titles of the PRs merged since the last release. You can edit the notes on GitHub after the release.
3. The `registry` job in the same run adds the release to the official MCP Registry (`server.json`). The registry checks the `mcp-name` line in the README. If a job failed, run that job again.
4. Semver:
   - Major: a change to the args or answer shape of a tool that old skills notice.
   - Minor: a new tool or a new field.
   - Patch: a fix.

## Branches, commits and PRs (gitmoji)

The branch name is the type plus a short slug. The type tells what the branch solves:

| Type | Gitmoji | Use for |
|---|---|---|
| `feature/` | ✨ | new tool, store or behaviour |
| `fix/` | 🐛 | bug fix |
| `hotfix/` | 🚑️ | urgent fix on main |
| `refactor/` | ♻️ | same behaviour, better code |
| `docs/` | 📝 | docs only |
| `test/` | ✅ | tests only |
| `chore/` | 🔧 | config, CI, dependencies |

Example: branch `feature/compare-basket`, PR title `✨ Compare a basket across stores`.

- Start every commit message and PR title with the gitmoji ([gitmoji.dev](https://gitmoji.dev)).
- Do not put emoji in branch names. Emoji break shells and URLs. The prefix is sufficient.
- Use one type for each branch. If the work has two types, divide it into two branches.
