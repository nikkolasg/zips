    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Trustee Operation
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-08
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

The six documents of this protocol use one set of terms. The index document (`draft-nikkolasg-pq-polling-0-index.md`) lists all of them. This document uses the terms below. Each term in bold is defined where it is listed.

- **Round.** A round is one poll period. It has one round file, one set of proposals and one set of trustees.
- **Trustee.** A trustee is a party that holds a decryption key for one round. There are N trustees, with the numbers 1 to N. The letter f is the largest number of trustees that can be dishonest or absent, and T = N − f is the threshold, the number of trustees whose sums the count needs (document 1, Section 1).
- **Operator.** The operator of a trustee or of a clerk is the person or organisation that runs it.
- **Round key.** The round key of trustee i is its key pair for one round. It has the public key t_i and the decryption key s_i (document 1, Section 4).
- **Decryption key.** The decryption key of trustee i is the secret part s_i of its round key.
- **Key signature.** The key signature of a trustee proves that the trustee knows the decryption key of its round key (document 1, Section 4.1).
- **Administrators.** The administrators are the parties that publish and sign the static file and the round file.
- **Static file.** The static file is the part of the round file that is known before the trustees act (document 3, Section 2.1).
- **Trustee block.** A trustee block is the public output of one trustee in the setup of a round (document 3, Section 2.1).
- **Round file.** The round file is the public file that configures a round. It is the static file, followed by the N trustee blocks (document 3, Section 2.1). Its field `trustees` lists the number and the domain name of each trustee.
- **`config_id` and `round_id`.** `config_id` is the hash of the static file, and `round_id` is the hash of the round file (document 3, Section 2.5).
- **Authentication module.** The authentication module is the part of the protocol that proves that a voter may vote and proves the weight of the voter. The first one is the coinholder module of document 5.
- **Ballot.** A ballot is the one message that the software of a voter makes for one vote in a round (document 1, Section 8).
- **Board.** The board is the one public record of the ballots that every party reads in the same order and that no party can change. The voting literature calls it a bulletin board. In this design the board is Zcash, and document 3 specifies it.
- **Clerk.** A clerk is a program that any party can run. It receives ballots, verifies them, stores them, passes them on to other clerks and serves them to anyone (document 3). A clerk that its operator starts with a Zcash key also posts batch roots. No list names the clerks.
- **Batch root.** A batch root is a record on Zcash that holds the root of a hash tree over the hashes of some ballots. Any party can post one. Its leaf list is the list of these hashes, and its batch is the set of these ballots (document 2, Section 2.1). The root list of a round is the list of the batch roots in the round, in the order of the board (document 3, Section 5).
- **Board receiver.** The board receiver of a trustee is a post-quantum transparent Zcash receiver with a Bonsai key of that trustee. Its key data is in the trustee block (document 3, Section 2.5).
- **Certificate.** The certificate of a trustee is its statement on the board of the batches that it holds in full. It is a bitmap with one bit for each batch root of the root list, posted as one or more certificate parts from the board receiver (document 3, Section 8).
- **Batch root that counts.** A batch root counts when at least f + 1 trustees set its bit in certificates that count (document 3, Section 9).
- **Final list.** The final list is the ordered list of the ballots of the batch roots that count, with only the first valid ballot of each anonymous tag (document 3, Section 9). The anonymous tag is a public value of a ballot that allows one counted ballot for each right to vote.
- **Final list hash.** The final list hash is the hash of the final list (document 1, Section 13.8).
- **Counted list.** The counted list is the final list after each party checks it again (document 1, Section 10).
- **Slice.** A slice is a part of the counted list that a trustee decrypts in one step (document 1, Section 10).
- **Total.** A total is the addition of the ciphertext parts of the ballots of one slice for one trustee. It is what one trustee decrypts for one slice (document 1, Section 10).
- **Sum.** The sum of a trustee is the list of numbers that it gets when it decrypts all its totals, with its decryption proof (document 1, Section 11).
- **Result.** The result is, for each option of each proposal, the combined weight of all votes for that option (document 1, Section 12).
- **Sum file.** The sum file is the encoding of a sum that a trustee publishes (Section 7.3).
- **Confirmations.** The value `confirmations` is the number of blocks above a transaction after which the transaction counts (document 3, Section 2).
- **Final height.** The final height is the height F = `close_height` + `close_delay` + `cert_window` (document 3, Section 14). It is the last block in which a certificate part counts. The certificate window is the set of blocks above `close_height` + `close_delay` and at or below F.

