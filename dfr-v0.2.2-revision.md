# Data Fidelity Register, revision v0.2.2

Status: proposed revision to the DFR specification v0.2 (spec repo tag v0.2.1).
Author: Thomas Meister, Der Apparat.
Date: 27 November 2026.

## Scope, and what does not change

This revision makes four normative additions and two editorial corrections. The
first three additions were raised by the first independent implementation to
verify a DFR against the published specification rather than against the
reference verifier, which found that each of them was a rule the reference
implementation applied but the document did not state. The fourth was raised by
the third independent implementation to reproduce the Merkle conformance
vectors, which took the leaf encoding and the sort from the vector file's
description because the document was silent on both.

Nothing in this revision alters the entry seal, the canonicalization scheme, the
Merkle construction, the release digest preimage, the signature, or the anchor.
The three published conformance vector files remain correct; `live_reference_73`
now carries its leaves (commit 93180e1).
Every register conformant with v0.2 remains conformant with v0.2.2. Each addition
below is either a rule for verifiers, or a field that is recorded rather than
sealed and that a verifier is required to derive for itself rather than trust.

That constraint is deliberate. A specification that cannot be clarified without
invalidating the registers already published under it would teach its
implementers to distrust its revisions.

## 1. Resolving `file_hashes` entries to URLs

### The gap

`file_hashes` maps a register-relative file path to the SHA-256 hash of that
file. A verifier that fetches the register over HTTP must turn each path into a
URL. The rule for doing so existed only in the reference verifier's source. An
independent implementation that resolved the paths literally fetched a redirect
target, hashed it, and reported a mismatch on a register that was intact.

### Normative text

The keys of `file_hashes` are register-relative paths, as the generator names
the artifacts it wrote. They are not URLs.

A verifier that resolves a `file_hashes` key to a URL in order to fetch the
artifact MUST apply the extension canonicalization performed by the serving
host before fetching. For a register served by a static host that canonicalizes
extensions, this means:

- `index.html` resolves to the directory root, `/`
- `<name>.html` resolves to `/<name>`, without the extension
- every other path resolves literally

A verifier MUST NOT follow redirects when fetching an artifact named in
`file_hashes`. A redirect is a failure of the fetch, not an occasion to accept
the redirected content, for the same reason given in step 1 of the verification
procedure: a served artifact that can pass verification by pointing the verifier
at different content is not verified.

A verifier that cannot determine the serving host's canonicalization behaviour
MUST report the fetch as inconclusive rather than report a hash mismatch. A hash
mismatch asserts that the content changed; an unresolvable path asserts only
that the verifier could not find it, and the two MUST NOT be reported the same
way.

### Note

This is a property of static hosting, not of the DFR. It is stated here because
a verifier of a DFR will meet it, and because the failure it produces, a hash
mismatch on an intact register, is the most alarming output a verifier can emit
and the one most likely to be reported as tampering.

## 2. Release-level change class and predecessor identity

### The gap

Releases chain through `previous_release_commitment`. When a register is
regenerated without any change to the facts, the Merkle root over the sorted
seals is identical to the previous release's, so `previous_release_commitment`
equals `release_commitment`.

This is legitimate and routine. A register with no new material is regenerated
so that its sitemap, file hashes and anchor move, which is what keeps it in the
retrieval path; the commitment is unchanged because no sealed field moved.

From `release.json` alone, however, that case is indistinguishable from a chain
discontinuity, and from a replay of the previous release. The release index
already carries a `change` class that resolves it. The release object does not,
and the release object is what a verifier fetches first.

A current example, generated this morning:

```
release_id:                  collectif-avenir-competences-2026-11-27-3CA75A
row_count:                   240
release_commitment:          a68c7ece652fa449a54d375556055d5c37df2f897cfa7a712cceef6bffbf7f54
previous_release_commitment: a68c7ece652fa449a54d375556055d5c37df2f897cfa7a712cceef6bffbf7f54
```

### Normative text

A release object MUST carry two additional fields:

```
"change":              string,        // "origin" | "presentation" | "facts"
"previous_release_id": string | null  // null if and only if change is "origin"
```

`change` takes exactly one of three values:

- `origin`, when the release has no predecessor. `previous_release_commitment`
  is null and `previous_release_id` is null.
- `presentation`, when `previous_release_commitment` equals
  `release_commitment`. The set of sealed entries is identical to the previous
  release's; what changed is the presentation, the artifacts, the generation
  time and the anchor.
