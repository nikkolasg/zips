    ZIP: Unassigned
    Title: A Public Log on Zcash
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-12
    License: MIT

Status of this text: third draft, written on 13 December 2026. It fixes the byte layout of a record, the tree of a batch root and the authentication with the post-quantum transparent inputs of ZIP 273. It has no implementation. A value that is not decided is an open parameter (see Open issues and the index document `draft-nikkolasg-pq-polling-0-index.md`). This document is a generic layer, and document 3 is its first application. This is document 2 of 6:

1. Voting layer. The binding value, the plugin interface, the ballot, the proofs, the count, the shared encodings and the suites.
2. A public log on Zcash (this document). Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks, observers, the round file, the close and the final list.
4. Trustee operation. The rules for a key holder and the publication of its sum.
5. Coinholder authentication plugin. The authentication proof with Zcash notes.
6. Network. The peer-to-peer protocol between wallets, observers, clerks and trustees.

Dependencies: document 1, Section 13.1 (encoding conventions). This document requires ZIP 273 [^zip273] and ZIP 274 [^zip274] (post-quantum transparent inputs and Bonsai signatures). ZIP 317 (fees).

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This document is generic. Its terms do not depend on a poll. Document 3 gives the value of each term for a round.

- **Application**: the system that uses this layer. One use of the layer, with one configuration, is an application instance.
- **Application identifier**: a value of 32 bytes that names one application instance. For a round it is `round_id`.
- **Log owner**: a party that the application names by a post-quantum transparent receiver of ZIP 273 (Section 5). Only a log owner writes records. For a round, the log owners are the clerks.
- **Record**: a Zcash transaction of a log owner with data in the form of Section 2.
- **Kind**: the type of the data of a record or of an open entry (Section 2.3).
- **Payload**: the last field of the data of a record or of an open entry. Its form depends on the kind.
- **Batch root**: a record that holds the root of a tree over hashes (Section 2.1).
- **Leaf list**: the ordered list of the hashes under a batch root. The log owner publishes it off chain.
- **Certificate**: a record that holds a payload that the application defines (Section 2.2).
- **Log**: all records of one log owner for one application instance.
- **Open entry**: a Zcash transaction of any party that holds one hash and pays to the application address (Section 3).
- **Application address**: a Zcash address in the configuration of the application. Each open entry pays to it. For a round it is `round_address`.
- **Position**: the place of a record or of a hash on Zcash (Section 4).
- **Reader**: a party that reads the logs and the open entries from Zcash.
- **Confirmations**: the number of blocks above a transaction after which it counts.

# Abstract

This document specifies a public log on Zcash. An application names some log owners, each by a post-quantum transparent receiver. A log owner writes small transactions, the records. A record holds a root of a tree over hashes, or a short payload that the application defines. Each hash has 32 bytes. For a root, the log owner publishes the list of the hashes off chain. Any party can write a hash in an open entry. A reader lists the transactions of the addresses, and it gets the same records in the same order as each other reader. The layer gives no meaning to a hash or to a payload, and it does not keep the data behind a hash.

# Motivation

An application that keeps its data outside Zcash has two needs. All parties must agree on the order of the data. And all parties must see which named party stated what, and when.

Zcash gives a public order, a public time and a record that no party rewrites. The data itself can be too large for Zcash, and a hash of the data is small. So a log of hashes on Zcash gives the order, and the application moves the data by a different path.

This layer is separate from its first application for two reasons. A different application can use it with no change. And a change of the transaction form needs no change in the documents of the application.

# Requirements

- Two readers with the same Zcash chain get the same records and the same open entries, in the same order.
- Only the holder of the key of a log owner can write a record in that log.
- Any party can write an open entry.
- A light client can read the logs through a server.
- The log owners run no protocol with each other.
- A record is a standard Zcash transaction under the relay rules of Zcash nodes. The layer needs no change of the consensus rules beyond ZIP 273.
- A record is authorized by a post-quantum signature.

# Non-requirements