# Abstract

This document specifies how a trustee of a post-quantum coinholder poll operates. A trustee is a party that decrypts the result, so the secrecy of each ballot depends on the trustees. This document keeps each trustee isolated: it gets no data from a voter, it sends no message to another trustee, and it has no long-term key. Its round key and the Bonsai key of its board receiver serve for one round only.

A trustee gives three things in a round. In the setup, it gives a trustee block with its round key, which it makes without the other trustees, and with its board receiver. After the close, it posts on the board its certificate, which states the batches of ballots that it holds in full. Then it publishes its sum. It uses outgoing connections only. During the round, it is a node of the ballot network: it receives each ballot from a clerk, verifies and stores it, and announces and serves what it holds on its connections. It reads the board, and it posts no batch root. It publishes its confirmation of the round file and its sum as static files at fixed paths under its own domain.

This document is document 4 of six draft ZIPs that specify the protocol together:

1. Document 1, the voting layer, specifies the ballot, its proofs, the count, the shared encodings and the suites.
2. Document 2 specifies a generic public log on Zcash: how parties put hashes and short statements on Zcash, and how a reader reads them.
3. Document 3 specifies the board: the round file, the batch roots, the certificates of the trustees, the clerks and the final list.
4. Document 4, this document, specifies the rules for a trustee and how a trustee publishes its sum.
5. Document 5 specifies the coinholder module, which proves the right to vote with Zcash notes.
6. Document 6 specifies the peer-to-peer network between wallets, clerks and trustees.

This document uses the round key, the sum, the decryption statement and the encodings of document 1, the setup, the final list and the timing of document 3, and the rules of document 6 for a trustee as a network client.

# Motivation

A ballot holds no name. But the party that gets a ballot from a wallet sees a network address. Assume that one operator has the network address of a voter and also a key that decrypts a share of the ballot of that voter. Then a group of T such operators can link a person to a vote and a weight.

In the present protocol [^voting-circuits], the validators run the vote chain that takes the ballots. The key holders make the election key of each round on that chain. They use a joint distributed key generation, in which each of them must contribute and acknowledge. This document separates the two jobs, and it removes the joint step. A key holder makes its key without the other key holders, and its only job is to decrypt.

# Requirements

- No trustee gets data from a wallet.
- A trustee sends no message to another trustee.
- A trustee makes its round key and its board receiver before the round. During the round, it receives and stores the ballots. After the round, it fetches what it lacks, posts its certificate, computes and decrypts its totals and publishes its sum. Then its operator deletes the key.
- A trustee does not need to trust any single clerk.
- The absence of f trustees does not stop the result.
- Any party can fetch and verify the sum of a trustee without a connection to the machine of the trustee.

# Specification

## 1. The outputs of a trustee

This section lists what a trustee gives to the other parties. A trustee has no long-term key. The static file of a round names a trustee by a domain name. A trustee has three outputs:

- Its round key, its key signature and the key data of its board receiver go into the round file, in a trustee block (document 3, Section 2.1).
- Its certificate goes on the board as one or more certificate parts, which it posts from its board receiver (document 3, Section 8).
- Its sum goes into a sum file. The trustee publishes the sum file at a fixed path under its domain (Section 7). It does not send the sum to a clerk or to a Zcash address.

A trustee also announces and serves to clerks, on the connections that it opened, the ballots and the leaf lists that it holds (Section 4). It sends no other data to any party.

The decryption proof alone makes a sum valid. The proof uses the public key of that trustee in the round file, so only the holder of the matching decryption key can make it. Clerks fetch the sum files from the domains and serve them to wallets (document 6, Section 5).

## 2. The round key

This section states what a trustee does in the setup of a round. The trustee follows the setup of document 3, Section 2.2:

1. It runs the setup program with the URL of the static file. The program verifies the file, and it verifies the parameters of the authentication module against the own Zcash node of the trustee. For the coinholder module, it computes the two snapshot roots (document 5, Section 1).
2. The program makes a new round key and the key signature, without a message to another trustee, as in document 1, Section 4. It makes a new Bonsai key for the board receiver (document 2, Section 5). It prints the trustee block.
3. The operator gives the block to the administrators.
4. When the round file is public, the trustee runs the confirm program. The operator publishes the `round_id` that the program prints at the confirmation path (Section 7.1).

