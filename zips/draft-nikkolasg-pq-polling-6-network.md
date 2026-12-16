    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Network
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-13
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

The six documents of this protocol use one set of terms. The index document (`draft-nikkolasg-pq-polling-0-index.md`) lists all of them. This document uses the terms below. Each term in bold is defined where it is listed.

- **Round.** A round is one poll period. It has one configuration, one set of proposals and one set of trustees.
- **Round file.** The round file is the public file that configures a round. It is the static file, followed by the trustee blocks (document 3, Section 2).
- **`round_id` and `config_id`.** `round_id` is H over the canonical bytes of the round file, and `config_id` is H over the canonical bytes of the static file (document 3, Section 2.5). H is the hash function of the suite of the round (document 1, Section 13.2).
- **Ballot.** A ballot is the one message that a wallet makes for one vote in a round. It covers each proposal of the round (document 1, Section 8).
- **Ballot hash.** The ballot hash is H with the label `ZPQ_ballot______` over the encoding of a ballot (document 1, Section 13.4).
- **Anonymous tag.** The anonymous tag is a public value of a ballot that the authentication proof outputs. One right to vote gives one anonymous tag in a round. It is not a Zcash nullifier (document 5 states how the two differ). The ballot field `tag` holds it.
- **Authentication module.** The authentication module is the part of the protocol that proves the right to vote and its weight (document 1, Section 5). The field `auth_plugin` of the round file names it, and the field `plugin_part` of a ballot holds its data. The first one is the coinholder module of document 5.
- **Wallet.** A wallet is the software of a voter. It makes a ballot and sends it to clerks through the interface for wallets (Section 12).
- **Trustee.** A trustee is a party that holds a decryption key for one round (document 4).
- **Clerk.** A clerk is a program that any party can run. It receives ballots, verifies them, stores them, passes them on to other clerks and serves them to anyone. A clerk that its operator starts with a Zcash key also posts batch roots on the board. That is a setting of the program, not a different role. No list names the clerks (document 3).
- **Node.** A node is a clerk or a trustee node. A node speaks the node protocol of Sections 3 to 8 with other nodes.
- **Trustee node.** A trustee node is a trustee as a member of the network. It speaks the node protocol of this document on the connections that it opens to clerks, and it accepts no connection.
- **Interface for wallets.** The interface for wallets is a small HTTP interface that each clerk that accepts connections offers (Section 12). A wallet speaks only this interface, and it does not speak the node protocol.
- **Relay.** A relay is a service that passes the messages of a wallet on to a clerk, so that the clerk does not see the IP address of the wallet. Tor and an OHTTP relay are examples. The relay sees the IP address of the wallet and not the ballot. The first clerk sees the ballot, with its anonymous tag, and not the IP address. To link a ballot to an IP address, the relay and that clerk must work together.
- **Peer.** The peer of a node is the clerk or the trustee node at the other end of one connection of the node protocol.
- **Operator.** The operator of a node, a relay or a trustee is the person or organisation that runs it.
- **The board.** The board is the one public record of the ballots that every party reads in the same order and that no party can change. The voting literature calls it a bulletin board. In this design the board is Zcash (document 3).
- **Record.** A record is a Zcash transaction that pays `record_amount` zatoshis to `round_address`, with data in the form of document 2, Section 2.
- **Log.** The log of a round is the ordered sequence of all records of the round at `round_address` (document 2).
- **Batch root.** A batch root is a record with the root of a hash tree over the ballot hashes of one batch (document 2, Section 2.1). Any party can post one. A batch root is in the round if its block is at or above `open_height` and at or below `close_height`.
- **Leaf list.** The leaf list of a batch root is the list of the ballot hashes under that root.
- **Root list.** The root list of a round is the list of the batch roots in the round, in the order of the board (document 3, Section 5).
- **Heights of the round.** The round file gives the heights `open_height` and `close_height`. A batch root is in the round if its block is between these heights, and `close_height` is the close of the round (document 3, Section 2).
- **Receipt.** A receipt for a ballot is an inclusion path from the ballot hash to a batch root in the round, with `confirmations` blocks above the block of that root.
- **Certificate.** The certificate of a trustee is its statement on the board, after the close, of the batches that it holds in full. It has one bit for each batch root of the root list (document 3, Section 8).
- **Batch root that counts.** A batch root counts when at least f + 1 trustees set its bit in certificates that count (document 3, Section 9). The letter f is the largest number of trustees that can be dishonest or absent.
- **Final list.** The final list is the ordered list of the ballots of the batch roots that count, with the first valid ballot for each anonymous tag (document 3, Section 9).
- **Round values.** The close delay, the certificate window and the confirmations are the round values `close_delay`, `cert_window` and `confirmations`, in blocks (document 3, Section 2). The posting window `posting_window` is a setting of a clerk that posts batch roots, with a recommended value of 24 blocks (document 3, Section 5). The post margin `post_margin` is the number of blocks that a posted record is assumed to need to be in a block, 4 blocks (document 3).
- **Final height.** The final height is `close_height + close_delay + cert_window` (document 3, Section 14).
- **Sum.** The sum of a trustee is the list of numbers that it decrypts, with its decryption proof, in the sum file of document 4, Section 7.
- **Result.** The result is, for each option of each proposal, the combined weight of all votes for that option (document 1, Section 12).
- **Inventory vector.** An inventory vector is a pair of a type and an identifier of 32 bytes that names one ballot or one leaf list (Section 5.1).
- **Repeat.** A repeat is a valid ballot with the anonymous tag of a different valid ballot that a node holds already. The first-ballot rule of Section 6.3 states what a node does with it.

# Abstract

This document specifies the network of a post-quantum coinholder poll: how the ballots and the leaf lists move between the parties of a round, so that each trustee can fetch every batch before it posts its certificate, and so that any party can fetch the ballots of the final list.

The nodes are the clerks of a round, and anyone can run one. They exchange ballots and leaf lists in the node protocol, over TCP with TLS 1.3 and a standard hybrid post-quantum key exchange. A wallet uses a separate small HTTP interface of a clerk, through a relay that hides its IP address. The design follows the peer-to-peer protocol of Bitcoin: a node announces data by its hash, a peer fetches data by its hash, and nodes pass on the addresses of other nodes. A node verifies a ballot before it stores or announces it. A wallet sends its ballot to two or more clerks with different operators. It gets an answer when a node stored the ballot, and later a receipt with a path to a batch root on Zcash. A trustee is a node that opens connections to clerks and accepts none. It receives each ballot from a clerk during the round, and it announces and serves what it holds on its connections. The document gives each message with its byte encoding, its size limit and the rule of the receiver. It also states the network assumption that the close delay of document 3 relies on.

This document is document 6 of six draft ZIPs that specify the protocol together:

1. Document 1, the voting layer, specifies the ballot, its proofs, the count and the encodings.
2. Document 2 specifies a generic public log on Zcash: how parties put hashes and short statements on Zcash, and how a reader reads them.
3. Document 3 specifies the board: the batch roots, the certificates of the trustees, the clerks and the final list.
4. Document 4 specifies the rules for a trustee and how a trustee publishes its sum.
5. Document 5 specifies the coinholder module, which proves the right to vote with Zcash notes.
6. Document 6, this document, specifies how wallets, clerks and trustees exchange ballots and leaf lists.

This document uses documents 1, 2, 3, 4 and 5.

# Motivation

The board of document 3 puts only 32-byte hashes on Zcash. A full ballot is about 214 kB, so it does not fit in a Zcash record. Clerks keep the ballots available, and after the close each trustee states on the board which batches it holds in full. So the ballots must reach clerks, the trustees must be able to fetch them, and every party must be able to fetch the ballots of the final list. The network does this job.

