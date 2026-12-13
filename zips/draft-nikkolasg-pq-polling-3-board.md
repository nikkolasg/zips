    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Board, Clerks and Observers
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-08
    License: MIT

Status of this text: sixth draft, written on 13 December 2026 from the design discussions of 8 to 13 December 2026. The clerks post batch roots during the round and one certificate each after the close. The network rules moved to document 6. This draft fixes the encoding of the round file, the certificate and the timing of a round. It has no implementation. A value that is not decided is an open parameter (see Open issues and the index document `draft-nikkolasg-pq-polling-0-index.md`). This is document 3 of 6:

1. Voting layer. The binding value, the plugin interface, the ballot, the proofs, the count, the shared encodings and the suites.
2. A public log on Zcash. Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks, observers, the round file, the close and the final list (this document).
4. Trustee operation. The rules for a key holder and the publication of its sum.
5. Coinholder authentication plugin. The authentication proof with Zcash notes.
6. Network. The peer-to-peer protocol between wallets, observers, clerks and trustees.

Dependencies: document 1 (ballot, validity, encodings, suites), document 2 (the log), document 4 (the trustee confirmation), document 5 (the plugin values of the round file), document 6 (the network). This document requires ZIP 273 [^zip273] for the records of the clerks and for the open entries.

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This document uses these terms of the shared set (index file `draft-nikkolasg-pq-polling-0-index.md`):

- **Round**: one poll period with one round file, one set of proposals and one set of trustees.
- **Ballot**: the one message that a wallet makes for one vote in a round. It covers each proposal of the round (document 1, Section 8).
- **Ballot hash**: H over the encoding of a ballot, with the label of the ballot hash (document 1, Section 13.4).
- **Tag**: a public value of a ballot that the authentication proof outputs. One right to vote gives one tag in a round.
- **Suite**: a named set of choices for a round (document 1, Section 15).
- **Static file**: the part of the round file that is known before the trustees act (Section 2.1).
- **Trustee block**: the output of one trustee in the setup (Section 2.1).
- **Round file**: the static file, then the N trustee blocks (Section 2.1).
- **Administrators**: the parties that publish and sign the static file and the round file.
- **Trustee**: a key holder. Document 4 gives its rules.
- **Observer**: a party that stores, verifies and relays all public data of a round. Anyone can run one, with no permission.
- **Clerk**: an observer that the round file names, with the duty to write records on Zcash. The clerks are a fixed set for the round, three or more.
- **Node**: an observer or a clerk on the network (document 6).
- **Wallet**: the software of a voter. It makes and sends a ballot.
- **Majority of the clerks**: more than half of the clerks of the round file.
- **Honest clerk**: a clerk that follows the rules of this document. A **dishonest clerk** does not follow them.
- **Log of a clerk**: all records of that clerk in the round (document 2).
- **Batch**: the ballot hashes that a clerk puts on Zcash in one record (Section 5).
- **Batch root**: a record of a clerk with the root of a tree over the ballot hashes of one batch (document 2, Section 2.1).
- **Leaf list**: the ordered list of the ballot hashes under a batch root.
- **Include**: a clerk includes a ballot when it puts the ballot hash in one of its batch roots.
- **Repeat**: a valid ballot with the tag of a different valid ballot that a node holds already. The first-ballot rule of document 6, Section 6.3 states what a clerk and a node do with it.
- **Receipt**: a batch root that holds the ballot hash of a ballot, with `confirmations` blocks above it.
- **Open entry**: a Zcash transaction of any party that holds one ballot hash and pays to `round_address` (Section 6). It is public evidence only.
- **Close**: the height `close_height`. Only batch roots at or below it count (Section 7).
- **Certificate**: the one record of a clerk after the close. It states which logs of clerks the clerk holds in full (Section 8).
- **Certified log**: the log of a clerk whose bit a majority of the clerks set in their certificates (Section 9).
- **Final list**: the ordered list of the ballots of the certified logs, with the first valid ballot of each tag (Section 9).
- **Final height**: the height F = `close_height` + `close_delay` + `cert_window` (Section 14).
- **Confirmations**: the number of blocks above a transaction after which it counts.

# Abstract

This document specifies the board of post-quantum coinholder polling. The board is Zcash itself. A ballot is too large for a Zcash transaction, so only its 32-byte ballot hash goes on Zcash, and named clerks keep the ballots available. During the round, each clerk verifies each ballot that it gets, and it posts batch roots of ballot hashes on Zcash. These roots give a time and a receipt, and they decide nothing. After the close, each clerk posts one certificate: a bitmap that states which logs of clerks it holds in full. The final list holds the ballots of each log that a majority of the clerks certified. Each party computes the final list from Zcash and gets the same list. Observers share the data on one open network, check the clerks and compute the result.

# Motivation

The present protocol [^voting-circuits] uses a vote chain with its own validators as the board. The key holders of the round make the election key on that chain, and the chain verifies their partial decryptions. That design has three limits:

- A threshold of the validators decides which ballots enter. A ballot that they keep out never appears, so no party can show it.
- Each poll needs a chain with its own operators and its own consensus.
- The parties that run the board also hold shares of the decryption key of the round.

A ballot of document 1 is valid by its own proofs. So the board does not need to verify a proof for the other parties. It needs to give one order, a time, and data that every party can get.

The design follows from four steps, in this order:

