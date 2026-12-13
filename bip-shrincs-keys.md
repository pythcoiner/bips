```
  BIP: ?
  Layer: Applications
  Title: Deterministic SHRINCS keys
  Authors: Pyth <pythcoiner@wizardsardine.com>
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-2-Clause
  Version: 0.1.0
  Requires: 32, 39
```

## Introduction

### Abstract

This BIP defines how a wallet derives
[SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) (version 0.2.0)
key pairs from a BIP-32 seed, along BIP-32-shaped paths, using only HMAC-SHA512. No step
goes through secp256k1.

### Copyright

This BIP is licensed under the BSD 2-Clause License.  
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the above copyright notice and this permission notice appear
in all copies.

### Motivation

SHRINCS keys protect coins against a break of the elliptic curve discrete logarithm
problem (ECDLP) on secp256k1. A wallet needs many of them, one per address, and a user
restoring a seed must get the same keys back. SHRINCS key generation takes a 48-byte
random seed and defines no derivation. A wallet that derived these seeds from BIP-32
nodes would let an ECDLP break, which reveals BIP-32 private keys, reveal its SHRINCS
keys too.

## Specification

Notation:

- HMAC-SHA512(Key, Data) is HMAC with SHA-512 (RFC 2104).
- ser32($i$) is the 4-byte big-endian encoding of a 32-bit unsigned integer $i$, as in
  BIP-32.
- $I_L$ and $I_R$ are the first and last 32 bytes of a 64-byte $I$.
- shrincs_keygen and shrincs_sign are the SHRINCS key generation and signing
  algorithms.

### Root

- Let $S$ be the BIP-32 seed. For a BIP-39 mnemonic, it is the 64-byte BIP-39 seed,
  passphrase included.
- Let $I$ = HMAC-SHA512(Key = "Bitcoin SHRINCS seed", Data = $S$).
- The root node is $(k_m, c_m)$ = $(I_L, I_R)$.[^root]

[^root]: **Why a root of its own?**
    Every BIP-32 secret follows from HMAC-SHA512(Key = "Bitcoin seed", Data = $S$),
    and an ECDLP break reveals the private key of any public key the attacker sees and,
    through an xpub's chain code, those of its unhardened children. HMAC-SHA512 under
    another key shares nothing with these values and an ECDLP break does not invert
    it, so no BIP-32 key, private or public, leads to $(k_m, c_m)$.

### Child derivation

- Let $(k, c)$ be a parent node and $i$ an index, $0 \le i < 2^{32}$.
- Let $I$ = HMAC-SHA512(Key = $c$, Data = 0x00 || $k$ || ser32($i$)).
- The child node $i$ is $(I_L, I_R)$.

Every index uses this formula.[^hash-only] Paths are written as in BIP-32: $i$' or $i$h
is the index $i + 2^{31}$, and `m` is the root node. The node at a path is the root's
descendant along its indices. Hardened and unhardened indices differ only in value.

[^hash-only]: **Why hash-only children?**
    A BIP-32 child adds $I_L$ to the parent private key modulo the curve order, and an
    unhardened child hashes the parent public key: both tie the child to secp256k1.
    Here a child is the HMAC output itself, so a device needs only HMAC-SHA512 and no
    node relates to a curve point. SHRINCS keys have no public derivation, so unhardened
    indices bring nothing a hardened one would not; they are kept as labels only.

### Key generation

- Let $(k, c)$ be the node at path $P$.
- Let $I$ = HMAC-SHA512(Key = $c$, Data = 0x01 || $k$).[^prefix]
- Let $seed$ be the first 48 bytes of $I$. SHRINCS splits it into
  $sk\_seed$ = $seed$[0:16], $sk\_prf$ = $seed$[16:32] and $pk\_seed$ = $seed$[32:48].
- Let $(sk, pk)$ = shrincs_keygen($seed$, 0x00 || 0xff), the unbalanced FXMSS tree
  (UXMSS) of depth 255.[^structure]

