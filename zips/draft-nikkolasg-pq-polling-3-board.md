    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Board, Clerks and Certificates
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-08
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

The six documents of this protocol use one set of terms. The index document (`draft-nikkolasg-pq-polling-0-index.md`) lists all of them. This document uses the terms below. Each term in bold is defined where it is listed, and the other documents give the definitions that this list points to.

- **Voter.** A voter is a person or an entity that may vote in a poll. A vote is the choice that a voter makes.
- **Proposal.** A proposal is one question of a poll. It has D options, with 2 ≤ D ≤ 8 (document 1, Section 1).
- **Weight.** The weight of a voter is its voting power, as a number of vote units.
- **Right to vote.** A right to vote is what a voter proves to vote with a weight. For the coinholder module of document 5, it is one set of Zcash keys and their notes.
- **Round.** A round is one poll period. It has one round file, one set of proposals and one set of trustees. The round file and the trustees are defined below.
- **Open parameter.** An open parameter is a value that is not decided yet. Each one has an identifier from P1 to P29 and a proposed value, and the index document lists all of them.
- **Ballot.** A ballot is the one message that the software of a voter makes for one vote in a round. It covers each proposal of the round (document 1, Section 8).
- **Suite.** A suite is a named set of choices for a round, for example the hash function and the proof system (document 1, Section 15). The verifying keys of the suite are the keys that verify each proof of a ballot and of a sum.
- **H.** H is the hash function of the suite of the round. Each use of H has its own label (document 1, Section 13.2).
- **Ballot hash.** The ballot hash of a ballot is H over the encoding of the ballot, with the label of the ballot hash (document 1, Section 13.4). It is 32 bytes long.
- **Board.** The board is the one public record of the ballots that every party reads in the same order and that no party can change. The voting literature calls it a bulletin board. In this design the board is Zcash. Only hashes of ballots go on Zcash, and clerks hold the ballots. The Motivation and the Rationale give the reason.
- **Authentication module.** The authentication module is the part of the protocol that proves that a voter may vote and proves the weight of the voter. Document 1, Section 5 specifies its interface, and document 5 specifies the first one, the coinholder module. The field `auth_plugin` of the round file names the authentication module of the round.
- **Authentication proof.** The authentication proof is the proof in a ballot that the authentication module makes.
- **Anonymous tag.** The anonymous tag is a public value of a ballot that the authentication proof outputs. One right to vote gives one anonymous tag in a round, so two ballots made with the same right to vote have the same anonymous tag. The anonymous tag does not show who the voter is. It is not a Zcash nullifier, and document 5 states how the two differ.
- **Trustee.** A trustee is a party that holds a decryption key for one round. There are N trustees, with the numbers 1 to N. The round file names them. Apart from the administrators, who sign the round file, this is the only fixed list of parties in the design. Document 4 gives the rules of a trustee.
- **Round key, decryption key and key signature.** The round key of trustee i is the key pair that it makes for one round. Its public part is the public key t_i, and its secret part is the decryption key. The key signature proves that the trustee knows the decryption key (document 1, Section 4).
- **Threshold.** The letter f is the largest number of trustees that can be dishonest or absent. T = N − f is the threshold, and the count needs the sums of T trustees (document 1, Section 1). A round file is valid only if f < N / 2, so that T is at least f + 1.
- **Operator.** The operator of a trustee or of a clerk is the person or organisation that runs it.
- **Static file.** The static file is the part of the round file that is known before the trustees act (Section 2.1).
- **Trustee block.** A trustee block is the public output of one trustee in the setup of a round (Section 2.1).
- **Round file.** The round file is the public file that configures a round. It is the static file, followed by the N trustee blocks (Section 2.1).
- **Administrators.** The administrators are the parties that publish and sign the static file and the round file.
- **Bonsai.** Bonsai is the post-quantum signature scheme of ZIP 274 [^zip274]. A Bonsai key authorizes the post-quantum transparent inputs of ZIP 273.
- **Board receiver.** The board receiver of a trustee is a post-quantum transparent Zcash receiver of ZIP 273 with a Bonsai key of that trustee. The trustee block holds its key data, and the trustee posts its certificate parts from it (Section 8).
- **Clerk.** A clerk is a program that any party can run. It receives ballots, verifies them, stores them, passes them on to other clerks and serves them to anyone. A clerk that its operator starts with a Zcash key also posts batch roots on the board. That is a setting of the program, not a different role. No list names the clerks, and no rule treats one clerk differently from another.
- **Wallet.** A wallet is the software of a voter. It makes a ballot and sends it to clerks.
- **Relay.** A relay is a service that passes the messages of a wallet on to a clerk, so that the clerk does not see the IP address of the wallet. Tor and an OHTTP relay are examples. The relay sees the IP address of the wallet and not the ballot. The first clerk sees the ballot, with its anonymous tag, and not the IP address. To link a ballot to an IP address, the relay and that clerk must work together.
- **Record.** A record is a Zcash transaction that pays `record_amount` zatoshis to the address `round_address` of the round and that carries data in the format of document 2, Section 2.
- **Post.** To post a record means to send its transaction to the Zcash network, so that it is in the mempool. A record counts at the height of the block that holds it.
- **Post margin.** The value `post_margin` is the number of blocks that this document assumes a posted record needs to be in a block. Full blocks can make that time longer. It is open parameter P27, proposed 4 blocks (about 100 seconds). It is a constant of this document, not a field of the round file.
- **Confirmations.** The value `confirmations` is the number of blocks above a transaction after which the transaction counts as final.
- **Batch root and leaf list.** A batch root is a record that holds the root of a hash tree over the ballot hashes of a batch (document 2, Section 2.1). The leaf list of a batch root is the ordered list of the ballot hashes under that root, and the batch is the set of ballots whose hashes are in the leaf list. Any party can post a batch root (Section 5).
- **Include.** A party includes a ballot when it puts the ballot hash in the leaf list of a batch root that it posts.
- **Item.** An item of a batch is the byte string whose hash is one leaf of its leaf list. An item is a valid ballot or not, and each party can check its validity from its bytes (document 1, Section 9). The length of a ballot of the round follows from the round file (document 1, Section 13.4).
- **Close.** The close is the block height `close_height` of the round file (Section 2). A batch root is in the round if its block is at or above `open_height` and at or below `close_height`.
- **Root list.** The root list of a round is the list of the batch roots in the round, in the order of their positions on the board (Section 5). R is its length.
- **Receipt.** A receipt for a ballot is an inclusion path from the ballot hash to a batch root in the round, with `confirmations` blocks above the block of that root.
- **Repeat.** A repeat is a valid ballot that has the anonymous tag of a different valid ballot that a clerk holds already. The first-ballot rule of document 6, Section 6.3 states what a clerk does with a repeat.
- **Certificate and certificate part.** The certificate of a trustee is its statement on the board of the batches that it holds. It is a bitmap with one bit for each batch root of the root list. The trustee posts the bitmap as one or more certificate parts (Section 8).
- **Batch root that counts.** A batch root counts when at least f + 1 trustees set its bit in certificates that count (Section 9).
- **Final list.** The final list is the ordered list of the ballots of the batch roots that count, with only the first valid ballot of each anonymous tag (Section 9). The final list hash is the hash of the final list (document 1, Section 13.8).
- **Final height.** The final height is the height F = `close_height` + `close_delay` + `cert_window` (Section 8).
- **Counted list.** The counted list is the final list after each verifier checks it again (document 1, Section 10). The count uses the counted list.
- **Sum.** The sum of a trustee is the list of values that the trustee decrypts from the counted list with its decryption key, published with a decryption proof. The decryption proof shows that the trustee decrypted correctly (document 1, Section 11).
- **Result.** The result is, for each option of each proposal, the combined weight of all votes for that option (document 1, Section 12).
- **Verifier.** A verifier is any party that checks the ballots and the result (document 1).