1. **The board is Zcash itself.** There is no new chain and there are no new validators. Zcash gives the order, the time and a record that no party rewrites.
2. **The cost of that choice is the size of a ballot.** A full ballot is about 214 kB, measured [^exp-voting]. It does not fit in a Zcash record (Rationale). So only a 32-byte mark, the ballot hash, goes on Zcash.
3. **So the design needs a data availability layer.** That is the job of the clerks. A clerk is a named party that holds and serves every ballot that it writes on Zcash.
4. **So the parties need a public way to agree on which ballots are available to everyone.** That is the certificate. Each clerk states on Zcash which logs it holds in full, and a log counts when a majority of the clerks holds it.

The trust that follows: a majority of honest clerks, for inclusion and for availability. A clerk holds no decryption key. A ballot is encrypted, so a clerk cannot select ballots by their vote. And a wallet can write an open entry on Zcash, so an omission is public.

# Requirements

The board has five goals:

- (a) Agreement. All parties agree on the final list and on its order.
- (b) Data. The data of each ballot of the final list is available.
- (c) No censorship. No party can stop an honest voter or leave out its vote, below a majority of dishonest clerks.
- (d) Conclusion. A dishonest voter or a dishonest minority of the clerks cannot stop the conclusion of the vote.
- (e) No wait. A voter makes one ballot and waits for no other step. It gets a receipt within one posting window plus `confirmations` blocks.

The table in the Security and privacy considerations gives the assumption of each goal.

The board also meets these requirements:

- No trustee gets data from a wallet.
- A clerk holds no decryption key.
- A voter pays no fee, unless it writes an open entry (Section 6).
- A small and known cost for a clerk: one record for each ballot in a first round. When ballots are grouped, the cost does not grow with the number of voters (Section 13).

# Non-requirements

- A ballot that counts against the will of a majority of the clerks. A ballot is too large for Zcash, so a party outside Zcash must hold it (Rationale). An open entry makes the omission visible. It does not put the ballot in the final list.
- A board that guarantees validity. Each party verifies each ballot of the final list itself.
- Secrecy of the time at which a clerk got a ballot. The batch roots show that time, to one posting window or less.

# Specification

## 1. Ballots on the board

The board orders ballots. A ballot is valid by the rule of document 1, Section 9. Its ballot hash is defined in document 1, Section 13.4. The board writes only ballot hashes on Zcash.

A trustee sum is not data of the board. Each trustee publishes its sum and its decryption proof at its own domain (document 4, Section 7). A sum needs no position on Zcash, because each set of T valid sums gives the same result (document 1, Section 12).

## 2. Round configuration and the round file

This document adds these fields to the round file. Section 2.5 gives the encoding of all fields.

| Field | Meaning | Value |
|---|---|---|
| `clerks` | For each clerk, in order: its Bonsai public key (document 2, Section 5) and its network address (document 6, Section 2). Three clerks or more, at most 64. | Open parameter P11: 5 clerks |
| `round_address` | The Zcash address for the open entries of the round (Section 6) | |
| `open_entry_amount` | The amount of an open entry to `round_address`, in zatoshis (document 2, Section 3) | P21: 100 |
| `batch_size` | The number of new valid ballots at which a clerk posts a batch root at once (Section 5) | P12: 1 for a first round |
| `posting_window` | The largest number of blocks from the arrival of a valid ballot at a clerk to the batch root that holds it (Section 5) | P13: 24 blocks (10 minutes) |
| `close_delay` | The number of blocks after `close_height` before the certificate window (Section 7) | P14: 24 blocks (10 minutes) |
| `cert_window` | The number of blocks of the certificate window (Section 8) | P15: 48 blocks (20 minutes) |
| `confirmations` | The number of blocks above a record after which the record counts (document 2, Section 4) | P16: 24 blocks (10 minutes) |
| `sum_deadline` | The number of blocks after the final list is fixed within which a trustee publishes its sum (document 4, Section 4) | P18: 3,456 blocks (24 hours) |
| `retention` | The number of blocks after the final height during which a node serves the data of the round (document 6, Section 7) | P20: 103,680 blocks (30 days) |

The times in this document use the Zcash block target spacing of 25 seconds, which ZIP 218 set in NU7 [^zip218]. This document requires ZIP 273 [^zip273], because the log of document 2 uses its post-quantum transparent inputs.

### 2.1 The static file and the round file

- The **static file** holds each value that is known before the trustees act: the fields of document 1, Section 2, of the table above, and of the plugin (document 5, Section 1). For each trustee it gives its number i and one domain name. `config_id` is H over the encoding of the static file (Section 2.5).
- A **trustee block** is the output of one trustee in the setup. It holds `config_id`, the number i, the domain name, the public key t_i and the key signature (document 1, Section 4). It also holds the plugin values that the trustee computes from Zcash. For the coinholder plugin these are the two snapshot roots (document 5, Section 1).
- The **round file** is the static file, then the N trustee blocks in the order of i. `round_id` is H over the encoding of the round file.

So the round file holds the name of the suite (`vote_protocol`) and the digest of each verifying key (`circuit_keys`, document 1, Section 15).

The administrators sign the static file and the round file. The signature scheme is post-quantum: open parameter P10, proposed ML-DSA-65 [^fips204] with a threshold of 2 of 3 administrators.

The files are public files. They can be in a public Git repository. The safety of a round does not depend on that place: a wallet checks the signatures and the confirmations of Section 2.3.

### 2.2 The setup

1. The administrators publish the static file and its signatures at a public URL.
2. Each trustee runs the setup program with that URL (document 4, Section 2). The program does these things:
   - It fetches the static file with an outgoing connection, and it verifies the signatures of the administrators.
   - It verifies that its own domain name is in `trustees` one time, and it reads its number i.
   - It verifies the plugin parameters against its own Zcash node, and it computes the plugin values. It stops if a check fails.
   - It makes the round key and the key signature.
   - It stores the decryption key, and it prints the trustee block.
