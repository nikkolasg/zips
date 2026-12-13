    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Network
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-13
    License: MIT

Status of this text: first draft, written on 13 December 2026. It takes the network rules out of Section 12 of the fifth draft of document 3, and it completes them. It has no implementation and no measurement of the network. Each open value is a numbered open parameter with a proposed value (see Open issues and the index document `draft-nikkolasg-pq-polling-0-index.md`). This is document 6 of 6:

1. Voting layer. The binding value, the plugin interface, the ballot, the proofs, the count and the encodings.
2. A public log on Zcash. Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks and observers. Where the ballots are, which ballots count, and who checks them.
4. Trustee operation. The rules for a key holder, and the publication of its sum.
5. Coinholder authentication plugin. The authentication proof with Zcash notes.
6. Network (this document). How wallets, observers, clerks and trustees exchange ballots and leaf lists.

Dependencies: documents 1, 2, 3, 4 and 5.

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This document uses these terms. Each definition is the definition of the index document `draft-nikkolasg-pq-polling-0-index.md`.

- **Round**: one poll period with one configuration, one set of proposals and one set of trustees.
- **Round file**: the public file that configures a round: the static file, then the trustee blocks (document 3, Section 2).
- **`round_id`**: H over the canonical bytes of the round file (document 3, Section 2.5).
- **`config_id`**: H over the canonical bytes of the static file (document 3, Section 2.5).
- **Ballot**: the one message that a wallet makes for one vote in a round. It covers each proposal of the round (document 1, Section 8).
- **Ballot hash**: H with the label `ZPQ_ballot______` over the encoding of a ballot (document 1, Section 13.4).
- **Tag**: a public value of a ballot that the authentication proof outputs. One right to vote gives one tag in a round.
- **Wallet**: the software of a voter. It makes a ballot and sends it to nodes.
- **Trustee**: a key holder of a round (document 4).
- **Observer**: a party that stores, verifies and relays all public data of a round. Any party can run one, with no permission.
- **Clerk**: an observer that the round file names, with a Zcash address and a network address. A clerk also has the duty to write records on Zcash. A round has three clerks or more.
- **Node**: an observer or a clerk, as a member of the network.
- **Client**: a wallet or a trustee, as a user of the network. A client opens connections to nodes and accepts none.
- **Peer**: the node or the client at the other end of one connection.
- **Operator**: the person or organisation that runs a node, a relay or a trustee.
- **Record**: a Zcash transaction of a clerk with data in the form of document 2, Section 2.
- **Log**: all records of one clerk in a round.
- **Batch root**: a record of a clerk with the root of a tree over the ballot hashes of one batch (document 2, Section 2.1).
- **Leaf list**: the list of the ballot hashes under a batch root.
- **Receipt**: a batch root that holds the ballot hash of a ballot, with `confirmations` blocks above it.
- **Open entry**: a Zcash transaction of any party that holds a ballot hash and pays to `round_address` (document 2, Section 3).
- **Certificate**: the one record of a clerk after the close. It states which logs the clerk holds in full (document 3, Section 8).
- **Certified log**: the log of a clerk whose bit a majority of the clerks set in their certificates (document 3, Section 9).
- **Final list**: the ordered list of the ballots of the certified logs, with the first valid ballot for each tag (document 3, Section 9).
- **Posting window**, **close delay**, **certificate window**, **confirmations**: the round values `posting_window`, `close_delay`, `cert_window` and `confirmations`, in blocks (document 3, Section 14).
- **Final height**: `close_height + close_delay + cert_window` (document 3, Section 14).
- **Sum**: the decrypted sum of one trustee with its decryption proof, in the sum file of document 4, Section 7.
- **Result**: the total weight of each option of each proposal (document 1, Section 12).
- **Inventory vector**: a pair of a type and an identifier of 32 bytes that names one ballot or one leaf list (Section 5.1).
- **Repeat**, **first-ballot rule**: a valid ballot with the tag of a different valid ballot that a node holds already, and the rule for it (Section 6.3).

# Abstract

This document specifies the network of post-quantum coinholder polling. The nodes are the observers and the clerks of a round. They exchange ballots and leaf lists over TCP with TLS 1.3 and a standard hybrid post-quantum key exchange. The model is the Bitcoin peer-to-peer network: an inventory by hash, a fetch by hash and a gossip of addresses. A node verifies a ballot before it stores or announces it. A wallet sends its ballot to one clerk and to one other observer. It gets an answer when a node stored the ballot, and later a receipt with a path to a batch root on Zcash. A trustee fetches the ballots of the final list as a client, and it opens no port. The document gives each message with its byte encoding, its size limit and the rule of the receiver. It also states the network assumption that the close delay of document 3 relies on.

# Motivation

The board of document 3 puts only 32-byte marks on Zcash. A full ballot is about 214 kB, so it does not fit in a Zcash record. The clerks are the data availability layer: they keep the ballots, and they certify after the close which logs they hold in full. So the ballots must reach every clerk, and every party must be able to fetch them. This is the job of the network.

Two implementations must work together. So the messages need an exact encoding, a size limit and a rule for each error. The fifth draft of document 3 named the messages and left these points open. This document specifies them.

The close of document 3 has a delay of `close_delay` blocks before the certificates. During the delay, each honest clerk gets the last ballots and leaf lists. The delay is safe only if the network delivers them in time. This document states that assumption in Section 11.

# Requirements

- Each valid ballot that one honest node gets comes to each honest clerk.
- A node verifies a ballot before it stores or announces it. An invalid ballot does not travel further than one connection.
- Any party can run a node with no permission. A party checks each ballot against its ballot hash and each leaf list against its batch root on Zcash. So a node needs no trust in its peers.
- A wallet knows when one node stored its ballot, and it can get a receipt from any node.
- A trustee opens no port, and it gets the ballots of the final list from nodes of two or more operators.
- Each connection is encrypted. A party that records the traffic does not read the ballots or the messages, also later with a quantum computer.
- Two implementations of this document can work together. Each message has one encoding and one size limit.
- A node with a peer that breaks a rule can stop the work for that peer at a known cost.

# Non-requirements

- A network on which the safety of the vote depends. The vote's own encryption, the proofs and the signatures are post-quantum (documents 1 and 2). The network uses a standard hybrid post-quantum key exchange because it costs nearly nothing (Section 3.2). The rule that refuses a classical key exchange is a SHOULD (open parameter P27).
- An identity of a peer at the transport level (Section 3.3).
- Anonymity of a wallet against the node that gets its ballot. A wallet that needs it uses a relay (Section 9).
- A proof that a node is the clerk at an address of the round file. A ballot and a leaf list are checked by their hashes, so the network needs no identity of a node (open issue 4).
- A guarantee of delivery against a majority of dishonest clerks. Document 3 states that trust.
- Hiding the fact that a wallet sent a ballot from a party that watches the link of the wallet (Section 3.5).

# Specification

## 1. Roles

