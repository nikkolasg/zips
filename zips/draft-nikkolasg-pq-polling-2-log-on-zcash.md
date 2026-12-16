    ZIP: Unassigned
    Title: A Public Log on Zcash
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-12
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This document is generic, and its terms do not depend on a poll. Document 3 states what each term is in a poll round. Each term in bold is defined where it is listed.

- **Application.** An application is a system that uses this layer. One use of the layer with one configuration is an application instance.
- **Application identifier.** The application identifier is a value of 32 bytes that names one application instance. For a poll round it is `round_id`.
- **Application address.** The application address is a transparent Zcash address in the configuration of the application. Each record pays to it. For a poll round it is `round_address`.
- **Record.** A record is a Zcash transaction that pays `record_amount` zatoshis to the application address and that carries data in the form of Section 2.
- **Log.** The log of an application instance is the ordered sequence of all its records (Section 4).
- **Post.** To post a record means to send its transaction to the Zcash network, so that it is in the mempool. A record counts at the height of the block that holds it.
- **Kind.** The kind is the type of the data of a record (Section 2.3).
- **Payload.** The payload is the last field of the data of a record. Its form depends on the kind.
- **Batch root.** A batch root is a record that holds the root of a hash tree over a list of hashes (Section 2.1). Any party can post a batch root.
- **Leaf list.** The leaf list of a batch root is the ordered list of the hashes under that root. The party that posts the batch root publishes the leaf list outside Zcash.
- **Named party.** A named party is a party that the application names by a post-quantum transparent receiver of ZIP 273 (Section 5). For a poll round, the named parties are the trustees of document 3.
- **Certificate part.** A certificate part is a record of a named party that holds a payload that the application defines (Section 2.2).
- **Position.** The position of a record or of a hash is its place on Zcash (Section 4).
- **Reader.** A reader is a party that reads the log from Zcash.
- **Confirmations.** The value `confirmations` is the number of blocks above a transaction after which the transaction counts.

# Abstract

This document specifies a public log on Zcash: a way for parties to put short statements on Zcash, in an order that every reader sees in the same way. An application, for example the poll of document 3, keeps its data outside Zcash and puts only hashes of that data on Zcash.

Each record of an application instance is a small Zcash transaction that pays a fixed amount to one address, the application address. A reader finds all records of the instance with one query for that address, and it gets the same records in the same order as each other reader. A record has one of two kinds. A batch root holds the root of a hash tree over a list of 32-byte hashes, and any party can post one. The party that posts it publishes the list of the hashes outside Zcash. A certificate part holds a short payload that the application defines. Only a party that the application names can post a certificate part, because the record must spend from the post-quantum transparent receiver of that party. The layer gives no meaning to a hash or to a payload, and it does not keep the data behind a hash.

This document is document 2 of six draft ZIPs that specify a post-quantum coinholder poll together:

1. Document 1, the voting layer, specifies the ballot, its proofs, the count, the shared encodings and the suites.
2. Document 2, this document, specifies a generic public log on Zcash: how parties put hashes and short statements on Zcash, and how a reader reads them.
3. Document 3 specifies the board of the poll: the round file, the batch roots, the certificates of the trustees and the final list. It is the first application of this document.
4. Document 4 specifies the rules for a trustee, the party that decrypts.
5. Document 5 specifies the coinholder module, which proves the right to vote with Zcash notes.
6. Document 6 specifies the peer-to-peer network between the parties of the poll.

This document uses the encoding conventions of document 1, Section 13.1. It requires ZIP 273 [^zip273] and ZIP 274 [^zip274], which specify the post-quantum transparent inputs and the Bonsai signatures. It uses the fees of ZIP 317.

# Motivation

An application that keeps its data outside Zcash has two needs. All parties must agree on the order of the data. All parties must also see what was stated and at which block height, and for some statements, which named party stated it.

Zcash already puts transactions in one public order and gives each one a block height. No party can change a transaction once enough blocks are above it. The data of the application can be too large for Zcash, but a hash of the data is small. So a log of hashes on Zcash gives the order, and the application moves the data by a different path.

This layer is separate from its first application for two reasons. A different application can use it with no change. And a change of the transaction form needs no change in the documents of the application.

# Requirements

