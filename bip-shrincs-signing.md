```
  BIP: ?
  Layer: Applications
  Title: SHRINCS keys and signatures in signing messages
  Authors: Pyth <pythcoiner@wizardsardine.com>
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-2-Clause
  Version: 0.1.0
  Requires: 377
```

## Introduction

### Abstract

This document extends the BIP-377 signing messages to wallets of the hashcover
descriptors BIP: `mr()` descriptors whose leaves check SHRINCS signatures. It adds two
capability bits, an operation that issues SHRINCS public keys, a field of Address
Verification, and a signature entry for SHRINCS signatures.

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

A SHRINCS key derives from the seed only, with no public derivation, so a coordinator
cannot compute the SHRINCS keys of an `mr()` descriptor from the descriptor. It asks
each signer for them, index by index, before it can derive the address.

## Specification

Field encodings are those of BIP-377. `SHRINCS_KEY` is 48 bytes, a SHRINCS public key,
with no `LENGTH`.

### Capabilities

Bit 9 of `CAPABILITIES` (P2MR) means the signer takes `mr()` descriptors of the
hashcover descriptors BIP, reads and writes the P2MR fields of the hashcover PSBT BIP,
and signs for secp256k1 keys in P2MR leaves. A `musig()` key in an `mr()` descriptor
also needs bit 7, as in a `tr()` one.

Bit 10 (SHRINCS) means the signer derives SHRINCS keys as the deterministic SHRINCS
keys BIP defines, answers SHRINCS Key Issuance, produces SHRINCS signatures, and reads
and writes the SHRINCS fields of the hashcover PSBT BIP. A request needing bit 10 also
needs bit 9.

A signer MUST answer a request needing a bit it does not advertise with `ERROR` `0x0E`,
e.g. an `mr()` descriptor without bit 9, an `mr()` descriptor with a `musig()` key
without bit 7, or a SHRINCS Key Issuance request or an `mr()` descriptor with a SHRINCS
key without bit 9 or without bit 10.

### SHRINCS Key Issuance

This operation requires capability bits 9 and 10 and has `TYPE` `0x08`. It issues the
SHRINCS public keys of a range of child indices. No secret material may appear in these
messages.

**Request:**

`DESCRIPTOR` `DERIVATION_PATH` `LEG` `START` `END`

- `DESCRIPTOR`: OPTIONAL, a `DESCRIPTOR` as in Signing, the descriptor the keys are
  for, for a signer that checks the path against it.
- `DERIVATION_PATH`: the path of the SHRINCS key expression's origin from the master
  key, e.g. `87'/0'/0'/2`.
- `LEG`: a 4-byte big-endian unsigned integer, the step after `DERIVATION_PATH`, e.g.
  `0` for the receive leg of `<0;1>`.
- `START`: a 4-byte big-endian unsigned integer, the first child index.
- `END`: OPTIONAL, a 4-byte big-endian unsigned integer, the last child index. Absent,
  only `START` is requested.

`START` MUST NOT exceed `END` when `END` is present. The key of child index `i` is the
SHRINCS key at `DERIVATION_PATH` / `LEG` / `i`. The range lets the coordinator fetch
keys in chunks. A signer MAY refuse a `DERIVATION_PATH` it will not derive, with
`ERROR` `0x0E`.

**Ok response:**

`KEYS`

- `KEYS`: a vector of $n$ `SHRINCS_KEY`, $1 \le n \le m$, where $m$ is `END` minus
  `START` plus 1 in the request it answers, or 1 when `END` is absent. Entry `j` is the
  key of child index `START` plus `j`.

A signer MAY answer fewer keys than requested.[^prefix] The coordinator pairs the
response with its request by `REQUEST_ID`, and requests the rest.

[^prefix]: **Why answer part of the range?**
    Generating a SHRINCS key is slow on small devices. A signer answers the keys it has
    generated, and the coordinator asks again from the first index it lacks.

### Address Verification

This document defines `VERSION` `0x02` of BIP-377. It adds one field to the Address
Verification request, appended after `POR`, the last field of version `0x01`, as the
Versioning section of BIP-377 requires:

