# Racket

The tool mutates `.rkt` files written in `#lang racket` or the HtDP teaching
languages. It reads them with the ISL grammar (`ISL.g4`), adapted for
`#lang racket`, so every mutation comes from a spec file: the spec's
language-neutral patterns are matched against Racket's own forms.

Racket has no `null`, so a rule that writes `null` writes `'()`, the empty
list. Booleans are `#t` and `#f`.

## Running it on a Racket project

A config names the source folder, the spec file and the command that runs the
tests. Paths are relative to the project folder:

```
source_code_directory=src
custom_mutation_spec=specs/OperatorMutations.spec
compile_command=
test_command=racket ./tests/all-tests.rkt
```

Leave `compile_command` empty: Racket compiles a file when it runs it.

Then, from the repository root:

```
java -jar target/MutationTester-1.0-SNAPSHOT-jar-with-dependencies.jar <project folder> <config file>
```

For example, the operator rules on the Racket sample find 176 mutants:

```
java -jar target/MutationTester-1.0-SNAPSHOT-jar-with-dependencies.jar samples/RacketProject configs/samples/racket-operators.config
```

[`configs/samples/`](../../configs/samples/) has a `racket-*.config` for each
spec file below, and [`samples/RacketRequiredStructs`](../../samples/RacketRequiredStructs)
is a small project whose structs are declared in a separate file.

### Writing the test command

The tests must pass on the original code first. After that, a mutant counts as
killed when the test command exits with an error, or when its output reports a
failure the way rackunit does: a `FAILURE` block from a `check-…`, or a count
such as `2 failure(s)` from `run-tests`.