| Role | Opens connections | Accepts connections | Relays | Serves |
|---|---|---|---|---|
| Wallet | To one clerk or more and one observer or more | No | No | Nothing |
| Observer | To other nodes and to clerks | Yes | Valid ballots, leaf lists, addresses | Ballots, leaf lists, receipts, sums, the result. Private queries if it sets the service bit (Section 4.1) |
| Clerk | To other nodes, and to each other clerk (Section 8.2) | Yes | The same as an observer | The same as an observer. It also serves each leaf list of its own batch roots from the time it posts the root |
| Trustee | To two observers or more of different operators | No | No | Nothing on this network. It publishes its sum by HTTPS (document 4, Section 7) |

- A clerk is an observer with the duty to write records. Each rule for an observer in this document also applies to a clerk.
- A wallet and a trustee are clients. A client sends `hello` with the service bits zero (Section 4.1).
- A node sends `inv` and `addr` only to a peer whose `hello` has the bit `NODE`. So a client gets no announcements and relays nothing.
- A wallet sends ballots, private queries of the plugin and requests. A trustee sends only requests: `getleaves`, `getdata`, `getaddr` and `ping`.

## 2. Discovery

### 2.1 The seeds

- The round file names each clerk with a network address (document 3, Section 2.5). These addresses are the seeds of the network.
- A new node and a client start from the addresses of the clerks.
- A wallet MAY also start from a list of observers that its wallet maker publishes. The list SHOULD give the operator of each observer.
- This network has no DNS seed. A round names its own seeds, and the round file is signed (document 3, Section 2.3).

### 2.2 The network address

A network address has this encoding (Section 5.1 gives the conventions):

| Field | Encoding | Content |
|---|---|---|
| `network` | u8 | 1: IPv4. 2: IPv6. 4: Tor v3 onion service. 128: a DNS name |
| `address` | byte string | 4 bytes for IPv4, 16 bytes for IPv6, 32 bytes (the public key of the onion service) for Tor v3, 1 to 253 ASCII bytes for a DNS name |
| `port` | u16 | The TCP port. 0 is invalid |

- The values 1, 2 and 4 of `network` are the values of BIP 155 [^bip155]. The value 128 is new.
- A receiver MUST ignore an address with an unknown `network` value, or with an `address` of a wrong length.
- An address with `network` 128 is allowed in the round file and in `hello`. A node MUST NOT relay it in `addr`, because a DNS name can point to any host.
- The default port of a node is 8380 (open parameter P22).

### 2.3 The address gossip

- A node keeps an address book of at most 4,096 entries. An entry holds a network address, its service bits and the time at which a node last saw it.
- A node asks a new peer with `getaddr` after the handshake. It sends `getaddr` at most one time on a connection.
- A node answers `getaddr` one time on a connection, with at most 1,000 entries of its address book. It selects them at random from the entries seen in the last 3 hours.
- A node can learn a new address in an `addr` of 10 entries or fewer. It then relays that `addr` to two random peers with the bit `NODE`. This is the rule of Bitcoin.
- A node MUST NOT put the address of a client in its address book. A client sends no listen address.
- A node SHOULD keep the addresses of the clerks in its address book at all times.

## 3. Transport, encryption and framing

### 3.1 The transport

- The transport is TCP, with TLS 1.3 [^rfc9846] on each connection.
- The party that opens the connection is the initiator. It is the TLS client. The other party is the responder. It is the TLS server.
- Each connection carries one round. The first message after the TLS handshake is `hello`, and it names the round with `round_id` (Section 4).
- A node MAY listen on one port for more than one round. It then selects the round by the `round_id` of the first `hello` on the connection.

### 3.2 TLS 1.3 and the key exchange

Each connection uses TLS 1.3 [^rfc9846]. A party MUST NOT use an earlier version of TLS.

The key exchange group is `X25519MLKEM768` of RFC 10024 [^rfc10024]. Its code point in the TLS Supported Groups registry is 0x11EC (4588) [^iana-tls]. The group combines X25519 with ML-KEM-768 [^fips203]. The shared secret holds the secrets of both parts. So the keys of the connection stay secret if one of the two parts holds.

- A party MUST implement `X25519MLKEM768`.
- An initiator MUST offer `X25519MLKEM768`, and it MUST send a key share for it in its first ClientHello.
- A responder MUST select `X25519MLKEM768` when the initiator offers it.
- A party SHOULD refuse a connection whose key exchange is not `X25519MLKEM768`. It closes the connection with a TLS alert. Whether this rule becomes MUST is open parameter P27.

Other rules of the TLS connection:

- **Cipher suites.** A party MUST implement `TLS_AES_128_GCM_SHA256` and `TLS_CHACHA20_POLY1305_SHA256` [^rfc9846]. It MAY also implement `TLS_AES_256_GCM_SHA384`. The usual selection of TLS 1.3 applies.
- **ALPN.** The initiator sends the extension ALPN (Application-Layer Protocol Negotiation) [^rfc7301] with the one identifier `zpq-net/1`. The identifier names this protocol: the frame of Section 3.4 and the message `hello`. The protocol version is agreed in `hello` (Section 4.2). The responder MUST select `zpq-net/1`. If the initiator sends no ALPN extension or a different identifier, the responder closes the connection with the alert `no_application_protocol`.
- **No server name.** The initiator MUST NOT send the extension `server_name`. That extension is not encrypted, and the responder needs no name.
- **No early data.** A party MUST NOT send or accept 0-RTT data, because an attacker can replay it.
- **Resumption.** A party MUST NOT resume a session with the mode `psk_ke`, because that mode has no key exchange. A wallet and a trustee SHOULD NOT resume a session, because a resumption ticket links two of their connections.
- A party MUST close the connection if the TLS handshake fails or if a TLS record fails to decrypt. It gives no misbehaviour points for this (Section 8.4), because a fault of the link gives the same failure.
- A party MUST NOT send any message of Section 5 before the TLS handshake is complete.

### 3.3 Authentication: none at the transport level

The network has no certificate authority, and the peers are anonymous. A node does not need to know who its peer is. Each ballot carries its own proofs. Each leaf list is checked against its batch root on Zcash, and each record carries its Bonsai signature (document 2, Section 5). Each sum carries its decryption proof (document 4, Section 7).

TLS 1.3 requires a certificate and a signature of the handshake from the responder. So a responder uses a self-signed X.509 certificate, or a raw public key of RFC 7250 [^rfc7250], only to complete the handshake.

- An initiator MUST accept any certificate and any raw public key of the responder. It does not check a chain, a name, a date or a key.
- A responder MUST NOT ask for a certificate of the initiator. An initiator sends none.
- A responder can use any signature algorithm of TLS 1.3 for this key. The key has no security role.
- A node with an address on more than one network, for example IPv4 and a Tor onion service, SHOULD use a different key on each address. Then a peer cannot link the two addresses by the key.

So the transport protects against a party that records the traffic. It does not protect against an active party on the path, which can end the TLS connection itself (Security and privacy considerations). Section 3.5 lists what a recording reveals.

### 3.4 The frame

Each message of Section 5 is one frame in the stream of TLS application data:

| Field | Encoding | Content |
|---|---|---|
| `magic` | 4 bytes | The first 4 bytes of `round_id` |
| `command` | 12 bytes | The name of the message in ASCII, with NUL bytes after it |
| `length` | u32 | The length of `payload`, at most `MAX_MESSAGE` = 2,000,000 bytes (P22) |
| `payload` | `length` bytes | The fields of the message (Section 5) |

