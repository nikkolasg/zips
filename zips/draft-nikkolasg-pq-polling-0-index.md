    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Index of the Documents
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Informational
    Created: 2026-12-13
    License: MIT

# Post-quantum coinholder polling: index of the draft ZIPs

This index lists six draft ZIPs (Zcash Improvement Proposals) for a post-quantum coinholder polling protocol. They are drafts. The files are listed at the end. The drafts require ZIP 273 (post-quantum transparent inputs) and ZIP 274 (Bonsai signatures) on Zcash.

## The six drafts

| Document | File | What it covers |
|---|---|---|
| 1. Voting layer | `draft-nikkolasg-pq-polling-1-voting-layer.md` | The binding value, the plugin interface, the ballot, the vote proof, the count, the decryption proof and the result. It also holds the shared encodings (Section 13), the requirements on the proof system (Section 14) and the suites (Section 15). |
| 2. A public log on Zcash | `draft-nikkolasg-pq-polling-2-log-on-zcash.md` | A generic log of records on Zcash: the `OP_RETURN` layout, the tree of a batch root, open entries, the order of reading, the post-quantum inputs of ZIP 273 and the fee. |
| 3. Board | `draft-nikkolasg-pq-polling-3-board.md` | The round file and its setup, the clerks and their batch roots, open entries, the close, the certificates, the final list, the wallets, the observers, the cost and the timing of a round. |
| 4. Trustee operation | `draft-nikkolasg-pq-polling-4-trustee-operation.md` | The rules for a key holder: its round key, its isolation, its sum, the decryption record, the deletion, and the paths and encoding of its confirmation and sum file. |
| 5. Coinholder authentication plugin | `draft-nikkolasg-pq-polling-5-coinholder-plugin.md` | The authentication proof with Orchard notes: the statement, the recursion of one step for each note, the closing proof, the spend authority, the verifier, the PIR rules of the wallet. |
| 6. Network | `draft-nikkolasg-pq-polling-6-network.md` | The peer-to-peer protocol: roles, discovery, the transport (TLS 1.3 with the hybrid post-quantum group `X25519MLKEM768`), the messages, relay, serving, limits and the network assumption of the close. |

## Reading order

1. Document 3, Motivation and Rationale: why the board is Zcash and why the clerks and the certificates exist.
2. Document 1: the ballot and the count. Read Section 13 (encodings) before any other byte layout.
3. Document 5: the authentication proof inside a ballot.
4. Document 2, then the rest of document 3: how ballot hashes reach Zcash and how the final list follows.
5. Document 6: how the data moves between parties.
6. Document 4: what a trustee does after the close.

An implementer of one role reads the table "Conformance by role" of each document.

| Role | Documents and sections |
|---|---|
| Wallet | 1 (2 to 8, 13, 15), 3 (2.3, 6, 10), 5 (2, 3, 5, 6, 8), 6 (as a client, 9) |
| Observer | 1 (4, 9, 10, 12, 13, 15), 2 (all as a reader), 3 (1 to 4, 6 to 9, 11, 14, 15.2), 4 (7), 5 (1, 4, 5.6), 6 (all) |
| Clerk | All of an observer, and 2 (as a log owner), 3 (5, 8, 13, 15.1), 6 (8.2) |
| Trustee | 1 (4, 9 to 11, 13), 3 (2, 7 to 9 as a reader, 14), 4 (all), 5 (1, 4), 6 (10) |
| Verifier of a result | 1 (9, 10, 12, 13), 3 (2.3, 4, 7 to 9), 4 (7) |

## Shared terms

Each draft lists the terms that it uses, with these definitions.

