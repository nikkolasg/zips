    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Voting Layer
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-08
    License: MIT

Status of this text: sixth draft, written on 13 December 2026 from the design discussions of 9 to 13 December 2026. A voter makes one ballot in a round, with an authentication proof and a vote proof, and with no registration step. The vote proof has experimental code and measurements. Nothing has a security proof. A value that is not decided is an open parameter (see Open issues and the index document `draft-nikkolasg-pq-polling-0-index.md`). This is document 1 of 6:

1. Voting layer (this document). The binding value, the plugin interface, the ballot, the proofs, the count, the shared encodings and the suites.
2. A public log on Zcash. Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks, observers, the round file, the close and the final list.
4. Trustee operation. The rules for a key holder and the publication of its sum.
5. Coinholder authentication plugin. The authentication proof with Zcash notes.
6. Network. The peer-to-peer protocol between wallets, observers, clerks and trustees.

Dependencies: document 3 (the round file and the final list), document 5 (the first plugin). Documents 2 to 6 use Section 13 (encodings) and Section 15 (suites) of this document.

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

The six documents use one set of terms. Each document lists the terms that it uses, with the same definitions. The index file `draft-nikkolasg-pq-polling-0-index.md` lists all of them.

- **Round**: one poll period with one round file, one set of proposals and one set of trustees.
- **Proposal**: one question of a round, with D options, 2 ≤ D ≤ 8. A round has one or more proposals.
- **Abstain**: to select no option on a proposal. The ballot then holds an encryption of zero for that proposal.
- **Weight**: the voting power of a voter, as a number of vote units. The plugin defines the unit.
- **Right to vote**: what a voter proves with an authentication proof, for example a set of Zcash keys and their notes. The plugin defines it.
- **Authentication plugin**: the module that proves the right to vote and its weight. Section 5 specifies its interface. Document 5 specifies the first plugin. The round file names it in the field `auth_plugin`.
- **Authentication proof**: the proof of the authentication plugin in a ballot. Its public outputs include the tag and the binding value.
- **Binding value**: the value c = H_c(w, secret), with the weight w and a random `secret` (Section 5.1). The authentication proof and the vote proof of a ballot have the same binding value.
- **Tag**: a public value of a ballot that the authentication proof outputs. One right to vote gives one tag in a round.
- **Vote proof**: the proof that the encrypted vote of a ballot uses the weight in the binding value (Section 7).
- **Trustee**: a key holder. There are N trustees, with the numbers 1 to N.
- **Round key**: the key pair of a trustee for one round: the public key t_i and the decryption key s_i (Section 4).
- **Decryption key**: the secret part s_i of a round key.
- **Key signature**: the proof of possession of a round key (Section 4.1).
- **Share**: one value of the Shamir polynomials of a ballot. Trustee i gets the share with the number i.
- **Ring element**: a polynomial with d integer coefficients (Section 3).
- **Ciphertext**: one lattice encryption of the shares of one or more proposals. It has a shared part u and one part x_i for each trustee i.
- **Ballot**: the one message that a wallet makes for one vote in a round. It covers each proposal of the round (Section 8).
- **Ballot hash**: H over the encoding of a ballot, with the label of the ballot hash (Section 13.4).
- **Suite**: a named set of choices for a round: the hash, the encryption parameters, the proof system, the log version and the plugin (Section 15).
- **Round file**: the public file that fixes a round (document 3, Section 2).
- **Board**: the system that gives one ordered list of ballots to all parties. Document 3 specifies it on Zcash.
- **Final list**: the ordered list of the ballots of the certified logs, with the first valid ballot of each tag (document 3, Section 9).
- **Counted list**: the final list after each verifier checks it again (Section 10).
- **Slice**: a part of the counted list that a trustee decrypts in one step (Section 10).
- **Total**: the sum of the ciphertext parts of the ballots of one slice (Section 10).
- **Sum**: the decrypted totals of one trustee, with its decryption proof (Section 11).
- **Decryption proof**: the proof that a sum is the correct decryption of the totals (Section 11).
- **Result**: the total weight of each option of each proposal (Section 12).
- **Observer**: a party that stores, verifies and relays all public data of a round. Anyone can run one, with no permission.
- **Clerk**: an observer that the round file names, with the duty to write records on Zcash (document 3).
- **Verifier**: any party that does the checks of Sections 9, 10 and 12.

# Abstract

This document specifies a voting layer with a post-quantum encryption and a post-quantum vote proof. A voter makes one ballot for each round. The ballot covers each proposal of the round, and it holds two proofs. The authentication proof shows the right to vote and its weight. It outputs a tag, which allows one counted ballot for each right in a round, and a binding value, which hides the weight. The vote proof shows that the encrypted vote uses the weight in the binding value. The wallet shares its vote between N trustees with Shamir secret sharing, and it encrypts the shares with a module lattice encryption. The ciphertexts add. After the close, any party adds the ciphertexts of the counted ballots. Each trustee decrypts its totals with its own key and publishes its sum with a decryption proof. Any party combines T proven sums and gets the result. No trustee opens a single ballot, and the trustees send no message to each other. This document also fixes the encodings and the suites that all six documents use.

# Motivation

The present coinholder polling protocol [^voting-circuits] works in this way:

- A voter splits the weight of its vote into 16 amounts. It encrypts each amount with ElGamal on an elliptic curve, under the election key of the round. Helper servers deliver the amounts in separate messages.
- The election key is made for each round by a joint distributed key generation. Each key holder must contribute and acknowledge on the vote chain. What lives longer is the registered key of each key holder, to which the shares are encrypted.
- After the close, each key holder publishes a partial decryption with a Chaum-Pedersen proof of equal discrete logarithms. The vote chain verifies each proof. So the protocol proves the correct decryption.
- A holder of the complete election key, or a threshold of key holders, can decrypt a single vote.

