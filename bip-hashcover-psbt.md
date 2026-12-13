```
  BIP: ?
  Layer: Applications
  Title: Hashcover PSBT fields
  Authors: Pyth <pythcoiner@wizardsardine.com>
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-2-Clause
  Version: 0.1.0
  Requires: 174, 360, 370, 371, 373
```

## Introduction

### Abstract

This BIP defines PSBT fields for spending and creating Pay-to-Merkle-Root (P2MR,
BIP-360 version 0.13.0) outputs whose leaves check SHRINCS signatures with the
`OP_CHECKSHRINCS` opcodes of the
[OP_CHECKSHRINCS draft](https://github.com/bitcoin-hashcover/bips/blob/p2mr-checkshrincs/bip-checkshrincs.md).

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

The Taproot fields of BIP-371 assume an internal key: a Taproot control block is
`33 + 32m` bytes and an output tree is tweaked into a key. A P2MR control block is
`1 + 32m` bytes, and a P2MR output commits to its tree root directly. SHRINCS keys are
48 bytes and derive from a seed along their own tree. No PSBT field carries any of
these.

## Specification

The fields below are allowed in PSBT versions 0 (BIP-174) and 2 (BIP-370), and required
in neither.[^type-numbers]

[^type-numbers]: **Why these type numbers?**
    They follow the last registered types, `0x20` for inputs and `0x0a` for outputs,
    and skip `0x21` to `0x23`, which open drafts propose for other input fields.

### Input fields

#### P2MR Leaf Script

- Key type: `PSBT_IN_P2MR_LEAF_SCRIPT = 0x24`
- Key data: `<bytes control block>`, the BIP-360 control block of the leaf,
  `1 + 32m` bytes.
- Value: `<bytes script> <8-bit uint leaf version>`, the leaf script as in the witness
  stack, followed by its leaf version. That leaf version MUST equal the one in the
  control byte, and a parser rejects a field where they differ.

The leaves included are those the signers of the input are expected to sign for.
Finalizers remove this field after `PSBT_IN_FINAL_SCRIPTWITNESS` is constructed.

#### SHRINCS Key Derivation

- Key type: `PSBT_IN_SHRINCS_DERIVATION = 0x25`
- Key data: `<48-byte SHRINCS public key>`, a key in a leaf script of the input.
- Value: `<compact size uint number of hashes> <32-byte leaf hash>* <4-byte fingerprint>
  <32-bit little endian uint path element>*`, the leaf hashes of the leaves holding the
  key, then the master key fingerprint and the path of the key, as the deterministic
  SHRINCS key BIP defines them. The number of hashes MUST NOT be zero, and a parser
  rejects a field with none.

Finalizers remove this field after `PSBT_IN_FINAL_SCRIPTWITNESS` is constructed.

#### SHRINCS Signature

- Key type: `PSBT_IN_SHRINCS_SIG = 0x26`
- Key data: `<48-byte SHRINCS public key> <32-byte leaf hash>`, a key and the hash of
  the leaf it signs for.
- Value: `<bytes signature>`, the SHRINCS signature for this key and leaf, followed by
  its hash type byte when that is not `SIGHASH_DEFAULT`.

A parser reads the value as `OP_CHECKSHRINCS` does:

- Let $b$ be its first byte, and $D = 255 - b$.
- Let $len$ be 5777 if $b = 255$, else
  $1 + 16 + \lceil \min(D, 64) / 8 \rceil + 2 + 512 + 16D$.
- If the value is $len$ bytes, it is the signature, with `SIGHASH_DEFAULT`.
- If it is $len + 1$ bytes, its last byte is the hash type, which MUST NOT be `0x00`
  and MUST be one BIP-341 allows.
- Otherwise, reject the field.

Finalizers remove this field after `PSBT_IN_FINAL_SCRIPTWITNESS` is constructed.

### Output fields

#### P2MR Tree

- Key type: `PSBT_OUT_P2MR_TREE = 0x0b`
- Key data: none.
- Value: `{<8-bit uint depth> <8-bit uint leaf version> <compact size uint scriptlen>
  <bytes script>}*`, the leaves of the tree in depth first search order, in the format
  of `PSBT_OUT_TAP_TREE`.[^own-tree]

[^own-tree]: **Why not `PSBT_OUT_TAP_TREE`?**
    A reader of `PSBT_OUT_TAP_TREE` checks the output key against an internal key and
    the tree. A P2MR output has neither key, so its tree needs a field that never
    implies one.

#### SHRINCS Key Derivation

- Key type: `PSBT_OUT_SHRINCS_DERIVATION = 0x0c`
- Key data: `<48-byte SHRINCS public key>`, a key in a leaf script of the output.
- Value: as for `PSBT_IN_SHRINCS_DERIVATION`.

### Existing fields

P2MR inputs and outputs use the following fields with P2MR leaf hashes, computed as
BIP-341 leaf hashes:

- `PSBT_IN_TAP_SCRIPT_SIG` (`0x14`) for BIP-340 signatures in leaves.
- `PSBT_IN_TAP_BIP32_DERIVATION` (`0x16`) and `PSBT_OUT_TAP_BIP32_DERIVATION` (`0x07`)
  for secp256k1 keys in leaves. Their number of leaf hashes is never zero.
- The MuSig2 fields of BIP-373, as BIP-373 defines them, always with a leaf hash.

`PSBT_IN_TAP_KEY_SIG`, `PSBT_IN_TAP_LEAF_SCRIPT`, `PSBT_IN_TAP_INTERNAL_KEY`,
`PSBT_IN_TAP_MERKLE_ROOT`, `PSBT_OUT_TAP_INTERNAL_KEY` and `PSBT_OUT_TAP_TREE` MUST NOT
be set on a P2MR input or output.[^no-taproot]

[^no-taproot]: **Why reuse some Taproot fields and not others?**
    A leaf hash, a BIP-340 signature and a BIP-373 key do not depend on the output
    type. A control block, an internal key and a tree root do: each Taproot field that
    holds one describes a key path that P2MR outputs lack.

### Signing

A signature in a P2MR leaf signs the message of BIP-342, as BIP-360 requires:
$hash_{TapSighash}$(0x00 || SigMsg($hash\_type$, 1) || $ext$), where $ext$ is
$tapleaf\_hash$ || $key\_version$ || $codesep\_pos$.

- For a BIP-340 signature, $key\_version$ is `0x00`.
- For a SHRINCS signature, $key\_version$ is `0x03`, and the signature is
  shrincs_sign($msg$, $sk$, ctx = "bitcoin/tapscript"), as `OP_CHECKSHRINCS` verifies
  it.

`PSBT_IN_SIGHASH_TYPE` applies to both as it does to Taproot inputs.

A signer holds the SHRINCS key of a `PSBT_IN_SHRINCS_DERIVATION` entry when the
fingerprint is its own and the key it derives at the path equals the key
data.[^rederive] It checks the entries under its own fingerprint of a change output's
`PSBT_OUT_SHRINCS_DERIVATION` the same way. A signer can only check its own keys: it
uses an entry under another fingerprint as given.[^foreign]

[^rederive]: **Why derive the key again?**
    The descriptor does not carry SHRINCS keys, so the key data comes from the
    coordinator. Only the signer's own derivation ties it to the seed.

[^foreign]: **Why use another signer's keys as given?**
    Every SHRINCS leaf also requires a secp256k1 or `musig()` signature, so a
    substituted cosigner key cannot spend; it can only disable that leaf.

A signer produces a SHRINCS signature for each leaf that `PSBT_IN_SHRINCS_DERIVATION`
lists for its key. A coordinator SHOULD list, per SHRINCS key, only the leaf it
spends.[^one-leaf]

[^one-leaf]: **Why only the leaf spent?**
    Each stateful SHRINCS signature uses a state of its key, and each signature is up
    to 5778 bytes. A signature for a leaf the transaction does not spend wastes both.

### Finalizing

The final witness of a P2MR input is the satisfaction of one leaf, then its script,
then its control block from `PSBT_IN_P2MR_LEAF_SCRIPT`.

## Rationale

See footnotes throughout the specification for design rationale.

## Backward Compatibility

This BIP defines new fields and changes no existing one. A PSBT parser ignores fields of
unknown types, so a P2MR input stays opaque to software that does not implement this
BIP.

## Test Vectors

### Signature messages

Each vector signs for a leaf of script `51` and leaf version `0xc0`, whose leaf hash is
`a85b2107f791b26a84e7586c28cec7cb61202ed3d01944d832500f363782d675`, with
$codesep\_pos$ = `0xffffffff`, in the transaction:

```
020000000201010101010101010101010101010101010101010101010101010101010101010000000000fdffffff02020202020202020202020202020202020202020202020202020202020202020100000000ffffffff02f0490200000000001600140707070707070707070707070707070707070707e022020000000000225220090909090909090909090909090909090909090909090909090909090909090900000000
```

Its inputs spend, in order, the outputs:

```
a0860100000000002252200909090909090909090909090909090909090909090909090909090909090909
400d0300000000002252200909090909090909090909090909090909090909090909090909090909090909
```

| Input | Annex  | Hash type | $key\_version$ | Signature message hash                                             |
|-------|--------|-----------|----------------|--------------------------------------------------------------------|
| 1     | none   | `0x00`    | `0x00`         | `49fee82ba73dffd151d0daa3db20baafe49165c32fbb89daf01c935d18eb3a70` |
| 1     | none   | `0x00`    | `0x03`         | `3e73a3be1ca5fd5d998a806c61f2bdffffd8da449de8237940d29129016ca6da` |
| 0     | none   | `0x81`    | `0x03`         | `153e8456af871e1d68aa5336680960fb1a4965773e92b6a40cc422051a797cdd` |
| 1     | `5001` | `0x03`    | `0x03`         | `1b58d9ef5bbf2ec842216794b259ce336f2a278e61107bd1acd98ade0f65b371` |

### Fields

Key data and values are in hex, without their length prefixes. $x^n$ is the byte $x$
repeated $n$ times.

- `PSBT_IN_P2MR_LEAF_SCRIPT`, the leaf `5101` at the root: key data `c1`, value
  `5101c0`.
- `PSBT_OUT_P2MR_TREE`, the leaf `5100` at depth 1, `5101` and `5102` at depth 2:
  value `01c002510002c002510202c0025101`.
- `PSBT_IN_SHRINCS_DERIVATION` and `PSBT_OUT_SHRINCS_DERIVATION`, the leaf hashes
  $07^{32}$ and $08^{32}$, fingerprint `deadbeef`, path `m/87'/1'/0'/0/1/5`: key data
  $01^{48}$, value `02` $07^{32}$ $08^{32}$
  `deadbeef570000800100008000000080000000000100000005000000`.
- `PSBT_IN_SHRINCS_SIG`, a signature with $b$ = `fe` and
  `SIGHASH_SINGLE|SIGHASH_ANYONECANPAY`: key data $01^{48}$ $07^{32}$, value `fe`
  $ab^{547}$ `83`.

A parser rejects:

- `PSBT_IN_P2MR_LEAF_SCRIPT` with key data `c1` $01^{32}$ and value `51c2`: the leaf
  versions differ.
- `PSBT_IN_SHRINCS_DERIVATION` or `PSBT_OUT_SHRINCS_DERIVATION` with value
  `00deadbeef570000800100008000000080000000000100000000000000`: no leaf hash.
- `PSBT_IN_SHRINCS_SIG` with value `fe` $ab^{546}$: 547 bytes, neither 548 nor 549 for
  $b$ = `fe`.
- `PSBT_IN_SHRINCS_SIG` with value `ff` $ab^{5776}$ followed by `00`, `04` or `80`: an
  invalid hash type.

## Changelog

* __0.1.0__ (2026-12-12):
    * Initial draft.
