# Registry and deposit fixture reference

The operator-fork source is `frisitano/system-contracts` at reviewed revision
`08b6bd57e179036757341c9685ce4def84101514`, based on
`ad67519a33ab16eb4e91bfd083adeb6557ec5ae2`. The links below identify exact files.
Before remote publication, resolve the same revision and paths in the operator's
local runtime repository. The fixture uses chain ID 1, receiver addresses
`0x0000000000000000000000000000000000008395` for the registry and
`0x0000000000000000000000000000000000008394` for deposit, and 32 admissions
per funding type. These settings are for fixtures only.

| Bytecode artifact | Decoded size | SHA-256 of decoded bytes |
| --- | ---: | --- |
| [Registry runtime](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/bytecode/registry.hex) | 191 | `6ef0d8bff59875a6983eed5a9c416af6eff94a96ab1ce0e721581bfdb505a9b5` |
| [Registry initcode](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/bytecode/registry_initcode.hex) | 208 | `2fef10d5cd921909db8b543928fcafd532f65b18fb907181812baedd23a4e32b` |
| [Deposit runtime](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/bytecode/credential_deposit.hex) | 1,878 | `0d1373dbc88948400b3c08e219891e52ade88b3e5967a5e8c675e4741bffd182` |
| [Deposit initcode](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/bytecode/credential_deposit_initcode.hex) | 1,900 | `2dda51068e2228f74fdf37a8233f47d3d6f461a5992c68b0bab43a62adebb7f4` |

GEAS v0.3.3 at `b2e2b0003c01765e5a9bd68d992dddfc2067d0b0` assembled the
[registry runtime](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/registry/main.eas)
and [constructor](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/registry/ctor.eas),
and the
[deposit runtime and verifier adapter](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/credential_deposit/main.eas)
and [constructor](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/credential_deposit/ctor.eas).
The fixture repository also owns the
[semantic reference and receipt extraction](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/src/system_contracts/drafts/validators/credential_deposit.py)
and [shared vectors](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/credential_deposit_vectors.json).
The vector file's SHA-256 is
`642cbfdb2ebf6dd964cb11f7db67b2d93f2e89df75774e78c41f375e42be9b2e`.