$pk$ is the 48-byte SHRINCS public key at path $P$, and $sk$ its secret key. A signature
with $sk$ in a P2MR leaf is shrincs_sign($msg$, $sk$, ctx = "bitcoin/tapscript"), as
`OP_CHECKSHRINCS` of the
[OP_CHECKSHRINCS draft](https://github.com/bitcoin-hashcover/bips/blob/p2mr-checkshrincs/bip-checkshrincs.md)
verifies it.

[^prefix]: **Why the 0x01 prefix?**
    Child derivation prefixes its data with 0x00. The distinct prefix keeps the key
    generation seed of a node apart from the nodes of its children.

[^structure]: **Why a fixed tree structure?**
    The public key depends on the FXMSS structure. Descriptors and PSBTs carry a path,
    not a structure, so a signer must rebuild the key from the seed and the path alone.
    UXMSS at depth 255 is the SHRINCS recommendation: its first signatures are the
    smallest, and a key that serves one address signs few times.

### Fingerprint

The fingerprint of a SHRINCS key's origin is the BIP-32 master key fingerprint of the
same seed $S$.[^fingerprint]

[^fingerprint]: **Why the BIP-32 fingerprint?**
    A device recognises its own keys by fingerprint. With the BIP-32 one, a SHRINCS key
    and the secp256k1 keys of the same seed name the same device. The fingerprint is a
    hash of the master public key, so it reveals nothing about $S$.

### Paths

This BIP does not restrict paths. A wallet that pairs a SHRINCS key with a signer's
secp256k1 account key SHOULD use that key's origin path followed by two steps, the leg
and the index, e.g. `m/87'/0'/0'/2/0/5` for index 5 of leg 0 beside the key
`[fp/87'/0'/0'/2]xpub`.[^paths]

[^paths]: **Why reuse the account key's path?**
    A device already displays and checks that path. The SHRINCS key of an address then
    sits under the same labels as the secp256k1 keys of that signer.

### Signing state

A signer that derives a key again, from a restored seed or on another device, does not
know which FXMSS leaves were used. It MUST NOT produce a stateful SHRINCS signature with
that key unless it knows which leaves are unused, and signs with the stateless path
otherwise.[^state] A signer MUST NOT restore the record of used leaves from a backup. It
MAY move that record to another signer only by a transfer that leaves the source without
it.[^transfer]

[^state]: **Why does derivation affect state?**
    Two signatures from one FXMSS leaf break the one-time signature. A deterministic key
    exists in every copy of the seed, while the record of its used leaves exists only on
    the device that signed.

[^transfer]: **Why no backup of the record?**
    A restored record misses the leaves used after the backup was taken, and a copied
    one lets two signers use the same leaf. A transfer that removes the source's copy
    keeps a single signer that knows every used leaf.

## Rationale

See footnotes throughout the specification for design rationale.

## Backward Compatibility

This BIP defines a new derivation and changes no existing one.

## Test Vectors

The vectors below use the BIP-39 mnemonic `abandon abandon abandon abandon abandon
abandon abandon abandon abandon abandon abandon about` with an empty passphrase, so $S$
is:

```
5eb00bbddcf069084889a8ab9155568165f5c453ccb85e70811aaed6f6da5fc19a5ac40b389cd370d086206dec8aa6c43daea6690f20ad3d8d48b2d2ce9e38e4
```

Each vector gives the node $(k, c)$ at a path and its key generation $seed$.

```
path: m
k:    de83f352512e7070f8d705021cd7d472796321a5164822cf0ddb0b2c1fd43a0f
c:    9b70ccf0e650efbedf0573c703b5a97bd2f21403c114b2e74ffd638a1591ada0
seed: 560d229f5a3a5095e7d44b72a032d7bd807e758f65e3e0b91d9df6f33530bd2ff284d47aa7621d0af5b7afd3e23265c9

path: m/87'/0'/0'/0/0/0
k:    a4dc95bdfed43115c9f8aee839a4e0d10d3e6c09bc5505c4544654f7dc32ee70
c:    44ceda2c1cc9fe30bb4676e27e1144abfe09799d2885921273ac19f6de88c948
seed: 40e3fc1d801491d596e23106ac3f0577b236f4eebcc4c702b97eb5d0c75627cff851c38e72ea0ef4132d048ef5e4289a

path: m/87'/0'/0'/0/0/1
k:    a0c7b1b6f55328528a9cf24dc2074a248258b3a59f1fa052dda45f3ba05f29a6
c:    cbeac66c216d96ae40e6b1432adbf095fe11e3f2ed75de4b88e0efb08fe0c89d
seed: 36e94e6a913db05ec51b0ba40b1f70762eb6c6966195f9e758d79ed07445e9f212e186e6990fd1fa66930082159ad731

path: m/87'/0'/0'/0/1/0
k:    374a2e53f1a75a8026a70cb03f71562acc1ac58cd20d2f1fcbf97f19a92fefcd
c:    f7539254d061b805cd58d00fe853973dbf4b9907c1b57d544706b1cf17d792b8
seed: 6bfd61afdc7b72867caeb6bda523f46db6019db6dc6f1fcd2e8c0804efed87c2abc30f1f4a41a36bf411ea83ce998fd6

path: m/87'/0'/0'/7/0/0
k:    c2d987eaf86bc29a880a2e7de01931485591b685a9742c8be0bd07803b0b2b20
c:    7d134edf9351cb3a8037171c81001bcc804075dae6cb039e244cf3a447f2e5b5
seed: 763f303fa13b12548228ba70603ac7eb506e7c0d9abefbae539d2decac5969a049faa65a1dcb33c54043dd8d6b0bc57e

path: m/87'/1'/0'/0/0/0
k:    cb386d7a9f17e971f4811e4f81b7a33783b204392a99635d6c0ee5e55913a8ba
c:    c0ba79c5f70976f5b1f3fdb75c958604f703610db0fb76aeb5b00383cfe32484
seed: baaca38b3a8942811e0b4f9cbb6a53d191367393ef34d8737f9a9242de5f38f9e3a78f203efc077e41d9389e81cbdb48

path: m/87'/0'/0'/0'/0'/0'
k:    48e9c98b735ba36b9c30fcfd5c91dff1bf481991fc59083870fcc83fab5fb8bb
c:    5216c0f6215ff683712e6e723a19219e79daa9702ca743492be0b801f05dc1a8
seed: bd56a331f49586b9db6ee0eb9a5838d76aba00ef9058e214651b2e6cd8ca1d954e744c3f2f027bce93fae6281d80a4c0
```

## Changelog

* __0.1.0__ (2026-12-12):
    * Initial draft.
