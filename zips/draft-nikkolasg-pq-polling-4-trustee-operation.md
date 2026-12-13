    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Trustee Operation
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-08
    License: MIT

Status of this text: fifth draft, written on 13 December 2026 from the design discussions of 8 to 13 December 2026. Each trustee makes its own key alone, and it publishes its sum at its own domain. It fixes the paths, the encoding of the sum file and the time limits. It has no implementation. A value that is not decided is an open parameter (see Open issues and the index document `draft-nikkolasg-pq-polling-0-index.md`). This is document 4 of 6:

1. Voting layer. The binding value, the plugin interface, the ballot, the proofs, the count, the shared encodings and the suites.
2. A public log on Zcash. Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks, observers, the round file, the close and the final list.
4. Trustee operation (this document). The rules for a key holder and the publication of its sum.
5. Coinholder authentication plugin. The authentication proof with Zcash notes.
6. Network. The peer-to-peer protocol between wallets, observers, clerks and trustees.

Dependencies: document 1 (round key, sum, decryption statement, encodings), document 3 (setup, final list, timing), document 6 (the trustee as a client).

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This document uses these terms of the shared set (index file `draft-nikkolasg-pq-polling-0-index.md`):

- **Trustee**: a key holder. There are N trustees, with the numbers 1 to N.
- **Operator**: the person or organisation that runs a trustee.
- **Round key**: the key pair of a trustee for one round: the public key t_i and the decryption key s_i (document 1, Section 4).
- **Decryption key**: the secret part s_i of a round key.
- **Key signature**: the proof of possession of a round key (document 1, Section 4.1).
- **Trustee block**: the output of one trustee in the setup (document 3, Section 2.1).
- **Round file**: the static file, then the N trustee blocks (document 3, Section 2.1).
- **Ballot**: the one message that a wallet makes for one vote in a round (document 1, Section 8).
- **Observer**: a party that stores, verifies and relays all public data of a round. Anyone can run one, with no permission.
- **Clerk**: an observer that the round file names, with the duty to write records on Zcash.
- **Certified log**: the log of a clerk whose bit a majority of the clerks set in their certificates (document 3, Section 9).
- **Final list**: the ordered list of the ballots of the certified logs, with the first valid ballot of each tag (document 3, Section 9).
- **Final list hash**: the hash of the final list (document 1, Section 13.8).
- **Total**: the sum of the ciphertext parts of the ballots of one slice (document 1, Section 10).
- **Sum**: the decrypted totals of one trustee, with its decryption proof (document 1, Section 11).
- **Sum file**: the encoding of a sum that a trustee publishes (Section 7.3).
- **Final height**: the height F = `close_height` + `close_delay` + `cert_window` (document 3, Section 14).

# Abstract

This document specifies how a trustee of post-quantum coinholder polling operates. A trustee has no long-term key. It makes its round key alone, with no message to any other trustee. It gives two things in a round: a trustee block in the setup, and a sum after the close. It is isolated from the voters. It uses outgoing connections only, it reads all data from Zcash and from observers, and it verifies each ballot itself. It publishes its confirmation and its sum as static files at fixed paths under its own domain. It sends nothing to Zcash and nothing to the clerks.

# Motivation

A ballot has no name. But the party that gets a ballot from a wallet sees a network address. Assume that one operator has the network address of a voter and a key that decrypts a share of the ballot of that voter. Then a group of T such operators can link a person to a vote and a weight.

In the present protocol [^voting-circuits], the validators run the vote chain that takes the ballots. The key holders make the election key of each round on that chain. They use a joint distributed key generation, in which each of them must contribute and acknowledge. This document separates the two jobs, and it removes the joint step. A key holder makes its key alone and only decrypts.

# Requirements

- No trustee gets data from a wallet.
- A trustee sends no message to another trustee.
- A trustee is online for a short time, two times in a round.
- A trustee needs no trust in one observer alone.
- The absence of f trustees does not stop the result.
- Any party can fetch and verify the sum of a trustee with no contact with the trustee machine.

# Specification

## 1. The outputs of a trustee

A trustee has no log and no long-term key. The static file of a round names it by a domain name. It has two outputs:

- Its round key and key signature go into the round file, in a trustee block (document 3, Section 2.1).
- Its sum goes into a sum file. The trustee publishes the sum file at a fixed path under its domain (Section 7). It sends the sum to no observer, no clerk and no Zcash address.

