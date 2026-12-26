# Bouncer checker CLI

**No receipt, no launch.**

This is the checker from the Bouncer door
([openbounce.xyz](https://openbounce.xyz)) as a command-line tool. Write
core logic with `requires` / `ensures` contracts next to the code, and the
checker attacks those contracts with generated inputs, hunting for one
counterexample that breaks them.

A pass means no counterexample was found in the inputs run. It is
evidence, not a mathematical proof, not an audit, and not a reason to buy
anything.

## Install

Requires Node.js 18 or newer. No install step and no network needed — the
one dependency (`@noble/hashes`, MIT) is bundled.

```sh
git clone https://github.com/OpenBounceBase/bouncer-checker.git
cd bouncer-checker
./bin/bouncer.js --help
```

Or link it onto your PATH:

```sh
ln -s "$PWD/bin/bouncer.js" ~/.local/bin/bouncer
bouncer --help
```

The same package is downloadable from the door:
https://openbounce.xyz/downloads/bouncer-checker.tar.gz

## Use

```sh
# A fee split that holds. Exit 0 = pass.
bouncer check examples/fee_split.rt --seed 42 --cases 10000

# The classic midpoint bug. Exit 1, counterexample included:
#   FAIL  midpoint: panics: arithmetic overflow in u32
#         counterexample: lo = 1, hi = 4294967295
bouncer check examples/midpoint_bug.rt

# The fixed midpoint passes.
bouncer check examples/midpoint.rt

# Same seed, same cases, same verdict — on any machine.
bouncer check examples/clamp.rt --seed 42 --cases 65536

# Write the receipt JSON (same format the web door issues).
bouncer check examples/fee_split.rt --seed 42 --receipt receipt.json

# Re-run a receipt against its source and confirm it reproduces.
bouncer verify examples/fee_split.rt receipt.json

# Hash a source file the way receipts do.
bouncer hash examples/fee_split.rt

# Machine-readable output for scripts and agents.
bouncer check examples/fee_split.rt --json
```

Exit status: `0` all pass, `1` a check failed or was inconclusive, `2`
bad input. Cases are capped by the checker itself; the web door runs up
to 65,536 inputs, which can be exhaustive over small input domains.

## Examples

| File | What it shows |
| --- | --- |
| `examples/fee_split.rt` | Two-way fee split that never creates or loses value |
| `examples/midpoint_bug.rt` | `(lo + hi) / 2` — overflow counterexample |
| `examples/midpoint.rt` | `lo + (hi - lo) / 2` — the fix, passes |
| `examples/clamp.rt` | Clamp with exhaustive small-domain checking |
| `examples/gcd.rt`, `examples/isqrt.rt`, `examples/saturating_add.rt`, `examples/checked_index.rt` | More contracted core logic |

## Receipts

A receipt records the source hash, checker version, seed, cases run,
verdict per function, and the counterexample when there is one. A receipt
made here is byte-for-byte the format https://openbounce.xyz issues, so it
can be re-run at the door or anchored on Base once the registry is live.
See [`docs/RECEIPT_SPEC.md`](docs/RECEIPT_SPEC.md) for the format and
[`docs/SUBSET.md`](docs/SUBSET.md) for the language subset.

## Attribution

The checker engine is forked from
[openrattle-base/checker](https://github.com/openrattle-base) under the
Apache-2.0 license — see `LICENSE` and `NOTICE` in this repository. The
bundled `@noble/hashes` is MIT licensed, see its `LICENSE` file.
Bouncer is an independent project, not Anthropic and not OpenRattle, and
not endorsed by either.
