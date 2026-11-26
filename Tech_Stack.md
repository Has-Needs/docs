# Has-Needs implementation profile and engineering roadmap

**Status:** Implementation guidance aligned to [V1](./Has-Needs-Spec-v1.md), not a claim of implementation conformance. Read the [Paradigm Delta](./PARADIGM_DELTA.md) for architectural interpretation. The protocol owns its identity, authorization, and receipt model; libraries and transports serve that model.

The tables distinguish adopted architectural boundaries from replaceable implementation candidates. An experimental library is not selected merely because it appears here. Current engineering work must demonstrate the behavior defined by V1 rather than redefine it through a chosen stack.

## Core implementation profile

| Function | Candidate approach | Status |
|---|---|---|
| Canonical encoding | CBOR / deterministic-capable binary representation | Candidate |
| Message signing/container | COSE or equivalent standard container | Candidate |
| Signatures | Ed25519 or another audited equivalent | Candidate |
| Recipient encryption | HPKE or high-level audited equivalent | Candidate |
| Owner-defined scope comparison | Multiresolution coverage sets, routes, regions, and locally selected community context | Baseline architectural matching path; no person-location input |
| Protected cross-party spatial comparison | HE, MPC, or PSI-based designs with bounded result release | Experimental research; no V1 construction or non-leakage guarantee |
| Hashing | SHA-256 or another established cryptographic hash | Candidate |
| Object identifiers | Random domain-separated 128- or 256-bit identifiers | Candidate |
| Group messaging | MLS where a community requires it | Optional |
| Rich local-first replication | DXOS/ECHO or another CRDT substrate | Experimental |
| Delay-tolerant relay | Store/carry/forward concepts from DTN / Bundle Protocol | Experimental |
| Community service shell | SmallWeb or equivalent lightweight local service layer | Experimental |

## Application layer

A reference client will likely use:
- TypeScript/React or equivalent for rapid UI work;
- WebGL/Canvas or another capable renderer for the globe and RGB Data Views;
- local storage or CRDT-backed state for offline-first interaction;
- accessible alternate renderers for text, speech, screen readers, terminal/SMS, and feature-phone gateways.

These are implementation choices, not protocol requirements.

## Transport

The same semantic objects should be able to cross multiple transports, including:
- Bluetooth / BLE;
- local IP and WebRTC;
- libp2p or equivalent peer transport;
- SMS or low-bandwidth gateways;
- radio / serial / constrained links;
- cloud relays where useful;
- human-assisted relay.

No transport becomes the authority for object meaning.

Invitations lead to the Has-Needs application, which creates the account required for interaction. Accessible channels operate through that participation model; an email agreement or standalone external wallet is not a substitute. The [UI Vision](./UI_Vision.md) defines the candidate views, refinement controls, and recovered visual-language boundary.

## Data and replication

### Description, identity, and authorization

Description, storage, permission, and proof have separate responsibilities:

| Component | Responsibility |
|---|---|
| OCA Capture Base and linked overlays | Describe fields, meanings, languages, formats, transformations, and sensitivity |
| Persona Manager | Maintain the private personal chain and separated personas; coordinate authorized projections and protocol actions |
| Need contract and authorization mechanism | Check recipient, purpose, permitted fields or predicates, duration, current grant, and authorized transitions |
| Contract-specific capability API | Return only the authorized field, predicate, proof, derivative, or live stream |
| DXOS/ECHO or another replica substrate | Persist and synchronize selected data within chosen storage-sharing boundaries |
| Pending journal and canonical receipts | Preserve authorized progress separately from successful-exchange evidence |

An OCA **Capture Base** describes structural attributes, such as shirt size or a voice sample; linked overlays add labels, units, mappings, transformation instructions, and sensitivity. These descriptions are distinct from a person's protected values and from permission to use them. The person begins with their own expression, dialect, or accessible modality. OCA descriptions can support interpretation without imposing compulsory starter categories or requiring standardized labels before exchange.

A sensitive overlay flags an attribute; the Persona Manager and authorization mechanism enforce the grant. Structural description, semantic context, persona sensitivity, contract-specific projection, and provenance are conceptual Has-Needs layers—not a claim that each is a standardized OCA overlay type. Disclosure is not a compulsory sequence: a recipient can receive a shirt-size predicate without first seeing the person's name, picture, or address.