3. The operator of the trustee gives the block to the administrators. The channel is not important, because the block is public and each party can check it.
4. The administrators build the round file from the N blocks, sign it and publish it. Any party can build the same file. The build fails if a block is invalid, or if two blocks hold different plugin values. The blocks then show which trustee is different.
5. Each trustee runs the confirm program with the URL of the round file. The program verifies that the static part is unchanged and that its own block is the block that it printed. It verifies each other block and the plugin values. Then it prints `round_id`.
6. The operator publishes `round_id` at the confirmation path of document 4, Section 7, under its domain name.

A trustee MUST confirm one `round_id` at most for one `config_id`. The confirm program stores the value and refuses a second one.

The setup MUST end before `open_height`. If a trustee gives no block or no confirmation by then, the round does not start. The administrators then publish a new static file with a different list of trustees and new heights.

### 2.3 The acceptance of a round file

A wallet or an observer accepts a round file if all of these hold:

1. The static file and the round file have valid signatures of a threshold of the administrators, under keys that the party holds. Failure: invalid signature.
2. The round file decodes by Section 2.5, and its static part is the static file. Failure: malformed round file.
3. The suite and the plugin are known (document 1, Section 15). Failure: unknown suite, or unknown plugin.
4. Each of the N domain names of `trustees` serves, at the confirmation path, the value `round_id` of this round file (document 4, Section 7). Failure: missing confirmation of trustee i.

- A wallet SHOULD make the requests of rule 4 through a relay that hides its network address, for example Tor. If not, the operators of the trustees see the address of a voter.
- A wallet MUST NOT make a ballot before it accepted the round file.
- An observer MUST also verify each key signature, and it MUST compute the plugin values itself (document 5, Section 1).
- A wallet MAY omit the verification of the key signatures, because each trustee verified them before its confirmation.

### 2.4 What each check gives

| Check | It stops | Its assumption |
|---|---|---|
| The signatures of the administrators | A party that gives a wallet false trustee keys | A post-quantum signature. The administrators at the threshold are honest. |
| The N confirmations at the domain names | Administrators that put false keys in the round file. Two round files for one static file. | The TLS certificate of each domain. It is classical today. |
| The key signature | A trustee that builds its key from the keys of the others | The key signature scheme (document 1, Section 4.1) |

A trustee has no long-term key. The only key of a trustee is its round key.

### 2.5 The encoding of the round file

The encoding follows document 1, Section 13.1. The static file is this sequence of fields:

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
| `auth_plugin` | identifier (text), then the parameters of the plugin (u32 length, then the bytes of document 5, Section 1) |
| `w_max` | u64 |
| `clerks` | list of: Bonsai public key (40 bytes), network address (the encoding of document 6, Section 2.2). A clerk has the index of its place in the list, from 0. |
| `round_address` | u8 kind (0: P2PKH, then 20 bytes; 1: ZIP 273 receiver, then 33 bytes) |
| `open_entry_amount` | u64 |
| `batch_size`, `posting_window`, `close_delay`, `cert_window`, `confirmations`, `sum_deadline`, `retention` | u32 each, in this order |
| `circuit_keys` | list of: name (text), digest (32 bytes) |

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
| Plugin values | u32 length, then the bytes of document 5, Section 1 |

The round file is the encoding of the static file, then the N trustee blocks in the order of i, with no other byte. `round_id` = H(`ZPQ_round_______`, the encoding of the round file).

A trustee prints its block as text: the line `-----BEGIN ZPQ TRUSTEE BLOCK-----`, the base64 encoding of RFC 4648 [^rfc4648] in lines of 64 characters, and the line `-----END ZPQ TRUSTEE BLOCK-----`. The text form is for transport only. The bytes are the binary encoding.

A signature of the administrators signs the message `ZPQ-admin-sig-v1` (16 ASCII bytes) || `config_id`, or the same prefix || `round_id`. A signature file is a list of: administrator number (u8), signature (u32 length, then the bytes).

The administrators publish four files under the URL of the round: `static.bin`, `static.sig`, `round.bin` and `round.sig`.

Rules:

- A decoder MUST refuse a field out of range. These are the cases:
  - n is not the number of trustees, or f ≥ n;
  - D is outside 2 to 8;
  - there are fewer than 3 or more than 64 clerks;
  - `close_height` ≤ `open_height`, or `batch_size` is 0.
- Two parties with the same static file and the same N blocks get the same bytes, because the encoding is canonical.

## 3. The suite of a round

Document 1, Section 15 specifies the suites. A wallet, an observer and a trustee MUST refuse a round file with an unknown suite or an unknown plugin.

## 4. The logs of the clerks

This document is an application of document 2, with these values:

| Value of document 2 | Value of this document |
|---|---|
| Application identifier | `round_id` |
| Log owners | The clerks of `clerks`, each one by the ZIP 273 receiver of its Bonsai public key (document 2, Section 5) |
| Application address | `round_address` |
| Record kinds | Batch roots (Section 5), certificates (Section 8) and open entries (Section 6) |
| `confirmations` | The field `confirmations` of the round |
| Tree hash | The H of the suite, with the labels of document 2, Section 2.1 |
| `max_leaves` | 50,000 (P23) |
| `open_entry_amount` | The field `open_entry_amount` of the round |

- A clerk MUST write its records in the version of the log layer that the suite names.
- A record does not show anything about the ballots apart from their hashes.

