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
| 1. Voting layer | `draft-nikkolasg-pq-polling-1-voting-layer.md` | The hidden weight, the interface of the authentication module, the ballot, the vote proof, the count, the decryption proof and the result. It also holds the shared encodings (Section 13), the requirements on the proof system (Section 14) and the suites (Section 15). |
| 2. A public log on Zcash | `draft-nikkolasg-pq-polling-2-log-on-zcash.md` | A generic log of records on Zcash, found by one address: the `OP_RETURN` layout, batch roots and their tree, certificate parts of named parties, the order of reading, the post-quantum inputs of ZIP 273 and the fee. |
| 3. Board | `draft-nikkolasg-pq-polling-3-board.md` | The round file and its setup, batch roots and the root list, the certificates of the trustees, the batch roots that count, the final list, the wallets, the clerks, the cost and the timing of a round. |
| 4. Trustee operation | `draft-nikkolasg-pq-polling-4-trustee-operation.md` | The rules for a trustee: its round key and board receiver, its isolation, its certificate, its sum, the decryption record, the deletion, and the paths and encoding of its confirmation and sum file. |
| 5. Coinholder authentication module | `draft-nikkolasg-pq-polling-5-coinholder-plugin.md` | The authentication proof with Orchard notes: the statement, the recursion of one step for each note, the closing proof, the spend authority, the verifier, the PIR rules of the wallet. |
| 6. Network | `draft-nikkolasg-pq-polling-6-network.md` | The peer-to-peer protocol between wallets, clerks and trustees: roles, discovery, the transport (TLS 1.3 with the hybrid post-quantum group `X25519MLKEM768`), the messages, relay, serving, limits and the network assumption of the close. |

## Summary of each document

- **Document 1.** A voter makes one ballot for a round. The ballot holds an authentication proof, which shows the right to vote and outputs an anonymous tag and a hidden weight, and a vote proof, which shows that the encrypted vote uses that weight. The wallet splits the vote between the trustees with Shamir secret sharing and encrypts the shares with a module lattice encryption. After the round, any party adds the ciphertexts, and each trustee decrypts its own totals and publishes its sum with a proof. Any T proven sums give the result.
- **Document 2.** Each record of an application is a small Zcash transaction that pays a fixed amount to one address, so a reader finds all records with one query. A batch root holds the root of a hash tree over a list of hashes, and any party can post one. A certificate part holds a short statement of a named party, and it must spend from the post-quantum receiver of that party.
- **Document 3.** Zcash is the board. During the round, any party can post batch roots over ballot hashes, and clerks, which any party can run, hold the ballots. Each trustee is a node of the ballot network: it opens connections to clerks, accepts none, and receives the ballots during the round. After the close, each trustee states on the board, in a bitmap over the root list, which batches it holds in full. A batch root counts when at least f + 1 trustees hold its batch, so at least one honest trustee holds it and serves it. The final list holds the ballots of the batch roots that count.
- **Document 4.** A trustee makes its round key and its board receiver alone, before the round. During the round, it receives and stores the ballots as a node that accepts no connection. After the round, it asks for what it lacks, posts its certificate, decrypts its totals for the one final list and publishes its sum at its own domain. It sends no message to another trustee, and it never sees the IP address of a wallet. Its operator deletes the key.
- **Document 5.** The coinholder module proves that a voter holds Orchard notes that were unspent at a snapshot, with one recursive proof for any number of notes. It outputs one anonymous tag for the keys and the hidden weight of the notes, and a signature under a randomized key shows the spend authority.
- **Document 6.** The network has three kinds of party. A clerk speaks the node protocol and, if it accepts connections, offers a small HTTP interface for wallets. A trustee node speaks the node protocol on the connections that it opens and accepts none. A wallet speaks only the interface for wallets, through Tor or an OHTTP relay that hides its IP address. Nodes exchange ballots and leaf lists over TLS 1.3 with a hybrid post-quantum key exchange, in the style of the inventory and fetch messages of the Bitcoin protocol. A party that writes on the board accepts no connection.

## Reading order

1. Read document 3, Motivation and Rationale. They explain why the board is Zcash, why anyone can run a clerk, and why the trustees state which batches they hold.
2. Read document 1, which specifies the ballot and the count. Read its Section 13 (encodings) before any other byte layout.
3. Read document 5, which specifies the authentication proof inside a ballot.
4. Read document 2, then the rest of document 3. They specify how ballot hashes reach Zcash and how the final list follows.
5. Read document 4, which specifies what a trustee does before and after the round.
6. Read document 6, which specifies how the data moves between parties.