Use [rackunit](https://docs.racket-lang.org/rackunit/). Plain checks at the
top level of a test file work. So do test suites, but a `test-suite` only
runs when something runs it, so end the file with `(run-tests my-suite)` from
`rackunit/text-ui`. A suite that is defined but never run passes every mutant.

### Coverage (optional)

With coverage, a mutant in code no test reaches is reported as **no coverage**
instead of being run. Racket has no coverage tool the mutation tester reads
directly, so the sample ships a helper,
[`samples/RacketProject/racket-line-coverage.rkt`](../../samples/RacketProject/racket-line-coverage.rkt).
Copy it into your project and add:

```
coverage_command=racket ./racket-line-coverage.rkt src tests/all-tests.rkt racket-coverage.info
coverage_report=racket-coverage.info
```

It records which top-level `define`s the tests call, so coverage is per
function, not per line.

## Which spec files work in Racket

| Spec file | What it does in Racket |
|-----------|------------------------|
| [`specs/OperatorMutations.spec`](../../specs/OperatorMutations.spec) | Swaps arithmetic, comparison, equality and logical operators, removes `not`, turns `add1` into `sub1`, and removes `add1` and `sub1` |
| [`specs/StatementMutation.spec`](../../specs/StatementMutation.spec) | Removes calls whose result is discarded, empties return values, and replaces constructor calls, used calls and conditions |
| [`specs/StringMutation.spec`](../../specs/StringMutation.spec) | Flips null-or-empty checks such as `(or (not s) (string=? s ""))` |
| [`specs/context-sensitive-mutations.spec`](../../specs/context-sensitive-mutations.spec) | Boundary swaps (`<=` → `<`) except in guards like `(if (<= n 0) 0 n)` |
| [`specs/pit/`](../../specs/pit/) | One PIT mutator per file: constructor calls, empty returns, used calls, removed conditionals |
| [`specs/catalog/`](../../specs/catalog/) | The full PIT, Stryker, mutmut and classic catalogs; each group runs wherever Racket has the construct it uses |

[`specs/TypeMutations.spec`](../../specs/TypeMutations.spec) changes sized
number types (`int`, `double`), which Racket doesn't have, so it finds nothing
here. For Racket, write the plain conversion instead:

```
Replace: {integer}
With: {float}           ← 7 → 7.0, #x1F → 31.0
And: Inverse            ← 2.5 → 2
```

Nothing inside a macro definition (`define-syntax-rule`, `define-syntax`,
`let-syntax` and similar) is mutated.

## How spec patterns look in Racket

Spec files always use the canonical, C-like operator. The Racket adapter
matches and writes Racket's own form. [`docs/spec-format.md`](../spec-format.md)
explains the pattern language itself.

### Operators

| Spec operator | In Racket code |
|---------------|----------------|
| `+` `-` `*` `/` | `+` `-` `*` `/` |
| `%` | `modulo` or `remainder` (writes `modulo`) |
| `//` | `quotient` or `(floor (/ a b))` (writes `quotient`) |
| `**` | `expt` |
| `&` `\|` `^` | `bitwise-and` `bitwise-ior` `bitwise-xor` |
| `<<` | `(arithmetic-shift a b)` |
| `>>` | `(arithmetic-shift a (- b))` |
| `>>>` | `(arithmetic-shift (bitwise-and a #xFFFFFFFF) (- b))` |
| `<` `<=` `>` `>=` | `<` `<=` `>` `>=` |
| `==` | `=`, `equal?`, `eqv?`, `eq?`, `string=?` or `char=?` (writes `=`) |
| `!=` | `(not (= a b))`; `==` ↔ `!=` adds or removes the `not` |
| `&&` `\|\|` | `and` `or` |
| `!{a}`, `-{a}` | `(not a)`, `(- a)` |
| `{a}++`, `{a}--` | `(add1 a)`, `(sub1 a)` |

### Other constructs

| Spec pattern | In Racket code |
|--------------|----------------|
| `{c} ? {a} : {b}` | `(if c a b)` |
| `if (c) s` with no `else` | `(when c s)`; `unless (c) s` is `(unless c s)` |
| `{a}[{i}]` | `(list-ref a i)` |
| `[{a}, {b}]` | `(list a b)` |
| `{ {k}: {v} }` | `(hash k v)` |
| `{a} is a {type}` | a predicate: `(number? a)`, `(string? a)`, ... |
| `{name}({arguments})` | `(name args ...)` |
| `({arguments}) => {a}` | `(lambda (args ...) a)` |
| `var {name} = {a}` | `(define name a)` or a `let` binding |
| `{a} = {b}` | `(set! a b)` |
| `return {a}` | a function's last expression |
| `for ({name} in {xs}) s` | `(for ((name xs)) s)` |
| `case {p} => {v}` | a `match` clause `(p v)` |
| `throw {a}` | `(raise a)` or `(error ...)` |
| `try s catch s` | `with-handlers` |
| `0`, `"s"`, `true`, `null` | `0`, `"s"`, `#t`, `'()`; also `#x1F` (`{based_integer}`) and `1/2` (`{rational}`) |

`cond` clauses and the forms `begin0`, `delay`, `shared` and `recur` have no
pattern of their own: the expressions inside them are matched by the ordinary
patterns.

Racket has no `while`, C-style `for`, compound assignment (`+=`),
`break`/`continue`, member access (`a.b`), casts, fields, labels, `assert`,
`delete`, `yield` or annotations, so rules that use them find nothing here.

## What the statement rules treat as what

**A discarded call** (`Delete: {invocation_statement}`) is any form but the
last in a function, `let`, `lambda`, `when`, `unless` or `begin` body (in
`begin0`, every form but the first). It is replaced by `(void)`. A call is
either discarded or used, never both.

**A used call's default value** (`{non_void_method_call}` → `{default_value}`)
is picked from the function's name: `#f` for predicates (names ending in `?`),
`0` for numeric functions such as `add1` or `sqr`, `""` for string functions
such as `string-append`, and `'()` otherwise.

**A returned value** is a function's last expression. `{return_value}` →
`{empty_value}` writes the empty value of its type: `0`, `#f`, `""` or `'()`.

**A constructor call** (`{constructor_call}`) is a call to:

- a struct declared in the file: `(struct posn …)` declares `posn`, and
  `(define-struct posn …)` declares `make-posn`;
- a struct declared in another of your files, when this file requires it by
  path: `(require "shapes.rkt")` or `(file "…")`, including inside `only-in`,
  `except-in`, `prefix-in`, `rename-in` and `combine-in`, so
  `(prefix-in s: "shapes.rkt")` makes `s:posn` a constructor. Files that file
  requires are followed too, for structs it re-exports;
- a built-in constructor such as `make-hash`, `make-vector`, `make-string` or
  `make-posn`.

Other functions whose names start with `make-`, like your own `make-report`,
are ordinary calls.

## Retired built-in operators

Older configs chose Racket mutations with `mutator_type`. That setting is now
ignored, with a warning. These spec files make the same mutations:

| Old `mutator_type` | Spec file (group) |
|--------------------|-------------------|
| `AOR_*`, `BOR_*` | `OperatorMutations.spec` (Math Operators) |
| `AOR_INCREMENT_TO_DECREMENT` | `OperatorMutations.spec` (Invert and Remove Increments) |
| `AOR_DECREMENT_TO_INCREMENT` | none bundled; write `Replace: {quantity}--` / `With: {quantity}++` |
| `INEG_INVERT_NEGATIVE` | `catalog/pit.spec` (INVERT_NEGS) |
| `ROR_*` | `OperatorMutations.spec` (Conditionals Boundary) |
| `EQ_NEGATE`, `NEGATE_CONDITIONALS` | `OperatorMutations.spec` (Negate Conditionals) |
| `LOGICAL_AND_TO_OR`, `LOGICAL_OR_TO_AND` | `OperatorMutations.spec` (Logical Operators) |
| `REMOVE_LOGICAL_NEGATION` | `OperatorMutations.spec` (Invert Negation) |
| `REMOVE_CONDITIONALS_*` | `pit/remove-conditionals.spec` |
| `CONDITIONAL_TRUE`, `CONDITIONAL_FALSE` | `catalog/stryker.spec` (ConditionalExpression) |
| `VML_VOID_METHOD_CALL`, `STATEMENT_MUTATION` | `StatementMutation.spec` |
| `NON_VOID_METHOD_CALLS` | `pit/non-void-calls.spec` |
| `CONSTRUCTOR_CALLS` | `pit/constructor-calls.spec` |
| `EMPTY_RETURNS` | `pit/empty-returns.spec` |
| `RVM_*` | `catalog/pit.spec` (TRUE_RETURNS, FALSE_RETURNS, NULL_RETURNS, PRIMITIVE_RETURNS) |
| `NLT_INTEGER_TO_FLOAT`, `NLT_FLOAT_TO_INTEGER` | the `{integer}` / `{float}` rule above |
| `JS_STRICT_EQ_TO_LOOSE_EQ` (`eq?` → `equal?`) | none: a spec's `==` covers every Racket equality test, so it can't tell `eq?` from `equal?` |

## Known limitations

- **Square-bracket bindings in `for` and `with-handlers`** aren't parsed
  (`(for ([x xs]) ...)`); the parenthesised forms are (`(for ((x xs)) ...)`).
- **Vector literals** (`#(10 20 30)`) aren't in the grammar. The scanner prints
  a `token recognition error` for each one and carries on with the rest of the
  file. The `...` in a macro prints the same warning, but macros are never
  mutated anyway.
- **Structs from collections and packages** (`(require racket/list)`,
  `(require my-pkg/shapes)`) aren't recognized as constructors; only files
  required by path are read.
- **Sized number types** don't exist in Racket, so `specs/TypeMutations.spec`
  makes no mutants; use the plain `{integer}` / `{float}` rule.