## 5. Batches during the round

A clerk accepts new ballots from the network while the tip of Zcash is at or above `open_height` and at or below `close_height`. During that time, each clerk does these things:

1. It verifies each ballot that it gets (document 1, Section 9), and it stores each valid ballot.
2. It includes each valid ballot that it holds, with the exception of rule 6 below. It keeps the ballots that it holds and that are in none of its batch roots in the order of their arrival. These are its pending ballots.
3. It MUST post a batch root as soon as it holds `batch_size` pending ballots.
4. It MUST also post a batch root with a pending ballot at most `posting_window` blocks after it got the ballot.
5. A batch root holds all its pending ballots in the order of their arrival, up to `max_leaves`. Each batch root has a new root.
6. It MUST NOT include a repeat. The first-ballot rule of document 6, Section 6.3 defines a repeat, and it states which repeats a node still fetches and serves.
7. It MUST publish the leaf list of each batch root on the network when it posts the root (document 6, Section 5).
8. It MUST serve each ballot and each leaf list of its log (document 6, Section 7).

These rules also apply:

- A clerk MUST include each valid ballot that it holds, apart from rule 6. This holds also when other clerks included the ballot, and also when the ballot has an open entry.
- A clerk MUST NOT include a ballot that it does not hold, or a ballot that is not valid.
- A clerk MUST NOT include a ballot two times.
- If the fee of a record is not available, the clerk posts the root as soon as it can, and it reports the delay.

With `batch_size` = 1, a clerk posts one batch root for each ballot, at once.

The batch roots give a time and a receipt. They decide nothing. The certificates decide which logs count (Sections 8 and 9).

## 6. Open entries

- A wallet MAY post an open entry for its ballot (document 2, Section 3). It is a transaction to `round_address` that holds the ballot hash.
- A wallet MUST pay for an open entry from the shielded pool, so that no address of the voter appears.
- An open entry is public evidence that the ballot existed at the height of the open entry. It does not make the ballot count.
- A node that sees an open entry fetches the ballot from the network if it does not hold it (document 6, Section 6).
- A clerk that holds a valid ballot with an open entry MUST include it (Section 5).
- A ballot that reaches no certified log before the close does not count, also with an open entry.
- If the final list does not hold a valid ballot with an open entry, any party that holds the ballot can show the omission. The ballot is valid, its hash is in the open entry, and the final list shows that the ballot is missing.

## 7. The close

- Only batch roots in blocks at or below `close_height` count. A batch root in a later block never counts.
- After `close_height`, the clerks wait `close_delay` blocks, so that all leaf lists and ballots reach every clerk. Document 6, Section 11 states the network assumption.
- During the delay, each clerk gets each leaf list of each batch root at or below `close_height` that it does not hold. It gets each ballot of these leaf lists that it does not hold, and it verifies it.
- A clerk keeps a direct connection to each other clerk during the round (document 6, Section 1).

A clerk posts a batch root at the latest `posting_window` blocks after a ballot arrives (Section 5). So a ballot that reaches the clerks less than `posting_window` blocks before `close_height` can be in no batch root at or below `close_height`, and it can miss the close. With `batch_size` = 1, a clerk posts at once for each ballot, so this matters only for a round that groups ballots. A wallet sends its ballot early, and it shows the time of the close (Section 10).

## 8. Certificates

After the delay, each clerk posts one certificate (document 2, Section 2.2).

- The certificate window holds the blocks above `close_height` + `close_delay`, and at or below the final height F = `close_height` + `close_delay` + `cert_window`.
- A clerk MUST post one certificate in the certificate window. A certificate in a block outside the certificate window does not count.
- The payload of a certificate is a bitmap of ceil(C / 8) bytes, with C the number of clerks. Bit j is the bit (j mod 8) of byte floor(j / 8), with bit 0 the least significant bit. Bit j concerns clerk j, in the order of the round file, from 0.
- The bits from C to 8·ceil(C / 8) − 1 MUST be 0.
- A clerk MUST set bit j if and only if all of these hold:
  1. For each batch root of clerk j at or below `close_height`, it holds a leaf list that gives the root (document 2, Section 2.1).
  2. It holds each ballot of these leaf lists.
  3. It verified each of these ballots, and each one is valid (document 1, Section 9).
- A clerk with no batch root at or below `close_height` has an empty log. Its bit is set by the rule above.
- A clerk sets its own bit by the same rule.
- A clerk MUST NOT set bit j if a ballot behind a batch root of clerk j is not valid. An honest clerk never includes an invalid ballot (Section 5). So only the log of a dishonest clerk loses bits in this way.
- A clerk that posts no certificate sets no bit.
- If a clerk posts two certificates or more in the certificate window, only the first one counts. The order is the order of document 2, Section 4.
- A reader MUST ignore a certificate whose payload does not have ceil(C / 8) bytes, or whose unused bits are not 0.
- A clerk MUST serve each ballot and each leaf list of each log whose bit it set. It serves them for the time of `retention` (document 6, Section 7).

## 9. The final list

The log of clerk j is **certified** if more than C / 2 clerks set bit j in their certificates that count.

The final list holds the ballots of the certified logs. A party makes it in this way:

1. It takes each batch root of each certified log in a block at or below `close_height`.
2. It orders the ballots behind these batch roots by their positions (document 2, Section 4): the position of the batch root on Zcash, then the index of the ballot in the leaf list. A ballot that is in two of these batch roots or more takes its earliest position.
3. It leaves out each invalid ballot.
4. For each tag, it keeps only the first valid ballot.