- `facts`, when `previous_release_commitment` is present and differs from
  `release_commitment`. The set of sealed entries changed.

`previous_release_id` names the release that this release's
`previous_release_commitment` was taken from.

Both fields are recorded, not sealed. Neither enters the release digest
preimage, which is unchanged: company identifier, file hashes with keys sorted,
generation timestamp, previous release commitment, current release commitment,
entry count.

Both fields MUST be derived by the verifier rather than trusted:

- A verifier MUST compute the `change` class from
  `previous_release_commitment` and `release_commitment` by the rule above, and
  MUST report a mismatch with the published value as a failure.
- A verifier that resolves `previous_release_id` MUST confirm that the release
  it names publishes a `release_commitment` equal to this release's
  `previous_release_commitment`, and MUST report a mismatch as a chain failure
  naming both releases.

This is why the two fields are safe outside the digest. A recorded value that
the verifier is required to recompute carries no trust; it carries legibility.
Sealing them would bind the release digest to values derivable from fields the
digest already covers, and would invalidate every release published to date for
no gain in assurance.

### Chain discontinuity is reported, not repaired

A verifier that finds a release whose `previous_release_commitment` matches no
published predecessor MUST report a discontinuity, identifying both releases.

An operator that finds a discontinuity in its own register MUST NOT repair it by
rewriting a sealed release. Rewriting an anchored release to correct its
predecessor field produces a release whose published form differs from the form
that was anchored, which is the precise condition the register exists to make
detectable. The correct response is a forward-only fix and a documented gap. The
author's own register carries such a gap, from a release whose predecessor field
was written incorrectly; it is documented and has not been repaired.

## 3. A verification result records its vantage point and its client profile

### The gap

v0.2 specifies a verification procedure and the condition under which a verifier
reports PASS. It does not specify what a PASS is a statement about.

A register is fetched by URL, not by digest. What a URL returns is a function of
who is asking, from where, and how. A verifier running at one network location,
with one client, can establish only what that client at that location was
served. It cannot establish what any other consumer is served, and it cannot
detect an intermediary that transforms content for some clients and not others.

This is not hypothetical. Four observations in the week to 27 November 2026, on
registers belonging to three different operators:

1. A content delivery network injected a 367-byte analytics beacon into a sealed
   page at the edge. The origin was intact. The verifier reported a mismatch,
   which was correct: the bytes a consumer received were not the bytes that were
   sealed.
2. A register answered 403 to `urllib` and to `curl`, and 200 to the same
   request carrying a browser user agent string.
3. An endpoint that answered normally from one country answered 403 to a request
   routed through another.
4. On 27 November, one host served 548,403 bytes to `curl` and 548,764 bytes to
   `urllib` **with the same user agent string**. The 361-byte difference was an
   analytics beacon injected for one client and not the other.

The fourth observation is the one that forces the rule. Recording the vantage
point is not sufficient, because the vantage point was identical. Recording the
user agent is not sufficient, because the user agent was identical. What
differed was the rest of the client's profile.

### Normative text

A verification result MUST record, alongside its verdict:

- the time of verification, as an ISO 8601 UTC timestamp
- the network vantage point from which the fetches were made, at least to the
  granularity of the country and the resolved egress address
- the client profile actually used: the `User-Agent` sent, the `Accept` and
  `Accept-Encoding` headers sent, and whether redirect following was enabled
- for each artifact fetched, the byte count received

A PASS verdict is a statement that the register verified for that client, from
that vantage point, at that time. It is not a statement about what any other
consumer receives, and a verifier MUST NOT present it as one.

Two verification results that disagree about the same release MUST NOT be
treated as one of them being in error. They MAY be evidence of an intermediary
that transforms content for some clients, some locations, or some times, and a
verifier or a tool comparing results SHOULD say so, naming the dimension on
which the two results differ, rather than reporting a bare failure.

A verifier SHOULD perform its fetches under at least two distinct client
profiles, and SHOULD report a byte-count difference between them even when both
verdicts are PASS.

### Why this lands on registers and not on adjacent work

Transparency work for software supply chains does not meet this problem, because
an artifact there is fetched by digest: the consumer knows the hash before it
fetches, and an intermediary that alters the bytes produces an artifact the
consumer rejects on arrival. A register is fetched by URL. The consumer learns
the expected hash from the register itself, over the same channel, from the same
intermediaries. That asymmetry is the whole reason the vantage point and the
client profile have to be part of the result.