Two implementations must work together. So the messages need an exact encoding, a size limit and a rule for each error. This document specifies them.

The close of document 3 has a delay of `close_delay` blocks before the trustees read the root list. During the delay, the last batch roots get into blocks and their data reaches the clerks. The certificates are complete only if the network delivers the batches to the trustees in time. This document states that assumption in Section 11.

# Requirements

- Each valid ballot that one honest clerk gets comes to the other honest clerks that the network connects.
- A node verifies a ballot before it stores or announces it. An invalid ballot does not travel further than one connection.
- Any party can run a node with no permission. A party checks each ballot against its ballot hash and each leaf list against its batch root on Zcash. So a node needs no trust in its peers.
- A wallet knows when one node stored its ballot, and it can get a receipt from any node.
- A trustee opens no port, and it gets the ballots of the final list from nodes of two or more operators.
- Each connection is encrypted. A party that records the traffic does not read the ballots or the messages, also later with a quantum computer.
- Two implementations of this document can work together. Each message has one encoding and one size limit.
- A node with a peer that breaks a rule can stop the work for that peer at a known cost.

# Non-requirements

- The safety of the vote does not depend on the network. The encryption of the vote, the proofs and the signatures are post-quantum (documents 1 and 2). The network uses a standard hybrid post-quantum key exchange because it costs nearly nothing (Section 3.2). The rule that refuses a classical key exchange is a SHOULD (open parameter P26).
- The transport gives no identity of a peer (Section 3.3).
- The network does not hide a wallet from the clerk that gets its ballot. A wallet hides its IP address with a relay (Section 9.2).
- The network gives no proof that a node posts batch roots. A ballot and a leaf list are checked by their hashes, and a receipt by the board, so the network needs no identity of a node (open issue 4).
- The network does not guarantee delivery if every clerk that a wallet uses drops its ballot. Document 3 states the trust.
- The network does not hide the fact that a wallet sent a ballot from a party that watches the link of the wallet (Section 3.5).

# Specification

## 1. Roles

| Role | Opens connections | Accepts connections | Relays | Serves |
|---|---|---|---|---|
| Wallet | HTTP requests to two clerks or more, through a relay (Section 12) | No | No | Nothing |
| Clerk | To other clerks | Yes, if it posts no batch roots | Valid ballots, leaf lists, addresses | Ballots and leaf lists to peers. If it accepts connections, it also offers the interface for wallets (Section 12) |
| Trustee node | To two clerks or more of different operators | No | Valid ballots and leaf lists that it holds, on the connections that it opened | Ballots and leaf lists that it holds, on the connections that it opened. It publishes its sum by HTTPS (document 4, Section 7) |

- There are three kinds of party. A clerk speaks the node protocol, and if it accepts connections, it also offers the interface for wallets. A trustee node speaks the node protocol on the connections that it opens, and it accepts none. A wallet speaks only the interface for wallets.
- A party that writes on the board accepts no connection. A trustee MUST NOT accept a connection, and a clerk that posts batch roots SHOULD accept no connection. A clerk that posts batch roots opens connections to other clerks and receives the ballots from them, for two reasons: its Zcash key is then on a machine that the internet cannot reach, and the party that writes on the board has no contact with a wallet. The clerk software does this by default when its operator starts it with a Zcash key. On the network, such a clerk looks like any other clerk, and no message says that a clerk posts batch roots.
- A clerk that posts batch roots follows the same rules as each other clerk.
- A trustee node sets the bit `NODE` in its `hello` and sends no listen address. It posts no batch root. It MUST NOT accept a connection.
- A clerk cannot tell a trustee node from a clerk that accepts no connection, because the network has no identity of a node (Section 3.3). A clerk can tell only that the peer opened the connection, set the bit `NODE` and sent no listen address. It sees the IP address of the peer.

## 2. Discovery

### 2.1 The seeds

- The round file names no clerk. A clerk, a wallet and a trustee start from a list of addresses of clerks. The software maker of the party publishes the list, or the operator of the party configures it. These addresses are the seeds of the network.
- The list SHOULD give the operator of each clerk, so that a wallet and a trustee can select clerks of different operators (open issue 8).
- This network has no DNS seed.

### 2.2 The network address

A network address has this encoding (Section 5.1 gives the conventions):

| Field | Encoding | Content |
|---|---|---|
| `network` | u8 | 1: IPv4. 2: IPv6. 4: Tor v3 onion service. 128: a DNS name |
| `address` | byte string | 4 bytes for IPv4, 16 bytes for IPv6, 32 bytes (the public key of the onion service) for Tor v3, 1 to 253 ASCII bytes for a DNS name |
| `port` | u16 | The TCP port. 0 is invalid |

- The values 1, 2 and 4 of `network` are the values of BIP 155 [^bip155]. The value 128 is new.
- A receiver MUST ignore an address with an unknown `network` value, or with an `address` of a wrong length.
- An address with `network` 128 is allowed in a list of clerks (Section 2.1) and in `hello`. A node MUST NOT relay it in `addr`, because a DNS name can point to any host.
- The default port of a node is 8380 (open parameter P21).

### 2.3 The address gossip

- A node keeps an address book of at most 4,096 entries. An entry holds a network address, its service bits and the time at which a node last saw it.
- A node asks a new peer with `getaddr` after the handshake. It sends `getaddr` at most one time on a connection.
- A node answers `getaddr` one time on a connection, with at most 1,000 entries of its address book. It selects them at random from the entries seen in the last 3 hours.
- A node can learn a new address in an `addr` of 10 entries or fewer. It then relays that `addr` to two random peers with the bit `NODE`. This is the rule of Bitcoin.
- A node MUST NOT put in its address book the address of a peer that sent no listen address. A trustee node and a clerk that posts batch roots send no listen address.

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
- A party SHOULD refuse a connection whose key exchange is not `X25519MLKEM768`. It closes the connection with a TLS alert. Whether this rule becomes MUST is open parameter P26.

Other rules of the TLS connection:

- **Cipher suites.** A party MUST implement `TLS_AES_128_GCM_SHA256` and `TLS_CHACHA20_POLY1305_SHA256` [^rfc9846]. It MAY also implement `TLS_AES_256_GCM_SHA384`. The usual selection of TLS 1.3 applies.
- **ALPN.** The initiator sends the extension ALPN (Application-Layer Protocol Negotiation) [^rfc7301] with the one identifier `zpq-net/1`. The identifier names this protocol: the frame of Section 3.4 and the message `hello`. The protocol version is agreed in `hello` (Section 4.2). The responder MUST select `zpq-net/1`. If the initiator sends no ALPN extension or a different identifier, the responder closes the connection with the alert `no_application_protocol`.
- **No server name.** The initiator MUST NOT send the extension `server_name`. That extension is not encrypted, and the responder needs no name.
- **No early data.** A party MUST NOT send or accept 0-RTT data, because an attacker can replay it.
- **Resumption.** A party MUST NOT resume a session with the mode `psk_ke`, because that mode has no key exchange. A wallet and a trustee SHOULD NOT resume a session, because a resumption ticket links two of their connections.
- A party MUST close the connection if the TLS handshake fails or if a TLS record fails to decrypt.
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
| `length` | u32 | The length of `payload`, at most `MAX_MESSAGE` = 2,000,000 bytes (P21) |
| `payload` | `length` bytes | The fields of the message (Section 5) |

- A frame can use more than one TLS record, and one TLS record can hold the end of one frame and the start of the next frame. A receiver reads the frames from the stream.
- The integers of this document are little-endian (document 1, Section 13.1). This holds also for `length`.