# Abstract

This document specifies the board of a post-quantum coinholder poll. The board is the public record of the ballots of a round. Every party must read the same ballots in the same order, so that every party computes the same result. This document makes Zcash the board, and it specifies the parties and the records that put the ballots on Zcash.

A ballot is too large for a Zcash transaction, so only hashes go on Zcash. Clerks hold the ballots. Anyone can run a clerk, and no list names them. During the round, any party can post a batch root, which is the root of a hash tree over the hashes of some ballots. A clerk that posts batch roots puts each valid ballot that it receives under one of its roots. A batch root gives a ballot a time and a receipt, but it does not decide whether the ballot counts. During the round, each trustee is a node of the ballot network that receives the ballots from clerks. After the close, it asks for what it lacks, and it posts on the board one certificate that states which batches it holds in full. A batch root counts when at least f + 1 trustees hold its batch. Then at least one honest trustee holds it and serves it to clerks. The final list holds the ballots of the batch roots that count. Each party computes the final list from Zcash and gets the same list.

For the count, the trustees are the only trusted parties, and no clerk is trusted. The administrators are trusted only for the round file (Section 2.4).

This document is document 3 of six draft ZIPs that specify the protocol together:

1. Document 1, the voting layer, specifies the ballot, its proofs, the count, the shared encodings and the suites.
2. Document 2 specifies a generic public log on Zcash: how parties put hashes and short statements on Zcash, and how a reader reads them.
3. Document 3, this document, specifies the board: the round file, the batch roots, the certificates of the trustees, the clerks and the final list.
4. Document 4 specifies the rules for a trustee: its key, its certificate, and how it publishes its sum.
5. Document 5 specifies the coinholder module, which proves the right to vote with Zcash notes.
6. Document 6 specifies the peer-to-peer network between wallets, clerks and trustees.

This document uses the ballot, its validity, the encodings and the suites of document 1, the records of document 2, the trustee rules of document 4, the values of the coinholder module of document 5 and the network of document 6. It requires ZIP 273 [^zip273] for the records.

# Motivation

The present protocol [^voting-circuits] uses a separate vote chain with its own validators as the board. The key holders of the round make the election key on that chain, and the chain verifies their partial decryptions. That design has three limits:

- A threshold of the validators decides which ballots enter. A ballot that they keep out never appears, so no party can show that it existed.
- Each poll needs a chain with its own operators and its own consensus.
- The parties that run the board also hold shares of the decryption key of the round.

A ballot of document 1 is valid by its own proofs, so the board does not need to verify a proof for the other parties. The board needs to give the ballots one order and a time, and it must make their data available to every party.

The design follows from four steps, in this order:

1. **The board is Zcash.** This design adds no new chain and no new validators. Zcash already puts transactions in one order and gives each one a block height, and no party can change a transaction once enough blocks are above it.
2. **The cost of that choice is the size of a ballot.** A full ballot is about 214 kB, measured [^exp-voting]. It does not fit in a Zcash record (Rationale). So only a 32-byte value goes on Zcash: the root of a hash tree over the hashes of some ballots.
3. **So the ballots must be available outside Zcash.** Clerks hold them. Anyone can run a clerk, so no party decides who may hold or serve ballots.
4. **So the parties need a public way to agree on which ballots are available.** The trustees state it. Each trustee receives the ballots from clerks and states on the board which batches it holds in full. A batch counts when at least f + 1 trustees hold it, so at least one honest trustee holds it and serves it.

The trust that follows is the trust that the decryption already needs: at most f dishonest trustees. No clerk is trusted. A ballot is encrypted and its tag is anonymous, so a clerk cannot select ballots by their vote or by their voter. A wallet can use several clerks, anyone can run a clerk, and a wallet can post a batch root over its own ballot.

# Requirements

The board has five goals:

- (a) **Agreement.** All parties agree on the final list and on its order.
- (b) **Data.** The data of each ballot of the final list is available to every party.
- (c) **No censorship.** A valid ballot that clerks hold and that is under a batch root in the round is counted, unless T trustees work together.
- (d) **Conclusion.** The round has a result, unless more than f trustees are absent or dishonest.
- (e) **No wait.** A voter makes one ballot and waits for no other step. The voter gets a receipt within one posting window of a clerk plus `post_margin` plus `confirmations` blocks.

The table in the Security and privacy considerations gives the assumption of each goal.

The board also meets these requirements:

- No trustee gets data from a wallet.
- A clerk holds no decryption key.
- A voter pays no fee, unless its wallet posts a batch root over its own ballot (Section 6).
- No party needs permission to run a clerk or to post a batch root.

# Non-requirements

- The board does not guarantee that a ballot is valid. Each party verifies each ballot of the final list itself.
- The board does not keep secret the time at which a clerk got a ballot. The batch roots show that time, to one posting window or less.
- The board does not count a ballot that no clerk holds. A ballot is too large for Zcash, so a party outside Zcash must hold it (Rationale).

# Specification

## 1. Ballots on the board

This section states what the board orders. The board orders ballots. A ballot is valid by the rule of document 1, Section 9. Document 1, Section 13.4 defines its ballot hash. The board holds only batch roots over ballot hashes, and the certificates of the trustees.

The sum of a trustee is not data of the board. Each trustee publishes its sum and its decryption proof at its own domain (document 4, Section 7). A sum needs no position on Zcash, because each set of T valid sums gives the same result (document 1, Section 12).

## 2. Round configuration and the round file

This section specifies the round file: the fields that this document adds, how the administrators and the trustees build the file, how a wallet or a clerk accepts it, and its encoding. This document adds the fields in the table below to the round file. Section 2.5 gives the encoding of all fields.

| Field | Meaning | Value |
|---|---|---|
| `round_address` | The transparent Zcash address to which each record of the round pays (document 2, Section 3) | |
| `record_amount` | The amount that each record pays to `round_address`, in zatoshis (document 2, Section 3) | P20: 100 |
| `close_delay` | The number of blocks after `close_height` before the certificate window (Section 7) | P13: 24 blocks (10 minutes) |
| `cert_window` | The number of blocks of the certificate window (Section 8) | P14: 48 blocks (20 minutes) |
| `confirmations` | The number of blocks above a record after which the record counts as final (document 2, Section 4) | P15: 24 blocks (10 minutes) |
| `sum_deadline` | The number of blocks after the final list is fixed within which a trustee publishes its sum (document 4, Section 4) | P17: 3,456 blocks (24 hours) |
| `retention` | The number of blocks after the final height during which a clerk serves the data of the round (document 6, Section 7) | P19: 103,680 blocks (30 days) |

