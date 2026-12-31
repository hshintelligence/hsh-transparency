# HSH Intelligence — Transparency Log

Every daily Merkle root over the HSH Intelligence SEC EDGAR corpus.
**Append-only. Public. Independent of us.**

## What this is for

A buyer holding one record from our corpus can prove it was in a given day's batch **without trusting us and without holding the rest of the data** — using roughly log2(n) hashes, or 13 for a day of 5,329 records.

Vendors publish datasheets, which are claims. A Merkle root is a proof. If we altered any record after publication, the root would not match, and anyone holding a proof could see it.

**And the root has to come from somewhere you trust more than us.** That is the whole reason this repository is public and separate from ours: each entry is timestamped by its git commit, a date recorded by GitHub rather than asserted by HSH. A root we hand you alongside the data proves nothing you did not already have to take on faith — you would be trusting us twice, once for the data and once for the number you check it against.

## How to verify one record

```
# 1. the proof for your record, from our read API
curl -s https://api.hshintelligence.com/v1/filings/<identity>/proof > proof.json

# 2. the root for that day, from THIS repository — not from us
curl -s https://raw.githubusercontent.com/hshintelligence/hsh-transparency/main/ROOTS.jsonl > roots.jsonl

# 3. fold it yourself
python3 verify_merkle_proof.py --proof proof.json --roots roots.jsonl
```

`verify_merkle_proof.py` is **standard library only** and imports nothing of ours. Read it in two minutes.

    sha256(verify_merkle_proof.py) = 06aa983ea2fbb7344a8dc6a999a1e03f202cf2224f14a59d29afbcd2496bc568

That hash is published here so you can confirm the file you downloaded is the file we published. It is also in `SHA256SUMS`.

## The full verification kit

`verify_merkle_proof.py` above does check 3 — Merkle membership — and nothing else. `verify.py` in this repository is the **complete four-check kit**: file integrity, manifest integrity, Merkle membership and split disjointness.

**Take it from here rather than from the copy inside your release.** The kit uploaded beside every release published before 2026-08-27 predates the `--roots` option, so it can only check a proof against a root we handed you in the same breath — which is the thing this repository exists to stop. Those copies are not being replaced: their `sha256` is recorded in the `MANIFEST.txt` beside them, and rewriting a file a manifest binds is indistinguishable from tampering. The current one lives here.

    sha256(verify.py) = 6822812647f717633201d7daf9671d0e8879edc470bd9cea2341bea11ae008d3

It is standard library only, except that check 4 reads Parquet and uses `pyarrow` if you have it — reporting NOT CHECKED if you do not. The other three checks never import it.

## Also in this repository: `amends/`

`amends/` is the **trust anchor for HSH Amends**, a commercial dataset published elsewhere. No bulk data lives there: it holds the public key, its fingerprint, the signed record of every release, and a byte-identical mirror of the evaluation sample that is published on a dataset host.

**The mirror is the point.** The two copies cross-attest — same bytes, same `MANIFEST.txt`, same signature, on two hosts that would have to collude. If the dataset host served you an altered sample, it would not match what is committed here, and the difference between the two copies is itself the alarm.

It is a separate guarantee and it does not touch the one above. The roots below are over the EDGAR corpus; `amends/` is about one released dataset and the key it is signed with. They share a repository for the reason either of them exists: the thing you check against should not come from whoever handed you the data.

```
amends/README.md      how to verify the key, a release and the sample
amends/sample/        the mirror, with its manifest and signature
amends/notebook/      a notebook that runs those checks in order
```

## THE TWO ALGORITHMS

**Read this before computing anything.** Two algorithms appear in this log. They hash the same payload differently and produce completely different roots. Every entry in `ROOTS.jsonl` and every proof from the API carries an `algo` field, and that field — not the date, not an assumption — selects which of the two applies.

### Both share the same leaf payload

```
payload = identity + NUL + content_hash + NUL + bronze_key
```

where NUL is a single 0x00 byte and the three fields are UTF-8. The leaf binds the record's IDENTITY, not only its content: hashing the payload alone would let a record be moved between days and still verify, against the wrong batch, which is exactly the tampering this exists to detect.

### `sha256-carry-v1`