An implementer of one role reads the table "Conformance by role" of each document.

| Role | Documents and sections |
|---|---|
| Wallet | 1 (2 to 8, 13, 15), 2 (as a party that posts a batch root), 3 (2.3, 5, 6, 10), 5 (2, 3, 5, 6, 8), 6 (9, 12) |
| Clerk | 1 (4, 9, 10, 12, 13, 15), 2 (all as a reader, and as a party that posts batch roots), 3 (1 to 5, 7 to 9, 11, 13, 14, 15.1), 4 (7), 5 (1, 4, 5.6), 6 (all) |
| Trustee | 1 (4, 9 to 11, 13), 2 (as a named party), 3 (2, 4, 7 to 9, 14), 4 (all), 5 (1, 4), 6 (10) |
| Verifier of a result | 1 (9, 10, 12, 13), 3 (2.3, 4, 7 to 9), 4 (7) |

## Shared terms

Each draft defines the terms that it uses, with the definitions below.

- **Round.** A round is one poll period. It has one round file, one set of proposals and one set of trustees.
- **Proposal.** A proposal is one question of a round, with D options, 2 ≤ D ≤ 8.
- **Abstain.** A voter abstains on a proposal when it selects no option on that proposal.
- **Weight.** The weight of a voter is its voting power, as a number of vote units.
- **Right to vote.** A right to vote is what a voter proves with an authentication proof. The authentication module defines it.
- **Authentication module.** The authentication module is the part of the protocol that proves the right to vote and its weight. The first one is the coinholder module of document 5. The identifiers `auth_plugin`, `plugin_part` and `coinholder-1` name it.
- **Authentication proof.** The authentication proof is the proof of the authentication module in a ballot.
- **Hidden weight.** The hidden weight is a commitment to the weight of the voter. It fixes the weight and does not show it. It is the value c = H_c(w, secret), and the authentication proof and the vote proof of a ballot have the same c.
- **Anonymous tag.** The anonymous tag is a public value of a ballot that the authentication proof outputs. One right to vote gives one anonymous tag in a round. It is not a Zcash nullifier, and document 5 states how the two differ.
- **Vote proof.** The vote proof is the proof that the encrypted vote uses the weight in the hidden weight.
- **Trustee.** A trustee is a party that holds a decryption key for one round, with a number from 1 to N. The round file names the trustees. Apart from the administrators, who sign the round file, this is the only fixed list of parties in the design.
- **Threshold.** The letter f is the largest number of dishonest or absent trustees, and T = N − f. A round file is valid only if f < N / 2, so that T is at least f + 1.
- **Round key.** The round key of a trustee is its key pair for one round, with the public key t_i and the decryption key s_i.
- **Decryption key.** The decryption key is the secret part s_i of a round key.
- **Key signature.** The key signature proves that a trustee knows the decryption key of its round key.
- **Board receiver.** The board receiver of a trustee is a post-quantum transparent receiver of ZIP 273 with a Bonsai key of that trustee. Its key data is in the trustee block, and the trustee posts its certificate parts from it.
- **Ciphertext.** A ciphertext is one lattice encryption of the shares of one or more proposals.
- **Ballot.** A ballot is the one message that a wallet makes for one vote in a round. It covers each proposal.
- **Ballot hash.** The ballot hash is H over the encoding of a ballot.
- **Suite.** A suite is a named set of choices for a round: the hash, the encryption parameters, the proof system, the log version and the authentication module. The two nodes of a connection agree on the network version (document 6), and a suite does not select it.
- **Static file, trustee block and round file.** These are the public files that fix a round. The static file holds the values that are known before the trustees act, each trustee block holds the output of one trustee, and the round file is the static file followed by the trustee blocks.
- **Administrators.** The administrators are the parties that sign the static file and the round file.
- **The board.** The board is the one public record of the ballots that every party reads in the same order and that no party can change. The voting literature calls it a bulletin board. In this design the board is Zcash. The word "chain" names only the Zcash chain and the separate vote chain of the present protocol.
- **Clerk.** A clerk is a program that any party can run. It receives ballots, verifies them, stores them, passes them on to other clerks and serves them to anyone. A clerk that its operator starts with a Zcash key also posts batch roots on the board. No list names the clerks.
- **Node.** A node is a clerk or a trustee node on the network. A clerk accepts connections, and a trustee node accepts none.
- **Relay.** A relay is a service that passes the messages of a wallet on to a clerk, so that the clerk does not see the IP address of the wallet. Tor and an OHTTP relay are examples. The relay sees the IP address and not the ballot, and the first clerk sees the ballot and not the IP address.
- **Wallet.** A wallet is the software of a voter.
- **Record and log.** A record is a Zcash transaction that pays a fixed amount to the address of an application, with data in the form of document 2. The log of an application instance is the ordered sequence of its records (document 2).
- **Post.** To post a record means to send its transaction to the Zcash network. A record counts at the height of the block that holds it.
- **Batch root and leaf list.** A batch root is a record that holds the root of a hash tree over ballot hashes. Any party can post one. Its leaf list is the list of the ballot hashes under that root, and its batch is the set of these ballots.
- **Root list.** The root list of a round is the list of the batch roots in blocks from `open_height` to `close_height`, in the order of the board. R is its length.
- **Receipt.** A receipt is an inclusion path from a ballot hash to a batch root in the round, with `confirmations` blocks above it.
- **Close.** The close is the height `close_height`.
- **Certificate and certificate part.** The certificate of a trustee is a bitmap with one bit for each batch root of the root list. A set bit states that the trustee holds the batch of that root in full. The trustee posts the bitmap as one or more certificate parts, each of which covers 304 batch roots.
- **Batch root that counts.** A batch root counts when at least f + 1 trustees set its bit in certificates that count.
- **Final list.** The final list is the ordered list of the ballots of the batch roots that count, with the first valid ballot of each anonymous tag.
- **Repeat and first-ballot rule.** A repeat is a valid ballot with the anonymous tag of a different valid ballot that a clerk holds already. By the first-ballot rule, a party that posts batch roots includes, and a clerk relays, only the first valid ballot of each anonymous tag. A ballot named in any leaf list of a batch root in the round is still fetched and served. Document 6, Section 6.3 states the rule.
- **Final height.** The final height is F = `close_height` + `close_delay` + `cert_window`.
- **Counted list.** The counted list is the final list after each verifier checks it again.
- **Slice.** A slice is a part of the counted list that a trustee decrypts in one step.
- **Total.** A total is the addition of the ciphertext parts of the ballots of one slice for one trustee. It is what one trustee decrypts for one slice.
- **Sum.** The sum of a trustee is the list of numbers that it gets when it decrypts all its totals, with its decryption proof.
- **Decryption proof.** The decryption proof is the proof that a sum is the correct decryption of the totals.
- **Result.** The result is, for each option of each proposal, the combined weight of all votes for that option.
- **Sum file.** The sum file is the encoding of a sum that a trustee publishes at its domain.
- **Step, step proof, closing proof and state.** These are the parts of the recursion of the coinholder module (document 5).