It has these gaps:

- The encryption, the key generation and the proofs are classical. An attacker that records a ciphertext today can open it later with a quantum computer.
- One opened amount shows a weight tier and the option.
- The weight is secret only while no party groups the 16 amounts. A helper server can get several amounts from one network address.
- An amount that is not delivered is weight that is not counted.
- The key generation needs every key holder in a joint protocol before each round.

This design has four goals:

1. **Post-quantum.** The encryption, the vote proof, the decryption proof and the signatures of the board are post-quantum.
2. **Private.** No party sees the choice or the weight of a ballot, below a threshold of trustees.
3. **Decentralized and censorship resistant.** No single party decides which ballots count. Zcash orders the data, and a majority of named clerks keeps it available (document 3).
4. **Modular.** The proof of the right to vote is a plugin. A round can take its voters from a different source with the same voting layer.

This document keeps the count of the present protocol: add the ciphertexts, then decrypt the total. It changes four things. The encryption is a module lattice encryption. Each trustee makes its own key alone, and a Shamir sharing by the voter replaces the joint key. The proof of the right to vote is a plugin. And the voter makes one ballot, with no registration step before it.

# Requirements

- No party sees the choice or the weight of a ballot. This holds against the public and against fewer than T trustees.
- No party sees which proposals a voter skipped.
- The encryption, the vote proof and the decryption proof are post-quantum. Each hash value that this document defines uses a hash that is not algebraic.
- Any party can check the validity of a ballot with public data only.
- The result is correct if all trustees are dishonest.
- The work of the wallet does not depend on the weight.
- The voting layer reads only the tag and the binding value from the authentication plugin. The vote proof is the same for each plugin.
- A voter makes one ballot in one step. It waits for no step between the proof of its right to vote and its vote.
- Each value that crosses between two parties has one canonical byte encoding (Section 13).

# Non-requirements

- Secrecy against T trustees that collude.
- Protection against vote buying. A voter can show its secret values.
- A change of a ballot. The first valid ballot with a tag counts.
- A post-quantum authentication proof. Each plugin states which of its parts are post-quantum.
- The internals of the proof system. Section 14 names it, and Sections 7, 11 and 14 give the statements and the properties that it must have.

# Specification

## 1. Parameters

| Name | Meaning | Value |
|---|---|---|
| N | Number of trustees | From the round file, 1 ≤ N ≤ 64 |
| f | Largest number of dishonest or absent trustees | From the round file |
| T | Threshold | N − f |
| D_a | Number of options of proposal a | 2 to 8 |
| W_max | Largest possible sum of all weights of a round | From the plugin (document 5: 168,000,000) |
| m, p_1 … p_m | Number of share moduli, and the moduli | Open parameter P2: m = 2, p_1 = 16,381, p_2 = 16,369 |
| ENC | Parameter set of the encryption | Open parameter P1, see below |
| H | One hash function with a label for each use | Open parameter P5: SHA3-256 (Section 13.2) |
| PS | Proof system | A fork of Hinoki (open parameter P9). Section 14 gives its properties. |

The product p_1 · … · p_m MUST be larger than W_max. Each p_j MUST be a prime larger than N. Each p_j MUST divide q. With N = 3f + 1, T is 2f + 1.

ENC has these values. Each value is the value of the experiment [^exp-voting], and each is to be confirmed by a cryptographic review.

| Name | Meaning | Proposed value (open parameter) |
|---|---|---|
| d | Degree of the ring | 256 (P1) |
| k | Rank of the module | 8 (P1) |
| q | Modulus | p_1 · p_2 · 2^20 = 281,165,786,251,264, below 2^48 (P1) |
| B | Bound of a small coefficient | 1 (P1) |
| χ | Distribution of each small coefficient | Uniform in {−1, 0, 1} (P3) |
| M_S | Largest number of ballots in one slice | 2^20 (P1) |
| Δ_j | Scale factor of modulus j, q / p_j | Δ_1 = 17,164,140,544, Δ_2 = 17,176,723,456 |
| E | Bound of the decryption noise of one slice, M_S · (2·k·d·B² + B) | 4,296,015,872 (P4) |

ENC MUST give E < Δ_j / 2 for each j. The proposed values give this with a margin of 2. The dimension k·d is 2,048.

## 2. Round configuration

This document adds the fields below to the round file. Document 3, Section 2.5 gives the encoding of the round file with all fields. Documents 3 and 5 add more fields.

- `config_id`: H over the encoding of the static file (document 3, Section 2.5).
- `round_id`: H over the encoding of the round file. The round file is the static file with the N trustee blocks.
- `vote_protocol`: the name of the suite of the round (Section 15).
- `proposals`: for each proposal, its identifier and D. The order of this list fixes the layout of the ciphertexts (Section 3).
- `open_height`, `close_height`: Zcash block heights.
- `trustees`: for each trustee, its number i and its domain name (document 3, Section 2.1).
- `n`, `f`: the values N and f.
- `auth_plugin`: the identifier of the authentication plugin and its parameters.
- `w_max`: the value W_max.
- `circuit_keys`: the digest of each verifying key of the suite (Section 15).

A wallet MUST refuse a round file with a `vote_protocol` suite or an `auth_plugin` identifier that it does not implement (Section 15). This is also the rule of the Vote Configuration Format [^vote-config].

## 3. The ring, the encoding and the layout