- Two readers with the same Zcash chain get the same records, in the same order.
- Any party can post a batch root.
- Only the holder of the key of a named party can post a certificate part of that party.
- A light client can read the log through a server.
- The parties that post records run no protocol with each other.
- A record is a standard Zcash transaction under the relay rules of Zcash nodes. The layer needs no change of the consensus rules beyond ZIP 273.
- A post-quantum signature authorizes each certificate part.

# Non-requirements

- The layer does not keep the data behind a hash available. The application specifies how that data is available.
- The layer does not keep the leaf list of a batch root available. The party that posts the root publishes it, and the application specifies how.
- The layer gives no meaning to a hash or to a payload. The application specifies the meaning.
- The layer gives no privacy to a named party. Its receiver and its certificate parts are public.
- The layer gives no proof that a hash is in no record. A reader finds this from the full list of the records and from the leaf lists.

# Specification

## 1. The configuration of an application

An application gives the values in this table to the layer for one application instance.

| Value | Meaning |
|---|---|
| Application identifier | 32 bytes |
| Application address | One transparent Zcash address to which each record pays (Section 3) |
| Named parties | For each named party, its index and its key data (Section 5) |
| Record kinds | The kinds of Section 2.3 that the application uses |
| `confirmations` | The number of blocks above a transaction after which it counts |
| Tree hash | A hash function H with the labels of Section 2.1. Document 3 uses the H of the suite (document 1, Section 13.2). |
| `record_amount` | The amount in zatoshis that each record pays to the application address (Section 3) |
| `max_leaves` | The largest number of hashes in one leaf list (Section 2.1) |

## 2. Records

This section specifies the form of a record and of its data. A record is a Zcash transaction with these properties:

- It is a v7 transaction, the version that carries post-quantum transparent inputs (ZIP 273 [^zip273]).
- It has one output that pays exactly `record_amount` zatoshis to the application address (Section 3).
- It has exactly one `OP_RETURN` output. The data of that output has the form of Section 2.3.
- For a certificate part, one or more of its inputs spend an output of the receiver of the named party (Section 5).

The layer reads no other input and no other output of the transaction.

A record can stay out of the blocks, for example because its fee is too low. The party then posts the record again in a new transaction. Two properties of Zcash decide how it does this:

- A Zcash node that holds a transaction refuses a second transaction that spends the same input, also when the second one pays a higher fee. So a party cannot replace a record while the nodes still hold its first transaction.
- A transaction has an expiry height. It cannot be in a block above that height, and the nodes drop it when the tip reaches that height.

So the expiry height of a record decides how soon the party can post the record again. The value `record_expiry` is a number of blocks. It is open parameter P29, proposed 8 blocks (about 200 seconds).

- A party SHOULD set the expiry height of the transaction of a record to the height of the tip plus `record_expiry`.
- A party that posts a record again MUST spend in the new transaction an input that the first transaction spends. Zcash accepts at most one of two transactions that spend the same input, so at most one of them is in a block.
- A party SHOULD post the record again only when the tip is at or above the expiry height of the first transaction and the record is not in a block. The new transaction can pay a higher fee.

- A reader MUST ignore a record with a kind that the application does not use.
- A reader MUST ignore a transaction whose `OP_RETURN` data does not have the form of Section 2.3.
- A reader MUST ignore a record with an application identifier that is not the identifier of the instance.

### 2.1 Batch roots

A batch root lets any party put any number of hashes on Zcash with one record. The payload of a batch root is one root of 32 bytes. The root covers an ordered leaf list of n hashes, with 1 ≤ n ≤ `max_leaves`. The application fixes `max_leaves` in its configuration (document 3: open parameter P22, proposed 50,000).

The tree follows the form of RFC 6962 [^rfc6962], with the labels of the application hash H. H(label, m) takes a label of 16 ASCII bytes and a message, and it gives 32 bytes, as in document 1, Section 13.2. MTH is the tree hash function of RFC 6962, and the root of a batch root is the value that the last rule below gives:

- In these rules, || is the concatenation of byte strings, and u32 is the encoding of document 1, Section 13.1.
- MTH of one hash h is H(`ZPQ_leaf________`, h).
- MTH of a list of n > 1 hashes: let k be the largest power of two below n. MTH is H(`ZPQ_node________`, MTH of the first k hashes || MTH of the other n − k hashes).
- The root is H(`ZPQ_batch_root__`, n as u32 || MTH of the leaf list).

These rules follow:

- The tree does not pad the list and does not copy a node. So two different leaf lists give two different roots, if H is collision resistant.
- The root holds n. So a leaf list with one hash more or one hash less does not give the root.
- A leaf list MUST NOT hold one hash two times. A reader MUST treat a leaf list with a repeated hash as a list that does not give the root.

The inclusion path of the hash at index ℓ is the list of sibling values from the leaf to the top. It is the audit path of RFC 6962, Section 2.1.1. A party checks a path against the root with the hash, n and ℓ. It computes MTH of the leaf list from the hash and the path, and then the root from n and that MTH.

- The party that posts a batch root MUST publish the leaf list outside Zcash when it posts the batch root. The application states where and how (document 6 for a poll round).
- A reader that gets a leaf list MUST check that the list gives the root. It MUST ignore a list that does not give the root.
- A reader without the leaf list knows only that some party posted the root. It does not know which hashes the root covers.

### 2.2 Certificate parts

A certificate part lets a named party put a short statement on Zcash. An application can split a longer statement into several certificate parts.

- The payload of a certificate part has a form that the application defines. It MUST fit in the limit of Section 2.3, which is at most 42 bytes.
- The layer reads only the bytes of the payload. The application states which certificate parts are valid for the application and what they mean.

### 2.3 The byte layout

This section gives the bytes of the `OP_RETURN` output of a record. The `OP_RETURN` output has a value of 0. Its script is the byte 0x6A (`OP_RETURN`), then one push of the data. For a length of 75 bytes or less, the push is one byte with the length of the data. For a length of 76 to 80 bytes, the push is the byte 0x4C (`OP_PUSHDATA1`) and one byte with the length.

The data has this form:

| Field | Size | Value |
|---|---|---|
| Magic | 4 bytes | 0x5A 0x4C 0x4F 0x47 (ASCII `ZLOG`) |
| Version | u8 | 1 for this document (Section 6) |
| Kind | u8 | See the table below |
| Application identifier | 32 bytes | The full identifier |
| Payload | the rest | It depends on the kind |

| Kind | Value | Payload | Posted by |
|---|---|---|---|
| Batch root | 0x01 | One root of 32 bytes | Any party |
| Certificate part | 0x02 | 1 to 42 bytes that the application defines | A named party |

The fixed fields are 38 bytes. The standard relay limit of an `OP_RETURN` script in Zcash nodes is 83 bytes, which is 80 bytes of data, the opcode and the push [^zcashd-opreturn] [^zebra-opreturn]. So the payload has at most 42 bytes. A batch root has 70 bytes of data. Zcash nodes also relay only one `OP_RETURN` output for each transaction [^zebra-opreturn].

A reader MUST ignore the data in each of these cases:

- the magic is different;
- the reader does not know the version;
- the kind is not in the table;
- the length of the payload does not fit its kind.

## 3. The payment to the application address

Each record pays to one address, so that a reader finds all records of an application instance with one query.

- A record has one output that pays exactly `record_amount` zatoshis to the application address.
- `record_amount` MUST be at least the dust threshold of the output kind of the application address. The threshold is 54 zatoshis for a P2PKH output [^zcashd-dust] and 57 zatoshis for a post-quantum output [^zip273]. Document 3 proposes 100 zatoshis (open parameter P20).
- The party that posts a record pays its fee and `record_amount`. That party can pay from the shielded pool, and then no transparent address of that party appears. A named party pays from its receiver, because its certificate part must spend from that receiver (Section 5).

## 4. Reading

This section states how a reader finds the records and how it orders them. A reader does these steps for one application instance:

1. It lists the transactions that pay to the application address.
2. It keeps each transaction that is a record (Section 2) with the correct application identifier.
3. It keeps a certificate part only if the transaction spends an output of the receiver of a named party (Section 5).
4. It keeps a transaction only if it has `confirmations` blocks or more above it.
5. For each batch root, it gets the leaf list from outside Zcash (Section 2.1).
6. It orders the records and the hashes by their positions.

The position of a record has two parts, in this order:

1. The height of the block of its transaction.
2. The index of the transaction in the block, from 0.

The position of a hash has these two parts, and a third part, which is the index of the hash in the leaf list, from 0.

A position is earlier than a second position if it is smaller in the first part that differs.

- A light client can list the transactions of a transparent address through a lightwalletd server [^lightwalletd].
- A server can hide a transaction from a light client. A light client SHOULD ask two or more servers with different operators.
- A party that must not trust a server MUST read the transactions from its own full node.