```
leaf(record)  = sha256(payload).hexdigest()
join(a, b)    = sha256((a + b).encode('utf-8')).hexdigest()
```

* leaves are hashed with **no prefix**
* interior nodes concatenate the **hex strings**, not the raw digests
* the tree is built level by level, pairing left to right
* **an odd node at any level is CARRIED to the next level, never duplicated.** Duplication is the classic Merkle forgery: it lets a different leaf set produce an identical root

### `sha256-rfc6962-v2`

RFC 6962 section 2.1, followed exactly.

```
leaf(record)  = sha256(b'\x00' + payload)
join(a, b)    = sha256(b'\x01' + bytes.fromhex(a) + bytes.fromhex(b))
```

* leaves carry a **0x00** prefix, interior nodes a **0x01** prefix
* concatenation is of **RAW BYTES**, not hex strings
* the tree splits at the **largest power of two strictly below n**, recursively — it is not built level by level
* **there is NO carry rule.** Do not carry an odd node; the split handles it

### Which days use which

| algorithm | days |
|---|---|
| `sha256-carry-v1` | 2026-08-13, 2026-08-14, 2026-08-15, 2026-08-16, 2026-08-20, 2026-08-21 |
| `sha256-rfc6962-v2` | 2026-08-22, 2026-08-25, 2026-08-27, 2026-08-28, 2026-08-29, 2026-09-01, 2026-09-02, 2026-09-03, 2026-09-04, 2026-09-05, 2026-09-06, 2026-09-07, 2026-09-09, 2026-09-10, 2026-09-11, 2026-09-13, 2026-09-14, 2026-09-15, 2026-09-16, 2026-09-17, 2026-09-18, 2026-09-19, 2026-09-22, 2026-09-23, 2026-09-24, 2026-09-25, 2026-09-26, 2026-09-29, 2026-09-30, 2026-10-01, 2026-10-02, 2026-10-03, 2026-10-06, 2026-10-07, 2026-10-08, 2026-10-09, 2026-10-10, 2026-10-14, 2026-10-15, 2026-10-16, 2026-10-17, 2026-10-20, 2026-10-21, 2026-10-22, 2026-10-23, 2026-10-24, 2026-10-27, 2026-10-28, 2026-10-29, 2026-10-30, 2026-10-31, 2026-11-03, 2026-11-04, 2026-11-05, 2026-11-06, 2026-11-07, 2026-11-10, 2026-11-11, 2026-11-18, 2026-11-19, 2026-11-20, 2026-11-21, 2026-11-24, 2026-11-25, 2026-11-26, 2026-11-28, 2026-12-01, 2026-12-02, 2026-12-03, 2026-12-04, 2026-12-05, 2026-12-15, 2026-12-16, 2026-12-17, 2026-12-18, 2026-12-19, 2026-12-22, 2026-12-23, 2026-12-24, 2026-12-29, 2026-12-30 |

`tree_depth` in the table below counts levels **including the leaves**: 23 leaves is depth 6, 5,329 is depth 14. It is informational — the proof path length is what a verifier uses — and it is stated here so it is not one more thing to guess. For `sha256-rfc6962-v2` the tree is not built level by level and the figure is recorded as the recursion depth.

The change was made on 2026-08-23. Roots published before it are `sha256-carry-v1` and are **not** re-computed under the new rule — a published root is never rewritten, so both algorithms remain load-bearing for as long as anyone holds a proof from that period.

## Roots

