# Prompt Caching — Lesson Companion Materials

Companion code for the lesson on **prompt caching**: the technique that lets you
reuse a large, static prompt prefix (system instructions, tool definitions, long
reference documents) across many requests so you only pay full price for it once.

The repo is split into two parts that build on each other:

1. **`demo/`** — see it work. A controlled A/B experiment against the real
   Anthropic API that *measures* what caching does to cost and latency.
2. **`exercise/`** — build it yourself. A from-scratch implementation of the
   caching engine so you understand *why* it behaves that way.

Work through them in order: run the demo to build intuition, then do the
exercise to cement it.

## The big idea

A long conversation re-sends the same static prefix on every turn. Without
caching, the provider re-processes that whole prefix each time — you pay full
input price for it again and again. With caching, the prefix is processed once
(a cache **write**), then served cheaply from cache on later turns (a **read**).

```
tokens:  [ system + tools + document ][ turn 1 ][ turn 2 ] ...
          \___________________________/
           static prefix — cache it once, read it cheaply thereafter
```

- A cache **read** costs ~0.1× the base input price.
- A cache **write** costs ~1.25× (so turn 1 is slightly *more* expensive).
- Savings appear from turn 2 onward and compound as the conversation grows.

## Part 1 — `demo/` (observe)

A real, runnable experiment that runs the **same** eight-turn compliance-review
conversation twice — once without `cache_control` and once with it — and reports
per-turn cache writes, reads, fresh tokens, latency, and estimated cost.

```bash
cd demo
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...     # required; uses real API credits

python run_experiment.py --output results.json
```

> Note: a full run makes 16 real API calls and incurs cost. Use
> `--caching-only` or `--baseline-only` to run a single arm. See
> [`demo/README.md`](demo/README.md) for all options and how to read the output.

## Part 2 — `exercise/` (build)

Now open the black box. You implement a `PrefixCache` engine — prefix-dependent
block hashing, longest-prefix matching, TTL expiry, LRU eviction, and the cost
accounting — until it reproduces the exact create/read/fresh numbers from the
demo. **No API key or network required.**

```bash
cd exercise
pip install -r requirements.txt    # just pytest

# Fill in the TODOs in prompt_cache.py, then:
pytest -v                          # your definition of "done"
python run_demo.py                 # replays the 8-turn run through your engine
```

A correct implementation prints a write spike on turn 1, ~99% read hit rate on
turns 2–8, and a 70%+ cost reduction — the same shape you saw against the live
API. Full instructions and stretch goals are in
[`exercise/README.md`](exercise/README.md).

## Repository layout

```
prompt-caching/
├── README.md            # you are here
├── demo/                # Part 1: live A/B experiment vs. the Anthropic API
│   ├── README.md
│   ├── run_experiment.py
│   ├── requirements.txt
│   └── fixtures/        # system prompt, tools, ~8k-token reference doc, user turns
└── exercise/            # Part 2: build the caching engine from scratch
    ├── README.md
    ├── prompt_cache.py        # <- start here (stubs to implement)
    ├── test_prompt_cache.py   # test suite
    ├── reference_solution.py  # complete solution (don't peek early)
    ├── mock_model.py          # fake "expensive" model for latency wins
    ├── run_demo.py            # replays the demo conversation through your engine
    └── requirements.txt
```

## Prerequisites

- Python 3.10+
- For `demo/` only: an Anthropic API key (`ANTHROPIC_API_KEY`). The `exercise/`
  runs entirely offline.

> Heads up: `demo/run_experiment.py` calls a paid API. Never commit your API
> key — pass it via the `ANTHROPIC_API_KEY` environment variable (the repo's
> `.gitignore` already excludes `.env` and credential files).

## References

- [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Anthropic pricing](https://www.anthropic.com/pricing)