A record counts only when its transaction has `confirmations` blocks or more above it. Before that, a reorganisation of the chain can remove it.

## 5. Authentication

This section states how a certificate part proves which named party posted it. A batch root needs no authentication, because any party can post one. This document requires ZIP 273 [^zip273]. It uses the post-quantum transparent inputs of ZIP 273, with the Bonsai signature of ZIP 274 [^zip274]. These inputs exist only in v7 transactions.

- The key data of a named party is its Bonsai public key of 40 bytes.
- The script body of the named party is the single-key body of ZIP 273: a push of the 40-byte public key, then `OP_CHECKPQSIG`.
- The commitment of the named party is BLAKE2b-256 with the personalization `ZcashIP273Script` over that body, as ZIP 273 specifies.
- The receiver of the named party is the ZIP 273 receiver with that commitment. It is a scheme byte and the commitment, 33 bytes in all.
- A certificate part spends an output with that commitment. Its input carries the Bonsai signature that authorizes the transaction.

Only the holder of the Bonsai key can spend an output of that receiver. So only the named party can post a certificate part of its own.

## 6. Versions

The version field lets the layer change its form later without a misreading by an old reader.

- The version field gives the version of the log layer. This document specifies version 1, with the value 0x01.
- A reader MUST ignore a record with a version that it does not know.
- An application names the version of the log layer that an application instance uses. For a poll round, the suite names it (document 1, Section 15).
- The version of the log layer is independent of the versions of the application.
- A new version is a new document. It MUST keep the magic and the place of the version field.

## 7. Cost

This section computes the fee of one record. The party that posts a record pays its fee. The fee rule is ZIP 317 [^zip317]. ZIP 273 changes its input term for v7 transactions.

- The input term of the transparent part is ceil((5·T + P) / 800) (ZIP 273, and ZIP 317 Revision 3, which is a Draft for NU8 and gives the input term of a v7 transaction). In this formula, T is the number of bytes of legacy inputs, and P is the number of bytes of post-quantum inputs.
- One single-key Bonsai input has 7,903 bytes. It counts ceil(7,903 / 800) = 10 logical actions [^zip273].
- The output term is the bytes of the outputs divided by 34, rounded up. A record has the `OP_RETURN` output (about 81 bytes), the output to the application address and a change output (42 bytes for a post-quantum output). That is 4 to 5 logical actions.
- The transparent part counts the larger of the two terms. For a record with one Bonsai input, that is 10 logical actions.
- The conventional fee is marginal_fee × max(2, logical actions). With marginal_fee = 5,000 zatoshis, a record with one Bonsai input costs 50,000 zatoshis, or 0.0005 ZEC.
- ZIP 317 Revision 2, which is Proposed, is a different change. It sets marginal_fee to 1,000 zatoshis from the height 3,590,000 on Mainnet. Then a record costs 0.0001 ZEC.

A batch root costs the same for any number of leaves. A certificate part needs a Bonsai input, and nearly all of its fee is that input. These numbers come from the text of ZIP 273 and ZIP 317 of December 2026. Nobody has computed them from a real transaction yet.

A party that posts no record pays nothing.

# Conformance by role

This table lists the sections that each role implements.

| Role | Sections that it implements |
|---|---|
| Party that posts a batch root | 1, 2, 2.1, 2.3, 3, 6, 7 |
| Named party | 1, 2, 2.2, 2.3, 3, 5, 6, 7 |
| Reader | 1 to 6 |

- A party MUST post each record in the form of Section 2.3, with the version that the application names.
- A party that posts a batch root MUST publish its leaf list (Section 2.1).
- A reader MUST apply each "ignore" rule of Sections 2 to 6. It MUST order by the positions of Section 4.

# Test vectors

An implementation needs the vectors below. A reference implementation is to produce the values, and this document gives none of them.

1. The `OP_RETURN` script of each kind for a fixed application identifier and payload.
2. Data that a reader MUST ignore: another magic, version 2, kind 0x03, a payload of 33 bytes for a batch root, two `OP_RETURN` outputs.
3. The tree of Section 2.1 for leaf lists of 1, 2, 3, 5, 8 and 50,000 hashes: each MTH, the root, and an inclusion path for the first, the last and one middle leaf.
4. A leaf list with a repeated hash, and the result that it does not give the root.
5. The ZIP 273 commitment and receiver for a fixed Bonsai public key.
6. The ordering of Section 4 for records in two blocks, with two transactions in one block.
7. The fee of a record by the formula of Section 7, from the size of a real v7 transaction.
8. A certificate part that does not spend from the receiver of a named party, and the result that a reader ignores it.