The times in this document use the Zcash block target spacing of 25 seconds, which ZIP 218 set in NU7 [^zip218]. This document requires ZIP 273 [^zip273], because the records of document 2 use the post-quantum transparent inputs of ZIP 273. The field `w_max` of the round file is the value W_max of document 1, Section 1: the largest possible value of all weights of a round added together.

The round file names no clerk. The batch size and the posting window of a clerk are settings of the clerk, not fields of the round file (Section 5).

### 2.1 The static file and the round file

A round file has two parts, because the administrators know some values before the trustees act, and each trustee adds its keys after that.

- The **static file** holds each value that is known before the trustees act. These are the fields of document 1, Section 2, the fields of the table above, and the fields of the authentication module (document 5, Section 1). For each trustee, the static file gives its number i and one domain name. `config_id` is H over the encoding of the static file (Section 2.5).
- A **trustee block** is the output of one trustee in the setup. It holds `config_id`, the number i, the domain name, the public key t_i, the key signature (document 1, Section 4) and the Bonsai public key of the board receiver of the trustee. The key signature proves that the trustee holds the decryption key of t_i. A trustee block also holds the values of the authentication module that the trustee computes from Zcash. For the coinholder module, these are the two snapshot roots (document 5, Section 1).
- The **round file** is the static file, followed by the N trustee blocks in the order of i. `round_id` is H over the encoding of the round file.

As a result, the round file holds the name of the suite (`vote_protocol`) and the digest of each verifying key (`circuit_keys`, document 1, Section 15).

The administrators sign the static file and the round file. The signature scheme is post-quantum. It is open parameter P10, and the proposal is ML-DSA-65 [^fips204] with a threshold of 2 of 3 administrators.

The static file and the round file are public files, and they can be in a public Git repository. The safety of a round does not depend on where the files are, because a wallet checks the signatures and the confirmations of Section 2.3.

### 2.2 The setup

The setup turns the static file into the round file. These are its steps:

1. The administrators publish the static file and its signatures at a public URL, the URL of the round (Section 2.5).
2. Each trustee runs the setup program with that URL (document 4, Section 2). The program does these things:
   - It fetches the static file with an outgoing connection, and it verifies the signatures of the administrators.
   - It verifies that its own domain name is in `trustees` one time, and it reads its number i.
   - It verifies the parameters of the authentication module against its own Zcash node, and it computes the values of the authentication module. It stops if a check fails.
   - It makes the round key, the key signature and the Bonsai key of its board receiver.
   - It stores the decryption key and the Bonsai secret key, and it prints the trustee block.
3. The operator of the trustee gives the block to the administrators. The operator can use any channel, because the block is public and each party can check it.
4. The administrators build the round file from the N blocks, sign it and publish it. Any party can build the same file from the same blocks. The build fails if a block is invalid, or if two blocks hold different values of the authentication module. In that case the blocks show which trustee computed different values.
5. Each trustee runs the confirm program with the URL of the round file. The program verifies that the static part is unchanged and that its own block is the block that it printed. It verifies each other block and the values of the authentication module. Then it prints `round_id`.
6. The operator publishes `round_id` at the confirmation path of document 4, Section 7, under its domain name.

A trustee MUST confirm one `round_id` at most for one `config_id`. The confirm program stores the confirmed value and refuses to confirm a second one.

The setup MUST end before `open_height`. If a trustee gives no block or no confirmation by then, the round does not start. The administrators then publish a new static file with a different list of trustees and new heights.

### 2.3 The acceptance of a round file

A wallet or a clerk uses a round only after it accepts the round file. A wallet or a clerk accepts a round file if all of these checks pass. If a check fails, the party refuses the round file and reports the failure named in the check.

1. The static file and the round file have valid signatures of a threshold of the administrators, under keys that the party holds. Otherwise the failure is *invalid signature*.
2. The round file decodes by Section 2.5, and its static part is the static file. Otherwise the failure is *malformed round file*.
3. The party knows the suite and the authentication module (document 1, Section 15). Otherwise the failure is *unknown suite* or *unknown authentication module*.
4. Each of the N domain names of `trustees` serves, at the confirmation path, the value `round_id` of this round file (document 4, Section 7). Otherwise the failure is *missing confirmation of trustee i*.

- A wallet MUST make the requests of rule 4 through a relay. If it did not, the operators of the trustees would see the network address of a voter.
- A wallet MUST NOT make a ballot before it accepted the round file.
- A clerk MUST also verify each key signature, and it MUST compute the values of the authentication module itself (document 5, Section 1).
- A wallet MAY omit the verification of the key signatures, because each trustee verified them before its confirmation.

### 2.4 What each check gives

This table states which attack each check of Section 2.3 stops, and what the check assumes.

| Check | It stops | Its assumption |
|---|---|---|
| The signatures of the administrators | A party that gives a wallet false trustee keys | A post-quantum signature. The administrators at the threshold are honest. |
| The N confirmations at the domain names | Administrators that put false keys in the round file. Two round files for one static file. | The TLS certificate of each domain. It is classical today. |
| The key signature | A trustee that builds its key from the keys of the others | The key signature scheme (document 1, Section 4.1) |

The only key of a trustee for the vote is its round key. Its board receiver serves only to post its certificate in this round.

### 2.5 The encoding of the round file

This section gives the bytes of the static file, of a trustee block and of the round file. The encoding follows the conventions of document 1, Section 13.1. The static file is this sequence of fields:

| Field | Encoding |
|---|---|
| Magic | 8 bytes, ASCII `ZPQROUND` |
| Format | u8, value 1 |
| `vote_protocol` | text (the suite name) |
| `title` | text, for people |
| `proposals` | list of: identifier (text), D (u8), question (text), D option names (each a text) |
| `open_height`, `close_height` | u32, u32 |
| `n`, `f` | u8, u8 |
| `trustees` | list of n entries: i (u16), domain name (text). The entries are in the order of i, from 1. |
| `auth_plugin` | identifier (text), then the parameters of the authentication module (u32 length, then the bytes of document 5, Section 1) |
| `w_max` | u64 |
| `round_address` | u8 kind (0: P2PKH, then 20 bytes; 1: ZIP 273 receiver, then 33 bytes) |
| `record_amount` | u64 |
| `close_delay`, `cert_window`, `confirmations`, `sum_deadline`, `retention` | u32 each, in this order |
| `circuit_keys` | list of: name (text), digest (32 bytes) |

In this table, D is the number of options of a proposal, n is the number of trustees N, and f is the largest number of dishonest or absent trustees (document 1, Section 1).

`config_id` = H(`ZPQ_config______`, the encoding of the static file).

A trustee block is this sequence:

| Field | Encoding |
|---|---|
| Magic | 8 bytes, ASCII `ZPQTRUST` |
| `config_id` | 32 bytes |
| i | u16 |
| Domain name | text |
| t_i | k ring elements of 6-byte coefficients |
| Key signature | the fixed length of the suite |
| Board receiver | the Bonsai public key of 40 bytes (document 2, Section 5) |
| Values of the authentication module | u32 length, then the bytes of document 5, Section 1 |

In this table, k is the rank of the module lattice of the encryption (document 1, Section 1). The board receiver of trustee i is the ZIP 273 receiver of that Bonsai public key (document 2, Section 5).

The round file is the encoding of the static file, followed by the N trustee blocks in the order of i, with no other byte. `round_id` = H(`ZPQ_round_______`, the encoding of the round file).

A trustee prints its block as text. The text is the line `-----BEGIN ZPQ TRUSTEE BLOCK-----`, then the base64 encoding of RFC 4648 [^rfc4648] in lines of 64 characters, then the line `-----END ZPQ TRUSTEE BLOCK-----`. The text form is for transport only. The bytes of the block are the binary encoding.

A signature of the administrators signs the message `ZPQ-admin-sig-v1` (16 ASCII bytes) || `config_id`, or the same prefix || `round_id`. A signature file is a list of entries. Each entry is an administrator number (u8) and a signature (u32 length, then the bytes).

The administrators publish four files under the URL of the round: `static.bin`, `static.sig`, `round.bin` and `round.sig`.

Rules:

- A decoder MUST refuse a field out of range. These are the cases:
  - n is not the number of trustees, or 2·f ≥ n;
  - D is outside 2 to 8;
  - `close_height` ≤ `open_height`;
  - `close_delay` < `confirmations`.
- The encoding is canonical, so two parties with the same static file and the same N blocks get the same bytes.

## 3. The suite of a round

Document 1, Section 15 specifies the suites. A wallet, a clerk and a trustee MUST refuse a round file with an unknown suite or an unknown authentication module.

## 4. The records of the round

This section applies the generic log of document 2 to a round. All records of a round use the values in this table:

| Value of document 2 | Value of this document |
|---|---|
| Application identifier | `round_id` |
| Application address | `round_address` |
| Named parties | The trustees, each one by its board receiver (Section 2.5) |
| Record kinds | Batch roots (Section 5) and certificate parts (Section 8) |
| `confirmations` | The field `confirmations` of the round |
| Tree hash | The H of the suite, with the labels of document 2, Section 2.1 |
| `record_amount` | The field `record_amount` of the round |
| `max_leaves` | 50,000 (P22) |

- A party MUST post its records in the version of the log layer (document 2, Section 6) that the suite names.
- The value `max_leaves` is fixed by this table. It is not a field of the round file.
- The data of a record holds nothing about a ballot except, through a batch root, its ballot hash.
- A party that posts a record follows the rules of document 2, Section 2 for its expiry height, and for a record that it posts again.

## 5. Batch roots

This section states how ballot hashes reach the board while the round is open. Any party can post a batch root. A batch root is in the round if its block is at or above `open_height` and at or below `close_height`. The root list is the list of the batch roots in the round, in the order of their positions on the board (document 2, Section 4).

A party that posts a batch root follows these rules:

1. It MUST include only ballots that it holds and that are valid (document 1, Section 9).
2. It MUST NOT include a ballot two times in one leaf list.
3. It MUST NOT include a repeat. The first-ballot rule of document 6, Section 6.3 defines a repeat, and it states which repeats a clerk still fetches and serves.
4. It MUST publish the leaf list of each batch root on the network when it posts the root (document 6, Section 5). A wallet does it through the interface for wallets (document 6, Section 12.4).
5. It MUST give each ballot of its leaf lists to clerks, so that the trustees can fetch it (document 6, Section 7).

A clerk that posts batch roots also follows these rules:

- It SHOULD include each valid ballot that it holds and that is in none of its batch roots, apart from rule 3. These are its pending ballots. This holds also when other parties included the ballot.
- It SHOULD post a batch root as soon as it holds `batch_size` pending ballots. The recommended setting is `batch_size` = 1 (P11), so that each ballot gets its batch root at once.
- It SHOULD post a batch root with a pending ballot at most `posting_window` blocks after it got the ballot. The recommended setting is 24 blocks (P12).
- A batch root holds its pending ballots in the order of their arrival, up to `max_leaves`.
- It serves the leaf list of each root that it posted to its peers (document 6, Section 7).

`batch_size` and `posting_window` are settings of a clerk. They are not fields of the round file.

A party that writes on the board accepts no connection. A trustee MUST NOT accept a connection, and a clerk that posts batch roots SHOULD accept no connection. A clerk that posts batch roots opens connections to other clerks and receives the ballots from them, for two reasons: its Zcash key is then on a machine that the internet cannot reach, and the party that writes on the board has no contact with a wallet. The clerk software does this by default when its operator starts it with a Zcash key. On the network, such a clerk looks like any other clerk, and no message says that a clerk posts batch roots.

A party posts each batch root early enough for its record to be in a block at or below `close_height`. A batch root that a party posts in the last `post_margin` blocks before `close_height` can be in a later block, and then it is not in the round.

A batch root gives a ballot a time and a receipt, but it does not decide whether the ballot counts. The certificates of the trustees decide which batch roots count (Sections 8 and 9).

## 6. Batch roots of a wallet

A wallet can put the hash of its own ballot on the board without a clerk.

- A wallet MAY post a batch root whose leaf list holds only the ballot hash of its own ballot (document 2, Section 2.1).
- A wallet MUST pay for that batch root from the shielded pool, so that no address of the voter appears.
- A wallet that posts such a batch root MUST also send its ballot to clerks, so that the trustees can fetch it (Section 10).
- Such a batch root is a batch root like any other. It counts by the rule of Section 9.

## 7. The close

The close ends the round for batch roots. After the close, the board waits `close_delay` blocks before the trustees read the root list, so that the last batch roots are in blocks and their data reaches the clerks.

- Only batch roots in blocks at or above `open_height` and at or below `close_height` are in the round. A batch root in a later block is not in the round.
- After `close_height`, each trustee waits until the tip of its Zcash node is above `close_height` + `close_delay`. Then it reads the root list and asks its peers for the leaf lists and items that it does not hold yet (document 4, Section 4). Document 6, Section 11 states the network assumption that this needs.

A clerk that posts batch roots posts a root at the latest `posting_window` blocks after a ballot arrives, with the recommended setting (Section 5). A posted record is in a block only some blocks later, and this document assumes `post_margin` blocks for this. So a ballot that reaches the clerks less than `posting_window` + `post_margin` blocks before `close_height` can miss every batch root in the round. With `batch_size` = 1, a clerk posts at once for each ballot, so for such a clerk this risk comes only from the last `post_margin` blocks. For this reason a wallet sends its ballot early, and it shows the voter the time of the close (Section 10).

## 8. Certificates

After the close, each trustee states on the board which batches it holds in full. This statement is its certificate.