| Day | Records | Depth | Algorithm | Root |
|---|---|---|---|---|
| 2026-08-13 | 23 | 6 | `sha256-carry-v1` | `7cb336e73086977a2276958bd6ce5c85a235fea3c9edd6aecb0f54c916c325cd` |
| 2026-08-14 | 5,329 | 14 | `sha256-carry-v1` | `ace5928cd7f2e6d80779739007e2dbb7c3504e1cb9de220dc0acc93db0b827a4` |
| 2026-08-15 | 616 | 11 | `sha256-carry-v1` | `5f8738aad4a5a01f3a5d9bab03be3e71565e15cf54ae93f5c37e138e067eacd2` |
| 2026-08-16 | 4,955 | 14 | `sha256-carry-v1` | `9e10c01aa1a447fbc22851b64a42fe78098c503ddf70962126b3cc58e2f67084` |
| 2026-08-20 | 4,155 | 14 | `sha256-carry-v1` | `ce4b47a7d705b3b5c9e2e5ba81b2e7e0f02a94bae6ad114150537826b6effe74` |
| 2026-08-21 | 33 | 7 | `sha256-carry-v1` | `82054e35dd2065fd6d29a624c82a3f0f937c64180242944400feef0c5fb6b939` |
| 2026-08-22 | 429 | 10 | `sha256-rfc6962-v2` | `015bb9cb3540fa2befa9aa2826076c24cafdf808aba443b503ac2f60adff3bc3` |
| 2026-08-25 | 154 | 9 | `sha256-rfc6962-v2` | `977aa8bb9b0cdaa6f9d3ba7d83d2c71d9983f695214727b118ebb9ed380cb6da` |
| 2026-08-27 | 382 | 10 | `sha256-rfc6962-v2` | `8ef597d608c10c1ed25d1c5c34860ed030dd1a030debd56fbba40574521cf7cc` |
| 2026-08-28 | 216 | 9 | `sha256-rfc6962-v2` | `88fbd868e656e31f69ee17f337661d383cc4c6af31737832d07357964874710f` |
| 2026-08-29 | 196 | 9 | `sha256-rfc6962-v2` | `18c0ff42dab9407cfe1799f2bb1efa8b3717f6a5863dfe62561055576296e3a6` |
| 2026-09-01 | 199 | 9 | `sha256-rfc6962-v2` | `6fb0574e3b5257c9a21e3f652409f249e9829c8f7e21ed955291da0d160b4b1e` |
| 2026-09-02 | 478,810 | 20 | `sha256-rfc6962-v2` | `d23fd0d3b403469add042875fcf7531cb9b353ce35d02ce4605eba7c10b2ea7a` |
| 2026-09-03 | 455,998 | 20 | `sha256-rfc6962-v2` | `2dbe81e240f4369d4ebc3f8479528fde05173248ec2e6c8855bac08700d7632e` |
| 2026-09-04 | 574,738 | 21 | `sha256-rfc6962-v2` | `4913c23f68c10e337685665d56ca70afbe9220f4205f9395263002a4278f6d69` |
| 2026-09-05 | 1,726,261 | 22 | `sha256-rfc6962-v2` | `c628c48c447dc12dc36b7096cdd3f47bd6145d799f84613666b705141153ebd6` |
| 2026-09-06 | 2,907,114 | 23 | `sha256-rfc6962-v2` | `4bc95572668535331b2b0d361c88f91a6ce744800af5918abc83de2ddc0aad46` |
| 2026-09-07 | 365,900 | 20 | `sha256-rfc6962-v2` | `639ad4b4cfa044879dad50fa7534655b21139aa8c3b7777750184abec67012cf` |
| 2026-09-09 | 1,869 | 12 | `sha256-rfc6962-v2` | `08cfb4c2a5c6c0e4a599845c3b1e6732244634e3ef5526fbdaa8bb4b27c7e300` |
| 2026-09-10 | 1,578 | 12 | `sha256-rfc6962-v2` | `6173f1fd071d98ab4fdd700411e9b9e5a8237d5da17c27dde7f50feaed148a9e` |
| 2026-09-11 | 1,731 | 12 | `sha256-rfc6962-v2` | `e5358b8b465ec02df93152aaf23dc37665a52bf8d31e96258284d85593839de1` |
| 2026-09-13 | 24,767 | 16 | `sha256-rfc6962-v2` | `02f0bea22eedcce0240fbd3f187f67b26a56089da061de1cc3b76098bff46aa5` |
| 2026-09-14 | 1,113 | 12 | `sha256-rfc6962-v2` | `c93e2149d1081b177ab2e6e8aa9c49a7e049c2d8f095f6087048c73fa85fab33` |
| 2026-09-15 | 1,809 | 12 | `sha256-rfc6962-v2` | `ca9cc28bcd69b5e68f2defdb18aadcb9bade46263e3a9137a8b625d86cc75050` |
| 2026-09-16 | 1,595 | 12 | `sha256-rfc6962-v2` | `e2d181c7ec4e278e1837e05c30b34d1353f4aa41dbde7a52c81ff40df86f4fb2` |
| 2026-09-17 | 1,747 | 12 | `sha256-rfc6962-v2` | `466fb807f8ad3ffa1f0e57bad87da402cbbd2c7d9ba8ce72bb64b9801823dcdd` |
| 2026-09-18 | 2,022 | 12 | `sha256-rfc6962-v2` | `f7217939e1cc3ea0e7e7bdb371b63ba47180b1c30c75465d0357b46d20f1c92f` |
| 2026-09-19 | 1,381 | 12 | `sha256-rfc6962-v2` | `3dc2549349c64620d6378fdb1c12b44a3d3fdcfd17efd587b6dfbbaf9ad70007` |
| 2026-09-22 | 1,285 | 12 | `sha256-rfc6962-v2` | `3f0c0b1374666c54050b3ef261ef800f34bb3f060ce5a0876760b0d7e9e63650` |
| 2026-09-23 | 1,249 | 12 | `sha256-rfc6962-v2` | `c786834f4729f70b5e265a1f7adb4e1b78bd295bd39c04fa7dbb7259f1eb7ff8` |
| 2026-09-24 | 1,001 | 11 | `sha256-rfc6962-v2` | `ca03648c47d4fa9dbbb3002f1f5ef2b630964fb0be4f54fcfc8507f6161ec84a` |
| 2026-09-25 | 1,863 | 12 | `sha256-rfc6962-v2` | `c419a1e51722af3d42520c715000f5bc9e244f21930e5654cf57948b6a93d931` |
| 2026-09-26 | 1,147 | 12 | `sha256-rfc6962-v2` | `778a41fb9b3e4f5d3a2ae5424c918a47380788d52180ab45b96288d08324e065` |
| 2026-09-29 | 1,254 | 12 | `sha256-rfc6962-v2` | `0859ea192604afcaed165fd21a2debcac21920d8f94e2e12f7d076a64a93282e` |
| 2026-09-30 | 1,295 | 12 | `sha256-rfc6962-v2` | `4f88785a18fcf81b1069494de09861117cb067145d2b2d6ae7f8773404a7ee19` |
| 2026-10-01 | 1,259 | 12 | `sha256-rfc6962-v2` | `296fdd0822bc419bf6a42c8325fc0a0a41b4b655b906acc53f52be97f0e5383c` |
| 2026-10-02 | 1,139 | 12 | `sha256-rfc6962-v2` | `6e887bf7f84e47f03debf5f77907d025c868608734e2605f287220d623207894` |
| 2026-10-03 | 4,711 | 14 | `sha256-rfc6962-v2` | `7971284c88dc6cd27e56a1bf9d2831886e3cd7e7d22ef7797b0ccc0fc99d6926` |
| 2026-10-06 | 3,122 | 13 | `sha256-rfc6962-v2` | `b848b2d926c6925335e498d35a7202cf01457c7048685e32a3b99de164168116` |
| 2026-10-07 | 1,415 | 12 | `sha256-rfc6962-v2` | `eab888be850ce0ccb8b4e32301035698460b3eef9845e2d0258faf1925ca7b51` |
| 2026-10-08 | 1,348 | 12 | `sha256-rfc6962-v2` | `52163c05abebd67dbd1c492a2ee4fc0c7e59a5fb9d97456f14ca4e46eba2b0e3` |
| 2026-10-09 | 1,309 | 12 | `sha256-rfc6962-v2` | `5404837b39160f81ac3ff948aee9a5ebefd7a9437d5ec194b7d84f91bf764138` |
| 2026-10-10 | 1,229 | 12 | `sha256-rfc6962-v2` | `f1b92f2f798706fa370eec4c768ddf4f8b97b62843cc8f8e388c5704094837c5` |
| 2026-10-14 | 1,879 | 12 | `sha256-rfc6962-v2` | `ad0fce4fc8f83eaa1ea74140b46af683243afd6c9fecefa34334282bbeb281e4` |
| 2026-10-15 | 1,164 | 12 | `sha256-rfc6962-v2` | `26afc5582c937e17e09e2a8313024db3a132e08986a92b4e6094767d8cf34a01` |
| 2026-10-16 | 1,194 | 12 | `sha256-rfc6962-v2` | `6fa1491f19a1f6fbe8064b6ca902a94d6c669ea5c707b01086d4549cf85cab2d` |
| 2026-10-17 | 1,378 | 12 | `sha256-rfc6962-v2` | `e25da963b42882fb67a3ce6c2a243908bdecfb18e5469cb8b90423c33e7817ed` |
| 2026-10-20 | 1,525 | 12 | `sha256-rfc6962-v2` | `33222014b1b8a047088c0ae57038720fc11a1b8def47bca8365646928d90b690` |
| 2026-10-21 | 1,147 | 12 | `sha256-rfc6962-v2` | `561e57f58c4ff826a636f7a26279eb1c66ebadca45f217b54d8c9a1516875419` |
| 2026-10-22 | 985 | 11 | `sha256-rfc6962-v2` | `ded0f50249434ea9a6a36dc511c49296e9e8aae3963d403683bfdf259a2c09ee` |
| 2026-10-23 | 1,251 | 12 | `sha256-rfc6962-v2` | `072ace53e3d32ba92657c61ff5d253878d6014210c2c047ce30f44d2a552c467` |
| 2026-10-24 | 1,056 | 12 | `sha256-rfc6962-v2` | `a949c3acdad87050ccebdf50bc19625010e169ad86c51129b5871f518a152f49` |
| 2026-10-27 | 1,161 | 12 | `sha256-rfc6962-v2` | `7c3244864ea17f04ca40638b995fd412a9c607d29c3c610bcf2396adfa6a087c` |
| 2026-10-28 | 2,110 | 13 | `sha256-rfc6962-v2` | `31047fd4713764ca5eb2a7dafc965afdac4ae636792665ba4107e459f2fedc22` |
| 2026-10-29 | 1,488 | 12 | `sha256-rfc6962-v2` | `1fe3eeb49ad399bcaad8d839a94e02b7d5a8ff61aae29c944580836cb22feae1` |
| 2026-10-30 | 1,718 | 12 | `sha256-rfc6962-v2` | `6765bcac01ac95a167aeeaa3d3da7a111c1710f593e5eceb03cf1f96aa19c3c2` |
| 2026-10-31 | 2,022 | 12 | `sha256-rfc6962-v2` | `1a3b9ba051803e57ed79c675f88a51efdfd8f9d492287c5e034068614a36fda5` |
| 2026-11-03 | 1,869 | 12 | `sha256-rfc6962-v2` | `e46598874c77487eb09697c829aaae4b8fa96107d8cfa30ad8f7b0c6b8ba86e7` |
| 2026-11-04 | 2,777 | 13 | `sha256-rfc6962-v2` | `5c88728dd2d334b8a5e932a3f4fb77ede636d545c0a136e2b41d9443d0ee5f7f` |
| 2026-11-05 | 2,730 | 13 | `sha256-rfc6962-v2` | `bd097180b2f6f5418cb74695424a10212decbc35e74236aec8bbfd5f84a42730` |
| 2026-11-06 | 3,316 | 13 | `sha256-rfc6962-v2` | `d7fb04e0c81faedf3b2f143c674417c5660b248da4042b87ec1891a20e54f081` |
| 2026-11-07 | 2,485 | 13 | `sha256-rfc6962-v2` | `5d2498739ff4432889bd4a482d794a1e4dd4f3b163b82d41e2a65c395cbc4f76` |
| 2026-11-10 | 2,332 | 13 | `sha256-rfc6962-v2` | `34e9f196f461af350cf9ef70b1361ebf5d4ae9d6358ea4d421182c16111cc347` |
| 2026-11-11 | 2,671 | 13 | `sha256-rfc6962-v2` | `fac2ae12de253b1655cecaed956244aff6b8943ce9527921df65f7c4bc3377bb` |
| 2026-11-18 | 10,601 | 15 | `sha256-rfc6962-v2` | `2a13a861e716ad08c2d97e5fac5f813ef2136a6f813c82c201eb8a2468027e09` |
| 2026-11-19 | 7,812 | 14 | `sha256-rfc6962-v2` | `0b14ea4ee5aaaddf8a20c9968f06b94ca93fc61d892a3a9051055bf697fed694` |
| 2026-11-20 | 1,822 | 12 | `sha256-rfc6962-v2` | `802c10b4d68b36633ee5965814dd8d3fc81391f92e620f66049f48ea21c65832` |
| 2026-11-21 | 1,754 | 12 | `sha256-rfc6962-v2` | `7211c60a94e36c388647e536d8cefd761ee411ebedc84424209411c8d13ea487` |
| 2026-11-24 | 1,991 | 12 | `sha256-rfc6962-v2` | `2c9bb74908549ce9c166a32216bfc905ddea57a4b6aa2934dd3838ac82bb8307` |
| 2026-11-25 | 1,997 | 12 | `sha256-rfc6962-v2` | `c404f2eb59ced2da16dcd7336be02ad70853d43154b6c544f782802fb562db04` |
| 2026-11-26 | 1,644 | 12 | `sha256-rfc6962-v2` | `761b597a9a56e6c68aa113ddd85027553b94b5e47956c75ac4e74d1b1765fcae` |
| 2026-11-28 | 845 | 11 | `sha256-rfc6962-v2` | `e90536a510b1a786844713f97dba39c21c32c6667b0c616c0243571ab0b2a266` |
| 2026-12-01 | 1,678 | 12 | `sha256-rfc6962-v2` | `786a4dacd5ff00c300a609a5c36903fe089fba4ff3710db5392266ab65563758` |
| 2026-12-02 | 1,587 | 12 | `sha256-rfc6962-v2` | `f5dc94249f2705e2b0e1ed788271b103756bd50b62fc7a8ac7287d85f85315f9` |
| 2026-12-03 | 2,381 | 13 | `sha256-rfc6962-v2` | `9784c5044fe1e629a631d1fe4cf535546428afd9704aecf0f40e5b45fd3167ab` |
| 2026-12-04 | 3,083 | 13 | `sha256-rfc6962-v2` | `f2add10b4af4571916a5933b1f22d6ad1b1e8e8ede1c694dc72f367123ec7a9f` |
| 2026-12-05 | 4 | 3 | `sha256-rfc6962-v2` | `ad1cc14e497815ef1b19290856f7cc4eb91b49e8cd0291a035026da34f2b1ee9` |
| 2026-12-15 | 2,034 | 12 | `sha256-rfc6962-v2` | `c094999eaf6900faf304f46a14622ec4da07b0e64594bf11992abca562d95aba` |
| 2026-12-16 | 2,080 | 13 | `sha256-rfc6962-v2` | `f21b78b717afc355821fb7af277f8f089c0d6512d85b33d033ee52f759edc163` |
| 2026-12-17 | 2,205 | 13 | `sha256-rfc6962-v2` | `0e5d95481a73f0b6000ffe2e686e5d669d4d1e6db7d45c685c021d63f8e51e90` |
| 2026-12-18 | 2,922 | 13 | `sha256-rfc6962-v2` | `f4eba0896059926b6c2969a0725b04c9c68e31e04f0080a0f79908f7847a53e2` |
| 2026-12-19 | 2,083 | 13 | `sha256-rfc6962-v2` | `db8c7e89fa45b002f36fdee9f66226eb6211cca34fc46e23b2747cb07b31b8f0` |
| 2026-12-22 | 2,021 | 12 | `sha256-rfc6962-v2` | `e5b87be6c46d8af1f0a0ef5b2745d20b4bea4651e11febc8cbf8dfebd68b3950` |
| 2026-12-23 | 1,736 | 12 | `sha256-rfc6962-v2` | `661682bf5794a05a6b20cf2acdad2e44062f8e6cae1238c7891dbfc7313d2600` |
| 2026-12-24 | 1,532 | 12 | `sha256-rfc6962-v2` | `2de6a94192308c393af58d77da39d4dcbb4930c836469d0a339c0a22d662c58f` |
| 2026-12-29 | 1,473 | 12 | `sha256-rfc6962-v2` | `b5bc8b1dbfb7e10ca5ba73afe97e512c8650ea5cdabf5615c2dde31889cecaa8` |
| 2026-12-30 | 10,852 | 15 | `sha256-rfc6962-v2` | `9607a17fecbe15907fbfa3c4dde3aa7475c3a133ed1f95b49e37874dd525c166` |