- A frame can use more than one TLS record, and one TLS record can hold the end of one frame and the start of the next frame. A receiver reads the frames from the stream.
- The integers of this document are little-endian (document 1, Section 13.1). This holds also for `length`.

A receiver does these checks in order:

1. If `magic` is not the first 4 bytes of `round_id`, it closes the connection and gives 100 points.
2. If `length` is larger than the limit of the message in Section 5.2, it closes the connection and gives 100 points. It does not read the payload.
3. If `command` is not a name of Section 5.2, it reads and ignores the payload. It gives no points. So a later version can add messages.
4. If the payload does not decode by the encoding of the message, or if bytes follow the last field, it gives 100 points (Section 8.4).

The frame differs from the Bitcoin header of 24 bytes in one way. It has no checksum field. TLS authenticates each byte of the stream, as the encryption does in the v2 transport of BIP 324 [^bip324].

### 3.5 What a recording of the traffic reveals

| Case | What a party that records the traffic sees today | What it can read later with a quantum computer |
|---|---|---|
| Key exchange `X25519MLKEM768` (Section 3.2) | The IP addresses, the times and the sizes of the TLS records. The ClientHello is not encrypted, so it shows the ALPN identifier `zpq-net/1` and the offered groups. | Nothing more, as long as ML-KEM-768 holds |
| Classical key exchange only, if a party accepts it (P27) | The same | Every message of the connection: each ballot with its IP address, each private query, each request of a trustee |

With the hybrid group, a recording reveals the size and the time of the messages and the content of the ClientHello. It does not reveal the content of a message, also to a future quantum computer. In the second case:

- A ballot that such a party reads later shows no vote and no weight. The encryption of the vote and the binding value are post-quantum (document 1). It shows the tag and the IP address of the sender.
- The tag lets a holder of the nullifier key link the ballot to its keys (document 5, Section 6). With T trustees that collude, a party that links an IP address to a ballot learns the choice and the weight of that address.
- A recording of the private queries can show which notes a wallet asked for, if the PIR scheme is classical (document 5, Section 6).
- So a wallet SHOULD refuse a connection without `X25519MLKEM768` (Section 3.2), and it SHOULD use a relay of Section 9.2.

Traffic size. All ballots of a round have the same size, because the proofs have a fixed size and the layout is fixed (document 1, Section 13.4). So the size of a ballot shows nothing about the vote, the weight or the number of notes. A connection that carries about 214 kB from a wallet to a node still shows that the wallet sent a ballot. This document does not pad the stream to hide that fact. A padded stream would cost each wallet a large constant traffic, and a wallet that needs to hide it uses a relay (Section 9.2).

## 4. Handshake and versions

### 4.1 `hello` and `helloack`

After the TLS handshake, each side sends `hello` at once. It sends no other message before it gets the `hello` of the other side. Then each side sends `helloack`.

The fields of `hello` are in Section 5.2. The service bits are these:

| Bit | Name | Meaning |
|---|---|---|
| 0 | `NODE` | The sender stores, verifies, relays and serves ballots and leaf lists. A client sets it to 0 |
| 1 | `CLERK` | The sender says that it is the clerk with the number `clerk_index` of the round file |
| 2 | `PIR` | The sender answers `pirquery` (document 5, Section 6) |
| 3 | `RESULT` | The sender answers `getsum` and `getresult` |

The other bits MUST be 0 when a party sends them. A receiver ignores them.

A receiver of `hello` does these checks:

1. If `round_id` is not the round of the connection, it sends `refuse` with the code `wrong_round` and closes the connection.
2. If `nonce` is equal to the nonce of a `hello` that it sent itself, it closes the connection. This is a connection to itself.
3. If the bit `CLERK` is set and `clerk_index` is not a clerk of the round file, it gives 100 points. If the bit is not set, `clerk_index` MUST be 65,535.
4. It does the version check of Section 4.2.

The bit `CLERK` is a claim. A node cannot check it with this version (open issue 4). It uses the claim only to select connections, never to accept data.

### 4.2 Versions

- This document specifies the protocol version 1.
- Each side sends in `hello` the highest version that it implements. Both sides then use the smaller of the two values.
- That value can be lower than the lowest version that a side implements. Then that side sends `refuse` with the code `unsupported_version` and closes the connection.
- A later version MUST keep the ALPN identifier and the frame of Section 3, and the message `hello`, so that two versions can agree.
- The version of this network is independent of the suite of the round (document 1, Section 15). A suite does not select a network version.

### 4.3 Time limits of a connection

- A responder closes a connection whose TLS handshake and `hello` are not complete within 30 seconds.
- A node sends `ping` to a peer after 2 minutes with no message from that peer. It closes the connection if the `pong` does not come within 60 seconds.
- A node MAY close a connection with a client after 20 minutes with no request.

## 5. Messages

### 5.1 Encoding conventions

The encodings follow document 1, Section 13.1:

- Integers are unsigned and little-endian: u8, u16, u32, u64.
- A byte string is a u32 length, then the bytes. A list is a u32 count, then the elements. A text is a u16 length, then the bytes.
- A hash is 32 bytes.
- A decoder refuses trailing bytes, a count above the limit of the field and a value out of its range.

An inventory vector has this encoding:

| Field | Encoding | Content |
|---|---|---|
| `type` | u8 | 1: a ballot. 2: a leaf list |
| `id` | 32 bytes | For a ballot: its ballot hash. For a leaf list: its batch root |

A receiver ignores an inventory vector with an unknown `type`.

### 5.2 The messages

| Command | Fields, in order, with their encoding | Payload limit | Sent by | Bitcoin equivalent |
|---|---|---|---|---|
| `hello` | `version` u32, `services` u64, `round_id` 32 bytes, `time` u64 (Unix seconds), `nonce` u64, `best_height` u32 (the Zcash height that the sender has), `clerk_index` u16, `has_listen` u8 (0 or 1), `listen` network address if `has_listen` is 1, `user_agent` text of at most 256 bytes | 1,000 bytes | Each side, first | `version` |
| `helloack` | No field | 0 bytes | Each side, after `hello` | `verack` |
| `ping` | `nonce` u64 | 8 bytes | Any party | `ping` |
| `pong` | `nonce` u64, the nonce of the `ping` | 8 bytes | Any party | `pong` |
| `inv` | List of inventory vectors | 50,000 entries | Node to node | `inv` |
| `getdata` | List of inventory vectors of type 1 | 50,000 entries | Any party | `getdata` |
| `notfound` | List of inventory vectors | 50,000 entries | Node | `notfound` |
| `ballot` | The encoding of one ballot (document 1, Section 13.4), with no other field | `MAX_BALLOT` = 1,048,576 bytes | Any party | `tx` |
| `stored` | `ballot_hash` 32 bytes | 32 bytes | Node | None |
| `refuse` | `ref` 32 bytes (a ballot hash, a batch root, or 32 zero bytes), `code` u16 (Section 5.4) | 34 bytes | Any party | `reject` (BIP 61) |
| `getaddr` | No field | 0 bytes | Any party | `getaddr` |
| `addr` | List of entries: `time` u64, `services` u64, network address | 1,000 entries | Node | `addr`, `addrv2` (BIP 155) |
| `getleaves` | List of entries: `clerk_index` u16, `batch_root` 32 bytes | 1,000 entries | Any party | None |
| `leaves` | `clerk_index` u16, `batch_root` 32 bytes, list of ballot hashes | 50,000 hashes | Node | None |
| `getreceipt` | `ballot_hash` 32 bytes | 32 bytes | Any party | None |
| `receipt` | `ballot_hash` 32 bytes, list of receipt entries (Section 5.3) | 64 entries | Node | None |
| `getsum` | `trustee` u16, a trustee number of the round file | 2 bytes | Any party | None |
| `sum` | `trustee` u16, `file` byte string: the sum file of document 4, Section 7 | `MAX_MESSAGE` | Node with `RESULT` | None |
| `getresult` | No field | 0 bytes | Any party | None |
| `result` | The result encoding of Section 5.3 | 65,536 bytes | Node with `RESULT` | None |
| `pirquery` | `request_id` u32, `plugin` text (the `auth_plugin` identifier of the round), `body` byte string (document 5, Section 8) | `MAX_MESSAGE` | Wallet | None |
| `pirreply` | `request_id` u32, `body` byte string (document 5, Section 8) | `MAX_MESSAGE` | Node with `PIR` | None |

