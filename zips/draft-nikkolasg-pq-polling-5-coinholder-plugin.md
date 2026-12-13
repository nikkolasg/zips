    ZIP: Unassigned
    Title: Post-Quantum Coinholder Polling: Coinholder Authentication Plugin
    Owners: nikkolasg (GitHub)
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-09
    License: MIT

Status of this text: third draft, written on 13 December 2026. The authentication proof is part of a ballot, and there is no registration step. One authentication proof covers any number of notes, with a recursion of fixed size. This text specifies what each proof proves. It does not select a proof system. It has no security proof. Parts of the circuits have experimental code, and Section 5.8 gives their measurements as information. A value that is not selected is an open parameter with a proposed value (Open issues). This is document 5 of 6:

1. Voting layer. The binding value, the plugin interface, the ballot, the proofs and the count.
2. A public log on Zcash. Hashes on Zcash, written by named parties, and how to read them.
3. Board: clerks, observers, the close and the final list. Where the ballots are and which ballots count.
4. Trustee operation. The rules for a key holder.
5. Coinholder authentication plugin (this document). The authentication proof with Zcash notes.
6. Network. The transport, the messages and the relay rules between wallets, observers, clerks and trustees.

Dependencies: documents 1, 3 and 6.

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

The terms below have the same definitions in all six documents. The README file of the set lists all shared terms.

- **Round**: one poll period with one round file, one set of proposals and one set of trustees.
- **Weight**: the voting power of a voter, as a number of units.
- **Unit**: the amount of zatoshis for one unit of weight (UNIT, Section 1).
- **Right to vote**: what a voter proves with an authentication proof. For this plugin, it is one set of Orchard keys and their notes at the snapshot.
- **Authentication plugin**: the part of the protocol that proves the right to vote and its weight. Document 1, Section 5.2 specifies its interface. The field names `auth_plugin` and `plugin_part` name it.
- **Authentication proof**: the proof of the authentication plugin in a ballot. For this plugin, it is the closing proof (Section 5.4).
- **Binding value** (c): the value c = H_c(w, secret) of document 1, Section 5.1. The authentication proof and the vote proof of a ballot have the same binding value.
- **Secret**: the 32 random bytes in the binding value. The wallet selects a new secret for each ballot.
- **Tag**: a public value of a ballot that the authentication proof outputs. One right to vote gives one tag in a round. For this plugin, the tag is H_tag(nk, round_id) (Section 3).
- **Ballot**: the one message that a wallet makes for one right to vote in a round. It covers each proposal of the round (document 1, Section 8).
- **Ballot hash**: H over the encoding of a ballot, with the label `ZPQ_ballot______` (document 1, Section 13.2).
- **Suite**: a named set of choices for a round: the hash, the encryption parameters, the proof system, the version of the log layer and the authentication plugin (document 1, Section 15).
- **Round file**: the public file that fixes a round (document 3, Section 2.1).
- **Clerk**: one of the named, fixed set of parties of a round that write records on Zcash. A clerk is an observer with the duty to write records.
- **Observer**: any party that stores, verifies and relays the public data of a round. It needs no permission.
- **Wallet**: the software of a voter. It makes the ballot and sends it to the network.
- **Final list**: the ordered list of the ballots of the certified logs, with the first valid ballot for each tag (document 3, Section 9).
- **Note**: an Orchard note of Zcash.
- **Snapshot**: the Zcash block at the height `snapshot_height`. The notes of a round are counted at that block.
- **Step**: one proof of the recursion. It proves one note and verifies the step before it (Section 5.2).
- **Line**: the ordered list of the steps of one wallet for one ballot.
- **State**: the record that a step starts from and ends with (Section 5.1). Only the wallet knows it.
- **Closing proof**: the last proof of a line. It verifies the last step and outputs the public values of the ballot (Section 5.4).
- **Accumulated claims**: data that a proof system can leave to the verifier of the closing proof, if it defers work (Section 5.5).
- **Plugin part**: the field `plugin_part` of a ballot (Section 2).

# Abstract

This document specifies the first authentication plugin of post-quantum coinholder polling. A wallet proves that it holds notes that were unspent at the snapshot. One authentication proof covers all the notes that the wallet counts, for any number of notes. The wallet makes one step proof for each note, and each step verifies the step before it. A closing proof verifies the last step and is the only proof that leaves the wallet. It outputs one tag for the keys and the binding value c, which holds the weight of the notes. Nothing in the ballot shows the number of notes. A signature under a randomized key of the spend authority shows that the voter can spend the notes.

# Motivation

Document 1 specifies a voting layer that reads only a tag and the binding value c from a plugin. This plugin gives a tag and c to the holders of Zcash notes.

The present protocol [^voting-circuits] proves the right to vote with a delegation circuit. That circuit checks Orchard notes against the note commitment tree and against a non-membership tree of nullifiers, both at a snapshot. Its output is a vote authority note. That note holds curve points and uses the Poseidon hash. The present protocol then encrypts the vote with ElGamal on an elliptic curve. The election key is made for each round by a joint distributed key generation on the vote chain. So the vote proof of today must do curve arithmetic.