- A trustee MUST NOT give a block if step 1 fails.
- A trustee MUST NOT confirm a round file that fails a check of the confirm program. Then no wallet makes a ballot in that round.
- A trustee MUST make a new round key for each round. It MUST NOT use a round key for a second round.
- A trustee MUST NOT take part in a distributed key generation, and it MUST NOT send a message to another trustee.

The pages at the domain name are static. They SHOULD be on a machine that is not the machine with the decryption key.

The operator funds the board receiver, so that the trustee can post its certificate. Each certificate part costs about 0.0005 ZEC of fee and `record_amount` (document 2, Section 7), and one part covers 304 batch roots. The operator SHOULD put on the board receiver, before `close_height`, enough funds for the parts that the root list is likely to need, and for one replacement of each part with a higher fee.

## 3. Isolation

This section keeps the trustee apart from the voters, so that no trustee can link a network address to a ballot.

- A trustee MUST NOT take a ballot from a wallet.
- A trustee MUST NOT accept a connection on the ballot network, and it MUST refuse each incoming network connection to the machine with the decryption key.
- A trustee SHOULD read Zcash from a node that its operator runs.
- A trustee is a node of the ballot network. It opens connections to two or more clerks with different operators, and it accepts none (document 6, Section 10).
- A trustee MUST verify each ballot that it uses. It checks that the ballot hash is in the leaf list of a batch root in the round. It checks the validity of the ballot (document 1, Section 9).

The only harm that a clerk can do to a trustee is to withhold data. In that case the trustee asks a different clerk.

The next rule is not decided. It is open issue 1.

- The operator of a trustee SHOULD NOT operate a clerk (open issue 1).

## 4. The certificate and the sum

This section gives the steps from the close to the publication of the sum. The trustee does these steps:

1. During the round, it receives each ballot from a clerk, verifies it and stores it, as a clerk does. It gets the leaf list of each batch root in the round in the same way. It announces what it holds to its peers and serves it on the connections that it opened (document 6, Section 10). It posts no batch root.
2. It waits until the tip of its Zcash node is above `close_height` + `close_delay`. Then it reads the root list from the board (document 3, Section 5). For each batch root of the root list, it asks its peers for the leaf list and for each item that it does not hold yet. It stops asking for a root at a time limit of its own, early enough to post its certificate in the certificate window.
3. It computes its bitmap by the rule of document 3, Section 8. It sets the bit of a batch root if and only if it holds a leaf list that gives the root and, for each hash of the leaf list, the item that gives this hash. An item that is not a valid ballot still counts for the bit.
4. It posts its certificate parts from its board receiver in the certificate window, as early in the window as its fetch allows (document 3, Section 8).
5. It goes on to announce and serve what it holds on its connections. So a batch that an honest trustee holds is available to the other trustees through the clerks.
6. It waits until the block at the final height F has `confirmations` blocks above it. Then each certificate that counts is final. It computes the batch roots that count and the final list (document 3, Section 9), and the final list hash (document 1, Section 13.8). It asks its peers for each ballot of the final list that it does not hold yet, and it verifies each ballot.
7. It computes the counted list and the totals (document 1, Section 10). It adds the ciphertext parts itself.
8. It stores the final list hash in its decryption record (Section 4.1). If the record already holds a different hash, it stops.
9. It decrypts each total and makes the decryption proof of document 1, Section 11.
10. It encodes the sum file (Section 7.3) and publishes it at the sum path (Section 7.2). The sum covers each proposal of the round.

- A trustee MUST post its certificate in the certificate window (document 3, Section 8).
- The trustee MUST publish its sum file at or before the height F + `confirmations` + `sum_deadline` (document 3, Section 14). The proposed `sum_deadline` is 3,456 blocks, about 24 hours (open parameter P17).

A trustee stores each ballot of the round: about 214 kB for each ballot, so about 86 MB for 400 ballots and about 2.1 GB for 10,000 ballots. It keeps them until its sum is published.

A valid sum is unique for one final list, because the noise of a total is smaller than half of the scale factor (document 1, Section 11). So a trustee cannot show two different valid sums for one list.

- A trustee MUST NOT decrypt a total before step 6 is complete.
- A trustee MUST NOT decrypt a single ballot, or a value that a different party gives it.
- A trustee MUST NOT publish the sum of one slice, if the counted list has more than one slice.
- A trustee MUST NOT publish a sum over a list that is not the counted list of document 1, Section 10.
- A trustee receives and verifies the ballots during the round (step 1), so its work is spread over the round. It MUST NOT decrypt before step 6 is complete.