A receiver does these checks in order:

1. If `magic` is not the first 4 bytes of `round_id`, it closes the connection.
2. If `length` is larger than the limit of the message in Section 5.2, it closes the connection. It does not read the payload.
3. If `command` is not a name of Section 5.2, it reads and ignores the payload. So a later version can add messages.
4. If the payload does not decode by the encoding of the message, or if bytes follow the last field, it closes the connection (Section 8.4). This check does not apply to the payload of `ballot`, which Section 6.1 checks.

The frame differs from the Bitcoin header of 24 bytes in one way. It has no checksum field. TLS authenticates each byte of the stream, as the encryption does in the v2 transport of BIP 324 [^bip324].

### 3.5 What a recording of the traffic reveals

| Case | What a party that records the traffic sees today | What it can read later with a quantum computer |
|---|---|---|
| Key exchange `X25519MLKEM768` (Section 3.2) | The IP addresses, the times and the sizes of the TLS records. The ClientHello is not encrypted, so it shows the ALPN identifier `zpq-net/1` and the offered groups. | Nothing more, as long as ML-KEM-768 holds |
| Classical key exchange only, if a party accepts it (P26) | The same | Every message of the connection: each ballot with its IP address, each private query, each request of a trustee |

With the hybrid group, a recording reveals the size and the time of the messages and the content of the ClientHello. It does not reveal the content of a message, also to a future quantum computer. In the second case:

- A ballot that such a party reads later shows no vote and no weight. The encryption of the vote and the hidden weight are post-quantum (document 1). It shows the anonymous tag and the IP address of the sender.
- The anonymous tag lets a holder of the nullifier deriving key nk link the ballot to its keys (document 5, Section 6). With T trustees that collude, a party that links an IP address to a ballot learns the choice and the weight of that address.
- A recording of the private queries can show which notes a wallet asked for, if the PIR scheme is classical (document 5, Section 6).
- So a wallet SHOULD refuse a connection without `X25519MLKEM768` (Section 3.2), and it MUST use a relay of Section 9.2.

Traffic size. All ballots of a round have the same size, because the proofs have a fixed size and the layout is fixed (document 1, Section 13.4). So the size of a ballot shows nothing about the vote, the weight or the number of notes. A connection that carries about 214 kB from a wallet to a node still shows that the wallet sent a ballot. This document does not pad the stream to hide that fact. A padded stream would cost each wallet a large constant traffic, and a wallet that needs to hide it uses a relay (Section 9.2).

## 4. Handshake and versions

### 4.1 `hello` and `helloack`

After the TLS handshake, each side sends `hello` at once. It sends no other message before it gets the `hello` of the other side. Then each side sends `helloack`.

The fields of `hello` are in Section 5.2. The service bits are these:

| Bit | Name | Meaning |
|---|---|---|
| 0 | `NODE` | The sender stores, verifies, relays and serves ballots and leaf lists. Each node sets it to 1 |
| 2 | `PIR` | The sender is a clerk whose interface for wallets answers private queries (Section 12, document 5, Section 6) |
| 3 | `RESULT` | The sender answers `getsum` and `getresult`, and its interface for wallets serves sums and the result |

The other bits MUST be 0 when a party sends them. A receiver ignores them.

A receiver of `hello` does these checks:

1. If `round_id` is not the round of the connection, it sends `refuse` with the code `wrong_round` and closes the connection.
2. If `nonce` is equal to the nonce of a `hello` that it sent itself, it closes the connection. This is a connection to itself.
3. It does the version check of Section 4.2.


### 4.2 Versions

- This document specifies the protocol version 1.
- Each side sends in `hello` the highest version that it implements. Both sides then use the smaller of the two values.
- That value can be lower than the lowest version that a side implements. Then that side sends `refuse` with the code `unsupported_version` and closes the connection.
- A later version MUST keep the ALPN identifier and the frame of Section 3, and the message `hello`, so that two versions can agree.
- The version of this network is independent of the suite of the round (document 1, Section 15). A suite does not select a network version.

### 4.3 Time limits of a connection

- A responder closes a connection whose TLS handshake and `hello` are not complete within 30 seconds.
- A node sends `ping` to a peer after 2 minutes with no message from that peer. It closes the connection if the `pong` does not come within 60 seconds.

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
| `hello` | `version` u32, `services` u64, `round_id` 32 bytes, `time` u64 (Unix seconds), `nonce` u64, `best_height` u32 (the Zcash height that the sender has), `has_listen` u8 (0 or 1), `listen` network address if `has_listen` is 1, `user_agent` text of at most 256 bytes | 1,000 bytes | Each side, first | `version` |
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
| `getleaves` | List of entries: `batch_root` 32 bytes | 1,000 entries | Any party | None |
| `leaves` | `batch_root` 32 bytes, list of ballot hashes | 50,000 hashes | Node | None |
| `getreceipt` | `ballot_hash` 32 bytes | 32 bytes | Any party | None |
| `receipt` | `ballot_hash` 32 bytes, list of receipt entries (Section 5.3) | 64 entries | Node | None |
| `getsum` | `trustee` u16, a trustee number of the round file | 2 bytes | Any party | None |
| `sum` | `trustee` u16, `file` byte string: the sum file of document 4, Section 7 | `MAX_MESSAGE` | Node with `RESULT` | None |
| `getresult` | No field | 0 bytes | Any party | None |
| `result` | The result encoding of Section 5.3 | 65,536 bytes | Node with `RESULT` | None |

The limit of `inv`, `getdata` and `notfound` is 50,000 entries, so 1,650,004 bytes. The limit of `leaves` is 1,600,036 bytes. Both are below `MAX_MESSAGE`.

### 5.3 Compound fields

**Receipt entry.** One entry of `receipt` gives one batch root that holds the ballot hash:

| Field | Encoding | Content |
|---|---|---|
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
| element of `proposals` | list of u64 | The combined weight of each option, in the order of the options, D_a values |

The result is the output of document 1, Section 12. The weights are in vote units.

### 5.4 The codes of `refuse`

Each failure has its own code. A `refuse` holds no text.

| Code | Name | Meaning |
|---|---|---|
| 1 | `malformed` | The ballot does not decode by document 1, Section 13.4, or its padding is not zero |
| 2 | `wrong_round` | The `round_id` of the `hello` or of the ballot is not the round of the connection |
| 3 | `not_open` | The Zcash tip of the node is below `open_height`, and the ballot is not in the wanted set (Section 6.1) |
| 4 | `closed` | The Zcash tip of the node is at or above `close_height`, and the ballot is not in the wanted set |
| 5 | `auth_proof_invalid` | The field `plugin_part` of the ballot is not valid (document 1, Section 9, rule 2) |
| 6 | `vote_proof_invalid` | The vote proof does not verify (document 1, Section 9, rule 3) |
| 7 | `too_large` | The message is larger than its limit. The node then also closes the connection |
| 8 | `repeated_tag` | The node holds a different valid ballot with the same anonymous tag (Section 6.3) |
| 9 | `rate_limited` | The peer sent more ballots than the limit of Section 8.3 |
| 10 | `not_served` | The node does not serve this request: no `PIR` or `RESULT` service, or no result yet |
| 11 | `unsupported_version` | The versions of the two sides have no common value (Section 4.2) |

A receiver MUST ignore a `refuse` with an unknown code.

### 5.5 The rules of the receiver

**`hello`, `helloack`.** Section 4 gives the rules. A `hello` after the first one closes the connection. Any message other than `hello` before the `hello` of the peer closes the connection.

**`ping`, `pong`.** A receiver of `ping` answers `pong` with the same nonce. The receiver ignores a `pong` with an unknown nonce.