The limit of `inv`, `getdata` and `notfound` is 50,000 entries, so 1,650,004 bytes. The limit of `leaves` is 1,600,038 bytes. Both are below `MAX_MESSAGE`.

### 5.3 Compound fields

**Receipt entry.** One entry of `receipt` gives one batch root that holds the ballot hash:

| Field | Encoding | Content |
|---|---|---|
| `clerk_index` | u16 | The clerk of the batch root, in the order of the round file, from 0 |
| `batch_root` | 32 bytes | The batch root of the record |
| `height` | u32 | The height of the block of the record |
| `tx_index` | u32 | The position of the record in its block |
| `leaf_count` | u32 | The number of leaves of the leaf list |
| `leaf_index` | u32 | The position of the ballot hash in the leaf list, from 0 |
| `path` | list of at most 16 hashes | The audit path of the tree of document 2, Section 2.1 |

**Result.** The payload of `result`:

| Field | Encoding | Content |
|---|---|---|
| `round_id` | 32 bytes | The round |
| `final_list_hash` | 32 bytes | The hash of the final list (document 1, Section 13.8) |
| `counted` | u32 | The number of ballots of the counted list |
| `trustees` | list of u16 | The T trustee numbers whose sums the sender used, in increasing order |
| `proposals` | list | One element for each proposal, in the order of the round file |
| element of `proposals` | list of u64 | The total weight of each option, in the order of the options, D_a values |

The result is the output of document 1, Section 12. The weights are in vote units.

### 5.4 The codes of `refuse`

Each failure has its own code. A `refuse` holds no text.

| Code | Name | Meaning |
|---|---|---|
| 1 | `malformed` | The ballot does not decode by document 1, Section 13.4, or its padding is not zero |
| 2 | `wrong_round` | The `round_id` of the `hello` or of the ballot is not the round of the connection |
| 3 | `not_open` | The Zcash tip of the node is below `open_height`, and the ballot is not in the wanted set (Section 6.1) |
| 4 | `closed` | The Zcash tip of the node is above `close_height`, and the ballot is not in the wanted set |
| 5 | `auth_proof_invalid` | The plugin part of the ballot is not valid (document 1, Section 9, rule 2) |
| 6 | `vote_proof_invalid` | The vote proof does not verify (document 1, Section 9, rule 3) |
| 7 | `too_large` | The message is larger than its limit. The node then also closes the connection |
| 8 | `repeated_tag` | The node holds a different valid ballot with the same tag (Section 6.3) |
| 9 | `rate_limited` | The peer sent more ballots than the limit of Section 8.3 |
| 10 | `not_served` | The node does not serve this request: no `PIR` or `RESULT` service, or no result yet |
| 11 | `unsupported_version` | The versions of the two sides have no common value (Section 4.2) |

A receiver MUST ignore a `refuse` with an unknown code.

### 5.5 The rules of the receiver

**`hello`, `helloack`.** Section 4. A `hello` after the first one gives 100 points. Any message other than `hello` before the `hello` of the peer gives 100 points and closes the connection.

**`ping`, `pong`.** A receiver of `ping` answers `pong` with the same nonce. A `pong` with an unknown nonce gives no points, and the receiver ignores it.

**`inv`.** The receiver is a node. A client that gets `inv` ignores it.

- For each vector of type 1 whose ballot it does not hold, the node asks for the ballot with `getdata`. It asks one peer at a time. If the ballot does not come within 60 seconds, it asks the next peer that announced it.
- For each vector of type 2 whose leaf list it does not hold, it sends `getleaves`. The `clerk_index` is the clerk whose record holds that batch root on Zcash. If the node sees no such record yet, it waits for the record and asks then.
- An `inv` from a peer without the bit `NODE` gives 20 points.

**`getdata`.** The receiver answers with one `ballot` message for each ballot that it holds and serves (Section 7). It answers with one `notfound` for the other vectors. It MAY answer in several messages.

**`notfound`.** The receiver asks the next peer that announced the ballot, or the clerk of the leaf list (Section 6.4).

**`ballot`.** The receiver is a node. It does the steps of Section 6.1. It answers each `ballot` with exactly one `stored` or one `refuse`. A client that gets `ballot` without a `getdata` gives 100 points to the peer.

**`stored`.** The receiver records that the peer holds the ballot. A wallet uses it for the state "sent" (document 3, Section 10).

**`refuse`.** The receiver records the code for the reference. A node does not answer a `refuse`. A wallet acts by the code (Section 9.3).

**`getaddr`, `addr`.** Section 2.3. An entry with a `time` more than 10 minutes in the future is ignored. An `addr` from a peer without the bit `NODE` gives 20 points.

**`getleaves`.** For each entry, the receiver answers with one `leaves` if it holds that leaf list and serves it (Section 7). For the other entries it sends one `notfound` with vectors of type 2.

**`leaves`.** The receiver does these checks:

1. The leaf list was asked for by this connection. If not, it gives 20 points and ignores the message.
2. The leaf list gives the batch root by the tree of document 2, Section 2.1. If not, it gives 100 points and ignores the message.
3. A record of the clerk `clerk_index` on Zcash holds that batch root (document 2, Section 4). If the node has no such record yet, it keeps the leaf list for 2 hours and checks again. If no record comes, it drops the list. It gives no points, because the record can still be in the mempool.
4. The list has no repeated hash. If it has one, the leaf list is invalid by document 2, Section 2.1. The node stores it as evidence, gives no points, and does not serve it as a valid list.

Then the node adds each ballot hash of the list to its wanted set (Section 6.1). It asks with `getdata` for each ballot that it does not hold.

**`getreceipt`.** The receiver answers with one `receipt`. The list holds one entry for each batch root whose leaf list holds the ballot hash. Each such root is on Zcash with `confirmations` blocks above it. The list is empty if the node knows no such root. The list holds batch roots of any clerk, also of logs that are not certified.

**`receipt`.** A wallet checks each entry: the path gives the batch root from the ballot hash, `leaf_index` and `leaf_count` (document 2, Section 2.1). It also checks on Zcash that a record of the clerk `clerk_index` at `height` and `tx_index` holds that batch root (document 2, Section 4). An entry that fails a check gives 100 points, and the wallet ignores the entry.