## 4. Leaf input, ordering and duplicates in the Merkle commitment

### The gap

The specification says the entry seals are sorted lexicographically by
hexadecimal value and combined with an RFC 6962 Merkle tree. It does not say
what bytes form each leaf input, whether a seal that occurs more than once among
a release's entries occurs more than once as a leaf, or what the sort compares.
All three are fixed by the reference implementation and exercised by the
conformance vectors. The third independent implementation to reproduce those
vectors reported that it took the leaf encoding and the sort from the vector
file's description rather than from the document: the vectors were carrying what
the prose should.

### Normative text

- The leaf input for a seal is the seal's 64-character lowercase hexadecimal
  string, encoded as UTF-8 (identical to ASCII for hexadecimal). It is not the
  32 bytes that string denotes. RFC 6962 then applies its leaf prefix `0x00`
  before hashing.
- Seals are sorted by byte-wise comparison of those strings, which for lowercase
  hexadecimal is lexicographic order. A verifier MUST NOT rely on the order in
  which entries are served.
- Duplicate seals are retained. A seal that occurs n times among the entries of a
  release occurs n times as a leaf. The commitment is over the sorted list of
  seals, not over the set of distinct seals, and the leaf count equals the entry
  count.
- A release with no entries commits to the RFC 6962 empty tree, the SHA-256 of
  the empty string.
- Seals are never filtered. Every served entry MUST carry a seal matching
  `^[0-9a-f]{64}$`; a ledger containing any other value (the historical
  `NO_HASH_FOUND` sentinel, an empty or absent seal) makes the release invalid.
  The v0.1 filter step is withdrawn: a filter at this point would let an entry be
  served outside the commitment, which is exactly what the commitment exists to
  prevent. `invalid-vectors.json` gains `sentinel_seal_in_release` with the
  expected outcome, and the reference verifier rejects rather than filters
  (raised by the third independent reproduction, 3 December 2026).

The conformance vectors `leaves_0` through `leaves_5`, `duplicate_seals`,
`input_order_independence` and `live_reference_73` exercise these rules.

### Note

Retaining duplicates is deliberate. Two entries with identical sealed fields are
two assertions in the register. If the commitment were taken over distinct seals,
one of them could be removed from the served register without the commitment
changing, and the removal would be undetectable.

## 5. Editorial: the verification model is not an independent audit

The build provenance section describes the second engine as one that
"independently audits" the extracted facts, and the model migration procedure
refers to "the existing two-engine audit".

Two language models are not independent in any sense that would support the
word. They share training data, they share systematic errors, and they are
subject to correlated prompting artifacts. The two-engine pipeline is defence in
depth, and the specification should not let it acquire an evidentiary status the
specification does not define.

Replace:

- "the model identifier used to independently audit the extracted facts" with
  "the model identifier used by a separately configured verification pass over
  the extracted facts"
- "Because a different model independently verifies extraction, a regression is
  caught by the existing two-engine audit rather than shipping silently" with
  "Because a separately configured model re-checks extraction, a regression is
  more likely to be caught before shipping than under a single-model pipeline.
  This is defence in depth, not a guarantee: the two models are not independent,
  and correlated errors survive both passes."

The surrounding principle is unchanged and already correct: the models are
recorded, not sealed, precisely because the pipeline is not part of the claim.

## 6. Editorial: quoted text is compared after typographic normalization

Add to the sealed-fields section:

> Where a sealed field quotes text from the cited source, the quotation is
> faithful when the words and their order match the source. Typographic
> variation does not constitute a difference: curly and straight apostrophes and
> quotation marks, en dashes, em dashes and hyphens, and non-breaking, narrow
> and ordinary spaces are compared as equal. A verifier or an auditor comparing a
> sealed quotation against its source normalizes both before comparing.

This records existing practice. It does not change any seal: the seal is over
the bytes as sealed, and normalization applies to the human or automated
comparison of a quotation against its source, never to the canonical preimage.

## 7. Editorial: the key identifier names its bytes