This plugin keeps the note checks of the delegation circuit. It changes the output: one tag for the keys and the binding value c. The vote proof of document 1 reads only c, and c needs only the hash H. So the vote proof does no curve arithmetic, and it is the same for each plugin.

# Requirements

- The plugin meets the requirements R1 to R6 of document 1, Section 5.2.
- One set of keys makes one authentication proof, of a fixed size, for any number of notes.
- No public value and no size shows the number of notes.
- The tag and c use the hash H of the suite (document 1, Section 13.2).
- Only a party with the spend authority of the keys can make a valid plugin part.
- A change inside this plugin needs no change to documents 1 to 4 and 6.

# Non-requirements

- A post-quantum authentication proof. The keys of Orchard notes are classical. Section 5.7 states which parts are post-quantum.
- One ballot for a user with more than one set of keys. Each set of keys makes its own ballot.
- Notes of a pool other than Orchard (open issue 7).

# Specification

## 1. Parameters

| Name | Meaning | Value |
|---|---|---|
| Identifier | The value of `auth_plugin` in the round file | `coinholder-1` (open parameter P6) |
| UNIT | Zatoshis in one unit of weight | 12,500,000 (0.125 ZEC) |
| W_max | Largest possible sum of all weights | 168,000,000 (21 million ZEC divided by UNIT) |
| H_tag | H with the label `ZPQ_reg_tag_____` | Document 1, Section 13.2 |
| `auth_proof_size` | Fixed length of the proof field of the plugin part | Open parameter P26, proposed 120,000 bytes |
| Deferred data | The number and the fixed lengths of the accumulated claims | Fixed by the suite (Section 5.5) |

W_max = 168,000,000 is smaller than p_1·p_2 = 268,140,589 of the proposed share moduli (document 1, open parameter P2). So the sum of all weights of a round always decrypts.

The round file (document 3, Sections 2.1 and 2.5) carries these plugin parameters. The administrators write them in the static file:

- `snapshot_height`: u32, the Zcash height of the snapshot.
- `snapshot_block_hash`: 32 bytes, the hash of the Zcash block at that height.

The trustee blocks of the round file carry these plugin values. Each trustee computes them in the setup. No administrator supplies them.

- `nc_root`: 32 bytes. The root of the Orchard note commitment tree after the last Orchard action of the block at `snapshot_height`. This is the Orchard anchor of that block [^protocol].
- `nf_root`: 32 bytes. The root of the nullifier gap tree (Section 1.1) over all Orchard nullifiers in blocks at or below `snapshot_height`.

One height and one block hash give one value for each root. No party is trusted for these two values:

- A trustee MUST compute `nc_root` and `nf_root` from its own Zcash node in the setup. It MUST verify `snapshot_block_hash`. It MUST NOT confirm a round file with a different value. It MUST compute both again before it publishes a sum.
- An observer MUST do the same computation. It MUST refuse a round file with a different value.
- `snapshot_height` MUST be `snapshot_depth` blocks or more below the tip of Zcash when a trustee runs the setup. The proposal for `snapshot_depth` is 100 blocks (open parameter P17).
- A wallet takes the two roots from the round file that it accepted (document 3, Section 2.3). It needs no full set of nullifiers.

A result needs T sums. So for each result, one honest trustee or more computed the two roots itself.

### 1.1 The nullifier gap tree

The nullifier gap tree proves that a nullifier was not revealed at or below `snapshot_height`.

- Let s_1 < s_2 < … < s_m be the Orchard nullifiers in blocks at or below `snapshot_height`, as integers. Each nullifier is an element of the base field of Pallas, with the modulus p_P [^protocol].
- The gaps are [0, s_1 − 1], [s_i + 1, s_(i+1) − 1] for i from 1 to m − 1, and [s_m + 1, p_P − 1]. An empty gap is left out.
- A leaf is a gap (low, high). Leaf number j is the j-th gap in increasing order of low, from 0.
- The tree has the depth 32. A position with no gap holds the empty value: 32 zero bytes.
- The hash of a leaf is H_gap(low, high). The hash of a node is H_gap_node(left, right). An empty subtree has the hash that these rules give for empty leaves.
- low and high are encoded in 32 bytes, the lowest byte first, as the canonical encoding of a Pallas base field element.

The suite selects H_gap and H_gap_node. The proposal for suite `zpq-1` is H with the labels `ZPQ_nf_gap______` and `ZPQ_nf_node_____` (open parameter P24). The present protocol uses a tree of the same shape with the Poseidon hash. The choice is open (open issue 2).

## 2. The plugin part of a ballot

The field `plugin_part` of a ballot (document 1, Sections 8 and 13.4) holds these fields, in this order. Document 1, Section 13.1 gives the conventions.

| Field | Size | Content |
|---|---|---|
| `rk` | 32 bytes | The randomized spend authorization key, the encoding repr_P of a Pallas point [^protocol] |
| `spend_auth_sig` | 64 bytes | A RedPallas signature of the spend authorization (Section 4) |
| `proof_len` | u32 | The true length of the closing proof, from 1 to `auth_proof_size` |
| `proof` | `auth_proof_size` bytes | The closing proof in its first `proof_len` bytes, then zero bytes |
| `deferred` | The sum of the fixed lengths of the suite | The accumulated claims, each with its fixed length, in the order of the suite (Section 5.5). Empty if the suite defers no work. |