A sum is valid by its decryption proof alone. The proof names the public key of that trustee in the round file, so only the holder of the decryption key can make it. Observers fetch the sum files from the domains and serve them to wallets (document 6, Section 5).

## 2. The round key

The trustee follows the setup of document 3, Section 2.2:

1. It runs the setup program with the URL of the static file. The program verifies the file and the parameters of the authentication plugin against its own Zcash node. For the coinholder plugin, it computes the two snapshot roots (document 5, Section 1).
2. The program makes a new round key and the key signature alone, as in document 1, Section 4. It prints the trustee block.
3. The operator gives the block to the administrators.
4. When the round file is public, the trustee runs the confirm program. The operator publishes the `round_id` that it prints at the confirmation path (Section 7.1).

- A trustee MUST NOT give a block if step 1 fails.
- A trustee MUST NOT confirm a round file that fails a check of the confirm program. Then no wallet makes a ballot in that round.
- A trustee MUST make a new round key for each round. It MUST NOT use a round key for a second round.
- A trustee MUST NOT take part in a distributed key generation, and it MUST NOT send a message to another trustee.

The pages at the domain name are static. They SHOULD be on a machine that is not the machine with the decryption key.

## 3. Isolation

- A trustee MUST NOT take a ballot from a wallet.
- A trustee SHOULD refuse each incoming network connection to the machine with the decryption key.
- A trustee SHOULD read Zcash from a node that its operator runs.
- A trustee fetches the leaf lists and the ballots from two or more observers with different operators (document 6, Section 10).
- A trustee MUST verify each ballot that it uses. It checks that the ballot hash is in a leaf list of a certified log. It checks the validity of the ballot (document 1, Section 9).

An observer can only withhold data from a trustee. In that case the trustee asks a different observer, then each clerk that set the bit of that log.

Proposed, and not decided:

- The operator of a trustee SHOULD NOT operate a clerk (open issue 1).

## 4. The sum

1. The trustee reads the logs of the clerks on Zcash. It waits until the block at the final height F has `confirmations` blocks above it. Then each certificate that counts is final (document 3, Section 8).
2. It computes the certified logs (document 3, Section 9). It gets the leaf list of each batch root of these logs at or below `close_height`.
3. It fetches each ballot of these leaf lists from two or more observers with different operators. It verifies each ballot.
4. It computes the final list (document 3, Section 9) and the final list hash (document 1, Section 13.8). It computes the counted list and the totals (document 1, Section 10). It adds the ciphertext parts itself.
5. It stores the final list hash in its decryption record (Section 4.1). If the record already holds a different hash, it stops.
6. It decrypts each total and makes the decryption proof of document 1, Section 11.
7. It encodes the sum file (Section 7.3) and publishes it at the sum path (Section 7.2). The sum covers each proposal of the round.

The trustee MUST publish its sum file at or before the height F + `confirmations` + `sum_deadline` (document 3, Section 14). The proposed `sum_deadline` is 3,456 blocks, about 24 hours (open parameter P18).

A valid sum is unique for one final list. The noise of a total is smaller than half of the scale factor (document 1, Section 11). So a trustee cannot show two different valid sums for one list.

- A trustee MUST NOT decrypt a total before step 1.
- A trustee MUST NOT decrypt a single ballot, or a value that a different party gives it.
- A trustee MUST NOT publish the sum of one slice, if the counted list has more than one slice.
- A trustee MUST NOT publish a sum over a list that is not the counted list of document 1, Section 10.
- A trustee MAY fetch and verify ballots during the round, to spread the work. It MUST NOT decrypt before step 1.

A batch root of a log that is not certified does not delay the trustee. If the trustee cannot get a ballot of a certified log, it asks each clerk that set the bit of that log. Each such clerk must serve it (document 3, Section 8). The trustee publishes no sum until it holds each ballot of the certified logs.

### 4.1 The decryption record

The decryption record enforces the rule "one final list only in a round" of document 1, Section 11.

- The trustee program keeps one decryption record for each round, in storage that survives a restart.
- The record holds the `round_id` and the final list hash.
- Before step 6 of Section 4, the program writes the record and makes it durable.
- The program MUST refuse to decrypt for a final list hash that is not the hash in the record. It reports the typed failure "second final list".