## Days with no root

Listed explicitly rather than omitted. A log with unexplained gaps reads as concealment; these are days the factory ingested nothing, measured against the register rather than left blank.

| Day | Records ingested | Reason |
|---|---|---|
| 2026-08-17 | 0 | no records were ingested on this day |
| 2026-08-18 | 0 | no records were ingested on this day |
| 2026-08-19 | 0 | no records were ingested on this day |
| 2026-08-23 | 0 | no records were ingested on this day |
| 2026-08-24 | 0 | no records were ingested on this day |
| 2026-08-26 | 0 | no records were ingested on this day |
| 2026-08-30 | 0 | no records were ingested on this day |
| 2026-08-31 | 0 | no records were ingested on this day |
| 2026-09-08 | 0 | no records were ingested on this day |
| 2026-09-12 | 0 | no records were ingested on this day |
| 2026-09-20 | 0 | no records were ingested on this day |
| 2026-09-21 | 0 | no records were ingested on this day |
| 2026-09-27 | 0 | no records were ingested on this day |
| 2026-09-28 | 0 | no records were ingested on this day |
| 2026-10-04 | 0 | no records were ingested on this day |
| 2026-10-05 | 0 | no records were ingested on this day |
| 2026-10-11 | 0 | no records were ingested on this day |
| 2026-10-12 | 0 | no records were ingested on this day |
| 2026-10-13 | 0 | no records were ingested on this day |
| 2026-10-18 | 0 | no records were ingested on this day |
| 2026-10-19 | 0 | no records were ingested on this day |
| 2026-10-25 | 0 | no records were ingested on this day |
| 2026-10-26 | 0 | no records were ingested on this day |
| 2026-11-01 | 0 | no records were ingested on this day |
| 2026-11-02 | 0 | no records were ingested on this day |
| 2026-11-08 | 0 | no records were ingested on this day |
| 2026-11-09 | 0 | no records were ingested on this day |
| 2026-11-12 | 0 | no records were ingested on this day |
| 2026-11-13 | 0 | no records were ingested on this day |
| 2026-11-14 | 0 | no records were ingested on this day |
| 2026-11-15 | 0 | no records were ingested on this day |
| 2026-11-16 | 0 | no records were ingested on this day |
| 2026-11-17 | 0 | no records were ingested on this day |
| 2026-11-22 | 0 | no records were ingested on this day |
| 2026-11-23 | 0 | no records were ingested on this day |
| 2026-11-27 | 0 | no records were ingested on this day |
| 2026-11-29 | 0 | no records were ingested on this day |
| 2026-11-30 | 0 | no records were ingested on this day |
| 2026-12-06 | 0 | no records were ingested on this day |
| 2026-12-07 | 0 | no records were ingested on this day |
| 2026-12-08 | 0 | no records were ingested on this day |
| 2026-12-09 | 0 | no records were ingested on this day |
| 2026-12-10 | 0 | no records were ingested on this day |
| 2026-12-11 | 0 | no records were ingested on this day |
| 2026-12-12 | 0 | no records were ingested on this day |
| 2026-12-13 | 0 | no records were ingested on this day |
| 2026-12-14 | 0 | no records were ingested on this day |
| 2026-12-20 | 0 | no records were ingested on this day |
| 2026-12-21 | 0 | no records were ingested on this day |
| 2026-12-25 | 0 | no records were ingested on this day |
| 2026-12-26 | 0 | no records were ingested on this day |
| 2026-12-27 | 0 | no records were ingested on this day |
| 2026-12-28 | 0 | no records were ingested on this day |

A day is only eligible for a root once it has closed. The current day will appear here after it does; a root published over a batch that can still grow would be wrong by the next record admitted.

## What this log does NOT prove

* **It does not prove a record is accurate.** It proves the record was in the batch we committed to on that day and has not changed since. What the filer wrote is a separate question, and our disclosures about it are in the state document that ships with each release.
* **It does not cover records we never ingested.** A day with no root above is a day nothing was admitted, not a day something was hidden.
* **The commits here are not cryptographically signed.** The timestamp is GitHub's, which is a third party, and that is the property this log needs. Signing would upgrade "GitHub says this date" to "HSH attested this date"; it is not in place yet and this sentence will be removed when it is.

_Generated 2026-12-31T03:16:28.526948+00:00_