**`getsum`.** A node with `RESULT` answers with `sum` if it holds a sum file of that trustee. It verified that file by document 4, Section 7 before it stored it. If not, it answers `refuse` with `not_served`.

**`sum`.** The receiver verifies the file by document 4, Section 7. A file that fails gives 100 points.

**`getresult`.** A node with `RESULT` answers with `result` after it computed the result (document 3, Section 11). Before that, it answers `refuse` with `not_served`.

**`result`.** A wallet compares the results of two nodes or more (Section 9.4). A wallet cannot verify a result alone, so a result gives no points.

**`pirquery`.** A node with `PIR` answers with one `pirreply` with the same `request_id`. A node without `PIR` answers `refuse` with `not_served`. A query whose `plugin` is not the `auth_plugin` of the round gives `refuse` with `malformed`. Document 5, Section 6 gives the rest of the rules.

## 6. Relay and validation

### 6.1 A ballot that a node gets

A node keeps a **wanted set**. It holds the ballot hashes of each leaf list that the node holds, and of each open entry at `round_address` (document 3, Section 6). For each `ballot` message, a node does these steps in order:

1. It computes the ballot hash. If it holds that ballot, it answers `stored` and stops.
2. It decodes the ballot (document 1, Section 13.4). If decoding fails, it answers `refuse` with `malformed` and stops.
3. If the `round_id` of the ballot is not the round, it answers `refuse` with `wrong_round` and stops.
4. If the ballot hash is not in the wanted set, it applies the time rule. If its Zcash tip is below `open_height`, it answers `not_open`. If its tip is above `close_height`, it answers `closed`. In both cases it stops.
5. The ballot hash can be outside the wanted set while the node holds a different valid ballot with the same tag. Then it answers `refuse` with `repeated_tag` and stops (Section 6.3).
6. It verifies the plugin part. If it is not valid, it answers `auth_proof_invalid` and stops.
7. It verifies the vote proof. If it does not verify, it answers `vote_proof_invalid` and stops.
8. It stores the ballot, and it answers `stored`.
9. It announces the ballot (Section 6.2). A clerk also includes it by document 3, Section 5.

A node MUST NOT store, announce or include a ballot before step 7 passes. A node MAY do steps 6 and 7 in the other order. The points of each failure are in Section 8.4.

### 6.2 Announcement

- When a node stores a new valid ballot that is not a repeat (Section 6.3), it announces the ballot hash with `inv` to each peer with the bit `NODE`.
- For each peer, it waits a random delay before it sends the `inv`. The delay is uniform from 0 to 2 seconds (P22). It puts each ballot of that delay into one `inv`.
- It does not announce a ballot hash to a peer that announced the same hash to it, or that sent it the ballot.
- A clerk that posts a batch root also announces its leaf list with an `inv` of type 2.
- A node announces a leaf list with type 2 when it stores the list, with the same delay.

### 6.3 Duplicates and repeats

- A **duplicate** is a ballot with a ballot hash that the node already holds. The node answers `stored`, and it does nothing else.
- A **repeat** is a valid ballot with the tag of a different valid ballot that the node holds already. Only the holder of the keys of a right to vote can make a repeat (document 5, Section 3).

**The first-ballot rule.** A clerk includes, and a node relays, only the first valid ballot of each tag that it holds. A ballot whose hash is named in any leaf list, or in an open entry, is still fetched, verified, stored and served, also when it is a repeat. The other documents refer to this rule. In detail:

- A clerk MUST NOT include a repeat in a batch root (document 3, Section 5, rule 6).
- A node MUST NOT announce or relay a repeat.
- A node refuses a repeat that is not in its wanted set (Section 6.1) with `repeated_tag`. It gives no points, because an honest node can see a different first ballot.
- A ballot in the wanted set is never refused as a repeat. The node fetches, verifies, stores and serves it. So a node can serve each ballot of each leaf list and each open entry, and a clerk can certify a log that holds a repeat (document 3, Section 8).
- The final list keeps the first valid ballot of each tag, in the order of positions on Zcash (document 3, Section 9). That first ballot can differ from the first ballot that one node got.

### 6.4 Leaf lists

- A node that sees a batch root on Zcash and does not hold its leaf list asks its peers with `getleaves`.
- If no peer sends it within 60 seconds, the node asks the clerk of that batch root. It connects to the network address of that clerk in the round file.
- A node verifies each leaf list by Section 5.5 before it stores or serves it.
- After a node gets a leaf list, it asks with `getdata` for each ballot of the list that it does not hold.
- A node that sees an open entry at `round_address` asks for the ballot with `getdata` if it does not hold it.
- A node that joins late compares the batch roots on Zcash with what it holds. It gets the rest with `getleaves` and `getdata`.

## 7. Serving and retention

- A clerk MUST serve each leaf list of its own batch roots from the time at which it posts the root. This is how a clerk publishes a leaf list (document 3, Section 5).
- A clerk MUST serve each ballot of its own log. It MUST also serve each ballot and leaf list of each log whose bit it set in its certificate (document 3, Section 8).
- An observer MUST serve each ballot and each valid leaf list that it holds, to any peer, with `getdata` and `getleaves`.
- A node MUST answer `getreceipt` from what it holds.
- The duty to serve starts when a node stores the data. It ends at the block at the height of the final height plus `retention` blocks. The proposal for `retention` is 103,680 blocks, about 30 days (P20).
- After that time a node MAY delete the data. A node SHOULD keep the data longer if it knows that the result is not yet public.
- A node that stops before that time SHOULD announce nothing more, and it SHOULD close its connections. It is then no longer a node of the round.
- A node serves the requests of one connection in the order in which they came. During the close delay (document 3, Section 7), a node MUST give the requests of clerks priority over the requests of clients.

## 8. Connections, limits and misbehaviour

### 8.1 Connections of a node

- A node keeps 8 outgoing connections to random addresses of its address book (P22). At most one of these goes to one IPv4 /16 network or to one IPv6 /32 network.
- A node accepts at most 125 incoming connections (P22). When it is full, it MAY close the incoming connection of a client that is idle for the longest time.
- A connection to a clerk, by a clerk, does not count in these numbers (Section 8.2).

### 8.2 Connections between the clerks

- Each clerk MUST try to keep one connection to each other clerk of the round file, at the network address of the round file.
- If a connection fails, the clerk tries again after a delay that doubles from 10 seconds up to 5 minutes.
- When two clerks have two connections between them, the clerk with the smaller `clerk_index` closes the connection that it accepted.
- A clerk MUST accept a connection from each other clerk. It does not refuse such a connection because of the limit of Section 8.1.

The second and the fourth rules need the claim `CLERK` in `hello`. A party that claims to be a clerk can take one such place. A clerk MAY limit each claimed `clerk_index` to one incoming connection, and it keeps its own outgoing connection to the address of the round file.

### 8.3 Rates and sizes