# Rationale

- **Only hashes and short payloads go on Zcash.** A hash of 32 bytes fits a small transparent output. The data of an application can have any size, and the fee does not depend on it.
- **Batch roots.** One root of 32 bytes covers any number of leaves, so a record costs the same for one hash and for many hashes.
  - The leaf list is outside Zcash. So the link between a record and the hashes under its root is data outside Zcash. The party that posts a root can show its leaf list to some parties and hide it from others.
  - So the application MUST state the consequence of a hidden or a late leaf list. Document 3 does it with the certificates of the trustees on Zcash (document 3, Section 8).
- **Any party can post a batch root.** A reader does not need to trust the author of a batch root. The meaning of a root comes from its leaf list, which any reader checks against the root, and from the application, which decides which roots count.
- **A certificate part spends from a receiver.** A statement of a named party must be bound to that party. A spend from its post-quantum receiver gives that binding with the signature that Zcash already checks.
- **One address for all records.** A reader finds all records with one query for one address, and a light client can make that query through a server. The alternative is to scan each transaction of each block.
- **The full application identifier.** A short form saves 24 bytes. But it needs a rule for two instances on one address. With the full identifier, each record names its instance without help from other records. The cost is that a record holds one hash at most.
- **The tree of RFC 6962.** It does not pad the list and does not copy a node. A tree that copies the last node of an odd level lets two leaf lists give one root. The count in the root fixes the length of the list.
- **The log has one order.** Each record is a transaction on Zcash, and Zcash has one chain. So no party can show one log to one reader and a different log to a second reader. A leaf list is outside Zcash, so this property does not cover it.
- **A post-quantum signature.** If a quantum attacker could forge a certificate part, it could make a statement in the name of a named party. ZIP 273 gives a post-quantum transparent input, and its fee rule counts a Bonsai input as 10 logical actions.
- **A version in each record.** A reader of an old version ignores a record of a new version. So it does not read the record with a false meaning.

# Security and privacy considerations

- **A batch root with no data.** Any party can post a root and publish no leaf list. The layer cannot prevent it, and it cannot show it. The application MUST state the consequence of such a root.
- **A hidden leaf list.** A reader without the leaf list does not know which hashes the root covers. The party that posts a root can give the list to some readers only. The application MUST state the consequence of this.
- **A named party that posts nothing.** The layer cannot force a named party to post. The application states the consequence of an absent named party.
- **Useless records.** Any party can post batch roots that cover nothing useful. Each record costs its sender a fee and `record_amount`. The application states how it limits the cost of such records for the other parties.
- **Signatures.** Only a Bonsai signature of ZIP 274 authorizes a certificate part (Section 5). The layer has no rule for a classical signature.
- **The server of a light client.** A server can hide a record. It cannot make a certificate part of a named party without the key of that party. This holds if the light client verifies the transaction against the chain (open issue 3).
- **Reorganisations.** A record counts only after `confirmations` blocks.
- **Transparent data.** Each record is public. The hashes and the payloads MUST NOT show private data. A hash of data with little entropy can be found by a search.
- **The party behind a batch root.** A transparent input shows an address of that party. A party that needs privacy pays from the shielded pool.
- **Other transactions to the address.** Any party can pay to the application address. A reader ignores a transaction that is not a record. A flood of such transactions makes the reading slower, and it costs the sender a fee for each.

# Open issues

1. The exact fee of a record, computed from a real v7 transaction. Section 7 gives 10 logical actions from the formula of ZIP 273 for a record with one Bonsai input.
2. The marginal fee of ZIP 317. Revision 2 of ZIP 317 proposes 1,000 zatoshis (Section 7). The fee of a record depends on that decision.
3. How a light client verifies that a transaction from a server is in the chain.
4. Whether lightwalletd lists the transactions to an address fast enough for a round with many records.
5. Whether one receiver can be the receiver of a named party in two application instances at the same time. This document allows it, because each record holds the full identifier.
6. A limit against a flood of transactions to the application address.
7. `max_leaves` (P22), proposed 50,000. It bounds the size of a leaf list to 1.6 MB, which fits one message of document 6.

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