The plugin part has a fixed length for a suite. So its length does not show the number of notes.

A plugin part is malformed if one of these holds. A verifier refuses a malformed plugin part with the error `Malformed` (Section 4):

- Its length is not the fixed length of the suite.
- `proof_len` is 0 or larger than `auth_proof_size`.
- A padding byte after the first `proof_len` bytes of `proof` is not zero.
- `rk` is not a canonical encoding of a Pallas point, or it is the identity point.

The ballot itself holds `round_id`, the tag in the field `tag`, and c (document 1, Section 8).

## 3. The statement of the authentication proof

This section gives the statement as one relation. Section 5 cuts it into steps.

Public inputs: `round_id`, `nc_root`, `nf_root`, `tag`, c and `rk`.

The prover shows that it knows these values:

- one set of Orchard keys: nk and ak (elements of the Pallas base field), and rivk (an element of the Pallas scalar field);
- a scalar alpha;
- `secret` (32 bytes) and the weight w;
- a list of n notes, with n of 1 or more. Note i is (g_d, pk_d, v, rho, psi, rcm). The prover also knows its position and Merkle path in the note commitment tree, and its gap leaf with its Merkle path.

The values meet all of these conditions.

For the keys, one time:

1. ivk_ext = Commit^ivk_rivk(ak, nk). rivk_int = ToScalar^Orchard(PRF^expand_rivk([0x83] || I2LEOSP_256(ak) || I2LEOSP_256(nk))). ivk_int = Commit^ivk_rivk_int(ak, nk). Neither key is 0 or ⊥. These are the Orchard key derivation for the external and the internal scope [^protocol] [^zip32].
2. Spend authority: ak^P is the Pallas point with the x-coordinate ak and ỹ = 0. rk = ak^P + [alpha]·G, where G is the base point of the Orchard spend authorization signature [^protocol].
3. `tag = H_tag(nk, round_id)`.

For each note i:

4. cm_i = NoteCommit^Orchard_rcm(repr_P(g_d), repr_P(pk_d), v, rho, psi), and cmx_i = Extract_P(cm_i). cmx_i is a leaf of the Orchard note commitment tree with the root `nc_root`, at the position that the prover gives.
5. g_d is not the identity point. pk_d = [ivk] g_d, where ivk is ivk_ext or ivk_int. A change note has an address of the internal scope.
6. nf_i = Extract_P([(PRF^nfOrchard_nk(rho) + psi) mod q_P]·K^Orchard + cm_i). This is the Orchard nullifier [^protocol]. A gap leaf (low, high) is in the tree with the root `nf_root`, and low ≤ nf_i ≤ high as integers.
7. If i is 2 or more, nf_i > nf_(i−1) as integers. nf_1 > 0.

One time:

8. v = v_1 + … + v_n, and v < 2^64 at each partial sum. w = floor(v / UNIT). 1 ≤ w ≤ W_max.
9. `c = H_c(w, secret)`, with the function of document 1, Section 5.1.

The conditions have these purposes:

- Conditions 4 and 6 show that the note existed and was unspent at the snapshot.
- Conditions 1 and 5 bind the note to nk. Without condition 1, a prover could pair the real viewing key of a note with a false nk. It would then get a second nullifier and a second tag for the same note.
- Condition 2 shows the spend authority. With the signature of Section 4, only a holder of the spend authorizing key of ak can make the ballot. A holder of the full viewing key alone cannot.
- Condition 7 replaces a tag for each note. No note is in the list two times.
- Conditions 3 and 9 replace the vote authority note of the present protocol.

The tag and c come from one witness. The nk of condition 3 is the nk of the notes. The w of condition 9 comes from the sum of these notes. So the weight in c is the weight of the keys that give the tag (document 1, Section 5.2).

Why each note counts at most one time in a round:

- A note belongs to one nk (conditions 1, 5 and 6).
- One nk gives one tag in a round (condition 3). The counted list keeps one ballot for each tag (document 1, Section 10).
- An authentication proof counts each of its notes at most one time (condition 7).

An authentication proof for a subset of the notes of a key has the same tag as an authentication proof for any other subset. So only the first valid ballot of the key counts, and a wallet gains nothing from a split.

## 4. Verification and the rule of the tag

A verifier of a ballot does these checks on the plugin part, in this order. It stops at the first check that fails, and it reports the error of that check. Document 1, Section 9 places these checks in the validity of a ballot.

| Step | Check | Error |
|---|---|---|
| 1 | The plugin part has the form of Section 2. | `Malformed` |
| 2 | The `round_id` of the ballot is the `round_id` of the accepted round file. | `WrongRound` |
| 3 | `spend_auth_sig` is a valid RedPallas signature [^protocol] under `rk`, over the message `sighash` below. | `BadSignature` |
| 4 | The closing proof verifies under the closing key, with the public inputs of Section 5.4 in the encoding of Section 8.3. The digest of the closing key is in `circuit_keys` of the round file. | `ProofInvalid` |
| 5 | Each accumulated claim settles against the step key. The digest of the step key is in `circuit_keys`. Section 5.5 gives the rule. | `DeferredInvalid` |

    sighash = H(ZPQ_auth_sighash, B0)

