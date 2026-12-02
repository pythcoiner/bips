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

This document defines how BIP-377 messages are carried in animated QR codes, using
[BBQr](https://github.com/coinkite/BBQr/blob/master/BBQr.md).

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

BIP-377 leaves the transport out of scope. A coordinator and a signer exchanging its
messages over QR codes only work together if they split them the same way.

## Specification

- A BIP-377 `MESSAGE` is carried in exactly one BBQr series, and a series carries
  exactly one `MESSAGE`.
- The file type MUST be `B` (generic binary).
- A sender MAY use any BBQr encoding (`H`, `2` or `Z`). A receiver MUST accept all
  three.

## Backward Compatibility

This BIP defines a new format and changes no existing one.

## Reference Implementations

- [Liana](https://github.com/wizardsardine/liana), coordinator.
- [Kern](https://github.com/odudex/Kern), signer.

## Test Vectors

[`bip-bbqr/test_vectors/vectors.json`](./bip-bbqr/test_vectors/vectors.json) holds
BBQr series carrying BIP-377 messages. Each vector has `parts`, and either `hex`, the
`MESSAGE` the parts join to, or `error`: `true` when they do not carry a BIP-377
message.