### A narrowly authorized data exchange

A clothing vendor can express a Need to learn whether an offering fits size M. The owner can authorize `shirt_size_is_M = true` for that vendor, purpose, and duration without releasing raw measurements, hair color, other personas, or the source file. The Need-owned journal preserves the accepted scope and progress; only successful value exchange yields reciprocal receipts. A stronger attestation or a numerical measurement requires a further or amended authorization, not inference from the earlier permission.

The converse also works: a participant offers an audience-reach predicate as a Has under a professional Persona. A platform-issued attestation can support the claim without exposing followers or civil identity. Permission to promote a product is a separately scoped use, not blanket account access. OCA describes the request; it does not grant permission or prove that the claimed audience exists.

### Provenance and derivatives

Keep independent, linked references for:

- the origin claim and protected source artifact;
- the source's version-specific integrity commitment;
- any issuer, witness, measurement, or qualification attestation;
- transformation lineage from source to derivative;
- the recipient-specific scope, output, purpose, and duration grant;
- authenticated revocation or supersession affecting future controlled use;
- authorized pending events and the final successful-exchange receipt.

A schema hash, source signature, transformation record, and consent grant establish different propositions. A view can show permitted provenance for a derived voice or likeness without exposing the source recording. Cryptographic integrity does not automatically establish authorship, physical truth, lawful ownership, or a legal remedy.

## Replication is not consent

DXOS/ECHO is an optional CRDT-backed store for offline work and selected collaboration. Its Spaces are storage-sharing boundaries, not field-level Has-Needs contracts. Do not replicate an entire unencrypted personal capture record merely to disclose one permitted field. Owner-private sources, encrypted payload partitions, and per-recipient projections must preserve the narrower grant. DXOS HALO/MESH can support devices and transport without becoming Has-Needs' personal identity authority or ledger.

A recipient-readable plaintext replica is already disclosed and may not be retractable. A common public key, replication handle, stable owner identifier, or global chain pointer must not silently correlate separate personas. Recipients receive specific authorized projections and receipt-linked evidence rather than direct access to the private chain.

Storage can use a local filesystem or embedded database, CRDT replication, appropriately scoped content-addressed objects, participant-chosen backups, or semantic Friend-node caches. A hash cannot reconstruct lost payload bytes: retention, redundancy, retrieval, and capacity need explicit profiles. An isolated VM per Need remains an unselected candidate.

### Live access and revocation

A bounded API checks the recipient and effective grant on each controlled request and returns only the authorized projection. A signed standing declaration can withhold default permission for protected identity use; a discoverable Has or matching Need is not an access grant. Revocation ends future controlled access under the effective policy, not copies already exported. Offline implementation must define leases, caching, revocation propagation, replay prevention, and reconnection so stale replicas cannot indefinitely supply new values under an obsolete grant.

A Community can obtain a communications-storage stream through the same permission mechanism. The Community selects responsible parties and grants; storage custody does not expand reading or execution authority. Owners of pooled Needs may explicitly publish outstanding unmet Needs as a Community datastream. Existing transparency policies govern publicly funded exposure; citizen exposure remains anonymous. Pooling and public funding do not create automatic publication permission.

## Journals and receipt finalization

The Need-owned pending journal preserves accepted commitments and authorized progress. WORKING has no receipt-chain effect; its assets remain committed and unavailable for ordinary matching. Waiting, cancellation, and contract-authorized expiry produce no failed receipt or automatic penalty. A smaller accepted amount requires cancelling the original contract and creating a new correct-amount contract, preserving actual custody. Recreating a committed asset to evade its binding risks inconsistent records and grey-list anomalies; ordinary non-completion does not itself establish such a discrepancy.

Only successful value exchange produces canonical reciprocal receipts. Implementation must coordinate identical receipt content, per-contributor disclosure choices, readiness for the same version, simultaneous finalization, mutual verification, and recovery from interruption. Participant-local chain pointers may differ. Background storage replication alone is not receipt finalization. See the [WORKING guide](./WORKING_CONTRACTS_AND_DELEGATION.md) for the operational sequence and [V1](./Has-Needs-Spec-v1.md) for the normative requirements.

## Trust Kernel

The reference implementation should include a minimal Trust Kernel whose behavior and
update rules are directly inspectable.