**`inv`.** The receiver is a node.

- For each vector of type 1 whose ballot it does not hold, the node asks for the ballot with `getdata`. It asks one peer at a time. If the ballot does not come within 60 seconds, it asks the next peer that announced it.
- For each vector of type 2 whose leaf list it does not hold, it sends `getleaves`. If the node sees no batch root with that root on Zcash yet, it waits for the record and asks then.
- A node ignores an `inv` from a peer without the bit `NODE`.

**`getdata`.** The receiver answers with one `ballot` message for each ballot that it holds and serves (Section 7). This includes an item that is under a batch root in the round and that is not a valid ballot. It answers with one `notfound` for the other vectors. It MAY answer in several messages.

**`notfound`.** The receiver asks the next peer that announced the data (Section 6.4).

**`ballot`.** The receiver is a node. It does the steps of Section 6.1. It answers each `ballot` with exactly one `stored` or one `refuse`. A client ignores a `ballot` that it did not ask for with `getdata`.

**`stored`.** The receiver records that the peer holds the ballot. A wallet uses it for the state "sent" (document 3, Section 10).

**`refuse`.** The receiver records the code for the reference. A node does not answer a `refuse`. A wallet acts by the code (Section 9.3).

**`getaddr`, `addr`.** Section 2.3. An entry with a `time` more than 10 minutes in the future is ignored. A node ignores an `addr` from a peer without the bit `NODE`.

**`getleaves`.** For each entry, the receiver answers with one `leaves` if it holds that leaf list and serves it (Section 7). For the other entries it sends one `notfound` with vectors of type 2.

**`leaves`.** The receiver does these checks:

1. The leaf list was asked for by this connection. If not, it ignores the message. A wallet gives a leaf list through the interface for wallets (Section 12.4).
2. The leaf list gives the batch root by the tree of document 2, Section 2.1. If not, it ignores the message.
3. A batch root in the round on Zcash holds that root (document 2, Section 4). If the node has no such record yet, it keeps the leaf list for 2 hours and checks again. If no such record comes, or if the root is not in the round, it drops the list and does not store it.
4. The list has no repeated hash. If it has one, the leaf list is invalid by document 2, Section 2.1, and the node ignores the message and does not store the list.

Then the node adds each ballot hash of the list to its wanted set (Section 6.1). It asks with `getdata` for each ballot that it does not hold.

**`getreceipt`.** The receiver answers with one `receipt`. The list holds one entry for each batch root whose leaf list holds the ballot hash. Each such root is on Zcash with `confirmations` blocks above it. The list is empty if the node knows no such root. The list holds batch roots in the round of any party, also batch roots that do not count.

**`receipt`.** A wallet checks each entry: the path gives the batch root from the ballot hash, `leaf_index` and `leaf_count` (document 2, Section 2.1). It also checks on Zcash that the record at `height` and `tx_index` is a batch root in the round with that root (document 2, Section 4). The wallet ignores an entry that fails a check.

**`getsum`.** A node with `RESULT` answers with `sum` if it holds a sum file of that trustee. It verified that file by document 4, Section 7 before it stored it. If not, it answers `refuse` with `not_served`.

**`sum`.** The receiver verifies the file by document 4, Section 7. It ignores a file that fails.

**`getresult`.** A node with `RESULT` answers with `result` after it computed the result (document 3, Section 11). Before that, it answers `refuse` with `not_served`.

**`result`.** The receiver compares results as document 3, Section 11 states. A node cannot verify a result without the ballots.


## 6. Relay and validation

### 6.1 A ballot that a node gets

A node keeps a **wanted set**. It holds the ballot hashes of each leaf list of a batch root in the round that the node holds. For each `ballot` message, a node does these steps in order:

1. It computes the ballot hash. If it holds that ballot, it answers `stored` and stops. If the ballot hash is in the wanted set and the payload has the length of a ballot of the round (document 1, Section 13.4), it keeps the bytes as an item, whatever the result of the steps below. If a step below fails for such an item, it answers that step and does not announce, relay or include the item.
2. It decodes the ballot (document 1, Section 13.4). If decoding fails, it answers `refuse` with `malformed` and stops.
3. If the `round_id` of the ballot is not the round, it answers `refuse` with `wrong_round` and stops.
4. If the ballot hash is not in the wanted set, it applies the time rule. If its Zcash tip is below `open_height`, it answers `not_open`. If its tip is at or above `close_height`, it answers `closed`. The next block is then above `close_height`, so no new batch root over the ballot can be in the round. In both cases it stops.
5. The ballot hash can be outside the wanted set while the node holds a different valid ballot with the same anonymous tag. Then it answers `refuse` with `repeated_tag` and stops (Section 6.3).
6. It verifies the field `plugin_part`. If it is not valid, it answers `auth_proof_invalid` and stops.
7. It verifies the vote proof. If it does not verify, it answers `vote_proof_invalid` and stops.
8. It stores the ballot, and it answers `stored`.
9. It announces the ballot (Section 6.2). A clerk that posts batch roots also includes it by document 3, Section 5.

A node MUST NOT store, announce or include a ballot before step 7 passes. A node MAY do steps 6 and 7 in the other order.

### 6.2 Announcement

- When a node stores a new valid ballot that is not a repeat (Section 6.3), it announces the ballot hash with `inv` to each peer with the bit `NODE`.
- For each peer, it waits a random delay before it sends the `inv`. The delay is uniform from 0 to 2 seconds (P21). It puts each ballot of that delay into one `inv`.
- It does not announce a ballot hash to a peer that announced the same hash to it, or that sent it the ballot.
- A clerk that posts a batch root also announces its leaf list with an `inv` of type 2.
- A node announces a leaf list with type 2 when it stores the list, with the same delay.

### 6.3 Duplicates and repeats

- A **duplicate** is a ballot with a ballot hash that the node already holds. The node answers `stored`, and it does nothing else.
- A **repeat** is a valid ballot with the anonymous tag of a different valid ballot that the node holds already. Only the holder of the keys of a right to vote can make a repeat (document 5, Section 3).

**The first-ballot rule.** A party that posts batch roots includes, and a node relays, only the first valid ballot of each anonymous tag that it holds. A ballot whose hash is named in any leaf list of a batch root in the round is still fetched, verified, stored and served, also when it is a repeat. The other documents refer to this rule. In detail:

- A party MUST NOT include a repeat in a batch root (document 3, Section 5, rule 3).
- A node MUST NOT announce or relay a repeat.
- A node refuses a repeat that is not in its wanted set (Section 6.1) with `repeated_tag`.
- A ballot in the wanted set is never refused as a repeat. The node fetches, verifies, stores and serves it. So a node can serve each ballot of each leaf list, and a trustee can hold a batch that holds a repeat (document 3, Section 8).
- The final list keeps the first valid ballot of each anonymous tag, in the order of positions on Zcash (document 3, Section 9). That first ballot can differ from the first ballot that one node got.

### 6.4 Leaf lists

- A node that sees a batch root on Zcash and does not hold its leaf list asks its peers with `getleaves`.
- If no peer sends it within 60 seconds, the node asks other peers.
- A node verifies each leaf list by Section 5.5 before it stores or serves it.
- After a node gets a leaf list, it asks with `getdata` for each ballot of the list that it does not hold.
- A node that joins late compares the batch roots on Zcash with what it holds. It gets the rest with `getleaves` and `getdata`.

## 7. Serving and retention