B0 is the encoding of the full ballot (document 1, Section 13.4), with the 64 bytes of `spend_auth_sig` set to zero. So the signature covers the tag, c, the proof, the vote proof and the ciphertexts.

Each error is its own type. A caller tells the errors apart by the type alone. On the network, a node maps `Malformed` to the refusal code `malformed` of document 6, Section 5. It maps each other error to the code `auth_proof_invalid`.

The rule of the tag is the rule of document 1, Section 5.2: one ballot for each tag in a round. The final list keeps the first valid ballot for each tag (document 3, Section 9). The plugin has no other state.

A second ballot with the same tag does not count. A wallet that sends one loses it.

## 5. The recursion

This section specifies what the circuits check. The proof system is the one of document 1, Section 14.

The list of Section 3 has no fixed length, and the authentication proof has a fixed size. So the wallet proves the statement in steps of one note each. There are two circuits: the step circuit and the closing circuit. Each has its own key. The wallet makes one step proof for each note, in the order of the nullifiers, and then one closing proof. Each proof verifies the proof before it.

### 5.1 The state

A state has these fields, in this order. Its encoding is 200 bytes.

| Field | Size | Meaning | Changes in a step |
|---|---|---|---|
| `round_id` | 32 bytes | The round | No |
| `nc_root` | 32 bytes | The root of the note commitment tree | No |
| `nf_root` | 32 bytes | The root of the nullifier gap tree | No |
| `kc` | 32 bytes | The key commitment | No |
| `blind` | 32 bytes | A random value of the wallet. It hides the fields with little entropy in the digest. | No |
| `sum` | u64 | The sum of the values of the notes so far | Yes |
| `last` | 32 bytes | The nullifier of the note of the step before, in its canonical encoding. Zero at the start. | Yes |

- kc = H(ZPQ_key_commit__, nk || ivk_ext || ivk_int || ak || rivk). Each value is 32 bytes, the lowest byte first, in its canonical encoding.
- The digest of a state is H(ZPQ_line_state__, the 200 bytes of the state).
- The wallet MUST select `blind` as 32 new random bytes for each line.

### 5.2 The step statement

Public inputs of a step, in this order:

- `first`: one bit. It is 1 for the first step of a line.
- `key_digest`: 32 bytes. The digest of the key under which the step verified its child.
- `state_digest`: 32 bytes. The digest of the state after the step.
- The digests of the accumulated claims, if the suite defers work (Section 5.5).

Private inputs:

- the state before the step (S), the opening of `kc` and a scope bit;
- one note with its two Merkle paths and its gap leaf;
- the proof of the step before (the child), with its public inputs;
- the accumulated claims before the step.

The step checks the note:

1. S.kc = H(ZPQ_key_commit__, nk || ivk_ext || ivk_int || ak || rivk) for the opened values.
2. ivk is ivk_ext if the scope bit is 0, and ivk_int if it is 1. ivk is not 0.
3. cm = NoteCommit^Orchard_rcm(repr_P(g_d), repr_P(pk_d), v, rho, psi), and cmx = Extract_P(cm) is a leaf of the tree with the root S.nc_root (condition 4).
4. g_d is not the identity point, and pk_d = [ivk] g_d (condition 5).
5. nf = Extract_P([(PRF^nfOrchard_nk(rho) + psi) mod q_P]·K^Orchard + cm). The gap leaf (low, high) is in the tree with the root S.nf_root, and low ≤ nf ≤ high (condition 6).
6. nf > S.last as integers (condition 7).
7. S.sum + v < 2^64.
8. The new state S' has `sum` = S.sum + v, `last` = nf, and each other field equal to the field of S. `state_digest` is the digest of S'.

A step does not check the key derivation of condition 1 of Section 3. The closing circuit checks it one time for the line (Section 5.4). This is sound: `kc` binds one tuple of keys, each step copies it, and a line with a false tuple has no closing proof.

### 5.3 What a step checks of the step before

If `first` is 0, the step MUST check all of these:

1. The child proof verifies under the key whose digest is `key_digest`, for the public inputs of the child. The circuit reads `key_digest` as an input of its verifier.
2. The public `first` of the child can be 0 or 1. The public `key_digest` of the child is equal to the `key_digest` of this step. So the child verified its own child under the same key.
3. The public `state_digest` of the child is the digest of S. So the state that the child ends with is the state that this step starts from.
4. The fields `round_id`, `nc_root`, `nf_root`, `kc` and `blind` of S' are equal to those of S (check 8 of Section 5.2). So these fields do not change along the line.
5. If the suite defers work, the step folds the accumulated claims of the child with the claims of the child proof (Section 5.5). The result is the accumulated claims of this step. The digests of the input claims are the public inputs of the child.