| Limit | Value (P22) | What a node does when a peer goes over it |
|---|---|---|
| Size of a frame | `MAX_MESSAGE` = 2,000,000 bytes | Closes the connection, 100 points |
| Size of a `ballot` | `MAX_BALLOT` = 1,048,576 bytes | `refuse` with `too_large`, closes the connection, 100 points |
| Entries of `inv`, `getdata`, `notfound` | 50,000 | Closes the connection, 100 points |
| Entries of `addr` | 1,000 | Closes the connection, 100 points |
| Entries of `getleaves` | 1,000 | Closes the connection, 100 points |
| Hashes of `leaves` | 50,000 (P23: the largest batch) | Closes the connection, 100 points |
| Ballots that a node did not ask for, from one connection | 10 at once, then one each 6 seconds (a token bucket) | `refuse` with `rate_limited`, no points |
| Open requests of one connection (`getdata`, `getleaves`, `getreceipt`, `getsum`, `getresult`, `pirquery`) | 64 | Ignores the request, 10 points |
| `pirquery` from one connection | 4 for each minute | `refuse` with `rate_limited`, no points |

A ballot from the wanted set, asked with `getdata`, does not count in the rate of ballots. A node that verifies a ballot spends about 0.42 s of one processor thread (measured, information only: document 5, Section 5.8). The rate limits the cost of a peer to about 7% of one thread.

### 8.4 Misbehaviour

A node gives points to a peer for each fault. At 100 points, it closes the connection and bans the IP address for 24 hours (P22). It does not ban the address of a clerk of the round file. It closes the connection to that clerk and connects again after the delay of Section 8.2.

| Fault | Points |
|---|---|
| A frame with a wrong `magic`, or a frame larger than its limit | 100, and close |
| A payload that does not decode, or bytes after its last field | 100 |
| A message before `hello`, or a second `hello` | 100, and close |
| An invalid ballot (codes `malformed`, `wrong_round`, `auth_proof_invalid`, `vote_proof_invalid`) from a peer with the bit `NODE` | 100 |
| The same from a client | 20 |
| A ballot that a client sends to a client | 100 |
| A `leaves` that does not give its batch root | 100 |
| A `leaves`, `inv` or `addr` that the receiver did not ask for, or from a client | 20 |
| A `receipt` entry or a `sum` file that fails its check | 100 |
| Too many open requests | 10 |
| A failed TLS handshake or TLS record, a closed link, a `refuse` with `repeated_tag`, `not_open`, `closed` or `rate_limited` | 0 |

A node MUST NOT give points for a fault that an honest peer can make. The codes `not_open` and `closed` depend on the Zcash tip of each node, so they give no points.

## 9. Wallets

### 9.1 The send of a ballot

A wallet does these steps:

1. It accepts the round file (document 3, Section 2.3).
2. It selects one clerk of the round file at random, and one observer or more that are not clerks. Each observer has a network address that differs from the address of that clerk.
3. It SHOULD select the observer from a list of its wallet maker with an operator that differs from the operator of that clerk.
4. It opens a connection to each, through the relay of Section 9.2 if it uses one. It SHOULD refuse a connection without `X25519MLKEM768` (Section 3.2).
5. It sends `ballot` to each.
6. It shows "sent" when one node answered `stored` (document 3, Section 10).
7. After `posting_window` plus `confirmations` blocks, it sends `getreceipt` to a node, and it checks the answer (Section 5.5).
8. It shows "confirmed" when one entry passes the checks (document 3, Section 10).

A wallet MUST send its ballot to at least one clerk and to at least one other observer. It is not required to send its ballot to every clerk. The network relays the ballot to the other clerks.

### 9.2 The network address of a wallet

A node that gets a ballot from a wallet sees the IP address of the wallet. So:

- A wallet SHOULD connect through Tor [^tor], or through a relay of an operator that differs from the operator of the node. Then no one operator holds both the IP address and the ballot.
- OHTTP [^ohttp] carries HTTP requests only. A wallet MAY use it for the HTTPS requests of document 3, Section 2.3 and document 4, Section 7. It cannot carry this TCP protocol.
- A wallet SHOULD use a new Tor circuit for each node and for each kind of use.
- A wallet SHOULD send its private queries (document 5, Section 6) to nodes that are not the nodes of its ballot.
- A user with more than one right to vote SHOULD send its ballots at different times, on different connections.

### 9.3 The answers to a wallet

| Answer | What the wallet does |
|---|---|
| `stored` | It records "sent" |
| `refuse` with `malformed`, `wrong_round`, `auth_proof_invalid`, `vote_proof_invalid` or `too_large` | It stops and shows the error to the user. The ballot is not valid, and no other node takes it |
| `refuse` with `not_open` | It sends the ballot again after `open_height` |
| `refuse` with `closed` | It shows that the round is closed. The ballot can still count if a clerk included it before the close |
| `refuse` with `repeated_tag` | It shows that a ballot with the same keys was sent before. Only the first counts |
| `refuse` with `rate_limited` | It sends again after 60 seconds, or to a different node |
| No answer within 120 seconds, or a closed connection | It sends to a different node |
| No receipt after `posting_window` plus `confirmations` blocks | It sends the ballot to other nodes. It MAY post an open entry (document 3, Section 6) |

### 9.4 The result for a wallet

- A wallet asks `getresult` from two nodes or more with different operators.
- If two answers differ, the wallet MUST show that fact (document 3, Section 10).
- A wallet MAY ask `getsum` for each trustee, and it MAY verify the sums with the totals if it holds them. It cannot compute the totals without all ballots, so a phone wallet usually relies on the comparison.

## 10. A trustee as a client

A trustee opens no port (document 4, Section 3). On this network it does these steps:

1. It opens outgoing connections to two observers or more with different operators. It sends `hello` with the service bits zero.
2. It reads the certified logs from Zcash itself (document 4, Section 4).
3. It asks the leaf list of each batch root of each certified log with `getleaves`. It checks each list by Section 5.5.
4. It asks each ballot of these lists with `getdata`, and it verifies each one (document 1, Section 9).
5. If no observer serves a ballot, it asks each clerk that set the bit of that log. Each such clerk must serve it (Section 7).
6. It sends no `ballot`, no `inv` and no `addr`. It accepts no incoming connection.

A trustee publishes its sum by HTTPS at its own domain, by document 4, Section 7: the path `https://<domain>/.well-known/zcash-poll/<config_id hex>/<round_id hex>/sum`, with the content type `application/octet-stream`. It sends no sum on this network. A node with `RESULT` fetches the sum files from the domains of the trustees, verifies them, and serves them with `sum`.

## 11. The network assumption

The close of document 3, Section 7 waits `close_delay` blocks after `close_height`. Then each clerk posts its certificate (document 3, Section 8). An honest clerk sets the bit of an honest log only if it holds every ballot of that log. These are the ballots behind its batch roots at or below `close_height`. So the certificates are correct only under this assumption.

**Assumption N.** Let a batch root of an honest clerk be in a block at or below `close_height`. Then each honest clerk holds its leaf list and each of its ballots, and verified them, before the block at the height `close_height + close_delay`.

This document makes the assumption likely by these rules:

- Each honest clerk has a direct connection to each other honest clerk (Section 8.2). So delivery between two honest clerks needs no observer.
- An honest clerk announces each leaf list and each ballot at once (Section 6.2), and it serves them (Section 7).
- Each honest clerk relays and stores each valid ballot during the round. So at the close, an honest clerk holds most ballots already. It still needs the ballots that another clerk got in the last posting window.