The final list is fixed when the block at the final height F has `confirmations` blocks above it. The final list hash is the hash of document 1, Section 13.8.

Each party computes the final list from Zcash and the leaf lists. All parties get the same final list, for two reasons:

- The certificates are on Zcash, so all parties get the same certified logs.
- If a majority of the clerks is honest, an honest clerk holds each certified log. So each party can get each leaf list and each ballot of the final list.

The counted list of document 1, Section 10 is made from the final list.

If no log is certified, the final list is empty. The round then has no result, and each observer reports it.

## 10. Wallets

A wallet does these steps:

1. It accepts the round file (Section 2.3).
2. It makes its ballot (document 1, Section 6).
3. It sends the ballot to at least one clerk and to at least one other observer (document 6, Section 9). The observer MUST NOT be at the network address of that clerk. The wallet SHOULD select an observer with an operator that is not the operator of the clerk. A wallet is not required to send to every clerk.
4. It shows "sent" when one node answered that it stored the ballot (document 6, Section 5).
5. It asks for a receipt (document 6, Section 5). It verifies the inclusion path against a batch root that it reads from Zcash (document 2, Section 4). It shows "confirmed" when it has a receipt.
6. If the ballot has no receipt after `posting_window` plus `confirmations` blocks, it sends the ballot again to other nodes. It MAY post an open entry (Section 6). It SHOULD tell the voter.
7. After the final list is fixed, it checks that its ballot hash is in the final list. It reads the result (Section 11).

- A wallet MUST NOT send a ballot to a trustee.
- A wallet MUST show the voter the time of `close_height`. A ballot that reaches the clerks less than `posting_window` blocks before `close_height` can miss the close (Section 7).
- A wallet SHOULD send its ballot at least `posting_window` blocks before `close_height`.

A wallet also follows these rules, which limit what an observer can link:

- A wallet SHOULD hide its network address from the nodes, for example with Tor (document 6, Section 9).
- A wallet SHOULD use different observers for the private queries of the plugin and for its ballot. For the coinholder plugin, these queries are the PIR queries of document 5, Section 6.
- A user with more than one right to vote SHOULD send its ballots at different times.

A wallet reads the result from two or more observers. If two observers give different results, the wallet MUST show that fact.

## 11. Observers

A clerk is also an observer, so these rules apply to both. During the round, an observer does these things:

1. It follows the log of each clerk and the open entries at `round_address` on Zcash (document 2, Section 4).
2. It is a node of the network (document 6). It gets ballots from other nodes and from wallets, and it relays each valid ballot (document 6, Section 6).
3. It gets the leaf list of each batch root of each clerk. It gets each ballot whose hash is in a leaf list or in an open entry, if it does not hold that ballot.
4. It verifies a ballot before it stores or relays it (document 1, Section 9).
5. It MUST NOT relay an invalid ballot.

After the close, an observer does these things:

1. It reads the certificates (Section 8), and it computes the certified logs and the final list (Section 9).
2. It fetches the sums of the trustees (document 4, Section 7). It does the steps of a verifier in document 1, Section 12, and it serves the result (document 6, Section 5).

An observer SHOULD publish a report of:

- a ballot that it holds which is missing from the final list, although it has an open entry or was in a batch root;
- a valid ballot with an open entry that no clerk included within `posting_window` plus `confirmations` blocks after the open entry;
- a batch root whose leaf list or ballots it cannot get;
- a clerk that posted no certificate, and a trustee that published no valid sum by its deadline.

An observer needs no trust and no permission. A party checks a ballot against its ballot hash, a leaf list against its root on Zcash, and a result against its proofs. The certificates are on Zcash. So one observer alone can only withhold data.

## 12. The network

Document 6 specifies the network: the roles, the discovery, the transport, the messages, the relay rules, the limits and the network assumption. A wallet, an observer, a clerk and a trustee MUST implement it for their role.

## 13. Cost

A clerk pays the fee of each of its records. In a round, a clerk posts its batch roots and one certificate. A further proposal adds no record, because one ballot covers each proposal.

One record costs 10 logical actions under ZIP 273 and ZIP 317: 0.0005 ZEC with a marginal fee of 5,000 zatoshis, or 0.0001 ZEC with the proposed fee of 1,000 zatoshis (document 2, Section 7).

With `batch_size` = 1, a clerk posts one batch root for each ballot. Each ballot gets its receipt at once, and the cost of a clerk grows with the number of ballots. At 0.0005 ZEC for each ballot, 400 voters cost about 0.2 ZEC for each clerk. This is the proposal for a first round.

A larger round can group ballots. A larger `batch_size` lowers the number of records, and `posting_window` then sets the longest wait for a receipt. With a large `batch_size`, the largest cost of a clerk in a round of three weeks (72,576 blocks) depends only on the posting window:

| `posting_window` | Batch roots at most | Largest cost of a clerk at 0.0005 ZEC |
|---|---|---|
| 10 minutes (24 blocks) | 3,024 | about 1.5 ZEC |
| 1 hour (144 blocks) | 504 | about 0.25 ZEC |
| 6 hours (864 blocks) | 84 | about 0.04 ZEC |

Neither value delays a vote: a voter sends its ballot at once. The two values set how soon a voter sees its receipt on Zcash. So they set how soon a voter can see that a clerk left out its ballot and send it again.

The party that writes an open entry pays its fee.

## 14. Timing and a worked example

Each height of a round follows from the round file:

| Name | Height | Meaning |
|---|---|---|
| `snapshot_height` | From the plugin | The notes are counted at this height (document 5) |
| Setup | From `snapshot_height` + `snapshot_depth` to `open_height` | Trustee blocks, round file, confirmations (Section 2.2) |
| `open_height` | From the round file | Nodes accept ballots from this height |
| Last safe send | `close_height` − `posting_window` | A wallet SHOULD send before this height |
| `close_height` | From the round file | Only batch roots at or below it count |
| Close delay | `close_height` + 1 to `close_height` + `close_delay` | Clerks get every leaf list and ballot |
| Certificate window | `close_height` + `close_delay` + 1 to F | Each clerk posts one certificate |
| Final height F | `close_height` + `close_delay` + `cert_window` | The last block of the certificate window |
| Final list fixed | F + `confirmations` | The final list cannot change |
| Sum deadline | F + `confirmations` + `sum_deadline` | Each trustee publishes its sum by this height (document 4, Section 4) |
| End of retention | F + `retention` | Nodes MAY delete the data of the round |

Worked example with the proposed values and blocks of 25 seconds (all heights are examples):

| Event | Height | Time from the open |
|---|---|---|
| `snapshot_height` | 3,900,000 | about 69 hours before |
| Earliest setup (`snapshot_depth` = 100, P17) | 3,900,100 | |
| `open_height` | 3,910,000 | 0 |
| Last safe send (`posting_window` = 24) | 3,982,552 | 21 days less 10 minutes |
| `close_height` (21 days = 72,576 blocks) | 3,982,576 | 21 days |
| End of the close delay (24 blocks) | 3,982,600 | + 10 minutes |
| Certificate window (48 blocks) | 3,982,601 to 3,982,648 | + 10 to 30 minutes |
| Final list fixed (`confirmations` = 24) | 3,982,672 | + 40 minutes |
| Sum deadline (3,456 blocks) | 3,986,128 | + about 24.7 hours |
| End of retention (103,680 blocks after F) | 4,086,328 | + about 30 days |

## 15. Role procedures

### 15.1 Clerk

A clerk has these states. It moves to the next state when the tip of its Zcash node reaches the height.

| State | From the height | What it does | On an error |
|---|---|---|---|
| Setup | Before `open_height` | Accepts the round file (Section 2.3). Connects to the other clerks and to the network (document 6). Writes no record. | If the round file is not accepted, it stops and reports the typed failure of Section 2.3. |
| Open | `open_height` | Verifies, stores, relays and includes ballots (Section 5). Posts batch roots. Serves leaf lists and ballots. | An invalid ballot: refuses it (document 6, Section 5). A record that does not confirm: posts it again with a higher fee. |
| Close delay | `close_height` + 1 | Accepts no new ballot from a wallet. Gets every leaf list and ballot of each batch root at or below `close_height`. Verifies each one. | A leaf list or a ballot that it cannot get: asks each other clerk and node. If it still lacks it at the end of the delay, it does not set that bit. |
| Certificate | `close_height` + `close_delay` + 1 | Computes its bitmap (Section 8) and posts one certificate. | A certificate that does not confirm before F: posts it again with a higher fee. A certificate after F does not count. |
| Final | F + `confirmations` | Computes the final list (Section 9) and the result (document 1, Section 12). Serves ballots, leaf lists and the result. | Fewer than T valid sums by the sum deadline: reports the trustees with no valid sum. |
| Done | F + `retention` | MAY delete the data of the round. | |

### 15.2 Observer

An observer has the same states as a clerk. It writes no record and posts no certificate. In the state "Certificate" it reads the certificates. In the state "Final" it computes the final list, fetches the sums and serves the result.

### 15.3 Wallet

Section 10 gives the steps of a wallet. Document 6, Section 9 gives its network rules.

# Conformance by role

| Role | Sections that it implements |
|---|---|
| Wallet | 1, 2.3, 2.5 (decoder), 3, 6, 10, 12, 14 |
| Observer | 1 to 4, 6 to 9, 11, 12, 14, 15.2 |
| Clerk | All sections of an observer, and 5, 8 (writer), 13, 15.1 |
| Trustee | 2 (setup and confirmation), 2.5, 3, 4, 7 to 9 as a reader, 12 as a client, 14. Document 4 gives its rules. |
| Administrators | 2.1, 2.2, 2.5 |
| Verifier of a result | 2.3, 4, 7 to 9, 14 |

- A clerk MUST follow each MUST of Sections 5 and 8.
- An observer and a clerk MUST compute the final list by Section 9, from Zcash and from data that they verified.
- A wallet MUST send its ballot by Section 10, rule 3.

# Test vectors

An implementation needs these vectors. The values are to be produced with a reference implementation. None is given here.

1. A static file, its encoding and `config_id`; three trustee blocks with their text form; the round file and `round_id`.
2. Round files that a decoder MUST refuse: f ≥ n, two clerks, D = 9, a trailing byte.
3. The bitmap of a certificate for 5 clerks with bits 0, 2 and 4 set. Two bitmaps that a reader MUST ignore: an unused bit set, and a wrong length.
4. A set of batch roots, leaf lists and certificates of 5 clerks. The outputs: the certified logs, the final list in order and the final list hash. Include a ballot in two logs, a repeated tag, an invalid ballot in a dishonest log, and a certificate outside the window.
5. The heights of Section 14 for a second set of round values.

# Rationale

The design reasoning follows the order of the Motivation.