- **Round**: one poll period with one round file, one set of proposals and one set of trustees.
- **Proposal**: one question of a round, with D options, 2 ≤ D ≤ 8.
- **Abstain**: to select no option on a proposal.
- **Weight**: the voting power of a voter, as a number of vote units.
- **Right to vote**: what a voter proves with an authentication proof. The plugin defines it.
- **Authentication plugin**: the module that proves the right to vote and its weight. Field names: `auth_plugin`, `plugin_part`.
- **Authentication proof**: the proof of the authentication plugin in a ballot.
- **Binding value**: c = H_c(w, secret). The authentication proof and the vote proof of a ballot have the same c.
- **Tag**: a public value of a ballot that the authentication proof outputs. One right to vote gives one tag in a round.
- **Vote proof**: the proof that the encrypted vote uses the weight in c.
- **Trustee**: a key holder, with a number from 1 to N.
- **Round key**: the key pair of a trustee for one round: the public key t_i and the decryption key s_i.
- **Decryption key**: the secret part s_i of a round key.
- **Key signature**: the proof of possession of a round key.
- **Ciphertext**: one lattice encryption of the shares of one or more proposals.
- **Ballot**: the one message that a wallet makes for one vote in a round. It covers each proposal.
- **Ballot hash**: H over the encoding of a ballot. It replaces the "item hash" of earlier drafts.
- **Suite**: a named set of choices for a round: hash, encryption parameters, proof system, log version, plugin. The network version is agreed between two nodes (document 6), and a suite does not select it.
- **Static file**, **trustee block**, **round file**: the public files that fix a round.
- **Administrators**: the parties that sign the static file and the round file.
- **Observer**: a party that stores, verifies and relays all public data of a round. Anyone can run one, with no permission.
- **Clerk**: an observer that the round file names, with the duty to write records on Zcash. Three or more, fixed for the round.
- **Node**: an observer or a clerk on the network.
- **Wallet**: the software of a voter.
- **Record**, **log**, **batch root**, **leaf list**: the entries of a clerk on Zcash and the list of ballot hashes behind a root.
- **Receipt**: a batch root that holds the ballot hash of a ballot, with `confirmations` blocks above it.
- **Open entry**: a Zcash transaction of any party with one ballot hash. It is public evidence only.
- **Close**: the height `close_height`.
- **Certificate**: the one record of a clerk after the close: a bitmap with one bit for each clerk.
- **Certified log**: a log whose bit a majority of the clerks set.
- **Final list**: the ballots of the certified logs, the first valid ballot of each tag.
- **Repeat**, **first-ballot rule**: a valid ballot with the tag of a different valid ballot that a node holds already. A clerk includes, and a node relays, only the first valid ballot of each tag. A ballot named in any leaf list is still fetched and served. Document 6, Section 6.3 states the rule.
- **Final height**: F = `close_height` + `close_delay` + `cert_window`.
- **Counted list**, **slice**, **total**, **sum**, **decryption proof**, **result**: the steps of the count.
- **Sum file**: the encoding of a sum that a trustee publishes at its domain.
- **Step**, **step proof**, **closing proof**, **state**: the recursion of the coinholder plugin (document 5).

Words that the drafts no longer use: "item" and "item hash" (now "ballot" and "ballot hash"), "lock" (now "encrypt"), "key of the count" (now "decryption key"), "plugin proof" (now "authentication proof"), "registration" and "credential" (removed designs).

## Open parameters of the whole set

Each value is a proposal. A value marked "review" needs a cryptographic review.