- A clerk that posts batch roots MUST serve each leaf list of its own batch roots from the time at which it posts the root. This is how it publishes a leaf list (document 3, Section 5).
- A clerk that posts batch roots MUST serve each ballot of its own batch roots.
- A clerk MUST serve each ballot and each valid leaf list that it holds, to any peer, with `getdata` and `getleaves`.
- A clerk MUST keep and serve each item that is under a batch root in the round and that has the length of a ballot, also when the item is not a valid ballot (document 3, Section 11). It does not pass on such an item.
- A node MUST answer `getreceipt` from what it holds. A clerk that accepts connections also answers the requests of Section 12 from what it holds.
- The duty to serve starts when a node stores the data. It ends at the block at the height of the final height plus `retention` blocks. The proposal for `retention` is 103,680 blocks, about 30 days (P19).
- After that time a node MAY delete the data. A node SHOULD keep the data longer if it knows that the result is not yet public.
- A node that stops before that time SHOULD announce nothing more, and it SHOULD close its connections. It is then no longer a node of the round.
- A node serves the requests of one connection in the order in which they came.

## 8. Connections, limits and protocol violations

### 8.1 Connections of a node

- A node keeps 8 outgoing connections to random addresses of its address book (P21). At most one of these goes to one IPv4 /16 network or to one IPv6 /32 network.
- A node accepts at most 125 incoming connections (P21). When it is full, it MAY close the incoming connection that is idle for the longest time.

### 8.2 Connections of a clerk that posts batch roots

A clerk that posts batch roots opens outgoing connections as each other clerk does (Section 8.1), and by default it accepts none (Section 1). It announces each leaf list that it posts (Section 6.2), and the other clerks fetch it. No rule gives one clerk a fixed place among the connections of another clerk, because no list names the clerks.

### 8.3 Rates and sizes

| Limit | Value (P21) | What a node does when a peer goes over it |
|---|---|---|
| Size of a frame | `MAX_MESSAGE` = 2,000,000 bytes | Closes the connection |
| Size of a `ballot` | `MAX_BALLOT` = 1,048,576 bytes | `refuse` with `too_large`, closes the connection |
| Entries of `inv`, `getdata`, `notfound` | 50,000 | Closes the connection |
| Entries of `addr` | 1,000 | Closes the connection |
| Entries of `getleaves` | 1,000 | Closes the connection |
| Hashes of `leaves` | 50,000 (P22: the largest batch) | Closes the connection |
| Ballots that a node did not ask for with `getdata`, from one connection | 10 at once, then one each 6 seconds (a token bucket) | `refuse` with `rate_limited` |
| Open requests of one connection (`getdata`, `getleaves`, `getreceipt`, `getsum`, `getresult`) | 64 | Ignores the request |

A ballot from the wanted set, asked with `getdata`, does not count in the rate of ballots. Section 12.5 gives the limits that protect a clerk from wallets. A node that verifies a ballot spends about 0.42 s of one processor thread (measured, information only: document 5, Section 5.8). The rate limits the cost of a peer to about 7% of one thread.

### 8.4 Protocol violations

This section lists the faults of a peer after which a node closes the connection. Other sections also close a connection for reasons that are not faults of the peer, for example a failed TLS handshake (Section 3.2), a wrong round (Section 4.1) or a time limit (Section 4.3). A node closes the connection when its peer does one of these things:

- it sends a frame with a wrong `magic` (Section 3.4);
- it sends a frame larger than its limit, or it passes a limit of Section 8.3 whose action is to close the connection;
- it sends a message before its `hello`, or a second `hello` (Section 5.5);
- it sends a payload that does not decode, or bytes after the last field of a payload, except the payload of `ballot` (Section 3.4).

For each other fault, the node ignores or refuses the message as Sections 5 and 6 state, and it keeps the connection. Examples are an invalid ballot, a `leaves` that does not give its batch root, and a `receipt` entry or a `sum` file that fails its check.

A node MAY refuse connections from an address by its own policy. This document specifies no ban and no score.


## 9. Wallets

### 9.1 The send of a ballot

A wallet does these steps:

1. It accepts the round file (document 3, Section 2.3).
2. It selects two or more clerks with different operators from its lists of clerks (Section 2.1).
3. It sends the ballot to each with `POST ballot` of the interface for wallets, through its relay (Sections 9.2 and 12).
4. It shows "sent" when one clerk answered 200 (document 3, Section 10).
5. After `posting_window` + `post_margin` + `confirmations` blocks, it asks any clerk for its receipt with `GET receipt` (Section 12), and it checks each entry by the rule of `receipt` in Section 5.5.
6. It shows "confirmed" when one entry passes the checks (document 3, Section 10).

A wallet MUST send its ballot to two or more clerks. It is not required to send its ballot to every clerk. The network passes the ballot on to the other clerks, among them the clerks that post batch roots.

### 9.2 The network address of a wallet

A clerk that gets a ballot directly from a wallet sees the IP address of the wallet. A relay hides it (see the definition of a relay in the Terminology).

- A wallet MUST send its ballot, and make each request of a round, through a relay that hides its IP address from the clerk. This covers the requests of Section 12, the private queries of document 5, Section 6, and the HTTPS requests of document 3, Section 2.3 and document 4, Section 7.
- A wallet SHOULD use a relay of an operator that differs from the operator of the clerk. Then no one operator holds both the IP address and the ballot.
- Tor [^tor] carries a TCP stream, and an OHTTP relay [^ohttp] carries HTTP requests. A wallet reaches the interface for wallets of a clerk through either one (Section 12.1). It also uses either one for the HTTPS requests of document 3, Section 2.3 and document 4, Section 7.
- A wallet SHOULD use a new Tor circuit for each clerk and for each kind of use.
- A wallet SHOULD send its private queries (document 5, Section 6) to clerks that are not the clerks of its ballot.
- A voter with more than one right to vote SHOULD send its ballots at different times, on different connections.

### 9.3 The answers to a wallet

| Answer to `POST ballot` | What the wallet does |
|---|---|
| 200 | It records "sent" |
| 400 or 413 | It stops and shows the error code to the voter. The ballot is not valid, and no other clerk takes it |
| 403 with `not_open` | It sends the ballot again after `open_height` |
| 403 with `closed` | It shows that the round is closed. The ballot can still count if a party included it in a batch root in the round |
| 409 with `repeated_tag` | It shows that a ballot with the same keys was sent before. Only the first counts |
| 429 with `rate_limited` | It sends again after 60 seconds, or to a different clerk |
| No answer within 120 seconds | It sends to a different clerk |
| No receipt after `posting_window` + `post_margin` + `confirmations` blocks | It sends the ballot to other clerks. It MAY post a batch root over its own ballot (document 3, Section 6), and then it also gives the leaf list and the ballot to clerks (Section 12.4) |

### 9.4 The result for a wallet

- A wallet asks for the result with `GET result` from two or more clerks with different operators (Section 12).
- If two answers differ, the wallet MUST show that fact (document 3, Section 10).
- A wallet MAY ask for the sum of each trustee with `GET sum`, and it MAY verify the sums with the totals if it holds them. It cannot compute the totals without all ballots, so a phone wallet usually relies on the comparison.

## 10. A trustee as a node

A trustee is a node of the ballot network that opens connections to clerks and accepts none (document 4, Section 3). On this network it does these steps:

1. It opens outgoing connections to two or more clerks with different operators. It sends `hello` with the bit `NODE` set and no listen address.
2. During the round, it receives each ballot from a clerk by `inv` and `getdata`. It verifies and stores each ballot as a clerk does (Section 6.1). It gets the leaf list of each batch root in the round in the same way (Section 6.4).
3. It announces with `inv` what it holds to its peers, and it serves it with `getdata` and `getleaves` on the connections that it opened (Sections 6.2 and 7). It posts no batch root.
4. After `close_height` + `close_delay`, it reads the root list from Zcash itself (document 4, Section 4). For each batch root, it asks its peers for the leaf list and for each item that it does not hold yet. It stops asking for a root at a time limit of its own (document 4, Section 4).
5. When the final list is fixed, it asks its peers with `getdata` for each ballot of the final list that it does not hold, and it verifies each ballot (document 1, Section 9).
6. It MUST NOT accept a connection.

