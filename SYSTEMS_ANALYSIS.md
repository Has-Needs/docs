# Systems Analysis: Has-Needs and Adjacent Architectures

**Status:** Non-normative systems analysis. The [V1 specification](./Has-Needs-Spec-v1.md) defines Has-Needs behavior; the [Paradigm Delta](./PARADIGM_DELTA.md) defines the premises for interpreting it. This page compares design purposes and architectural boundaries. It is not a feature scorecard, a claim that every system competes for the same use, or a proposal to replace Has-Needs' protocol with another system.

## Has-Needs as the reference point

Has-Needs is purpose-built for sovereign human coordination, with disaster response and recovery as a demanding use case and everyday utility as a continuation. The individual is the capable participant, not a record in a population inventory.

Its reference architecture is:

- **Small interaction grammar:** `[entity, relation, context]`, with the relation states `HAS`, `NEED`, and `WORKING`. Participants supply meaning; the protocol does not require one universal ontology.
- **Non-enumerable discovery:** relevant candidates can be surfaced within authorized scope without a global inventory or globally enumerated identity root. A person does not need to know another participant's address before a Has and Need can be matched.
- **Request-led interaction:** no general feed or unsolicited pursuit of nonrespondents. Discovery may suggest a candidate; people decide whether to proceed.
- **Private personal continuity:** one owner-held receipt history sits behind the Persona Manager. Context-specific personas mediate outward interaction without exposing the core chain or correlating other facets.
- **Evidence from completed exchange:** WORKING progress is kept in the Need-owned pending journal. Successful value exchange produces identical canonical receipts on the participating private personal chains; a match or promise alone does not.
- **External evidence with bounded meaning:** a completed Has-Need contract can preserve a permanent, jointly verifiable record of an external agreement or event the participants bring into the exchange, alongside any relevant outside attestation. The record establishes the integrity and provenance of what was signed, agreed, or attested; it does not by itself prove a physical event occurred exactly as described.

The V1 specification says that it does not currently specify interoperability with external blockchains. Any bridge to Cardano, Ethereum, or another chain would therefore be a future integration profile, not a current V1 guarantee.

## Holochain and hREA

### What they are for

Holochain is an application framework for agent-centric peer-to-peer software. A participant authors records to a source chain associated with a cell. Public data can be shared and validated in that DNA's DHT; entry content can also be private to its author. Holochain's own data documentation makes a critical distinction: **action records are public even when entry content is private**, and action headers identify the author. A private entry therefore does not make its action trail private.

Holochain does not prescribe a global user directory. An application can add registration and indexing patterns, though, and Holochain's own documentation describes such patterns as ways for participants to find one another. A direct remote call requires the target agent's address. Holochain also supports private direct calls, but those do not solve discovery of an unknown recipient by themselves.

hREA is an economic coordination toolkit built on Holochain. It implements Valueflows. In Valueflows, published offers and requests are **Proposals** that contain one or more **Intents**. The model is designed to describe resource flows, plans, commitments, and observed economic events. hREA is therefore not simply “Has-Needs on Holochain”; it implements a different coordination vocabulary and model.

### The architectural difference

An app could implement some Has-Needs-like behaviors on Holochain: contract logic, private entry content, capability checks, and matching code. The question is whether it can retain Has-Needs' full set of invariants while using Holochain's ordinary source-chain and discovery model.

For example:

- A direct remote-call design needs the counterpart's address first. That does not provide a practical way to ask for help from an unknown person without first making that person addressable.
- Publishing offers or requests can support discovery, but the app must provide a discoverable route to those objects. That is different from Has-Needs' requirement that people remain unenumerable while relevant matching remains possible.
- Private entry content does not hide the public author-linked action record. Has-Needs keeps its core receipt chain behind the Persona Manager and does not expose that record as a public activity trail.
- Holochain's DHT validation protects integrity of shared records under its rules. Has-Needs' reciprocal completion receipts and random chain-hopping are a different evidence and corroboration mechanism; neither mechanism should be described as proof of physical truth.

**Conclusion:** Holochain can host applications that reproduce individual functions. Its native architecture does not provide the same combination of a permanently abstracted personal core, unknown-person matching without addressability, network-level non-enumerability, request-led output, and private receipt-chain evidence. Adding application code can imitate pieces; it does not make the underlying action records private or turn address-first calls into Has-Needs discovery.

**Design chronology:** Om's account is that he approached Holochain developers with his design interests and tenets before Holochain developed along related lines. Has-Needs' origin and design history should be read in the project's [History](./HISTORY.md); this comparison does not treat Holochain as the source of Has-Needs' architecture.