- The availability of the data behind a hash. The application specifies it.
- The availability of the leaf list of a batch root. The log owner publishes it, and the application specifies how.
- A meaning for a hash or for a payload. The application specifies it.
- Privacy for a log owner. Its receiver and its records are public.
- A proof that a hash is in no record. A reader finds this from the full list of the transactions of a receiver, and from the leaf lists.

# Specification

## 1. The configuration of an application

An application gives these values to the layer for one application instance.

| Value | Meaning |
|---|---|
| Application identifier | 32 bytes |
| Log owners | For each log owner, its index (from 0) and its key data (Section 5) |
| Application address | One Zcash address for the open entries (Section 3) |
| Record kinds | The kinds of Section 2.3 that the application uses |
| `confirmations` | The number of blocks above a transaction after which it counts |
| Tree hash | A hash function H with the labels of Section 2.1. Document 3 uses the H of the suite (document 1, Section 13.2). |
| `open_entry_amount` | The amount in zatoshis of the output of an open entry to the application address (Section 3) |

A log owner SHOULD use its receiver for this layer only.

## 2. Records

A record is a Zcash transaction with these properties:

- It is a v7 transaction, the version that carries post-quantum transparent inputs (ZIP 273 [^zip273]).
- One of its inputs or more spends an output of the receiver of the log owner (Section 5).
- It has one `OP_RETURN` output, and only one. The data of that output has the form of Section 2.3.

The layer reads no other input and no other output of the transaction.

- The first record of a log is the record of that log owner with the earliest position (Section 4). It shows on Zcash that the log owner accepted this application instance.
- A reader MUST ignore a record with a kind that the application does not use.
- A reader MUST ignore a transaction whose `OP_RETURN` data does not have the form of Section 2.3.
- A reader MUST ignore a record with an application identifier that is not the identifier of the instance.

### 2.1 Batch roots

The payload of a batch root is one root of 32 bytes. The root covers an ordered leaf list of n hashes, with 1 ≤ n ≤ `max_leaves`. The application fixes `max_leaves` (document 3: open parameter P23, proposed 50,000).

The tree follows the form of RFC 6962 [^rfc6962], with the labels of the application hash H:

- MTH of one hash h is H(`ZPQ_leaf________`, h).
- MTH of a list of n > 1 hashes: let k be the largest power of two below n. MTH is H(`ZPQ_node________`, MTH of the first k hashes || MTH of the other n − k hashes).
- The root is H(`ZPQ_batch_root__`, n as u32 || MTH of the leaf list).

These rules follow:

- The tree has no padding and no copied node. So two different leaf lists give two different roots, if H is collision resistant.
- The root holds n. So a leaf list with a hash more or a hash less does not give the root.
- A leaf list MUST NOT hold one hash two times. A reader MUST treat a leaf list with a repeated hash as a list that does not give the root.

The inclusion path of the hash at index ℓ is the list of sibling values from the leaf to the top. It is the audit path of RFC 6962, Section 2.1.1. A party checks a path against the root with n and ℓ.

- The log owner MUST publish the leaf list off chain when it writes the batch root. The application states where and how (document 6 for a round).
- A reader that gets a leaf list MUST check that the list gives the root. It MUST ignore a list that does not give the root.
- A reader without the leaf list knows only that the log owner wrote the root. It does not know which hashes the root covers.

### 2.2 Certificates

- The payload of a certificate has a form that the application defines. It MUST fit in the limit of Section 2.3: at most 42 bytes.
- The layer reads only the bytes of the payload. The application states which certificates count and what they mean.

### 2.3 The byte layout

The `OP_RETURN` output has a value of 0. Its script is the byte 0x6A (`OP_RETURN`), then one push of the data. The push is one byte with the length of the data, for a length of 75 bytes or less. For a length of 76 to 80 bytes, the push is the byte 0x4C (`OP_PUSHDATA1`) and one byte with the length.

The data has this form:

| Field | Size | Value |
|---|---|---|
| Magic | 4 bytes | 0x5A 0x4C 0x4F 0x47 (ASCII `ZLOG`) |
| Version | u8 | 1 for this document (Section 6) |
| Kind | u8 | See the table below |
| Application identifier | 32 bytes | The full identifier |
| Payload | the rest | It depends on the kind |