The
[source manifest](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/tests/fixtures/credential_runtime_sources.json)
identifies the exact verifier, signer and released registration vectors. The
[build and replay instructions](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/README.md)
describe `just check`, `just evm-check` and the
[Hegota EELS replay](https://github.com/frisitano/system-contracts/blob/08b6bd57e179036757341c9685ce4def84101514/evm/replay_hegota.py)
used for both EIP tables. Fixture conformance covers contract execution and
receipt derivation. The Engine, CL, and Izar fork rules require separate
client integration and signed-block tests.

## Canonical validator public key

Use the 40-byte encoding of the 20-byte public seed followed by the 20-byte Merkle root.
The [leanXMSS system contract ABI](https://github.com/ethereum/lean-xmss-specs/blob/1ae569807d1783f778be35db40db5a3456584216/evm/README.md)
and [verifier implementation](https://github.com/ethereum/lean-xmss-specs/blob/1ae569807d1783f778be35db40db5a3456584216/evm/asm/main.eas)
specify this byte order and the `0xde8f50a1` selector. The accepted deposit
runtime and EL coverage already use these key bytes. This source reference
establishes the serialization and does not change the accepted runtime or
fixture verifier pin.


## Forward codec and retired deposit draft

The reviewed forward runtime revision
`7ed7aa3cba709155bf40881e3e4bfe466f2df885` follows the builder candidate
`2911559a0221adbed1fe37c721d7aeed4e3466bf` on cumulative base
`ad67519a33ab16eb4e91bfd083adeb6557ec5ae2`. Its
[`XmssPubkey` codec](https://github.com/frisitano/system-contracts/blob/7ed7aa3cba709155bf40881e3e4bfe466f2df885/src/system_contracts/drafts/leanxmss/spec.py#L43)
uses plain `encode` and `decode` for `P20 || root20`. The public seed is
first and the Merkle root second. There is no alternate field ordering.
The deprecated `pq_deposit` module, its dedicated fixture and its tests
are retired from this branch.

Pinned registration and exit packets retain their explicitly named original
fields, signing preimages and queue bytes. Their handlers construct the
canonical key from those fields. The historical verifier ABI still carries
the root and parameter separately. Use the original Git revisions for
historical fixtures, measurements and replay comparisons.

The runtime review recorded 312 passing locked tests, four byte-exact GEAS reassemblies,
unchanged retained bytecode and funding and event vectors, and a byte-identical
Hegota replay compared with `2911559a`. This is forward candidate evidence.
The accepted runtime pin and all historical references retain their revisions.

## Preregistration event candidate

Independent review covered GEAS revision
`5b8a5725ed43e9e2383bd41734bdd77ecf98f590` on cumulative base
`ad67519a33ab16eb4e91bfd083adeb6557ec5ae2`. Its immediate comparison is
the pre-event candidate `6b7ff7e9d41b7318533bc3467366742689f221ce`. The
accepted fixture remains `08b6bd57e179036757341c9685ce4def84101514`.

The [event vector](https://github.com/frisitano/system-contracts/blob/5b8a5725ed43e9e2383bd41734bdd77ecf98f590/tests/fixtures/deposit_preregistration_events.json)
is available at the exact revision in the local runtime repository.
Its SHA-256 is
`58ed64e3b75277eaf36a1d9b7e294f07a8aa98047608e764de6607ad8f6c96d0`.
The fixture emitter is `0x0000000000000000000000000000000000008394`.
The Hegota message replay matched the three topics and 192-byte ABI data,
and read back the exact pending commitment after a successful registry write.
Revoking the writer caused the call to revert with no event and a zero
registry word. The funding extractor ignored the event, and both funding
counters stayed unchanged.

The candidate passed exact GEAS reassembly and 317 tests. The deposit runtime
and initcode are 1,806 and 1,828 bytes, each 94 bytes larger than the immediate
pre-event candidate. The registry, verifier and funding vectors are unchanged
by this delta. In the Hegota replay, successful preregistration used 47,178
execution gas, up 3,102 gas and 20 opcodes from the pre-event candidate's
44,076 execution gas. Net state gas (97,920), intrinsic gas (52,968) and
calldata floor (167,640) were unchanged in this comparison.

An illustrative RLP receipt comparison at fixed cumulative gas used the
actual replayed log. Including it changed the receipt hash and bloom compared
with the successful no-log control. The failed-write control contained no
log. This comparison covers message execution and receipt encoding. It does
not measure a signed-block receipt root or client import result.


## PQ builder deposit candidate

Independent review covered the same-contract builder entry at
`2911559a0221adbed1fe37c721d7aeed4e3466bf` over the preregistration-event
candidate `5b8a5725ed43e9e2383bd41734bdd77ecf98f590`, with cumulative base
`ad67519a33ab16eb4e91bfd083adeb6557ec5ae2`. The [builder vectors](https://github.com/frisitano/system-contracts/blob/2911559a0221adbed1fe37c721d7aeed4e3466bf/tests/fixtures/builder_deposit_vectors.json)
are available at the exact local runtime revision. Their SHA-256 is
`ec7b5edcd01c8ab53c8b29781182cad99e824a8f9de095086c9335a7be0ac825`.

At fixture address `0x8394`, operation `0x09` accepts exactly 2,333 bytes
including the tag, canonical key, nonzero 20-byte controller, little-endian
8-byte amount and 2,264-byte proof. The caller pays the exact positive
principal. The builder proof purpose binds the key and controller to the chain
and deposit contract. The funder chooses the amount. Admission requires
a zero registry word in the builder occupancy application domain. The
checked write sets it to one before emitting an anonymous log with tag
`0x02` and the 68-byte key, controller and amount record. The independent
cap of four uses slot 3, which the existing reset and combined enable clear.

Both roles use the existing Hegota verifier at
`0x0435cdb9d078c10dd7bf49838f916c1a260c8483` with the padded 2,596-byte
frame. The validator funding and preregistration event vectors are unchanged.
Exact GEAS reassembly, 319 checks and Hegota message replay passed. The
candidate runtime and initcode are 2,412 and 2,434 bytes. The first builder
deposit used 57,399 execution gas, 195,840 separately accounted state gas
and 4,822 opcodes.

The contract emits a receipt tag. The proposed outer request type `0x0b`,
SSZ index 13 and width-14 projections belong to the downstream fixture
proposal. The evidence covers offline message execution. Signed-block
qualification and the EIP-8282 funding cutover remain open. This candidate
has no builder preregistration or top-up and does not change the accepted
`08b6bd57` runtime pin.
