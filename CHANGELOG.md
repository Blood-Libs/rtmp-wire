# Changelog

All notable changes to `rtmp_wire` (`Blood-Libs/rtmp-wire`) are documented in this file.

## [0.1.0] — 2026-12-31

Initial release of `rtmp_wire`, a pure Blood `v0.0.26` Sans-I/O Adobe RTMP 1.0 wire codec and
complete AMF0/AMF3 serialization library (`caps: []`, `0 unsafe`, `0` external dependencies,
native LLVM + BIR VM + freestanding `wasm32-unknown-unknown`).

### Added
- **Error Taxonomy, Anti-DoS Limits, Timestamps & Cursor (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `RtmpError`, `Limits` (`max_message_bytes`, `max_csids`,
    `max_amf_depth = 32`, `max_amf_elements`, `max_amf_string_bytes`, `max_chunk_size`),
    modular `RtmpTimestamp` (`add`, `sub`, `cmp_adjacent`), and zero-alloc `Cursor`.
- **Complete AMF0 & AMF3 Codecs (`amf0.blood`, `amf3.blood`):**
  - All 18 AMF0 markers (`0x00..=0x11`) including `Date`, `LongString`, `Reference`,
    `XmlDocument`, `TypedObject`, and `AvmPlusObject -> AMF3`, canonical `encode_amf0`,
    and zero-alloc `Amf0Cursor` / `Amf0ValueView` / `Amf0PropIter` / `Amf0ArrayIter`.
  - Complete AMF3 codec with U29 variable-length integer, signed 29-bit `Integer`, `Double`,
    `String` reference table, `XmlDoc`/`Xml`, `Date`, associative+dense `Array`, sealed+dynamic
    `Object` with traits & object reference tables, `ByteArray`, and canonical AMF3 encoder.
- **RTMP 1.0 Handshake (`handshake.blood`):**
  - Zero-alloc `C0/S0`, `C1/S1`, `C2/S2` views & slice encoders, pure deterministic PRNG filler,
    and Sans-I/O `SimpleHandshake` client/server state machine.
- **RTMP Chunk Stream Muxer, Demuxer & Zero-Alloc Fast Path (`chunk.blood`):**
  - 1/2/3-byte Basic Headers (`CSID 2..=65599`), Fmt 0/1/2/3 headers, Extended Timestamps
    (`>= 0xFFFFFF`), per-CSID interleaved `ChunkDeserializer` with buffer reuse & `Abort`,
    canonical Fmt 0/1/2/3 `ChunkSerializer`, and `@budget(max_heap_allocs: 0)` `ChunkFrameIter`.
- **RTMP 1.0 Messages, FLV/E-RTMP Headers & Aggregate (`message.blood`):**
  - All Control (`1..=6`), UserControl (9 events), Media (`8`/`9` w/ legacy FLV & Enhanced-RTMP
    FourCC audio/video header parsers), AMF0/AMF3 Command & Data (`15`/`17`/`18`/`20`), and
    zero-alloc `Aggregate (22)` `AggregateIter`.
- **Verification Suite (32 tests in BIR VM, `0` lint findings):**
  - Complete AMF0/AMF3, Handshake, Chunk Stream, and Message coverage, `@budget(max_heap_allocs: 0)`
    proofs, 3×8-seed `std.Tape` property round-trips, and zero-trap fuzzing.