- R is the ring of integer polynomials modulo X^d + 1. R_q is R with coefficients modulo q. A ring element has d coefficients, from the coefficient of X^0 to the coefficient of X^(d−1).
- A ring element is small if each coefficient is in the range −B to B.
- A is a matrix of k × k elements of R_q. Section 13.3 derives it from `config_id`.
- For a proposal a with D_a options, the message for one trustee has L_a = m·D_a numbers. These numbers are the block of proposal a. Take the share modulus j (1 to m) and the option o (1 to D_a). Their number has the place (j − 1)·D_a + (o − 1) in the block.
- The scale factor of modulus j is Δ_j = q / p_j.

**The layout.** The layout gives, for each proposal, its ciphertext and the index of the first number of its block. It follows from `proposals` alone:

1. Start with ciphertext 0 and offset 0.
2. Take the proposals in the order of `proposals`. If offset + L_a > d, start the next ciphertext with offset 0.
3. Give proposal a the current ciphertext and offset. Then add L_a to the offset.

The length L_c of ciphertext c is the last offset of that ciphertext. The number of ciphertexts n_ct is one more than the index of the last ciphertext. All ballots of a round use this layout, because the count adds the ciphertexts number by number.

**The encoding of a message.** For one ciphertext, Encode(μ) is a ring element. Its coefficient at the index of the number μ_{a,j,o} is Δ_j·μ_{a,j,o}. Its other coefficients are 0. Each μ_{a,j,o} is in the range 0 to p_j − 1.

The sum of two encoded messages is the encoding of the sum of the messages, where each number is added modulo its p_j. This holds because p_j divides q.

With the proposed ENC (m = 2, D = 8), one block has 16 numbers. So one ciphertext carries 16 proposals of 8 options.

## 4. Trustee round key

For each round, each trustee makes a new round key alone. No trustee sends a message to another trustee, and there is no distributed key generation.

1. Trustee i selects a secret vector s_i and an error vector e_i. Each has k small ring elements with the distribution χ.
2. Its public key is t_i = A·s_i + e_i, a vector of k elements of R_q. Its decryption key is s_i.
3. It makes a key signature (Section 4.1).

The key set of a round is the list of the N pairs (t_i, key signature), in the order of i. It is in the round file. `key_set_hash` is H over the encoding of Section 13.5, with the label of the key set.

- A wallet MUST accept the round file by the rule of document 3, Section 2.3, before it makes a ballot.
- An observer MUST verify each of the N key signatures.
- A wallet MUST NOT make a ballot if one trustee has no valid round key.

### 4.1 The key signature

The key signature is a proof of possession. Only a party that knows small s_i and e_i with t_i = A·s_i + e_i can make it.

- Message: `config_id` (32 bytes), then i as u16.
- Public key: t_i, with the matrix A of the round.
- Secret key: s_i and e_i.
- The signature scheme is the construction of ML-DSA [^fips204] (Fiat-Shamir with aborts) on the ring and the modulus of this document. It does not use PS. Its parameters and its encoding are open parameter P8. The experiment used a stand-in of 2,420 bytes.
- The suite fixes the length of a key signature. A key signature of another length is invalid.

## 5. The authentication plugin and the binding value

### 5.1 The binding value

    c = H_c(w, secret) = H("ZPQ_binding_____", w as u64 || secret)

- `w` is the weight, an integer from 1 to W_max, encoded as u64 (Section 13.1).
- `secret` is 32 random bytes. The wallet MUST select a new `secret` for each ballot.

These properties follow:

- `secret` is random, so c hides w.
- `secret` is new for each ballot, so the c values of two rounds have no link.
- H is collision resistant, so c opens to one w only.

The authentication proof outputs c. The vote proof has c as a public input. Each of the two proofs shows that its prover knows w and `secret` with c = H_c(w, secret). Only the wallet that made the ballot knows `secret`. There is no delegation to a different party.

### 5.2 The interface of a plugin

A plugin specifies:

1. The statement of its proof. Its public outputs include the tag and c. Its other public inputs are values of the round file or data that the plugin adds to the ballot.
2. The encoding of its part of the ballot, the field `plugin_part` (Section 13.4). The suite fixes the length of that field.
3. The rule of its tag: a tag is a fixed function of a secret of the right and of `round_id`.
4. Its parameters, which the round file carries, and the value W_max.
5. The label of its tag (Section 13.2).
6. The checks that a verifier does on `plugin_part`, in order.

The voting layer reads only the tag and c from a plugin.

A plugin MUST meet these requirements:

- R1. One right to vote gives at most one tag in a round. The weight in c is the correct weight of that right.
- R2. A party without the secret of the right cannot link the public values of two rounds.
- R3. A party without the secret of the right cannot link a public value of a ballot to the right.
- R4. The part of the plugin in a ballot holds no value that is the same in two rounds. The parameters of the round file are the exception.
- R5. c hides the weight. No other public value of the plugin shows the weight.
- R6. The plugin states which of its proofs and keys are post-quantum.
- R7. The size of `plugin_part` is fixed by the suite. It shows nothing about the right, for example the number of notes.

A tag MUST be a fixed function of a secret of the right and of `round_id`. It MUST NOT contain a free random value. These two rules are necessary for R1 to R3. The authentication proof MUST compute the tag and c from one witness. So the weight in c is the weight of the right that gives the tag.

## 6. Ballot construction

A wallet with a right to vote of weight w makes one ballot for the round. For each proposal a, the voter selects one option o*_a, with 1 ≤ o*_a ≤ D_a, or it abstains. The wallet does these steps:

1. It selects `secret`, 32 new random bytes, and it computes c = H_c(w, secret) (Section 5.1).
2. It makes the authentication proof by the rules of the plugin. The outputs of the authentication proof are the tag and c.
3. For each proposal a, each share modulus j and each option o, it selects a polynomial F_{a,j,o} over the field with p_j elements. Its degree is at most T − 1. The constant term is w mod p_j if the voter selected o on proposal a. In all other cases it is 0. So each constant term of an abstained proposal is 0. The other coefficients are uniformly random in 0 to p_j − 1.
4. The share of trustee i is the list μ_i of the numbers F_{a,j,o}(i) mod p_j, in the layout of Section 3.
5. For each ciphertext, it selects two vectors r and e_1, each of k small ring elements. It also selects one small ring element e_{2,i} for each trustee. Each coefficient has the distribution χ.
6. It computes the shared part u = Aᵀ·r + e_1, a vector of k elements of R_q.
7. For each trustee i, it computes v_i = t_iᵀ·r + e_{2,i} + Encode(μ_i). The part x_i of the ballot is the list of the first L_c coefficients of v_i.
8. It makes the vote proof of Section 7.
9. It encodes the ballot (Section 13.4). The plugin part is completed last if the plugin signs the ballot (document 5, Section 8).

The wallet MUST draw each random value of steps 1, 3 and 5 from a cryptographically secure source, new for each ballot.

Steps 5 to 7 make one ciphertext. A ballot with more than one ciphertext does these steps for each ciphertext of the layout, with new random values. Each rule of Sections 7 to 12 applies to each ciphertext of a ballot.

The encryption of an abstained proposal has the same form as the encryption of a vote. So the ballot does not show which proposals the voter skipped.

If a step fails, the wallet makes no ballot. It shows the voter which step failed, with a typed error: the round file is not accepted, a round key is missing, the plugin has no witness, or the proof failed.

## 7. The vote statement

Public inputs: `round_id`, `key_set_hash`, c, and for each ciphertext u and x_1 … x_N. Section 13.6 gives their encoding.

The prover shows that it knows these values:

- w and `secret`;
- a choice for each proposal a: an option o*_a or "abstain";
- the polynomials F_{a,j,o};
- the keys t_1 … t_N with their key signatures;
- for each ciphertext: r, e_1 and the first L_c coefficients of each e_{2,i}.

These values meet all of these conditions:

1. c = H_c(w, secret), and 1 ≤ w ≤ W_max.
2. `key_set_hash` is the hash of Section 13.5 over the keys and key signatures that the prover uses.
3. For each proposal a with the choice of an option: o*_a is in the range 1 to D_a. For each j, the constant term of F_{a,j,o*_a} is w mod p_j, and the constant term of each other F_{a,j,o} is 0.
4. For each proposal a with the choice "abstain": the constant term of each F_{a,j,o} is 0.
5. Each F_{a,j,o} has a degree of at most T − 1. For i = 1 to N, μ_i holds the values F_{a,j,o}(i) mod p_j in the layout of Section 3.
6. For each ciphertext: r, e_1 and the used coefficients of each e_{2,i} are small. u = Aᵀ·r + e_1 in R_q. For each i, x_i holds the first L_c coefficients of t_iᵀ·r + e_{2,i} + Encode(μ_i) in R_q.

The matrix A is the matrix of the round (Section 13.3). The vote statement does not read the tag, and it does not depend on the plugin.

Informative note. Condition 6 contains products of ring elements. The experiment proves each product as an identity of integer polynomials at one point z [^exp-voting]. The point is a hash, with the label `ZPQ_vote_point__`, of the public inputs and of every coefficient of the identities. This document does not fix the method.

## 8. Ballot format

| Field | Content | Size with the proposed ENC, N = 4, one proposal of 8 options |
|---|---|---|
| `version` | The version of the ballot encoding: 1 | 1 byte |
| `round_id` | The round | 32 bytes |
| `tag` | The tag that the authentication proof outputs | 32 bytes |
| `c` | The binding value | 32 bytes |
| `plugin_part` | The authentication proof and the other public data of the plugin, in the encoding of the plugin | 4 bytes of length, then a fixed length of the suite. Measured about 113.7 kB (document 5, Section 8) |
| `u` | For each ciphertext, k ring elements | 12,288 bytes for each ciphertext |
| `x` | For each ciphertext, N lists of L_c numbers modulo q | 6·L_c bytes for each trustee: 384 bytes for N = 4 |
| `vote_proof` | The vote proof | 4 bytes of length, then a fixed length of the suite. Measured about 87.4 kB |

The measured ballot is 213,789 bytes for one note, N = 4 and one proposal [^exp-voting]. With N = 7 it is 215,343 bytes. The two proofs are 91% of a ballot. Each further proposal of 8 options adds 96 bytes for each trustee, while the proposals fit in one ciphertext. A proposal that needs a further ciphertext also adds 12,288 bytes for its part u.

A ballot has no signature of the voter, apart from the data of the plugin. Section 13.4 gives the byte encoding.

## 9. Validity of a ballot

A verifier checks a ballot in this order, and it stops at the first failure. Each failure has its own error type.

1. The encoding is canonical (Section 13.4), and its length is at most the largest ballot of document 6, Section 8. Failure: malformed ballot.
2. `round_id` is the round. Failure: wrong round.
3. The number of ciphertexts and the length of each part follow the layout of the round. Each coefficient of u and x is below q. Failure: malformed ballot.
4. The plugin part is valid by the rule of the plugin of the round (document 5, Section 5.6). The rule uses the tag and the c of the ballot. Failure: invalid authentication proof.
5. The vote proof verifies with the c of the ballot, the `key_set_hash` of the round, and the parts u and x of each ciphertext. Failure: invalid vote proof.