Kernel update experiments should support:
- exposing a version/fingerprint during ordinary interactions;
- detecting stale or divergent kernels;
- delaying remediation until the next random eligible peer encounter;
- receiving a candidate kernel from that peer;
- locally validating the candidate before activation;
- retaining the prior working kernel if validation fails.

The supplying peer is a distribution path, not a root of trust. Specific validation,
reproducible-build, signing, or community-release mechanisms remain implementation
questions until the V1 kernel format is frozen.

## Trust and verification

The reference implementation should support:
- bilateral canonical receipts;
- chain consistency checks;
- live presentation of chain-hop relationship evidence without storing a trust score;
- the V1 chosen eight-hop reference depth;
- lower policy-selected hop thresholds when explicitly accepted;
- optional class-specific attestations for high-risk exchanges.

Trust vetting is live evidence presented to the participant; it is not a stored reputation score.

## Cryptography status

**Default geographic matching uses dynamic spheres of possibility, not exact position comparison.** A Need's coverage may expand when a complementary Has—for example a rental truck—extends feasible pickup range; the owner does not need to move or publish personal coordinates. Local proximity-community contexts and previous successful exchange pathways receive strong default relevance in discovery and routing, with outward expansion allowed. Multiresolution geographic regions and compact semantic deltas are candidate encodings, not imposed coordinate tilings or a fixed wavelet transform.

**Private geographic matching is not solved by encryption alone.** Homomorphic encryption can support arithmetic over encrypted coordinates but not by itself private threshold decisions, key agreement among mutually sovereign participants, safe result disclosure, or defenses against inference through repeated queries. HE/MPC/PSI compositions require a defined threat model, leakage analysis, performance budgets for constrained devices, and independent cryptographic review.

A reference implementation should first test overlap and ranking of authorized scope sets, including dynamic scope expansion/contraction and local-community-first discovery without lock-in. It should also test that actual position is never serialized into shared objects, routing rinds, pending journals, canonical receipts, or owner-independent query APIs. It should then assess adversarial repeated proximity probes, colluding counterparties, and physical/transport side channels. Failure to meet the privacy boundary requires deferral or owner-controlled coarse applicability rather than falling back to precise disclosure.


No proprietary or unpublished cryptographic construction is part of the V1 requirement.

The cryptographic implementation remains modular. Candidate constructions are evaluated against their defined security properties, performance, independent review, and compatibility with sovereign disclosure.

## Jitterbug topology research profile

