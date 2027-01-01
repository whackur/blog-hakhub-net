---
title: "Ethereum's Frames Proposal for Post-Quantum Accounts"
meta_title: ""
description: "How EIP-8141 would let users keep their Ethereum address while switching to a post-quantum key, and where Keystore and permit support stand."
date: 2027-01-01T00:34:12Z
lastmod: 2027-01-01T00:34:12Z
image: "/images/posts/vitalik-frames-pqai-safe-accounts/cover.webp"
categories: ["Blockchain"]
tags: ["ethereum", "account-abstraction", "post-quantum-cryptography", "eip-8141"]
author: "whackur"
translationKey: "vitalik-frames-pqai-safe-accounts"
draft: false
---

Under EIP-8141 (Frames), users could switch an existing externally owned account (EOA) to a post-quantum key while keeping its address. The wallet would put signatures from the old Elliptic Curve Digital Signature Algorithm (ECDSA) key and the new leanSPHINCS key into one transaction, after which the new key would control the account on that chain.

As of January 1, 2027 (UTC), Frames is a draft awaiting mainnet activation. The merged draft stores the key on the account itself, while open PR #13025 contains the shared Keystore, ERC-1271 support for default accounts, and relayer-submitted vouches that Vitalik Buterin described on December 30, 2026 (UTC). Those changes are still under review, and the activation date remains open. [Buterin's thread](https://x.com/VitalikButerin/status/2138304053960679587) · [Pinned EIP-8141 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

## What frames do inside a transaction