- The certificate window holds the blocks above `close_height` + `close_delay`, and at or below the final height F = `close_height` + `close_delay` + `cert_window`.
- `close_delay` MUST be at least `confirmations`, so that the root list cannot change after a trustee reads it. A round file that breaks this rule is invalid (Section 2.5).
- The bitmap of a trustee has R bits, one for each batch root of the root list, in order. Bit r is the bit (r mod 8) of byte floor(r / 8), with bit 0 the least significant bit, and bit r concerns the batch root at index r of the root list, from 0.
- A trustee MUST set bit r if and only if it holds a leaf list that gives root r and, for each hash of that leaf list, it holds the item that gives this hash. The leaf list has at most `max_leaves` hashes and no repeated hash (document 2, Section 2.1). An item can be a valid ballot or not. Validity does not change the bit, because each party can check it from the bytes and leaves out the invalid ballots later (Section 9). So a batch with an invalid ballot still counts, and only the invalid ballot is left out.
- The bitmap has ceil(R / 8) bytes, and the unused bits are 0. If R is 0, the bitmap has one byte with the value 0.
- A trustee posts its bitmap as certificate parts. The payload of a certificate part is the part index (u16), the part count (u16), then 1 to 38 bytes of the bitmap. The part count is ceil(ceil(R / 8) / 38), and at least 1. Part k holds the bytes 38·k to 38·k + 37 of the bitmap. The last part holds the remaining bytes. One part covers 304 batch roots.
- A certificate part of trustee i is valid only if its transaction spends an output of the board receiver of trustee i (document 2, Section 5).
- A trustee MUST post each of its certificate parts in the certificate window. A trustee posts its parts as early in the window as its fetch of the batches allows, so that each record is in a block before the window ends.

A reader MUST ignore a certificate part in each of these cases:

- its block is outside the certificate window;
- its part count is not the part count for R;
- its part index is not below its part count;
- its length does not fit its index;
- an unused bit of the last part is not 0;
- it is not from the board receiver of a trustee.

A reader first drops each part that it MUST ignore by the list above. Then, for one trustee and one part index, only the first remaining part on the board counts. The order is the order of document 2, Section 4. Because of the replacement rule of document 2, Section 2, two parts with the same index come only from a faulty trustee.

The certificate of a trustee counts if each of its parts counts. If one part is missing at the height F, the trustee has no certificate, and it sets no bit.

A trustee is a node of the ballot network, and it announces and serves each batch that it holds on its connections to clerks (document 4, Section 4). So a batch that an honest trustee holds is available to the other parties.

## 9. The final list

The final list is the list of the ballots that the board gives to the count. Each party computes it in the same way, and each verifier checks it again in document 1, Section 10.

A batch root counts if at least f + 1 trustees set its bit in certificates that count. With at most f dishonest trustees, at least one honest trustee holds each batch that counts.

The final list holds the ballots of the batch roots that count. A party makes it in this way:

1. It orders the ballots behind these batch roots by their positions (document 2, Section 4). The position of a ballot is the position of its batch root on the board, then the index of the ballot in the leaf list. A ballot that is under two of these batch roots or more takes its earliest position.
2. It leaves out each invalid ballot.
3. For each anonymous tag, it keeps only the first valid ballot.

The final list is fixed when the block at the final height F has `confirmations` blocks above it. The final list hash is the hash of document 1, Section 13.8.

Each party computes the final list from Zcash and from the batches. All parties get the same final list, for two reasons:

- The batch roots and the certificates are on Zcash, so all parties get the same batch roots that count.
- If at most f trustees are dishonest, an honest trustee holds each batch that counts and serves it to clerks. So each party can get each leaf list and each ballot of the final list.

The counted list of document 1, Section 10 is made from the final list.

If no batch root counts, the final list is empty. The round then has no result, and each clerk reports it.

## 10. Wallets

This section gives the steps of a wallet, from the round file to the result. A wallet does these steps:

1. It accepts the round file (Section 2.3).
2. It makes its ballot (document 1, Section 6).
3. It sends the ballot to two or more clerks with different operators, through the interface for wallets of document 6, Section 12. The network passes the ballot on to the clerks that post batch roots.
4. It shows "sent" when one clerk answered that it stored the ballot (document 6, Section 12).
5. It asks any clerk for a receipt (document 6, Section 12). It verifies the inclusion path of its ballot hash (document 2, Section 2.1) against a batch root that it reads from Zcash (document 2, Section 4). It shows "confirmed" when it has a receipt.
6. If the ballot has no receipt after `posting_window` + `post_margin` + `confirmations` blocks, with the recommended `posting_window` of Section 5, it sends the ballot to other clerks, or it posts a batch root over its own ballot (Section 6). In both cases the ballot itself goes to clerks, so that the trustees can fetch it. It SHOULD tell the voter.
7. After the final list is fixed, it checks that its ballot hash is in the final list. It reads the result (Section 11).

- A wallet MUST NOT send a ballot to a trustee.
- A wallet MUST show the voter the expected time of `close_height`, because a ballot sent late can miss the close (Section 7).
- A wallet SHOULD send its ballot at least `posting_window` + `post_margin` blocks before `close_height`.

A wallet also follows these rules, which limit what a clerk can link:

- A wallet MUST send its ballot, and make each request of a round, through a relay that hides its IP address from the clerk (document 6, Section 9.2).
- A wallet SHOULD use different clerks for the private queries of the authentication module and for its ballot. For the coinholder module, these queries are the PIR queries of document 5, Section 6.
- A voter with more than one right to vote SHOULD send its ballots at different times.

A wallet reads the result from two or more clerks. If two clerks give different results, the wallet MUST show that fact.

## 11. Clerks

A clerk keeps a copy of the data of the round, passes it on, and computes the result. During the round, a clerk does these things:

1. It follows the batch roots and the certificate parts at `round_address` on Zcash (document 2, Section 4).
2. It is a node of the network (document 6). It gets ballots from wallets, from other clerks and from trustees, and it passes on each valid ballot to other clerks (document 6, Section 6).
3. It gets the leaf list of each batch root in the round. It gets each ballot whose hash is in such a leaf list, if it does not hold that ballot.
4. It verifies a ballot before it stores or passes it on (document 1, Section 9).
5. It MUST NOT pass on an invalid ballot. It does not announce an invalid ballot, and it does not include one in its own batch roots.
6. It serves each ballot and each leaf list that it holds to any party, for the time of `retention` (document 6, Section 7). When it sees a batch root on the board and does not hold its leaf list, it asks its peers for it (document 6, Section 6.4). It serves the leaf list of a batch root that it holds and a receipt for each ballot of it, so a wallet can ask any clerk for its receipt (document 6, Section 12).
7. It keeps and serves each item that is under a batch root in the round and that has the length of a ballot, also when the item is not a valid ballot (document 6, Sections 6.1 and 7). So a trustee can hold each item of a batch, and the batch can count.

After the close, a clerk does these things:

1. It reads the certificates (Section 8), and it computes the batch roots that count and the final list (Section 9).
2. It fetches the sums of the trustees (document 4, Section 7). It does the steps of a verifier in document 1, Section 12, and it serves the result (document 6, Section 12).

A clerk SHOULD publish a report of each of these events:

- a ballot that it holds is missing from the final list, although the ballot is valid and under a batch root in the round;
- it cannot get the leaf list or the ballots of a batch root in the round;
- a trustee posted no certificate that counts, or published no valid sum by its deadline.