If `first` is 1, the step MUST check these, and the checks above are off:

1. S.sum = 0 and S.last = 0. The other fields of S are free. The closing circuit binds `round_id` and the two roots to the public inputs, and `kc` binds the keys.
2. The child proof is a fixed string of zero bytes of the length of a step proof.
3. If the suite defers work: the accumulated claims are the start claims that the wallet gives (Section 5.5).

The step circuit is one circuit for the first step and the later steps. The flag `first` selects the checks.

Why the key is the same for each step:

- The closing circuit holds the digest of the step key as a constant. It checks that the `key_digest` of the last step is that digest (Section 5.4, check 2).
- Each later step checks that its child has the same `key_digest` (check 2 above). By induction, each step of the line is a proof of the step key, and it verified its child under the step key.

Why no note counts two times: check 6 of Section 5.2 makes the nullifiers strictly increasing along the line. `last` passes from each step to the next through the state digest.

Why the sum does not overflow: check 7 of Section 5.2 holds in each step. The total supply of ZEC, 2.1·10^15 zatoshis, is below 2^51. So an honest wallet never reaches the limit.

### 5.4 The closing statement

Public inputs, in the order of Section 8.3: `round_id`, `nc_root`, `nf_root`, `tag`, c, `rk`, and the digests of the accumulated claims, if the suite defers work.

Private inputs:

- the last state S;
- the keys nk, ivk_ext, ivk_int, ak, rivk and rivk_int, and alpha;
- `secret`, w and a remainder `rem`;
- the proof of the last step with its public inputs, and the accumulated claims of the last step.

The closing circuit checks all of these:

1. The proof of the last step verifies under the step key, for its public inputs. The value of `first` of that proof is free. So a line of one note and a line of many notes give the same closing statement.
2. The public `key_digest` of the last step is the digest of the step key, a constant of the closing circuit.
3. The public `state_digest` of the last step is the digest of S.
4. If the suite defers work, the circuit folds the accumulated claims of the last step with the claims of its proof. The result is the published accumulated claims. Their digests are public inputs.
5. S.round_id, S.nc_root and S.nf_root are equal to the public `round_id`, `nc_root` and `nf_root`.
6. S.kc = H(ZPQ_key_commit__, nk || ivk_ext || ivk_int || ak || rivk). nk, ivk_ext, ivk_int and ak are canonical elements of the base field. rivk and rivk_int are canonical elements of the scalar field.
7. ivk_ext = Commit^ivk_rivk(ak, nk), and ivk_int = Commit^ivk_rivk_int(ak, nk). Neither is 0 (condition 1).
8. rivk_int = ToScalar^Orchard(PRF^expand_rivk([0x83] || I2LEOSP_256(ak) || I2LEOSP_256(nk))). PRF^expand is BLAKE2b-512 with the personalization `Zcash_ExpandSeed` [^protocol].
9. ak^P is the point with the x-coordinate ak and ỹ = 0, and rk = ak^P + [alpha]·G (condition 2).
10. `tag = H_tag(nk, round_id)` (condition 3).
11. S.sum = w·UNIT + rem as integers, with 0 ≤ rem < UNIT. 1 ≤ w ≤ W_max (condition 8).
12. `c = H_c(w, secret)` (condition 9).

The closing proof outputs only the public inputs above. It shows no state, no nullifier, no sum and no count of notes.

The closing proof is the authentication proof. The step proofs stay in the wallet.

The closing statement and the steps give this result. S is the state of a line of n notes under one `kc`, with n of 1 or more. The n nullifiers are different and in increasing order. Each note is in the note commitment tree and not in the nullifier set at the snapshot. Each address is under ivk_ext or ivk_int of `kc`. `sum` is the sum of the n values. By checks 6 to 8, the two viewing keys are the Orchard keys of (ak, nk, rivk). So each note belongs to nk, and check 10 gives the one tag of nk in the round.

### 5.5 Deferred work

A proof system can leave work to the verifier. For example, a step can fold the claims of its child into accumulated claims. The verifier of the closing proof then settles them against the step key. A suite with such a proof system MUST meet these rules:

- The suite fixes the number of accumulated claims and the fixed length of each one. The plugin part carries them in the field `deferred` (Section 2).
- The closing proof makes the digest of each accumulated claim a public input. The verifier computes the digests from the field `deferred`.
- The verifier MUST settle each accumulated claim against the step key, after the closing proof verifies (Section 4, step 5). Without this check, a line can start from a false claim.
- The size and the form of each published claim MUST NOT depend on the number of notes.
- Each published claim MUST be the output of a fold, also for a line of one note. A start claim can differ in form from a fold output, and it would show that n = 1.
- The start claims of a line MUST come from a secret seed of 32 random bytes. The wallet MUST select a new seed for each line. It MUST NOT keep or show the seed or an inner claim.

A party that learns an inner claim and guesses the notes of a wallet can test the guess against the published claims. So the seed is a secret of the same weight as the witness.

### 5.6 The verifier of a ballot

A verifier of a ballot does the checks of document 1, Section 9, in that order. For the plugin part, it does the checks of Section 4, in their order. A verifier also reads these values from the round file (document 1, Section 15):