| ID | Parameter | Proposed value | Why it is open | Document |
|---|---|---|---|---|
| P1 | ENC: d, k, q, B, M_S | 256, 8, p_1·p_2·2^20 = 281,165,786,251,264, 1, 2^20 | Lattice security estimate (review) | 1, Section 1 |
| P2 | Share moduli | m = 2, p_1 = 16,381, p_2 = 16,369 | Review | 1, Section 1 |
| P3 | Distribution of small coefficients | Uniform in {−1, 0, 1} | Review | 1, Section 1 |
| P4 | Decryption noise bound E | 4,296,015,872 < Δ_j / 2 | Follows P1 to P3 (review) | 1, Section 1 |
| P5 | Hash H | SHA3-256 with a 16-byte label; SHAKE256 | Review. The fork of Hinoki (P9) proves Keccak-f[1600] at a low cost | 1, Section 13.2 |
| P6 | Labels and identifiers | The table of document 1, Section 13.2; plugin `coinholder-1` | Provisional | 1, 5 |
| P7 | Derivation of the matrix A | Rejection sampling from SHAKE256 | Review | 1, Section 13.3 |
| P8 | Key signature | ML-DSA construction on the ring of document 1; stand-in of 2,420 bytes | Not designed (review) | 1, Section 4.1 |
| P9 | Proof system and verifying keys | A fork of Hinoki, the hash-based prover for halo2: https://github.com/nikkolasg/halo2/tree/hinoki-recursion-showcase | The verifying keys are not made yet; a review | 1, Section 14 |
| P10 | Signature of the administrators | ML-DSA-65, 2 of 3 | Administrators not named | 3, Section 2.1 |
| P11 | Number of clerks | 5 (3 to 64) | Security decision of a round | 3, Section 2 |
| P12 | `batch_size` | 1 for a first round | Cost against receipt time | 3, Section 2 |
| P13 | `posting_window` | 24 blocks (10 minutes) | Cost against receipt time | 3, Section 2 |
| P14 | `close_delay` | 24 blocks (10 minutes) | Network assumption (document 6, Section 11) | 3, Section 2 |
| P15 | `cert_window` | 48 blocks (20 minutes) | Space in Zcash blocks | 3, Section 2 |
| P16 | `confirmations` | 24 blocks (10 minutes) | Finality of blocks of 25 seconds, not measured | 3, Section 2 |
| P17 | `snapshot_depth` | 100 blocks | Reorganisation risk | 5, Section 1 |
| P18 | `sum_deadline` | 3,456 blocks (24 hours) | Time to fetch and verify all ballots | 3, 4 |
| P19 | Deletion if no result | 24,192 blocks (7 days) | Policy | 4, Section 5 |
| P20 | `retention` | 103,680 blocks (30 days) | Policy | 3, 6 |
| P21 | `open_entry_amount` | 100 zatoshis | Above the dust thresholds of 54 and 57 zatoshis | 2, 3 |
| P22 | Network limits | Message 2,000,000 bytes; ballot 1,048,576 bytes; 50,000 inventory entries; 1,000 addresses; 8 outgoing and 125 incoming connections; port 8380 | Not measured | 6, Section 8 |
| P23 | `max_leaves` of a batch | 50,000 | Fits one message | 2, 3 |
| P24 | Trees of the coinholder plugin | The Orchard note commitment tree, and a nullifier gap tree with the labels `ZPQ_nf_gap______` and `ZPQ_nf_node_____` | Cost in the circuit; the experiment used SHA3 trees | 5, Section 1.1 |
| P25 | PIR scheme and its messages | The scheme of the present protocol | Not specified here | 5, Section 8.4 |
| P26 | Fixed lengths of the proof fields | Authentication proof 120,000 bytes; vote proof from the key layout | Measured sizes move by about 1 kB | 1, 5 |
| P27 | Key exchange of the network | TLS 1.3 with `X25519MLKEM768` (RFC 10024, code point 0x11EC). A party MUST implement and offer it, and SHOULD refuse a connection without it | Whether the refusal of a classical key exchange becomes MUST | 6, Section 3.2 |

## Zcash facts that the drafts use

| Fact | Value | Source |
|---|---|---|
| Block target spacing | 25 seconds from NU7 | ZIP 218 |
| Shielded actions in one block | At most 330 Orchard actions (global budget 330) | ZIP 218 |
| Block size | At most 2,000,000 bytes | Protocol specification |
| Relay limit of one transaction | 320,000 bytes (recommended) | ZIP 273 |
| `OP_RETURN` | 80 bytes of data (83-byte script), one output | zcashd and Zebra policy |
| Memo | 512 bytes; 511 bytes of arbitrary data after 0xFF | ZIP 302 |
| Orchard action | 820 bytes, 64-byte signature, 2,272 bytes of proof | Protocol specification |
| Fee | 5,000 zatoshis for each logical action (1,000 proposed) | ZIP 317 |
| Bonsai input | 7,903 bytes, 10 logical actions | ZIP 273, ZIP 274 |
| One record of a clerk | 10 logical actions: 0.0005 ZEC (0.0001 ZEC with the proposed fee) | Document 2, Section 7 |
| Dust threshold | 54 zatoshis (P2PKH), 57 zatoshis (post-quantum output) | zcashd, ZIP 273 |

## The files

- Document 1: [`draft-nikkolasg-pq-polling-1-voting-layer.md`](draft-nikkolasg-pq-polling-1-voting-layer.md)
- Document 2: [`draft-nikkolasg-pq-polling-2-log-on-zcash.md`](draft-nikkolasg-pq-polling-2-log-on-zcash.md)
- Document 3: [`draft-nikkolasg-pq-polling-3-board.md`](draft-nikkolasg-pq-polling-3-board.md)
- Document 4: [`draft-nikkolasg-pq-polling-4-trustee-operation.md`](draft-nikkolasg-pq-polling-4-trustee-operation.md)
- Document 5: [`draft-nikkolasg-pq-polling-5-coinholder-plugin.md`](draft-nikkolasg-pq-polling-5-coinholder-plugin.md)
- Document 6: [`draft-nikkolasg-pq-polling-6-network.md`](draft-nikkolasg-pq-polling-6-network.md)