No party needs to trust a clerk. A party checks a ballot against its ballot hash, a leaf list against its root on Zcash, and a result against its proofs. The batch roots and the certificates are on Zcash. So the only harm that one dishonest clerk can do to the data of the round is to withhold it or to drop a ballot. The privacy risk of the network address of a wallet is in the Security and privacy considerations.

## 12. The network

Document 6 specifies the network: the roles, the discovery of clerks, the transport, the messages, the relay rules, the limits and the network assumption. A wallet, a clerk and a trustee MUST implement it for their role.

## 13. Cost

This section gives the fees of a round and who pays them. Each record costs about 0.0005 ZEC (document 2, Section 7). A further proposal adds no record, because one ballot covers each proposal.

- A party that posts a batch root pays its fee. Nobody has a duty to post. A voter pays nothing, unless its wallet posts a batch root over its own ballot.
- A trustee pays about 0.0005 ZEC for each certificate part. One part covers 304 batch roots, so a root list of R batch roots costs each trustee ceil(ceil(R / 8) / 38) parts, and at least 1.

Example with 400 ballots. A clerk that posts batch roots with `batch_size` = 1 posts 400 roots for about 0.2 ZEC. Then R is 400, the bitmap has 50 bytes, and each trustee posts 2 certificate parts for about 0.001 ZEC.

Example with 10,000 useless batch roots. A party that posts 10,000 batch roots over nothing useful pays about 5 ZEC. Then R is 10,400 with the 400 roots of the ballots. The bitmap has 1,300 bytes, and each trustee posts 35 certificate parts for about 0.0175 ZEC. Each useless root also costs each trustee one attempt to fetch its leaf list.

A larger round can group ballots. A larger `batch_size` lowers the number of records, and `posting_window` then sets the longest wait for a receipt. With a large `batch_size`, the largest cost of one clerk in a round of three weeks (72,576 blocks) depends only on the posting window. The table assumes the worst case, in which the clerk never reaches `batch_size` and posts one batch root at the end of each posting window:

| `posting_window` | Batch roots at most | Largest cost of a clerk at 0.0005 ZEC |
|---|---|---|
| 10 minutes (24 blocks) | 3,024 | about 1.5 ZEC |
| 1 hour (144 blocks) | 504 | about 0.25 ZEC |
| 6 hours (864 blocks) | 84 | about 0.04 ZEC |

Neither value delays a vote, because a voter sends its ballot at once. The two values set how soon a voter sees its receipt on Zcash. So they set how soon a voter can see that a clerk left out its ballot, and send the ballot again.

## 14. Timing and a worked example

This section gives each height of a round, and an example with the proposed values. The value `snapshot_height` is the height at which the coinholder module counts the notes, and `snapshot_depth` is the number of blocks between the snapshot and the earliest start of the setup (document 5, Section 1). Each height of a round follows from the round file and from the recommended `posting_window`:

| Name | Height | Meaning |
|---|---|---|
| `snapshot_height` | From the authentication module | The notes are counted at this height (document 5) |
| Setup | From `snapshot_height` + `snapshot_depth` to `open_height` | Trustee blocks, round file, confirmations (Section 2.2) |
| `open_height` | From the round file | The first block of a batch root in the round |
| Last safe send | `close_height` − `posting_window` − `post_margin` | A wallet SHOULD send before this height |
| `close_height` | From the round file | The last block of a batch root in the round |
| Close delay | `close_height` + 1 to `close_height` + `close_delay` | The last batch roots get into blocks, and their data reaches the clerks |
| Certificate window | `close_height` + `close_delay` + 1 to F | Each trustee fetches the batches and posts its certificate parts |
| Final height F | `close_height` + `close_delay` + `cert_window` | The last block of the certificate window |
| Final list fixed | F + `confirmations` | The final list cannot change |
| Sum deadline | F + `confirmations` + `sum_deadline` | Each trustee publishes its sum by this height (document 4, Section 4) |
| Last height of the round | `close_height` + `close_delay` + `cert_window` + `confirmations` + `sum_deadline` | The last height for the sums. Each party computes it from the round file before the round starts |
| End of retention | F + `retention` | Clerks MAY delete the data of the round |

Each height of the table follows from the round file: the end of the round (`close_height`), the start of the certificate window (`close_height` + `close_delay` + 1), the final height F, the height at which the final list is fixed (F + `confirmations`), and the last height for the sums (F + `confirmations` + `sum_deadline`). Only the recommended `posting_window` of the last safe send is a setting of a clerk. So each party knows the exact end of the round before the round starts.

Worked example with the proposed values and blocks of 25 seconds (all heights are examples):

| Event | Height | Time from the open |
|---|---|---|
| `snapshot_height` | 3,900,000 | about 69 hours before |
| Earliest setup (`snapshot_depth` = 100, P16) | 3,900,100 | |
| `open_height` | 3,910,000 | 0 |
| Last safe send (`posting_window` = 24, `post_margin` = 4) | 3,982,548 | 21 days less 11 minutes and 40 seconds |
| `close_height` (21 days = 72,576 blocks) | 3,982,576 | 21 days |
| End of the close delay (24 blocks) | 3,982,600 | + 10 minutes |
| Certificate window (48 blocks) | 3,982,601 to 3,982,648 | + 10 to 30 minutes |
| Final list fixed (`confirmations` = 24) | 3,982,672 | + 40 minutes |
| Sum deadline (3,456 blocks) | 3,986,128 | + about 24.7 hours |
| End of retention (103,680 blocks after F) | 4,086,328 | + about 30 days |

## 15. Role procedures

This section gives the work of each role as a sequence of states.

### 15.1 Clerk

A clerk has these states. It moves to the next state when the tip of its Zcash node reaches the height of that state.

| State | From the height | What it does | On an error |
|---|---|---|---|
| Setup | Before `open_height` | It accepts the round file (Section 2.3). It connects to the network (document 6). | If the round file is not accepted, the clerk stops and reports the failure of Section 2.3. |
| Open | `open_height` | It verifies, stores and passes on ballots (Section 11). If it posts batch roots, it includes ballots and posts roots (Section 5). It serves leaf lists, ballots and receipts. | For an invalid ballot, it refuses the ballot (document 6, Section 5). For a record that does not get into a block, it posts the record again after its expiry height, with a higher fee, by the rules of document 2, Section 2. |
| After the close | `close_height` + 1 | It accepts no ballot that is under no batch root in the round. It gets each leaf list and each ballot of each batch root in the round, and it accepts them also from trustees. | For a leaf list or a ballot that it cannot get, it asks other clerks. |
| Final | F + `confirmations` | It computes the batch roots that count, the final list (Section 9) and the result (document 1, Section 12). It serves ballots, leaf lists and the result. | If it has fewer than T valid sums by the sum deadline, it reports the trustees with no valid sum. |
| Done | F + `retention` | It MAY delete the data of the round. | |

### 15.2 Trustee