A trustee publishes its sum by HTTPS at its own domain, by document 4, Section 7: the path `https://<domain>/.well-known/zcash-poll/<config_id hex>/<round_id hex>/sum`, with the content type `application/octet-stream`. It sends no sum on this network. A trustee has no interface for wallets and accepts no connection. Its domain serves two static files over HTTPS, the confirmation of the round file and its sum, and the machine that holds its keys uploads them with an outgoing connection (document 4, Section 7). A clerk with `RESULT` fetches the sum files from the domains of the trustees, verifies them, and serves them with `sum` and on its interface for wallets.

## 11. The network assumption

The close of document 3, Section 7 waits `close_delay` blocks after `close_height`. Then each trustee reads the root list, asks its peers for what it does not hold and posts its certificate (document 3, Section 8). An honest trustee sets the bit of a batch root only if it holds the leaf list and every ballot of that batch. So the certificates are complete only under this assumption.

**Assumption N.** Let a batch root be in the round, and let an honest clerk hold its leaf list and each of its ballots at the height `close_height + close_delay`. Then each honest trustee can get that leaf list and these ballots from clerks before it must post its certificate in the certificate window.

This document makes the assumption likely by these rules:

- A wallet sends its ballot to two or more clerks (Section 9.1), and a clerk that posts batch roots announces each leaf list (Section 6.2).
- An honest clerk announces each ballot at once (Section 6.2), and it serves each ballot and each leaf list that it holds (Section 7).
- A trustee node is connected to two or more clerks with different operators, and it receives the ballots during the round (Section 10). So at the close it needs only the batches of the last posting window.

The cost of the last step. With `batch_size` = 1, a clerk that posts batch roots posts a root at once for each ballot. Let B be the number of ballots that reach any clerk in the last `posting_window` before `close_height`. Each honest clerk relays and verifies up to B ballots of about 214 kB in `close_delay` blocks, and each honest trustee fetches them before it posts its certificate. With the proposed 24 blocks of 25 seconds, `close_delay` is 600 seconds (P13, ZIP 218 [^zip218]). A trustee needs the verification only before its sum.

| B | Data | Bandwidth in 600 s | Verification on one thread, at about 0.42 s each |
|---|---|---|---|
| 100 | about 21 MB | about 0.3 Mbit/s | about 42 s |
| 1,000 | about 214 MB | about 2.9 Mbit/s | about 420 s |
| 10,000 | about 2.1 GB | about 29 Mbit/s | about 4,200 s |

- A clerk MUST have the bandwidth and the processors for the value of B that the round expects. With B = 10,000, a clerk needs about 8 threads for the verification.
- The values of `posting_window`, `close_delay` and `cert_window` MUST give the network and Zcash enough time for this (document 3, Section 14).
- A round with a larger expected B MUST use a larger `close_delay`.

If assumption N fails, an honest trustee does not set the bit of a batch root. That batch root can then get fewer than f + 1 bits, and a ballot that is only under that root does not count (document 3, Security and privacy considerations).

The assumption is about the clerks and the trustees. A wallet does not need it. After the final list is fixed, a trustee fetches the ballots of the final list with no time limit except the sum deadline of document 4, Section 4.

## 12. The interface for wallets

A wallet does not speak the node protocol of Sections 3 to 8. It speaks a small HTTP interface that each clerk that accepts connections offers. This section specifies that interface. It reuses the byte encodings of Section 5, so that a clerk handles a request of a wallet with the code that handles the same data from a peer.

### 12.1 How a wallet reaches the interface

A wallet MUST reach the interface through a relay (Section 9.2). There are two kinds of relay:

- **Through Tor.** The wallet opens a TCP connection through Tor to the address of the interface of the clerk. It uses HTTPS over TLS 1.3, with the key exchange rules of Section 3.2 and with no check of the certificate of the clerk (Section 3.3). The ALPN identifier is `http/1.1` or `h2`.
- **Through an OHTTP relay.** The wallet sends each request as an encapsulated request of Oblivious HTTP [^ohttp] to an OHTTP relay. The relay passes it on to the clerk. The clerk is the OHTTP gateway and the target in one program, so the decapsulated request never leaves the clerk. The clerk publishes its OHTTP key configuration with its address in the lists of clerks (Section 2.1).

The key exchange of OHTTP MUST be post-quantum hybrid, as the key exchange of TLS is (Section 3.2). The HPKE suite for this is open parameter P28.

A wallet gets the lists of clerks as Section 2.1 states: its software maker publishes a list, or its operator configures it. An entry of a list gives the address of the interface of a clerk, its OHTTP key configuration if the clerk offers OHTTP, and the operator of the clerk.

### 12.2 The requests

Each request names the round in its path. The base path is `/zpq/v1/<round_id hex>/`, where `<round_id hex>` is the 64 lowercase hexadecimal characters of `round_id` (document 1, Section 13.1). Each body is binary, with the content type `application/octet-stream`, and its encoding is the encoding of the message of Section 5.2 or of the field of Section 5.3 that the table names.

| Request | Method and path (after the base path) | Request body | Response body with status 200 |
|---|---|---|---|
| Submit a ballot | `POST ballot` | The encoding of one ballot, as the payload of `ballot` | `ballot_hash` 32 bytes, as the payload of `stored` |
| Give a leaf list | `POST leaves` | The payload of `leaves`, for a batch root that the wallet posted over its own ballot | None |
| Get a receipt | `GET receipt/<ballot_hash hex>` | None | The payload of `receipt`: `ballot_hash` 32 bytes, then a list of receipt entries (Section 5.3) |
| Get a leaf list | `GET leaves/<batch_root hex>` | None | The payload of `leaves`: `batch_root` 32 bytes, then the list of ballot hashes |
| Get the sum of a trustee | `GET sum/<i>` | None | The sum file of trustee i (document 4, Section 7.3), with no other byte |
| Get the result | `GET result` | None | The result encoding of Section 5.3 |
| Private query | `POST pir` | `request_id` u32, `plugin` text (the `auth_plugin` identifier of the round), `body` byte string (document 5, Section 8) | `request_id` u32, `body` byte string (document 5, Section 8) |

In the paths, `<ballot_hash hex>` and `<batch_root hex>` are 64 lowercase hexadecimal characters, and `<i>` is the trustee number in decimal, with no leading zero.

### 12.3 Status codes and error bodies

A request that fails has a status code from the table below and an error body. An error body is the field `code` u16 of Section 5.4, with no other byte and no text. So a wallet tells the failures apart by the code alone.

| Status | Codes of Section 5.4 | When |
|---|---|---|
| 200 | | The request succeeded |
| 400 | `malformed`, `wrong_round`, `auth_proof_invalid`, `vote_proof_invalid` | The ballot or the request is not valid, or the path names a different round |
| 403 | `not_open`, `closed` | The ballot comes before `open_height`, or when the tip is at or above `close_height`, by the rule of Section 6.1 |
| 404 | `not_served` | The clerk does not hold the leaf list, the sum file or the result |
| 409 | `repeated_tag` | The clerk holds a different valid ballot with the same anonymous tag (Section 6.3) |
| 413 | `too_large` | The body is larger than its limit (Section 12.5) |
| 429 | `rate_limited` | The relay connection passed a limit of Section 12.5 |
| 501 | `not_served` | The clerk does not serve private queries or the result |