| Kind | Value | Payload | Written by |
|---|---|---|---|
| Batch root | 0x01 | One root of 32 bytes | A log owner |
| Certificate | 0x02 | 1 to 42 bytes that the application defines | A log owner |
| Open entry | 0x03 | One hash of 32 bytes | Any party |

The fixed fields are 38 bytes. The standard relay limit of an `OP_RETURN` script in Zcash nodes is 83 bytes: 80 bytes of data, the opcode and the push [^zcashd-opreturn] [^zebra-opreturn]. So the payload has at most 42 bytes. A batch root and an open entry have 70 bytes of data. Zcash nodes also relay only one `OP_RETURN` output for each transaction [^zebra-opreturn].

A reader MUST ignore the data in each of these cases:

- another magic;
- a version that it does not know;
- a kind that is not in the table;
- a payload with a length that does not fit its kind.

## 3. Open entries

An open entry is a Zcash transaction of any party with these properties:

- It has one `OP_RETURN` output, and only one. Its data has the form of Section 2.3, with the kind "open entry" and one hash.
- It has one output that pays exactly `open_entry_amount` zatoshis to the application address.

`open_entry_amount` MUST be at least the dust threshold of the output kind of the application address. The threshold is 54 zatoshis for a P2PKH output [^zcashd-dust] and 57 zatoshis for a post-quantum output [^zip273]. Document 3 proposes 100 zatoshis (open parameter P21).

A reader finds all open entries of an application instance in the transactions of the application address.

An open entry has no log owner, and it is not part of a log. Its meaning comes from the application.

The party that writes an open entry pays its fee. That party can pay from the shielded pool. Then no transparent address of that party appears.

## 4. Reading

A reader does these steps for one application instance:

1. It lists the transactions that spend from the receiver of each log owner, and the transactions that pay to the application address.
2. It keeps each transaction that is a record (Section 2) or an open entry (Section 3) with the correct application identifier.
3. It keeps a transaction only if it has `confirmations` blocks or more above it.
4. For each batch root, it gets the leaf list off chain (Section 2.1).
5. It orders the records, the open entries and the hashes by their positions.

The position of a record or of an open entry has two parts, in this order:

1. The height of the block of its transaction.
2. The index of the transaction in the block, from 0.

The position of a hash has these two parts, and a third part: the index of the hash in the leaf list, from 0. For an open entry, this index is 0.

A position is earlier than a second position if it is smaller in the first part that differs.

- A light client can list the transactions of a transparent address through a lightwalletd server [^lightwalletd]. Whether lightwalletd serves the transactions of a ZIP 273 receiver is to verify (open issue 4).
- A server can hide a transaction from a light client. A light client SHOULD ask two or more servers with different operators.
- A party that must not trust a server MUST read the transactions from its own full node.

A record or an open entry counts only when its transaction has `confirmations` blocks or more above it. Before that, a reorganisation of the chain can remove it.

## 5. Authentication

This document requires ZIP 273 [^zip273]. It uses the post-quantum transparent inputs of ZIP 273, with the Bonsai signature of ZIP 274 [^zip274]. These inputs exist only in v7 transactions.

- The key data of a log owner is its Bonsai public key of 40 bytes.
- The script body of the log owner is the single-key body of ZIP 273: a push of the 40-byte public key, then `OP_CHECKPQSIG`.
- The commitment of the log owner is BLAKE2b-256 with the personalization `ZcashIP273Script` over that body, as ZIP 273 specifies.
- The receiver of the log owner is the ZIP 273 receiver with that commitment: a scheme byte and the commitment, 33 bytes in all.
- A record spends an output with that commitment. Its input carries the Bonsai signature that authorizes the transaction.

Only the holder of the Bonsai key can spend an output of that receiver. So only the log owner can write a record in its log.

An open entry needs no authentication. Any party can write one.

## 6. Versions

- The version field gives the version of the log layer. This document specifies version 1, with the value 0x01.
- A reader MUST ignore a record or an open entry with a version that it does not know.
- An application names the version of the log layer that an application instance uses. For a round, the suite names it (document 1, Section 15).
- The version of the log layer is independent of the versions of the application.
- A new version is a new document. It MUST keep the magic and the place of the version field.

