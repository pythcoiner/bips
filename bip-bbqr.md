```
  BIP: ?
  Layer: Applications
  Title: BBQr transport for signing messages
  Authors: Pyth <pythcoiner@wizardsardine.com>
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-2-Clause
  Requires: 377
```

## Introduction

### Abstract

This document defines how the messages of BIP-377 are carried in animated QR codes
between a coordinator and an air-gapped signer, using the
[BBQr](https://bbqr.org) format.

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

BIP-377 defines the byte encoding of the messages exchanged between a coordinator and
a signer, and leaves the transport out of scope. A signer with a camera and a screen
exchanges them as QR codes, with no cable. Most BIP-377 messages do not fit a single
QR code, so a message is split over a sequence of codes that the reader joins back.

If each pair of implementations picks its own split, a coordinator and a signer only
work together when they picked the same one. This BIP picks BBQr, which already splits
binary data over QR codes and has a file type for generic binary, so a BIP-377
`MESSAGE` goes in it as is, with no wrapping.

## Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" are to be interpreted as in
RFC 2119.

A **series** is a set of BBQr parts sharing a part count and an encoding, as the
[BBQr specification](https://github.com/coinkite/BBQr/blob/master/BBQr.md) defines.
Everything this document does not define about a series (the part header, the
encodings, how parts are split and joined) is as BBQr defines it.

### Series

- A `MESSAGE` (BIP-377) is carried in exactly one series, and a series carries
  exactly one `MESSAGE`. The joined (and, for `Z`, inflated) bytes of the series are
  the `MESSAGE`, from the first `MAGIC` byte to the last body byte. This delivers
  each `MESSAGE` in full and length-delimited, as BIP-377 Versioning requires.
- The file type of the series MUST be `B` (generic binary). A receiver MUST NOT read a
  series of another file type as a BIP-377 message.
- A receiver MUST reject the payload of a `B` series that does not start with
  `MAGIC`, as BIP-377 requires of any input. A `B` series is not specific to
  BIP-377, so `MAGIC` is what tells a BIP-377 message from other binary data.

### Encoding

- A sender MAY write a series in any of the BBQr encodings `H` (hex), `2` (base32)
  or `Z` (raw deflate stream with a 1024-byte window, carried in base32).
- A receiver MUST accept all three.

### Exchange

- The coordinator displays the series of a request. When the series has more than one
  part, it displays the parts in a loop until the user moves on, so the signer can
  read them in any order and catch a part it missed on the next pass.
- The signer reads the series, joins it, and displays the series of its response
  the same way, for the coordinator to read.
- A reader MAY show the user which parts it has read so far.
- QR code version, error correction level and frame rate are not defined here. A
  sender SHOULD let the user change them, since the camera of a signer can be the
  limit.
- A reader can catch a series still on screen from an earlier exchange. The
  coordinator pairs a response with its request by `REQUEST_ID` (BIP-377), and
  ignores a response whose `REQUEST_ID` is not the one of the request it waits for.

### Size

`MAX_MESSAGE` in the Get Info response (BIP-377) bounds the size of the `MESSAGE`,
the joined and inflated bytes, not of a part or of the series. A coordinator SHOULD
NOT send a request larger than the `MAX_MESSAGE` of the signer.

## Rationale

- **BBQr.** A BBQr part is a short header and the payload in hex or base32, all in the
  QR alphanumeric set, so a part is dense and simple to parse on a small device. The
  generic binary file type takes a BIP-377 `MESSAGE` as it is.
- **No new file type.** BIP-377 messages carry their own `MAGIC`, so the generic
  binary type is enough to tell them apart and BBQr needs no change.
- **All three encodings.** Hex is the simplest to write, base32 is denser, and `Z`
  makes a message with repeated bytes much smaller (the `signing_response_zlib`
  vector goes from 508 to 70 bytes). A sender picks what it can write, and a
  receiver reading all three works with any sender.

## Backward Compatibility

This BIP defines a new use of BBQr and changes neither BBQr nor BIP-377. A reader that
supports BBQr but not BIP-377 sees a `B` series of unknown content.

## Reference Implementations

- [Liana](https://github.com/wizardsardine/liana), coordinator.
- [Kern](https://github.com/odudex/Kern), signer.

## Test Vectors

Machine-checkable vectors accompany this specification, in
[`bip-bbqr/test_vectors/vectors.json`](./bip-bbqr/test_vectors/vectors.json). The
messages are BIP-377 test vectors.

The file holds one JSON object with a single `vectors` array. Every vector has:

- `name`: unique within the file.
- `description`: what the series contains, in plain words.
- `parts`: the BBQr parts in the order a reader reads them.

A valid vector also has `hex`, the `MESSAGE` that joining `parts` yields, as
lowercase hex. A sender can split a message differently and still be correct, so a
valid vector only checks the reading direction.

An invalid vector has `error` set to `true` instead: reading `parts` MUST NOT yield a
BIP-377 message, for the reason `description` gives.

The vectors cover a single part in hex and in base32, a message over several hex
parts and over several base32 parts, a `Z` series, parts read out of order and
twice, and series that are not BIP-377 messages: file types `P` and `U`, and a `B`
series whose payload does not start with `MAGIC`.
