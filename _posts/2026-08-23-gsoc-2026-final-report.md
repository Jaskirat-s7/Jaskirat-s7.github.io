---
layout: post
title: "Google Summer of Code 2026: arxjit, a JIT decorator for the Arx compiler"
date: 2026-08-23
permalink: /blog/gsoc-2026-final-report/
categories: [gsoc, compilers]
excerpt: >-
  My GSoC 2026 final report for Open Science Labs: building arxjit, a
  Numba-style @jit decorator that compiles a subset of pure Python to native
  code through the Arx compiler stack.
---

## Contributor information

| | |
|---|---|
| **Contributor** | Jaskirat Singh ([@Jaskirat-s7](https://github.com/Jaskirat-s7)) |
| **Organization** | [Open Science Labs](https://opensciencelabs.org/) |
| **Project** | `arxjit`: a Numba-style JIT decorator for the Arx compiler stack |
| **Mentors** | Ivan Ogasawara ([@xmnlab](https://github.com/xmnlab)), Yuvi Mittal ([@yuvimittal](https://github.com/yuvimittal)) |
| **Repository** | [arxlang/arx](https://github.com/arxlang/arx) |
| **Project ideas wiki** | [Project Ideas](https://github.com/arxlang/arx/wiki/Project-Ideas) |

---

## Project overview

[Arx](https://github.com/arxlang/arx) is an open source compiler built on top
of LLVM, developed by Open Science Labs. It is organised as a monorepo of four
packages released in lockstep:

| Package | Role |
|---|---|
| `astx` | The AST node library. The base node types every layer speaks. |
| `pyirx` | The IR layer: the AST model facade, semantic analysis, lowering, and LLVM-facing codegen. |
| `arxlang` | The Arx language itself: lexer, parser, CLI. |
| `arxjit` | **This project.** A Python API that compiles Python functions through the stack. |

The compiler already had a complete path from Arx source code down to native
code:

```
Arx source -> lexer -> parser -> astx nodes -> irx analysis/lowering -> LLVM
```

The observation behind my project is that the second half of that pipeline is
not specific to the Arx language at all. Anything that can produce valid `astx`
nodes gets the analysis, lowering, and LLVM code generation for free. Python is
one such thing, because CPython ships a full parser in its standard library.

`arxjit` is the front end that closes that gap. It takes a plain Python
function, extracts its source, parses it with the stdlib `ast` module, checks it
against a supported subset, lowers it into `astx` nodes, and hands the result to
`pyirx` for compilation:

```
pure Python fn -> Python AST -> astx -> pyirx -> native code
```

No new compiler backend, no new IR, no C extension. The whole project is a front
end onto machinery that already existed and was already well tested.

### The intended user experience

```python
from arxjit import jit, i64

@jit(signature=i64(i64, i64), cache=True)
def add(a: int, b: int) -> int:
    return a + b

add(2, 3)   # runs as native code
```

The decorator is the entire public surface. If a function falls outside the
supported subset, it keeps working as ordinary interpreted Python and you get a
warning explaining exactly what stopped it, with a file, line, and column. Pass
`strict=True` and the same condition raises instead. Nothing silently does the
wrong thing.

### The supported subset, version 1

`arxjit` deliberately compiles a small language rather than pretending to
compile all of Python:

**Supported:** function definitions with typed scalar arguments; `int`, `float`
and `bool` literals; local assignment; arithmetic, comparison, and boolean
expressions; `if`/`else`; `while`; `for ... in range(...)`; `return`.

**Not supported in v1:** classes and methods, exceptions, closures, lambdas,
generators, comprehensions, containers, decorators other than `@jit`, and any
external library. Every one of these is rejected explicitly with its own
diagnostic rather than being silently mishandled.

---

## Pre-GSoC contributions

I started contributing to the Arx ecosystem several months before the GSoC
coding period, mostly in `pyirx`, the IR and code generation layer. That work
was how I learned the codebase, and it is the reason I could move quickly once
the project itself started.

| PR | Description |
|---|---|
| [irx#186](https://github.com/arxlang/irx/pull/186) | `LiteralTime` support in the IR |
| [irx#219](https://github.com/arxlang/irx/pull/219) | Fix: use `fadd` rather than `add` for float loop variables |
| [irx#220](https://github.com/arxlang/irx/pull/220) | Refactor: use `emit_add` consistently in scalar `BinaryOp` addition |
| [irx#205](https://github.com/arxlang/irx/pull/205) | Fix: default vector integer division to signed, matching scalar behaviour |
| [irx#221](https://github.com/arxlang/irx/pull/221) | Extend boolean comparison tests to cover the float `fcmp_ordered` paths |
| [irx#236](https://github.com/arxlang/irx/pull/236) | Cover `IfStmt` float conditions and `VariableDeclaration` zero-init paths |
| [irx#253](https://github.com/arxlang/irx/pull/253) | Dict key lookup via the `SubscriptExpr` visitor |
| [irx#254](https://github.com/arxlang/irx/pull/254) | Set operations: union, intersection, difference, symmetric difference |

The `fadd` fix in particular is the kind of bug that got me interested in this
area: a float loop variable was being incremented with an integer add
instruction. Nothing crashed. The program simply produced wrong numbers. That is
the failure mode compilers have, and it shaped how I tested everything
afterwards.

---

## Phase 1: the Python API layer

Before `arxjit`, I worked on `pyarx`, a Python API over the Arx compiler
exposing `parse_source`, `compile_source`, and `run_source` along with a typed
error contract.

| PR | Description | Status |
|---|---|---|
| [arx#85](https://github.com/arxlang/arx/pull/85) | Scaffold the `pyarx` package and wire it into the monorepo | Merged |
| [arx#86](https://github.com/arxlang/arx/pull/86) | The error and diagnostic layer | Merged |
| [arx#87](https://github.com/arxlang/arx/pull/87) | Tests for the error and diagnostic layer | Merged |

The most durable piece of this phase was the diagnostic model: a frozen
dataclass carrying severity, message, file, line, column, and an optional error
code, with a renderer that formats it the way a compiler should. That design
carried straight over into `arxjit`, and the column contract it established
(1-based Unicode characters, converted at the boundary from the 0-based UTF-8
byte offsets that Python's `ast` module reports) turned out to matter
repeatedly.

---

## Phase 2: arxjit

The bulk of the coding period went into `arxjit` itself. The work was scoped on
the [Project Ideas wiki](https://github.com/arxlang/arx/wiki/Project-Ideas) as
fourteen issues across six sprints, which is what I planned my sprints around.

### Sprint 1: package, types, and the decorator

| PR | Description | Status |
|---|---|---|
| [arx#90](https://github.com/arxlang/arx/pull/90) | Scaffold the `arxjit` package | Merged |
| [arx#91](https://github.com/arxlang/arx/pull/91) | Scalar type and signature API | Merged |
| [arx#92](https://github.com/arxlang/arx/pull/92) | The `@jit` decorator plus Python-to-ASTx design notes | Merged |
| [arx#94](https://github.com/arxlang/arx/pull/94) | CI: restore per-package coverage gates | Merged |

The scaffold is more work than it sounds like in a lockstep monorepo: a new
package means touching the root `pyproject.toml`, the `makim` task definitions,
the CI matrix, the release configuration, the build and publish scripts, and the
pre-commit hook set, all of which have to stay consistent with four other
packages.

The type API gives signatures a compact callable notation, `i64(i64, i64)`,
built from `i32`, `i64`, `f32`, `f64`, and `bool_`. During review my mentor
asked for `ScalarType` to be renamed `SigType`, keeping the name neutral between
elements and arrays so that a future `i64[2, 2]` does not read strangely. Small
change, and a good lesson in naming for the version of the code that does not
exist yet.

`#94` came out of a review comment rather than the plan. Code coverage gates had
been dropped during an earlier monorepo migration and never restored. I traced
when it happened, found the tooling was still installed but unwired, and
re-enabled per-package coverage with thresholds set per package rather than one
uniform number that would have failed CI for the larger packages on day one.

### Sprint 2: source extraction, validation, and signatures

This was the longest stretch of the project and the part I am most satisfied
with. It splits into four pieces.

| PR | Description | Status |
|---|---|---|
| [arx#95](https://github.com/arxlang/arx/pull/95) | Structured diagnostics and the public error hierarchy | Merged |
| [arx#96](https://github.com/arxlang/arx/pull/96) | Source extraction for decorated functions | Merged |
| [arx#98](https://github.com/arxlang/arx/pull/98) | Clear errors when source extraction is unavailable | Merged |
| [arx#99](https://github.com/arxlang/arx/pull/99) | Python-subset validation for decorated functions | Merged |
| [arx#102](https://github.com/arxlang/arx/pull/102) | Reject methods, and make the rejection matrix exhaustive | Merged |
| [arx#103](https://github.com/arxlang/arx/pull/103) | Resolve a compilable signature from Python annotations | Merged |

**Source extraction** sounds trivial and is not. `inspect.getsource` gives you
text; turning that into a parseable, correctly located function is where the
problems live. Nested functions and methods arrive indented, so the source does
not parse on its own. My first approach used `textwrap.dedent`, and my mentor
caught a genuine bug in it: `dedent` computes the minimum indentation across
every physical line, including the interiors of multi-line strings, so a
perfectly valid nested function containing a triple-quoted string with a
zero-indent line would raise `IndentationError`. Worse, dedenting shifts every
column offset away from the real file, so any diagnostic built from it would
point at the wrong place.

The fix, which he suggested and I adopted, is to never modify the text at all.
An indented block is parsed inside a synthetic `if True:` wrapper and the line
offset is corrected afterwards. Columns stay true to the original file, and the
multi-line string case simply stops being a problem.

**Extraction errors** were their own PR because there are many ways to fail and
each deserves a clear message: functions defined in a REPL or `exec` where there
is no source at all, C builtins, syntax errors in a since-modified file, and
`tokenize.TokenError` from a corrupted source file, which is not a `SyntaxError`
subclass and therefore escaped the obvious `except` clause. There were also two
CPython version differences to handle: `ast.parse` raises `ValueError` rather
than `SyntaxError` for null-byte source on 3.10, and for malformed f-strings on
3.10 and 3.11 the reported column points into a synthetic internal string rather
than your file. Reporting no location is correct there; reporting a confident
wrong one is not. I verified the behaviour on 3.10, 3.11, 3.13, and 3.14 rather
than trusting the documentation.

**Validation** is a whitelist that fails closed. Every accepted construct has an
explicit rule, and anything unrecognised is rejected with a specific message
where one exists and a generic one otherwise. New Python syntax in a future
release therefore gets rejected rather than silently mishandled, which is the
correct default for a compiler. Following the codebase's existing convention,
the visitor uses `plum` multiple dispatch rather than the stdlib
`ast.NodeVisitor` pattern, matching how the IR layer's visitors are written.

The hardest bug in this PR was `range` shadowing, and it took three separate
fixes to close. `for i in range(n)` is only compilable if `range` really is the
builtin. It might not be, and there are three different ways it can fail to be:

1. **A local or argument** shadows it. Caught by the binding analysis.
2. **A module-level global** shadows it. Not visible from the function body
   alone, so extraction now preserves the defining module's namespace and
   validation checks the name against it.
3. **An enclosing function's variable** shadows it, captured through a closure
   cell. I found this one myself during a pre-commit audit. It passed both
   existing checks, because it is neither a local nor a module global, and
   `range` is exempt from the free-variable check precisely because it is
   supposed to be the builtin. That exemption is what left it exposed.

The fix consolidates all three into one function that returns which kind of
shadowing applies, so the diagnostic can say whether the culprit is a local, an
enclosing scope, or a module-level name. Related, and found in the same class of
review comment: annotation types were being resolved by spelling, so a module
that had rebound `int = str` would still derive an integer type. Names are now
resolved through the real namespace rather than by string comparison.

**Signature reconciliation** answers what happens when a function has both an
explicit `signature=` and Python annotations. The rules we settled on: an
explicit signature decides the types outright and annotations are never
consulted, so there is no mismatch error to explain; annotations alone derive
the signature; neither means a warning and the function stays interpreted;
partial annotations are an error naming each gap. Annotations are read from the
AST rather than from `__annotations__`, which makes `from __future__ import
annotations` a non-issue and lets diagnostics point at the exact annotation. One
consequence worth writing down: since Python has no annotation that distinguishes
integer widths, annotation-derived signatures can never produce `i32` or `f32`.
Those remain explicit-signature only.

### Sprint 3: lowering to ASTx

| PR | Description | Status |
|---|---|---|
| [arx#107](https://github.com/arxlang/arx/pull/107) | Lower a validated function's shell to an `astx` module | Merged |
| [arx#109](https://github.com/arxlang/arx/pull/109) | Lower expressions to `astx` | Open |

This is the sprint where the pipeline stops being preparation and starts being a
compiler. `#107` lowers the function shell: a validated Python `FunctionDef`
plus a resolved signature becomes an `astx` module containing a typed function
prototype with correctly typed arguments and return type. `#109`, currently open
for review, lowers the expression layer: literals, name references, arithmetic,
comparisons, and boolean operators, each mapped onto its existing `astx` node.

---

## Pull request summary

Fifteen pull requests to `arxlang/arx` during the coding period, fourteen merged
and one under review, plus eight merged to `arxlang/irx` beforehand.

| # | Title | Status |
|---|---|---|
| [85](https://github.com/arxlang/arx/pull/85) | Scaffold the `pyarx` Python API package | Merged |
| [86](https://github.com/arxlang/arx/pull/86) | Error and diagnostic layer | Merged |
| [87](https://github.com/arxlang/arx/pull/87) | Tests for the error and diagnostic layer | Merged |
| [90](https://github.com/arxlang/arx/pull/90) | Scaffold the `arxjit` package | Merged |
| [91](https://github.com/arxlang/arx/pull/91) | Scalar type and signature API | Merged |
| [92](https://github.com/arxlang/arx/pull/92) | The `@jit` decorator and design notes | Merged |
| [94](https://github.com/arxlang/arx/pull/94) | Restore per-package coverage gates | Merged |
| [95](https://github.com/arxlang/arx/pull/95) | Structured diagnostics and error hierarchy | Merged |
| [96](https://github.com/arxlang/arx/pull/96) | Source extraction for decorated functions | Merged |
| [98](https://github.com/arxlang/arx/pull/98) | Clear errors when extraction is unavailable | Merged |
| [99](https://github.com/arxlang/arx/pull/99) | Python-subset validation | Merged |
| [102](https://github.com/arxlang/arx/pull/102) | Reject methods; exhaustive rejection matrix | Merged |
| [103](https://github.com/arxlang/arx/pull/103) | Resolve signatures from annotations | Merged |
| [107](https://github.com/arxlang/arx/pull/107) | Lower a function shell to an `astx` module | Merged |
| [109](https://github.com/arxlang/arx/pull/109) | Lower expressions to `astx` | Open |

Plus one follow-up issue opened during review,
[arx#97](https://github.com/arxlang/arx/issues/97), on defining a normalized
source representation. It is deferred to the caching sprint on purpose, because
the cache key is what actually forces the question of what "the same function"
means.

---

## Technologies used

Python 3.10 through 3.14, the stdlib `ast` and `inspect` modules, `astx`,
`pyirx`, LLVM by way of `llvmlite`, `plum` for multiple dispatch, Poetry for a
monorepo of path dependencies, `makim` for task running, pytest with branch
coverage, mypy in strict mode, ruff, bandit, vulture, and `douki` for the
project's schema-validated docstring standard.

---

## Current state and what comes next

The front half of the pipeline is complete and merged. A decorated Python
function is extracted, validated against the supported subset with precise
diagnostics, reconciled against its signature, and lowered into `astx` nodes.
Expression lowering is in review.

Remaining on the roadmap:

- **Statement lowering:** assignments, `if`/`else`, `while`, and `for ... in
  range(...)`.
- **`pyirx` integration:** hand the `astx` module to the IR layer and produce an
  actual native function.
- **The runtime call bridge:** marshalling scalars between Python and native
  code via `ctypes` or `cffi`.
- **Specialization and caching:** one compiled artifact per signature, with an
  in-memory cache and an optional on-disk one, which is where the normalized
  source representation from `#97` gets settled.
- **Benchmarks:** the numbers that justify the whole exercise.

I intend to keep working on this after the program ends. The remaining work is
the part that makes the project usable, and I would rather see it finished than
merged halfway.

---

## What I learned

**Compilers punish confident wrongness more than they punish crashes.** A bad
lowering pass does not raise. It emits a program that runs perfectly and
computes the wrong answer. That single fact changed how I write code. It is why
validation fails closed on unknown syntax, why a diagnostic reports no location
rather than a guessed one, and why I probed real CPython behaviour on four
versions instead of trusting what the docs said.

**Test design is a skill, not a chore.** I had a hand-written suite covering
every unsupported construct the validator was meant to reject. I replaced it with
a table-driven version generated from the message table itself, plus an
exhaustiveness check. It immediately found three bugs the hand-written suite had
been quietly passing, all of the same shape: the specific error message was being
shadowed by an enclosing node, so the construct was still rejected but with a
vaguer message than intended. A test that enumerates from the source of truth
finds things a test you wrote by hand cannot.

**Coverage is a floor, not a ceiling.** A dead-code audit of a module sitting at
100% line *and* branch coverage still turned up three real problems: an untested
branch of a one-line conditional expression, an unreachable default that would
have misfired on any module merely defining a name, and a helper that existed
only to lose a type narrowing its single caller then had to cast back.

**Small pull requests are a technical practice, not etiquette.** I once built a
feature as a single change of roughly 1300 lines, reread it, realised it was
doing four unrelated things, and split it into three stacked PRs that each stood
green on their own. The reviews I got on the small ones were dramatically better,
because a reviewer can actually hold 200 lines in their head.

**Review comments are the highest-bandwidth teaching there is.** The `dedent`
bug, the module-level `range` shadow, and the observation that `__qualname__`
records where a function was *defined* rather than what currently owns it were
all things I would not have found alone. Getting that kind of attention on your
work, repeatedly, for a whole summer is the actual value of GSoC.

---

## Acknowledgements

Thank you to my mentors, **Ivan Ogasawara** and **Yuvi Mittal**. Ivan's reviews
were the best technical education I have had. He read the code properly, found
real bugs, and explained the reasoning rather than just the fix, and several
sections of this report exist because of a comment he left. Yuvi's questions
consistently pointed at the version of the design that would matter later rather
than the one in front of us.

Thank you to **Open Science Labs** for trusting a first-time GSoC contributor
with a compiler project, and for maintaining a codebase with standards high
enough that meeting them taught me something.

And thank you to **Google** for running a program that puts people inside real
open source projects with real reviewers. There is no substitute for it.

---

*Questions or comments? Reach me at
[@Jaskirat-s7](https://github.com/Jaskirat-s7) or
[jaskiratsingh7812@gmail.com](mailto:jaskiratsingh7812@gmail.com).*
