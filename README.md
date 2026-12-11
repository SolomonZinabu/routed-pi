# routed-pi

A model router for the [Pi coding agent](https://pi.dev): two decision engines behind one
interface, a policy a non-engineer can read, every model switch **priced before it
happens**, one JSONL record per decision, and one command that turns it all off.

```
signals → engine advises → policy floors decide → switch priced → setModel → record
                                                                    ↘ actual usage filled in after
```

## What it does

- **Routes between two pool models** (a strong and a cheap side) after every assistant
  message, mid-session, via `pi.setModel()` — verified to take effect at the next LLM call.
- **Prices every switch first.** Staying on a warm prompt cache costs `prefix × cachedRead`;
  switching costs `prefix × target.input × writePremium`, with the cache age priced against
  the provider's cache lifetime. A compaction is treated as the cache reset it is.
- **Policy over engine.** A readable policy (`POLICY` in `policy/policy.json`, plain-words
  twin kept in sync) floors sensitive paths (`payments/`, `auth/`) to the strong tier,
  defers warm-cache step-downs, steps up on failed commands / failing tests / repeated
  same-file edits, steps down after clean turns, enforces an optional cost ceiling, and
  refuses any model outside the pool.
- **Two engines, one interface** (`src/engine.ts`): `rules` — deterministic thresholds, no
  LLM anywhere — and `jev` — a hosted classifier asked one strict-JSON A/B question whose
  answers are validated hard; an invalid answer throws and the tier holds.
- **Level-2 routing:** a `delegate` tool hands self-contained sub-tasks to the cheap model
  running from a **written spec** — the child's entire context is the spec; the parent's
  history never leaks.
- **Receipts.** Every task ends with `routed-receipt.json`: model mix, spend, cache hit
  rate, and the counterfactual cost of staying pinned to the strong model — labelled an
  estimate. `/route` explains the last decisions; `/route off` pins one model.

## Install

```bash
pi install npm:routed-pi          # from the npm registry
# or straight from source:
pi install git:github.com/SolomonZinabu/routed-pi
# or try it once without installing:
pi -e npm:routed-pi
```

Develop:

```bash
npm install        # dev deps only (typescript, @types/node)
npm run typecheck
npm test           # 30 unit tests: pricing anchor, floors, signals, probe validation, receipt
```

## Configure (environment)

| Variable | Default | Meaning |
|---|---|---|
| `ROUTED_ENGINE` | `rules` | `rules` (no LLM) or `jev` (hosted classifier) |
| `ROUTED_STRONG_MODEL` / `ROUTED_CHEAP_MODEL` | glm-5.3 / qwen3-30b-a3b (provider-qualified ids) | the two pool models, as `provider/model` in your `models.json` |
| `ROUTED_STEPUP_FAILED`, `ROUTED_STEPUP_EDITS` | unset (=refuse) | step up after N failed commands / N same-file edits |
| `ROUTED_STEPDOWN_CLEAN` | unset (=refuse) | step down after N clean turns |
| `ROUTED_CACHE_TTL_MIN` | `5` | working cache TTL in minutes (providers publish none) |
| `ROUTED_PRICE_AWARE` | off | defer warm step-downs only when staying is priced cheaper |
| `ROUTED_COST_CEILING_USD` | `0` (off) | alert + pin when per-task spend passes this |
| `ROUTED_PRICES_FILE` | built-in mirror | path to a fresher price sheet (see `prices/`) |
| `ROUTED_JEV_MODEL` | pool's cheap model | stand-in classifier for the `jev` engine |
| `ROUTED_SUBTASK_MAX` | `8` | cap on `delegate` calls per session |
| `ROUTED_TRACES` | `/logs/agent/routed-decisions.jsonl` | decision-record path |

Unset step-up/step-down thresholds make the engine **refuse to advise** and the policy
holds the current tier — the router never guesses.

## Model pool & prices

`prices/providers.json` carries the pool with sourced list prices (URL + date per entry)
and is the source of truth for every cost figure. Prices move: fetch a fresh sheet and
point `ROUTED_PRICES_FILE` at it. The plugin fails open to the built-in mirror.

## Layout

```
src/index.ts        the extension: event wiring, decision loop, /route, delegate
src/floors.ts       the policy (engine advises, floors decide)
src/engine.ts       the shared engine interface
src/engines/rules.ts, engines/jev.ts, engines/jevProbe.ts
src/estimator.ts    stay/switch pricing (the 3,000-vs-15,000 anchor is a unit test)
src/signals.ts, src/conversation.ts, src/subtask.ts, src/traces.ts
policy/             policy.json + schema
prices/             providers.json (sourced list prices) + live-sheet convention
```

## License

MIT — see [LICENSE](LICENSE).