The validity of a ballot depends only on public data. No trustee takes part in it. It does not depend on the other ballots: the rule of the tag is a rule of the final list (document 3, Section 9).

## 10. The counted list and the totals

The board gives the final list of the ballots of a round (document 3, Section 9). The counted list is made from that list, in its order:

1. Take each valid ballot.
2. If a ballot has the tag of an earlier valid ballot in the list, leave it out.

The final list of document 3 already follows these two rules. Each verifier applies them again. If the result differs from the final list, the verifier reports the board as faulty and uses its own counted list.

Each ballot covers each proposal. So one counted list serves all proposals.

The counted list is cut into slices. Slice b holds the ballots with the positions b·M_S to (b + 1)·M_S − 1, from position 0.

For slice b, trustee i and each ciphertext, the total is the pair (U_b, X_{b,i}):

- U_b is the sum of the parts u of the ballots of the slice, in R_q.
- X_{b,i} is the sum of the parts x_i of the ballots of the slice, number by number, modulo q.

Any party can compute each total.

## 11. The sum of a trustee

When the final list is fixed (document 3, Section 9), trustee i does these steps for each ciphertext:

1. It computes the counted list and each total itself, from ballots that it verified.
2. For each slice b, it computes y = X_{b,i} − (s_iᵀ·U_b), for the first L_c coefficients, modulo q.
3. For each index with the share modulus j, it reads the number S_{b,i} that is nearest to y / Δ_j, modulo p_j. The difference y − Δ_j·S_{b,i}, taken in the range −q/2 to q/2, is the noise.
4. Its sum S_i is the list of L_c numbers: for each index, the sum of S_{b,i} over all slices, modulo p_j.
5. It makes a decryption proof and publishes S_i with it (document 4, Section 7).

**The decryption statement.** Public inputs: `round_id`, the final list hash (Section 13.8), i, t_i, each total (U_b, X_{b,i}) and S_i. Section 13.7 gives their encoding. The prover shows that it knows small s_i and e_i, and for each slice the numbers S_{b,i}, such that:

1. t_i = A·s_i + e_i.
2. For each slice and each index, X_{b,i} − (s_iᵀ·U_b) = Δ_j·S_{b,i} + noise modulo q. S_{b,i} is in the range 0 to p_j − 1, and the noise is in the range −E to E.
3. For each index, S_i is the sum of S_{b,i} over all slices, modulo p_j.

The final list hash in the public inputs binds the sum to one list. A verifier computes the totals from that list.

- A trustee MUST compute the totals itself. It MUST NOT decrypt a value that a different party gives it.
- A trustee MUST NOT decrypt a single ballot.
- A trustee MUST NOT publish a number S_{b,i} of one slice, if the list has more than one slice.
- A trustee MUST NOT do step 2 before the final list is fixed on the board.
- A trustee MUST decrypt the totals of one final list only in a round. Two lists that differ by one ballot would show that ballot. Document 4, Section 4 gives the rule that enforces this.

A valid sum is unique for one final list. Each total has a noise below Δ_j / 2, so the nearest number is unique. So a trustee cannot show two different valid sums for one list.

## 12. The result

For each proposal a, a verifier does these steps:

1. It computes the counted list and each total (Section 10).
2. It verifies each decryption proof against its own totals and its own final list hash. A sum with an invalid proof is ignored.
3. It takes the T valid sums of the T smallest trustee numbers.
4. For each share modulus j and each option o of proposal a, it interpolates the T numbers at x = 0, modulo p_j. The result is the total weight of the option modulo p_j.
5. For each option, it joins the m results with the Chinese remainder theorem. The result is the total weight of the option, an integer below p_1 · … · p_m.

Each set of T valid sums gives the same result. Two verifiers with the same public data get the same result. If fewer than T valid sums exist, there is no result, and the verifier says so.

## 13. Encodings

### 13.1 Conventions

Each document of this set uses these rules for each value that crosses between two parties.

- An integer is unsigned, with a fixed width, and little-endian: u8, u16, u32 or u64. No signed integer is encoded.
- A byte string of variable length is a u32 length, then the bytes. A list is a u32 count, then the elements in order.
- A text is a u16 length, then UTF-8 bytes. A name of a suite, a plugin or a command is ASCII.
- A hash value has 32 bytes.
- A coefficient modulo q has 6 bytes (48 bits). Its value MUST be below q.
- A number modulo p_j is a u16. Its value MUST be below p_j.
- A ring element is its d coefficients, from the coefficient of X^0. A vector of ring elements is its elements in order.
- A padded field has a fixed length. It holds a u32 true length, then the bytes, then zero bytes up to the fixed length. A proof field is a padded field.
- An encoding is canonical. A decoder MUST refuse trailing bytes, a value out of its range, and padding that is not zero. So one value has one encoding.
- A hexadecimal text is lowercase, with no prefix.

### 13.2 The hash and its labels

In the suite `zpq-1` (Section 15):

- H(label, m) = SHA3-256(label || m) [^fips202]. The label has 16 ASCII bytes.
- An extendable output with a label is SHAKE256(label || m) [^fips202].

The choice of SHA3-256 is open parameter P5. It is the hash of the experiment, which proves it efficiently in its circuits [^exp-voting]. The labels are open parameter P6. They are provisional.