## Open parameters of the whole set

Each value is a proposal. A value marked "review" needs a cryptographic review.

| ID | Parameter | Proposed value | Why it is open | Document |
|---|---|---|---|---|
| P1 | ENC: d, k, q, B, M_S | 256, 8, p_1·p_2·2^20 = 281,165,786,251,264, 1, 2^20 | Lattice security estimate (review) | 1, Section 1 |
| P2 | Share moduli | m = 2, p_1 = 16,381, p_2 = 16,369 | Review | 1, Section 1 |
| P3 | Distribution of small coefficients | Uniform in {−1, 0, 1} | Review | 1, Section 1 |
| P4 | Decryption noise bound E | 4,296,015,872 < Δ_j / 2 | Follows P1 to P3 (review) | 1, Section 1 |
| P5 | Hash H | SHA3-256 with a 16-byte label; SHAKE256 | Review. The fork of Hinoki (P9) proves Keccak-f[1600] at a low cost | 1, Section 13.2 |
| P6 | Labels and identifiers | The table of document 1, Section 13.2; authentication module `coinholder-1` | Provisional | 1, 5 |
| P7 | Derivation of the matrix A | Rejection sampling from SHAKE256 | Review | 1, Section 13.3 |
| P8 | Key signature | ML-DSA construction on the ring of document 1; stand-in of 2,420 bytes | Not designed (review) | 1, Section 4.1 |
| P9 | Proof system and verifying keys | A fork of Hinoki, the hash-based prover for halo2: https://github.com/nikkolasg/halo2/tree/hinoki-recursion-showcase | The verifying keys are not made yet; a review | 1, Section 14 |
| P10 | Signature of the administrators | ML-DSA-65, 2 of 3 | Administrators not named | 3, Section 2.1 |
| P11 | `batch_size`, a recommended setting of a clerk that posts batch roots | 1 for a first round | Cost against receipt time | 3, Section 5 |
| P12 | `posting_window`, a recommended setting of a clerk that posts batch roots | 24 blocks (10 minutes) | Cost against receipt time | 3, Section 5 |
| P13 | `close_delay` | 24 blocks (10 minutes) | Network assumption (document 6, Section 11) | 3, Section 2 |
| P14 | `cert_window` | 48 blocks (20 minutes) | Space in Zcash blocks | 3, Section 2 |
| P15 | `confirmations` | 24 blocks (10 minutes) | Finality of blocks of 25 seconds, not measured | 3, Section 2 |
| P16 | `snapshot_depth` | 100 blocks | Reorganisation risk | 5, Section 1 |
| P17 | `sum_deadline` | 3,456 blocks (24 hours) | Time to fetch and verify all ballots | 3, 4 |
| P18 | Deletion if no result | 24,192 blocks (7 days) | Policy | 4, Section 5 |
| P19 | `retention` | 103,680 blocks (30 days) | Policy | 3, 6 |
| P20 | `record_amount` | 100 zatoshis | Above the dust thresholds of 54 and 57 zatoshis | 2, 3 |
| P21 | Network limits | Message 2,000,000 bytes; ballot 1,048,576 bytes; 50,000 inventory entries; 1,000 addresses; 8 outgoing and 125 incoming connections; port 8380 | Not measured | 6, Section 8 |
| P22 | `max_leaves` of a batch | 50,000 | Fits one message | 2, 3 |
| P23 | Trees of the coinholder module | The Orchard note commitment tree, and a nullifier gap tree with the labels `ZPQ_nf_gap______` and `ZPQ_nf_node_____` | Cost in the circuit; the experiment used SHA3 trees | 5, Section 1.1 |
| P24 | PIR scheme and its messages | The scheme of the present protocol | Not specified here | 5, Section 8.4 |
| P25 | Fixed lengths of the proof fields | Authentication proof 120,000 bytes; vote proof from the key layout | Measured sizes move by about 1 kB | 1, 5 |
| P26 | Key exchange of the network | TLS 1.3 with `X25519MLKEM768` (RFC 10024, code point 0x11EC). A party MUST implement and offer it, and SHOULD refuse a connection without it | Whether the refusal of a classical key exchange becomes MUST | 6, Section 3.2 |
| P27 | `post_margin` | 4 blocks (about 100 seconds) | Time for a posted record to be in a block; not measured | 3, Sections 5 and 14 |
| P28 | Key exchange of OHTTP | A post-quantum hybrid HPKE suite; the choice is work in progress elsewhere | Not chosen | 6, Section 12.1 |
| P29 | `record_expiry` | 8 blocks (about 200 seconds) | Time before a party can post a record again; not measured | 2, Section 2 |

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
| One record with one Bonsai input | 10 logical actions: 0.0005 ZEC (0.0001 ZEC with the proposed fee) | Document 2, Section 7 |
| Dust threshold | 54 zatoshis (P2PKH), 57 zatoshis (post-quantum output) | zcashd, ZIP 273 |

## The files

- Document 1: [`draft-nikkolasg-pq-polling-1-voting-layer.md`](draft-nikkolasg-pq-polling-1-voting-layer.md)
- Document 2: [`draft-nikkolasg-pq-polling-2-log-on-zcash.md`](draft-nikkolasg-pq-polling-2-log-on-zcash.md)
- Document 3: [`draft-nikkolasg-pq-polling-3-board.md`](draft-nikkolasg-pq-polling-3-board.md)
- Document 4: [`draft-nikkolasg-pq-polling-4-trustee-operation.md`](draft-nikkolasg-pq-polling-4-trustee-operation.md)
- Document 5: [`draft-nikkolasg-pq-polling-5-coinholder-plugin.md`](draft-nikkolasg-pq-polling-5-coinholder-plugin.md)
- Document 6: [`draft-nikkolasg-pq-polling-6-network.md`](draft-nikkolasg-pq-polling-6-network.md)