Document 4, Section 8 gives the states of a trustee. During the round, a trustee is a node of the ballot network: it opens connections to clerks, accepts none, receives and stores each ballot, and announces and serves what it holds (document 6, Section 10). It posts no batch root. On the board, a trustee posts its certificate parts in the certificate window (Section 8), and it reads the certificates of the other trustees to compute the final list (Section 9).

### 15.3 Wallet

Section 10 gives the steps of a wallet. Document 6, Section 9 gives its network rules.

# Conformance by role

This table lists the sections that each role implements.

| Role | Sections that it implements |
|---|---|
| Wallet | 1, 2.3, 2.5 (decoder), 3, 5 (rules 1 to 5, for its own batch root), 6, 7, 9, 10, 12, 14 |
| Clerk | 1 to 5, 7 to 9, 11, 12, 13, 14, 15.1 |
| Trustee | 2 (setup and confirmation), 2.5, 3, 4, 7, 8 (writer), 9, 12 as a node, 14. Document 4 gives its rules. |
| Administrators | 2.1, 2.2, 2.5 |
| Verifier of a result | 2.3, 4, 7 to 9, 14 |

- A party that posts a batch root MUST follow each MUST of Section 5.
- A trustee MUST follow each MUST of Section 8.
- A clerk MUST compute the final list by Section 9, from Zcash and from data that it verified.
- A wallet MUST send its ballot by Section 10, step 3.

# Test vectors

An implementation needs the vectors below. A reference implementation is to produce the values, and this document gives none of them.

1. A static file, its encoding and `config_id`; three trustee blocks with their text form; the round file and `round_id`.
2. Round files that a decoder MUST refuse: f ≥ n, 2·f = n, D = 9, `close_delay` < `confirmations`, a trailing byte.
3. A certificate in 1 part for 5 batch roots with bits 0, 2 and 4 set, and a certificate in 3 parts for 700 batch roots. Parts that a reader MUST ignore: an unused bit set, a wrong length, a wrong part count, a part index equal to its part count, and a part that does not spend from a board receiver.
4. A missing part, and the result that the trustee has no certificate. Two parts with the same index, and the result that the first one counts.
5. A root list, leaf lists and certificates of 5 trustees with f = 2. The outputs are the batch roots that count, the final list in order and the final list hash. The set includes a root with exactly f bits, a root with f + 1 bits, a ballot under two roots, a repeated anonymous tag, an invalid ballot under a root that counts, and a certificate part outside the window.
6. The heights of Section 14 for a second set of round values.
7. A batch root with one leaf whose item no party serves, and the result that no trustee sets its bit and the root does not count.

# Rationale

The design reasoning follows the order of the Motivation.

- **Zcash is the board.** Zcash already puts transactions in one order and gives each one a block height, and no party can change a transaction once enough blocks are above it. A new chain for each poll needs its own operators and its own consensus. The present protocol uses such a chain, and it stays the fallback.
- **Only hashes go on Zcash.** One ballot with its proofs is about 214 kB [^exp-voting]. A Zcash record holds 80 bytes of data (document 2, Section 2.3). So only a 32-byte root goes on Zcash, and a party outside Zcash must hold the ballots.
- **Anyone can run a clerk.** A clerk has no power over the count, so it needs no permission. A clerk can drop a ballot, but it cannot aim at a voter or an option, because a ballot is encrypted and its tag is anonymous. A wallet uses more than one clerk, and it can post a batch root over its own ballot.
- **The trustees state which batches they hold.** The design must decide in public which batches are available to everyone. The trustees are already trusted: T of them can decrypt one ballot, and more than f absent trustees stop the result. So a rule that uses them for availability adds no new trust assumption. With f + 1 bits, at least one honest trustee holds each batch that counts and serves it.
- **A bitmap of the whole root list.** Each bit refers to a batch root on Zcash, so a trustee cannot state a list that differs from the board. Every party reads the same certificates, so every party gets the same batch roots that count. The bitmap grows with the number of roots, and certificate parts keep each record within the limit of document 2.
- **The trustees post after the close delay.** A batch root posted just before `close_height` must be in a block, and its data must reach the clerks, before the trustees read the root list. The close delay gives that time (document 6, Section 11).

Designs that were not selected:

- **A fixed list of clerks with a majority vote.** In this design, the round file names a fixed set of clerks, and each clerk states with a bit which lists of other clerks it holds; a list counts with a majority of the clerks. The party that chooses the list of clerks holds power over who may keep the ballots. The design also adds a second trust assumption, a majority of honest clerks, next to the trust in the trustees.
- **A ballot written in full on Zcash, as an emergency exit.** In this design, a wallet writes its whole ballot in the memo fields of shielded outputs. The outputs go to a round address with a public viewing key. A ballot of 213,789 bytes needs 419 memos of 511 bytes [^zip302], so 419 Orchard actions of about 3,156 bytes each. That is about 1.3 MB. It is more than the 330 shielded actions of a block [^zip218] and more than the relay limit of 320,000 bytes for one transaction [^zip273]. It needs at least five transactions in two blocks. The fee is about 0.021 ZEC for each ballot, at 5,000 zatoshis for each action [^zip317]. 400 ballots would fill more than 500 blocks of shielded space. This design was rejected for that reason.
- **Trustees that each decide alone which ballots are available.** In this design, each trustee decrypts the ballots that it holds, with no statement on Zcash. A ballot shown late, or to some trustees only, makes the trustees decrypt different lists. Their sums then do not combine, and the difference between two sums shows a vote. The certificates make that decision one public decision on Zcash.
- **A root over all the ballots that a trustee holds.** In this design, each trustee posts one root over the ballots that it holds, and the root that f + 1 trustees post gives the final list. A dishonest party can release one ballot late, to some trustees only. Then the sets of ballots of the honest trustees differ, and no root gets enough votes. In this document, a trustee states only which batch roots of the board it holds, and each root is already fixed on Zcash.
- **Data availability sampling.** With sampling, each party checks for itself that the data is available. Two parties can get different answers, so a decision on the list still needs a vote of named parties. For a poll, each party can download all data: about 86 MB for 400 ballots.
- **A challenge game on Zcash.** In this design, a party disputes a missing ballot on Zcash, and the trustees answer the dispute. That needs a period for the answers after each dispute.

Other choices:

- **Batch roots during the round.** One batch root gives a time and a receipt for many ballots. Its leaf list is not on Zcash, so a reader cannot count from Zcash alone the ballots that a root covers (document 2, Rationale). Here no decision depends on the content of a root, except through the certificates, and the certificates are on Zcash.
- **The batch size and the posting window are settings of a clerk.** A smaller batch size and a shorter window give a faster receipt and cost the clerk more (Section 13). Each clerk chooses, and the board does not depend on the choice.
- **One ballot for each anonymous tag.** A party that posts a batch root includes no repeat (Section 5, rule 3). Document 6, Rationale gives the reason for the first-ballot rule.
- **The round file in binary.** One canonical encoding gives one `round_id`. The text form of a trustee block is for transport only.

# Security and privacy considerations