- **The board is Zcash.** Zcash already gives one order, a time and a record that no party rewrites. A new chain for each poll needs its own operators and its own consensus. The present protocol uses such a chain, and it stays the fallback.
- **Hashes on Zcash, ballots off the chain.** One ballot with its proofs is about 214 kB [^exp-voting]. A Zcash record holds 80 bytes of data (document 2, Section 2.3). So only a 32-byte hash goes on Zcash, and a party outside Zcash must hold the ballots.
- **The clerks are the data availability layer.** A clerk is named in the round file and pays for its records. It holds and serves each ballot that it writes on Zcash. The clerks run no consensus protocol with each other.
- **The certificate is the public agreement on availability.** Each log is fixed on Zcash: its batch roots are records, and Zcash has one chain. After the close, a clerk only states "I hold all of this log" with one bit, or it states nothing. A dishonest clerk that hides one ballot of its log gets no bit from an honest clerk. So without the honest majority, its whole log is dropped.
- **Each honest ballot survives a dropped log.** Each honest ballot in a dropped log is also in the log of an honest clerk. The network brings each ballot to each clerk. A dishonest clerk can show the hidden ballot to some honest clerks only. Then the number of bits for its log is on Zcash, and each party reads the same number.
- **The trust: a majority of honest clerks.** It gives inclusion, because an honest log is certified. It gives availability, because an honest clerk holds each certified log.

Designs that were not selected:

- **A ballot written in full on Zcash (an emergency exit).** A wallet would write its whole ballot in the memo fields of shielded outputs. The outputs go to a round address with a public viewing key. A ballot of 213,789 bytes needs 419 memos of 511 bytes [^zip302], so 419 Orchard actions of about 3,156 bytes each. That is about 1.3 MB: more than the 330 shielded actions of a block [^zip218] and more than the relay limit of 320,000 bytes for one transaction [^zip273]. It needs at least five transactions in two blocks. The fee is about 0.021 ZEC for each ballot, at 5,000 zatoshis for each action [^zip317]. 400 ballots would fill more than 500 blocks of shielded space. This design was rejected for that reason.
- **Trustees that fetch every ballot with a hash on Zcash, with no certificate.** Each trustee would then decide for itself which ballots are available. A ballot shown late, or to some parties only, would make the trustees decrypt different lists. Their totals then do not combine, and the difference between two totals shows a vote. The certificates make that decision one public decision on Zcash.
- **A root of a full list at the close.** In an earlier design, each clerk posted at the close the root of its own full list of ballots. The root that a majority of the clerks posted gave the final list. A dishonest party can release one ballot late, to some honest clerks only. Then the full lists of the honest clerks differ, and no root gets a majority. In this document, a clerk never states a full list. It states only which logs it holds, and each log is already fixed on Zcash.
- **A fixed record for each ballot.** Each clerk could write the hash of each ballot on Zcash, and a ballot would count when enough clerks wrote it. Each clerk then always pays one record for each ballot. A batch root gives the same record for a small round (`batch_size` = 1), and it lets a larger round group ballots (Section 13).
- **A certificate for each batch.** Each clerk could certify each batch root of each other clerk during the round. That needs one more record for each batch and each clerk. This document needs one certificate for each clerk in a round.
- **Data availability sampling.** With sampling, each party checks for itself that the data is available. Two parties can get different answers, so a decision on the list still needs a vote of named parties. For a poll, each observer can download all data: about 86 MB for 400 ballots.
- **A challenge game on Zcash.** A party disputes a missing ballot on Zcash, and the clerks answer it. That needs a period for the answers after each dispute.
- **A list from the trustees.** The trustees would state which ballots they hold. That gives the key holders a second power and adds a message for each round.
- **An open entry that puts a ballot in the final list.** An open entry has no owner that must hold the data. If it put a ballot in the final list, any party could stop the count with a hash of no data.
- **A wallet that sends to every clerk.** This rule was not selected. The network relays each valid ballot to all clerks, so one clerk and one other observer are enough when one of them is honest.

Other choices:

- **Batch roots during the round.** One batch root gives a time and a receipt for many ballots. Its leaf list is off chain, so a reader cannot count from Zcash alone what a root covers (document 2, Rationale). Here no decision depends on the content of a root, except through the certificates, and the certificates are on Zcash.
- **The batch size and the posting window.** A smaller batch size and a shorter window give a faster receipt and cost more (Section 13).
- **One ballot for each tag.** A clerk includes no repeat (Section 5, rule 6). Document 6, Rationale gives the reason for the first-ballot rule.
- **The close delay.** A ballot that a clerk includes just before `close_height` must reach the other clerks before they post their certificates. The delay gives the network that time (document 6, Section 11).
- **The round file in binary.** One canonical encoding gives one `round_id`. The text form of a trustee block is for transport only.

# Security and privacy considerations

- **The goals and their assumptions.**

  | Goal | Why it holds | Assumption |
  |---|---|---|
  | (a) Agreement | Each party reads the batch roots and the certificates from Zcash, and it applies the rule of Section 9. | None |
  | (b) Data | A majority of the clerks set the bit of each certified log. So at least one honest clerk holds each certified log, and it serves it. | A majority of honest clerks |
  | (c) No censorship | Each honest clerk includes each valid ballot that reaches it. The honest majority certifies each honest log. An open entry makes an omission visible. | A majority of honest clerks, and the network assumption |
  | (d) Conclusion | A dishonest minority cannot stop the certification of the honest logs. | A majority of honest clerks, and the network assumption |
  | (e) No wait | There is no step between the proof of the right to vote and the vote. The receipt comes within one posting window plus `confirmations` blocks. | For the receipt: one honest clerk gets the ballot |

