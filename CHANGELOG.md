# Changelog

## 0.1.0 (initial experimental release)

- Byte spans, exact tags, byte/integer readers, prefix scanning and EOF.
- Typed pair, alternative, optional, bounded repetition, mapping and completion combinators.
- Offset-bearing errors, overflow-safe byte bounds and progress guards.
- Tests with generated cases for offsets and endian decoding, malformed input fixtures and RIFF/WAVE, PNG chunk and DNS header examples. Manual baselines for PNG and DNS are compared at 544 fixture prefix/cursor combinations.
- Targets Blood 0.0.25; experimental only. No claim of production readiness or runtime performance superiority.
