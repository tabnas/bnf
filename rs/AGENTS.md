# Agents Guide — rs/

The Rust port of the canonical TypeScript in [`../ts`](../ts). Read
[`../AGENTS.md`](../AGENTS.md) first: it holds the cross-runtime rules
(TypeScript wins, nothing here may know a notation, the tag defaults to
`bnf`, the version sites), and this file only covers what is specific to
this crate.

## Layout

| Path | Mirrors |
|---|---|
| `src/ir.rs` | the type half of `ts/src/compiler.ts`: `Element`/`Kind`, `Production`, `Grammar`, `ConvertOptions`, `EmitError`, the small exported helpers |
| `src/shared.rs` | the IR as every pass holds it, in TypeScript's and Go's shape: `Grammar`, `Production` and `Sequence` again, each element of a production's sequences behind an `Rc` that every sequence holding it shares (see "Elements are shared" below) |
| `src/prose.rs` | `resolveProseTerminals`, `liftLiteralTokens`, `normalizeBuiltinTokens`, `nullableRules` |
| `src/annotate.rs` | `planValueAnnotations`, `planArrayHelpers` |
| `src/leftrec.rs` | `eliminateLeftRecursion` (Paull's, hidden recursion, suffix-debt counters), `rewriteTailRepeats` |
| `src/probe.rs` | `rewriteProbeDispatches` |
| `src/factor.rs` | `leftFactor`, `elemEqual`, `seqTokenSpan` |
| `src/desugar.rs` | `desugar` |
| `src/analysis.rs` | FIRST/FOLLOW/FOLLOW₂, `resolveSuffixDebts`, `altPrefixes` |
| `src/ranges.rs` | `patternCharRanges`, `partitionRanges`, `classAnalysis` and the rest of the character coverage code |
| `src/emit.rs` | `emitGrammarSpec` and every emitter: token allocation, the contest context, the ref registry, productions, chains, tail repeats, probes |
| `src/spec.rs` | the emitted `GrammarSpec` and `ts/src/spec.ts`: `to_pure_spec`, `to_recognition_spec`, `to_jsonic`, `attach_actions`, `attach_action_slots`, `mark_listing`, and the closure-mode `RefAction` binding |
| `tests/oracle_test.rs` | the emitter held to TypeScript's output, byte for byte, over `tests/oracle/*.json` |
| `tests/bnf_test.rs` | `go/bnf_test.go` and `ts/test/bnf.test.js` |
| `tests/value_annotation_test.rs` | `go/value_annotation_test.go` |
| `tests/class_partition_test.rs`, `tests/empty_input_test.rs` | their Go and TypeScript twins |
| `tests/options_data_test.rs` | `go/options_data_test.go`: a front-end's options survive the reductions, strict serialisation and the engine's loader (here they are data by construction, so nothing is refused) |
| `tests/regex_flags_test.rs` | no twin: the `RegExp` constructor's own rules on an `Element::regex` flag string, which TypeScript gets from the constructor for free and this port has to state — the flags it knows, no repeats, `u` and `v` never together, and the fixed order `RegExp.prototype.flags` reports |
| `tests/doc_examples_test.rs` | `go/doc_examples_test.go`: the claims the crate documentation makes |
| `tests/divergence_test.rs` | the executable register for the Rust entries in [`../DIVERGENCE.md`](../DIVERGENCE.md): one test per recorded difference, so a repaired entry has to lose its test as well as its section |
| `tests/leftrec_limit_test.rs` | `go/leftrec_limit_test.go` and `ts/test/leftrec-limit.test.js`: the left-recursion expansion and element limits |
| `tests/leftrec_chain_test.rs` | no twin: what the compiler holds for the longest chain of leading references the element limit admits, 513 rules, counted by the test binary's own allocator, which refuses any allocation that would take the total to one owned element per occurrence |
| `tests/version_test.rs` | the version sites must agree |
| `README.md` | the crate front page; its `rust` fences run as doctests |

## The emitted text is compared byte for byte

`tests/oracle_test.rs` reproduces TypeScript's strict-jsonic output
exactly, and that is the parity claim this port makes: the engine reads
the same document from either compiler. Two things follow.

**Alternates are ordered maps with JavaScript assignment semantics.**
`AltSpec` in `src/spec.rs` keeps its fields in insertion order, `set` on
an existing key updates it in place, and every emission site in
`src/emit.rs` writes the keys in the order the canonical compiler's
object literal does (`{ g, s, p, n, a, k }` from `segmentToAlt`,
`{ s, b, p, a, k, g }` for a dispatch entry, `{ ...o, s, b }` for a
peek copy, and so on). A `serde_json::Map` with `preserve_order` is
what makes that possible. Do not "tidy" a site into a fixed field
order; the oracle test will tell you which line moved.

**Regenerating the fixtures needs the TypeScript oracle.**
`tests/oracle/generate.cjs` hooks the canonical compiler as each
front-end resolves it, captures the exact IR handed to
`emitGrammarSpec`, and writes the fixture. It needs `../../parser/ts`,
`../../abnf/ts` and (optionally) `../../ebnf/ts` built:

```bash
cd ../../parser/ts && npm install && npm run build
cd ../../bnf/ts && npm install && npm run build
cd ../../abnf/ts && npm install && npm run build
node rs/tests/oracle/generate.cjs corpus rs/tests/oracle      # from the repo root
```

The committed set is the ten notation-corpus cases, the
`abnf-grammar-*` fixtures made with the `file` mode from abnf's own
`ts/test/grammar/*.abnf` (the two largest, `json-subset` and
`rfc3986-uri`, are left out for size), `abnf-grammar-astral` from a
grammar of its own (below), and the hand-written `ir-*` ones below. Nothing from the third-party abnf conformance corpus is
committed: those grammars are separately licensed and abnf itself never
vendors them.

`ORACLE_DIR=<dir> cargo test --test oracle_test` grades any directory of
fixtures, which is how that corpus (68 `.abnf` files, fetched by
`../abnf/test/fetch-abnf-corpus.sh`) is graded when needed:
`node rs/tests/oracle/generate.cjs file <grammar.abnf> <out.json>` per
file, then the test with `ORACLE_DIR` pointing at the directory (use
`--release`; the biggest grammars emit tens of megabytes).
`ORACLE_DUMP=<dir>` writes every text this port produced, for a full diff
rather than the first differing line.

## One engine, two compilers

The oracle test grades engine verdicts on ONE engine. It installs both
TypeScript's spec and this port's spec on the Rust engine and requires
the same value or the same error code from each; that is the compiler
claim. It separately compares against the TypeScript ENGINE's recorded
verdict: accept/reject and the error code must match, and a VALUE that
differs has to be listed in `ENGINE_VALUE_DIVERGENCES`, asserted both
ways (a listed case that starts agreeing fails as stale). The register
is empty today. Its one entry, the probe-dispatch grammar
`R = [ A "@" ] A`, started agreeing once tabnas/parser#206 (commit
a801621) made the Rust engine keep the parent's child link on the rule
it pushed, as TypeScript and Go do.