### 12.4 What a clerk does with a request

- **Submit a ballot.** The clerk does the steps of Section 6.1 for the body, as if the ballot came from a peer. It answers 200 if it stores the ballot or holds it already, and otherwise the status of the failed step. Then it passes the ballot on in the node protocol as if it came from a peer (Section 6.2). A clerk that posts batch roots and receives the ballot from a peer includes it by document 3, Section 5.
- **Get a receipt.** The answer holds one receipt entry for each batch root in the round, with `confirmations` blocks above it, whose leaf list holds the ballot hash and that the clerk holds. The list is empty if the clerk knows no such root, also for a ballot hash that it does not know. A clerk gets the leaf list of a batch root that a peer posted when it sees the root on the board: it asks its peers with `getleaves` (Section 6.4).
- **Get a leaf list.** The clerk answers with the leaf list if it holds a valid leaf list of a batch root in the round, and with 404 otherwise.
- **Get the sum of a trustee.** The clerk answers with the sum file if it holds a sum file of trustee i that it verified by document 4, Section 7.3, and with 404 otherwise.
- **Get the result.** The clerk answers with the result after it computed it (document 3, Section 11), with 404 before that, and with 501 if it does not compute the result.
- **Private query.** A clerk that serves private queries answers with the same `request_id` (document 5, Section 6). If `plugin` is not the `auth_plugin` of the round, it answers 400 with `malformed`. A clerk that does not serve them answers 501.

A wallet that publishes the leaf list of its own batch root (document 3, Section 6) submits each ballot of it with `POST ballot`, and the leaf list with `POST leaves`, whose body is the payload of `leaves`. The clerk checks the leaf list by the rule of `leaves` in Section 5.5 and answers 200, or 400 with `malformed`.

### 12.5 Limits

A clerk counts these limits for each connection that a request arrives on. Through Tor, that is one Tor circuit. Through OHTTP, that is the connection of one OHTTP relay.

| Limit | Value (P21) | What a clerk does when a request goes over it |
|---|---|---|
| Body of `POST ballot` | `MAX_BALLOT` = 1,048,576 bytes | 413 with `too_large` |
| Body of `POST pir` and of `POST leaves` | `MAX_MESSAGE` = 2,000,000 bytes | 413 with `too_large` |
| Ballots that are submitted | 10 at once, then one each 6 seconds (a token bucket) | 429 with `rate_limited` |
| Private queries | 4 for each minute | 429 with `rate_limited` |
| Open requests | 64 | 429 with `rate_limited` |

An OHTTP relay passes the requests of many wallets on one connection. A clerk SHOULD set the limits for the connection of an OHTTP relay higher than for one Tor circuit, and it MAY publish these values with its entry in the lists of clerks.

# Conformance by role

| Role | Sections | Requirements |
|---|---|---|
| Wallet | 2, 9, 12 | It MUST send its ballot to two or more clerks (Section 9.1). It MUST check a receipt before it shows "confirmed". It MUST use a relay for its ballot and for each request (Section 9.2), and it MUST use a post-quantum hybrid key exchange through Tor or through OHTTP (Section 12.1). It accepts no connection |
| Clerk | 1 to 8, 11 | It MUST verify a ballot before it stores or announces it (Section 6.1). It MUST answer each `ballot` with `stored` or `refuse`. It MUST serve what it holds for the retention time (Section 7). It MUST keep the limits of Section 8. It MUST implement Section 3: TLS 1.3, `X25519MLKEM768`, the ALPN identifier, and no check of the certificate of a peer. If it posts batch roots, it MUST serve their leaf lists from the time it posts a root, and it SHOULD accept no connection. If it accepts connections, it MUST offer the interface for wallets of Section 12. It MUST have the capacity of Section 11 |
| Trustee node | 2 to 8, 10, 11 | It MUST NOT accept a connection. It MUST connect to two or more clerks of different operators. It MUST verify each leaf list and each ballot before it stores or announces it. It announces and serves what it holds on its connections, and it posts no batch root |

# Test vectors

An implementation needs the vectors below. The first implementation is to produce the values, and this document gives none of them.

1. The network address of each `network` value, with valid and invalid lengths.
2. The frame of each message of Section 5.2, with its payload, for one round.
3. Payloads that a decoder MUST refuse. These include trailing bytes, a count above the limit and a `has_listen` value of 2. They also include a `hello` with a service bit other than bits 0, 2 and 3 set.
4. The TLS settings of an initiator: the ALPN identifier `zpq-net/1`, the group `X25519MLKEM768` (0x11EC) with a key share of 1,216 bytes, the cipher suites, and no extension `server_name`. The test vectors of TLS 1.3 and of the hybrid group come from the TLS implementation and from RFC 10024. This document adds none.
5. Handshakes that a responder refuses: no ALPN extension, a different ALPN identifier, and an initiator that offers only `x25519`.
6. A stream with two frames in one TLS record, and one frame across three TLS records.
7. The `refuse` message of each code, and the error body of Section 12.3 for each code.
8. A `receipt` with one entry for leaf lists of 1, 2, 3, 5 and 50,000 hashes, with the audit path of document 2, Section 2.1.
9. A `result` for a round of two proposals of 2 and 8 options.
10. A sequence of messages, and the message after which a node closes the connection by Section 8.4.
11. The steps of Section 6.1 for a duplicate, a repeat, a repeat in the wanted set, a ballot at the tip `close_height` − 1, and a ballot at the tip `close_height`.
12. The interface for wallets: a `POST ballot` that the clerk stores (200 and the ballot hash); a `POST ballot` for each refusal of Section 12.3, with its status and error body; a `GET receipt` with one entry; a `GET receipt` for an unknown ballot hash, with 200 and an empty list; a `GET leaves` for a root that the clerk does not hold (404); and the same requests in OHTTP form.

# Rationale

- **The model of Bitcoin.** The peer-to-peer protocol of Bitcoin is small and well known. A node announces data by its hash, a peer fetches data by its hash, and nodes pass on addresses. A ballot is valid by its own proofs, so each node can check what it relays. An alternative is libp2p with gossipsub [^libp2p], as the Ethereum consensus specifications use it [^eth-p2p]. That stack is larger, and a poll needs only a few message kinds.
- **Where this protocol follows Bitcoin** [^bitcoin-p2p]. `hello` and `helloack` take the place of `version` and `verack`. `inv`, `getdata`, `notfound`, `getaddr`, `addr`, `ping` and `pong` keep their names and their roles. `ballot` takes the place of `tx`. The address gossip is the gossip of Bitcoin. Its rules are also the same: one `getaddr` for each connection, the relay of a small `addr` to two peers, and network groups for outgoing connections. The address encoding takes the network numbers of BIP 155 [^bip155].
- **Where it differs.**
  - The frame has no checksum, because TLS authenticates each byte, as the encryption of BIP 324 does [^bip324]. So the header has 20 bytes, not 24.
  - The magic is the first 4 bytes of `round_id`, so each round has its own network.
  - Each connection uses TLS 1.3 with a hybrid post-quantum key exchange. Bitcoin has no encryption in its first transport, and BIP 324 specifies a transport of its own.
  - A node answers each `ballot` with `stored` or `refuse`. Bitcoin removed `reject` (BIP 61 [^bip61]) from Bitcoin Core, because a sender could not trust it. Here a wallet needs a fast answer, and the receipt on Zcash is the evidence that it can trust.
  - `refuse` holds a typed code and no text.
  - The messages for leaf lists, receipts, sums and the result are new, and a wallet uses a separate HTTP interface (Section 12).
  - The seeds are lists of clerks that software makers publish, not DNS seeds.
  - Inventory vectors have a type of 1 byte, not 4.