## 7. Cost

A log owner pays the fee of each of its records. The fee rule is ZIP 317 [^zip317]. ZIP 273 changes its input term for v7 transactions.

- The input term of the transparent part is ceil((5·T + P) / 800) (ZIP 273, ZIP 317 Revision 3). T is the bytes of legacy inputs, and P the bytes of post-quantum inputs.
- One single-key Bonsai input has 7,903 bytes. It counts ceil(7,903 / 800) = 10 logical actions [^zip273].
- The output term is the bytes of the outputs divided by 34, rounded up. A record has the `OP_RETURN` output (about 81 bytes) and a change output (42 bytes for a post-quantum output). That is 4 logical actions.
- The transparent part counts the larger of the two terms: 10 logical actions. A record has no shielded part.
- The conventional fee is marginal_fee × max(2, logical actions). With marginal_fee = 5,000 zatoshis, a record costs 50,000 zatoshis, or 0.0005 ZEC.
- ZIP 317 Revision 2 is proposed. It sets marginal_fee to 1,000 zatoshis from the height 3,590,000 on Mainnet. Then a record costs 0.0001 ZEC.

A batch root costs the same for any number of leaves. Nearly all of the fee is the Bonsai input. These numbers come from the text of ZIP 273 and ZIP 317 of December 2026. They were not computed from a real transaction.

A log owner that writes no record pays nothing. The party that writes an open entry pays its fee.

# Conformance by role

| Role | Sections that it implements |
|---|---|
| Log owner | 1, 2, 5, 6, 7 |
| Party that writes an open entry | 1, 2.4, 3, 6 |
| Reader | 1 to 6 |

- A log owner MUST write each record in the form of Section 2.3, with the version that the application names.
- A log owner MUST publish the leaf list of each batch root (Section 2.1).
- A reader MUST apply each "ignore" rule of Sections 2 to 6. It MUST order by the positions of Section 4.

# Test vectors

An implementation needs these vectors. The values are to be produced with a reference implementation. None is given here.

1. The `OP_RETURN` script of each kind for a fixed application identifier and payload.
2. Data that a reader MUST ignore: another magic, version 2, kind 0x04, a payload of 33 bytes for a batch root, two `OP_RETURN` outputs.
3. The tree of Section 2.1 for leaf lists of 1, 2, 3, 5, 8 and 50,000 hashes: each MTH, the root, and an inclusion path for the first, the last and one middle leaf.
4. A leaf list with a repeated hash, and the result that it does not give the root.
5. The ZIP 273 commitment and receiver for a fixed Bonsai public key.
6. The ordering of Section 4 for records and open entries in two blocks, with two transactions in one block.
7. The fee of a record by the formula of Section 7, from the size of a real v7 transaction.

# Rationale

- **Hashes only.** A hash of 32 bytes fits a small transparent output. The data of an application can have any size, and the fee does not depend on it.
- **Batch roots.** One root of 32 bytes covers any number of leaves, so a record costs the same for one hash and for many hashes.
  - The leaf list is off chain. So the fact "this log owner wrote this hash" is off-chain data. A log owner can show its leaf list to some parties and hide it from others.
  - So the application MUST state what a hidden or a late leaf list gives. Document 3 does it with certificates on Zcash (document 3, Section 8).
- **No record kind for a list of hashes.** A record carries a header of 6 bytes (magic, version, kind) and the full application identifier of 32 bytes, so the 80 bytes of data leave room for one hash of 32 bytes only. Such a list would hold one hash, the same as a batch root of one hash, so this document does not define it.
- **A certificate kind.** A certificate puts a statement of a log owner on Zcash, for example "I hold all the data behind these roots". An application can then decide from Zcash alone, also when its data and its leaf lists are off chain.
- **The tree of RFC 6962.** It has no padding and no copied node. A tree that copies the last node of an odd level lets two leaf lists give one root. The count in the root fixes the length of the list.
- **The full application identifier.** A short form saves 24 bytes. But it needs a rule for the first record and for two instances on one receiver. With the full identifier, each record names its instance alone. The cost is that a record holds one hash at most.
- **A receiver, not a chain of spends.** A reader finds a log with one query for one receiver. A light client can make that query through a server. A log that is a chain of spends needs a reader that follows each spend.
- **A log cannot have two branches.** Each record is a transaction on Zcash, and Zcash has one chain. So a log owner cannot show one log to one reader and a different log to a second reader. A leaf list is off chain, so this property does not cover it.
- **One address for the open entries.** A reader finds all open entries with one query. Without that address, a reader must scan each transaction of each block.
- **A post-quantum signature.** A record that a quantum attacker can forge would let it write in the log of a clerk. ZIP 273 gives a post-quantum transparent input, and its fee rule counts a Bonsai input as 10 logical actions.
- **A version in each record.** A reader of an old version ignores a record of a new version. So it does not read it with a false meaning.

