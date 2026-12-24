# OBJ spec readability — design

Date: 2026-12-24

## Problem

The language specs are meant to be read side by side: open OBJ's
`spec.plcc` next to REF's or SET's, and the differences should be what OBJ
adds. Two things in OBJ's specs get in the way. Neither affects behavior.

- `src/OBJ/java/spec.plcc` has 26 `:import` blocks that contain only
  `import runtime.LanguageError;`. plcc-ng already adds that import to every
  grammar-derived Java class, so the generated files import it twice, and the
  blocks wrongly suggest that it is needed.
- OBJ's Java and Python specs open with `Program`/`Eval`/`Define`. SET, REF,
  TYPE1, and OBJ's own JavaScript spec open with the free-standing value
  classes (`Val`, `IntVal`, …). OBJ's Java spec also puts some `:import`
  blocks after the class they belong to.

## Decision

1. Java: delete the 26 redundant blocks. Keep `import
   runtime.LanguageError;` inside the free-standing classes, such as `Val`
   and `Reserved`: plcc-ng does not add it to those.
2. Java and Python: move `Program`, `Eval`, `Define`, and their `:import`
   blocks to just after `Reserved`, as in the JavaScript spec.
3. Java: put every `:import` block before the other blocks of its class.
   This moves `Program:import`, `LetDecls:import`, and `Rands:import`.

The bodies of the remaining blocks do not change.

## Approaches considered

- **Deletions and moves as separate commits** (chosen): each commit can be
  reviewed for one property, "only redundant blocks removed" or "only order
  changed".
- One commit: smaller history, but the moves hide the deletions.
- Deletions only: leaves the ordering problem.

## Verification

- Generated Python source is identical before and after.
- Generated Java source differs only in the 26 classes, each losing one
  duplicate `import runtime.LanguageError;` line.
- The full test suite passes. No new tests: behavior does not change.

## Course materials

No impact: no name, output, or grammar symbol changes.
