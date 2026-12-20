# Verbose Lean: local Lean 4.36 port

This source snapshot is based on [emilyriehl/verbose-lean4 at
`e3a22562949290158f362df30852bf8e74f4f08a`](https://github.com/emilyriehl/verbose-lean4/commit/e3a22562949290158f362df30852bf8e74f4f08a)
(“Rename the configuration env extension to avoid a clash with lean4game”).
The link identifies the exact baseline and its upstream history. The upstream
license is in `LICENSE`.

## Local changes from that revision

- The initial Lean 4.36 API port updated `HelpInfrastructure.lean` and the
  `Calc`, `Common`, `Since`, `Statements`, and `Widget` tactic modules.
- The Help port recognizes the new elaboration of set inclusion, intersection,
  and union. The original English Help message tests are unchanged.
- Lean Base uses the Lean 4.36 toolchain and the same Mathlib commit as the
  parent workspace. Its Docker build compiles `Verbose.English.All`, the
  entry point used by Reintroduction to Proofs. The original license and
  this porting record accompany the sources in the image.