- `round_id`, `nc_root` and `nf_root`;
- the digest of the closing key and the digest of the step key.

A verifier MUST use only keys whose digests are in `circuit_keys` of the round file.

### 5.7 What the proof system must give

The proof system of the suite MUST have all of these properties:

- **Recursion.** A circuit can verify a proof of the same proof system. A step verifies one proof.
- **Fixed size.** The closing proof has a size that does not depend on the number of steps. If the proof size varies with random values, the encoding of Section 2 pads it to `auth_proof_size`. The verifier refuses padding that is not zero, so one proof has one encoding.
- **Zero knowledge** of the closing proof, with the accumulated claims that it publishes. The step proofs stay in the wallet, so they need no zero knowledge.
- **Knowledge soundness**, also through the recursion: a prover that makes a valid closing proof knows a witness of each step of the line.
- **Non-malleability** with respect to the public inputs. A party that sees a valid closing proof cannot make a different valid proof for different public inputs.
- **Post-quantum security** of the proof system itself. This holds for a hash-based proof system.

The statement is classical in part, whatever the proof system. A quantum attacker can find Orchard keys from public keys. So the integrity of the authentication proof is classical. The hashes of the tag and of c are post-quantum.

### 5.8 Measurements (informative)

An experiment built the step circuit and the closing circuit with a hash-based proof system with recursion [^experiment]. These numbers are information, not requirements. They come from a laptop with 15 cores.

| Metric | 1 note | 3 notes | 8 notes |
|---|---|---|---|
| Wallet time, 1 thread | 6.1 s | 14.0 s | 33.5 s |
| Wallet time, 6 threads | 3.6 s | 8.0 s | 18.2 s |
| Closing proof | 108,605 bytes | 108,765 bytes | 108,221 bytes |
| Verifier, 1 thread | 371 ms | 371 ms | 377 ms |

- Each further note costs about 2.1 s on 6 threads.
- The closing proof was 107,869 to 109,213 bytes in 18 runs. Its size depends on random query positions, not on the number of notes.
- The accumulated claims were 3,520 bytes and 1,696 bytes. The published data of the plugin was about 113.7 kB.
- The peak live memory of the wallet was 624 MiB, with one key in memory at a time.
- The step circuit had 27.5 million witness bits, and the closing circuit 26.7 million.

Open issue 5 lists where the experiment differs from this document.

## 6. Wallet rules

- A wallet needs the non-membership path of each of its nullifiers in the nullifier gap tree. It gets each path by private information retrieval (PIR), as in the present protocol. It MUST NOT show a nullifier to a server.
- The number of PIR queries shows the number of notes to the server. So a wallet MUST pad its queries with queries for random positions. The list of padded counts is 8, 16, 32, 64, and then each multiple of 64. The padded count is the smallest value of the list that is not below the number of notes.
- A wallet SHOULD send all its queries of one round in one batch.
- A wallet sends its queries in `pirquery` messages and gets the answers in `pirreply` messages (document 6, Section 5). Section 8.4 gives their content.
- A wallet SHOULD send its PIR queries and its ballot to different observers (document 6, Section 9).
- A clerk MUST serve the PIR queries of this plugin. Each other observer SHOULD serve them. An observer holds the tree already, because it computes `nf_root`.
- A wallet MUST verify each path against the `nf_root` of the round file. So a PIR server needs no trust for the result: a false path makes no valid proof.
- A wallet gets the Merkle path of each of its notes in the note commitment tree at the snapshot from its own wallet data. It MUST verify each path against `nc_root`.
- A wallet puts all the notes of one set of keys that it wants to count into one authentication proof.
- A wallet orders its notes by their nullifiers before it makes the steps (Section 5.2, check 6).
- A wallet MUST select alpha, `blind`, `secret` and the start seed (Section 5.5) as new random values for each ballot.
- A user with more than one set of keys makes one ballot for each set. Each ballot has its own `secret` and its own c. The user SHOULD send these ballots at different times. It SHOULD follow the wallet rules of document 3, Section 10 and document 6, Section 9.
- The time to make the proof grows with the number of notes. A wallet SHOULD NOT send its ballot at a time that depends on that number.

## 7. How the plugin meets the requirements of document 1

| Requirement | How |
|---|---|
| R1, one tag for one right, with the correct weight | A note belongs to one nk, and one nk gives one tag in a round. One proof counts a note at most one time. The tag and c come from one witness (Section 3). |
| R2, no link between two rounds | A tag is a hash of nk and `round_id`. `secret`, alpha and the start seed are new for each ballot. |
| R3, no link to the right | The tag holds no nullifier and no note. Only the holder of nk can compute it. `rk` is randomized by alpha. The number of notes is not public. |
| R4, no constant value | Each public value depends on `round_id` or on new random values. `rk` is new for each ballot. |
| R5, hidden weight | `secret` hides w in c. No other public value depends on w. |
| R6, post-quantum parts | The hashes of the tag and of c, and the proof system if it is hash-based. The Orchard checks and the spend authority are classical. |

## 8. Encodings

