# `rtmp_wire` — Pure Blood Adobe RTMP 1.0 & AMF0/AMF3 Sans-I/O Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rtmp-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rtmp-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rtmp-wire@v0.1.0 --name rtmp_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/rtmp-wire/](https://blood-libs.github.io/rtmp-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.182 ms | 0.227 ms | **Blood 1.25× faster** |
| WASM32 `Oz` gz | 10.6 KiB | 19.1 KiB | -44% |
| Native ELF / RSS | 162.6 KiB / 1872 KiB | 332.6 KiB / 2440 KiB | -51% ELF |
| LLVM Tests | 32/32 passed (1.07s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, Sans-I/O binary wire codec for **Adobe RTMP 1.0** and complete **AMF0 / AMF3**
serialization over `[u8]` in pure **Blood `v0.0.26`**, inspired by `KallDrexx/rust-media-libs`
(`rml_rtmp 0.8.0` + `rml_amf0 0.3.0`).

Core capabilities:

- **Complete AMF0 Codec (`amf0.blood`):**
  - All 18 Adobe AMF0 markers (`0x00..=0x11`): `Number` (`f64` BE), `Boolean`, `String` (`u16`),
    `Object`, `Null`, `Undefined`, `Reference`, `EcmaArray`, `ObjectEnd`, `StrictArray`, `Date`
    (`f64` ms + `i16` tz), `LongString` (`u32`), `Unsupported`, `XmlDocument`, `TypedObject`,
    `AvmPlusObject (0x11 -> AMF3)`, and explicit rejection of reserved markers (`0x04 MovieClip`,
    `0x0E RecordSet`).
  - Anti-DoS `MAX_AMF_DEPTH = 32` + `Limits` (`max_amf_elements`, `max_amf_string_bytes`),
    canonical AMF0 encoder (`encode_amf0`, `encode_amf0_value`), and zero-allocation streaming
    `Amf0Cursor` / `Amf0ValueView` / `Amf0PropIter` / `Amf0ArrayIter` proven under
    `@budget(max_heap_allocs: 0)`.
- **Complete AMF3 Codec (`amf3.blood`):**
  - Exact U29 variable-length integer (`1..=4B`) & signed 29-bit `Integer`, `Undefined`, `Null`,
    `False`, `True`, `Double`, `String` (with string reference table & empty-string spec rule),
    `XmlDoc`, `Xml`, `Date`, `Array` (associative + dense), `Object` (sealed + dynamic with
    traits & object reference tables), `ByteArray`, and canonical AMF3 encoder with string
    deduplication.
- **RTMP 1.0 Handshake Codec (`handshake.blood`):**
  - Zero-alloc views & slice encoders for `C0/S0` (version `3`), `C1/S1` (`1536B`), and `C2/S2`
    (`1536B`), pure deterministic PRNG filler (`caps: []`), and a complete Sans-I/O
    `SimpleHandshake` client/server state machine returning leftover chunk bytes upon completion.
- **RTMP Chunk Stream Demuxer, Muxer & Zero-Alloc Fast Path (`chunk.blood`):**
  - Basic Headers in all 3 wire encodings (`1B` CSID `2..=63`, `2B` `64..=319`, `3B` `320..=65599`).
  - Message Header `Fmt 0` (`11B` w/ `u32` LE `message_stream_id`), `Fmt 1` (`7B`), `Fmt 2` (`3B`),
    `Fmt 3` (`0B`), plus Extended Timestamp (`0xFFFFFF` -> `4B` BE) across Fmt 0/1/2/3.
  - `ChunkDeserializer`: full multi-CSID interleaved multi-chunk reassembly with reusable per-CSID
    buffers, dynamic `SetChunkSize`, `Abort`, incremental TCP streaming (`push_bytes`/`next_message`),
    slice-cursor `read_next_into`, and anti-DoS caps (`max_message_bytes`, `max_csids`).
  - `ChunkSerializer`: canonical Fmt 0/1/2/3 header-compressing muxer across 1/2/3-byte CSIDs —
    100% decodable by `rml_rtmp 0.8.0` and Adobe RTMP 1.0 peers.
  - `ChunkFrameIter`: fast-path zero-allocation chunk/message iterator (`@budget(max_heap_allocs: 0)`
    proven!) borrowing payloads directly from `[u8]` for CSIDs `2..=63`.
- **All RTMP 1.0 Message Types & FLV/E-RTMP Media Headers (`message.blood`):**
  - Protocol Control (`1 SetChunkSize`, `2 Abort`, `3 Acknowledgement`, `5 WindowAcknowledgementSize`,
    `6 SetPeerBandwidth` `Hard`/`Soft`/`Dynamic`), User Control (`4`: all 9 event types incl.
    `StreamBegin`, `StreamEof`, `StreamDry`, `SetBufferLength`, `StreamIsRecorded`, `PingRequest`,
    `PingResponse`, `BufferEmpty`, `BufferReady`), Media (`8 AudioData` + legacy FLV & Enhanced-RTMP
    FourCC `FlvAudioHeader`; `9 VideoData` + legacy FLV/AVC & Enhanced-RTMP `hvc1`/`av01`/`vp09`
    FourCC `FlvVideoHeader`), AMF0/AMF3 Data & Commands (`15`/`17`/`18`/`20`, incl. `CommandKind`
    classifier and zero-alloc `parse_amf0_command_view`), and `22 Aggregate` (zero-alloc
    `AggregateIter` validating FLV back-pointers).

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot path:** `ChunkFrameIter`, `Amf0Cursor`, `Amf0PropIter`,
  `Amf0ArrayIter`, `parse_amf0_command_view`, `parse_flv_audio_header`, `parse_flv_video_header`,
  `AggregateIter`, and all protocol/user control decoders execute with **0 heap allocations**
  (`@budget(max_heap_allocs: 0)` proven in the Blood BIR VM).

## Installation

Add `rtmp_wire` to your `package.blood`:

```blood
Package {
    name: "my_rtmp_server"
    src: "."
    deps: [
        Dep { name: "rtmp_wire", git: "https://github.com/Blood-Libs/rtmp-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming Demux of an RTMP Chunk Stream

```blood
let lim: rtmp_wire.Limits = rtmp_wire.Limits.default()
let it: rtmp_wire.ChunkFrameIter = rtmp_wire.ChunkFrameIter.with_limits(wire_bytes, lim)
loop {
    let .Some(ch) = it.next()? else { break }
    if ch.type_id == rtmp_wire.MSG_SET_CHUNK_SIZE && ch.is_single_chunk {
        let sz: u32 = rtmp_wire.decode_set_chunk_size(ch.payload)?
        it.set_max_chunk_size(sz)?
    } else if ch.type_id == rtmp_wire.MSG_AMF0_COMMAND && ch.is_single_chunk {
        let cmd: rtmp_wire.Amf0CommandView = rtmp_wire.parse_amf0_command_view(ch.payload, lim)?
        let _ = cmd.kind
    } else if ch.type_id == rtmp_wire.MSG_VIDEO && ch.is_first_chunk {
        let vh: rtmp_wire.FlvVideoHeader = rtmp_wire.parse_flv_video_header(ch.payload)?
        let _ = vh.frame_type
    }
}
```

### Encoding & Decoding AMF0 + RTMP Chunks

```blood
let cmd_payload: Vec<u8> = rtmp_wire.encode_message(.Amf0Command {
    command_name: "connect",
    transaction_id: 1.0,
    command_object: .Object {
        properties: [rtmp_wire.Amf0Property { name: "app", value: .String { value: "live" } }],
    },
    additional_arguments: [],
})?
let ser: rtmp_wire.ChunkSerializer = rtmp_wire.ChunkSerializer.new()
let wire: Vec<u8> = ser.serialize_message(rtmp_wire.MSG_AMF0_COMMAND, 0u32, 0u32, cmd_payload.view_of(), false)?
let des: rtmp_wire.ChunkDeserializer = rtmp_wire.ChunkDeserializer.new()
let pos: u64 = 0u64
let .Some(raw) = des.read_next_message(wire.view_of(), mut pos)? else { return }
let msg: rtmp_wire.RtmpMessage = rtmp_wire.decode_message(raw.type_id, raw.payload.view_of())?
let _ = msg.type_id()
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `RtmpError`, anti-DoS `Limits`, modular `RtmpTimestamp`, checked arithmetic, slice/endian helpers, `Cursor` |
| `amf3.blood` | Complete AMF3 codec: U29, signed 29-bit `Integer`, `Double`, `String`/`Xml`/`XmlDoc`/`Date`/`Array`/`Object`/`ByteArray`, string/object/traits ref tables, canonical encoder |
| `amf0.blood` | Complete AMF0 codec (all 18 markers incl. `AvmPlus -> AMF3`), `MAX_AMF_DEPTH = 32`, canonical `encode_amf0`, zero-alloc `Amf0Cursor` / `Amf0ValueView` / `Amf0PropIter` / `Amf0ArrayIter` |
| `handshake.blood` | `C0/S0`, `C1/S1`, `C2/S2` zero-alloc views & slice encoders, deterministic PRNG filler, Sans-I/O `SimpleHandshake` client/server state machine |
| `chunk.blood` | 1/2/3B Basic Headers, Fmt 0/1/2/3 + Extended Timestamps, multi-CSID interleaved `ChunkDeserializer`, Fmt 0/1/2/3 `ChunkSerializer`, zero-alloc `ChunkFrameIter` |
| `message.blood` | All RTMP 1.0 Control/UserControl/Media/AMF0/AMF3/Aggregate messages, FLV + Enhanced-RTMP FourCC Audio/Video header parsers, zero-alloc `AggregateIter` & `Amf0CommandView` |
| `amf_tests.blood` | 11 tests: all 18 AMF0 markers, nesting depth 32/33 DoS caps, AMF0->AMF3 switch, AMF3 U29/i29, string/object/traits reference tables, zero-alloc `Amf0Cursor` proof |
| `chunk_handshake_tests.blood` | 11 tests: C0/C1/C2/S0/S1/S2, client/server handshake state machine, 1/2/3B CSIDs, timestamp wrapping, Fmt 0/1/2/3, extended timestamps, dynamic `SetChunkSize`, multi-CSID interleaving, `Abort`, incremental 1B streaming, `@budget(max_heap_allocs: 0)` `ChunkFrameIter` |
| `message_property_tests.blood` | 10 tests (incl. 3×8-seed `std.Tape` suites): all control/user-control messages, FLV/E-RTMP audio/video headers, AMF0/AMF3 commands, zero-alloc `AggregateIter`, full-session `@budget(max_heap_allocs: 0)` pipeline, `std.Tape` round-trips, zero-trap fuzzing |

## Feature Parity vs Upstream (`KallDrexx/rust-media-libs` `rml_rtmp 0.8.0` + `rml_amf0 0.3.0`)

| Feature | Status | Notes |
|---|---|---|
| AMF0 Codec | Beyond upstream | All 18 markers (`Date`, `LongString`, `Reference`, `XmlDocument`, `TypedObject`, `Unsupported`, `AvmPlus -> AMF3`, `MAX_DEPTH=32`, plus zero-alloc `Amf0Cursor`); `rml_amf0` covers 8 markers |
| AMF3 Codec | Beyond upstream | Complete U29, signed 29-bit `Integer`, `Date`, `Array`, `Object`, `ByteArray`, and string/object/traits reference tables (absent in `rml_amf0`) |
| RTMP Chunk Stream Demuxer & Muxer | Beyond upstream | Per-CSID interleaved multi-chunk reassembly (`rml_rtmp` shares one buffer), 1/2/3B CSID serialization, anti-DoS caps, plus zero-alloc `ChunkFrameIter` (`@budget(max_heap_allocs: 0)`) |
| RTMP 1.0 Messages & Media Tag Headers | Beyond upstream | All Control, UserControl (9 events), AMF0/AMF3 Command/Data, zero-alloc `Aggregate (22)`, plus legacy FLV & Enhanced-RTMP FourCC (`hvc1`/`av01`/`vp09`/`Opus`) tag parsers |
| RTMP 1.0 Simple Handshake | Full | Pure Sans-I/O `C0/C1/C2/S0/S1/S2` codec + client/server state machine (`caps: []`, deterministic PRNG) |
| Flash Player 9 Complex HMAC-SHA256 Handshake | Out of scope (v0.1) | Simple RTMP 1.0 handshake is implemented; FP9 HMAC-SHA256 digest verification can layer on top using `std.crypto` |
| High-Level `ClientSession` / `ServerSession` FSM | Out of scope (v0.1) | `rtmp_wire` is a focused Sans-I/O wire framing & serialization codec (`caps: []`) |
| AMF3 Externalizable / Vector / Dictionary | Out of scope (v0.1) | Externalizable objects return `ExternalizableAmf3Unsupported`; Vector/Dictionary markers (`0x0D..=0x11`) return `UnknownAmf3Marker` |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rml_rtmp` 0.8.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`7696946711276235616`), ABBA interleaving, and `5×` liveness gates. Full harness and all 206 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 203-rtmp-wire Benchmark Workload (Adobe RTMP 1.0 Chunk Stream & AMF0 Wire Protocol)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.182 ms/call | 0.227 ms/call | **Blood 1.25× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1872 KiB | 2440 KiB | -23% |
| **Native ELF binary** (stripped release) | 162.6 KiB | 332.6 KiB | -51% |
| **Release build time** (cold) | 2.3s | 7.4s | 3.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.183 ms/call | 0.247 ms/call | **Blood 1.35× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 32.0 KiB / **12.1 KiB** | 50.8 KiB / 19.4 KiB | -38% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 26.2 KiB / **10.6 KiB** | 43.7 KiB / 19.1 KiB | -44% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (1.07s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.25× faster natively** (`0.182 ms` vs `0.227 ms`) and **Blood is 1.35× faster in WASM32** (-44% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -23% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