A batch root that does not count does not delay the trustee. If the trustee cannot get a ballot of a batch root that counts, it asks other peers. At least one honest trustee holds that ballot and serves it to clerks (document 3, Section 9). The trustee publishes no sum until it holds each ballot of the final list.

These failures can stop the certificate of a trustee:

- If the trustee cannot post each part of its certificate in a block at or below F, it has no certificate, and it sets no bit (document 3, Section 8). It reports the failure to its operator. It still computes the final list from the certificates of the other trustees, and it decrypts as usual.
- If the Zcash network refuses the transaction of a part, for example because the fee is too low or the board receiver has no funds, the trustee posts the part again with a higher fee or after its operator adds funds, by the replacement rule of document 2, Section 2.

### 4.1 The decryption record

The decryption record enforces the rule of document 1, Section 11 that a trustee decrypts the totals of one final list only in a round.

- The trustee program keeps one decryption record for each round, in storage that survives a restart.
- The record holds the `round_id` and the final list hash.
- Before step 9 of Section 4, the program writes the record and makes it durable.
- The program MUST refuse to decrypt for a final list hash that is not the hash in the record. It reports the typed failure *second final list*.

The sum file holds the final list hash, and the decryption proof is bound to it (document 1, Section 13.7). So two sum files of one trustee with two final list hashes are public evidence that the trustee broke this rule.

## 5. After the result

This section states when a trustee deletes its secrets, and how.

- A trustee MUST delete its decryption key and each decrypted value when the result of the round is public, which is when T valid sum files exist.
- If no result comes, it MUST delete them at the latest at the height F + `confirmations` + 24,192 blocks. That is about 7 days after the final list is fixed (open parameter P18).
- The sum file stays published for the time of `retention` (document 3, Section 2).

The trustee meets these two rules through its operator. The trustee program never deletes the decryption key by itself. The operator runs the delete command of the program when one of the two rules above applies. The program then deletes the decryption key and each decrypted value. The operator can run the delete command in each state of the program. If the operator runs it before the sum file of the trustee is published, the trustee publishes no sum in this round.

## 6. What a trustee never does

This section collects the actions that a trustee never does. Each item points to the section that holds the rule or the reason.

- It sends no message to a different trustee (Section 2).
- It takes part in no distributed key generation (Section 2).
- It accepts no connection, so no wallet can send it a ballot (Section 3).
- On the ballot network, it announces and serves only the ballots and the leaf lists that it holds (Section 4). It posts no batch root. On the board, it posts only its certificate parts.
- It makes no complaint about a ballot, because a ballot is valid or invalid by its own data (document 1, Section 9).
- It decrypts no single ballot (Section 4).

## 7. Publication at the domain of the trustee

A trustee publishes two static files under its domain name, by HTTPS [^rfc9110] with TLS 1.3 [^rfc9846]. A trustee has no interface for wallets and accepts no connection: the server of its domain serves only these two static files, and the machine that holds its keys uploads them with an outgoing connection. The domain name is the name of the trustee in `trustees` of the round file. The hexadecimal texts are lowercase, with no prefix (document 1, Section 13.1).

### 7.1 The confirmation

The confirmation shows that the trustee accepts one round file.

- The path is `https://<domain>/.well-known/zcash-poll/<config_id hex>/round-id`.
- The content type is `text/plain; charset=us-ascii`.
- The content is the 64 hexadecimal characters of `round_id`, then one line feed (0x0A), and no other byte.

A party that reads the confirmation MUST refuse a content in another form. It reports the typed failure *missing confirmation of trustee i* (document 3, Section 2.3).

### 7.2 The sum

- The path is `https://<domain>/.well-known/zcash-poll/<config_id hex>/<round_id hex>/sum`.
- The content type is `application/octet-stream`.
- The content is the sum file of Section 7.3, with no other byte.

Before the sum is ready, the server answers the status 404. After the trustee publishes the sum file, the file at this path MUST NOT change.

### 7.3 The sum file

The encoding follows document 1, Section 13.1. In the table below, M_S is the largest number of ballots in one slice, L_c is the length of a ciphertext, and p_j is a share modulus (document 1, Sections 1 and 3).

| Field | Encoding |
|---|---|
| Magic | 8 bytes, ASCII `ZPQSUM01` |
| `round_id` | 32 bytes |
| Final list hash | 32 bytes (document 1, Section 13.8) |
| i | u16, the number of the trustee |
| Counted ballots | u32, the number of ballots of the counted list |
| Slices | u32, the number of slices, ceil(counted ballots / M_S), at least 1 |
| S_i | for each ciphertext of the layout, L_c numbers u16, each below its p_j (document 1, Section 3) |
| Decryption proof | u32 length, then the bytes of the proof |