A second register, `ENGINE_REJECTS_WHAT_TYPESCRIPT_ACCEPTS`, holds the
cases the TypeScript engine accepts and this engine rejects from the
same document, asserted both ways as well. It is empty today. Its one
entry, `ir-nullable-suffix` (`A = [ "x" ] A [ "y" ] / "z"`), started
agreeing once every repetition compiled to a same-depth replace loop:
the tail loop the left-recursion rewrite synthesises had been a chain
of pushes, which this engine rejected and the TypeScript engine
accepted without building a value.

Fixtures named `ir-*` are built from hand-written IR rather than from a
front-end, so there is no grammar text to go back to: the fixture is its
own input, and `node tests/oracle/generate.cjs regen <fixture.json>`
replays its `ir`, `opts` and case sources through TypeScript again.
Those need only this repository's `ts/` and the engine, no front-end. A
fixture whose `pureError` is set records an IR TypeScript REFUSED, and
that refusal message is graded byte for byte like the emitted text. The
refusals are shared by all three runtimes: `ts/test/oracle-refusal.test.js`
holds the canonical compiler to each refusal it recorded, and
`go/oracle_refusal_test.go` grades the Go port against them the same way.
`ir-order-keywords-classes` pins the order the canonical compiler writes
a spec in: keywords and character classes, so fixed and match tokens
allocated out of name order, in rules committed out of name order (a
dispatch's chains before the rule). `abnf-grammar-astral` pins classes
past U+FFFF, written `\u{H}` under `u`: two that overlap, which the
partition splits into atoms, and one that runs from U+0080 past U+FFFF.
Its grammar is in its `grammar` field; it was made with the `file` mode,
its case sources added, and `regen` run. `go/oracle_text_test.go` holds
the Go port's text to every fixture, byte for byte, as the oracle test
holds this port's, with an IR that spells a code point in JavaScript's
escape first spelled as a Go front-end spells it, and the class token
names that spelling gives mapped back; and it runs `abnf-grammar-astral`'s
cases on the Go engine against the spec it writes.
`ir-leftrec-limit` is the cycle of twenty rules that the left-recursion
expansion limit refuses, and the six `ir-leftrec-elements-*` fixtures are
the shapes the element limit refuses: the chain of 514 rules (`-chain`), a
group in a tail, copied once per alternative of the rule inlined before it
(`-tail-group`), a group of empty alternatives there
(`-tail-group-alternatives`), a group in the inlined rule, written into
every rule it begins (`-source-group`), an inlined rule of empty
alternatives (`-empty-alternatives`), and 362 options in front of a
hidden left recursion, split before any substitution runs
(`-optional-prefix`). The three `ir-emit-units-*` fixtures are the emit
limit's (`MAX_EMIT_UNITS`): 500 probes over 1,750 tokens, the last of them
refused (`-probes`), forty alternatives of up to forty options, refused
while their lookahead is enumerated (`-options`), and a removal list of 333
names beside 2,642 nested character classes, refused while it writes the
rules and tokens it removes (`-remove`). `node tests/oracle/generate.cjs
limits tests/oracle` writes them, each on one line, since their IRs are
large, and `regen` keeps them so.

## Untrusted IR, and where the stack still runs out

`emit_grammar_spec` measures element nesting before anything walks it
and refuses past `MAX_ELEMENT_DEPTH` (exported, defined in `src/ir.rs`),
because the
passes are recursive and a Rust stack that runs out aborts the process
rather than unwinding. The walks over the REFERENCE graph that run before
the left-recursion bounds (Tarjan's components and Paull's ordering in
`src/leftrec.rs`, and `reaches_annotated` in `src/annotate.rs`) carry
their own explicit stack for the same reason: a chain of a few thousand
rules overflowed them when they recursed, and a chain of 100,000 now
reaches the element limit and is refused there, on a test thread's 2 MB
stack too. Keep both properties when editing these files. The walk that
counts how many tokens a sequence can span (`seq_token_span` in
`src/factor.rs`, which left factoring and the dispatcher's specificity
ordering ask) keeps its own stack as well, and follows the rules a
sequence names no further than `LOOKAHEAD_K` tokens, with one set of the
rules on its way. When it recursed once per rule and copied the path at
each, a chain of 15,000 rules, each ending in the next, overflowed a test
thread's stack and held 8.5 GB.

What is left, and is the caller's: DROPPING a deeply nested `Element`
recurses through the `Box` chain, so a tree the compiler refused still
overflows the stack when it goes out of scope, measured between 10000
and 30000 levels. Reaching that needs a front-end that can itself build
a tree that deep; an IR that arrives as JSON cannot, since `serde_json`
stops at 128.

Four bounds keep a small IR from making a large compiler product, in
this port and in TypeScript and Go alike. `MAX_REPEAT_EXPANSION` holds
what numeric repetition may expand into, so `0*1000000a` is refused before
its helpers are allocated. `MAX_LEFT_RECURSION_EXPANSION` holds the
alternatives one rule may gain from the left-recursion substitution, so a
cycle of rules whose alternatives lead with the next one is refused before
it multiplies; without it, twenty such rules exhausted memory and aborted
the process. `MAX_LEFT_RECURSION_ELEMENTS` holds what left-recursion
elimination may add to the whole grammar, counting every element at any
depth and every alternative, a group's as well. Both steps that write more
than they replace are charged before they allocate: the substitution, so a
chain of rules of one alternative each, led by the next one, is refused
from 514 rules on before it copies the rest of the chain into every rule,
and the splitting of nullable prefixes, so `A = [x1] … [xk] A "y"` is
refused from k = 362 on before it writes k alternatives of about k/2
elements each. Without it, 5,000 rules of the chain held hundreds of
megabytes in each runtime, and a host's deadline bounds the time that
takes, not the memory. `MAX_EMIT_UNITS` (`src/budget.rs`) holds what the
emitter writes after that: every rule, alternate and token or rule an
alternate names, every token-set member, the rule and token entry each
removed name writes, every probe-list entry and every FIRST, FOLLOW and
FOLLOW₂ entry, each charged before it is made, and, while
a choice is decided, the token paths its enumeration holds, and then the
prefixes it dispatches on, until they are written. A thousand optional
prefixes over a vocabulary of a thousand tokens, and forty alternatives
of up to forty optional elements, are refused in under a second of an
optimised build where they were measured, and the tests give them three.
It bounds memory, not time: a grammar can still spend seconds on the
choices it decides under it. All four refuse with the rule named, or for
a token set the class. The memos of token pairs `ContestCtx` and the
keyword-shadow ordering keep are limited to `MAX_MEMO_ENTRIES` answers
each, and answer past it without keeping, which changes no output: a rule
of four thousand alternatives with distinct heads kept a gigabyte of
answers without it.

## Elements are shared, as TypeScript and Go share them

The passes rebuild sequences out of other sequences' elements: Paull's
substitution writes each alternative of the rule it inlines in front of
the tail of every alternative that rule begins, factoring splits a run
into a prefix and its tails, desugaring maps a sequence element by
element. TypeScript and Go hold an element by reference, so a rebuilt
sequence costs a pointer per element. The public IR here holds owned
elements, which front-ends build, so the passes work on `src/shared.rs`
instead: the same types with each element of a production's sequences
behind an `Rc`. Two rules keep it the canonical shape:

- **An element is never changed where it stands.** The one pass that
  writes into one, `resolve_suffix_debts`, goes through `Rc::make_mut`,
  which is TypeScript's `alt[i] = { ...el, debt }`: the sequence it writes
  gets a new element, and every other sequence keeps the one it had.
- **What a group holds stays owned.** `Kind::Group` is the public type, so
  a group made out of shared sequences (`shared::owned`) copies them, and
  a walk that starts on a production's sequence and descends into its
  groups takes either kind (`shared::AsElement`).

The provenance `src/leftrec.rs` keeps beside each element is shared the
same way. A chain of n single-alternative rules, each beginning with the
next, holds about n²/2 element occurrences after the substitution, and its
emitted spec is as large; with owned copies, and before the element limit,
the compiler held 1.7 GB for n = 2,000, and 6 GB was not enough for
n = 5,000. The limit now refuses the chain from n = 514 on, and for the
longest chain it admits the compiler holds a pointer or two per
occurrence; `tests/leftrec_chain_test.rs` holds it there.

The public `eliminate_left_recursion` returns the public IR, so it gives
back an owned element per occurrence, and the element limit bounds how
many the substitution can add to the grammar it was given.

## Things that look like bugs and are not

- **`\b` for `wordKeywords`.** The engine's `regex` crate has no
  lookaround; `(?![A-Za-z0-9_])` cannot be expressed. Go does the same.
- **Escapes are read in the `regex` crate's dialect.** `read_escape` in
  `src/ranges.rs` names what the crate compiles, not what JavaScript
  would: `\a` is BEL, `\U…` and `\x{…}` are code points, and `\A`, `\z`,
  `\<` and `\>` are zero-width, so they name none. For an escape the two
  dialects read differently, this port's matcher takes different input
  from the canonical compiler's, and the dispatch it emits can differ to
  match. No front-end writes such an escape, and the oracle corpus holds
  none. The control escapes `\f`, `\n`, `\r`, `\t` and `\v`, which both
  dialects share, stay unnamed as the canonical reader leaves them.
- **`is_matcher_token_name` is a list.** TypeScript asks the engine
  (`util.isMatcherToken`); the Rust engine exports no such helper, so the
  list mirrors `MATCHER_TOKEN_NAMES` in `parser/ts/src/utility.ts`
  (`BD ZZ UK AA SP LN CM NR ST TX VL`). If the engine grows a matcher
  token, add it here.
- **Diagnostics use a thread-local prefix.** TypeScript's `_diagName` is
  module state; here it is `thread_local!`, which is what keeps
  `concurrent_emits_keep_their_own_diag_prefix` green.
- **`Grammar` is copied** on entry to `emit_grammar_spec`, every element
  into an allocation of its own (`shared::Grammar::from_ir`), so the
  caller's IR is never modified; the TypeScript `cloneGrammar` hazards
  (dropping `remove`/`clearAll`, aliasing element arrays) cannot arise.
- **`GrammarSpec::to_value` carries `meta` and `clear`;**
  `to_pure_spec` and `to_recognition_spec` carry `meta` and `v` only,
  exactly as the TypeScript transforms do.

## Running it

`make test-rs` from the repository root is the fast loop. `ci/rust/run.sh`
is the full gate and is what CI would run: it adds `cargo fmt --check`, a
build, doctests, `--locked` on every command and the MSRV pin. The
doctests include `README.md` through a `#[cfg(doctest)]` include in
`src/lib.rs`, so every `rust` fence in the README is compiled and run as
written: keep each one a complete `fn main` example. The engine comes from
crates.io, at the version `Cargo.lock` records; no checkout beside this
repository is read.

The README is in the published set and is gated by
[`../docs/STYLE-GUIDE.md`](../docs/STYLE-GUIDE.md): no em dashes in
prose, no first person singular, no link from it to any `AGENTS.md`, no
project history.

## The README is doctested

`src/lib.rs` includes `README.md` as crate documentation under
`#[cfg(doctest)]`, so `cargo test --doc` compiles and runs every `rust`
fence in the README exactly as it appears on the page. Keep each fence a
complete `fn main` example (no top-level `?`, no hidden `# ` lines), and
expect `readme_examples (line N)` entries in the doctest output, one per
fence.