The sum file holds the final list hash, and the decryption proof is bound to it (document 1, Section 13.7). So two sum files of one trustee with two final list hashes are public evidence that the trustee broke this rule.

## 5. After the result

- A trustee MUST delete its decryption key and each decrypted value when the result of the round is public: when T valid sum files exist.
- If no result comes, it MUST delete them at the latest at the height F + `confirmations` + 24,192 blocks. That is about 7 days after the final list is fixed (open parameter P19).
- The sum file stays published for the time of `retention` (document 3, Section 2).

## 6. What a trustee never does

- It sends no message to a different trustee.
- It takes part in no distributed key generation.
- It sends nothing to Zcash and nothing to the clerks.
- It makes no complaint about a ballot. A ballot is valid or invalid by its own data.
- It makes no statement about which ballots it holds. The board gives the final list (document 3, Section 9).
- It opens no single ballot.

## 7. Publication at the domain of the trustee

A trustee publishes two static files under its domain name, by HTTPS [^rfc9110] with TLS 1.3 [^rfc9846]. The domain name is the name of the trustee in `trustees` of the round file. The hexadecimal texts are lowercase, with no prefix (document 1, Section 13.1).

### 7.1 The confirmation

- Path: `https://<domain>/.well-known/zcash-poll/<config_id hex>/round-id`
- Content type: `text/plain; charset=us-ascii`
- Content: the 64 hexadecimal characters of `round_id`, then one line feed (0x0A). No other byte.

A party that reads the confirmation MUST refuse a content in another form. It reports the typed failure "missing confirmation of trustee i" (document 3, Section 2.3).

### 7.2 The sum

- Path: `https://<domain>/.well-known/zcash-poll/<config_id hex>/<round_id hex>/sum`
- Content type: `application/octet-stream`
- Content: the sum file of Section 7.3, with no other byte.

Before the sum is ready, the server answers the status 404. After the trustee publishes the sum file, the file at this path MUST NOT change.

### 7.3 The sum file

The encoding follows document 1, Section 13.1.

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

1. The file decodes, with no trailing byte. Failure: malformed sum file.
2. `round_id` is the round, and i is a trustee number of the round file. Failure: wrong round, or unknown trustee.
3. The final list hash is the hash of its own final list, and the counted ballots and the slices agree with its own counted list. Failure: other final list.
4. The decryption proof verifies with the public inputs of document 1, Section 13.7, from its own totals and the t_i of the round file. Failure: invalid decryption proof.

A party that does not hold all ballots can do checks 1 and 2 only. A wallet then relies on two or more observers (document 3, Section 10).

## 8. The procedure as states

The trustee program has these states. Each failure stops the program with a typed error. The operator sees the error.

| State | What the program does | Next state | Failures |
|---|---|---|---|
| Setup | Fetches and verifies the static file, computes the plugin values, makes the round key and prints the trustee block (Section 2). | Wait for the round file | Invalid signature of the administrators; domain not in `trustees`; plugin value check failed; snapshot too recent |
| Confirm | Verifies the round file and prints `round_id`. Stores it for this `config_id`. | Wait for the close | Static part changed; own block changed; invalid block of another trustee; other plugin values; a second `round_id` for this `config_id` |
| Wait for the close | MAY fetch and verify ballots. Decrypts nothing. | Collect, at F + `confirmations` | |
| Collect | Steps 1 to 4 of Section 4. | Decrypt | A ballot of a certified log that no observer and no clerk serves (the program retries until the sum deadline) |
| Decrypt | Steps 5 and 6 of Section 4. | Publish | Second final list; decryption proof failed |
| Publish | Step 7 of Section 4. Uploads the sum file to the static server with an outgoing connection. | Delete | Upload failed (the program retries until the sum deadline) |
| Delete | Deletes the decryption key and each decrypted value (Section 5). | Done | |

# Conformance by role

| Role | Sections that it implements |
|---|---|
| Trustee | All sections |
| Operator of a trustee | 2, 3, 5, 7 (the static server) |
| Observer, wallet, verifier of a result | 7 (fetch and verification of the confirmation and of the sum file) |

- A trustee MUST follow each MUST of Sections 2 to 6.
- A trustee MUST publish its files at the paths and in the encodings of Section 7.
- An observer MUST verify a sum file by Section 7.3 before it serves it (document 6, Section 5).

# Test vectors

