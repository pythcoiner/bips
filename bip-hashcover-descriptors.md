```
  BIP: ?
  Layer: Applications
  Title: Hashcover output script descriptors
  Authors: Pyth <pythcoiner@wizardsardine.com>
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-2-Clause
  Version: 0.1.0
  Requires: 360, 379, 380, 386, 389, 390, mr() descriptors
```

## Introduction

### Abstract

This BIP extends the `mr()` output script descriptor of the
[mr() descriptors BIP](https://github.com/jeanpablojp/bips/blob/mr-descriptors/bip-mr.mediawiki),
for Pay-to-Merkle-Root (P2MR, BIP-360 version 0.13.0) outputs, with SHRINCS key
expressions, the miniscript fragments `shrincs()` and `multi_shrincs()` for the
`OP_CHECKSHRINCS` opcodes of the
[OP_CHECKSHRINCS draft](https://github.com/bitcoin-hashcover/bips/blob/p2mr-checkshrincs/bip-checkshrincs.md),
and `musig()` key expressions in its leaves.

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

P2MR outputs have no key path, and `OP_CHECKSHRINCS` verifies hash-based SHRINCS
signatures in their leaves. Together they let a wallet hold spending paths that survive
a break of secp256k1. The mr() descriptors BIP describes a P2MR output by its tree, and
leaves out keys of post-quantum signature schemes and `musig()`. No descriptor covers
them.

## Specification

In the following sections, `KEY` is a key expression of BIP-380 and BIP-389, `TREE` a
tree expression of BIP-386, and `SKEY` a SHRINCS key expression (see
[SHRINCS key expressions](#shrincs-key-expressions)).

### `mr()`

`mr(TREE)` is the expression of the mr() descriptors BIP. This BIP does not change it:
its output script, its single-leaf trees, its key expressions and its multipath
expansion are those of that BIP. This BIP only adds:

- the fragments of [Miniscript fragments](#miniscript-fragments) to the leaves of
  `TREE`;
- the SHRINCS key expressions, as arguments of these fragments;
- the `musig()` key expression of BIP-390 to the key expressions of `TREE` (see
  [`musig()` in `mr()`](#musig-in-mr)).

A leaf that uses these fragments has leaf version `0xc0`, as every leaf of
`mr()`.[^leaf-version] A tree MAY be a single such leaf, e.g. `mr(shrincs(SKEY))`.

[^leaf-version]: **Why leaf version `0xc0`?**
    The `OP_CHECKSHRINCS` opcodes (`0xd2` to `0xd4`) are tapscript opcodes of leaf
    version `0xc0`, so a SHRINCS check sits in an ordinary leaf beside `OP_CHECKSIG`
    checks. An alternative puts SHRINCS keys in leaves of version `0xc2`, checked by
    `OP_CHECKSIGMUX`. Such a leaf cannot be written in the tree notation of BIP-386,
    which gives no leaf another version, and would need a raw leaf expression.

### `musig()` in `mr()`

BIP-390 is extended: `musig()` MAY be used inside an `mr()` expression as a key
expression, with the restrictions it has inside a `tr()` expression. The first sentence
of the `musig(KEY, KEY, ..., KEY)` section of BIP-390 becomes:

> The `musig(KEY, KEY, ..., KEY)` expression can only be used inside of a `tr()`,
> `rawtr()`, `sp()` or `mr()` expression as a key expression.

This lifts the exclusion of `musig()` in the mr() descriptors BIP, which defers it to
such a change of BIP-390.[^musig]

[^musig]: **Why `musig()` in `mr()`?**
    A P2MR output has no key path, so an aggregate key moves to a leaf, and
    `pk(musig(...))` is the smallest multisig leaf. The aggregate key is an x-only key,
    as under `tr()`. BIP-390 lists the expressions `musig()` may appear in, as it was
    changed for `rawtr()` by bitcoin/bips#2050.

### SHRINCS key expressions

A SHRINCS key expression is one of:

- **Definite**: a key origin `[fingerprint/path]`, followed by 96 hex characters, a
  48-byte SHRINCS public key. For example `[d34db33f/87h/0h/0h/2/0/5]` followed by the
  96 hex characters.
- **Derived**: a key origin `[fingerprint/path]`, followed directly by a derivation
  path written as in BIP-380 without its leading `/`, which MAY be empty, MAY hold one
  BIP-389 multipath step and MAY end with `/*`, which makes it ranged. For example
  `[d34db33f/87h/0h/0h/2]<0;1>/*`. It carries no key bytes.

A derived expression, for a multipath leg and a child index, names the SHRINCS key that
the holder of the seed with that fingerprint derives, per the deterministic SHRINCS key
BIP, at the origin path followed by the written steps. Only the holder of the seed can
derive it.[^no-key-bytes] A wallet resolves the expression with the keys that signer
issued, and produces the script of an index only once it holds the key of every derived
SHRINCS key expression of the descriptor at that index.

A multipath step of a derived expression is a BIP-389 multipath specifier, and expands
as the mr() descriptors BIP expands the others: the tuples of every key expression of
the descriptor, SHRINCS or not, pair by position across leaves, and tuples of different
lengths make the descriptor invalid.

A SHRINCS key expression MUST only appear as an argument of `shrincs()` or
`multi_shrincs()`, and these fragments MUST NOT take any other key
expression.[^key-types]

[^no-key-bytes]: **Why no key bytes?**
    SHRINCS keys have no public derivation, so no public value yields the key of the
    next index. A descriptor would otherwise need one key per index. The origin is what
    a signer needs to derive its key and check it.

[^key-types]: **Why keep key types apart?**
    `OP_CHECKSIG` treats a 48-byte key as an unknown key type, which any non-empty
    signature satisfies, and `OP_CHECKSHRINCS` treats a 32-byte key the same way. Either
    mix makes a leaf spendable by anyone.

### Miniscript fragments

Two fragments are added to Tapscript miniscript (BIP-379). They are valid only in the
leaves of `mr()`.[^only-mr]

- `shrincs(SKEY)`, a SHRINCS signature check: `<SKEY> OP_CHECKSHRINCS`.
- `multi_shrincs(k,SKEY_1,...,SKEY_n)`, `k` of `n` SHRINCS signature checks:
  `<SKEY_1> OP_CHECKSHRINCS <SKEY_2> OP_CHECKSHRINCSADD ... <SKEY_n> OP_CHECKSHRINCSADD
  <k> OP_NUMEQUAL`.

`<SKEY>` is a 48-byte push of the resolved key.

Types and properties, as BIP-379 defines them:

| Fragment                      | Requires        | Type | Properties | Malleability |
|-------------------------------|-----------------|------|------------|--------------|
| `shrincs(SKEY)`               |                 | B    | o; n; d; u | s; e         |
| `multi_shrincs(k,SKEY_1,...)` | 1 &le; k &le; n | B    | d; u       | s; e         |

`shrincs(SKEY)` has the type and properties of `pk(KEY)`, and `multi_shrincs()` those of
`multi_a()`.[^like-pk]

Satisfactions and dissatisfactions:

| Fragment                      | Dissatisfaction   | Satisfaction                            |
|-------------------------------|-------------------|-----------------------------------------|
| `shrincs(SKEY)`               | 0                 | sig                                     |
| `multi_shrincs(k,SKEY_1,...)` | 0 ... 0 (n times) | sig/0 with #(sig) = k and #(sigs/0) = n |

A sig is a SHRINCS signature, with its hash type byte when that is not
`SIGHASH_DEFAULT`, and is marked HASSIG. Its size depends on the signature: 548 to
4,619 bytes for a stateful one, 5,777 bytes for a stateless one, plus the hash type
byte. A satisfaction size bound uses 5,778 bytes, a stateless signature and its hash
type byte.

The `v:` wrapper turns the final opcode into its verify form, as it turns `OP_CHECKSIG`
into `OP_CHECKSIGVERIFY`:

- `v:shrincs(SKEY)` is `<SKEY> OP_CHECKSHRINCSVERIFY`.
- `v:multi_shrincs(k,SKEY_1,...,SKEY_n)` ends with `<k> OP_NUMEQUALVERIFY`.

The keys of one leaf MUST be distinct, as BIP-379 requires. A SHRINCS key expression
MAY appear in several leaves of one descriptor.

[^only-mr]: **Why only in `mr()`?**
    The internal key of a `tr()` output spends it whatever its leaves require, so a
    SHRINCS check there does not survive a break of secp256k1.

[^like-pk]: **Why the properties of `pk()` and `multi_a()`?**
    `OP_CHECKSHRINCS` and `OP_CHECKSHRINCSADD` behave as `OP_CHECKSIG` and
    `OP_CHECKSIGADD` on the stack: they consume one signature, push its result, and
    take the empty vector as a dissatisfaction.

### Examples

With `A`, `B` extended keys with their origins, and `QA`, `QB` derived SHRINCS key
expressions of the same signers:

- `mr({pk(musig(A,B)/<0;1>/*),and_v(v:multi_shrincs(2,QA,QB),pk(musig(A,B)/<2;3>/*))})`:
  a MuSig2 leaf, and a leaf requiring the SHRINCS keys of both signers beside it.
- `mr({pk(A/<0;1>/*),and_v(v:shrincs(QA),pk(A/<2;3>/*))})`: a key, and a key of the
  same signer with its SHRINCS key.
- `mr(and_v(v:shrincs(QA),pk(A/<0;1>/*)))`: a single leaf, a key with its SHRINCS key.

## Rationale

See footnotes throughout the specification for design rationale.

## Backward Compatibility

This BIP defines new key expressions and fragments, and changes no existing descriptor.
It extends the contexts in which BIP-390 `musig()` is allowed to `mr()`, so a descriptor
with `musig()` in an `mr()` leaf, invalid under the mr() descriptors BIP alone, is valid
under this BIP. A parser that implements only the mr() descriptors BIP refuses every
descriptor that uses these extensions.

## Test Vectors

The vectors of the mr() descriptors BIP, at commit `7d8f99e`, hold under this BIP,
except its invalid descriptor with `musig()` in a leaf, which is valid here.

SHRINCS vectors will be added from the reference implementation. Valid descriptors,
followed by their scripts:

- `mr(shrincs(SKEY))`, a definite key in a single leaf: TBD.
- `mr({pk(KEY),and_v(v:shrincs(SKEY),pk(KEY))})`: TBD.
- `mr(multi_shrincs(2,SKEY_1,SKEY_2))`: TBD.
- `mr({pk(musig(KEY,KEY)),and_v(v:multi_shrincs(2,SKEY_1,SKEY_2),pk(musig(KEY,KEY)))})`:
  TBD.
- A derived SHRINCS key with a multipath step, paired with the tuple of a `KEY` in the
  same and in another leaf, with the resolved keys of indices 0 to 2: TBD.

Invalid descriptors:

- `shrincs()` with a 32-byte key: TBD.
- `pk()` with a SHRINCS key: TBD.
- `multi_shrincs()` with `k` above `n`, or `k` of 0: TBD.
- `shrincs()` in a `tr()` tree: TBD.
- A definite or derived SHRINCS key without key origin: TBD.
- A derived SHRINCS key with a multipath step whose length differs from the tuple of
  another key expression: TBD.
- The same SHRINCS key twice in one leaf: TBD.

## Changelog

* __0.1.0__ (2026-12-12):
    * Initial draft.