- **The goals and their assumptions.** This table states what each property needs. Only the trustees are trusted, and no clerk is trusted.

  | Property | It holds unless |
  |---|---|
  | No party reads a single vote | T trustees work together |
  | A ballot that clerks hold and that is under a batch root in the round is counted | T trustees work together |
  | Each counted ballot is available to every party | More than f trustees are dishonest |
  | The round has a result | More than f trustees are absent or dishonest |
  | The result is correct | Never, because each sum has a proof, and anyone computes the result again |

  Goals (a), (b), (c) and (d) of the Requirements follow from this table and from the network assumption of document 6, Section 11. Goal (e) needs one clerk that posts batch roots and that gets the ballot, or a wallet that posts its own batch root.
- **The network assumption.** The rows on counting and availability need the assumption of document 6, Section 11. The network brings each leaf list and each ballot of a batch root in the round to each honest trustee before it must post its certificate. If the time is too short, an honest trustee does not set the bit of that root.
- **A ballot near the close.** A ballot under a batch root in a block after `close_height` does not count. Section 7 explains why a ballot that arrives less than `posting_window` + `post_margin` blocks before `close_height` can miss the close.
- **A clerk that drops a ballot.** A clerk can drop a ballot or leave it out of its batch roots. It cannot aim at a voter or an option, because a ballot is encrypted and its tag is anonymous. A wallet sends to more than one clerk, and it can post a batch root over its own ballot (Section 6).
- **A batch root with withheld data.** Any party can post a batch root and withhold its leaf list or one item. Then no honest trustee holds the batch, and fewer than f + 1 trustees set its bit, so the root does not count. So a party that posts a root can make its own batch not count. This harms only that batch: the other batch roots count by their own bits. Each honest ballot of that batch can still count under another root, because a wallet sends its ballot to two or more clerks (Section 10).
- **Invalid items.** An item that is not a valid ballot does not stop its batch from counting, because the bit depends only on the bytes, and each party leaves out the invalid ballot from the final list (Section 9). A clerk keeps such an item so that the trustees can hold the batch, but it does not pass it on (Section 11).
- **Data sent to some trustees only.** A party can give a batch to some trustees only. If f + 1 or more of them set the bit, at least one of them is honest, and it serves the batch to clerks on its connections (Section 8), so every party can get it. If fewer set the bit, the root does not count for any party, because the bits are on Zcash.
- **A trustee that sets a bit and does not serve the data.** A dishonest trustee can set a bit and keep the batch. Its bit counts toward the f + 1 bits. But a batch that counts has at least one bit of an honest trustee, if at most f trustees are dishonest, and that honest trustee serves the batch to clerks.
- **Spam with batch roots.** Any party can post batch roots over nothing useful. Each root costs its sender one fee and `record_amount`. Each root costs each trustee one bit and one attempt to fetch its leaf list, and each 304 roots cost each trustee one more certificate part (Section 13).
- **Spam with ballots.** A clerk passes on only valid ballots, and no repeat (document 6, Section 6.3). Each valid ballot needs a right to vote and a proof that takes several seconds to make. Document 6, Section 8 gives the limits against a flood of invalid ballots.
- **Network addresses.** A wallet sends its ballot through a relay, so the first clerk does not see the network address of the wallet (Section 10). Without the relay, a clerk that knows the network address of a ballot and T trustees that collude could learn the choice and the weight of that address. A trustee never sees the network address of a wallet, because each ballot reaches it through a clerk (document 6, Section 10).
- **The time of a ballot.** The batch roots show the time at which a clerk got a ballot, to one posting window or less. A batch root that covers more ballots hides a ballot among them.
- **A round that cannot end.** More than f absent or dishonest trustees can stop the count. They post no certificate, so no batch root gets f + 1 bits, or they publish no sum (document 4).
- **Late certificates.** A certificate part outside the certificate window does not count. When Zcash blocks are full, a part of an honest trustee can be delayed. `cert_window` MUST give enough time for this.
- **Signatures.** The certificate parts use the post-quantum transparent inputs of ZIP 273 and the Bonsai signature of ZIP 274 [^zip274]. A classical signature does not authorize a certificate part (document 2, Section 5).
- **A batch root of a wallet.** It shows a ballot hash and a time on Zcash. The wallet pays from the shielded pool, so no address of the voter appears.
- **A wallet that is offline.** A wallet can stop after it sends its ballot. If each clerk that got the ballot drops it, the voter does not learn that the ballot is missing.
- **Reorganisations.** A record counts as final only after `confirmations` blocks.

# Open issues

1. How a wallet and a trustee find clerks with different operators, when no list names the clerks (document 6, Section 2.1).
2. The values of `post_margin` (P27, 4 blocks), `close_delay` (P13, 24 blocks), `cert_window` (P14, 48 blocks) and `confirmations` (P15, 24 blocks), and the recommended settings `batch_size` (P11, 1) and `posting_window` (P12, 24 blocks). These are open because they depend on the network assumption and on the space in Zcash blocks. They also depend on the finality of blocks of 25 seconds, which nobody has measured yet.
3. The time limit that a trustee uses to fetch a batch before it posts its certificate (document 4, Section 4).
4. The signature scheme and the threshold of the administrators (P10), proposed ML-DSA-65 and 2 of 3. This is open because the administrators are not named.
5. `sum_deadline` (P17, 3,456 blocks) and `retention` (P19, 103,680 blocks). The proposed values give one day for the sums and thirty days for a check.
6. `record_amount` (P20), proposed 100 zatoshis. This is above the dust threshold of 54 zatoshis for a P2PKH output and of 57 zatoshis for a post-quantum output (document 2, Section 3).
7. A limit on the cost of useless batch roots for the trustees, if the cost of Section 13 is too high for a round.
8. A confirmation of a trustee that one party can fetch and pass on to other parties. Today the answer of a domain has no signature, so each wallet must ask each domain. A post-quantum TLS certificate for each domain would also remove the classical assumption of Section 2.4.
9. The interface between a clerk and the code of an authentication module.
10. The registration of the path `/.well-known/zcash-poll/` (document 4, Section 7) with IANA, as RFC 8615 asks.

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^exp-voting]: "Hinoki: recursion, memory and proof size", chapter "The registration" and its vote proof and ballot measurements: https://hackmd.io/@nikkolasg/r14Qu4OxQe. A ballot of 213,789 bytes for one note and four trustees.
[^zip218]: ZIP 218, block target spacing of 25 seconds and per-block limits of shielded actions, deployed in NU7: https://zips.z.cash/zip-0218
[^zip273]: ZIP 273, Post-Quantum Transparent Protocol: https://zips.z.cash/zip-0273
[^zip274]: ZIP 274, Bonsai: A Post-Quantum Transparent Signature Scheme: https://zips.z.cash/zip-0274
[^zip302]: ZIP 302, Standardized Memo Field Format: https://zips.z.cash/zip-0302
[^zip317]: ZIP 317, Proportional Transfer Fee Mechanism: https://zips.z.cash/zip-0317
[^fips204]: FIPS 204, Module-Lattice-Based Digital Signature Standard: https://csrc.nist.gov/pubs/fips/204/final
[^rfc4648]: RFC 4648, The Base16, Base32, and Base64 Data Encodings: https://www.rfc-editor.org/rfc/rfc4648
