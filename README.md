# @tabnas/bnf

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/bnf-npm.svg)](https://www.npmjs.com/package/@tabnas/bnf)
[![CI](https://github.com/tabnas/bnf/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/bnf/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/bnf-go.svg)](https://pkg.go.dev/github.com/tabnas/bnf/go)
[![crates.io](https://tabnas.github.io/status/badges/bnf-crate.svg)](https://crates.io/crates/tabnas-bnf)
[![tabnas standard](https://tabnas.github.io/status/badges/bnf-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

The shared compiler behind the BNF-family grammar front-ends for the
[tabnas](https://github.com/tabnas/parser) parsing engine.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

This package holds **no notation of its own**. It defines an intermediate
representation (a `Grammar` of `Production`s over `Element`s) and
compiles that IR into a tabnas `GrammarSpec`. Each front-end parses one
concrete syntax into the IR:

| Front-end | Notation |
|---|---|
| [`@tabnas/abnf`](https://github.com/tabnas/abnf) | RFC 5234 ABNF |
| [`@tabnas/gbnf`](https://github.com/tabnas/gbnf) | llama.cpp GBNF |
| [`@tabnas/ebnf`](https://github.com/tabnas/ebnf) | EBNF (best effort) |

```
ABNF / GBNF / EBNF text ──front-end──▶ Grammar ──emitGrammarSpec──▶ GrammarSpec
```

It also defines the schema the three front ends share for translation,
`grammar-rules`: a grammar's rules as its text writes them, in source
order and before any compile, with `checkRules` to hold a value to it. See
[`docs/grammar-rules.md`](docs/grammar-rules.md).

Everything hard about that second arrow lives here, and is shared:

- **desugaring** repetition (`*A`, `1*A`, `m*nA`, `[A]`) into helper rules;
- **left-recursion elimination**, rewriting a left-recursive rule into
  iterative form so it runs on a push-down engine, including the
  recursion hidden behind nullable sugar (`A = ["x"] A "y"`), and the
  **suffix-debt counters** that stop the generated tail loop from eating
  a token the enclosing alternative still owes;
- **tail-repeat rewriting**, turning `X = prefix [ sep X ]` into a
  same-depth close-phase loop so iterations share one parent;
- **probe dispatch**, the mark/rewind machinery for optional prefixes that
  exceed the engine's bounded lookahead;
- **literal lifting**, turning single-literal productions (`PL = "+"`)
  into named lexer tokens (`#PL`);
- **alternate dispatch** on the first token of each alternative, looking
  one token deeper only under a head two alternatives share, so the
  emitted table grows with the number of decisions rather than with the
  product of the tokens that can fill a lookahead window;
- **token classes** (`tokenClasses`), compiling a production whose
  alternatives are all single literals or tokens to one engine token set
  that stands as one token at every lookahead position;
- **token allocation**, **first-set analysis**, and **chain emission**
  through synthetic `$stepN` continuation rules.

Writing a new front-end therefore means writing a parser for your
notation that produces `Production[]`, and nothing else.

## The IR

```ts
type Element =
  | { kind: 'term'; literal: string; caseSensitive?: boolean; tokenName?: string }
  | { kind: 'ref'; name: string }
  | { kind: 'token'; name: string }        // an engine lexer token: #TX, #NR, …
  | { kind: 'prose'; text: string }        // informational: `NR = <number>`
  | { kind: 'regex'; pattern: string; flags: string }
  | { kind: 'opt'; inner: Element }        // [ A ]
  | { kind: 'star'; inner: Element }       // *A
  | { kind: 'plus'; inner: Element }       // 1*A
  | { kind: 'rep'; min: number; max: number; inner: Element }
  | { kind: 'group'; alts: Sequence[] }

type Sequence = Element[]

type Production = {
  name: string
  alts: Sequence[]
  nodeKind?: 'user' | 'core' | 'helper'
}

type Grammar = { productions: Production[] }
```

`caseSensitive` exists because ABNF quoted strings are case-*insensitive*
by default while GBNF's are case-sensitive: the front-end states the
intent and the emitter lowers it (case-folding regex, or a plain fixed
token). `regex` is how character classes arrive (GBNF's `[a-z]`,
ABNF's `%x41-5A`), since the engine matches those with a lexer matcher
rather than a rule per character.

## Usage

```js
const { emitGrammarSpec } = require('@tabnas/bnf')

// A front-end would build this from its own syntax.
const grammar = {
  productions: [
    { name: 'val', alts: [[{ kind: 'ref', name: 'add' }]] },
    { name: 'add', alts: [[{ kind: 'token', name: '#NR' }]] },
  ],
}

const spec = emitGrammarSpec(grammar, { tag: 'demo' })
Object.keys(spec.rule).includes('val')   // => true
```

### A transducer part for the value

`transduceAlc(spec, name)` writes the transducer part of an emitted
grammar: an alchemy program, `<name>-transduce`, that makes the JSON
events of the value the grammar's `@object` and `@array` annotations
build, from the grammar's rule passes. The part is alchemy's
declarative `transduce-tree` with a spec keyed by rule name, read off
the value actions the compiler attached:

- A rule that begins an object or an array is a container.
- A member named by a constant is a member.
- A member that holds the text the pushed rule matched is a text.

A host runs the part over the rule passes of each parse, so a document
of a custom grammar streams. The result is `{ entry, source }`, or
`{ whole }` with the reason a host reads the grammar's documents whole
instead. A start rule with no annotation builds the `{rule, src, kids}`
tree: its `src` comes before its `kids` and holds the text of every
node beneath it, so no stream writes the root before the document has
ended. Go has `TransduceAlc` and Rust `transduce_alc`, and both write
TypeScript's text byte for byte, which `rs/tests/oracle/` checks.

## Options

| Option | Effect |
|---|---|
| `start` | Start rule name (default: the first production). |
| `tag` | Group tag stamped on every emitted alt (default `'bnf'`; front-ends pass their own, for example `'abnf'`). |
| `builtins` | Emit probe dispatch and tree building as engine `$`-builtin refs instead of closures, keeping the spec function-free and serializable. |
| `marks` | Emit a stable `m` mark per user-rule alt, enabling `@<rule>:o\|c:<mark>` user-action references. |
| `wordKeywords` | Treat word-like literals as whole-word keywords, so `"option"` does not match the prefix of `optional`. For tokenised, keyword-rich languages; leave off for char-level grammars. |
| `tokenClasses` | Compile a production whose alternatives are all single literals or tokens (a keyword or operator class) to one engine token set, named after it, that stands as one token wherever a lookahead would otherwise enumerate its members. The tree is unchanged: the rule keeps its per-member alternates and its node wherever the plain compile keeps a reference to it, and where the plain compile expands it in place (a leading reference) the one token is consumed instead. A production stays plain when its name is empty, holds whitespace or matches an engine token, when a member consumes nothing, such as an empty literal, `#ZZ` or `#AA`, or when the grammar already spells its set name as a token. For languages whose identifiers admit keywords. |

## Runtimes

| Runtime | Where |
|---|---|
| TypeScript (canonical) | [`ts/`](ts/), the `@tabnas/bnf` package |
| Go | [`go/`](go/), module `github.com/tabnas/bnf/go` |
| Rust | [`rs/`](rs/), crate `tabnas-bnf` on the sibling `tabnas` crate; see [`rs/README.md`](rs/README.md) |

## Provenance

This code was extracted from `@tabnas/abnf`, where it grew up alongside
the ABNF parser. The split is verified by that package's own suite: after
moving ~2,500 lines here and rebuilding ABNF as a front-end, all 300 of
its tests still pass, including the conformance run over 68 third-party
`.abnf` files.

## License

MIT. Copyright (c) 2026 tabnas.