# Security and privacy considerations

- **A log owner that writes a hash with no data.** The layer cannot prevent it, and it cannot show it. The application MUST state what such a hash gives.
- **A log owner that hides a leaf list.** A reader without the leaf list does not know which hashes the root covers. A log owner can give the list to some readers only. The application MUST state what this gives.
- **A log owner that writes nothing.** The layer cannot force a log owner to write. The application states what an absent log owner gives.
- **Signatures.** Only a Bonsai signature of ZIP 274 authorizes a record (Section 5). The layer has no rule for a classical signature.
- **The server of a light client.** A server can hide a record or an open entry. It cannot make a record of a log owner without the key of that owner. This holds if the light client verifies the transaction against the chain (open issue 3).
- **Reorganisations.** A position is final only after `confirmations` blocks.
- **Transparent data.** Each record and each open entry is public. The hashes and the payloads MUST NOT show private data. A hash of data with little entropy can be found by a search.
- **The party behind an open entry.** A transparent input shows an address of that party. A party that needs privacy pays from the shielded pool.
- **Other transactions to the addresses.** Any party can pay to a log owner receiver or to the application address. A reader ignores a transaction that is not a record or an open entry. A flood of such transactions makes the reading slower, and it costs the sender a fee for each.

# Open issues

1. The exact fee of a record, computed from a real v7 transaction with a Bonsai input. Section 7 gives 10 logical actions from the formula of ZIP 273.
2. The marginal fee of ZIP 317. Revision 2 of ZIP 317 proposes 1,000 zatoshis (Section 7). The fee of a record depends on that decision.
3. How a light client verifies that a transaction from a server is in the chain.
4. Whether lightwalletd lists the transactions of a ZIP 273 receiver. To verify.
5. Whether one receiver can be the receiver of a log owner in two application instances at the same time. This document allows it, because each record holds the full identifier.
6. A limit against a flood of transactions to the application address.
7. `max_leaves` (P23), proposed 50,000. It bounds the size of a leaf list to 1.6 MB, which fits one message of document 6.

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^zip317]: ZIP 317, Proportional Transfer Fee Mechanism: https://zips.z.cash/zip-0317
[^zip273]: ZIP 273, Post-Quantum Transparent Protocol: https://zips.z.cash/zip-0273
[^zip274]: ZIP 274, Bonsai: A Post-Quantum Transparent Signature Scheme: https://zips.z.cash/zip-0274
[^rfc6962]: RFC 6962, Certificate Transparency, Section 2.1: https://www.rfc-editor.org/rfc/rfc6962
[^lightwalletd]: lightwalletd, a server for light clients of Zcash: https://github.com/zcash/lightwalletd
[^zcashd-opreturn]: zcashd, `MAX_OP_RETURN_RELAY = 83` in src/script/standard.h: https://github.com/zcash/zcash/blob/master/src/script/standard.h
[^zebra-opreturn]: Zebra, `DEFAULT_MAX_DATACARRIER_BYTES = 83` in zebrad/src/components/mempool/config.rs, and the rule of one `OP_RETURN` output in zebrad/src/components/mempool/storage.rs: https://github.com/ZcashFoundation/zebra
[^zcashd-dust]: zcashd, `CTxOut::GetDustThreshold` in src/primitives/transaction.cpp (54 zatoshis for a P2PKH output): https://github.com/zcash/zcash/blob/master/src/primitives/transaction.cpp
