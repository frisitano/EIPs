---
title: System Registry
description: A system-administered registry of 32-byte values with explicit writer grants
status: Draft
type: Standards Track
category: Core
created: 2026-12-24
---

## Abstract

The System Registry maps 32-byte keys to 32-byte values. Anyone can read it. The system caller grants write access to designated system contracts, such as a validator deposit contract.

This working draft awaits an EIP number, confirmed standalone authorship, a discussion link, and deployment parameters.

## Motivation

System contracts can keep shared state in the registry across runtime upgrades. [EIP-8394](./eip-8394.md) uses it to preserve validator public-key registrations when replacing the deposit contract.

## Specification

### Interface

The Solidity interface shows the three entry points. The calldata rules below
define the exact dispatch and validation in the pinned GEAS runtime.

```solidity
interface ISystemRegistry {
    function getValue(bytes32 key) external view returns (bytes32 value);
    function setValue(bytes32 key, bytes32 value) external;
    function setAuthority(address writer, bool enabled) external;
}
```

Calls follow the static Solidity ABI.

| Signature | Selector | Calldata bytes | Output | Description |
| --- | --- | --- | --- | --- |
| `getValue(bytes32)` | `0x69843940` | 36 | One word | Read a value |
| `setValue(bytes32,bytes32)` | `0x15459db9` | 68 | Empty | Write a value as an authorized caller |
| `setAuthority(address,bool)` | `0xb5f0d35c` | 68 | Empty | Grant or revoke write access as the system caller |

Require zero value and an exact selector and length. For `setAuthority`, require a zero-extended address and a boolean word of zero or one. Interface and permission failures revert with empty data. Calls emit no logs.

### Storage and access

| Constant | Value | Purpose |
| --- | --- | --- |
| `VALUE_DOMAIN` | 32 zero bytes | Value slot suffix |
| `AUTHORITY_DOMAIN` | 31 zero bytes followed by `0x01` | Writer authority slot suffix |
| `SYSTEM_ADDRESS` | `0xfffffffffffffffffffffffffffffffffffffffe` | [EIP-7002](./eip-7002.md) system caller |

The following Solidity fragment shows storage and authorization after the
Interface section's calldata checks. The pinned GEAS runtime defines the
executable dispatch and validation. Both mappings hash two complete words.

```solidity
// First two storage declarations in the illustrative layout.
mapping(bytes32 => bytes32) internal values;       // slot 0
mapping(address => uint256) internal writeAccess;   // slot 1, word 0 or 1
address constant SYSTEM_ADDRESS = 0xffffFFFfFFffffffffffffffFfFFFfffFFFfFFfE;

function valueSlot(bytes32 key) internal pure returns (bytes32) {
    uint256 domain;
    assembly { domain := values.slot }
    return keccak256(abi.encode(key, domain));
}

function authoritySlot(address writer) internal pure returns (bytes32) {
    uint256 domain;
    assembly { domain := writeAccess.slot }
    return keccak256(abi.encode(writer, domain));
}

function readValue(bytes32 key) internal view returns (bytes32 value) {
    bytes32 slot = valueSlot(key);
    assembly {
        value := sload(slot)
    }
}

function writeValue(bytes32 key, bytes32 value) internal {
    bytes32 grantSlot = authoritySlot(msg.sender);
    bytes32 slot = valueSlot(key);
    assembly {
        if iszero(eq(sload(grantSlot), 1)) { revert(0, 0) }
        sstore(slot, value)
    }
}

function writeAuthority(address writer, bool enabled) internal {
    if (msg.sender != SYSTEM_ADDRESS) {
        assembly { revert(0, 0) }
    }
    bytes32 slot = authoritySlot(writer);
    uint256 grant = enabled ? 1 : 0;
    assembly {
        sstore(slot, grant)
    }
}
```

`abi.encode` zero-extends the writer address to 32 bytes. Each slot is
`keccak256(key32 || domain32)`, where `key32` is the application key or
the zero-extended writer address. Only an authority word equal to one
permits a value write.

All keys are valid. An unset value reads zero, and writing zero clears it. Both setters perform a storage write even when the word is unchanged, so they fail in a static context. The system caller needs an explicit grant to write values and may revoke that grant without losing administration. Every enabled writer can change any key.

The 32-byte suffixes retain the accepted fixture's two-word EVM hash input. The consensus layer uses domains for a different encoding. Shortening these suffixes would change existing slot addresses and require a migration. [Consensus domain computation](https://github.com/ethereum/consensus-specs/blob/b0ed6f5e2ab2394043b97d2c45f70fc1d4f79dc5/specs/phase0/beacon-chain.md#compute_domain).

### Fork transition