Replace the comment on `key_id` in the release manifest ("fingerprint of the
signing key") with:

> `key_id` is the string `sha256:` followed by the lowercase hexadecimal
> SHA-256 of the DER encoding of the publisher's public key as a
> SubjectPublicKeyInfo structure (RFC 5280, Section 4.1.2.7). It is not a digest
> of a PEM file, of its base64 text, or of the raw key point. A verifier fetches
> the key from `public_key_url`, re-encodes it as SubjectPublicKeyInfo DER, and
> MUST reject the release if the digest differs from `key_id`.

This records existing practice: the reference verifier has always computed the
identifier this way, and every published release carries
`sha256:8dbe7759bd594f3ec18d8e4285402a19bc946cd0d2b0946f7eaa1324758c80f5` for
the current ECDSA P-256 key. No seal, root or release digest changes. The
SubjectPublicKeyInfo form is chosen over the raw key because it carries the
algorithm identifier, so two keys of different algorithms can never share an
identifier, which matters once a second algorithm coexists with the first. The
same identifier is the one a DNS key pin names. A fifth vector file,
`conformance/key-id-vectors.json`, carries the key, its DER encoding, the
expected identifier and, as a negative, the digest of the PEM file as served,
which differs.

## Not in this revision

Two items raised in the external reviews of v0.2 remain open and are v0.3 work,
not clarifications:

- **Source-version provenance.** Recording which version of a source document an
  entry was taken from, without crossing from fidelity into vouching for the
  source's content.
- **Coverage.** Making omission observable. A register can be completely
  verifiable and badly incomplete, and fidelity says nothing about what was left
  out.

## Decision recorded for v0.3: supersession

Raised by the first independent implementation to replay a supersession case
(three statements under one subject, two naming the first as predecessor, all
six reading orders leaving two heads). The register has no predecessor pointer
at the entry level: lineage is an identifier plus a vault timestamp, and the
serving layer publishes the most recent non-retired row per identifier. On that
case the register would serve one head, chosen by a timestamp the publisher
controls, and the published register would carry no trace that there had been
two. That is tie-breaking of the kind that masks equivocation.

Decision, for v0.3 and not for this revision since it changes the entry model:
an explicit `supersedes` reference carried by the superseding entry, naming the
superseded entry by its seal; a reader that finds two entries superseding the
same entry reports both heads and leaves the current value undetermined; the
serving layer does not resolve the fork. The `status` vocabulary (current,
superseded, corrected) and the keep-or-drop rule for superseded history are
unchanged by this decision.

## Decision recorded for v0.3: source record

The entry seal binds a value to a source by URL. It does not record which bytes
were read at that URL, when the source was published, or how the source was
canonicalized before reading. A source that is edited in place after ingestion
leaves every entry valid and the register silently out of step, and a reader has
no way to tell which version of the document the register reflects. v0.3 adds a
per-source record carrying the source name, the URL, the digest of the bytes
ingested, the source's own publication date, and the canonicalization rule
applied, by label. The labels are cited, not restated, so the two definitions
cannot drift. For JSON sources the rule is "jcs-rfc8785" as defined in Section 2
of draft-sirkkavaara-vaara-receipt-15: SHA-256 over the JCS (RFC 8785) encoding
of the JSON value; "JCS" and "jcs-json-v1" are aliases a reader accepts. For
binary documents (a PDF taken as published) the rule is "octets": SHA-256 over
the bytes exactly as fetched, with no transformation. -15 has no label for that
case; its author has said the next revision will define "octets", and that if
the SCITT common layer names the rule first, that name is used instead, in
which case the record follows it. The record is a file covered by
`file_hashes`, so the signature covers it, and entries reference it by source
name. The boundary does not move: the
record states which document was read, not that the document is true. The
displayed source date on a register page is a presentation of the source name
convention until this record exists, and is not attested.

## Decision recorded for v0.3: corroboration is not fidelity

An entry may be found in more than one source. v0.2 seals one source per entry
and says nothing about others. v0.3 allows a recorded, unsealed marker naming a
second source in which the same value appears, with its own source record. It
stays out of the seal because the seal attests fidelity to the one source
cited, and "a second source agrees" is a different assertion with different
evidence: the second source may itself be derived from the first. A verifier
does not check it. A reader may weigh it. The marker is therefore recorded,
like build provenance and `type`, and a register that omits it conforms.

## Decision recorded for v0.3: key rotation and the release digest algorithm

The release signing key moves from ECDSA P-256 to ECDSA P-384. A planned
rotation is not a compromise, and the revocation procedure does not apply to
it; nothing about the outgoing key is distrusted.

What does not change. Entry seals, the Merkle commitment and `file_hashes`
stay SHA-256. No entry is resealed, no commitment moves, and every published
conformance vector, including those pinned by other documents, stays valid.
A rotation changes how a release is signed, never what it commits to.

The release digest follows the key. A P-384 key signs a SHA-384 digest, so a
release signed under it carries a SHA-384 `release_digest`, computed over the
same preimage as today. A new member, `release_digest_algorithm` (`sha256` or
`sha384`), states which. It sits inside the digest preimage, together with
`key_id`, the signature algorithm and `spec_version`, which closes the defect
recorded for -01 on 7 December: none of these may be changed by an
intermediary without breaking the signature. The transparency-log entry
carries the release digest under the same algorithm, so the entry's data hash
remains equal to `release_digest`. A hashedrekord entry with a SHA-384 digest
and a P-384 key was accepted by the Sigstore staging log on 13 December 2026;
the production log is confirmed by the first release anchored under the new
key.

Old releases are never re-signed. Re-signing would erase the evidence of when
each release was signed. A verifier therefore needs a key history, not a
single key: for each key, its `key_id`, its algorithm, the URL of its public
key, and the period during which it signed releases. A release verifies under
the key whose `key_id` it names, provided its anchor time falls within that
key's period; the anchor time is the upper bound on when the release existed,
which is the bound the log can actually prove.

The transition is a recorded event, not something inferred from key material.
Before the first release under the new key, the publisher anchors a rotation
statement signed by the outgoing key, naming the incoming key by `key_id` and
the time from which it signs; the first release under the new key names the
statement. The DNS key pin is updated to the incoming key once that release
is served.

Pre-rotation. Each rotation statement also commits, by `key_id`, to the key
that will replace the incoming one (`next_key_id`). A later rotation is valid
only if it hands over to exactly the committed key, and only if it is signed
both by the outgoing key and by the incoming key, the second signature showing
that the incoming key is held. A committed key signs nothing before its
rotation and is held apart from the signing infrastructure until then, so that
whoever obtains the signing key does not also obtain its successor. The first
key of a history, the genesis key, has no committed predecessor; it is pinned
by DNS and by the published key-identifier vector.

Key history. The history is published by the operator at the origin that
serves its public keys, outside the /.well-known/ namespace, at a URL that each
release names inside its digest preimage (`key_history_url`), with `key_id`.
It is not signed. It is an index: each entry gives a key's `key_id`, its
algorithm, the URL of its public key, the start and end of its period, and the
rotation statement that introduced it, by URL and transparency-log entry. A
verifier fetches the history at each verification and takes none of it on
trust. It accepts a key only if the key is the genesis key, or if a chain of
rotation statements, each valid under the rule above and each anchored, leads
to it from the genesis key. It takes a key's period from the anchor times of
the statements that open and close it, not from the values the history
states. Altering the history can make verification fail; it cannot make a
release pass. A release earlier than 0.3 names no history, so a key stolen
after its period could sign a release labelled with an earlier version; a
verifier that knows an operator's history therefore applies it to every
release signed under that operator's keys, whatever its `spec_version`.

Compromise. A revocation is a rotation to the committed key whose statement
also names a compromise time for the outgoing key, set by the publisher at the
earliest moment the key may have been exposed; that time closes the outgoing
key's period. Releases under the revoked key anchored after it fail; releases
anchored before it verify. Genuine releases anchored after it are reissued
under the new key as new releases naming their predecessors; the originals
are not re-signed. Because a rotation must hand over to the committed key, a
holder of the stolen key alone cannot issue a valid one. It can sign releases
until the revocation is published, and the transparency log records each of
them.

Limits. Pre-rotation protects against the loss of a signing key, not against
loss of control of the publisher's infrastructure as a whole; holding the
committed key outside that infrastructure is what narrows the second case.
The genesis key has no committed successor, so a compromise before the first
rotation falls back on the DNS pin. The committed key enters the signing
infrastructure only at its own rotation, whose statement commits a fresh
successor in turn. A publisher that can no longer hand over to the committed
key, having lost it, cannot rotate under this rule: its history ends with the
current key, and a new history begins with a new genesis key, pinned as the
first was. Releases under the ended history remain verifiable; the two
histories are not linked, and a verifier treats the break as what it is.

## Conformance suite

A fourth vector file, `conformance/correction-vectors.json`, is drawn from a
correction applied to a live register on 27 September 2026 (OpenClassrooms,
release 74FFA2 to A747A5). The cited source URL of 91 entries was corrected by
one character; no value, label, period or context changed. Each affected seal
changed because `source_url` is a sealed field, the old seals left the
successor's commitment, the successor's change class is `facts`, and the prior
release remains served and anchored under `/releases/`. The vector carries one
entry in both forms with both seals, both release commitments and the
predecessor link, so that an implementation can show a correction that is
invisible on the rendered page and visible in the commitment.

## Note for draft -01 (not part of this revision)

Implementation Status, Konrad Gruszka's reproductions, to be stated as he
reported them on 4 December 2026: at 5345122d (v0.2.1), the eight
self-contained vectors checked with his own RFC 6962 implementation and with a
hashlib-only version; at 93180e1, all nine including the 73-leaf reference, with
two hashlib-only versions, one recursive and one iterative; vector file
byte-identical at ba642ed. Also for -01: the Vendor Response Form relation
(signed index of links versus sealed facts drawn from the linked documents), and
Nicholas Kornoelje's three points on R7 and R2/R3 (pin tier scope, owner name
and DNSSEC, split-view heads and log enumeration).
Also for -01 (6 Dec 2026): adopt draft-yetis-scitt-figure-receipts-01 section 6 as
the R2 precondition (a superseding statement takes effect from its registration;
the Publisher MUST NOT serve it before it is registered), noting that the existing
register already anchors a release before serving it and the verifier rejects an
unanchored release, with the anchor standing in for registration until a
Transparency Service is used. Cross-reference Justin Dobson's set (ASCII-hex leaf
input, receipts distinguishable only by index and path) against the leaf-input
and sibling-pair findings.
Also for -01 (7 Dec 2026), from Xinghua Zhao's on-list review, all accepted:
(1) R2: completeness only relative to a named external witness (log index range);
result names the witness, otherwise "inconclusive about completeness";
(2) R3 vocabulary gains "fork observed, unresolved" carrying both heads and the
vantage point of each; (3) no tie-break; any presentation order computed from
the candidates, never from a clock; (4) precondition "predecessor registered"
prevents silent omission only; constraining the choice needs "predecessor is the
service's current head for the subject"; state both; (5) pin owner name, no-CNAME
rule, degenerate case as stated limitation; pin check records DNSSEC validation
state under R3; (6) tiers split by claim: pin for current key, rotation chain for
continuity, registered authorization statement for authority, optional for
continuity and necessary for authority; (7) DEFECT: key id and algorithm are
outside the release digest preimage; v0.3 moves them, with the version member,
into the signed set; (8) counting rule is parties: eight self-contained vectors
frozen (Zhao Nov; Lemonnier and Gruszka Dec), the 73-leaf live reference vector
has one party and is NOT frozen; state rule and status.
Also for -01 (8 Dec 2026), adversaries against requirements: the
specification's security considerations name three adversaries, an intermediary
that alters served bytes, a party holding a compromised key, and the operator
itself; -01 states for each requirement which it addresses. R1 and R6 address
the intermediary (a changed or dropped entry fails membership). R4 addresses
the intermediary at the fetch layer (redirects and host rewriting cannot
substitute content without a recorded fetch condition). R3 addresses none
directly; it makes the other defenses comparable across verifiers, so an
intermediary visible from one vantage point is shown rather than argued. R5
addresses the intermediary and the key holder (a member outside the signed set
can be altered by either). R2 and R7 are the only requirements that address the
operator: R2 by making omission and rewriting of history detectable against an
external witness, R7 by binding the key to the organization through something
the operator does not control. State plainly that a conforming register
without R2 enforcement outside the publisher and without R7 defends against
intermediaries and key loss, not against its own operator.

Also for -01 (14 Dec 2026), from the list traffic of 12 to 14 December:
(1) the register is JSON, not COSE: a COSE-only verifier presented with a
release reports a structural mismatch ("not a COSE receipt"), not a failed
verification (the distinction Henri Sirkkavaara draws for his own receipts);
(2) what the anchor establishes, worded as the TMIF thread now words it: it
fixes when a release existed and prevents backdating; it does not show that
the register was never forked, which needs witnessed views or consistency
proofs between log checkpoints (RFC 9162), and a result states which of these
it checked; (3) delegation under R7, from Justin Dobson and Laurent
Lemonnier's interop case: "was the operator's authority in force" and "was the
act within its limits" are separate questions, and the time rule (registration
time or the effective time carried) is an input to verification, so the
mandate's start, end and governing clock belong in the register, not only in
the contract; (4) state verification coverage exactly as Steven Mih worded it
for Section 9 of the common layer: the independent reading of the correction
vector covers commitments and memberships, not the anchoring; neither the
Rekor anchor nor the release signature has an independent reading yet.