Document 1, Section 13.1 gives the conventions. Document 1, Section 13.2 gives H and the labels.

### 8.1 The tag and c

- tag = H(ZPQ_reg_tag_____, nk || round_id). nk is 32 bytes, the lowest byte first.
- c = H(ZPQ_binding_____, w || secret), with w as u64 (document 1, Section 5.1).

### 8.2 The state and the key commitment

Section 5.1 gives the order and the sizes. Each element of a field is 32 bytes, the lowest byte first, in its canonical encoding. `sum` is u64.

### 8.3 The public inputs of the closing proof

The public inputs are these bytes, in this order: `round_id` (32), `nc_root` (32), `nf_root` (32), `tag` (32), c (32), `rk` (32), then the digest of each accumulated claim (32 each), in the order of the suite. A proof system that reads public inputs as field elements MUST specify one injective map from these bytes. The suite names that map.

### 8.4 The PIR messages

A `pirquery` or `pirreply` message of document 6, Section 5 carries a text with the plugin identifier and a byte string. For this plugin, the identifier is `coinholder-1`. The byte string holds one batch of requests or answers of the PIR scheme. The scheme and its encoding are those of the present protocol. Their specification here is open parameter P25.

# Conformance by role

| Role | What it implements |
|---|---|
| Wallet | Sections 1, 2, 3 and 5 as a prover, 6 and 8. It MUST make the plugin part of Section 2 and sign it as in Section 4. |
| Observer, and so a clerk | Sections 1 and 1.1 (it computes both roots), 2, 4 and 5.6. A clerk MUST serve PIR queries (Section 6). |
| Trustee | Sections 1 and 1.1 (it computes both roots), 2, 4 and 5.6. A trustee verifies each ballot itself (document 4). |
| Author of a suite | Section 5.5 and 5.7. It fixes `auth_proof_size`, the deferred data, the keys and the map of Section 8.3. |

# Test vectors

An implementation needs these vectors. Each vector gives inputs and expected outputs. The values are to be produced with a reference implementation. This text gives no values.

1. Key derivation: (ak, nk, rivk) to ivk_ext, rivk_int and ivk_int, for keys of the external and of the internal scope.
2. kc for given keys, and the digest of a given state (Section 5.1).
3. The tag for given nk and `round_id`. c for given w and `secret`.
4. The nullifier gap tree: the root for an empty set, for one nullifier, and for a set of a few nullifiers. A gap leaf and its path for a nullifier that is not in the set.
5. `nc_root` and `nf_root` at one snapshot height of the Zcash test network, with `snapshot_block_hash`.
6. rk for given ak and alpha. The `sighash` of a given ballot, and a valid `spend_auth_sig`.
7. Plugin parts that a verifier MUST refuse, one for each error of Section 4:
   - a wrong length, a `proof_len` of 0, padding that is not zero, and `rk` of the identity point;
   - a wrong `round_id` and a false signature;
   - a changed proof byte and a changed accumulated claim.
8. Lines that MUST have no closing proof:
   - a repeated note, notes out of order, a note of another key and a spent note;
   - a sum below UNIT (w = 0), and a w above W_max.
9. The padded PIR count for 1, 8, 9, 64, 65 and 200 notes: 8, 8, 16, 64, 128 and 256.
10. The encoding of the public inputs of the closing proof (Section 8.3).

# Rationale

- **One tag for each key, not for each note.** A tag for each note shows the number of notes. A tag for each key shows nothing about the notes. The check that a note counts one time moves inside the proof: the order of the nullifiers and the key derivation. This needs one proof for all notes of a key, and so a recursive proof system.
- **The order of the nullifiers.** It refuses a repeated note with one comparison in each step and no list of earlier notes.
- **A separate closing circuit.** The closing circuit has no flag on any check. A step circuit with a closing flag saves one key in the wallet, but each check then depends on a flag. For a first review, a circuit with no flag is simpler to check.
- **The key derivation in the closing circuit.** Each step opens `kc` and selects one of two viewing keys. The closing circuit proves one time that the keys follow from (ak, nk, rivk). This costs much less than one derivation in each step.
- **The spend authority as a randomized key and a signature.** The closing proof shows rk = ak^P + [alpha]·G. A RedPallas signature under rk shows the spend authorizing key. Orchard spends use the same form, so a wallet already has the code. Without it, a party with the full viewing key of a wallet could vote with its notes.
- **The signature covers the whole ballot.** The message is the ballot with the signature field set to zero. So a party cannot move the plugin part to a different vote proof or ciphertext.
- **c in place of a vote authority note.** The note of the present protocol holds two curve points and uses Poseidon. The vote proof of document 1 reads only c, and c needs only H.
- **The authentication proof in the ballot.** An earlier draft had a registration message, and the ballot referred to it later. Here the authentication proof is part of the ballot, so the voter waits for no step (document 1, Rationale).
- **A fixed length of the plugin part.** A size that varies with n shows n. A size that varies with random values can still be a fingerprint. Padding with zero bytes, and a refusal of other padding, gives one length and one encoding.
- **The two snapshot roots from each trustee and each observer.** One height and one block hash give one value for each root. Each party computes them, so no party is trusted for them.

