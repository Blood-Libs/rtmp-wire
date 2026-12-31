# NOTICE

`rtmp_wire` (`Blood-Libs/rtmp-wire`) is an independent, clean-room pure Blood implementation of
an Adobe RTMP 1.0 Sans-I/O binary wire codec, RTMP chunk stream muxer/demuxer, zero-allocation
fast-path chunk/AMF0/Aggregate reader, and complete AMF0/AMF3 serialization codec.

## Upstream Reference Studied

- **Project:** `KallDrexx/rust-media-libs` (crates `rml_rtmp 0.8.0` and `rml_amf0 0.3.0`)
  - **Repository:** <https://github.com/KallDrexx/rust-media-libs>
  - **Commit SHA studied:** `953fc41`
  - **Original Author & Copyright:** Copyright (c) 2017 Matthew Shapiro (`<me@mshapiro.net>`)
  - **Original License:** `MIT`

## Specifications Implemented

- **Adobe RTMP 1.0 Specification (Real-Time Messaging Protocol):**
  - RTMP Handshake (§5.2): `C0/S0` (1B version `3`), `C1/S1` (1536B), `C2/S2` (1536B), simple
    handshake generation and echo validation.
  - RTMP Chunk Stream (§5.3): 1/2/3-byte Basic Headers (`CSID 2..=65599`), Message Header Formats
    `Fmt 0` (11B with `u32` LE `message_stream_id`), `Fmt 1` (7B), `Fmt 2` (3B), `Fmt 3` (0B),
    Extended Timestamps (`0xFFFFFF` -> 4B BE across Fmt 0/1/2/3), dynamic `SetChunkSize`,
    multi-CSID interleaved multi-chunk reassembly, and modular 32-bit `RtmpTimestamp` adjacency.
  - RTMP Protocol Control (§5.4), User Control (§6.2), Media, Command, Data & Aggregate Messages:
    `SetChunkSize (1)`, `Abort (2)`, `Acknowledgement (3)`, `UserControl (4)`,
    `WindowAcknowledgementSize (5)`, `SetPeerBandwidth (6)`, `AudioData (8)`, `VideoData (9)`,
    `Amf3Data (15)`, `Amf3Command (17)`, `Amf0Data (18)`, `Amf0Command (20)`, `Aggregate (22)`.
- **Adobe AMF0 & AMF3 Specifications:**
  - AMF0: all 18 markers (`0x00..=0x11`) including `Number`, `Boolean`, `String`, `Object`,
    `Null`, `Undefined`, `Reference`, `EcmaArray`, `ObjectEnd`, `StrictArray`, `Date`,
    `LongString`, `Unsupported`, `XmlDocument`, `TypedObject`, and `AvmPlusObject (0x11 -> AMF3)`.
  - AMF3: U29 variable-length integer (`1..=4B`), signed 29-bit `Integer`, `Double`, `String`
    with string reference table, `XmlDoc`/`Xml`, `Date`, `Array` (associative + dense), `Object`
    with traits & object reference tables, and `ByteArray`.
- **Adobe FLV Video/Audio Tag & Enhanced-RTMP (Veovera E-RTMP) Extensions:**
  - Legacy FLV Audio/Video headers (AAC, MP3, Opus, AVC/H.264, CompositionTime) and
    Enhanced-RTMP FourCC headers (`hvc1`, `av01`, `vp09`, `avc1`, `Opus`, `mp4a`, `fLaC`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