| Use | Label | Document |
|---|---|---|
| Binding value, H_c | `ZPQ_binding_____` | 1, Section 5.1 |
| Ballot hash | `ZPQ_ballot______` | 1, Section 13.4 |
| Key set | `ZPQ_key_set_____` | 1, Section 13.5 |
| Matrix A (extendable output) | `ZPQ_matrix_A____` | 1, Section 13.3 |
| Final list hash | `ZPQ_final_list__` | 1, Section 13.8 |
| Point of the product check (informative) | `ZPQ_vote_point__` | 1, Section 7 |
| `config_id` | `ZPQ_config______` | 3, Section 2.5 |
| `round_id` | `ZPQ_round_______` | 3, Section 2.5 |
| Leaf of a batch tree | `ZPQ_leaf________` | 2, Section 2.1 |
| Node of a batch tree | `ZPQ_node________` | 2, Section 2.1 |
| Batch root | `ZPQ_batch_root__` | 2, Section 2.1 |
| Tag of the coinholder plugin, H_tag | `ZPQ_reg_tag_____` | 5 |
| Key commitment | `ZPQ_key_commit__` | 5 |
| State of a step | `ZPQ_line_state__` | 5 |
| Message of the spend authorization | `ZPQ_auth_sighash` | 5 |
| Leaf of the nullifier gap tree | `ZPQ_nf_gap______` | 5 |
| Node of the nullifier gap tree | `ZPQ_nf_node_____` | 5 |

A plugin or a later document adds a label to this table. Two uses MUST NOT have the same label.

### 13.3 The matrix A

For each row a and column b (0 to k − 1), the element A[a][b] is derived in this way:

1. Let X be the extendable output of SHAKE256 with the label `ZPQ_matrix_A____` over `config_id` || a as u8 || b as u8.
2. Read X in pieces of 6 bytes. Read each piece as a 48-bit integer. If it is below q, it is the next coefficient. Else, skip it.
3. Stop when d coefficients are read, from the coefficient of X^0.

This derivation is open parameter P7, to be confirmed by a cryptographic review. With q close to 2^48, a piece is accepted with a probability of about 0.9989.

### 13.4 The ballot

| Field | Encoding |
|---|---|
| `version` | u8, value 1 |
| `round_id` | 32 bytes |
| `tag` | 32 bytes |
| `c` | 32 bytes |
| `plugin_part` | u32 length, then the bytes. The length MUST be the length that the suite fixes for the plugin. |
| for each ciphertext, in the order of the layout | `u`: k ring elements of 6-byte coefficients (k·d·6 bytes). Then `x`: for i = 1 to N, L_c coefficients of 6 bytes. |
| `vote_proof` | A padded field of the fixed length of the suite (Section 13.1) |

The number of ciphertexts and each L_c follow from the layout. They are not encoded.

The ballot hash is H(`ZPQ_ballot______`, the full encoding of the ballot). It covers the padding.

### 13.5 The key set

`key_set_hash` = H(`ZPQ_key_set_____`, for i = 1 to N in order: t_i as k ring elements of 6-byte coefficients, then the key signature of trustee i in its fixed length).

### 13.6 Public inputs of the vote proof

The public input of the vote statement is this byte string: `round_id`, `key_set_hash`, c, then for each ciphertext the encoding of u and of x_1 to x_N as in Section 13.4. PS MUST bind each byte of it.

### 13.7 Public inputs of the decryption proof

The public input of the decryption statement is this byte string:

1. `round_id` (32 bytes) and the final list hash (32 bytes).
2. i as u16, then t_i (k·d·6 bytes).
3. The number of slices as u32.
4. For each slice b and each ciphertext: U_b (k·d·6 bytes), then X_{b,i} (L_c·6 bytes).
5. For each ciphertext: S_i as L_c numbers u16.

### 13.8 The final list hash

Let m be the number of ballots of the final list as u32, then their ballot hashes in the order of the list. The final list hash is H(`ZPQ_final_list__`, m).

## 14. Requirements on the proof system

PS is a fork of Hinoki [^hinoki-fork]. Hinoki is a prover for halo2 that uses hashes only [^hinoki]. The fork proves circuits with many hashes, and recursion, at a much lower cost. A suite names PS (Section 15). PS MUST have these properties for each statement of this set (Sections 7 and 11, and the statements of the plugin):

- **Zero knowledge.** A proof shows nothing about the private inputs beyond the truth of the statement.
- **Knowledge soundness.** A prover that makes a valid proof knows private inputs that meet each condition.
- **Non-malleability with respect to the public inputs.** A party that sees a proof cannot make a valid proof for different public inputs without the private inputs. It also cannot make a second valid proof for the same public inputs.
- **Post-quantum security.** Soundness and zero knowledge hold against a quantum attacker. A proof system whose security rests only on hashes meets this.
- **A fixed proof size** for each statement and each round. The plugin of document 5 also needs recursion with a fixed proof size (document 5, Section 5.7).

These numbers come from the experimental hash-based prover [^exp-voting]. They are information, not requirements. The vote proof for N = 4 is about 87.4 kB. It proves in about 0.42 s on one thread of a laptop, and it verifies in about 50 ms. The authentication proof of document 5 is about 113.7 kB with its data. It proves in about 3.6 s for one note on six threads.

## 15. Suites

A suite is a named set of choices for a round. The field `vote_protocol` holds its name. This section replaces document 3, Section 3 of earlier drafts.

- One round uses one suite. The round file names it.
- A suite fixes these parts:
  - the hash H, its extendable output and its labels (Section 13.2);
  - ENC, the share moduli and the distribution χ (Section 1);
  - the derivation of A (Section 13.3);
  - the key signature scheme and its length (Section 4.1);
  - the proof system PS, and the fixed lengths of `plugin_part` and `vote_proof`;
  - the version of the log layer (document 2, Section 6);
  - the authentication plugin, by its identifier (document 5 for `coinholder-1`);
  - the version of the network protocol (document 6, Section 4).