# Security and privacy considerations

- **Classical integrity.** A quantum attacker that forges an authentication proof or a spend authorization gets a tag and a c with a false weight. It cannot read a vote, and it cannot change the vote of a different voter.
- **The number of notes.** No public value and no size shows it. The time to make a proof grows with the number of notes (Section 6). A user with more than one set of keys shows the number of sets.
- **A full viewing key.** A party with the full viewing key of a wallet can compute its tags. So it can see that the wallet voted, and which ballot is its ballot. It cannot read the vote, and it cannot make a ballot without the spend authorizing key.
- **The snapshot roots.** A nullifier set with one missing value lets a spent note count, and its stake counts two times. Here each observer and each trustee computes the set. One program with a fault gives the same false root to each party that runs it. So two independent programs SHOULD exist.
- **Poseidon and Sinsemilla.** The Orchard nullifier and the note commitment tree use them, inside the authentication proof only. No value of the vote proof depends on them.
- **The seed of the start claims.** If the proof system defers work, the seed has the weight of the witness (Section 5.5).
- **The hardware wallet.** The signature of Section 4 is over a message that is not a Zcash transaction. A hardware wallet that signs only transactions cannot make it today (open issue 6).
- **PIR.** The padding of Section 6 hides the exact number of notes. It shows a range. A wallet that sends its queries and its ballot to the same node lets that node link the two.

# Open issues

1. **Proof system and fixed sizes (P9, P26).** The proof system is a fork of Hinoki (P9). The proposal for `auth_proof_size` is 120,000 bytes. The final value is the largest size of a closing proof, computed from the layout of the closing key, not from samples. The suite also fixes the number and the lengths of the accumulated claims (measured: 3,520 and 1,696 bytes).
2. **The two trees (P24).** This document specifies the Orchard note commitment tree for condition 4. A path in that tree costs much more in a circuit than a path in a tree with a conventional hash. The alternative is a second tree over the same note commitments, with H, which each trustee and observer computes. For the nullifier gap tree, the proposal is H with the labels of Section 1.1. The present protocol uses Poseidon. A change needs new PIR data and new circuit parts.
3. **The PIR scheme (P25).** The scheme of the present protocol, and its encoding in `pirquery` and `pirreply`.
4. **`snapshot_depth` (P17).** Proposed 100 blocks, about 42 minutes with blocks of 25 seconds. It must be larger than the depth of a likely reorganisation.
5. **Where the experiment differs from this document.** The experiment [^experiment] has these differences. Each one needs a change in code or a decision:
   - It uses SHA3-256 trees of depth 32 in place of the Orchard note commitment tree and the Poseidon nullifier tree.
   - It proves no spend authority, and its ballot has no `rk` and no signature.
   - Its state has a hash chain `acc` of one tag for each note, which this document does not have.
   - Its closing proof has no fixed size. The size varies by about 1.3 kB with the query positions.
   - It uses SHA3-256 for H, with the label as the first 16 bytes. This matches the proposal for suite `zpq-1` (document 1, open parameter P5).
   - Its closing circuit does not check w ≤ W_max.
   - Zero knowledge and non-malleability are not proved. The analysis of the published claims is a reading of the code, in the random oracle model.
6. **Hardware wallets.** The signature of Section 4 needs firmware that signs a `sighash` that is not a transaction. Open: the message form that a hardware wallet can show and sign.
7. **Other pools.** This plugin counts Orchard notes only. The Ironwood pool exists since NU6.3 [^zip317]. Open: whether a later plugin counts its notes.
8. **Cost on a phone.** The time and the memory of the recursion on a phone are not measured. The measured peak on a laptop is 624 MiB.
9. **A second program for the snapshot roots.** Two independent programs SHOULD compute `nc_root` and `nf_root`.
10. **One key or two for the wallet.** A wallet loads the step key and the closing key. A step circuit with a closing flag needs one key. Open: the cost to load a second key on a phone.
11. **The plugin identifier (P6).** `coinholder-1` is provisional.

# References

[^BCP14]: Information on BCP 14, RFC 2119 and RFC 8174: https://www.rfc-editor.org/info/bcp14
[^voting-circuits]: The design document and the circuits of the present coinholder polling protocol (voting-circuits 0.15.0, zcash_voting repository).
[^protocol]: Zcash Protocol Specification: Orchard key components, NoteCommit^Orchard, the Orchard nullifier, the Orchard note commitment tree, RedPallas and the Action circuit: https://zips.z.cash/protocol/protocol.pdf
[^zip32]: ZIP 32, Shielded Hierarchical Deterministic Wallets, Orchard internal key derivation: https://zips.z.cash/zip-0032
[^zip317]: ZIP 317, Proportional Transfer Fee Mechanism, Revision 1 (the Ironwood pool from NU6.3): https://zips.z.cash/zip-0317
[^experiment]: Measurements of the experiment with the step circuit and the closing circuit (informative): the public note https://hackmd.io/@nikkolasg/r14Qu4OxQe, chapters "The line" and "The registration".