An implementation needs these vectors. The values are to be produced with a reference implementation. None is given here.

1. The confirmation text for a fixed `round_id`, and texts that a reader MUST refuse: uppercase hexadecimal, no line feed, a trailing space.
2. A sum file for N = 4, one ciphertext and one slice, with its decryption proof. It uses the ballots of test vector 6 of document 1.
3. A sum file of two slices with a small M_S.
4. Sum files that a verifier MUST refuse: a wrong final list hash, a number not below p_j, a trailing byte, a proof for other totals.
5. The decryption record: a second final list hash, and the refusal of the program.

# Rationale

- **Two outputs.** Each output of a trustee is independent of the outputs of the other trustees. So there is no ceremony, and an absent trustee delays no other trustee.
- **No key generation together.** Each trustee makes its round key alone. The voter splits its vote with Shamir shares, so no joint key is needed (document 1, Rationale).
- **No long-term key.** The only key of a trustee is its round key, and it lives for one round. A domain name identifies the trustee in the setup. The decryption proof identifies it at the count.
- **Publication at its own domain.** The sum needs no position on Zcash, because each set of T valid sums gives the same result. A static file at a fixed path needs no server of the trustee that accepts input. Observers copy it, so a wallet does not need to contact the trustee.
- **Outgoing connections only.** A closed port protects the machine that holds the key. It also makes the rule "no data from a wallet" a property of the network setup.
- **The operator rule.** A closed port does not isolate a trustee if its operator also runs a clerk. So the rule is about the operator.
- **The wait for the certificates.** The final list is fixed only when the certificates are final on Zcash. A trustee that decrypts earlier can decrypt a list that is not the final list.
- **The decryption record and the final list hash.** A program rule alone cannot be checked by others. The final list hash in the sum file makes a second decryption public evidence.
- **One decryption for each slice.** A trustee decrypts only the total of a slice of counted ballots. It never holds the share of a single ballot.
- **A light machine.** The decryption proof has one product with the decryption key for each slice. So a trustee needs no large prover.

# Security and privacy considerations

- **The trust assumption.** T trustees together can read each ballot. The selection of the trustees and of their operators is the main security decision of a round.
- **A trustee that refuses.** More than f trustees can stop the result. They cannot change it, and they cannot stop it in secret: a missing sum file is public.
- **Early decryption.** T trustees that decrypt before the close learn partial results. This document forbids it. No mechanism enforces it.
- **Key storage.** The decryption key SHOULD be in protected storage. Its loss before the sum removes one sum. Its leak before the deletion lets the holder decrypt one share of each ballot.
- **No decryption service.** A trustee that decrypts a value from a different party can be used to open one ballot. So a trustee computes each total itself, from ballots that it verified.
- **Deletion.** The secrecy of a ballot after the round needs the deletion of Section 5. No other party can verify it.
- **The setup.** A wallet accepts the round keys by two checks (document 3, Section 2.4). One is a post-quantum signature of the administrators. The other is a confirmation at the domain name of each trustee. The TLS certificate of a domain is classical today. So administrators that are dishonest and that can also forge T TLS certificates can give false keys.
- **The static server.** A party that controls the server of a domain can remove the sum file or change the confirmation. It cannot make a valid sum file without the decryption key. A changed confirmation stops wallets from accepting the round file. It does not give false keys.

# Cost for the migration

A validator of the present protocol can become a trustee. It then stops serving wallets, if the operator rule of Section 3 is decided.

# Open issues

1. The operator rule of Section 3: whether the operator of a trustee may operate a clerk.
2. `sum_deadline` (P18), proposed 3,456 blocks, about 24 hours. Open because it depends on the time to fetch and verify all ballots.
3. The deletion time if no result comes (P19), proposed 24,192 blocks, about 7 days.
4. A confirmation that a party can pass on, and a post-quantum TLS certificate for the domain name of a trustee (document 3, open issue 8).
5. The number of trustees and the value of f.
6. The registration of the path `/.well-known/zcash-poll/` with IANA, as RFC 8615 asks [^rfc8615].

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^rfc9110]: RFC 9110, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
[^rfc9846]: RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3 (it obsoletes RFC 8446): https://www.rfc-editor.org/rfc/rfc9846
[^rfc8615]: RFC 8615, Well-Known Uniform Resource Identifiers: https://www.rfc-editor.org/rfc/rfc8615