The cost of the last step. With `batch_size` = 1, a clerk posts a batch root at once for each ballot. Let B be the number of ballots that reach any clerk in the last `posting_window` before `close_height`. Each honest clerk must receive and verify up to B ballots of about 214 kB in `close_delay` blocks. With the proposed 24 blocks of 25 seconds, that is 600 seconds (P14, ZIP 218 [^zip218]).

| B | Data | Bandwidth in 600 s | Verification on one thread, at about 0.42 s each |
|---|---|---|---|
| 100 | about 21 MB | about 0.3 Mbit/s | about 42 s |
| 1,000 | about 214 MB | about 2.9 Mbit/s | about 420 s |
| 10,000 | about 2.1 GB | about 29 Mbit/s | about 4,200 s |

- A clerk MUST have the bandwidth and the processors for the value of B that the round expects. With B = 10,000, a clerk needs about 8 threads for the verification.
- The values of `posting_window`, `close_delay` and `cert_window` MUST give the network and Zcash enough time for this (document 3, Section 14).
- A round with a larger expected B MUST use a larger `close_delay`.

If assumption N fails, an honest clerk does not set the bit of an honest log. That log can then lose its certification, and a ballot that is only in that log does not count (document 3, Security and privacy considerations).

The assumption is about the clerks only. A wallet and a trustee do not need it. A trustee waits until the final list is fixed. Then it fetches the ballots, with no time limit except the sum deadline of document 4, Section 4.

# Conformance by role

| Role | Sections | Requirements |
|---|---|---|
| Wallet | 2, 3, 4, 5, 9 | It MUST use TLS 1.3 and offer `X25519MLKEM768` (Section 3.2). It MUST send its ballot to one clerk and one other observer (Section 9.1). It MUST check a receipt before it shows "confirmed". It SHOULD use a relay (Section 9.2), and it SHOULD refuse a connection without `X25519MLKEM768`. It MUST NOT accept incoming connections |
| Observer | 1 to 8 | It MUST verify a ballot before it stores or announces it (Section 6.1). It MUST answer each `ballot` with `stored` or `refuse`. It MUST serve what it holds for the retention time (Section 7). It MUST keep the limits of Section 8. It MUST implement Section 3: TLS 1.3, `X25519MLKEM768`, the ALPN identifier, and no check of the certificate of a peer |
| Clerk | The sections of an observer, and 8.2 and 11 | It MUST serve its leaf lists from the time it posts a root. It MUST keep a connection to each other clerk. It MUST have the capacity of Section 11 |
| Trustee as a client | 2, 3, 4, 5, 10 | It MUST NOT accept incoming connections. It MUST fetch from two observers or more of different operators. It MUST verify each leaf list and each ballot. It sends no ballot, `inv` or `addr` |

# Test vectors

An implementation needs these vectors. This draft gives no values. They are to be made with the first implementation.

1. The network address of each `network` value, with valid and invalid lengths.
2. The frame of each message of Section 5.2, with its payload, for one round.
3. Payloads that a decoder MUST refuse. These include trailing bytes, a count above the limit and a `has_listen` value of 2. They also include a `clerk_index` other than 65,535 with the bit `CLERK` clear.
4. The TLS settings of an initiator: the ALPN identifier `zpq-net/1`, the group `X25519MLKEM768` (0x11EC) with a key share of 1,216 bytes, the cipher suites, and no extension `server_name`. The test vectors of TLS 1.3 and of the hybrid group come from the TLS implementation and from RFC 10024. This document adds none.
5. Handshakes that a responder refuses: no ALPN extension, a different ALPN identifier, and an initiator that offers only `x25519`.
6. A stream with two frames in one TLS record, and one frame across three TLS records.
7. The `refuse` message of each code.
8. A `receipt` with one entry for leaf lists of 1, 2, 3, 5 and 50,000 hashes, with the audit path of document 2, Section 2.1.
9. A `result` for a round of two proposals of 2 and 8 options.
10. A sequence of messages and the points of Section 8.4 after each one.
11. The steps of Section 6.1 for a duplicate, a repeat, a repeat in the wanted set and a ballot after `close_height`.

# Rationale

- **The model of Bitcoin.** It is small and known: an inventory by hash, a fetch by hash and a gossip of addresses. A ballot is valid by its own proofs, so each node can check what it relays. An earlier draft also considered libp2p with gossipsub [^libp2p], as the Ethereum consensus specifications use it [^eth-p2p]. That stack is larger, and a poll needs only a few message kinds.
- **Where this protocol follows Bitcoin** [^bitcoin-p2p]. `hello` and `helloack` take the place of `version` and `verack`. `inv`, `getdata`, `notfound`, `getaddr`, `addr`, `ping` and `pong` keep their names and their roles. `ballot` takes the place of `tx`. The address gossip is the gossip of Bitcoin. Its rules are also the same: one `getaddr` for each connection, the relay of a small `addr` to two peers, and network groups for outgoing connections. The address encoding takes the network numbers of BIP 155 [^bip155].
- **Where it differs.**
  - The frame has no checksum, because TLS authenticates each byte, as the encryption of BIP 324 does [^bip324]. So the header has 20 bytes, not 24.
  - The magic is the first 4 bytes of `round_id`, so each round has its own network.
  - Each connection uses TLS 1.3 with a hybrid post-quantum key exchange. Bitcoin has no encryption in its first transport, and BIP 324 specifies a transport of its own.
  - A node answers each `ballot` with `stored` or `refuse`. Bitcoin removed `reject` (BIP 61 [^bip61]) from Bitcoin Core, because a sender could not trust it. Here a wallet needs a fast answer, and the receipt on Zcash is the evidence that it can trust.
  - `refuse` holds a typed code and no text.
  - The messages for leaf lists, receipts, sums, the result and private queries are new.
  - The seeds are the clerks of a signed round file, not DNS seeds.
  - Inventory vectors have a type of 1 byte, not 4.
- **TLS 1.3 with a standard hybrid group.** The data verifies itself, so the network needs encryption against a passive party, not an identity. TLS 1.3 with `X25519MLKEM768` gives that with no cryptography that is specific to this protocol. The group is an IETF standard (RFC 10024 [^rfc10024]), and common TLS libraries implement it, for example OpenSSL, BoringSSL, rustls and the TLS package of Go. So an implementer writes no key exchange and no record layer, and a review of this document needs no review of a new construction.
- **The hybrid group on each connection.** The vote, the proofs and the signatures are post-quantum by themselves. The network carries only the link between an IP address and a ballot, and the private queries. The hybrid group protects that link against a recording that a quantum computer reads later. It adds about 1.2 kB to the first message of the initiator and about 1.1 kB to the answer of the responder. So this document asks for it on each connection. Open parameter P27 asks whether a party MUST refuse a classical key exchange.
- **A certificate that no party checks.** TLS 1.3 requires a certificate of the responder. With no certificate authority, a self-signed certificate or a raw public key completes the handshake. A check would give nothing, because the network has no identity of a node (open issue 4).
- **Two sends, not a send to every clerk.** One clerk and one other observer of a different operator are sufficient. If one drops the ballot, the other one relays it. A rule to send to every clerk was not selected. It costs each wallet more connections, and the receipt shows a drop.
- **Clerks connected to each other.** The close delay depends on fast delivery between honest clerks. A direct connection makes that delivery independent of the observers.
- **The first-ballot rule (Section 6.3).** A repeat comes only from the holder of the keys, and it never counts. To relay or include it gives no value and lets a voter with one right fill the network and the logs of the clerks. So the rule removes a cost and harms no other voter. A ballot in a leaf list is still fetched and served, so the certificates stay possible.
- **No padding of the stream.** All ballots have the same size, so the size shows no vote. The fact of a send is visible to an observer of the link in any case, and a relay hides it better than padding.

