# Advanced Exercise: Build a Prompt Caching Engine From Scratch

In the demo project (`../demo/`) you ran a **black-box** experiment. You flipped
`cache_control={"type": "ephemeral"}` on, watched Anthropic's API report
`cache_creation_input_tokens` and `cache_read_input_tokens`, and confirmed that
caching a large static prefix slashes cost and latency on later turns.

But you never saw *how* the provider decides what to cache. This exercise opens
the box: **you implement the caching engine itself** and make it reproduce the
exact create / read / fresh accounting you observed against the real API — no
API key, no network, no spend.

## Learning objectives

By the end you will be able to explain, from first principles:

1. Why prompt caching is **prefix-based** and **block-aligned** — and why a
  single changed byte near the start invalidates everything after it.
2. How a **chained hash** lets a server match the longest cached prefix in O(blocks).
3. Why the cache is **ephemeral** (TTL) and why reads **refresh** the TTL.
4. How a bounded cache uses **LRU eviction** under memory pressure.
5. How the `cache_creation` (1.25×) and `cache_read` (0.10×) multipliers turn
  into real dollars, and why **turn 1 costs slightly more** with caching on.

## The mental model

```
tokens:  [ b0 ][ b1 ][ b2 ][ b3 ]  ...tail (partial block)
          \____________________/   \________/
           cacheable, block-aligned  always "fresh"
```

- Caching works in fixed-size **blocks**. Only complete blocks are cacheable;
the trailing partial block is re-processed every time.
- Each block gets a **chained hash** (`hash(prev_hash + block_tokens)`), so a
block only matches when the *entire* prefix before it is identical.
- Per request: find the longest run of leading blocks already cached
(**read**/hit), write the new blocks after it (**create**/write), and the
leftover tail is **fresh**.
- Entries **expire** after a TTL; a hit **slides** the TTL forward.
- When blocks exceed the budget, the **least-recently-used** ones are evicted.

## Your task

Edit only `prompt_cache.py`. Implement the five methods marked
`TODO(student)`, in order:


| #   | Method                      | What it does                                                              |
| --- | --------------------------- | ------------------------------------------------------------------------- |
| 1   | `PrefixCache._block_hashes` | Split tokens into complete blocks; assign prefix-dependent chained hashes |
| 2   | `PrefixCache.lookup`        | Count contiguous leading blocks that are cached and unexpired             |
| 3   | `PrefixCache.store`         | Write new blocks; refresh the TTL of hits; trigger eviction               |
| 4   | `PrefixCache._evict`        | Drop least-recently-used blocks until under `max_blocks`                  |
| 5   | `PrefixCache.process`       | Tie it together: accounting for read / write / fresh + cost               |


Everything else — the tokenizer, dataclasses, and pricing constants — is
provided. Each method has a detailed docstring spelling out the contract.

## Workflow

```bash
cd prompt-caching/exercise
python -m venv .venv && source .venv/bin/activate   # or reuse the parent venv
pip install -r requirements.txt

# 1. Implement the TODOs in prompt_cache.py, checking your work as you go:
pytest -v

# 2. Once green, watch your engine reproduce the parent project's 8-turn run:
python run_demo.py            # add --no-sleep to skip the latency simulation
```

`run_demo.py` feeds the **same** system prompt, tool definitions, reference
document, and eight audit questions from `../demo/fixtures` through your cache. A
correct implementation prints a table where turn 1 is a big **write** and turns
2–8 are ~99% **reads**, with a cost reduction in the 70%+ range — the same shape
you saw against the live API.

## Definition of done

- [ ] All tests in `test_prompt_cache.py` pass (`pytest -v`).
- [ ] `python run_demo.py` shows turn-1 create spike, turns 2–8 dominated by reads.
- [ ] You can explain why turn 1 with caching is *more* expensive than baseline.

## Stretch goals

1. **Explicit breakpoints.** Anthropic lets you place up to 4 `cache_control`
  markers. Generalize `process` to accept breakpoint offsets and only cache up
   to the furthest breakpoint, leaving the rest fresh even if block-aligned.
2. **Cache invalidation demo.** Add a script that injects a timestamp into the
  system prompt between turns and show reads collapse to zero — the live-demo
   "encore" from the parent README, but now you can prove *why*.
3. **Token-budget eviction.** Replace `max_blocks` with `max_tokens` and evict
  by cumulative token weight instead of block count.
4. **Thread safety.** Guard `_store` with a lock and add a concurrency test that
  hammers `process` from multiple threads.
5. **Validate against reality.** Load the demo's `../demo/results.json` and
  compare your engine's per-turn hit-rate curve against the real API's.

## Files

- `prompt_cache.py` — **start here.** Starter code with five stubs to implement.
- `test_prompt_cache.py` — the test suite; your definition of done.
- `mock_model.py` — a fake "expensive" model so caching yields real latency wins.
- `run_demo.py` — replays the parent project's 8-turn conversation through your cache.
- `reference_solution.py` — a complete solution. **Don't peek until you're done.**
- `requirements.txt` — just `pytest`.

> Instructors: validate the suite against the reference with
> `PROMPT_CACHE_IMPL=reference_solution pytest -v` (the same env var also works
> for `run_demo.py`).

## References

- [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Demo experiment: `../demo/README.md`