- **TLS 1.3 with a standard hybrid group.** The data verifies itself, so the network needs encryption against a passive party, not an identity. TLS 1.3 with `X25519MLKEM768` gives that with no cryptography that is specific to this protocol. The group is an IETF standard (RFC 10024 [^rfc10024]), and common TLS libraries implement it, for example OpenSSL, BoringSSL, rustls and the TLS package of Go. So an implementer writes no key exchange and no record layer, and a review of this document needs no review of a new construction.
- **The hybrid group on each connection.** The vote, the proofs and the signatures are post-quantum by themselves. The network carries only the link between an IP address and a ballot, and the private queries. The hybrid group protects that link against a recording that a quantum computer reads later. It adds about 1.2 kB to the first message of the initiator and about 1.1 kB to the answer of the responder. So this document asks for it on each connection. Open parameter P26 asks whether a party MUST refuse a classical key exchange.
- **A certificate that no party checks.** TLS 1.3 requires a certificate of the responder. With no certificate authority, a self-signed certificate or a raw public key completes the handshake. A check would give nothing, because the network has no identity of a node (open issue 4).
- **Two sends, not a send to every clerk.** Two clerks of different operators are sufficient. If one drops the ballot, the other one relays it. A rule to send to every clerk was not selected. It costs each wallet more connections, and the receipt shows a drop.
- **Each node is a clerk or a trustee node.** A clerk has no power over the count, so the network needs no list of clerks and no identity of a node. No message says that a clerk posts batch roots, because a wallet trusts only a receipt on the board, which any clerk can serve.
- **A party that writes on the board accepts no connection.** A trustee and a clerk that posts batch roots open connections and accept none. Their keys are then on machines that the internet cannot reach, and the parties that write on the board have no contact with a wallet.
- **A separate interface for wallets.** A wallet needs only a few requests, and it must reach a clerk through a relay. An HTTP interface works through an OHTTP relay and through Tor, and it keeps the node protocol free of rules for clients.
- **No stem phase.** The network passes ballots on by plain announcement. A stem phase such as Dandelion++ hides which node a ballot entered at, but it does not hide a wallet from its first clerk, so the relay of the wallet is the protection.
- **The first-ballot rule (Section 6.3).** A repeat comes only from the holder of the keys, and it never counts. To relay or include it gives no value, and it lets a voter with one right fill the network and the lists of the clerks. So the rule removes a cost and harms no other voter. A ballot in a leaf list is still fetched and served, so the certificates stay possible.
- **No padding of the stream.** All ballots have the same size, so the size shows no vote. The fact of a send is visible to a party that watches the link in any case, and a relay hides it better than padding.

# Security and privacy considerations

- **Data integrity.** A node checks each ballot against its proofs, and each leaf list against its batch root on Zcash. A dishonest peer can only withhold data, or send data that a node refuses.
- **Eclipse.** A party that controls all peers of a node can hide ballots from it. The lists of clerks of several software makers and the network groups of Section 8.1 make this harder. A wallet that gets no receipt sends again to other clerks, or posts its own batch root (Section 9.3).
- **No identity of a clerk.** A party on the path of a wallet can answer in place of a clerk. It cannot make a receipt, because the receipt is checked on Zcash. Open issue 4 discusses an identity proof.
- **Denial of service.** A ballot costs about 0.42 s of verification (information only). The token bucket of Section 8.3 limits one connection. A party with many connections or many IP addresses can still use the processors of a node. A node SHOULD limit the incoming connections for one IPv4 /24 network or one IPv6 /48 network.
- **Spam with valid ballots.** One right to vote can make many valid ballots with one anonymous tag. A node relays no repeat (Section 6.3). Each later ballot costs its maker a full proof, about 4 seconds on 6 threads (document 5, Section 5.8).
- **Recording of the traffic.** Section 3.5 lists what a recording reveals with `X25519MLKEM768` and with a classical key exchange.
- **An active party on the path.** The peers do not authenticate each other (Section 3.3). So a party on the path can end the TLS connection itself and read the messages. It cannot change a ballot, a leaf list, a receipt or a sum without detection, because a party checks each one by its proofs, its hash or Zcash. It sees what a node sees. A wallet that needs to hide its IP address from such a party uses a relay (Section 9.2).
- **IP addresses.** A clerk that gets a ballot through a relay does not see the IP address of the wallet. It sees the ballot and its anonymous tag. The relay sees the IP address and not the ballot. To link the two, the relay and that clerk must work together (Section 9.2).
- **The time of a ballot.** The batch roots show the time at which a clerk got a ballot, to one posting window (document 3).
- **Private queries.** The number of queries of a wallet is padded by document 5, Section 6. The node that answers sees the IP address, so a wallet uses a different node and a different relay circuit for its ballot.
- **A trustee.** No wallet can send a ballot to a trustee, because a trustee node accepts no connection. Each ballot reaches a trustee through a clerk. So a trustee sees the IP address of a clerk and never the IP address of a wallet. This protects the voters against a later break-in at an honest trustee, which then holds no IP address of a wallet. A dishonest trustee operator can still run clerks under a second name, so the protection of the IP address of a wallet is the relay of the wallet. The operators of the clerks see the IP address of a trustee node and the ballots that it asks for, and these ballots are public.

# Open issues

1. P21, the limits of the network. The proposed values are in Section 8.3: `MAX_MESSAGE` 2,000,000 bytes, `MAX_BALLOT` 1,048,576 bytes, 50,000 inventory entries and 1,000 address entries. They also include 8 outgoing and 125 incoming connections, a relay delay of 0 to 2 seconds and port 8380. The values come from Bitcoin and from the size of a ballot. They need a test on a real network.
2. P26, a classical key exchange. The proposal is that a party MUST implement and offer `X25519MLKEM768`, and that it SHOULD refuse a connection without it (Section 3.2). The open question is whether the refusal becomes MUST. A MUST removes the classical case of Section 3.5. It also excludes a TLS library that does not implement the hybrid group.
3. P19, the retention: 103,680 blocks (about 30 days) after the final height. It must cover the deadline of the sums and a time for public checks (document 4).
4. An identity of a clerk on the network. A clerk could sign a value of the TLS exporter of the connection [^rfc9846] with a Bonsai key (document 2, Section 5). That needs a message signature with domain separation in ZIP 274, which is to verify. The design needs no such identity, because a receipt is checked on the board.
5. P13 and Section 11: the value of `close_delay` for a round with many ballots near the close. The table of Section 11 gives the cost. A measurement of verification on the machines of the clerks and of the trustees is needed.
6. The rate limits of Section 8.3. They assume a verification of about 0.42 s, a measurement of the experimental proof system. A different proof system changes them.
7. The relay through Tor of a TCP connection to a node that has a DNS name or an onion address. A clerk SHOULD publish an onion address in the lists of clerks (Section 2.1).
8. The lists of clerks that software makers publish, with the operator of each clerk. Their form and their signature are open.
9. P24, the content of the private queries of Section 12 (document 5, Section 8).
10. The entry of the suffix `zcash-poll` in the IANA list of `.well-known` names (RFC 8615), for the paths of document 4, Section 7.
11. The entry of the ALPN identifier `zpq-net/1` in the IANA registry of TLS ALPN protocol identifiers (RFC 7301).
12. P28, the post-quantum hybrid key exchange of OHTTP (Section 12.1). The HPKE suite of the OHTTP key configuration of a clerk MUST be post-quantum hybrid. The choice of the suite is work in progress outside these documents.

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
