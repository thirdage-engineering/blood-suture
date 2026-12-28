<p align="center">
  <img src="assets/suture.svg" alt="Suture: parser combinators for Blood" width="760">
</p>

# Suture

**Compose small parsers. Keep the bytes intact.**

Suture is an experimental, dependency-free parser combinator library for [Blood](https://blood-lang.org/). It joins small, typed parsers into larger ones, without granting file, network, clock or process capabilities. It is inspired by the parser-combinator approach of Rust's [nom](https://github.com/rust-bakery/nom), not a port or compatibility layer.

## Install

Suture 0.1.0 targets Blood **0.0.25**. Blood is early pre-alpha; compiler compatibility and memory safety are not guaranteed. Install the matching toolchain from its [official releases](https://github.com/anomalyco/blood/releases/tag/v0.0.25).

From a Blood application, add the Git dependency and lock it:

```sh
blood pkg add github:thirdage-engineering/blood-suture@v0.1.0 --name suture
blood pkg lock
```

Blood resolves the release tag to a Git commit and records it in the lockfile. Blood does not currently have a central package registry.

## When to use Suture

Suture is for building parsers, rather than decoding one particular format.
Use it when a protocol, binary container or application-specific record needs
typed fields, precise offsets, reusable byte readers and composable errors.

| Example | What it demonstrates |
|---|---|
| RIFF/WAVE prefix | Match signatures, mix fixed byte ranges and little-endian sizes |
| PNG chunk envelope | Read a variable-length payload as a span, then its stored CRC |
| DNS fixed header | Compose big-endian fields into a typed record at any offset |

[Runnable examples, manual implementations and scope](examples/README.md).
The PNG and DNS baselines include fixture-based equivalence tests; we make no
performance claim. For a tiny fixed-format parser manual code can be the
simplest option; Suture earns its place through reuse, consistent failure
semantics and composition.

## A tiny parser

Read an unsigned big-endian value followed by a little-endian value:

```blood
namespace demo

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let input = [1u8, 2u8, 3u8, 4u8]
    let result = suture.pair<u16, u16>(input, 0, suture.u16be, suture.u16le)
    match result {
        .Ok(p) => std.sys.Stdio.write_out(std.bytes.of_str("${p.value.first}, ${p.value.second}; next=${p.next}\n"))?,
        .Err(e) => std.sys.Stdio.write_out(std.bytes.of_str("parse error at ${e.offset}\n"))?
    }
}
```

Output: `258, 1027; next=4`.

A parser accepts a borrowed byte slice and an absolute offset, and returns a `Result<Parsed<T>, ParseError>`; a successful parse carries both the value and the next offset. Compose with typed functions, without retaining a reference to the source. `Span` is a half-open range into the original input, not a copied string or buffer.

For a working example of a RIFF/WAVE prefix parser, see `primitive_tests.blood`. It validates the 12-byte prefix only, not the whole WAV file.

## API

| Function | Behavior |
| --- | --- |
| `take(input, offset, n)` | Return the next `n` bytes as an offset span. |
| `tag(input, offset, expected)` | Match an exact byte sequence. |
| `byte`, `u16be`, `u16le`, `u32be`, `u32le` | Read byte or unsigned integer with explicit byte order. |
| `take_while(input, offset, predicate)` | Consume the longest matching byte prefix. |
| `eof(input, offset)` | Require the end of input. |
| `pair<A, B>(input, offset, first, second)` | Sequence two typed parsers. |
| `alt<T>(input, offset, first, second)` | Backtrack to the second parser **only on Mismatch**. |
| `optional<T>(input, offset, parser)` | Return None only on Mismatch; propagate truncation. |
| `many<T>(input, offset, max_count, parser)` | Collect results until mismatch or a caller-provided count bound. |
| `map<A, B>(input, offset, parser, transform)` | Transform an owned parsed value. |
| `complete<T>(input, offset, parser)` | Require the parser to consume all remaining input. |

### Failures are data

`ParseError` contains `kind` and the absolute byte `offset`. `Mismatch` is a recoverable grammar mismatch; `UnexpectedEnd` means the input is truncated; `OutOfBounds` means the starting cursor is invalid; `TrailingInput` means a complete parse left bytes; `NoProgress` protects repetition from zero-width success; `InvalidParser` rejects a callback returning a backwards or out-of-range cursor. The first parser's further mismatch is preserved if both alternatives mismatch. A callback is still responsible for reporting its own meaningful errors.

`many` does not silently convert `UnexpectedEnd` to successful termination. Give it a count bound for fixed-length sequences, or use an explicit grammar delimiter. This distinguishes a truncated record from a valid end. `take_while` is byte-oriented, not a Unicode code-point parser. On purpose the initial release has no streaming buffering, allocator promises, arbitrary grammar bounds, or full-format validators. The primitive span operations do not copy source bytes; collecting results in `many` allocates a `Vec`.

## Development

```sh
blood --version
blood check
blood lint
blood test --engine vm
blood test --engine vm --seeds 0:200
blood test
```

The property tests compare bounded cursor arithmetic against a reference, exercise full-width offsets and lengths, and compare endian decoding against an arithmetic oracle. Regression tests cover error offsets, truncation, invalid callback cursors, bounded repetition, zero-width parsers and complete input. The two example baseline comparisons cover 544 combinations of prefix length and starting offset. Tests use synthetic inputs only. Verified on Linux x86_64 with Blood 0.0.25: 17 tests passed in VM mode; three property tests passed 200 cases each (600 generated cases); a fresh uncached default run passed all 17 tests (14 native, 3 VM; Clang 19); `blood check` and `blood lint` returned clean results. The separate Git-installed consumer produced `258, 1027; next=4` using `blood run`.

See [CHANGELOG.md](CHANGELOG.md) for verified scope and [CONTRIBUTING.md](CONTRIBUTING.md) for proposed extensions. No performance claim is made until a reproducible comparison exists. No GitHub Actions required.

**License:** MIT.