A frame transaction contains an ordered series of calls. In the account design Buterin calls PQAI-safe, a designated verifier checks the signature. The account then uses that result to decide whether to authorize the transaction. [Frames overview](https://x.com/VitalikButerin/status/2138304057341317439) · [EIP-8141 specification](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#frame-transaction)

| Frame | Job |
| --- | --- |
| `PROOF` | Checks a proof such as a signature in an isolated context and makes the verified claim available. |
| `VERIFY` | Checks claims or other conditions and grants authority to execute as the account or to pay fees. |
| `DEFAULT` | Makes a call in the Ethereum Virtual Machine (EVM) without acting as the account. It can deploy an account. |
| `SENDER` | Makes a transfer or contract call as the authorized account. |

## Default accounts and customization

The protocol defines the code for the default account. In the merged draft, the reserved address `DEFAULT_ACCOUNT` holds no code. Clients run the default behavior when they process the frame. Once delegated to that code, the account authorizes transactions using its registered verifier and key. It can rotate its key or delegate to wallet code later. Buterin describes authentication and execution as choices you can make independently. You could keep leanSPHINCS authentication and use a custom wallet for execution, or keep the default execution code and choose a custom verifier. Transaction structure is another choice. That is where batching and fee sponsorship fit. [Default account specification](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#default-code) · [Authentication and execution choices](https://x.com/VitalikButerin/status/2138304067311227154)

![The account design splits authentication between leanSPHINCS and EVM verifiers, and execution between default code and custom wallet code.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-default-account.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304053960679587)

## Upgrading an existing EOA in place

In the thread, the first transaction has two `PROOF` frames, one for the old ECDSA signature and one for the new leanSPHINCS signature. A `VERIFY` frame approves the transaction based on the old key's claim. The calls that follow register the new key in Keystore and write `0xef0101 || DEFAULT_ACCOUNT` to the account's code. The merged draft's example makes both writes with `set-key` in one `SENDER` frame. It records the delegation marker and stores the verifier and public key in the account's own `KEY_SLOT`. A subsequent default transaction uses one frame each for proof of the new key, approval, and execution. [Upgrade in the thread](https://x.com/VitalikButerin/status/2138304061967667611) · [Upgrade in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#example-1d-moving-an-account-without-code-to-a-post-quantum-key)

![The upgrade transaction carries both signatures, registers the new key in Keystore under the thread's design, and writes the delegation marker. The next transaction uses only the new key.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-eoa-upgrade.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304061967667611)

On December 4, 2026 (UTC), Buterin cited `SETCODEFROM` as one way to set the account's code. He expected most users to wait for a compatible wallet and switch then. The two designs discussed here use the EIP-7851 delegation marker. [Earlier migration outline](https://x.com/VitalikButerin/status/2128671226604495203) · [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)

In a reply on December 22, 2026 (UTC), Buterin said upgrading fully disables the old key. The specification removes **the key's protocol authority on the chain where the upgrade happened**. The key loses the ability to send other transaction types or sign EIP-7702 authorizations on that chain. It retains authority over the same address on other chains where the account has yet to migrate. A contract on the upgraded chain that checks a secp256k1 claim directly still accepts the old key. [Buterin's reply](https://x.com/VitalikButerin/status/2135396909913452755) · [Keyed accounts in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#keyed-accounts)

## Creating an account with a post-quantum key

In this example, a new default account starts without an ECDSA key. The wallet calculates the address before deployment from a fixed initcode template that includes the default account address, the verifier address, and the new public key. In the diagram and PR #13025, the same `DEFAULT` frame deploys the account through the EIP-7997 factory and runs the initcode that registers the key in Keystore. The merged draft's example writes the key to the new account's `KEY_SLOT` and selects the default code with EIP-7851's `SETSELFDELEGATE`. Buterin says chains that support Frames and follow the same deployment rules can derive the same address. [New account in the thread](https://x.com/VitalikButerin/status/2138304064673005839) · [Address derivation in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#delegating-to-the-default-code) · [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)

![The thread's design derives the address from default code, a verifier, and a post-quantum public key, then deploys the account in the first transaction.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-new-account.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304064673005839)

## Custom accounts and redelegation

Buterin's custom example is a 2-of-3 multisig with one key each for leanSPHINCS, SLH-DSA, and ML-DSA. Like a default account, the custom account uses `PROOF`, `VERIFY`, and `SENDER` frames. Only the first transaction adds a `DEFAULT` frame to deploy the account and store the signers. The custom wallet checks the claims in `VERIFY` to authorize the transaction. The diagram uses the account's own storage for the signers and lists the shared Keystore as an option. In the merged draft, `KEY_SLOT` specifies how default accounts store keys and leaves custom wallets to choose their own storage. Buterin notes that accounts with a custom deployer may have to do their first deployment outside the public mempool. [Custom account example](https://x.com/VitalikButerin/status/2138304069957779495) · [Public mempool rules in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#public-mempool-scope)

![A DEFAULT frame deploys the account in the first transaction. The custom wallet checks signature proofs from two of the three signers to authorize the first and later transactions.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-custom-account.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304069957779495)

On December 22, 2026, at 15:29 UTC, pcaversaccio argued that delegating to a custom wallet can lock a user into that implementation. The protocol provides no independent way to invoke redelegation. Buterin replied on December 23, 2026 (UTC) that a protocol guarantee allowing a single key to revoke delegation would give every account a bypass. He argued for putting redelegation rules in the wallet's EVM code. Under the merged draft, a wallet that provides no way to redelegate keeps its delegation. [pcaversaccio's objection](https://x.com/pcaversaccio/status/2135397353213530426) · [Buterin's reply](https://x.com/VitalikButerin/status/2135664002202300742) · [Delegated accounts in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#accounts-after-set-delegate)

## Off-chain permits and in-transaction vouches

With a `permit`, a user signs off-chain and a relayer submits the signature to authorize an on-chain action. Some older contracts check signatures only with `ecRecover`. The ERC-1271 route asks the account contract itself whether the signature is valid. In the thread and PR #13025, the default account answers ERC-1271 calls. The PR's default account can vouch for a specific hash in its own `SENDER` frame, and a relayer can also submit an account-authorized vouch call. For the relayer path to work with a legacy contract, the contract must pass the dummy signature input unchanged to `ecRecover`. The PR assumes a change to `ecRecover` so it can accept that dummy input. With that dummy input, `ecRecover` would return the account's address if the account had already vouched for the hash earlier in the same transaction. [Permit example in the thread](https://x.com/VitalikButerin/status/2138304072730157096) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

![A relayer submits a vouch to a default account before calling DAI's permit, while a custom wallet answers Permit2 through ERC-1271.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-permit-vouch.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304072730157096)

In the merged draft, the default account records the vouch in its own `SENDER` frame. The pinned EIP-8565 draft for that path requires successful address recovery from the signature. If the recovered address fails EIP-8151's account code check, `ecRecover` returns it only if EIP-8565 is also active and a valid vouch for that exact input was recorded earlier in the same transaction. The diagram's relayer call and the PR's dummy signature describe a different path. The code check blocks old signatures only once EIP-8151 is active. [Vouch in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#vouch-operation) · [Pinned EIP-8565 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8565.md#ecrecover) · [Pinned EIP-8151 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8151.md#backwards-compatibility)

## The thread and the merged draft

As of January 1, 2027 (UTC), EIP-8571, the shared Keystore proposal, is itself a work-in-progress draft. PR #13025 still marks the Keystore address `TBD`. [Pinned EIP-8571 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8571.md) · [Pinned EIP-8141 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#default-code) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

| Feature | Thread and open PR #13025 | Merged EIP-8141 draft |
| --- | --- | --- |
| Key registration and storage | Register in the shared Keystore, then delegate. The PR removes `set-key` from the default code. | The default code's `set-key` writes to the account's own `KEY_SLOT`. |
| Default account interfaces | Answers ERC-1271 signature checks and ERC-721 and ERC-1155 receiver hooks. | Those interfaces are absent. Ordinary message calls execute empty code. |
| Default account vouch | The account records a vouch in its own `SENDER` frame. A relayer can also submit an account-authorized call. | The account records a vouch in its own `SENDER` frame. |

## Private account abstraction

Buterin's December 22, 2026 (UTC) proposal for private account abstraction (AA) puts an authorization policy in one place. Multiple accounts and notes in compatible privacy protocols would follow the same policy. An account would use a zero-knowledge proof to establish which policy is current and whether the signature is valid. The goal is to rotate keys in one operation without publicly linking those accounts or notes. The design depends on EIP-8288 and a way to reference recent state roots. The accompanying ERC is in open PR #2413. [Private AA announcement](https://x.com/VitalikButerin/status/2135383223748407527) · [Design write-up](https://ethresear.ch/t/private-account-abstraction/26517) · [ERC PR #2413](https://github.com/ethereum/ERCs/pull/2413)

![One user account commits to a path with a salted hash. The path points to the policy hash in the policy store.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-private-aa.jpg)

Image: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2135383223748407527)

## EVM verifiers and EIP-8288

The verifier repository dates its Ethereum mainnet deployments of ML-DSA-65 and SLH-DSA-SHA2-128s to December 30, 2026. It lists verification execution costs of about 489,000 gas and 500,000 to 530,000 gas, respectively. Both implementations are awaiting a formal audit. These contracts were deployed independently of any mainnet activation of Frames. [Verifier repository](https://github.com/nconsigny/evm-pq-verifiers#on-ethereum-mainnet)

The EIP-8288 draft proposes aggregating signatures and proofs with a recursive STARK (Scalable Transparent Argument of Knowledge). Buterin sees EVM verifiers as a stopgap. He hopes to see EIP-8288 within six months and estimates that wrapping signatures in a leanPCS STARK would bring verification to 20,000 to 40,000 gas regardless of the signature scheme. [Pinned EIP-8288 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8288.md) · [Buterin's estimate](https://x.com/VitalikButerin/status/2138306835966754872)

## Targets and migration checks

At the December 29, 2026 (UTC) developer call, the target for Bogotá was late Q1 to early Q2 2027. The developers aimed to freeze the spec by the January 16 to 18, 2027 interop event. According to Ethereum's post-quantum update, `hegota-devnet-1` launched on December 29, 2026, at 15:01 UTC and tests Frame transactions, the `VOUCH` instruction, and post-quantum key registration. The same call moved Izar forward as a consensus-layer-only upgrade. Buterin used I* in the private AA post to refer to a later fork. EIP-8288's activation date remains open. [Developer call summary](https://raw.githubusercontent.com/ethereum/pm/master/.github/ACDbot/artifacts/acde/2026-12-29_252/tldr.json) · [Ethereum post-quantum updates](https://pq.ethereum.org/updates/) · [Private AA announcement](https://x.com/VitalikButerin/status/2135383223748407527)

Under the merged draft, losing the only key stored on a default account means losing control of the account. Under PR #13025, you lose control if you lose all the Keystore keys that can authorize transactions. In either case, the old ECDSA key cannot recover the account. A standard leanSPHINCS key has a limit of 130,687 signing requests. Wallets track requests across all devices because the protocol and the verifier leave the limit unenforced. Count repeats and requests that return no signature, and rotate the key before reaching the limit. Keeping the same address still leaves two checks before migration. Check the old key's authority on other chains and how existing apps verify signatures. [Account safety in the merged draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#keyed-accounts) · [leanSPHINCS signing limit](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#leansphincs-signature-limit)

## Further reading

- The quantum risk to today's signatures and the case for migration. [Bitcoin, Ethereum, and the Quantum Computing Question](/en/blog/bitcoin-ethereum-quantum-computing-risk/)
- A separate proposal for borrowing execution code for the duration of a transaction. [Borrowing code for one transaction](https://ethresear.ch/t/borrowing-code-for-one-transaction/26534)

## References

Status checked on January 1, 2027 (UTC).

The six diagrams are reproduced unchanged, and copyright belongs to their original creator. The posts do not display a separate license.

- [Vitalik Buterin's Frames account migration thread](https://x.com/VitalikButerin/status/2138304053960679587) · [Earlier migration outline, December 4, 2026 (UTC)](https://x.com/VitalikButerin/status/2128671226604495203)
- [Pinned merged EIP-8141 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md) · [Open PR #13025](https://github.com/ethereum/EIPs/pull/13025) · [EIP-8571](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8571.md)
- [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) · [Pinned EIP-8151 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8151.md) · [Pinned EIP-8565 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8565.md)
- [Private AA design](https://ethresear.ch/t/private-account-abstraction/26517) · [ERC PR #2413](https://github.com/ethereum/ERCs/pull/2413) · [Redelegation discussion](https://x.com/VitalikButerin/status/2135664002202300742)
- [Pinned EIP-8288 draft](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8288.md) · [EVM verifier repository](https://github.com/nconsigny/evm-pq-verifiers) · [Developer call summary](https://raw.githubusercontent.com/ethereum/pm/master/.github/ACDbot/artifacts/acde/2026-12-29_252/tldr.json)