- The round file holds the digest of each verifying key in `circuit_keys`: a list of pairs (name as text, digest of 32 bytes). The names in `zpq-1` are `vote`, `decrypt`, `auth-step` and `auth-closing`. PS defines the bytes of a verifying key, and the digest is H over these bytes. Open parameter P9.
- A wallet, an observer and a trustee MUST use only verifying keys with these digests.
- A wallet, an observer and a trustee MUST refuse a round file with a suite or a plugin that they do not implement. Failure: unknown suite, or unknown plugin.
- No part of a suite is negotiated inside a round.
- A suite name is ASCII, at most 32 bytes. The first suite is `zpq-1`.
- To add a suite, a document specifies each part of the list above under a new name. A change of any part needs a new name. The meaning of a suite name never changes. A new suite starts in a later round.

| Part | Suite `zpq-1` (proposal) |
|---|---|
| H | SHA3-256 with a 16-byte label (P5) |
| ENC | Section 1 (P1 to P4) |
| A | Section 13.3 (P7) |
| Key signature | Open (P8) |
| PS | A fork of Hinoki (P9). Lengths of `plugin_part` and `vote_proof`: P26 |
| Log version | 1 (document 2) |
| Plugin | `coinholder-1` (document 5) |

# Conformance by role

| Role | Sections that it implements |
|---|---|
| Wallet | 2, 3, 4 (checks of the round file), 5.1, 6, 7 (prover), 8, 13, 15, and the prover of its plugin |
| Trustee | 2, 3, 4 (key and key signature), 9, 10, 11 (prover), 13, 15 |
| Observer (a clerk also) | 2, 3, 4 (verification of each key signature), 5, 9, 10, 12, 13, 15 |
| Verifier of a result | 9, 10, 12, 13, 15 |
| Author of a plugin | 5, 13.2 (its labels), 14, 15 |

- A wallet MUST make each ballot by Section 6 and encode it by Section 13.4. It MUST NOT make two ballots with one right in a round.
- An observer MUST check each ballot by Section 9 before it stores or relays it.
- A trustee MUST follow each MUST of Section 11.
- A verifier of a result MUST compute its own counted list and totals. It MUST NOT use a total that a different party gives it.

# Test vectors

An implementation needs these vectors. The values are to be produced with a reference implementation. None is given here.

1. H and SHAKE256 with each label of Section 13.2, for an empty message and for a message of 200 bytes.
2. H_c for w = 1, w = W_max and three values of `secret`.
3. The matrix A for two values of `config_id`.
4. The layout of Section 3 for these lists of D: (8), (2, 8, 8), (8 × 16), (8 × 17).
5. A round key from a fixed seed: s_i, e_i, t_i and its encoding.
6. One ballot from fixed random values, with N = 4 and N = 7, for a vote and for an abstention: every intermediate value (F_{a,j,o}, μ_i, r, e_1, e_{2,i}, u, x_i), the encoding and the ballot hash.
7. Non-canonical ballots that a decoder MUST refuse: a coefficient equal to q, a trailing byte, padding that is not zero, a wrong number of ciphertexts.
8. The totals of a list of 3 ballots and of a list of 2 slices with a small M_S; each trustee's y, noise and S_i.
9. The result from T sums, with the interpolation and the Chinese remainder step.
10. `key_set_hash` and the final list hash for fixed inputs.

# Rationale

- **A plugin for the right to vote.** The voting layer does not depend on Zcash notes. A later round can use a different source of voters. A post-quantum note proof can replace the present one. The ballot and the count do not change. The vote proof reads only c, so the vote circuit is the same for each plugin.
- **One ballot in one step.** An earlier draft had a registration message, a voter tree of credentials and an anchor in each ballot. The voter waited until its registration was on the board, and the board needed rules for the tree. In this draft, the authentication proof is part of the ballot. The voter waits for nothing, and the board orders ballots only.
- **Two proofs bound by c.** A party that copies the authentication proof of a different voter must open c to make a vote proof. Only the true voter knows `secret`. Inside the authentication proof, the tag and c come from the same witness. So a valid ballot puts the weight of one right on the vote of the holder of that right.
- **One ballot for all proposals.** One tag gives one counted ballot in a round, so one ballot covers each proposal. An abstained proposal holds an encryption of zero. It has the same form as a vote, so no party sees which proposals a voter skipped.
- **A new secret for each ballot.** c hides w, and the c values of two rounds have no link. A wallet keeps no secret of this document between rounds.
- **Shamir shares and one key for each trustee.** One joint lattice key needs a distributed key generation and a joint decryption with extra noise. With one key for each trustee, each trustee makes its key alone and decrypts alone.
- **The ciphertext is the commitment.** The vote proof limits the noise, so one ciphertext and one round key fit one share. The ciphertexts add, so the proof of a trustee is one decryption for each slice.
- **The encryption inside the proof.** With an encryption outside the proof, a trustee must check its share and complain. A complaint round adds messages and rules. With the encryption inside the proof, the validity of a ballot is one public check.
- **Module LWE in place of ML-KEM or plain LWE.** The hash steps of ML-KEM protect against chosen ciphertexts. Here the proof gives that protection. A larger modulus than that of ML-KEM is necessary, because the noise of a slice adds. With ring elements, a proof checks a product at one random point, in a time that is linear in the dimension.
- **The modulus q = p_1·p_2·2^20.** Each p_j divides q, so the encoding adds correctly. The factor 2^20 gives room for the noise of a slice of 2^20 ballots. The check at one point needs no NTT, so q needs no special form.
- **Slices.** The modulus has room for one slice. A trustee proves the decryption of each slice in one proof and publishes only the full sum. So the number of ballots has no limit.
- **A proof for each sum.** A signed sum shows who published it and nothing about its correctness. With a proof, the threshold can be N − f, and f trustees can be absent.
- **The final list hash in the decryption statement.** It binds a sum to one list. Two sums of one trustee for two lists are then public evidence that the trustee broke the rule of Section 11.
- **One hash H with a label for each use.** One hash for all uses keeps the implementations small. SHA3-256 is the hash that the experiment proves at a low cost. An algebraic hash is excluded for each value that this document defines.
- **Encodings in this document.** Six documents need the same integers, lengths and hashes. One set of rules in one place avoids two encodings of one value.
- **The statements do not depend on the proof system.** This document fixes the statements, which are the content of the circuits. The proof system, a fork of Hinoki, changes the sizes, the times and possibly H. Another proof system that meets Section 14 can replace it, and the voting layer does not change.

