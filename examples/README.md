# Examples

Suture is a byte-oriented parsing toolkit, not a collection of file decoders.
The examples below follow actual file and wire layouts with small, deterministic
fixtures; none performs file or network I/O. Use them as starting points in a
file inspector, protocol debugger, metadata reader, or a parser for your own
binary format.

Run the examples from the repository root with Blood 0.0.25:

```sh
blood test --engine vm -k example
```

All example implementations and assertions are in
[`format_examples_tests.blood`](../format_examples_tests.blood) and
[`primitive_tests.blood`](../primitive_tests.blood). They exercise the same
public parser operations that a downstream package uses. The format-specific
functions are examples, not exported library APIs.

## 1. Audio: inspect a RIFF/WAVE prefix

A sample browser or audio metadata utility needs to recognize the container
and read the RIFF size before it walks the chunks.

```text
52 49 46 46  24 00 00 00  57 41 56 45
RIFF         size = 36    WAVE
```

Wire the small parsers together. In a consumer package, qualify the names with
`suture.`:

```blood
priv fn riff(input: [u8], offset: u64) -> Result<Parsed<Span>, ParseError> {
    tag(input, offset, b"RIFF")
}
priv fn wave(input: [u8], offset: u64) -> Result<Parsed<Span>, ParseError> {
    tag(input, offset, b"WAVE")
}
priv fn riff_size(input: [u8], offset: u64) -> Result<Parsed<Pair<Span, u32>>, ParseError> {
    pair<Span, u32>(input, offset, riff, u32le)
}
priv fn wave_prefix(input: [u8], offset: u64) -> Result<Parsed<Pair<Pair<Span, u32>, Span>>, ParseError> {
    pair<Pair<Span, u32>, Span>(input, offset, riff_size, wave)
}
```

| Input | Result |
|---|---|
| Full 12-byte prefix | size = 36, next = 12 |
| Last byte removed | UnexpectedEnd at byte 11 |
| `RIFX` instead of `RIFF` | Mismatch at byte 3 |

The parser handles this exact prefix, **not an entire WAV container**. The caller
must traverse the remaining RIFF chunks, check size declarations and padding,
and interpret the format and audio payload. It can reuse `u32le`, `tag` and
`take` for that work.

## 2. Images: frame a PNG chunk

An image inspector or asset pipeline may want a PNG chunk's type, data range and
stored CRC without allocating a separate buffer for the payload.

The [PNG specification](https://www.w3.org/TR/png-3/) defines a four-byte
big-endian data length, four-byte type, variable-length data, and four-byte CRC.
The example uses `pair(u32be, four)` to read the header and then passes the
decoded length to `take` before reading the CRC.

```text
00 00 00 03  49 44 41 54  01 02 03  00 00 00 00
length = 3   IDAT         data       stored CRC
```

The example's result is a typed record with length 3, kind span [4, 8),
data span [8, 11), CRC 0 and next = 15. The data span points into the input;
the caller retains the original byte buffer. The fixture above is a synthetic
chunk envelope, not compressed image data or a valid CRC. A second fixture uses
the actual IEND chunk bytes. Tests cover each missing byte and an oversized
declared length.

**Not implemented here:** CRC validation, chunk ordering, chunk type legality,
decompression and image semantics. Use a complete PNG decoder if that is your
goal.

## 3. Networking: read the DNS fixed header

A protocol inspector can pull the ID, flags and counts out of a DNS message
without parsing all the questions or resource records first.

[RFC 1035 §4.1.1](https://www.rfc-editor.org/rfc/rfc1035.html#section-4.1.1)
defines six 16-bit fields in the 12-byte header. The example uses `u16be`
plus reusable two-word and four-word parsers and maps their typed results into
a `DnsHeader` record. It works at an arbitrary byte offset and leaves the
next cursor at the first byte after the header.

For a deliberately simple fixed-width header, a hand-written implementation
can be shorter and may be faster: one length check followed by six direct
reads. The included baseline does exactly that rather than artificially
inflating the manual implementation. Suture's benefit grows when you reuse
these primitives across formats or compose optional, alternative and
variable-length fields.

**Not implemented here:** DNS names/name compression, question or record
sections, flag validation, transport, or DNS message authentication.

## What changes compared to writing it yourself?

The PNG and DNS examples include independent hand-written baselines,
using an ordinary shared big-endian read helper. Both implementations return
the same typed result and error, not merely a boolean. Each pair is checked
across 16 prefix lengths × 17 starting offsets (272 comparisons each).
These are finite fixture-based equivalence checks, not a proof over all inputs.

| Concern | Manual implementation | Suture implementation |
|---|---|---|
| Bounds and overflow-safe cursor arithmetic | Every new parser owns its bounds checks and cursor updates | `take`, `tag`, integer readers and combinators enforce their contracts |
| Endianness | Shared helper you must implement and test | `u16be/le` and `u32be/le` |
| Nested parsing | Thread offsets and error propagation through calls | `pair` handles composition |
| Variable-length payload | Validate length, calculate end, construct span | Decode length; `take(input, next, length)` returns a span |
| Alternative/optional fields | Define precisely which errors permit retry | `alt` and `optional` recover only from Mismatch |
| Repetition | Choose termination and avoid zero-width loops | `many` needs a bound and rejects zero progress |
| Format rules | Your responsibility | Still yours |

In the PNG baseline the format function contains four explicit input-bounds
checks and constructs both spans itself. In the composed version the only
explicit `if` is the format-specific maximum chunk length; the library handles
the bounds and cursor mechanics. That is a code-ownership distinction, not a
claim that the underlying work disappears at runtime.

There is no speed comparison here. Parsing simple fixed records directly is a
reasonable choice; benchmarking must compare matching behavior and compiler
settings.

## How generic is Suture?

Every parser has the same shape:

```text
([u8], u64) -> Result<Parsed<T>, ParseError>
```

Choose the owned result type `T` yourself: an integer, your own struct,
a `Span`, a pair, an optional value, or a collection. The byte format is not
hardcoded. You can define your own primitives and pass them to the
combinators. The library doesn't own your input, grant I/O capabilities or
copy byte spans. `many` does allocate a result vector.

It is a good starting point for binary containers, protocol messages,
length-prefixed records, format sniffers, and byte-oriented text grammars.
It is **not** a streaming parser, Unicode tokenizer, parser generator,
full JSON/HTML parser or full protocol validator. It does not guarantee
allocation-free parsing or safety for untrusted input under an experimental
Blood toolchain. For complete formats, limits, validation, checksums and
application-level error policy remain the caller's responsibility.
