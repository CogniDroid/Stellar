# Stellar

Checks in [Stellogen](https://github.com/engboris/stellogen) for the documents on half-duality by Dries Frederickx, mainly *Self-Duality and Half-Duality* and *Four-Sided Calculus: First Draft*.

Each check is a small Stellogen program whose expected output is written in its comments. Running it shows whether the expectation holds.

## The encoding

The checks follow the four-sided calculus. A sequent has four sides, 0 to 3. Negation moves a formula two sides; the half-step h moves it one.

- An atom p on side i is the ray `(+at p i X)`.
- An identity ⊢ p@i, p@(i+2) is a star of two positive rays, as in Stellogen's `examples/proofnets/mll.sg`.
- A cut between side i and side i+2 is a star of two negative rays.
- In the translation into multiplicative linear logic, side 0 reads p, side 1 reads p′, side 2 reads ∼p and side 3 reads ∼p′.

In Stellogen an unmarked star is used once, and a star marked `*` may be reused. The checks use that difference to compare linear use with reuse.

## The checks

| File | What it checks |
|---|---|
| `checks/tie.sg` | The tie on atoms of section 8.11 of *Four-Sided Calculus*, and the bad cut of section 6.2 as a control |
| `checks/oneway.sg` | The tie runs one way only, tested as a type |
| `checks/bothways.sg` | Ties may point either way, atom by atom, but no atom may point both ways |
| `checks/reuse.sg` | Reuse toward neighbours (*Self-Duality and Half-Duality*, section 6): merging what a hand receives, holding it instead, and one context against the other three |

All checks work on atoms only. They show what happens in these cases; they do not prove anything for formulas with connectives.

## Running

Stellogen is not part of this repository. It has its own license (GPL-3.0) and can be had from its [releases](https://github.com/engboris/stellogen/releases). With its program `sgen` installed, run a check from the repository's root:

```
sgen run checks/reuse.sg
```

`sgen eval` runs a file's check phase before its run phase; for these files the output is the same.

## License

The files in this repository are under the Apache License 2.0; see `LICENSE`. Stellogen itself is not included and keeps its own license.