A party verifies a sum file in this order. It stops at the first failure, and each failure has its own type.

1. The file decodes, with no trailing byte. Otherwise the failure is *malformed sum file*.
2. `round_id` is the round, and i is a trustee number of the round file. Otherwise the failure is *wrong round* or *unknown trustee*.
3. The final list hash is the hash of the final list of the party, and the counted ballots and the slices agree with the counted list of the party. Otherwise the failure is *other final list*.
4. The decryption proof verifies with the public inputs of document 1, Section 13.7, from the totals of the party and the t_i of the round file. Otherwise the failure is *invalid decryption proof*.

A party that does not hold all ballots can do checks 1 and 2 only. A wallet then relies on two or more clerks (document 3, Section 10).

## 8. The procedure as states

This section gives the trustee program as a sequence of states. Each failure stops the program with a typed error, and the operator sees the error.

| State | What the program does | Next state | Failures |
|---|---|---|---|
| Setup | It fetches and verifies the static file, computes the values of the authentication module, makes the round key and prints the trustee block (Section 2). | Wait for the round file | Invalid signature of the administrators; domain not in `trustees`; check of a value of the authentication module failed; snapshot too recent |
| Confirm | It verifies the round file and prints `round_id`. It stores the value for this `config_id`. | Wait for the close | Static part changed; own block changed; invalid block of another trustee; other values of the authentication module; a second `round_id` for this `config_id` |
| Wait for the close | During the round, it receives, verifies, stores, announces and serves ballots and leaf lists as a node (step 1 of Section 4). It decrypts nothing. | Fetch, above `close_height` + `close_delay` | |
| Fetch | It does step 2 of Section 4: it asks its peers for the leaf lists and the items that it does not hold. | Certify | |
| Certify | It does steps 3 to 5 of Section 4: it posts its certificate parts, and it goes on to serve what it holds. | Collect | A part that is not in a block at or below F (the trustee has no certificate, and it goes on to Collect); a part that the Zcash network refuses (the program posts it again, Section 4) |
| Collect | It does steps 6 and 7 of Section 4, from F + `confirmations`. | Decrypt | A ballot of a batch root that counts that no clerk serves (the program retries until the sum deadline) |
| Decrypt | It does steps 8 and 9 of Section 4. | Publish | Second final list; decryption proof failed |
| Publish | It does step 10 of Section 4. It uploads the sum file to the static server with an outgoing connection. | Delete, when the operator runs the delete command (Section 5) | Upload failed (the program retries until the sum deadline) |
| Delete | On the delete command of the operator, it deletes the decryption key and each decrypted value (Section 5). The operator can give this command in each state. | Done | |

# Conformance by role

This table lists the sections that each role implements.

| Role | Sections that it implements |
|---|---|
| Trustee | All sections |
| Operator of a trustee | 2, 3, 5, 7 (the static server) |
| Clerk, wallet, verifier of a result | 7 (fetch and verification of the confirmation and of the sum file) |

- A trustee MUST follow each MUST of Sections 2 to 6.
- A trustee MUST publish its files at the paths and in the encodings of Section 7.
- A clerk MUST verify a sum file by Section 7.3 before it serves it (document 6, Section 5).

# Test vectors

An implementation needs the vectors below. A reference implementation is to produce the values, and this document gives none of them.

1. The confirmation text for a fixed `round_id`, and texts that a reader MUST refuse: uppercase hexadecimal, no line feed, a trailing space.
2. A sum file for N = 4, one ciphertext and one slice, with its decryption proof. It uses the ballots of test vector 6 of document 1.
3. A sum file of two slices with a small M_S.
4. Sum files that a verifier MUST refuse: a wrong final list hash, a number not below p_j, a trailing byte, a proof for other totals.
5. The decryption record: a second final list hash, and the refusal of the program.

# Rationale