# Security and privacy considerations

- **Data integrity.** A node checks each ballot against its proofs, and each leaf list against its batch root on Zcash. A dishonest peer can only withhold data, or send data that a node refuses.
- **Eclipse.** A party that controls all peers of a node can hide ballots from it. The direct connections between clerks, the seeds in the signed round file and the network groups of Section 8.1 make this harder. A wallet that sends to a false clerk address gets no receipt, and it sends again (Section 9.3).
- **No identity of a clerk.** A party on the path of a wallet can answer in place of a clerk. It cannot make a receipt, because the receipt is checked on Zcash. Open issue 4 discusses an identity proof.
- **Denial of service.** A ballot costs about 0.42 s of verification (information only). The token bucket of Section 8.3 limits one connection. A party with many connections or many IP addresses can still use the processors of a node. A node SHOULD limit the incoming connections for one IPv4 /24 network or one IPv6 /48 network.
- **Spam with valid ballots.** One right to vote can make many valid ballots with one tag. A node relays no repeat (Section 6.3). Each later ballot costs its maker a full proof, about 4 seconds on 6 threads (document 5, Section 5.8).
- **Recording of the traffic.** Section 3.5 lists what a recording reveals with `X25519MLKEM768` and with a classical key exchange.
- **An active party on the path.** The peers do not authenticate each other (Section 3.3). So a party on the path can end the TLS connection itself and read the messages. It cannot change a ballot, a leaf list, a receipt or a sum without detection, because a party checks each one by its proofs, its hash or Zcash. It sees what a node sees. A wallet that needs to hide its IP address from such a party uses a relay (Section 9.2).
- **IP addresses.** A node that gets a ballot from a wallet sees the IP address of the wallet. It cannot read the ballot. Other nodes do not learn where a ballot came from, because each node announces after a random delay. A relay of Section 9.2 removes the link.
- **The time of a ballot.** The batch roots show the time at which a clerk got a ballot, to one posting window (document 3).
- **Private queries.** The number of queries of a wallet is padded by document 5, Section 6. The node that answers sees the IP address, so a wallet uses a different node and a different relay circuit for its ballot.
- **A trustee.** A trustee accepts no connection, so no wallet can send data to it. The operators of the observers see the IP address of the trustee and the ballots that it asks for. These ballots are public.
- **Clerk claims.** The bit `CLERK` is not checked. A party can claim it to get a place among the connections of a clerk. A clerk keeps its own outgoing connection to each address of the round file. So a false claim does not cut it from the real clerk.

# Open issues

1. P22, the limits of the network. The proposed values are in Section 8.3 and Section 8.4: `MAX_MESSAGE` 2,000,000 bytes, `MAX_BALLOT` 1,048,576 bytes, 50,000 inventory entries and 1,000 address entries. They also include 8 outgoing and 125 incoming connections, a relay delay of 0 to 2 seconds, a ban of 24 hours and port 8380. The values come from Bitcoin and from the size of a ballot. They need a test on a real network.
2. P27, a classical key exchange. Proposed: a party MUST implement and offer `X25519MLKEM768`, and it SHOULD refuse a connection without it (Section 3.2). Open: whether the refusal becomes MUST. A MUST removes the classical case of Section 3.5. It also excludes a TLS library that does not implement the hybrid group.
3. P20, the retention: 103,680 blocks (about 30 days) after the final height. It must cover the deadline of the sums and a time for public checks (document 4).
4. An identity of a clerk on the network. A clerk could sign a value of the TLS exporter of the connection [^rfc9846] with its Bonsai key (document 2, Section 5). That needs a message signature with domain separation in ZIP 274, which is to verify. Without it, the bit `CLERK` is a claim.
5. P14 and Section 11: the value of `close_delay` for a round with many ballots near the close. The table of Section 11 gives the cost. A measurement of verification on the machines of the clerks is needed.
6. The rate limits of Section 8.3. They assume a verification of about 0.42 s, a measurement of the experimental proof system. A different proof system changes them.
7. The relay through Tor of a TCP connection to a node that has a DNS name or an onion address. A clerk SHOULD publish an onion address in the round file. Whether the round file has a field for a second address is open (document 3, Section 2.5).
8. A list of observers of the wallet makers, with their operators. Its form and its signature are open.
9. P25, the content of `pirquery` and `pirreply` (document 5, Section 8).
10. The entry of the suffix `zcash-poll` in the IANA list of `.well-known` names (RFC 8615), for the paths of document 4, Section 7.
11. The entry of the ALPN identifier `zpq-net/1` in the IANA registry of TLS ALPN protocol identifiers (RFC 7301).

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^bitcoin-p2p]: The Bitcoin peer-to-peer network: https://developer.bitcoin.org/reference/p2p_networking.html
[^bip61]: BIP 61, Reject P2P message: https://github.com/bitcoin/bips/blob/master/bip-0061.mediawiki
[^bip155]: BIP 155, addrv2 message: https://github.com/bitcoin/bips/blob/master/bip-0155.mediawiki
[^bip324]: BIP 324, Version 2 P2P Encrypted Transport Protocol: https://github.com/bitcoin/bips/blob/master/bip-0324.mediawiki
[^rfc9846]: RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3, July 2026. It obsoletes RFC 8446: https://www.rfc-editor.org/rfc/rfc9846
[^rfc10024]: RFC 10024, Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3, August 2026 (the Internet-Draft draft-ietf-tls-ecdhe-mlkem). It defines `X25519MLKEM768`: https://www.rfc-editor.org/rfc/rfc10024
[^iana-tls]: IANA, Transport Layer Security (TLS) Parameters, TLS Supported Groups and TLS Cipher Suites: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml
[^rfc7250]: RFC 7250, Using Raw Public Keys in Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS): https://www.rfc-editor.org/rfc/rfc7250
[^rfc7301]: RFC 7301, Transport Layer Security (TLS) Application-Layer Protocol Negotiation Extension: https://www.rfc-editor.org/rfc/rfc7301
[^fips203]: FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard: https://csrc.nist.gov/pubs/fips/203/final
[^zip218]: ZIP 218, block target spacing of 25 seconds from NU7: https://zips.z.cash/zip-0218
[^zip273]: ZIP 273, Post-Quantum Transparent Protocol: https://zips.z.cash/zip-0273
[^tor]: The Tor Project: https://www.torproject.org/
[^ohttp]: RFC 9458, Oblivious HTTP: https://www.rfc-editor.org/rfc/rfc9458
[^libp2p]: The libp2p specifications, gossipsub: https://github.com/libp2p/specs/tree/master/pubsub/gossipsub
[^eth-p2p]: The Ethereum consensus specifications, the networking interface: https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/p2p-interface.md