# Security and privacy considerations

- **Trust assumption.** T trustees together can decrypt the shares of a single ballot and read its choice and its weight. This is also true of a threshold of key holders in the present protocol. They cannot learn the voter from the ballot, because a ballot has no name.
- **Classical parts.** Each plugin states its classical parts (R6). The authentication proof of document 5 is classical. A quantum attacker that forges it gets a tag and a c with a false weight. It cannot read a vote.
- **A copied authentication proof.** A party that copies the plugin part of a ballot cannot make a vote proof for it. It does not know `secret`. It can copy the full ballot. A copy of a full ballot is the same ballot, with the same ballot hash.
- **Abstentions.** No party sees which proposals a voter skipped. The result gives the total weight of each option. It does not give the weight that abstained on a proposal.
- **Noise.** A voter can select the worst randomness in the allowed range. So the condition on E in Section 1 uses the worst case. If it does not hold, a set of valid ballots can give a total that does not decrypt.
- **A trustee as a decryption service.** A trustee that decrypts a value from a different party can be used to open one ballot. The rules of Section 11 forbid it.
- **Key signature.** One randomness r serves all trustees. Without the key signature, one trustee can build its key as a combination of T − 1 other round keys. The same combination of the ciphertexts then cancels the mask, and that trustee reads the vote of each ballot alone. The key signature prevents this, because that trustee knows no small s_i for such a key.
- **Deletion.** The secrecy of a ballot after the round needs that each trustee deletes its decryption key (document 4, Section 5).
- **Zero knowledge.** The vote proof and the decryption proof hold secret data. The noise of a total gives information on the key. A proof system with no zero-knowledge mode MUST NOT be used.
- **Structure of the lattice.** The encryption depends on module LWE, the assumption of ML-KEM. The composite modulus with a factor 2^20 is unusual. A cryptographer must confirm that it does not weaken the assumption (open issue 1).

# Open issues

1. The parameter set ENC (P1 to P4): d = 256, k = 8, q = p_1·p_2·2^20, B = 1, χ uniform in {−1, 0, 1}, M_S = 2^20. Proposed because the experiment proves and decrypts with them. Open because they need a lattice security estimate and a cryptographic review.
2. The share moduli (P2): p_1 = 16,381 and p_2 = 16,369, the two largest primes below 2^14. Their product 268,140,589 is above W_max. Open for the same review.
3. The hash H (P5): SHA3-256. Open until PS is selected, because the cost of H depends on PS.
4. The labels (P6). Provisional.
5. The derivation of A (P7). Proposed by rejection sampling from SHAKE256. Open for review.
6. The key signature (P8): its parameters for this ring and this modulus, its encoding and its length. It needs a written argument that it stops the attack of the combined key. It also needs a check that one key can sign one time and then decrypt.
7. The proof system PS (P9): a fork of Hinoki. It must meet Section 14. The digests of the verifying keys depend on it.
8. The fixed lengths of `plugin_part` and `vote_proof` (P26). The measured proofs move by about 1 kB with random query positions. A suite must fix the largest size from the layout of each key.
9. What happens when a trustee publishes no valid round key before `open_height`. This draft says that no wallet makes a ballot then, and document 3, Section 2.2 says that the round does not start.
10. The fallback design: a hash commitment for each share, a small encryption, and a sum proof that opens one hash for each ballot. It is the choice if the cost of the vote proof on a phone fails.
11. An optional split of a large weight into parts with standard values, so that T trustees that collude see no exact weight. One tag gives one counted ballot in a round, so the method is open.

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^vote-config]: Vote Configuration Format, pull request 1244 of the zcash/zips repository.
[^fips202]: FIPS 202, SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions: https://csrc.nist.gov/pubs/fips/202/final
[^fips204]: FIPS 204, Module-Lattice-Based Digital Signature Standard: https://csrc.nist.gov/pubs/fips/204/final
[^hinoki]: Hinoki, an opt-in prover backend for halo2: https://github.com/zcash/halo2/pull/1021.

[^hinoki-fork]: The fork of Hinoki, with a faster prover for circuits with many hashes and with recursion: https://github.com/nikkolasg/halo2/tree/hinoki-recursion-showcase. An overview is at https://hackmd.io/@nikkolasg/r14Qu4OxQe.

[^exp-voting]: "Hinoki: recursion, memory and proof size", chapter "The registration" and its vote proof and ballot measurements: https://hackmd.io/@nikkolasg/r14Qu4OxQe. It gives the measured sizes and times of this document.