- **Independent outputs.** Each output of a trustee is independent of the outputs of the other trustees. So the trustees hold no joint ceremony, and an absent trustee delays no other trustee.
- **Each trustee makes its own key.** Each trustee makes its round key without the other trustees. The voter splits its vote with Shamir shares, so no joint key is needed (document 1, Rationale).
- **The only key is the round key.** The only key of a trustee is its round key, and the trustee uses it for one round only. A domain name identifies the trustee in the setup. The decryption proof identifies it at the count.
- **Publication at its own domain.** The sum needs no position on Zcash, because each set of T valid sums gives the same result. A static file at a fixed path needs no server of the trustee that accepts input. Clerks copy it, so a wallet does not need to contact the trustee.
- **Outgoing connections only.** A closed port protects the machine that holds the key. It also makes the rule "no data from a wallet" a property of the network setup.
- **The operator rule.** A closed port does not isolate a trustee if its operator also runs a clerk. So the rule is about the operator.
- **The certificate of a trustee.** The trustees are already trusted for the decryption, so a statement of the batches that they hold adds no new trust assumption (document 3, Rationale). A trustee that holds a batch serves it on its connections, so that a batch that counts is available to every party.
- **A trustee is a node that accepts no connection.** It gets each ballot during the round through the normal announcements of the network, so it needs no special message to fetch or to pass on a batch.
- **The wait for the certificates.** The final list is fixed only when the certificates are final on Zcash. A trustee that decrypts earlier can decrypt a list that is not the final list.
- **The decryption record and the final list hash.** Other parties cannot check a rule that exists only in a program. The final list hash in the sum file makes a second decryption public evidence.
- **One decryption for each slice.** A trustee decrypts only the total of a slice of counted ballots. It never holds the share of a single ballot.
- **A light machine.** The decryption proof has one product with the decryption key for each slice. So a trustee needs no large prover.

# Security and privacy considerations

- **The trust assumption.** T trustees together can read each ballot. The selection of the trustees and of their operators is the main security decision of a round.
- **A trustee that sets a bit and keeps the data.** A dishonest trustee can set a bit and not serve the batch. A batch root that counts has f + 1 bits, so at least one of them comes from an honest trustee that serves the batch, if at most f trustees are dishonest.
- **IP addresses of wallets.** No wallet can send a ballot to a trustee, because a trustee accepts no connection. Each ballot reaches a trustee through a clerk, so a trustee sees the IP address of a clerk and never the IP address of a wallet. This protects the voters against a later break-in at an honest trustee. A dishonest trustee operator can still run clerks under a second name, so the protection of the IP address of a wallet is the relay of the wallet (document 6, Section 9.2).
- **A trustee that refuses.** More than f trustees can stop the result. They cannot change it, and they cannot stop it in secret, because a missing sum file is public.
- **Early decryption.** T trustees that decrypt before the close learn partial results. This document forbids it, but no mechanism enforces it.
- **Key storage.** The decryption key SHOULD be in protected storage. Its loss before the sum removes one sum. Its leak before the deletion lets the holder decrypt one share of each ballot.
- **No decryption service.** A trustee that decrypts a value from a different party can be used to decrypt one ballot. So a trustee computes each total itself, from ballots that it verified.
- **Deletion.** The secrecy of a ballot after the round needs the deletion of Section 5. No other party can verify the deletion.
- **The setup.** A wallet accepts the round keys after two checks (document 3, Section 2.4). One is a post-quantum signature of the administrators. The other is a confirmation at the domain name of each trustee. The TLS certificate of a domain is classical today. So administrators that are dishonest and that can also forge T TLS certificates can give false keys.
- **The static server.** A party that controls the server of a domain can remove the sum file or change the confirmation. It cannot make a valid sum file without the decryption key. A changed confirmation stops wallets from accepting the round file, but it does not give false keys.

# Cost for the migration

A validator of the present protocol can become a trustee. If the operator rule of Section 3 is decided, that validator then does not run a clerk.

# Open issues

1. The operator rule of Section 3: whether the operator of a trustee may operate a clerk.
2. `sum_deadline` (P17), proposed 3,456 blocks, about 24 hours. It is open because it depends on the time to fetch and verify all ballots.
3. The deletion time if no result comes (P18), proposed 24,192 blocks, about 7 days.
4. A confirmation that a party can pass on to other parties, and a post-quantum TLS certificate for the domain name of a trustee (document 3, open issue 8).
5. The number of trustees and the value of f.
6. The registration of the path `/.well-known/zcash-poll/` with IANA, as RFC 8615 asks [^rfc8615].

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^rfc9110]: RFC 9110, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
[^rfc9846]: RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3 (it obsoletes RFC 8446): https://www.rfc-editor.org/rfc/rfc9846
[^rfc8615]: RFC 8615, Well-Known Uniform Resource Identifiers: https://www.rfc-editor.org/rfc/rfc8615