`SHRINCS_KEYS`: OPTIONAL, introduced in version `0x02`, a vector of
`SHRINCS_KEY_ENTRY`, the SHRINCS keys the descriptor's derived SHRINCS key expressions
resolve to at the address.

`SHRINCS_KEY_ENTRY` follows this format:

`FINGERPRINT` `DERIVATION_PATH` `SHRINCS_KEY`

- `FINGERPRINT`, `DERIVATION_PATH`: the key's origin, the path from the master key
  ending with that SHRINCS key expression's own step and the child index.
- `SHRINCS_KEY`: the key.

`DERIV` of a multipath descriptor is the multipath position, then the index: `0` takes
the first path of each multipath key expression, `1` the second. `1/7` is change index
7 of a `.../<0;1>/*` descriptor; in one with `.../<0;1>/*` and `.../<2;3>/*` keys, it
takes the paths `1/7` and `3/7`.[^position]

[^position]: **Why the position, not the step value?**
    The key expressions of one descriptor may carry different tuples, e.g. `<0;1>` and
    `<2;3>`, so no single step value names a leg.

A message of `VERSION` `0x01` has no `SHRINCS_KEYS`, and a parser of version `0x01`
ignores it as trailing bytes. A coordinator sends it in a request of `VERSION` `0x02`,
and a signer that sets bit 10 parses version `0x02`.

A signer derives the address with these keys. It uses an entry under another
`FINGERPRINT` as given, and MUST check one under its own: an entry whose
`SHRINCS_KEY` differs from the key it derives at `DERIVATION_PATH` gets `ERROR`
`0x08`.[^foreign]

[^foreign]: **Why use another signer's keys as given?**
    A signer can only derive its own. Every SHRINCS leaf also requires a secp256k1
    or `musig()` signature, so a substituted cosigner key cannot spend; it can only
    disable that leaf.

### Signing

SHRINCS signatures travel in the `PSBT_IN_SHRINCS_SIG` field of the hashcover PSBT BIP:
with `KIND` `0x01`, in the `PSBT`, and with `KIND` `0x02`, as entries of a new
`SIG_KIND`:

```
+-----------+-------------------+
| Value     | Definition        |
+-----------+-------------------+
| 0x08      | shrincs           |
+-----------+-------------------+
```

- `0x08` shrincs: `SHRINCS_KEY` `TAP_LEAF_HASH` `SIGNATURE`.
  - `SHRINCS_KEY`: the key that produced the signature.
  - `TAP_LEAF_HASH`: 32 bytes, the P2MR leaf hash of the leaf signed.
  - `SIGNATURE`: `BYTES`, the value of the input's `PSBT_IN_SHRINCS_SIG` entry keyed by
    `SHRINCS_KEY` and `TAP_LEAF_HASH`: a SHRINCS signature, followed by its hash type
    byte when that is not `SIGHASH_DEFAULT`.

A reader checks a `SIGNATURE`:

- Let $len$ be the length the hashcover PSBT BIP derives from its first byte.
- If it is $len$ bytes, or $len + 1$ bytes whose last byte is not `0x00`, accept it.
- Otherwise, reject the message.

Signatures of secp256k1 keys in P2MR leaves use `SIG_KIND` `0x03` (taptree), `0x04` and
`0x05` (MuSig2) as they are, with the P2MR leaf hash. `LEAF_HASH` of `0x04` and `0x05`
is always present for a P2MR input.

### Errors

A parser MUST also reject a SHRINCS Key Issuance request whose `START` exceeds `END`,
a SHRINCS Key Issuance response with an empty `KEYS`, and a `0x08` shrincs entry whose
`SIGNATURE` is rejected as above.

## Backward Compatibility

A coordinator unaware of this document sees bits 9 and 10 as unknown capabilities and
never sends `TYPE` `0x08`. A reader unaware of it skips a `0x08` shrincs entry, as
BIP-377 requires for an unknown `SIG_KIND`.

## Test Vectors

Test vectors will be added from the reference implementation.

## Changelog

* __0.1.0__ (2026-12-12):
    * Initial draft.
