<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/trellis-banner-dark.svg">
  <img src=".github/assets/trellis-banner.svg" alt="Trellis banner: a lattice with five check-points, and the tagline Multi-point tests for the systems." width="1280">
</picture>

Multi-point tests for the systems

# trellis

Multi-point testing for the agent systems: shape, behavior, consistency, operational.

Trellis is the testing system for the Vivarium agent platform. Every member repository keeps its own tests; trellis checks the systems from the outside, from four points each: **shape** (the public surface is what it claims), **behavior** (the load-bearing invariants hold under direct calls), **consistency** (the systems agree where they claim to, one grammar, shared conventions), and **operational** (each test suite runs green when actually run). Verdicts are pass, fail, or unknown. A fail always outranks an unknown, an absent checkout is declared unknown, and health claims are dated runs kept as evidence, not standing truths.

## The name

A trellis is the lattice a garden grows against. Climbing plants grip a lattice at many points, not one, and the lattice holds because every point it promises to hold is checked. The systems form a garden of contract modules, and their health is a multi-point question, never a single green badge.

## Status

Version 0.8.0. The probe, grid, and verdict engine is `implemented` as a tested reference library. System health statements live in `docs/evidence/` as dated observed runs. The engine covers the five module repositories. The harness and design canon keep their own checks.

## Install

```bash
npm install @vidoxlabs/trellis
```

Requires Node >= 22.13. Zero runtime dependencies.

## Modules

| Module | What it holds | Label |
| :--- | :--- | :--- |
| `point.mjs` | The four test points and the probe record: deterministic checks, fail closed, dedicated to one point. | `implemented` |
| `score.mjs` | Verdict math: pass, fail, unknown; fail outranks unknown, unknown outranks pass, and nothing is ever silently passed. | `implemented` |
| `grid.mjs` | The multi-point grid: run probes against injected subjects and roll the results up per subject and per point. | `implemented` |
| `probes.mjs` | The default probe lists for each system and the cross-system consistency probes. A claim a system made after its first release is probed from the version that made it; an older checkout reads unknown. | `implemented` |

The bundle runner, `scripts/family.mjs` (`npm run family`), wires the grid to the canonical workspace: it loads each system's modules, runs the default probes, runs each system's own test suite for the operational point, and prints the dated report the evidence docs record.

## The systems

These systems follow one design law: ordinary botanical words for public products, named for what each system does ([the law](https://github.com/Vidoxlabs/capillary/blob/main/docs/systems.md)).

| Name | Province |
| :--- | :--- |
| [`seed`](https://github.com/Vidoxlabs/seed) | Harness foundation: runs, tools, providers |
| [`capillary`](https://github.com/Vidoxlabs/capillary) | Context retrieval and relations, provenance-first |
| [`myosotis`](https://github.com/Vidoxlabs/myosotis) | Memory with consent and structural forget |
| [`aestivation`](https://github.com/Vidoxlabs/aestivation) | Plans, verdicts, and the gate before assembly |
| [`drosera`](https://github.com/Vidoxlabs/drosera) | Tool faces, skills, hooks, cookbooks |
| `trellis` (this repo) | Multi-point testing with dated evidence |
| [`bloom`](https://github.com/Vidoxlabs/bloom) | The team workspace harness |
| [`docs`](https://github.com/Vidoxlabs/docs) | Shared documentation, synced from every public repository |

The line grows against the trellis: the products are the plants; this is the lattice they are checked against.

## Documentation

- `AGENTS.md`: start here before editing. Stay in this repository's province.
- `docs/charter.md`: mission, principles, non-goals.
- `docs/architecture.md`: probes, grid, verdicts; engine and bundle runner.
- `docs/contracts/`: the probe and grid contracts.
- `docs/interop.md`: what each system is probed on, and the boundaries.
- `docs/evidence/`: dated observed cross-system runs, with their receipts.

## Development

```bash
npm test       # engine and probe mechanics, no other checkouts required
npm run family # the bundle runner over the canonical workspace layout
```

Tests use the Node built-in runner. Adding a probe means adding the test that holds it.

## License

MIT

The Vidoxlabs name and mark are trademarks of Vidoxlabs LLC. They are not covered by this repository's MIT license.