The [independent Jitterbug specification v0.3](https://github.com/om-design/JitterbugNetworkTopology/blob/c2543a277b644175091c4bec3051abc875a423fd/SPECIFICATION.md) defines the reference architecture: economical resting connectivity, obstruction-responsive local expansion, a message-carried propagation instruction, independent contraction and retained connection experience. Has-Needs V1 §30 defines its relationship to permission-scoped semantic routing. The topology requires no supervisory infrastructure or global network map. It does not create contacts that are physically unavailable.

Connection counts, timers, precise obstruction detection, renewal, duplicate handling, connection-establishment semantics and encoding are open engineering decisions. Earlier geometric proposals, including graduated expansion, are unselected alternatives. Evaluate enabled relationships separately from actual contacts, forwarding volume and scan activity; distinguish topology history from semantic resolution history. Use the [independent research plan](https://github.com/om-design/JitterbugNetworkTopology/blob/c2543a277b644175091c4bec3051abc875a423fd/RESEARCH_PLAN.md) for isolated topology evaluation. Full Has-Needs experiments should additionally include ordinary background traffic, prioritization of live coordination, permitted semantic discovery and privacy boundaries. No uninterrupted-service, infinite-scalability, patentability or energy-efficiency claim is established by the topology description.

## Engineering milestones and exit checks

The architecture is a stable reference; encoding, concurrency, recovery, cryptographic profiles, and empirical outcomes still require engineering evidence. Work is milestone-based rather than a dated feature promise.

| Milestone | Work and exit evidence |
|---|---|
| Freeze an implementation profile | Specify object identifiers, canonical serialization/signing, journal ordering and replication, retention, and Trust Kernel fingerprint format. Independent implementers can follow the profile without guessing from legacy code. |
| Demonstrate the minimal exchange | Exercise a Need creator, Has provider, and optional semantic Friend relay through discovery, mutual acceptance, progress, independent readiness, and identical successful-exchange receipts. Show owner-local Has/Need/WORKING views and traces under intermittent connectivity without a central inventory. |
| Implement accessible interaction | Demonstrate the supplied visual controls, full/medium/small candidate shelves, inspectable evidence, and equivalent nonvisual/low-bandwidth participation. Recover the original contract artwork and inventory before reconstructing its official vocabulary. Data Stories and advanced custom contracts remain optional. |
| Exercise commitment and custody failures | Test receipt-free waiting/cancellation; cancellation plus a new contract for reduced amounts; overlapping bindings completing out of acceptance order; missing goods at shipping cutoff; pooled delegates versus individual recipients; and actual custody through release. Try duplicate assets and false Hases without equating ordinary failure with tampering. |
| Exercise authority and continuity failures | Test owner/delegate overlap, revocation and expiry under partition, creator absence, member departure, storage limits, subgroup-to-parent disclosure, key/device loss, journal convergence, and missing copies versus real canonical hash discrepancies. Changes to a proposed receipt must invalidate stale readiness. |
| Evaluate Jitterbug and adapters | First demonstrate the two-state topology with observable connection expansion and contraction, message-carried countdown and retained experience under a declared reference profile. Then test minimal network/semantic rinds, duplicate suppression, TTL, store/carry/forward, fast/slow planes, semantic Friend caches, constrained BLE and at least two adapters. An opaque Need must reach a plausible Has through an intermediary unable to read its protected payload. Record resource use, failed delivery, aggregate expansion and privacy leakage. Keep the exact engineering profile and experimental evidence separate from architectural requirements. |
| Validate field usefulness | Compare at least one emergency and one ordinary-use workflow: useful resolution time, completion, data disclosed, direct versus institution-mediated coordination, partition recovery, consented aggregate quality, accessibility, and perceived agency. Publish favorable, null, and adverse results. |
| Harden and assess conformance | Select independently reviewed cryptography; test key rotation/recovery, downgrade protection, reproducible Kernel validation, repeated-query and traffic leakage, collusion, network suppression, ontology poisoning, and risk-specific abuse/Sybil resistance. Profile constrained devices and optional quantity-aware contracts. Claim conformance only against a versioned profile with reproducible results. |

### Deployment progression

Begin with controlled simulations of edge cases and failure recovery, then supervised exercises with emergency-management practitioners under realistic stress and resource limits. Use bounded ordinary-use and preparedness pilots to establish operational evidence before emergency deployment. Exercise success is evidence for the next evaluation stage, not proof of disaster effectiveness. An exercise venue or earlier proposed collaboration is not a confirmed partner, committed schedule, or completed deployment.

### Projection and permission checks

A candidate implementation should demonstrate these specific negative cases:

- Requesting shirt size does not release adjacent fields or a whole capture record; asking for more detail requires new scope.
- Two personas cannot be silently linked through proof identifiers, schema handles, replication metadata, or receipt references.
- OCA sensitivity labels and membership in a shared DXOS Space do not authorize otherwise protected values.
- An audience-threshold or derived-voice proof reveals the approved fact and provenance, not followers or undisclosed source recordings.
- Revoked live streams reject further controlled requests under the effective policy; reconnection does not revive a stale grant, and the UI does not promise erasure of exported snapshots.

Normative conformance cases are in [V1](./Has-Needs-Spec-v1.md). Hypotheses, comparative studies, and economic evaluation belong in the [white paper](./HAS_NEEDS_WHITE_PAPER.md), not in claims that a library selection has already validated the system.

## Versioning and dependencies

V1 defines the architecture; an implementation remains experimental until relevant conformance evidence exists. Candidate tools such as DXOS, libp2p, IPFS, SmallWeb, OCA implementations, or cryptographic libraries remain replaceable unless explicitly adopted in a versioned profile. An adapter, storage copy, or hosted process does not acquire participant authority.

- [OCA Technical Specification](https://oca.colossi.network/specification/): Capture Base, linked overlays, sensitive metadata, SAIDs, and format/label semantics.
- [OCA Introduction](https://oca.colossi.network/guide/introduction.html): content-centric, cryptographically linked schema and semantic layers.
- [DXOS/ECHO introduction](https://dxos.org/docs/echo/introduction/): local-first replication, offline writes, and storage-sharing boundaries.