- **The network assumption.** Goals (c) and (d) need the assumption of document 6, Section 11. The network brings each ballot and each leaf list of an honest log to each honest clerk within `close_delay` blocks after `close_height`. If the delay is too short, an honest clerk does not set the bit of an honest log.
- **A ballot near the close.** A ballot that reaches the honest clerks after `close_height` does not count. A ballot that reaches them less than `posting_window` blocks before `close_height` can miss the close, because a clerk can post its batch root up to `posting_window` blocks after the ballot arrives (Section 7). With `batch_size` = 1, a clerk posts at once, so this matters only for a round that groups ballots. A wallet sends its ballot early, and it shows the time of the close (Section 10).
- **A batch root with no data.** A clerk can post a batch root and hide a ballot or the leaf list. Then no honest clerk sets its bit, and its log is dropped. Each honest ballot of that log is also in an honest log, if it reached the honest clerks in time.
- **A split of the bits.** A dishonest clerk can show its full log to some honest clerks only. The bits are on Zcash, so each party reads the same number of bits for that log. The log is certified for each party, or for no party.
- **Network addresses.** A node that gets a ballot from a wallet sees the network address of the wallet. It cannot read the ballot. With T trustees that collude, a node that knows the network address of a ballot learns the choice and the weight of that address. Only a hidden network address removes this link (document 6, Section 9).
- **The time of a ballot.** The batch roots show the time at which a clerk got a ballot, to one posting window or less. A batch root that covers more ballots hides a ballot among them.
- **Censorship.** A majority of dishonest or absent clerks can keep a ballot out. They do not certify the honest logs, or they do not post certificates. An open entry and the ballot then show the omission in public. No party can force the clerks to take the ballot.
- **The choice of the clerks.** The clerks SHOULD have independent operators, for example different wallet makers. The number of clerks is a main security decision of a round (open issue 1). The round file names the clerks, so each party knows them before the round.
- **A round that cannot end.** A majority of dishonest or absent clerks can stop the count: with no certified log, the final list has no ballot. A dishonest majority can also certify a log that no honest clerk holds. Then the trustees cannot get its ballots, and no sum can be made (open issue 3). Absent trustees can also stop the result (document 4).
- **Late certificates.** A certificate outside the certificate window does not count. A full Zcash block space can delay the certificate of an honest clerk. `cert_window` MUST give enough time for this.
- **Signatures.** The records of the clerks use the post-quantum transparent inputs of ZIP 273 and the Bonsai signature of ZIP 274 [^zip273]. A classical signature does not authorize a record (document 2, Section 5).
- **Spam.** An honest node relays only valid ballots, and no repeat (document 6, Section 6.3). Each valid ballot needs a right to vote and a proof of several seconds. Document 6, Section 8 gives the limits against a flood of invalid ballots.
- **Open entries.** An open entry shows a ballot hash and a time on Zcash. The wallet pays from the shielded pool, so no address of the voter appears.
- **A wallet that is offline.** A wallet can stop after it sends its ballot. If each node that got the ballot drops it, the voter does not learn that the ballot is missing.
- **Reorganisations.** A record counts only after `confirmations` blocks.

# Open issues

1. The number of clerks (P11), proposed 5, and who selects them. Open because it is a security decision of each round.
2. The values of `batch_size` (P12, 1), `posting_window` (P13, 24 blocks), `close_delay` (P14, 24 blocks), `cert_window` (P15, 48 blocks) and `confirmations` (P16, 24 blocks). Open because they depend on the network assumption and on the space in Zcash blocks. They also depend on the finality of blocks of 25 seconds, which this draft did not measure.
3. A round in which a majority of the clerks is dishonest or absent. A certified log can then be unavailable, or no honest log is certified.
4. The administrators' signature scheme and threshold (P10), proposed ML-DSA-65 and 2 of 3. Open because the administrators are not named.
5. `sum_deadline` (P18, 3,456 blocks) and `retention` (P20, 103,680 blocks). Proposed to give one day for the sums and thirty days for a check.
6. `open_entry_amount` (P21), proposed 100 zatoshis, above the dust thresholds of 54 and 57 zatoshis.
7. How a clerk joins or leaves after the start of a round. This draft does not allow it.
8. A confirmation of a trustee that a party can pass on. The answer of a domain has no signature, so each wallet must ask each domain. A post-quantum TLS certificate for the domain also removes the classical assumption of Section 2.4.
9. The interface between an observer and the code of an authentication plugin.
10. The registration of the path `/.well-known/zcash-poll/` (document 4, Section 7) with IANA, as RFC 8615 asks.

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^exp-voting]: "Hinoki: recursion, memory and proof size", chapter "The registration" and its vote proof and ballot measurements: https://hackmd.io/@nikkolasg/r14Qu4OxQe. A ballot of 213,789 bytes for one note and four trustees.
[^zip218]: ZIP 218, block target spacing of 25 seconds and per-block limits of shielded actions, deployed in NU7: https://zips.z.cash/zip-0218
[^zip273]: ZIP 273, Post-Quantum Transparent Protocol: https://zips.z.cash/zip-0273
[^zip302]: ZIP 302, Standardized Memo Field Format: https://zips.z.cash/zip-0302
[^zip317]: ZIP 317, Proportional Transfer Fee Mechanism: https://zips.z.cash/zip-0317
[^fips204]: FIPS 204, Module-Lattice-Based Digital Signature Standard: https://csrc.nist.gov/pubs/fips/204/final
[^rfc4648]: RFC 4648, The Base16, Base32, and Base64 Data Encodings: https://www.rfc-editor.org/rfc/rfc4648