The activating fork pins the registry address, runtime bytecode and initial
grants. Install the registry with zero value and empty storage. Before enabling
any registry system calls, verify that the runtime bytecode at the pinned
address matches the fork's pin. A mismatch invalidates activation. The pinned
code must remain at that address until an explicit fork migration.

Ordinary registry calls rely on this deployment invariant. Callers still check
success and the exact output size (32 bytes for reads and zero for writes and
grants). A failed required fork call invalidates the block and rolls back the
transition.

![Registry-only coverage begins at H*/Bogota. The next fork installs the inhibited deposit at I* and opens funding at I*+1.](../assets/eip-8394/fork-handoff.svg)

- **H*/Bogota.** Coverage starts at the first [EIP-8483](./eip-8483.md) dequeue. Grant
  `SYSTEM_ADDRESS` write access. Mark every forwarded validator and builder PQ key
  spent with word one under its own application domain. Validator consolidations
  supply no PQ key. Forward the original FIFO records unchanged. The deposit
  account is absent.
- **I*.** Install the new deposit system contract inhibited before transactions.
  Stop legacy deposit extraction and both PQ registration dequeues. Use the
  recorded spend entries without EL reconciliation or backfill. Revoke the
  temporary SYSTEM grant unless still needed, grant the deposit address write
  access, and enable at end-I*. Admission starts at I*+1.

The [EIP-8394 fork transition](./eip-8394.md#fork-transition) defines the role
keys, history assumptions, parent checks and rollback. The role domains are
application inputs. The registry uses the same slot derivation for all callers.

#### Replacing a writer

Preserve the registry account and its values. When a writer address changes,
disable its old write path, revoke its grant and grant the new address before
opening it to writes. For code changes at the same address, review the new code
before it accepts writes because the grant follows the address. Replacing the
registry itself requires an explicit fork migration that preserves its state.

## Rationale

Explicit immediate-caller permissions let multiple protocol contracts share persistent state and let the fork revoke a retired writer. Domain-separated derivation inputs distinguish value entries from authority entries. The functional map model assumes distinct derived slots for the entries in use. It makes no claim of injectivity across all possible inputs.

## Backwards Compatibility

The fork must specify the deployment address and account prestate and establish the grants required by consumers. Replacing a consumer does not require reinstalling this registry.

## Test Cases

Exercise zero and maximum keys, unrestricted reads, exact dispatch and length checks, nonzero value, and invalid address and boolean words. Cover independent keys, multiple writers, same-value writes, clear-to-zero, revocation and regrant, system self-revocation, and static calls to each setter. Check that successful calls change only the selected entry and failed calls roll back. Rehearse grant transfer with a live consumer and compare returned words and storage against the shared runtime vectors.

## Reference Implementation

The [reviewed fixture reference](../assets/registry-deposit/runtime-reference.md)
pins the GEAS runtime and constructor sources, the 191-byte runtime and the
208-byte initcode at revision `08b6bd57e179036757341c9685ce4def84101514`.

Selected EELS message-execution measurements use the [pinned Hegota release](https://github.com/ethereum/execution-specs/commit/370d8cba2b165287e5c99c9828ece9e869358d5a). The checked system grant has no transaction intrinsic charge. Warm rows use an access list. The table reports execution and net state gas separately. Intrinsic gas and calldata floor come from the transaction calculator before receipt settlement. These fixture results do not set protocol gas budgets.

| Fixture path | Opcodes | Execution gas | Net state gas | Intrinsic gas | Calldata floor |
| --- | ---: | ---: | ---: | ---: | ---: |
| Create registry | 10 | 103 | 475,830 | 27,318 | 37,312 |
| Grant writer (system) | 58 | 12,361 | 97,920 | — | — |
| Read zero, cold | 35 | 2,254 | 0 | 15,192 | 17,304 |
| Read nonzero, cold | 35 | 2,254 | 0 | 15,192 | 17,304 |
| Read zero, warm slot | 35 | 254 | 0 | 23,420 | 20,632 |
| Read nonzero, warm slot | 35 | 254 | 0 | 23,420 | 20,632 |
| Write zero to nonzero, cold | 52 | 14,454 | 97,920 | 15,332 | 19,352 |
| Replace nonzero, cold | 52 | 14,454 | 0 | 15,332 | 19,352 |
| Same-value write, warm slots | 52 | 454 | 0 | 27,608 | 24,728 |
| Clear nonzero to zero, cold | 52 | 14,454 | 0 | 15,320 | 19,352 |

## Security Considerations

A grant trusts every reachable call path of the writer with all registry values. Applications must coordinate their keys and grant only the reviewed code required for the approved operation. Authority follows the immediate caller's address, so code changes at that address require renewed review of its write paths.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