**Sources:** [Holochain: Working with Data](https://developer.holochain.org/build/working-with-data/); [Holochain: Application Architecture](https://developer.holochain.org/concepts/2_application_architecture/); [Holochain: Calls and Capabilities](https://developer.holochain.org/concepts/8_calls_capabilities/); [Holochain: Identifiers](https://developer.holochain.org/build/identifiers/); [hREA project](https://github.com/h-REA/hREA); [Valueflows: Offers and Requests](https://www.valueflo.ws/concepts/proposals/).

## Cardano

### What it is for

Cardano is a public blockchain with an extended UTXO (eUTXO) model. Value is represented by discrete transaction outputs. Smart-contract validator scripts determine whether a locked output can be spent; transactions consume existing outputs and create new ones. Cardano documentation emphasizes the model's deterministic transaction behavior.

This is relevant to Has-Needs because the project has explored eUTXO and NFT concepts when thinking about condition-governed Needs and uniquely identified Has objects. The analogy has limits: Has-Needs' V1 describes a private personal receipt forest, not a public Cardano ledger, and it does not specify external blockchain interoperability.

### Where the architectures differ

Cardano records transactions and addresses on a shared public ledger. Public addresses are pseudonymous, not intrinsically private; transaction histories and patterns can be analyzed. An eUTXO contract can control whether a particular output is spent, but it does not supply Has-Needs' Persona Manager, non-enumerable matching, or request-driven interaction model.

A Cardano integration could potentially provide an external payment, asset, or transaction attestation for a Has-Need contract. That would be an interoperability design to evaluate. It would not make the Cardano address or transaction private, and it would not replace the private receipt-chain boundary.

**Conclusion:** Cardano's eUTXO model is a useful comparison for explicit contract conditions and value transfer. It is not a substitute for Has-Needs' human coordination, discovery, identity, and provenance architecture.

**Sources:** [Cardano: The Extended UTXO Model](https://developers.cardano.org/docs/get-started/technical-concepts/eutxo/); [Cardano: Addresses](https://docs.cardano.org/learn/cardano-addresses/); [Cardano Developer Portal: What Is a Blockchain?](https://developers.cardano.org/docs/developers/curriculum/fundamentals/what-is-a-blockchain/).

## Ethereum

### What it is for

Ethereum is a public, programmable blockchain. It uses an account-based state model; signed transactions change shared network state, and smart contracts are programs at public addresses that users and applications can call. Ethereum's public networks allow anyone to read and submit transactions.

### Where the architectures differ

Ethereum can execute publicly verifiable contracts and hold digital assets. Its public account and transaction model exposes addresses and activity on the shared chain. A contract can encode permissions or conditions for operations it controls, but it cannot govern copies of data after those copies have left its boundary.

Has-Needs instead treats the private core chain as the participant's evidence and authorization boundary, with outward facets controlled through the Persona Manager. Its contract semantics include participant-defined interaction, scoped disclosure, and reciprocal completion receipts; they are not reducible to a public smart-contract call.

An Ethereum interaction might serve as an external payment or attestation if a future Has-Needs integration defines how to bind it to an authorized Need and preserve the participant's privacy. The current V1 does not define that bridge.

**Conclusion:** Ethereum provides shared public computation and transaction state. Has-Needs provides sovereign coordination and private, reciprocal evidence. A smart contract can represent part of an agreement, but it does not supply Has-Needs' non-enumerable discovery and private personal-chain architecture.

**Sources:** [Ethereum: Transactions](https://ethereum.org/developers/docs/transactions/); [Ethereum: Smart Contracts](https://ethereum.org/developers/docs/smart-contracts/); [Ethereum: Networks](https://ethereum.org/developers/docs/networks/).

## Other systems worth analyzing

These are useful comparisons, but they do different jobs. They should not all be called competitors.

| System or layer | Why analyze it |
|---|---|
| **Valueflows / hREA** | The closest comparison from this discussion: shared economic vocabulary and resource-flow coordination, including Proposals and Intents. Assess optional translation without importing its ontology into Has-Needs. |
| **W3C DID and Verifiable Credentials** | Identity and credential formats. Assess how a credential or attestation could be presented through a Has-Needs persona without turning a DID into an enumerable identity root. |
| **IPFS and content-addressed storage** | Storage and retrieval of addressable content. Assess where an external artifact or attestation could live, separately from who has authority to access it. |
| **Hyperledger Fabric** | A permissioned consortium ledger. Compare organization-governed membership and shared records with participant-held private receipt histories. |
| **Reticulum, LXMF, and delay-tolerant networking** | Communications under intermittent, low-bandwidth, or austere conditions. Compare transport resilience separately from identity, matching, consent, and evidence. |
| **Emergency-management and humanitarian platforms** | Institutional coordination and common operating pictures. Existing analysis belongs in the separate competitive-landscape work; compare exact systems and evidence rather than treating all of them as one architecture. |

## Reading this analysis

A system may be useful to Has-Needs as a transport, credential issuer, payment rail, storage provider, or source of an attestation while remaining unsuitable as the authority for Has-Needs identity, matching, or receipt history. Interoperability should preserve the V1 boundary: no external service receives authority over a participant merely by carrying, storing, indexing, or validating information.
