**HAS-NEEDS**

**Specification V1**

*A sovereign protocol with network-level non-enumerability for discovering and preserving
successful state transitions*

**VERSION 1 STANDARDIZATION REVIEW DRAFT — NOT PUBLISHED; IMPLEMENTATION CONFORMANCE VALIDATION PENDING**

November 2026

**Core proposition**

**Has-Needs is not a system for describing resources.  
It is a system for discovering and preserving successful state
transitions.**

**Architectural reduction.** After more than fifteen years of examining humanitarian, civic, social, and commercial interactions, the semantic data triplet—`[entity, relation, context]`—coalesced these scenarios into one small grammar. Only `HAS`, `NEED`, and `WORKING` are protocol relation states. The four explanatory elements—sovereign individual, Has, Need, and Community—describe participants and propositions, not four relation states. The reduction removes the need to pre-build distinct interaction categories and makes new uses composable rather than exceptional.

# Document status

**Document authority.** V1 is the normative Has-Needs architectural specification. This standardized edition incorporates the author's decisions adopted on 20 November 2026, with the Jitterbug topology alignment adopted on 26 November 2026 and the foundational tenets and architectural assurance clarification adopted on 2 December 2026; it does not assert implementation conformance. It defines an independent, sovereignty-first protocol for human exchange, including its architectural invariants, implementation expectations, and areas requiring validation. Its transport, storage, cryptography, and application framework choices remain replaceable; proposed human outcomes remain subjects for participatory evaluation.

The [Paradigm Delta](./PARADIGM_DELTA.md) explains this architecture without importing conventional software assumptions. It interprets the normative requirements stated here rather than establishing another architecture. [Agent instructions](./AGENTS.md) define the reading order and update discipline.

**Design discipline.** The specification distinguishes enduring architectural properties, requirements for conforming implementations, and open or replaceable engineering decisions. Validation of an implementation and evaluation of human outcomes are separate tasks.

**Foundational tenets.** Absolute personal sovereignty; personal location is permanently secret; no personal information is ever exposed without specific authorization, regardless of complexity; each individual independently determines what constitutes value; trust derives from correspondence with reality, not agreement alone, and contradictions must remain detectable. Specific owner-authorized disclosure remains bounded to its purpose; no general location retrieval is authorized. The [Paradigm Delta](./PARADIGM_DELTA.md#2-four-continuous-design-lenses) establishes four continuous design-review lenses: architectural integrity, biomimetic principles, designed emergence, and prosocial and sociological implications. Apply each to material design proposals, distinguishing intended outcomes from observed results.

## Reader map

| **Part**   | **Purpose**                                         | **Primary audience**                                           |
|------------|-----------------------------------------------------|----------------------------------------------------------------|
| Part I     | Geographic-information foundations, Haiti turning point, core architecture, designed prosocial emergence | Humanitarian practitioners, funders, general technical readers |
| Part II    | Normative architectural invariants                  | Architects, reviewers, standards readers                       |
| Part III   | Core object and transaction model                   | Distributed-systems engineers, protocol implementers           |
| Part IV    | Ontology, matching, discovery and non-enumerability | Semantic systems, information architecture, privacy            |
| Part V     | Persona Manager, OCA and cryptographic boundaries   | Security/privacy reviewers                                     |
| Part VI    | Transport, Jitterbug and semantic Friend nodes      | Networking and constrained-device engineers                    |
| Part VII   | Communities, communication and project coordination | Product, UX, collaboration systems                             |
| Part VIII  | Security, recovery and graceful degradation         | Adversarial reviewers                                          |
| Part IX    | Reference prototype profile and test plan           | Builders and evaluators                                        |
| Appendices | Schemas, flows, glossary and references             | Implementation and citation support                            |

## Normative vocabulary

The capitalized terms MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY follow BCP 14 (RFC 2119 and RFC 8174) for implementation conformance and authorization or security boundaries. They express Has-Needs design requirements, not IETF standardization status. Unselected cryptographic constructions and hypotheses about human outcomes are identified separately.

## Has-Needs conceptual glossary

These definitions describe Has-Needs behavior, not merely analogies to existing platforms. A familiar term does not import an external system's authority, business model, or assumptions. See [the Paradigm Delta](./PARADIGM_DELTA.md) for common misreadings and their corrections. Normative rules and detailed schemas in the numbered sections govern over these short explanations.

| Term | Meaning in Has-Needs | Do not confuse with |
|---|---|---|
| **Sovereign participant** | A person or other authorized entity originating its own Has, Need, permissions, and participation evidence. | An account owned by a platform or a compulsory government identity record. |
| **Has** | A participant-originated statement of something available to contribute, including capability, knowledge, care, goods, or other value. | A centrally inventoried asset or a transferable cryptocurrency by default. |
| **Need** | A participant-originated, executable proposition defining what is sought and the conditions for satisfaction; its contract is the executive function. | An institutional service ticket, passive database row, or an admission of helplessness. |
| **WORKING** | The relation entered after participants mutually accept a match, temporarily removing the committed objects from ordinary matching while agreed terms execute. | A fourth object type, an autonomous workflow engine, or proof of completion. |
| **Match candidate** | A possible fit found or suggested by discovery tools, including AI. | A decision, reservation, or binding assignment. People choose whether to accept. |
| **Need authority** | The authorization path through which a Need accepts commitments and permitted state changes. Its owner is the primary recipient of updates, subject to accepted collective-pool terms. | A global scheduler, an institution's presumed power, or an offline provider's unilateral assignment. |
| **Pending journal** | Need-owned evidence of accepted commitments, contract-relevant events, and associated communications during WORKING. | A separate mediator, universal transaction log, or automatic completion merely because progress was reported. |
| **Completion / canonical receipt** | Successful value exchange under the accepted Need's terms, recorded in identical canonical receipts on all required personal chains. | A proposed match, mutual Ready alone, payment settlement, or a unilateral declaration. |
| **Personal chain / forest of chains** | Each participant's independently held continuity of completed receipt evidence; collectively, many such chains form a forest. | A public blockchain, one global ledger, or unrestricted browsing of other people's histories. |
| **Persona Manager** | The participant-side authority for identity facets, scoped disclosure, permissions, and authorized presentation of evidence. | A platform account manager or identity broker. |
| **Permission token / contract** | Verifiable, bounded authorization for a particular information use or exchange, under the relevant recipient, purpose, scope, and duration. | A blanket privacy-policy checkbox or automatic legal determination. |
| **Attestation** | A scoped statement made by a party competent to assert a particular fact, presented under applicable permissions. | Ownership of the person's identity or automatic legal acceptance of the statement. |
| **Community** | Any voluntarily constituted grouping for a relationship, purpose, or coordination, whether local or geographically dispersed. | Necessarily a neighborhood, municipality, institution, or compulsory membership. |
| **Collective pooled Need** | Participants join agreed collective terms that can authorize a representative to accept fulfillment for the pool. | Mere sharing of a Need, or the transport of multiple individually controlled items. |
| **Consolidated logistics** | Separate owners coordinate transport or other practical handling of their items under agreed responsibilities. | Delegation of the owners' acceptance authority to the carrier. |
| **Trust vetting** | A permitted, live examination of relevant reciprocal relationship evidence and chain-hop paths. | A stored numerical reputation score or central trust registry. |
| **Ontology** | Evolving, human-interpretable labels and relationships informed by what exchanges have worked. | A fixed authoritative classification of people or objective truth. |
| **OCA / Data View** | Owner-controlled overlays and selectively exposed projections of information for particular purposes. | Copying an entire private record into a shared database. |
| **Portable evidence** | Receipts and authorized attestations whose integrity and provenance can be verified across institutional and national boundaries. | Automatic legal admissibility, factual infallibility, or recognition of professional credentials. |
| **Designed emergence** | Deliberately arranging a small set of mechanisms so useful social capabilities arise through participants' voluntary interactions. | An AI choosing outcomes, an unplanned accident, or a collection of separate institution-specific apps. |

**Reading rule:** Has-Needs supplies a sovereign coordination and reciprocal-evidence layer. It is not designed to displace banks, payment networks, public agencies, courts, or other existing infrastructure, nor to mediate every disagreement. Those institutions can participate under the same Has/Need/WORKING grammar.

# Part I - Introduction

## 1. Geographic information, human agency, and the Haiti turning point

Has-Needs emerged from decades of observing how people, places, institutions, and social relationships work together—and what happens when a support structure fails. Its founder's childhood trauma, time in foster care, and experiences with caregivers made the importance of having a voice unmistakable. Early conversations with his mother about the social changes of the 1960s and 1970s gave that confusion a direction: question how society works and whom it serves. Across cultures and communities, in travel and reading, and through work as a paramedic, the recurring questions became: **Who can speak? Who is heard? What helps people act together? What happens when this part of the system breaks?** Buckminster Fuller's work and a longstanding interest in geographic information reinforced that systems perspective.

Geographic information had already become a practical design field. Before Haiti, the founder followed GIS-based disaster reporting and worked with Greg Gollberg in Idaho on a GIS fire-prediction environment. He was also exploring GIS as a way to represent individual human Needs—not merely geographic hazards or institutional assets.

**In 1996–97**, while developing a handheld wind sail meant to make outdoor activity enjoyable and connect that experience with environmental awareness, he spoke with aeronautics researcher **Ilan Kroo**, who had previously worked at NASA Ames. He proposed draping satellite imagery onto a globe so people could see environmental conditions and choose where to travel or avoid. Kroo responded positively, and the founder regards this conversation as the inspiration for **NASA World Wind**. NASA's public history dates World Wind development to **2002** and its release to **2004**; the influence of that earlier conversation is recorded here as the founder's firsthand account.

**In 2006–07**, the founder built a **NASA World Wind plugin** that could ingest CSV files and display geographic data through icons and color. He submitted the **finished project, World Wind plugin, and a demonstration to the Millennium Development Goals-themed Imagine Cup**, identifying that event as the submission destination. The original entry materials and precise submission date have not yet been recovered. This work provided a concrete, extensible way to visualize many kinds of information in geographic context and anticipated Has-Needs' use of the globe as a literacy-accessible human interface.

Cryptography and the emerging ideas behind blockchain suggested a practical way to protect individual continuity and participation independently of institutional identity systems. That insight became the foundation of Has-Needs' own sovereign architecture, without connection to any existing blockchain.

### The Haiti turning point

The 2010 Haiti earthquake response and associated hackathons brought these ideas into focus. The founder encountered an exceptional concentration of humanitarian professionals, researchers, academics, and technologists, with considerable capacity to mobilize resources. **They were also struggling with a fundamental information shortage.** He watched people search urgently for institutional databases that might tell them what was actually happening on the ground.

He proposed a direct source: **invite people in Haiti to call in and report what they knew and needed**. By his first-hand account, everyone in the room laughed. He was told that citizen reports could not be trusted—not as a limited caution concerning particular reports, but as an accepted institutional rule applying across levels and functions of humanitarian response. The force of that consensus was the revelation: **ordinary people were excluded as trustworthy sources by default, even while responders desperately needed the information only those people could provide.**

An important practical artifact nevertheless emerged from the discussion. A mechanism was created for incoming citizen messages; reports were translated, categorized, and incorporated into the general Needs information system. The founder identifies that work as a direct outcome of his suggestion. The broader proposal—to secure individuals so they could retain ownership of their knowledge and participate directly in matching, decisions, commitments, and resolution—was not adopted there.

That distinction exposed the problem Has-Needs addresses: **a system can collect information from citizens while still refusing to treat them as sovereign participants.** In the founder's assessment, the underlying presumption against direct citizen-reported information has remained influential across institutional response, despite some localized initiatives that take a different approach. Rather than asking institutions simply to trust unverified assertions, Has-Needs makes individual participation possible through sovereign claims, scoped disclosure, mutual agreement, verifiable recorded events, and reciprocal evidence.

The breakthrough was recognizing that technical capability and professional expertise could not, by themselves, overcome a model in which the affected person remained only an input to institutional decision-making. Securing the individual made a different architecture conceivable. That realization galvanized Has-Needs.

The founder's formal studies also served the design. He took **emergency-management courses at Capella University in 2009**. After a post-Haiti earthquake forum at **UMass Boston**, he chose an academic path expressly to advance Has-Needs, graduating in **2013 with dual degrees in psychology and sociology**. His curriculum emphasized **trauma, Indigenous studies, and epigenetics** to inform an architecture in which sovereignty, agency, community participation, and resilience are foundational rather than incidental. These inquiries complemented decades of earlier social-justice, environmental, and geospatial work and more than 15 years of dedicated Has-Needs development since Haiti. See [Origins and Development History](./HISTORY.md).

In parallel, he spent years studying cryptography and evaluating successive **Web3, blockchain, and interchain** technologies against the requirements of Has-Needs. He concluded that none of the architectures he examined supplied the whole sovereignty-first design. Their reusable ideas informed Has-Needs' own independent object, contract, and reciprocal-receipt model. Beginning in **2022**, he also investigated **generative AI** as a tool for semantic assistance and accessible interaction. **Work with Perplexity helped him discover Has-Needs' `[entity, relation, context]` triplet**, a pivotal transition that supplied a shared semantic grammar for diverse human interactions after years of independent inquiry. See [Origins and Development History](./HISTORY.md) for the wider range of intellectual and practical influences. The architecture continues to assign consequential state transitions to explicit participant authorization and protocol validation, not to an AI model.

**AI-assisted development methodology.** The founder used generative AI as an interdisciplinary research partner to examine other distributed-ledger security models, test assumptions about technical workflows, and identify ways to preserve their useful protections within a novel, independent protocol. Systems thinking and iterative simplification remained human-directed; AI expanded the technical knowledge available for evaluating alternatives. The full account appears in [Origins and Development History — AI-Assisted Research and Architectural Development](./HISTORY.md#ai-assisted-research-and-architectural-development).

### 1.1 Voice, information flow, and resilient cooperation

When people must report through a hierarchy, first-hand information is summarized, prioritized, and condensed at each step. The details necessary for a particular person's safety or successful exchange may disappear before action returns down the chain. Institutions can organize large-scale resources, but they need not be the compulsory path through which every person becomes visible, every Need is expressed, and every response is authorized.

The human capability sometimes called *agency* is easier to recognize in ordinary words: **I can speak. I can choose. I can contribute. I can cooperate.** These capacities can help people endure traumatic experiences and find their way through recovery. They matter in everyday life as well: relationships, insecurity, marginalization, institutional encounters, and unexpected disruptions can all threaten a person's sense of control. Reciprocal, place-rooted social systems—including many Indigenous traditions of shared responsibility—offer a model of individuals remaining respected within mutual-care communities, rather than becoming anonymous units at the bottom of a reporting hierarchy.

Has-Needs gives each sovereign participant a direct way to express Needs, offer capabilities, negotiate commitments, and retain reciprocal evidence. Geography and locally successful relationships guide useful discovery. Secure communication, selective disclosure, and the person's own history make direct participation technically practical. Organizations, agencies, and communities can join these interactions and coordinate collectively, without taking ownership of the individuals or their information.

This is the architecture's starting point: **the individual is a capable participant in the system, not merely a data source feeding it**.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Foundational aim<br />
</strong>Mitigate trauma and support recovery by protecting every person's voice and ability to act, enabling direct, sovereign cooperation in everyday life and crisis.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 2. The smallest human grammar

Has-Needs begins with a minimal semantic triplet: `[entity, relation, context]`.
The `relation` field has exactly three protocol states: `HAS`, `NEED`, or
`WORKING`. A person or other sovereign participant can say, in effect,
“I need this” or “I have this.” A Need specifies a desired outcome and may
seed the ontology by stating what would count as an acceptable match. A Has
states an available capability or resource. When one or more Has and Need
objects are mutually accepted into an exchange, their relation becomes
`WORKING` for the duration of that binding. Reasoning and discovery tools
propose candidate matches; the human participants choose whether to proceed.
A separate, authorization-checking protocol mechanism—not the AI—performs
state changes, preserves accepted commitments in the pending journal, and records
successful value exchanges in identical personal-chain receipts.

**The interface is provided; meanings originate with the participants.** Accessible graphical controls and a defined set of basic contract actions support giving, receiving, and exchange without requiring written language or preset institutional categories. Each participant supplies the meaning of their Has or Need; locally relevant ontology grows through authorized relationships and evidence of completed exchanges (§14). Custom contracts can extend the basic actions; adoption as an official primitive requires an explicit protocol decision (§13).

I NEED THIS.  
I HAVE THIS.  
WE AGREE.  
WE EXCHANGE.  
WE REMEMBER WHAT WORKED.

## 3. Plain-language trust model

Has-Needs distinguishes context-appropriate uniqueness and continuity from disclosure of civil identity. Participants present only the attestations and personal context authorized for a particular interaction. Scoped semantic routing helps requests encounter compatible capabilities without a centralized inventory. Accepted commitments retain a pending history; successfully completed value exchanges yield identical participant-held receipts. A secure wrapper and explicit authorization govern disclosure of protected content. Cryptographic construction, operational assurance, routing performance, and adversarial behavior require validation at the relevant risk level.

## 4. From recovery to sustainability

**The purpose of Has-Needs is trauma mitigation through empowerment, with faster recovery as a desired human outcome.** A person who can make decisions, communicate needs, contribute capabilities, and retain meaningful relationships has practical ways to regain control and participate in their own recovery.

Trauma is not confined to formally declared disasters. A person's ordinary life may include instability, loss, exclusion, coercion, institutional neglect, or other experiences that overwhelm their available support. Has-Needs therefore begins in everyday life. Its sovereign interactions, local relationships, and continuity of shared commitments are useful before, during, and after acute disruption. The same architecture serves resilience, sustainability, governance, research, commerce, finance, mutual aid, agriculture, logistics, and ordinary projects.

Disaster is a revealing and demanding test of the architecture, not a separate mode that must be activated and later retired. Agency, connectedness, personal and community efficacy, and meaningful participation remain valuable throughout the continuum. Whether the design measurably reduces trauma or speeds recovery is an important subject of participatory evaluation.

**Local relevance precedes global reach.** Conventional web-platform experiences commonly begin with a global service, its index, and its accounts; participants then search for nearby relevance within that provider's system. Has-Needs reverses the starting point: sovereign participants, proximity communities, permissioned relationships, and locally accumulated evidence of completed interactions constitute the immediate coordination environment. Relevant Has/Need propositions propagate outward across chosen scopes when necessary, without any platform acquiring ownership of identities, locations, or relationships. This is an architectural inversion of centralized service discovery—not a claim that Internet transport itself lacks geographic routing.

A shared grammar also extends the accountability of commerce to domains
where commitments can be hard to inspect. When a vendor, municipality,
or humanitarian organization accepts a Need into `WORKING`, the agreed
deliverable, timing, and outcome can become visible to authorized
participants. An accepted promise is distinguishable from completed work;
a completed exchange leaves verifiable evidence. The protocol does not
force anyone to accept a request or substitute for legal enforcement.

## 4.1 Designed prosocial emergence and trauma-informed architecture

Has-Needs combines geographic-information and systems perspectives with longstanding study of trauma and social exclusion. **Its design examines desired prosocial endpoints—such as preserving people's voice and capacity to act, mitigating trauma, and strengthening resilience—then works back to the minimal primitives that allow those behaviors to emerge naturally.** The minimal grammar, sovereign boundaries, mutual commitments, outcome evidence, and voluntary community formation are expressions of that method. These mechanisms apply in ordinary life as much as in exceptional crises; the intended human effects remain hypotheses to assess.

**Foundational tenet: Sovereignty is the foundation of resilience.** People and communities need meaningful authority over the decisions, information, relationships, and resources that affect them. Has-Needs begins by securing each participant's ability to choose, act, and share on their own terms. From this foundation, people can create and enter collective spaces by mutual consent, undertake explicit commitments, and build shared capacity without transferring ownership of themselves to an intermediary. Sovereignty is not isolation: **it makes genuine interdependence possible because cooperation becomes a choice rather than a condition of submission.**

**Protecting Indigenous wisdom and traditional knowledge is a central application of sovereign participation.** The people and communities who hold such knowledge retain authority over whether, how, and to whom it may be preserved, taught, shared, withheld, or used under their own cultural protocols. An individual persona's disclosure permission must not be treated as authority to release knowledge governed collectively.

Indigenous peoples' political, cultural, and territorial sovereignty is not interchangeable with an individual's control of digital identity or data. Has-Needs respects these distinct forms of self-determination: existing communities retain their own legitimate authority and cultural governance, while the protocol gives participants sovereign tools for consent, bounded delegation, cooperation, and reciprocal evidence. Participation does not silently transfer personal authority to a community, nor confer community authority on a platform.

**Designed emergence** means ordinary interactions are arranged to make constructive social behaviors accessible, legible, and useful without imposing a central definition of virtue. Reciprocity, diligence, honest commitments, connection, self-determination, belonging, and collective efficacy are intended to strengthen the human conditions that help people withstand adversity and recover. These are design hypotheses to test through lived experience and research.

| Architecture and mechanism | Intentionally encouraged human or social effect |
|---|---|
| Person-first sovereignty, context-dependent uniqueness, Persona Manager | Control of boundaries and freedom to participate without wholesale identity disclosure |
| Symmetric sovereign Has and Need claims | Reciprocity; recognizing disaster-affected people as holders of knowledge and capability, not only beneficiaries |
| Voluntary mutual acceptance into `WORKING` | Deliberate commitment, diligence, and respect for others' time and expectations |
| Need-owned pending journals and identical final receipts | Accountability through accepted obligations and verifiable outcomes rather than externally assigned reputation |
| Live chain-hop vetting, visible relationship geometry, grey-list integrity flags | Informed trust and caution grounded in reciprocal evidence instead of scores |
| Human-curated ontology informed by completed exchange | Recognition of local knowledge, cultural context, and paths that have actually worked |
| Purpose-scoped communities, sub-communities, and permissionless regrouping | Connection, belonging, collective efficacy, and spontaneous mutual aid |
| Heavily weighted proximity-community discovery and interaction history | Locally relevant cooperation and strengthened community efficacy without a platform-owned social graph |
| Direct citizen-to-governance Needs and visible accepted obligations | Citizen agency, observable service bottlenecks, and pressure toward responsive administration |
| Local-first transport and graceful degradation | Continued ability to act without dependence on distant institutions or infrastructure |

These behavioral effects are **deliberately sought**, but the protocol does not diagnose character, infer moral worth, or compel participation. Pending evidence makes responsibility legible without proving blame. Chain-hop relationships disclose contextual history without creating a universal trust score. A canonical receipt records agreed claims and exchange; it does not automatically validate physical truth or later safety. Declining a match, withholding identity, and leaving a community are ordinary exercises of sovereignty.

The same successful exchange can resolve a Need, establish reciprocal evidence, enrich a local map of what worked, and furnish the basis for a new voluntary relationship. Geographic matching furthers this goal without requiring someone in crisis to make their actual whereabouts discoverable. No intermediary needs to own that relationship. This social consequence is part of the architectural purpose, not a coincidental aftereffect.

**Has-Needs influences behavior by making sovereign cooperation easier, not by commandeering attention or choices.** There is no behavioral dossier, engagement-optimized feed, or institutionally imposed reputation. Consent, proportional disclosure, and the right to refuse are preserved.

Field research must distinguish architectural conformance from psychosocial outcomes, including whether participants experience greater agency, dignity, belonging, effective reciprocity, and appropriate confidence—and whether any adverse or exclusionary consequences emerge. Participatory evaluation with disaster-affected and historically excluded communities is essential.

# Part II - Architectural invariants

These invariants describe Has-Needs as designed. They explain why its capabilities coexist rather than prescribe what an unrelated future project ought to contain. An implementation that violates them may still be useful software, but it is not the protocol described here.

**1. Person-first sovereignty and chosen interdependence.** The unique
being is primary and exists outside communities by default. Communities,
agencies, vendors, researchers, and governments interact with the person;
they do not become the root owner of that person's identity or history.
Sovereign participation can create or join collective spaces by mutual
consent and explicit, bounded delegation. Such cooperation does not erase
individual authority, and collective or Indigenous governance is respected
on its own terms rather than replaced by platform control.

**Architectural assurance.** Conforming implementations MUST enforce existing authorization boundaries across software updates, contracts, community agreements, AI, analytical modules and delegation. A proposed expansion of authorization MUST be presented to the affected individual before it takes effect and MUST NOT proceed without specific authorization. The affected individual MUST be the primary recipient of notification of detected unauthorized changes or exposure at the earliest feasible opportunity. Implementations MUST assess direct disclosure, metadata and reasonably foreseeable inference, including cumulative and adaptive queries, and MUST preserve the existing boundary when new authorization is absent. Detection limits, offline notification delivery and compromise assumptions MUST be made explicit and independently testable; this requirement does not assert perfect detection or implementation conformance.

**2. Canonical triplet, three relation states.** Every protocol object has a
human- and machine-readable semantic form `[entity, relation, context]`,
where `relation` is one of `HAS`, `NEED`, or `WORKING`. Has and Need remain
independently addressable sovereign objects; the triplet does not imply a
central table, shared database, or globally enumerable registry.

**3. No central authoritative inventory.** The protocol has no required
central database of Has or Need objects. Objects may live on participant
devices and chosen replicas and may move or be cached across many
transports.

**4. Network non-enumerability with sovereign self-inspection.** Has-Needs gives participants direct inspection of their own Has, Need, Working, receipt, ontology, and related objects, and of objects explicitly disclosed to them within authorized scopes. It provides no privileged operation equivalent to “show me every Need owned by everyone.” Across sovereign boundaries, discovery proceeds through reciprocal semantic matching, not global database browsing. Conforming implementations MUST preserve both owner self-inspection and network non-enumerability.

**5. Availability is default.** A Has or Need participates in matching
unless it is bound into Working or otherwise withdrawn by its
owner/policy. “Floating” is descriptive, not a required state field.

**6. Working is the third relation state and an active binding.** `WORKING`
means the relevant Has and Need objects have been mutually accepted into an
active agreement. Their relation changes to `WORKING`, removing the bound objects
from ordinary matching for the duration of the agreement. Optional Need contract
subtypes can define distribution behavior without changing this basic lifecycle.

**7. Successful value exchange appends final provenance.** Only successful value exchanges produce canonical receipts on participants' personal chains. Cancellation, expiry, non-completion, and release alone produce no exchange receipt. There is no required “Spent” state. Availability follows the applicable agreement and actual resource disposition: release MUST NOT make delivered or consumed assets available again. Quantity balances, portion allocation, and remainder creation belong to specialized Need contract subtypes, not required core behavior.

**8. WORKING is separate from the receipt chain.** Mutual acceptance is preserved in the Need-owned append-only pending journal; authorized progress and unresolved commitments remain there. Entering, remaining in, cancelling, or leaving the WORKING state has no receipt-chain effect by itself. Keeping assets bound makes them unavailable to the owner's other goals; non-completion does not automatically penalize either participant, create a failure receipt, or populate a negative ledger. If the parties accept a smaller delivered amount instead of the original agreement, they cancel the original contract and create a new contract for the correct amount. Only successful completion of that new contract yields its reciprocal receipt. Receipts append in completion order, never retroactively at acceptance. Exploration, unaccepted matches, browsing, and behavioral exhaust do not become permanent shared records.

**9. Trust is inspected, not stored as a score.** The system does not
produce a persistent trust score, kudos, stars, or universal social rank. Instead,
vetting exposes authorized **recorded events** to the participant: prior resolved in-chain interactions, receipt-linked hop distance, consistency checks, applicable grey-list status, and, only where disclosed, accepted but unresolved Pending context. Unaccepted proposals and inferred behavior contribute no vetting evidence. The human participant decides whether the recorded evidence is sufficient for the interaction.

**10. AI discovers candidates; human choice completes the match.**
The boundary is architectural, not advisory. AI and other reasoning
tools MAY discover resources, interpret authorized ontology and metadata,
ask clarifying questions, and propose candidate matches. They MUST NOT
accept a match, enter `WORKING`, disclose personal information, execute
an exchange, or write chain receipts. These actions belong to the
authorization-checking protocol mechanism after human selection. For
repetitive interactions, a participant MAY explicitly preauthorize a
narrow, revocable rule; deterministic policy evaluation may execute
within those exact bounds without another prompt. An AI MUST NOT infer
additional permission from predicted preferences, and MUST NOT possess
the capabilities needed to bypass the authorization gate. An unselected
candidate is not automatically a recorded or learned event.

**11. Ontology is local and evidentiary.** The ontology is not “the
truth.” It is a scoped map of declared relationships and, more
importantly, what has worked. It can be private, shared selectively, and
re-ranked by permitted receipt-derived outcomes. Human choice enriches
this map through completed, recorded exchange; no AI needs to observe
the person's deliberation or collect rejected candidates.

**12. Disclosure is a state transition.** The Persona Manager and OCA
may reveal more or less of an object as a relationship changes. Privacy
is not a one-time access checkbox. An owner MAY establish narrow
preauthorized data-use contracts, executed mechanically only when their
complete conditions are met; AI cannot expand the granted scope.

**13. Aggregation does not become ownership.** Higher-level actors may
receive permissioned aggregate views without absorbing the underlying
sovereign objects into an authoritative institutional inventory.

**14. Higher layers never cancel the base layer.** A Need can remain
eligible for direct person-to-person resolution even while it
contributes to a family, community, agency, or regional aggregate,
subject to the owner’s policy.

**15. Transport is replaceable.** Bluetooth, IP, WebRTC, SMS, radio,
satellite, serial, human relay, or future transports are convergence
layers. None defines Has-Needs semantics.

**16. Graceful degradation.** Has-Needs retains its human Has/Need coordination grammar as cloud, AI, ontology, rich UI, bandwidth, or individual nodes become unavailable; richer capabilities degrade without erasing the underlying interaction.

**17. Marketing by search, not surveillance.** Vendors express precise propositions and discover compatible, willing counterparties
without buying prospect lists, collecting behavioral dossiers, or
enumerating the network's private Needs. A vendor improves the offer,
not a profile of everyone who passes by. Non-response is not an
exchange or a reason to record, score, or pursue an individual.

**18. Accepted commitments produce cross-domain accountability.**
The same Has/Need/Working grammar applies to commerce, public services, and humanitarian aid. Once parties accept, agreed terms can identify the
responsible actor, deliverable, deadline, escalation, and completion
criteria. Authorized observers can distinguish pending obligations from
attested outcomes. Mere discovery or an unaccepted request creates
no obligation.

**19. Prosocial emergence without behavioral extraction.** The architecture makes reciprocal commitments, sovereign participation, inspectable interaction evidence, and voluntary association ordinary capabilities. It does not require centralized moral ratings, compulsory participation, or behavioral targeting. Behavioral outcomes remain empirical hypotheses, not protocol conformance claims; see §4.1 and §53.

**20. Geographic reference is universal; actual location is sacrosanct.** Has-Needs associates geographic applicability with every relevant semantic object and relationship as a facet of `[entity, relation, context]`. Matching compares owner-defined **spheres of possibility**, not the actual coordinates of participants; proximity communities and their scoped resolution evidence receive strong default relevance in discovery. This may be a service region, route, movement envelope, jurisdiction, remote applicability, unknown geography, or a protected reference. Actual participant coordinates are *not* a required field in shared objects, routing rinds, journals, receipts, or globally inspectable indexes. The protocol provides **no retrieval operation for someone's actual location**. Protected matching consumes owner-authorized geographic predicates without exposing a recoverable exact location through the protocol. No object or relationship may silently equate resource geography with the person's whereabouts. Unretrievability is a protocol design constraint, not a proven claim of immunity to physical tracking, repeated-query inference, or side-channel attacks. See §§21.1, 24.2, and 31.1.

**21. Local-first social and semantic discovery.** Proximity communities are preferred initial discovery scopes, weighted heavily by contextual geographic applicability, prior completed local exchanges, owner-chosen community affinity, and demonstrated resolution paths. This weighting optimizes usefulness, not social standing; it is not a stored trust score, popularity leaderboard, universal ranking, or compulsory locality filter. A Need or Has may expand beyond nearby communities when its scope, owner, or contract permits. Direct person-to-person matching remains available.

**22. The eUTXO–NFT architectural pairing.** A Need follows the eUTXO model of explicit contract conditions and authorized transitions. A Has follows the NFT model of unique identity, provenance, and continuity. Has-Needs brings these principles together in its own independent protocol, with Working commitments, Pending events, and reciprocal receipts. See §5.1.

**23. One owner-held chain, separately disclosed personas.** A participant's single personal receipt history supports many context-specific personas without requiring externally held identity ledgers. Implementations MUST NOT expose cross-persona correlation, full-chain traversal, or a globally enumerated identity root to a counterpart merely to validate a context-specific exchange.

**24. Identity use requires positive authorization.** Within Has-Needs, a standing sovereign declaration can specify no default permission to use protected identity facets. Only an owner-authorized, valid, scoped, non-revoked contract grants a participating party use of those facets. An allowed OCA projection or revocable capability conveys no implied access to neighboring facets, derived representations, or future live data.

# Part III - Core protocol model

<a id="5-objects-are-sovereign-claims-not-database-rows"></a>
## 5. Sovereign semantic objects and their custody

Each person can contribute consequential local knowledge under their own authority. The object’s integrity, lineage, and authorization boundaries determine how it may be used.

A Has or Need object is a portable signed semantic proposition whose
authoritative meaning is controlled by its issuer and cryptographic
lineage, not by the server on which a copy happens to reside. A device,
cloud service, semantic Friend node, DXOS replica, or community service
may store or relay a copy. None becomes authoritative merely by storing
it.

participant A participant B  
\| \|  
NEED N31 \<--- semantic ---\> HAS H82  
\| \|  
+------ optional relays -+  
  
### 5.1 The eUTXO–NFT blueprint

Has-Needs combines two complementary ideas into a small, expressive interaction architecture.

**A Need uses the eUTXO blueprint:** a self-contained smart-contract proposition with explicit terms, validation conditions, authorized transitions, and continuity of its commitments. The Need is where participants state what successful resolution means and agree to act.

**A Has uses the NFT blueprint:** an individually identifiable sovereign object with its own provenance and history. Its identity persists through the interactions in which its resource, knowledge, service, access, or other capability participates. A Has can represent a particular tool or a particular offer of a fungible resource; in either case its identity and lineage remain distinct.

| Has-Needs element | Architectural role |
|---|---|
| **Need — eUTXO model** | Defines the desired outcome, contract conditions, authorization, and valid transitions |
| **Has — NFT model** | Identifies the offered capability or resource and preserves its provenance |
| **Working** | Binds the accepted Has/Need relationship under the agreed terms |
| **Pending journal** | Records the agreement and authorized events as it unfolds |
| **Canonical receipt** | Records a successful value exchange in the participants' independent personal histories |

These are conceptual blueprints within Has-Needs' independent protocol. The personal *forest of chains* consists of participant-held receipt histories connected by reciprocal evidence. V1 does not specify interoperability with external blockchains.

The pairing is useful precisely because it is simple: **a uniquely identifiable Has encounters a condition-governed Need; mutual acceptance starts Working; Pending keeps the authorized execution events; successful value exchange yields a reciprocal receipt.** A Need can continue across many independently accepted bindings. A specialized distribution Need contract can add quantity allocation where useful without making it part of every interaction.

## 6. Identifier families

Has-Needs distinguishes identifier families by purpose. Implementations can encode them with one binary format while preserving domain separation so an object ID cannot be confused with a receipt ID or persona reference.

| **Identifier**                 | **Purpose**                                                                                                                                  |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Persona / continuity reference | Identifies a cryptographic participation context without requiring public civil identity; supports contextual unlinkability under the relevant disclosure policy. |
| Has ID                         | Durably identifies one Has lineage object.                                                                                                   |
| Need ID                        | Durably identifies one Need lineage object / smart-contract-like request.                                                                    |
| Working ID                     | Identifies one accepted binding among one or more Has and Need objects.                                                                      |
| Receipt ID                     | Identifies the canonical immutable successful-exchange record.                                                                                        |
| Ontology namespace             | Names the semantic vocabulary in which a token is meaningful.                                                                                |
| Ontology token                 | Compact local or shared semantic reference, potentially opaque outside its namespace.                                                        |
| Community / sub-community ID   | Names an optional purpose-scoped coordination space.                                                                                         |
| Chain-entry ID                 | Identifies a participant-local append-only entry that points to a canonical receipt hash.                                                    |

<!-- Clarifications incorporated 21 October 2026: contract execution, delegation, streams, outcomes, and evidence. -->

## 7. Need object

A Need is a self-contained **eUTXO-inspired executable smart-contract object** expressing a desired outcome, the conditions and permissions governing its satisfaction, and any optional executable logic. The contract resides in the Need rather than a separate contract object or execution environment. Creating a Need seeds ontology by stating what may count as a match.

| **Field**    | **Level**   | **Meaning**                                                                                                    |
|--------------|-------------|----------------------------------------------------------------------------------------------------------------|
| need_id      | REQUIRED    | Unique object identifier.                                                                                      |
| issuer_ref   | REQUIRED    | Persona/capability reference sufficient to authenticate the object without forcing public identity disclosure. |
| ontology_ns  | REQUIRED    | Namespace in which the semantic token is interpreted.                                                          |
| token        | REQUIRED    | Primary semantic reference for matching/routing.                                                               |
| satisfaction | RECOMMENDED | Acceptable matches, exclusions, thresholds, substitutions, desired state, or other resolution metadata.        |
| scope        | RECOMMENDED | Time, proximity, social, community, jurisdictional, or other discovery boundary; not a license to retrieve location. |
| geo_context  | CORE CONTEXT | Geographic applicability: region, route, coverage, remote/unbounded, unknown or protected reference. No recoverable participant coordinates. |
| contract     | OPTIONAL    | Value terms, deadlines, escalation, obligations, dependencies, validation requirements.                        |
| oca_ref      | RECOMMENDED | Reference to disclosure overlays/capabilities controlled by Persona Manager.                                   |
| auth         | REQUIRED    | Integrity/authenticity material or reference.                                                                  |
| expiry       | OPTIONAL    | Time or condition after which the object no longer participates.                                               |

### 7.1 Need execution and pending evidence

The Need executes its conditions under established permissions while the matched Has and Need are in `WORKING`. Its append-only pending journal preserves accepted commitments and authorized progress; the journal is neither a fourth relation state nor an execution container. “Need-owned” describes the structural relationship, not an issuer's authority to rewrite another participant's evidence. Participants inspect commitments involving them through their Persona Managers.

A Need can outlive individual bindings. Closing one shipment, service period,
or contribution does not close an encompassing community Need. Journal encoding,
ordering, replication, checkpoints, and retention remain implementation work.

## 8. Has object

A Has is an independently addressable **NFT-inspired sovereign object**, with a unique identifier, verifiable provenance, and continuity through its interactions. It may describe physical goods, skills, time, tools, vehicles, information, attention, money/value, access, social reach, authority, computing resources, or any other capability that can contribute to satisfying a Need.

| **Field**   | **Level**   | **Meaning**                                                                           |
|-------------|-------------|---------------------------------------------------------------------------------------|
| has_id      | REQUIRED    | Unique object identifier.                                                             |
| issuer_ref  | REQUIRED    | Authenticating persona/capability reference.                                          |
| ontology_ns | REQUIRED    | Namespace for the semantic token.                                                     |
| token       | REQUIRED    | Primary capability/resource semantic reference.                                       |
| capability  | RECOMMENDED | Quantity, divisibility, renewability, scheduling, substitution, quality, constraints. |
| scope       | RECOMMENDED | Where/when/with whom the Has may respond.                                             |
| geo_context | CORE CONTEXT | Resource/service geographic applicability, separately governed from participant whereabouts; no recoverable precise location. |
| oca_ref     | RECOMMENDED | Disclosure overlays/capabilities.                                                     |
| auth        | REQUIRED    | Integrity/authenticity material or reference.                                         |

A Need is a smart contract supplied through standard templates and custom options. Purpose, duration, governance, participant count, delegation, and outcome rules are terms of that contract. They do not introduce protocol relation states or additional core primitives.

### 8.1 Need-authorized assignment and delegated availability

A proposed match is not an allocation. An assignment or material status transition MUST be authorized through the Need's current authority and recorded as Need-owned pending evidence. The Need owner is the primary recipient of progress updates; this owner-first design preserves agency and awareness. A provider MUST NOT treat an unreachable Need as permission to assign itself.

Pooling logistics does not itself delegate authority: a participant's item MAY travel in a consolidated shipment while its owner retains individual control, with vendor, carrier, and recipient accepting their respective responsibilities. Separately, a participant MAY join a collective pooled Need whose terms grant a designated representative bounded authority to negotiate and accept collective fulfillment while that participant is unreachable. Joining under those terms supplies the representative's authority; no independent handoff subsystem is implied. The original participants retain their individual provenance and the rights specified by their pool terms. Authorized updates MUST remain available to participants when they reconnect. Implementations MUST reject assignments lacking valid Need authority, including stale or conflicting delegation. The implementation profile must specify authority ordering, replay protection, and notification delivery under partition.

## 9. Working relation and binding

`WORKING` is the third allowed relation state. The WORKING state connects all involved Has and Needs while the Need/smart contract executes under mutually accepted terms. The committed objects are excluded from ordinary matching. The Need remains the locus of contract execution and pending evidence (§7.1).

| **Field**          | **Meaning**                                                       |
|--------------------|-------------------------------------------------------------------|
| working_id         | Unique relationship identifier.                                   |
| need_refs          | One or more Need IDs.                                             |
| has_refs           | One or more Has IDs.                                              |
| terms_hash / terms | Agreed terms or canonical reference.                              |
| participants       | Capabilities required to authorize transitions.                   |
| disclosure_state   | OCA state/capabilities currently granted.                         |
| timeout / release  | Conditions returning unconsumed/reusable objects to availability. |
| auth               | Mutual or required attestations establishing the binding.         |

## 10. Completion, independent disclosure, and the canonical receipt

An accepted match places its Has and Need together in `WORKING`, while the Need's pending journal preserves commitments and authorized progress. **When the parties successfully fulfill the accepted Need, each required participant confirms that value exchange under its terms.** The vendor marks the job complete; the customer separately marks it complete.

Before any permanent chain write, each participant can inspect the complete proposed transaction, **including its communications**, and contribute optional free-form outcome metadata. Each contributor alone chooses which parts of **their own** contribution remain encrypted and which are left as plaintext in the permitted context. A customer might describe dissatisfaction with a deck; Bob the Builder might describe the site conditions. **Neither participant can edit, delete, suppress, or dictate the other party's comments or encryption choices.**

Both participants see the proposed contributions and what the other intends to expose **before committing**. Seeing the other's choice does not create an editorial veto. Each independently selects **Not ready** or **Ready to commit** for the same transaction version. Any change to a contribution, communication, or exposure choice requires everyone to review the changed version and renew readiness as needed; one participant cannot slip an unseen statement onto a chain.

Only when every required participant has confirmed the outcome and marked Ready to commit on the same version do their Persona Managers coordinate writing the **identical canonical transaction receipt simultaneously** to their respective private personal chains. The receipt binds the complete transaction and its communications, including encrypted content or encrypted integrity-bound attachments under explicit access rules. Shared canonical receipt bytes (or byte-equivalent encoding) MUST be identical. Participant-local predecessor pointers differ and MUST NOT enter the canonical receipt hash.

Persona Managers compare the corresponding canonical receipt hashes. **The exchange is complete when all required participant chains contain the identical valid receipt.** Its on-chain presence already establishes completion and verification; the interface needs no additional “verified completed exchange” label or fourth status. A missing or delayed copy means that final commitment is not yet verifiably complete; it is not a pair of differing receipts. A demonstrated mismatch of corresponding canonical receipt hashes MUST be treated as tampering, invoking the grey-list mechanism in §23.1.

**The personal chain remains sacrosanct.** A participant may expose a professional persona name, project description, or optional plaintext statement to authorized semantic matching, without giving an external party access to or a means to enumerate their chain or the other personas it contains. Plaintext does not imply a public directory.

**Encrypted corroboration and facets.** Corresponding canonical receipt bytes remain identical even when all exchange content is encrypted. Corroboration MUST NOT require disclosure of plaintext or direct access to a core personal chain. Facets supply purpose and context within owner-selected disclosure. Bob the woodworker may expose “deck,” “recycled wood,” and “accurate quote” while customer identity, address, and cost remain encrypted; Jim may expose evidence of prompt payment and clear instructions. Anonymous facets are permitted, with the interaction limits their owners choose or counterparties require.

**Outward continuation.** Immediately after a completed, mutually verified write, each participant independently initiates randomized verification hops outward from that exchange. These resemble ubiquitous background hopping. Jitterbug supplies adaptive message transport; receipt corroboration is a distinct process using it. This resemblance is not a traffic-analysis indistinguishability guarantee.

Illustrative canonical receipt and private chain entries:

```text
Canonical receipt R92:
  working_id: W44
  needs: [N31]
  has: [H82]
  actual_exchange: ...
  completion_attestations: A, B
  participant_A: { optional_comment, exposure: encrypted | plaintext }
  participant_B: { optional_comment, exposure: encrypted | plaintext }
  communications_bundle: protected complete transaction communications
  readiness_attestations: A, B  # same version
  receipt_hash: HASH(R92)

A private chain entry: { prev: A_prev, receipt_hash: HASH(R92) }
B private chain entry: { prev: B_prev, receipt_hash: HASH(R92) }
```

### 10.1 Cancellation, replacement contracts, and unresolved commitments

Cancellation ends the original agreement under its authorized terms without appending a receipt to any personal chain. A cancellation request, silence, a missed deadline, or an expired communication timer MUST NOT be represented as a completed exchange, automatic failure penalty, or negative ledger entry. The pending journal retains authorized execution history within its existing permissions; it does not become a public chain or a source of automatic non-completion penalties.

If the parties mutually accept delivery of a smaller amount than originally agreed, they MUST cancel the original contract and create a new contract specifying the correct amount. For example, an original Need for ten items is cancelled and a new Need for the six accepted items is agreed. Successful completion of that new contract produces its identical reciprocal receipt; the cancelled original produces none. This is not a partial-success receipt appended to the original contract. Any continuing request for the other four items requires its own authorized agreement.

An agreed expiry MAY release applicable commitments according to the contract. Release and reoffering MUST respect actual resource disposition: delivered, consumed, or unavailable goods MUST NOT become available merely because a timer expired or the original contract was cancelled. Without applicable release terms or required agreement, a commitment remains unresolved in the pending journal. Neither cancellation nor expiry writes an exchange receipt.

## 11. Accepted evidence and default durability

**Accepted obligations and completed exchanges have distinct evidentiary roles.** The Need-owned append-only pending journal begins at mutual acceptance into the WORKING state and retains authorized commitments, communications, progress, cancellation, and unresolved obligations. It has no receipt-chain effect. Only successful value exchanges append identical canonical receipts to the participants' personal chains (§10).

Receipts provide the successful-exchange links used for chain-hop corroboration and locally useful ontology couples. Authorized pending information may support execution, updates, and owner-controlled views, but MUST NOT be promoted into a completed receipt link, a public negative record, or an automatic penalty for non-completion. Unaccepted candidates, browsing, ignored messages, proximity observations, inferred intentions, and everyday behavior are not vetting evidence.

Keeping an asset in WORKING makes it unavailable to the owner's other purposes. This practical constraint supplies an incentive to resolve commitments without a protocol penalty. Creating duplicate asset representations to evade that constraint risks inconsistent provenance and integrity anomalies; any demonstrated reciprocal-receipt discrepancy invokes §23.1. Non-completion alone is not such a discrepancy, and a suspected duplicate is not permission to fabricate a failure receipt or assign a reputation score.

Access to pending evidence remains scoped. A Community owner may choose to publish a datastream of outstanding unmet pooled Needs to its Community, under contributor permissions and the anonymous citizen-exposure rule in §38.2. This choice does not automatically publish individual Needs, private journals, or personal chains. Successful exchanges inform positive matching; the protocol does not maintain a no-deal ledger.

## 12. Object lineage and optional distribution contracts

The eUTXO/NFT pairing combines **a condition-governed Need with an individually traceable Has**. Has-Needs retains object lineage and validates authorized commitments across goods, reusable capacities, loans, services, knowledge, and access. Specialized distribution Need contracts provide quantity allocation and remainder handling when an interaction calls for them.


The core preserves object references, accepted terms, and final receipts so that
participants can verify what occurred. It does not implement inventory accounting
as a basic function: remaining amounts, partial allocation, balance updates, and
automatic creation of remainder Has objects are not required core behaviors.

An optional **distribution Need smart-contract subtype** can execute quantity
tracking and allocation rules when a use case needs them. That subtype defines
how quantities are committed, what remains available, whether a Has retains its
identity or creates linked objects, and what release or fulfillment changes.
These are contract-specific choices, not a fourth relation state or a new core
protocol object. See the candidate example in CONTRACT_PRIMITIVES.md.

All such execution remains subject to participant authorization and preserves
actual exchange evidence. The subtype's accounting, concurrency, and recovery
rules must be specified before claiming it safely manages remaining quantities.

## 13. Primitive transaction geometries

| **Geometry** | **Shape**               | **Example**                                                      |
|--------------|-------------------------|------------------------------------------------------------------|
| Pair         | 1 Has -\> 1 Need        | Simple exchange                                                  |
| Split        | 1 Has -\> many Needs    | A truckload or grant distributed among several recipients        |
| Aggregate    | many Has -\> 1 Need     | A house repair satisfied by labor + material + transport + funds |
| Pool         | many Has -\> many Needs | Coordinated distribution, mutual aid, pooled provisioning        |

These are relationship geometries, not new primitives. A core design
test is that increasingly complex coordination should be expressible by
composing Has, Need, Working, receipt, and optional community context
rather than inventing special-purpose object classes.

# Part IV - Ontology, matching, discovery and non-enumerability

<a id="14-ontology-what-has-worked-not-the-truth"></a>
## 14. Ontology grows from human meaning and resolved exchanges

Has-Needs supplies the interaction controls; **participants originate the meanings** of their Has, Need, labels, and distinctions. The local ontology develops from those voluntary expressions and from relationships participants authorize. Completed exchanges provide contextual evidence about which semantic paths have worked. Outside ontologies may be consulted by choice. Indigenous and community-governed knowledge remains under the authority of its holders.

A Has-Needs ontology may contain declarative semantic relationships, but
its distinctive evidence comes from completed exchanges. A Need says
what the issuer thinks may satisfy it. A Has says what the issuer thinks
it can provide. A match proposes overlap. Human acceptance says the
overlap is worth attempting. Completion supplies stronger evidence that
the relationship was useful in that context.

DECLARED EXPECTATION  
-\> candidate match  
-\> human acceptance  
-\> attempted exchange  
-\> completed exchange  
-\> durable contextual evidence

### 14.1 Five-stage matching and completion boundary

1. **Discover resources.** AI or deterministic tools begin in owner-authorized proximity communities and relevant local semantic contexts, heavily weighting compatible spheres of possibility and locally useful receipt-derived pathways. They extend to wider communities or bounded remote search (including shopping agents) as allowed by the objects' scope, not by enumerating a global inventory.
2. **Interpret meaning.** These tools consider disclosed ontologies,
   metadata, context, constraints, and owner-maintained preference files.
   Preferences remain explicit owner-controlled settings, not a license
   for an AI to infer or enlarge authority.
3. **Propose match candidates.** Tools may ask useful narrowing questions
   and rank or explain candidates. **AI authority stops here.**
4. **Select.** Human participants choose whether to agree. No AI
   component makes this choice, observes a person's unrecorded
   deliberation as training data, or treats ignored options as outcomes.
   Existing narrowly defined preauthorizations may cover routine
   choices without fresh prompting.
5. **Execute and record.** A separate mechanistic protocol layer
   validates required authorization, connects the involved Has and Needs in the WORKING state when mutually
   accepted, processes permitted contract operations, and later records
   a final canonical receipt only when successful value exchange under the accepted contract has the required attestations.
   Acceptance and authorized progress are retained in the pending journal.

In a conforming implementation, a candidate generator MUST lack keys,
privileges, and protocol capabilities for committing these transitions.
The protocol MUST validate authorizations independently of the agent.
This is a construction constraint rather than a promise of safety from
an arbitrary general-purpose agent given unrestricted system access.

The high-value learning signal for future matching is the *recorded
exchange outcome*, not the AI's observation of a person's momentary
judgment. The ontology may use scoped, receipt-derived resolution edges;
the owner may change explicit preferences independently. A declined
candidate requires no global or permanent negative record. Human
intelligence enters the system through actual choices that result in
permitted, recorded outcomes.

### 14.2 Segmented AI, human intelligence, and useful search

Has-Needs treats AI as a set of **bounded assistance functions**, not a single agent entitled to inspect the person or operate the protocol. A deployment may use separate, replaceable components for interpreting language, translating labels, proposing semantic edges, retrieving authorized candidates, explaining compatibility, or rendering accessible Data Views. Each receives only the minimal information authorized for its specific task and active persona. A candidate generator does not acquire the ability to disclose additional facets, accept agreements, alter the ontology as established truth, or write contractual state.

**Human intelligence is an input to system improvement.** Participants can explicitly curate labels, add contextual distinctions, correct proposed meanings, and define what would count as a satisfactory Need. Those edits are attributed to their source and remain scoped assertions. Mutual acceptance supplies evidence of an attempted path; **only the required attested final resolution provides completed-exchange evidence** for a resolution edge. AI-generated possibilities are provisional semantic hypotheses, not proof of usefulness, trustworthiness, or a person's intent.

A local matching service may combine human-curated semantic edges, recorded resolution edges, owner-selected preferences, and contextual geographic scope to make subsequent searches more useful. It MUST preserve the distinction between **declared meaning, suggested meaning, attempted exchange, and verified completed outcome**. No model may silently train a cross-person behavioral dossier from rejected candidates, infer a permanent personality for vetting, or publish other participants' private artifacts into shared ontology. Human-derived improvements can be portable and community-shareable only within authorized scopes.

All such AI components are optional and replaceable: **the human-readable triplet, local ontology, controlled agreements, and reciprocal evidence continue to function when AI is absent**. This is the architectural relationship between human and machine intelligence: AI expands possible interpretations; human judgment and recorded outcomes constrain what the system learns.

## 15. Semantic edges and resolution edges

Has-Needs distinguishes semantic relationships from resolution
evidence. “Bottled water is a kind of potable water” is not the same
assertion as “this local supplier recently satisfied this kind of water
Need.” Conflating them would turn an ontology into a hidden ranking
system.

| **Edge type**          | **Question answered**                                             | **Evidence**                                               |
|------------------------|-------------------------------------------------------------------|------------------------------------------------------------|
| Semantic edge          | Meaning/category relationship                                     | Declared, imported, translated, mapped, expert asserted    |
| Resolution edge        | This pathway produced a completed outcome in context              | Receipt-derived; weighted locally by recency/context       |
| Safety/validation edge | Additional quality, certification, measurement, or later evidence | May arrive long after completion; does not rewrite history |

<a id="16-local-resolution-ranking-is-distinct-from-trust-and-reputation"></a>
## 16. Locally ranked paths to resolution

Each participant may maintain a continuously re-ranked list of likely resolution paths for a semantic class. Locality and authorized proximity-community history receive strong default weight alongside semantic compatibility, feasibility, time, and context. The ranking asks: “For this sort of Need, under circumstances like these, which path has worked recently for me or for sources I have chosen to trust?” Individual trust evaluation remains governed by the event-based evidence rules in §23.1.

A declarative preference may begin high in the list and remain high if
it produces successful matches. Completion and recency may move a
previously secondary path to the top. Old evidence may decay without
being erased. A worker who begins passing cases to another worker
naturally ceases to be the default if the second person becomes the one
actually completing them.

## 17. Self-pruning and novelty

The system is deliberately permitted to begin undefined. Human intellect
supplies the last step in matching; the ontology assists rather than
governs. If a “community tool space” repeatedly resolves a Need that was
initially expected to be satisfied by a “bike mechanic,” that successful
resolution may become locally useful even though it was not anticipated
by the original category. The goal is the result, not preservation of
the initial taxonomy.

### 17.1 The organizational self-pruning tree

A request can follow an organization's hierarchy through authorized delegation to the worker who actually fulfills it. That final contributor is preeminent in the resolution evidence used by the local ontology. Subsequent requests can use the most recent effective route, while the hierarchy remains available for alternatives when the endpoint is absent or unsuitable. Routing knowledge does not grant additional authority. This self-pruning tree emerges from the existing Need, WORKING state, and outcome evidence; it is not an added routing primitive.

## 18. Personal and shared ontology scopes

Ontology itself is a sovereign resource. A person might privately keep
the vendors they actually transact with after comparing many
alternatives, share that edge set only with family, expose another
portion to peers, and publish nothing globally. A government may publish
an asserted service ontology; individuals may accept it provisionally
while receipt-derived evidence gradually shows which services actually
resolve Needs.

<a id="19-network-non-enumerability-there-is-no-global-shopping-list-view"></a>
## 19. Non-enumerable network discovery and scoped self-inspection

Has-Needs lets participants inspect their own Has, Need, Working, and receipt objects and the objects others have explicitly disclosed to them. Across sovereign boundaries, discovery proceeds by encounters between authorized semantic propositions within owner-chosen scopes. A Need can circulate within its permitted scope; a Has can remain latent until a compatible Need is encountered. A privileged role does not grant a protocol-wide view of other people's private objects. **Conforming implementations MUST preserve both owner self-inspection and network non-enumerability** (invariant 4, Part II).

A Persona Manager may render owner-scoped or permissioned community Data Views, including lists of the user's own Needs and interactions. The implementation must make the access boundary explicit; local inspection never grants global enumeration. No single central inventory is necessary to accomplish matching.

### 19.1 The bazaar: commercial discovery without a data broker

A vendor lays out a digital blanket: what it Has, what it Needs from a
counterparty, and the value and conditions it offers. Instead of buying
thousands of names to reach a small interested fraction, it seeks
semantic compatibility among participants who elect to respond.
Customers are not required to become visible, disclose their
preferences, or receive unsolicited contact merely to be candidates.
A vendor can refine its own propositions from useful exchanges rather
than accumulate dossiers on nonrespondents.

"Marketing by search" does not permit a global search across private
personal inventories: authorized scopes, semantic discovery, and
consent still govern every interaction. A non-response means no deal,
not a negative behavioral data point.

### 19.2 Participant-originated Has: offering personal attributes on the owner's terms

Commercial discovery is **symmetric**. A vendor may issue a Need for a specific characteristic, permission, capability, or audience, and an individual may independently offer a corresponding Has. The individual is not only a data subject who answers requests: the same sovereign participant may proactively make a selected, bounded proposition discoverable and negotiate value in return.

For example, someone who controls an Instagram account with approximately **100,000 followers** may issue a Has offering evidence of that audience, promotional reach, or time-limited access to a specific engagement opportunity. A vendor may issue a Need for an audience of that size and offer payment, products, services, or another agreed incentive. Scoped semantic matching identifies compatibility; the person's Persona Manager decides whether to present the opportunity. The fact or size of the audience may be self-asserted or separately attested; neither the asserted count nor control of the account discloses the person's civil identity or grants access to followers.

A Has can remain **latent** until a compatible authorized Need is encountered. Publishing the semantic proposition is not publishing the underlying attribute value, personal records, social graph, contact details, or associated identities. The owner can choose which facet is revealed at each step and whether to accept an offer. A proposed match conveys no entitlement to inspect the object further, contact the person outside agreed channels, or retain a prospect record.

If both parties agree, the selected Has and Need are connected in the WORKING state; the contract specifies exactly what will be provided, to whom, for how long, under which purpose and onward-use limits, and for what consideration. OCA can reveal an attested predicate instead of source data; a controlled API can provide current information or a bounded service instead of transferring a file. The Need-owned Pending journal records authorized commitment and progress; a final canonical receipt records the mutually resolved exchange.

**The intended economic displacement is of surveillance marketing and consolidated personal-data brokerage.** Instead of an intermediary collecting people into datasets and selling access to them, each participant can respond to or initiate relevant value exchange directly under their own rules. Has-Needs does not prohibit advertising or commercial research; it makes volunteered propositions, positive authorization, and reciprocal compensation feasible without granting marketers a permanent inventory of people.

## 20. Emergency manager example: fire status

An emergency manager who wants citizen ground truth does not request
“all citizen Needs” or silently observe the population. The manager
creates a scoped Need such as FIRE STATUS. A citizen may possess a
compatible Has such as FIRE REPORT and voluntarily elect to respond.
That exchange may occur pseudonymously, at coarse location resolution,
or with progressively greater disclosure if the citizen chooses.

Emergency manager:  
NEED token=FIRE_STATUS  
scope=county / 2h  
requested fields=severity, approximate location, direction  
  
Citizen:  
HAS token=FIRE_REPORT  
disclosure state=coarse location only  
  
MATCH? -\> citizen chooses -\> report exchanged -\> receipt/aggregation
policy applies

If responders need better spatial organization, they can request a more useful *incident area, coverage statement, route condition, or agreed meeting point* within a transparent proposal. They do not need the reporting person's actual whereabouts. Acceptance can initiate practical arrangements, but does not confer location-retrieval authority; participants can choose a third-place rendezvous without ever learning one another's private positions.

## 21. Geographic applicability, proximity, and derived views

Geographic context expresses where an interaction can be fulfilled and which authorized coordination views are useful. The following sections distinguish geographic applicability, discovery scope, and consented aggregation from the participant's physical position.

### 21.1 Geographic reference throughout the semantic model

Geographic relevance is part of **every Has-Needs interaction**, not just the globe view. A Has, Need, Working binding, community, ontology association, and any derived projection can carry geographic *applicability* through semantic context. Matching works from the object's **sphere of possibility**, never from the premise that the owners' physical coordinates must be compared. Geography may mean a fixed resource, a service area, a destination, a jurisdiction, a travel corridor, a shifting hazard, or a completely remote offering. It may be unknown or withheld. Objects remain valid without a location fix.

**Actual location is sacrosanct and must be unretrievable through the protocol.** It is distinct from geography *relevant to a Need or Has*. A person requesting medicine near a town need not expose where they live or presently stand; a supplier's service region need not expose its owner's whereabouts. Geographic applicability must not silently be promoted into participant location.

The data model distinguishes:

- **Applicability / sphere of possibility:** an owner-defined area, service range, route, destination, multiple regions, or remote/unbounded reach, which can vary with mobility, capabilities, time, and contractual conditions.
- **Precise participant position:** known privately to the person or their device when needed; not a matching prerequisite, queryable property, routable address, published map marker, chain field, or durable shared history.
- **Geographic condition:** a constrained proposition, such as spatial compatibility, reachability, coverage overlap, or “within an authorized distance,” without exporting underlying coordinates.
- **Disclosure choice:** an independently authorized location-related statement (for example a coarse meeting region or rendezvous instruction), not an implicit entitlement arising from a match.

**Non-retrievability requirement:** Has-Needs exposes no API, search, database enumeration, chain walk, receipt replay, Friend-node query, or routine OCA state capable of returning a person's actual position. Precise coordinates are not serialized into shared Has/Need objects, communal indexes, pending journals, receipts, or semantic routing rinds. If an owner explicitly shares a physical rendezvous location outside this protection, that is a separately authorized disclosure with its own unavoidable exposure risk—not permission to recover the owner's position from the rest of the protocol.

Local sensing and computation can use position transiently under owner control when specifically helpful, but ordinary sphere-of-possibility matching requires no personal position input and no durable coordinates need survive any such operation. A design using encrypted inputs must ensure ciphertexts, keys, retained outputs, and query transcripts do not collectively create a recoverable location channel for other actors. **Encryption alone does not establish non-retrievability.** The claim must be evaluated against repeated probing, collusion, metadata, physical observation, and compromised endpoints, and must not be advertised as absolute protection against every possible side channel.

This matters especially under trauma, disaster, displacement, and coercion. A person can discover nearby help while keeping their actual position outside the data available for extraction.

### 21.2 Dynamic spheres of possibility and multiresolution geographic references

A Has or Need's geographic relevance expresses *where fulfillment is feasible* under the owner's present conditions. It is not a circular radius around a person's position and not a permanent characteristic of an account. Geographic scopes may be disjoint, directional, corridor-shaped, region-based, travel-time limited, jurisdiction-bound, or global. They may change when supporting capabilities change.

For example, a person seeking a refrigerator may initially define a five-mile pickup region. Access to a rental truck expands the Need's possible pickup area to fifty miles even though the person has not moved and has exposed no location. The rental truck can itself be a Has that contributes a mobility capability to a composite fulfillment path. When that Has expires, is unavailable, or is withdrawn, the expanded range can contract. No new state or basic balance/accounting operation is required.

At the semantic level, one geographic test is whether the Need's authorized possibility set intersects a Has's applicable service or fulfillment set. Such overlap identifies a candidate; it does not prove travel feasibility, physical availability, consent, or successful resolution. Those follow through ordinary human selection, `WORKING`, and final receipt mechanisms.

A **multiresolution geographic reference** can represent these scopes at coarse and fine levels, somewhat like a ZIP-code hierarchy. At a broad level a candidate may be known to concern a region; finer-grained relevance or bounded subareas may be considered only when useful and authorized. The wavelet connection is a design analogy: coarse representations and limited changes in detail can carry geographic relevance economically. No particular wavelet transform, global coordinate tiling, geohash, or H3 scheme is a V1 requirement.

Where an owner's mobility expands, the relevant semantic delta may be just a changed coverage set, range class, or capability reference rather than an updated personal position. This creates an opportunity for compact, Jitterbug-friendly propagation of changed possibility without circulating a map of where the person is.

### 21.3 Proximity communities are the default discovery environment

Has-Needs begins semantic discovery in **owner-authorized proximity communities**. Their relevance can reflect geographic applicability, chosen membership, local ontology, social or task context, successful prior exchanges, and known routes to resolution. Locally grounded relationships and accumulated useful outcomes receive substantial default weight because they often offer faster, more intelligible paths to mutual aid and fulfillment than an undifferentiated global directory.

Proximity is therefore **not merely Euclidean distance**. A neighborhood community, nearby trade network, local mutual-aid group, or farmer's distribution route may each offer locally meaningful resolution paths. A trusted shared activity or an applicable delivery service can be more relevant than the physically nearest stranger, without publishing actual locations or assigning reputation scores.

The starting scope is neither an access barrier nor a mandate to transact locally. Participants can expand a search outward or opt into regional and global matching when the Need, time pressure, shortage, mobility, or preference makes that appropriate. Owner consent controls which communities, geographic details, ontology, and receipt-derived evidence participate; community proximity never confers a right to inspect personal records or geographic coordinates.

This reverses the predominant platform-directory model: rather than entering a distant service and seeking local relevance within it, a sovereign participant starts amid locally meaningful relationships and extends the semantic reach of their Has and Need outward when useful. The network need not see the person to help the person's intentions find a viable path.

### 21.4 Aggregation is a derived view

A set of sovereign Needs can contribute to an aggregate without being
captured by it. An aid organization may learn that approximately 214
food Needs exist in a region, while the individual Needs remain
independently matchable through direct, family, community, commercial,
or other pathways. Aggregation SHOULD be permissioned, scoped, and
revocable where feasible; it MUST NOT silently convert a derived view
into ownership of the underlying objects.

N1 --\\  
N2 ----\\  
N3 ------\> permissioned aggregate -\> aid provider view  
N4 ----//  
N5 --//  
  
Meanwhile:  
N1 -\> direct local Has  
N3 -\> family Has  
N4 -\> shop Has  
  
Higher-level coordination adds paths; it does not cancel lower-level
matching.

# Part V - Persona Manager, OCA and privacy boundaries

## 22. Persona Manager

**The Persona Manager acts as a concierge, managing interactions through any number of user-created personas while their underlying personal chain remains sacrosanct.**

Each individual's Persona Manager maintains their single permanently private, secured personal chain. Only the Persona Manager operates that chain. All interactions with the outside world occur through user-created personas, including a person's primary everyday persona: it is never the chain's identity. Persona Managers coordinate authorized protocol operations with one another autonomously, without obtaining authority to invent commitments or alter their users' disclosure choices.

“Bob the Builder” can associate a professional persona with completed decks so selected work descriptions inform authorized matching. The same individual might participate in social discussion as “Flaky 6-9,” which does not reveal Bob, the chain, or shared ownership through the protocol. Matching receives only the authorized persona name, Has/Need semantics, and receipt-derived evidence, not the private chain or an enumerable public inventory.

No counterpart, relay, outside application, or outward-facing persona receives direct access to the private chain, unrestricted chain traversal, or a shared global identifier linking personas. An individual inspects their own history through the Persona Manager. Need conditions and OCA-governed authorization determine what is projected outward. Protocol separation does not erase external correlation risks from a person's voluntarily published content, behavior, or network side channels.

No third-party DID registry, custodial account, or shared identity provider is an authority for the individual or the underlying chain.

## 23. Provably unique without exposed identity

Has-Needs separates evidence of continuity or context-appropriate uniqueness from compulsory disclosure of wider personal identity. This makes voluntary social association possible without handing ownership of the relationship to an identity broker. Resistance to duplicate or fabricated personas at each risk level depends on the attestation scheme chosen and validated, not merely possession of a key.


The protocol requires a method by which a participant can demonstrate
sufficient uniqueness or continuity for the risk of the interaction
without making a global civil identity universally visible. “Provably
unique” is therefore contextual. A low-risk exchange may require little
more than continuity of a pseudonymous cryptographic persona; a
regulated or safety-critical interaction may require additional
attestation. The mechanism is intentionally not frozen in V1.

### 23.1 Live chain-hop vetting and trust presentation

Has-Needs distinguishes **trust** from **reputation**. The protocol does not
store or publish a numerical trust score. Trust is a human interpretation of
live vetting evidence presented at the moment it is needed.

**Vetting is event-based, not behavior-based.** It inspects only verifiable interaction events legitimately available to the requester. Canonical receipts supply the reciprocal, successful-exchange links used for chain-hop topology and hash consistency checks. Where authorized, pending-journal information can be displayed as execution context; WORKING has no receipt-chain effect and non-completion supplies no automatic penalty or negative ledger entry. No accepted interaction means no shared transaction event to vet. Searching, browsing, ignoring a proposal, being nearby, or declining a match does not create behavioral evidence for a profile. Every exposed event remains subject to its own disclosure boundary.

A **first-order connection** exists when the current participant already has an
in-chain interaction with the candidate. That prior mutually held interaction is
direct evidence of relationship. If the candidate is not on an applicable
grey-list and is not excluded by the participant's personal filters, a first-order
connection is treated as already trusted for ordinary matching and deeper chain
hopping need not be required unless the participant or contract asks for it.

Where no first-order relationship exists, the vetting process may traverse
receipt-linked relationships outward. The interface makes the process visible rather than collapsing it into an opaque score. It may animate the
checking process and show, at minimum:

- how many hops have been examined;
- the nearest verified connection distance;
- whether second- or third-order connections exist;
- whether paired receipt/chain evidence is consistent;
- whether the candidate is grey-listed within an applicable scope;
- whether the participant's personal filters exclude the candidate;
- whether the requested verification depth has been reached.

Relationship distance is itself useful human information. A second-order
connection ("someone I have exchanged with has exchanged with this participant")
and a third-order connection carry different intuitive meaning from an unknown
eighth-order path. The interface preserves that topology rather than replacing it with a synthetic number.

For chain-hop vetting, **eight hops is the chosen full reference depth in
V1**. Implementations SHOULD be able to check through eight hops. A participant
or contract MAY knowingly accept a smaller depth—for example three hops—when that
is sufficient for the risk, urgency, or context. This changes the amount of
evidence requested; it does not create or modify a stored trust score. Reaching eight hops is not a proof of authenticity or a universal security threshold; assurance depends on the threat model and the evidence encountered.

The result of vetting is therefore evidence presented to a sovereign decision
maker, not a durable reputation artifact. Human judgment remains final.

**Grey-list mechanism.** Once all participants are Ready to commit, their Persona Managers coordinate writing identical canonical receipts to their private chains. Corresponding hashes must match. A demonstrated discrepancy between corresponding canonical receipt hashes MUST be treated as tampering and immediately grey-list the involved chains until resolved. A delayed or absent copy is distinct from a pair of mismatched receipts.

Grey-list status is a chain-level flag in the shared ontology, propagated
peer-to-peer. Verification checks whether the corresponding receipt hashes
match; it does not decide which participant's account of events is true. The
flag carries the discrepancy evidence without becoming a numerical trust score.

A missing copy, an unresolved commitment, or a journal replica awaiting an event
does not by itself demonstrate two different canonical receipt hashes. This
distinction does not weaken the rule: any actual discrepancy between corresponding
canonical receipt hashes is treated as tampering. Journal comparison and
reconciliation procedures remain to be specified.

The relationship view may show authorized receipt-derived event links without displaying or traversing underlying private chains. Selecting a disputed event reveals only authorized context and counterpart connections. Integrity anomalies may become visible through those relationships; short history alone means limited evidence. Cancellation, dispute, unresolved WORKING, and verified hash discrepancy remain distinguishable. No automatic non-completion penalty or negative history is created. Duplicate asset representations can expose inconsistencies, but an unresolved commitment alone is not tampering.

An unresolved integrity anomaly cuts verifiable continuity at that point. Later successful exchanges may still be valid and form a short verifiable chain after the anomaly; they do not erase the earlier discrepancy. A newcomer can likewise have a short history. Integrity evidence and available continuity inform human judgment rather than automatic judgments of character.

### 23.2 Transparent Trust Kernel and randomized peer refresh

The **Trust Kernel** is the small, transparent, community-testable code and policy
surface responsible for the protocol's most security-sensitive invariant checks.
Its value comes from inspectability and broad testing, not from secrecy or from a
central distributor.

Participants SHOULD be able to identify the kernel version or fingerprint presented
during an interaction. This makes kernel state part of the live vetting surface and
allows stale, divergent, or suspect kernels to be detected.

Kernel identification and kernel remediation SHOULD be separated. If an interaction
reveals that the local kernel is stale or invalid, the current counterparty SHOULD NOT
automatically become the privileged source of the replacement. Instead, the participant
waits for the **next randomly encountered eligible peer** and may receive a newer kernel
candidate from that peer.

The random peer is a transport source, not an authority. A candidate update MUST be
validated locally against transparent kernel-update rules before activation. The
mechanism is intended to combine three properties:

- **community-tested transparency** — the kernel can be inspected, reproduced, and
  challenged by the community;
- **distributed propagation** — no fixed server or institutional actor is required
  to deliver an update;
- **source separation** — the peer that exposes a problem is not automatically the
  peer trusted to repair it.

Implementations SHOULD preserve the currently running kernel until a replacement has
passed local validation, and SHOULD retain enough version/fingerprint information to
explain which kernel was active for a given interaction without turning kernel metadata
into a global tracking identifier.

This update mechanism is distinct from chain-hop trust vetting. Chain hopping helps a
person understand the relationship topology of another participant; kernel refresh
helps each node maintain a common, inspectable execution foundation.

## 24. OCA: Overlays Capture Architecture

OCA expresses the familiar human practice of revealing different facets of oneself to different people, for different purposes, over time. Disclosure proportional to the relationship reduces pressure to surrender a complete institutional profile as the price of participation. Greater confidence and agency are intended effects to evaluate, not asserted clinical outcomes.


**OCA's structural and semantic layers are not themselves access permissions.** In the published OCA model, a *Capture Base* identifies attribute names and types. Cryptographically linked *Overlays* specify task-oriented metadata: human-readable labels, formats, units, mappings, and sensitive-attribute indicators. The OCA Bundle binds this descriptive context without requiring the underlying personal values to be disclosed. For example, an OCA Sensitive Overlay can flag `shoe_size` as sensitive; that flag informs a policy engine, but does not itself encrypt the value, issue consent, or authorize a requester.

**Has-Needs provides the sovereign enforcement boundary.** The Persona Manager selects the active persona and permitted disclosure. A separate capability/contract gate validates an explicit grant and composes only an authorized projection: one field, an attested predicate, a derived Data Story, or a bounded live stream. An OCA *metadata overlay* and a Has-Needs *disclosure layer* differ: the former defines the meaning of attributes, while the latter exposes selected data or proof under permission. Knowing a schema or detecting a match never confers access to protected values. See the [DXOS/OCA architecture guide](./Tech_Stack.md#data-and-replication).

| Authorized projection | Recipient sees | Owner keeps private |
|---|---|---|
| Semantic hint | An explicitly permitted token, coarse context or opaque match result | Source record, potentially even protected field names |
| Compatibility predicate | A one-time or bounded yes/no response | Source value and adjacent attributes |
| Selected attribute | Only the contractually granted field and its interpretation | Other values and unrelated personas |
| Derived or live capability | The specified API output or permitted stream | Raw sources, future updates, unapproved derivations |

**Progressing to `WORKING` never automatically unlocks OCA overlays or data.** A consented disclosure is a separate authorized transition within the existing three-relation grammar.

**Layered provenance is separately verifiable.** An output can reference (1) OCA Capture Base/Overlay versions defining its schema and meaning, (2) issuer and source attestations, (3) transformation or AI-derivative lineage, (4) scope-limited grants, expiration and revocation, (5) accepted progress in the Need-owned Pending journal, and (6) the final canonical reciprocal receipt. Each layer can have its own access policy; hashes or proofs can establish selected linkages without revealing raw inputs. A schema digest does not establish real-world authorship or permission, and a permission grant does not validate the truth of a source claim.

| **Relationship state** | **Illustrative disclosure**                                                |
|------------------------|----------------------------------------------------------------------------|
| Public/local mesh      | Anonymous semantic class, coarse scope, lifetime                           |
| Plausible match        | Additional quantity/constraints or compatibility detail                    |
| Accepted match         | Rendezvous/contact/contract detail as explicitly permitted                 |
| Working                | Operational details necessary to perform the exchange                      |
| Successful completion | Receipt evidence and only the durable fields authorized by contract/policy |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Core principle<br />
</strong>Disclosure becomes a state transition.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### Composable API use and personal data streams

Any entity MAY provide data within its control to another through a composable API mechanism under the applicable Need. Personal data streams, bounded projections, and a Community's communications stream to secure storage use this same mechanism. The Community MUST determine responsible parties and permissions for its Need while respecting contributor and subgroup scopes. A change of storage provider MUST preserve those permissions. Custody of encrypted communications does not grant decryption, disclosure, or delegated execution rights. The agreement defines access, retention, retrieval, expiry, and permitted onward use.

### 24.1 Consent packets and the data-request concierge

An owner MAY maintain explicit preference files and reusable disclosure
rules for recurring Needs for personal attributes (for example, a ZIP
code or shirt size). A request can be displayed as a set of fields and
terms: allow some, decline others, or counter-offer a narrower set.
The requester's original Need may then remain unsatisfied.

The concierge is a proposal interface, not a repository of personal
data. It MAY suggest which existing packet or permitted sources could
satisfy a request. It MUST NOT independently gather, compile, own, or
transmit protected data. The owner can approve a packet in advance or
approve an on-demand packet defined in response to a specific request.
A separate policy-enforcing mechanism assembles only the authorized
projection directly from owner-controlled sources and grants use under
the agreed contract.

Routine fulfillment MAY occur without interruption only when every
preauthorized condition—recipient, fields, purpose, value terms, duration,
and applicable disclosure scope—is met. If terms differ, the proposal
returns to the human for selection or counter-offer. Revocation can
stop future controlled access, but cannot retroactively erase copies
already disclosed. This bounded automation is contract execution, not
AI authority to negotiate away personal rights.

**A request for personal information is a Need, not an identity lookup.** A vendor may express a Need for shoe size, hair color, a favorite shirt, a credential, or other narrowly specified information. The person's Persona Manager evaluates relevance against the active persona and owner's rules, and MAY notify the owner: who is requesting what, for what purpose, and under which proposed terms. The owner may refuse, supply just that field, offer a derived predicate, counter-offer, or require compensation. A search match does not grant the vendor a right to retrieve or collect any attribute.

**Composable API: human exchange before institutional services.** Education, finance, licensing, and other institutional operations are ordinary Has/Need value exchanges, not separate primary transaction classes. An educational exchange may produce the recognized outcome of a degree; a payment may be a term of that exchange. An institution can later make a limited, signed attestation from **its own** record that it awarded the degree or processed a payment. A verifier can request that fact directly without obtaining the individual's transaction details or accessing their private chain. The attestation is the institution's authorized statement about an exchange it participated in, not a new global credential ledger or an institution's right to edit someone else's chain. Where associated evidence is recorded, it is included through the participating Persona Managers and the existing Need/receipt authorization and review flow.

**Composable, revocable access channel.** Upon authorization, the policy-enforcing component MAY instantiate an API endpoint or equivalent narrow capability bound to this one agreement and facet, rather than surrendering the underlying dataset. The grant specifies requester, permitted fields/output, purpose, duration, transformation and reuse constraints, rate/refresh limits, and compensation if agreed. The endpoint MUST verify the current grant on every relevant access and MUST NOT expose adjacent Persona facets. Owner revocation terminates subsequent controlled access and, especially for live information, the useful current stream; records of the grant and revocation remain verifiable. A previously copied disclosure cannot be physically retrieved. Narrow preauthorization can execute mechanically within its exact terms, never by inferred AI consent.

### 24.2 Ordinary scope comparison first; private spatial computation when necessary

Has-Needs separates geographic **relevance** from the ability to **retrieve actual coordinates**. Ordinary matching compares owner-selected geographic spheres of possibility, community scopes, service regions, routes, and feasible coverage. These can be compared as semantic sets without either participant's physical location being submitted. A person may agree to meet another at a third location without ever disclosing where either starts. An exact-point private computation is a specialized exception, not the baseline mechanism.

When a specific use case genuinely needs a private measurement unavailable from disclosed scopes, homomorphic encryption (HE) is one promising candidate: encrypted arithmetic can evaluate spatial expressions, including some distance-related calculations in a suitable coordinate representation, without exposing plaintext positions to the evaluator. But HE alone does not solve private threshold comparison, ownership of decryption keys, multi-party computation, nearest-neighbor search, routing leakage, or the fact that repeated yes/no answers can reveal position.

A private-comparison mechanism may combine HE with reviewed secure multiparty computation (MPC), private set intersection (PSI), or owner-local execution as appropriate. These are **replaceable cryptographic research candidates**, not selected or validated V1 constructions.

**Required result boundary:** the ordinary result is a constrained compatibility predicate or permitted coarse rendezvous proposal—not coordinates, a reconstructable distance series, or a persistent location handle. An authorized match does not confer authority to fetch a participant's location. Comparisons require scoped, limited queries and restrictions on repeated, adaptive probes; otherwise even boolean responses can become a location oracle. Timing, radio proximity, relays, and movement patterns can leak position despite protected arithmetic.

On low-power or offline devices, encrypted computation may be impractical. The ordinary fallback is owner-declared coarse-to-fine applicability or a bounded local feasibility check; any use of actual position stays transient and owner-controlled. It must not silently substitute an exposed personal coordinate. Where private matching is unavailable, the system declines or defers that comparison rather than violating sovereignty.

The evaluation target is **non-recoverability of actual location from protocol-visible artifacts and authorized result surfaces, within an explicit threat model**. Independent review must measure metadata leakage, query inference, collusion, cryptographic integrity, bandwidth, and performance. V1 does not claim to have proven this property.

### 24.3 Sovereign provenance for identity, likeness, and derived artifacts

A sovereign participant can hold an owner-controlled collection of **identity and expression artifacts**: chosen identifiers and credentials, photographs and likeness references, voice recordings, writing, creative work, selected interaction records, and other representations the person elects to associate with a persona. **AI-generated derivatives**—such as a synthetic voice, likeness, writing style, or inferred personality representation—are distinct artifacts with their own provenance and permitted-use scope, not a substitute for the living person or a verified definition of their character.

Within Has-Needs, a provenance record MAY identify a claimed source or controller, the originating artifact's content commitment, authenticated lineage to earlier artifacts where available, derivation or transformation descriptions, creator/processor attestations, consent terms, and applicable versions or revocations. An output can reference its inputs without exposing the inputs themselves. Such records are **owner-held, selectively disclosed sovereign objects**: they do not require a globally enumerable registry, centralized identity service, public blockchain, or government filing to exist or be useful.

For example, a person MAY permit an application to render a synthetic version of their voice for a defined purpose and period. The proposed access is a Need for that specific use; the participant's permitted capability may be represented by a Has. **OCA releases only the approved facet**, a bounded contract defines purpose, recipient, duration, and downstream transformation rights, and any voluntarily registered output preserves a lineage reference and the applicable grant. Revoking the controlled live capability ends subsequent authorized access through that channel; it cannot retract already copied data or guarantee a third party will honor the terms.

**Evidentiary provenance is jurisdiction-independent.** Has-Needs records signed declarations, origin claims, attestations, scoped permissions, derivations, and revocations as independently verifiable facts. Their integrity and recorded chronology do not require prior approval from a copyright registry, municipality, identity provider, or court. A verifier can examine the same cryptographic record wherever it is presented. Identity binding, real-world authorship, and the accuracy of source claims require the appropriate attestations; a signature proves the signer's cryptographic action, not the independent truth of every assertion. The legal consequences of the evidence are determined in the applicable forum, not by the infrastructure that created it.

The identity-provenance mechanism also anticipates attestations distinguishing human-created works, AI-assisted work, and AI-generated derivatives. These MAY record witnessed creation, signed tool/process declarations, protected input commitments, and derivative lineage. An unsupported assertion that something is human-authored MUST NOT be represented as verified proof.

AI MUST NOT derive or share protected identity facets or inferred personality profiles outside the owner's granted scope. The Persona Manager controls which artifacts or claims are available; OCA governs progressive disclosure; and protocol authorization, not AI judgment, validates grants and recorded exchanges.

### 24.4 Standing declaration of sovereignty and affirmative permission

A person MAY publish a **signed standing declaration of sovereignty** for identity facets they control. Its default statement is simple: **no free access and no uninvited use**. Anyone seeking the person's permission to use protected identifying information, likeness, voice, behavioral representation, creative output, or derived personal artifacts is directed to the Has-Needs contract mechanism. The declaration may be shared as a compact reference or proof of its existence without exposing the person's protected facets or linking their personas.

**Positive proof establishes permission within Has-Needs.** The owner does not need to enumerate potential users, recipients, brokers, or platforms in advance. Within the protocol, the only valid permission to access or use a declared protected facet is an unexpired, unrevoked, scope-matching grant derived from an authorized agreement. Possession, observation, prior access, a cached copy, or a successful semantic match does not confer a new grant. Every participating requester MUST present verifiable authorization for the use attempted.

A declaration specifies its scope, issuer-controlled version, publication/attestation evidence, and revocation or supersession policy without disclosing unrelated identity. A requested exception is a Need; an owner-controlled capability or selected data facet is a Has. Upon mutual agreement, OCA provides only the approved projection, optionally through the **per-contract revocable API** in §24.1. This requires neither a universal identity registry nor a recipient named in advance.

**Inspection and challenge.** If a copy or derivative appears outside an authorized exchange, the person can publish the declaration, their source/provenance attestations, and the relevant authorization record (or a verifier's failure to locate a valid grant under the declared protocol). These are portable, evidentiary-quality materials for requesting proof, demanding cessation, identifying a breach by a participating party, or pursuing an applicable legal remedy. Failure to produce a Has-Needs grant proves absence of *that grant*, not necessarily the absence of every legal basis for a third party's conduct. The design therefore distinguishes its **binding protocol rule for participants** from the founder's broader proposal that protected identity uses should presumptively require affirmative proof of permission across legal systems. This distinction does not diminish the jurisdiction-independent evidentiary record.

### 24.5 Personal-data authorization and portable verification

Within Has-Needs, a protocol-mediated use of personal information MUST be supported by a valid owner-authorized grant or exchange contract covering recipient, information or predicate, purpose, and duration. A semantic match or possession of copied data is not authorization. The enforcement boundary MUST reject missing, expired, revoked, or out-of-scope grants. These are protocol rules, not a claim that a personal declaration independently overrides applicable law.

Participants MAY selectively present corresponding receipt evidence and scoped third-party attestations without exposing unrelated personal-chain entries. Verifiers SHOULD be able to validate integrity, signatures, and provenance without dependence on a central registry. Such verification is technically portable across jurisdictions and differing institutional environments; it does not by itself establish factual accuracy, professional licensure, or legal admissibility. Issuer status, key continuity, proof packaging, and revocation checks require implementation profiles.

## 25. The secure wrapper requirement

Protected personal and semantic content MUST NOT become readable merely
because a relay, cache, community host, cloud service, or routing node
carries the object. The architecture intends explicit permission to be
the normal path to semantic disclosure. However, experts should
distinguish protected content from unavoidable side channels: transport
timing, radio proximity, packet size, repeated geographic predicates, and connection metadata can leak information unless separately mitigated. V1 therefore treats metadata
minimization and unlinkability as security work, not as already-solved
guarantees.

## 26. Loss, recovery and continuity

Permanent loss of one device or key should not imply permanent loss of
personhood. Because completed exchanges create corresponding evidence in
other participants’ records, a person may rebuild sufficient continuity
from backups, counterpart receipts, trusted attestations, and surviving
chain fragments. The reconstructed history may be incomplete;
completeness is not required for new participation.

new key/persona  
-\> local backup fragments  
-\> counterpart receipt proofs  
-\> trusted continuity attestations  
-\> sufficient reconstructed history  
-\> new interactions

# Part VI - Transport and semantic routing

<a id="27-the-transport-is-a-semantic-fabric-not-one-network"></a>
## 27. Transport-independent semantic exchange

Has-Needs defines a transport-independent semantic object. Adapters encode only what each medium requires. The same object may move through Bluetooth, Wi-Fi, IP,
WebRTC, SMS, packet radio, satellite, serial, delay-tolerant links,
shared terminals, feature phones, or human intermediaries.

## 28. Fast plane and slow plane

| **Plane**  | **Purpose**                           | **Typical content**                                                                                       |
|------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Fast plane | Tiny live coordination signals        | New Has/Need, match offer, acceptance, Working, release, completion, urgency, expiry                      |
| Slow plane | Eventual convergence and richer state | Ontology deltas, receipts, chain validation, key changes, revocation, community history, ranking evidence |

A scarce radio link SHOULD prioritize live human coordination over
background maintenance. Random validation and ontology synchronization
can wait for bandwidth; an urgent Need may not.

## 29. Semantic datagram

The wire representation is not yet frozen. A minimal semantic datagram
is expected to contain some subset of the following, with
transport-specific omission or compression when context makes a field
implicit.

| **Field**               | **Role**                                                 |
|-------------------------|----------------------------------------------------------|
| version                 | Protocol/encoding version                                |
| object fingerprint      | Duplicate suppression and object reference               |
| kind                    | Has / Need / selected control signal                     |
| ontology namespace      | Context in which token has meaning                       |
| semantic token          | Compact routing/matching reference                       |
| scope / lifetime        | Where/how long it may propagate, limited to authorized context; not precise location |
| priority / urgency      | Forwarding relevance where allowed                       |
| disclosure state        | Current OCA surface/capability hint                      |
| auth/integrity          | Proof or reference sufficient to reject tampering/replay |
| optional opaque payload | Encrypted or detached richer content                     |
| open_flag (Jitterbug, where applicable) | Message-carried local-topology expansion instruction; distinct from TTL, semantic scope and receipt-chain hop depth. |

## 30. Jitterbug: routing from the rind

Jitterbug is an autonomous, adaptive network topology designed for sparse and intermittent connectivity. Each participant maintains an economical set of local communication relationships. When an attempted communication encounters an obstruction, the participant opens additional local connection possibilities. The topology changes without a supervising node or a global network map. Communication remains constrained by actual contact availability.

There are two reference connectivity states: resting and expanded. The expansion instruction accompanies ordinary communication as `open_flag`. The initiating node sends a value of 3; a receiving node expands on a positive value and decrements the instruction for onward transmission, producing the reference sequence 3 → 2 → 1 → 0. Zero requests no additional expansion from that instruction and does not end ordinary message forwarding.

Each expanded node has an independent return timer. A new obstruction or receipt of a positive expansion instruction can renew expanded operation. Contraction restores economical connectivity while retaining useful connection experience. The propagation countdown does not govern the duration or degree of local expansion. A retained object that has already been forwarded is not, by itself, evidence of a new obstruction.

Jitterbug is independently specified in [Jitterbug Network Topology v0.3](https://github.com/om-design/JitterbugNetworkTopology/blob/c2543a277b644175091c4bec3051abc875a423fd/SPECIFICATION.md). That specification defines topology behavior and identifies open engineering choices. Has-Needs uses this topology to carry its own coordination and background communications; alternative transport implementations remain possible under §27. Connection counts, return intervals, precise trigger and renewal logic, duplicate handling and wire encoding are not fixed here. A three-tier expansion is an untested alternative, not the reference design.

Has-Needs adds a semantic forwarding mechanism to this adaptive topology. A small routing rind exposes only information a node is permitted to know. A relay can decide that a message is new, alive, locally relevant and historically likely to resolve through a particular neighbor without opening the protected payload. Connection experience and successful semantic resolution experience are distinct; neither grants additional disclosure or execution authority.

\[ NETWORK RIND \]\[ SEMANTIC RIND \]\[ ENCRYPTED OCA LAYERS \]  
  
Network rind:  
version \| fingerprint \| TTL \| hop/age \| novelty \| priority \| open_flag (where applicable)  
  
Semantic rind:  
H/N \| ontology namespace \| token \| scope \| disclosure class  
  
Payload:  
opaque unless explicit capability permits disclosure

The network-rind expansion instruction, where Jitterbug is used, is mutable transport metadata and is distinct from the semantic object's lifetime, scope and canonical identity. Its representation and integrity handling remain engineering decisions; forwarding MUST NOT alter protected canonical application meaning or expand the permissions under which a message may be relayed. This diagram identifies logical fields, not a mandatory wire format.

## 31. Routing toward resolution

Address-directed transport seeks a route to a known destination. Has-Needs discovery also has to find where a compatible Has or Need may be resolved, even when the resolving participant is not known in advance. The owner's proximity communities and permitted geographic scope are strongly weighted initial contexts. Has-Needs can additionally ask where a semantic class has recently found successful resolution. A local node might learn that token A4:17 has recently completed successful exchanges through neighbor B.
It need not know that A4:17 means potable water in order to prefer the
successful path.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Routing principle<br />
</strong>Jitterbug changes locally enabled communication relationships; Has-Needs can use those relationships to route exposed semantic intent toward historically successful resolution paths using only the message rind. Addressed delivery remains a valid transport operation.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### 31.1 Geographic relevance without location retrieval

Semantic routing may use permitted coarse applicability, locally held relevance evidence, or bounded spatial-match predicates. It never acquires a general right to discover participant coordinates. Geographic context is not a routable person-address; transport relays and semantic Friend nodes cannot request it. Coarse cell identifiers and repeated region queries may leak geography, so even apparently harmless routing hints must be reviewed as potential location oracles.

Jitterbug can route relevant intent without opening the protected location input. If doing so cannot be supported securely with available transport and computing resources, routing degrades or awaits further consent—it does not make the precise location retrievable.

### 31.2 Local relevance precedes wider propagation

Has-Needs favors proximity communities as initial semantic-routing environments, not merely as one source of map coordinates. This relevance policy is distinct from Jitterbug's local connectivity expansion. A larger set of available connections does not itself enlarge the authorized geographic or semantic scope of an object. Local Friend nodes and owner-authorized community peers can reuse compact ontology references and locally observed resolution paths, preferring likely helpful nearby or community-linked routes before expanding search across progressively broader authorized regions and networks.

**Heavily weighted locality is not mandatory local confinement.** The routing policy can consider urgency, scarcity, accessibility, transport, service coverage, successful resolution evidence, and declared user preferences. A regional supplier may outrank the nearest available peer when local fulfillment is unsuitable. Exact weights and optimization rules are implementation hypotheses for field testing, not fixed universal scores of participants.

Hierarchical geographic scope may be expressed by coarse regional tokens or successive authorized detail, with compact deltas when a Need's sphere of possibility expands or contracts. Reusable spatial cells, timing, forwarding paths, and neighborhood membership can create inference risks; the protocol must not publish personal coordinates or allow those hints to become a tracking oracle. Neither local community membership nor routing frequency constitutes evidence of identity or moral trust.

## 32. Semantic Friend node

A “shoebox” or other volunteered local node can act as a semantic Friend
node: a locally persistent replica, ontology cache, store-carry-forward
relay, offline rendezvous point, duplicate-suppression cache, integrity-checking
participant, and increasingly intelligent semantic router. People may
deliberately host and share useful ontology as a form of being helpful
to their family, peers, neighborhood, or profession.

The Friend node MUST NOT become the owner of the people or objects it
assists. Its intelligence improves routing but is not required for
participation: a dumb relay may forward; a smart Friend may prefer paths
associated with previous fulfillment. Custody and integrity checking do not
authorize execution; any delegated action follows §35.3.

<a id="33-existing-standards-worth-borrowing-not-inheriting-wholesale"></a>
## 33. Reusable standards and replaceable implementation components

Has-Needs can adopt mature standards for encoding, security, and delivery while retaining authority over its own semantics. CBOR is specifically designed for small
code/message size; COSE supplies signing/MAC/encryption structures over
CBOR; HPKE provides a standard public-key encryption construction; MLS
addresses asynchronous secure group messaging; Bundle Protocol v7
formalizes store-carry-forward for delay-tolerant networks. Bluetooth
Mesh provides TTL, message caching, managed flooding and directed
forwarding. These are candidate building blocks, not definitions of
Has-Needs.

## 33.1 Shared ontology as semantic compression

A local ontology should usually synchronize as a relatively expensive
seed event followed by append-style deltas. Once two peers share a
namespace and token dictionary, common meanings do not need to be
retransmitted in full. A constrained transport can send a compact token
plus only the semantic difference required for this interaction. The
receiving device reconstructs richer meaning from local context.

Initial synchronization:  
namespace A4 + token dictionary + selected resolution edges  
  
Later fast-plane message:  
N \| A4:17 \| qty=20 \| ttl=3  
  
Receiver reconstructs locally:  
A4:17 = potable water  
known substitutions / exclusions / recent resolution paths

This makes successful local coordination cumulative: the community
becomes cheaper to communicate within as shared semantic context grows.
A semantic Friend node may act as an ontology host or cache, but the
ontology remains scoped and selectively shareable rather than globally
authoritative.

## 33.2 Canonical meaning, transport expression and rendering

Has-Needs separates canonical meaning from both wire encoding and human
presentation. No semantic act—creating a Need or Has, understanding a candidate, accepting an exchange, or reviewing completion—depends inherently on written words or an externally fixed category. Implementations SHOULD offer accessible nonwritten interaction pathways wherever those acts are offered; a language-specific label is an optional local rendering, not the ontology itself.

The same semantic object may be aggressively compressed on
Bluetooth, rendered as plain text on a terminal or Deaf-accessible text
interface, spoken by a voice system, shown as an icon for low-literacy
use, plotted on a map, aggregated for an emergency manager, or supplied
to a local reasoning engine. None of these presentations is the
canonical object.

canonical Has/Need object  
\|  
transport-specific expression  
\|-- BLE  
\|-- SMS  
\|-- IP  
\`-- human relay  
\|  
local reconstruction  
\|  
renderer / reasoning  
text \| icon \| speech \| map \| agency view \| Sattva/AI

A Sattva-like deterministic reasoning layer may assist with semantic
normalization, ambiguity detection, matching, routing relevance,
compression, anomaly flags, and deciding when an expensive language
model is useful. It remains advisory: it does not become the authority
that decides whether a human Need is satisfied.

## 34. DXOS and SmallWeb placement

DXOS is relevant as an optional rich-peer substrate for local-first
replicated state: its ECHO layer provides secure P2P CRDT replication,
offline writes, multiple writers, and spaces. SmallWeb is relevant as a
lightweight way to instantiate community-facing services by mapping
directories to subdomains. Neither should define the wire primitive. A
Has or Need must remain meaningful if both are replaced.

**A DXOS Space is a replica-sharing boundary, not a field-level Has-Needs consent contract.** An owner-only local Space may retain private source objects; narrowly shared Spaces can hold expressly approved collaborative projections. Copying plaintext into a member-readable Space constitutes disclosure that may not be retractable later. Controlled live data SHOULD instead be served by an owner-authorized contract API that does not replicate the entire source. ECHO/HALO/MESH are candidate storage/identity/transport tools, not the sovereign identity authority or final receipt system. See [DXOS/OCA Architectural Choices](./Tech_Stack.md#data-and-replication).

# Part VII - Communities, communication and projects

## 35. Community is a purpose-scoped coordination space

**Community** means any voluntarily constituted grouping around a relationship, interest, goal, or exchange. It is not inherently geographic, municipal, residential, or institutional. A proximity community is only one subtype used when geographic relevance improves discovery.

The sovereign being exists outside communities by default. A community is an optional place for communication around any purpose or goal and may collect permissioned Has and Need objects, shared ontology fragments, project state, and task groups. Proximity communities are heavily weighted discovery environments: their locally relevant Has/Need propositions, permitted social context, and successful interaction evidence can guide useful matching before global search. Their value arises from the relationships and geographic feasibility they represent, not authority over members. It is logical rather than
identical to one server: state may be replicated across members,
semantic Friend nodes, cloud services, or local-first peers.

### 35.1 Sovereign participation and enduring communities

Sovereign entities can prove uniqueness without giving up identity. As such, you are able to enter collective spaces by mutual consent, without external ‘services’ like Facebook or Bluesky being involved. Has-Needs operationalizes it with a needs matching system that adapts to all interaction types.

This is the architectural objective; the risk-specific uniqueness mechanisms
remain subject to the security evaluation described in this specification.

A Need for collective space can establish a Community as an open-ended, one-to-many match. Purpose and chosen DAO governance policies are contract terms. All involved Has and Needs are connected in the WORKING state while the Need/smart contract executes; duration does not create a new kind of state or primitive. Constituent bindings may resolve under their own terms. Each community operation requires the authority established by the applicable agreement.

### 35.2 Sharing, pooling, and clustering

| Action | Authority |
|---|---|
| Share a Need or Has | Disclose it within a community; visibility alone grants no fulfillment authority. |
| Join a collective pooled Need | Accept the pool's terms, including any representative's bounded authority to accept collective fulfillment. |
| Consolidate a shipment or other logistics | Coordinate multiple individually controlled items under transport agreements; no collective acceptance authority is implied. |

Joining a community alone does not delegate a member's resources. An existing
Need retains its identity and provenance in each authorized context; references
in several contexts must not permit duplicate commitment. A collective pooled Need can execute under the representative authority granted by joining its terms while contributors are offline. Consolidated logistics retain the individual authorizations required by each participant's terms before execution.

Shipper agreements specify capacity, allocation, authorization cutoff, physical
readiness, departure, delivery, and missed-readiness consequences. An absent item
cannot be treated as shipped. Release, waiting, or a later shipment remain choices
to specify in the terms; automatic recommitment to changed terms is not implied.

**Recorded handoffs.** A driver scans and accepts package A onto the truck; the handing-over entity also records that handoff in the exchange. Departure at the agreed time need not wait for every anticipated shipment. At delivery, a representative authorized by a Community pooled Need can receive and scan its pooled items. Individually negotiated deliveries require the recipient or their explicitly authorized delegate. These are delegated actions within the WORKING state, with handoff evidence in the Need-owned journal, not new protocol primitives.

### 35.3 Owner contact and delegated service

Every interaction communicates with the relevant owner or explicitly authorized
endpoint. Hosting, caching, or checking bytes does not confer authority to advance
an agreement. Delegation defines which actions may be performed for whom and
within what bounds. Owner/delegate handoff, revocation, expiry, and concurrency
under disconnection remain open mechanisms; both must not independently commit
the same resource.

“I Need a friendly node” uses an ongoing community relationship, matched to the
shoebox / semantic Friend node's Has of storage, relay, or authorized execution.
The creator can bootstrap capacity and members can share its provision under
agreed terms. Redundancy and departure/repair responsibilities need explicit
design; storage custody alone supplies no execution authority.

### 35.4 Evidence retention and participant capacity

Compact authorization and journal/receipt references can be retained separately
from large media payloads. Member contributions, redundant copies, departure,
repair, retrieval, and expiry require explicit terms. An append-only reference
cannot reconstruct bytes after all copies are lost. Neither unlimited device
storage nor cost-free permanent media retention is assumed.

Cooperation under chosen delegation is intended to strengthen confidence and
community efficacy. Successful shared fulfillment may make future cooperation
feel safer; this is a design hypothesis to evaluate, not a measured guarantee.

### 35.5 Cooperation and connection emerge from exchange

A Need can produce a useful match; mutual agreement establishes a shared obligation; successful value exchange leaves reciprocal evidence; that evidence can support future cooperation. Participants may then choose to form a community or sub-community. These are available social transitions, not compulsory stages or a platform-owned relationship graph.

A disaster survivor, farmer, professional, volunteer, or public servant may be both a provider and recipient. Symmetrical Has/Need interactions avoid assigning permanent benefactor/beneficiary roles. Declining, negotiating, mutually cancelling, or withdrawing from a community under agreed terms preserve self-determination rather than marking social failure.

## 36. Communication follows semantic context

Communication follows the Need/smart contract throughout the WORKING state. Negotiation, decisions, delegation, handoffs, and contract-relevant communications accrue in the append-only journal and are encapsulated in the canonical receipt at successful completion, with the chosen encryption and disclosure. An open-ended Community Need can continue accumulating communications under its terms and stream them to secure storage through the same composable API mechanism. A person leaving may take their own content
and authorized history; other participants may retain legitimate copies
of material that was already shared with them.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Record distinction<br />
</strong>Receipts preserve successful value exchanges. Journals remain appendable while their Need contracts execute in the WORKING state.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 37. Sub-communities instead of noise-control bureaucracy

When attention becomes dense around a subproblem, participants can form
a sub-community rather than forcing one giant channel to rely on
increasingly elaborate notification filters. The same grammar repeats
fractally.

Build House  
Framing  
Electrical  
Service Entrance  
Permit Coordination  
Materials  
Inspection

Each community and sub-community has a separate execution scope, journal,
membership permissions, and conversation context. Parent membership does not
automatically grant access to subgroup communications. Sharing selected status
or aggregate attributes requires explicit permission. A VM per Need is a possible
implementation, not a required runtime.

A sub-community is not merely a chat channel. It can have its own Has,
Need, members, ontology, disclosure boundaries, conversations, and
receipts. When no longer useful, activity simply decays; useful receipts
and ontology evidence remain.

## 38. Project management emerges from Has/Need coordination

A project such as “build the house” can be a community whose unresolved
Needs and available Has objects constitute much of the live project
state. Kanban boards, Gantt charts, maps, budgets, and checklists become
views over the same semantic substrate rather than separate systems of
record.

COMMUNITY: Build House  
  
Needs: permit \| excavation \| framing \| electrical \| roofing \|
inspection  
Has: architect \| excavator \| carpenter \| truck \| donated lumber \|
budget  
  
Each accepted match -\> WORKING / pending journal -\> successful exchange -\> receipt -\> new
Has/Needs; cancellation or non-completion adds no receipt

### 38.1 Commercial-style accountability in governance and aid

In ordinary commerce, a broken promise may quickly cost a vendor
the sale. Governance and humanitarian aid can have slower, more diffuse
feedback loops. Has-Needs applies the same evidence-producing agreement
grammar to all of them.

For example, a citizen expresses a Need for a municipal service. The
municipality is not obliged by the protocol merely because it was asked.
But when the authorized agency agrees and the involved Has and Needs are connected in the WORKING state,
the contract can expose an agreed deliverable, responsible participant,
clock, deadline, and escalation rules within permitted scopes.
An unresolved backlog or recurring delay can become observable as a workflow problem. Accepted promises thereby generate operational evidence that can make resourcing and management bottlenecks visible to authorized participants. The intention is to encourage diligence and responsive governance without presuming fault or substituting for due process. Completing the job creates canonical outcome evidence;
an internal ticket alone is not proof that the Need was met.

The mechanism provides visibility into accepted obligations. Legal
enforcement, due process, public policy, and veracity of physical
outcomes remain separate concerns.

### 38.2 Civic accountability and anonymous citizen exposure

Existing transparency and disclosure policies govern exposure of publicly funded operations; Has-Needs does not establish an additional civic transparency regime. Authorized responsibility, delegation, fulfillment, and expenditure records can support budget reconciliation and identify bottlenecks under those policies. **Citizen exposure MUST always remain anonymous.** Public accountability MUST NOT expose a citizen's identity, private chain, or unrelated Persona facets. Anonymous citizen exposure remains mandatory when an existing public-funding policy requires institutional accountability.

Owners of collective pooled Needs MAY choose to publish outstanding unmet Needs as a Community-visible datastream, within the authority and permissions of the pool. This is owner-controlled disclosure, not automatic publication of each member's Needs or journal. The stream MUST preserve anonymous citizen exposure. The protocol MUST NOT automatically assign citizen reputation or performance scores, or create a globally enumerable inventory. Existing-policy accountability views concerning public officials, agencies, expenditure, and service delivery remain available within their authorized scope. The protocol does not infer a public-disclosure entitlement merely from funding.

## 39. App entry and portable context

An outside participant MUST enter through the Has-Needs app. The app creates the participant's account and performs the onboarding needed to establish their Persona and owner-controlled participation. An invitation or link directs a person to app entry; it is not a standalone off-app signing, receipt-wallet, or email-based substitute for participation. The account supports the participant's sovereign context rather than transferring ownership of identity, contributions, or receipt history to a service.

Workers who already participate can enter a new project with selected capabilities, provenance, and locally useful ontology available to their Persona Manager. They do not need to be recreated inside the project's database. The Community receives only the authorized projection relevant to the task. A new project or Community membership does not expose the person's core chain or create a new identity authority.

## 39.1 Data Views are sovereign projections

Data Views are a major interaction feature. They let a participant render, filter,
group, sort, compare, and act on objects they own or are authorized to see without
creating a second system of record. A Data View is a projection over the same
Has-Needs substrate.

Examples include:

- all of my current Needs;
- all of my current Has objects;
- everything I currently have in Working;
- my completed exchanges and receipt lineage;
- objects relevant to one persona, family, project, community, or place;
- an emergency-manager operational picture derived from consented reports;
- a project board, timeline, resource layer, budget view, or Gantt view.

A Data View MAY combine owned objects with objects explicitly disclosed by others,
derived aggregates, ontology, and locally computed routing or resolution evidence.
The view MUST NOT silently expand the participant’s authority over underlying objects.
Changing a view changes representation and attention, not ownership.

## 39.2 The globe/map is the primary literacy-agnostic spatial renderer

The primary rich interface is globe- or map-based because geographic reference is integral to semantic context. The globe never implies that actual participant locations can be retrieved. It renders only owned or expressly authorized spatial applicability, permitted coarse regions, and derived compatibility; an unknown or protected position is not an invitation to infer a map pin.
The spatial interface is valuable because geography, proximity, direction, scale,
movement, and relationship can be understood with minimal dependence on literacy,
language, or institutional vocabulary.

The globe is therefore best understood as a Data View over a participant’s sovereign
information space. It may render the user’s own Has, Need and Working objects, local
ontology, candidate matches, community projections, routes, hazards, receipts,
or permissioned public resources as icons, layers, relationships, and spatial patterns.

What appears on the globe depends on the active Persona, OCA disclosure state,
permissions, semantic scope, and selected Data View. It is not a window onto a
globally enumerable database.

A person affected by disaster might see nearby resources and unresolved Needs.
An emergency manager might see a consented fire-status layer and response assets.
A farmer might see produce, buyers, transport, water, weather, and market-day
commitments. A displaced person entering a town might scan a QR code and receive a
local resource view without surrendering identity. The underlying protocol objects
remain the same.

Rich visual interaction favors direct manipulation, icons, spatial layers, simple gestures, and locally meaningful symbols. Text, speech, SMS, terminal,
screen-reader, and other renderers remain first-class alternatives. Renderer choice
MUST NOT alter protocol semantics.

## 39.3 RGB layers as a visual lingua franca

The rich interface renders heterogeneous sovereign data sources into RGB visual layers. RGB is a presentation and composition surface, not the canonical
storage format and not a claim that arbitrary semantic data can be uniquely encoded in
a single color value.

A source may be a Has, Need, receipt-derived history, sensor stream, location history,
weather field, transaction history, community aggregate, ontology category, or other
authorized data. Its underlying representation remains intact. The renderer maps
selected dimensions into a color field, gradient, intensity, pattern, or other RGB layer.

This creates a common interaction language across otherwise unrelated data while
preserving provenance back to the originals.

## 39.4 Data Stories are live semantic expressions

A Data Story exists as soon as selected layers are related by an operator. It does not
need to be saved, named, published, packaged, or exchanged first. The expression itself
is already a meaningful derived view.

For example:

    rainfall_24h + (dew_point_today × cassava_crop)

is a Data Story at the moment it is rendered. It expresses a situated relationship
between current environmental conditions and a specific crop. The underlying rainfall,
dew-point, and crop data remain intact; the expression creates a temporary semantic
relationship among them.

Simple mathematical or logical operators MAY include addition, subtraction, difference,
intersection, multiplication, thresholding, masking, normalization, and temporal
comparison. The operator set is an interface choice, but each derived expression SHOULD
retain provenance to its inputs, transformation, time scope, and permissions.

A Data Story MAY remain transient. If useful, it MAY be saved or named, becoming a
reusable derived object or live view. It may then serve as an input to another story,
be shared with a person or community, or be offered as a Has in a value exchange.

## 39.5 Streamed Data Stories as value exchange

A Data Story MAY also be a bounded live stream computed from continuously changing
inputs. A participant can expose the derived stream without necessarily exposing the
underlying raw sources.

Another participant may express a Need for the resulting data product. The owner may
respond with a compatible Has whose contract specifies the story, transformation,
resolution, frequency, duration, compensation or reciprocal value, and disclosure
conditions.

This makes data sharing an ordinary Has/Need value exchange rather than a platform
privilege.

# Part VIII - Security, adversarial conditions and graceful degradation

## 40. Security goals

- Authenticate objects and transitions without requiring universal
  identity exposure.

- Prevent unauthorized modification and replay of protected protocol
  objects.

- Limit disclosure to Persona/OCA policy and explicit contract
  progression.

- Avoid centralized or network-wide enumeration of other participants’ Needs, Has objects, histories, and identities while preserving full owner visibility into a participant’s own state and permissioned local holdings.

- Permit local/offline verification of as much evidence as practical.

- Preserve enough distributed evidence to recover continuity after
  device/key loss.

- Minimize the consequences of compromised relays, caches, and community
  services.

- Keep algorithm choice replaceable so prototype cryptography can be
  hardened later.

## 41. What cryptography can and cannot prove

Cryptography can prove control of keys, integrity of statements,
continuity of object lineage, and mutual attestation of completion. It
does not automatically prove that a physical claim is true. Someone can
sign a false Has. The protocol relies on the exchange itself, optional
class-specific validation, and later evidence to distinguish claims from
outcomes.

## 42. False Has and physical truth

If a participant claims to have 5,000 liters of water and a collector
arrives to find none, the attempted exchange fails. That non-completion creates no exchange receipt, automatic penalty, or public negative ledger event. The owner remains free to choose future counterparties; the protocol does not automatically deprioritize a participant for this non-completion. For safety-critical semantic classes the Need may require
additional attestations or measurements before Working or completion.

## 43. Long-latency harms and exposure tracing

Completion means the agreed exchange occurred; it does not mean the
exchange was universally safe forever. The architecture’s immutable
lineage can become especially valuable when harm is discovered later. If
a well, tanker, material batch, shelter, or medicine source is later
found unsafe, participants may determine whether their own receipt
lineage intersects the source and selectively warn others who can prove
relevant exposure. Later evidence updates interpretation without
rewriting the original completed history.

## 44. Key/device loss

Because counterparties retain their own matching evidence, the forest of chains acts as a distributed partial backup of historical existence without any one counterparty possessing the whole person. Recovery may be patchy and still sufficient. Has-Needs prioritizes enough continuity to resume sovereign participation, not perfect historical reconstruction.

## 45. Network suppression

A hostile actor that physically controls all available communications
can suppress traffic; no cryptography can force a disconnected radio to
transmit. Has-Needs reduces the value of controlling one infrastructure
by making useful organization cheap to regenerate: direct peer-to-peer,
local Friend nodes, community services, SMS/radio relays, human
intermediaries, and other paths can coexist. The system should prefer
multipath availability over dependence on one authoritative network.

## 46. Ontology poisoning

A malicious actor may publish bad semantic mappings or misleading
service claims. The damage is limited by local ranking, source
provenance, human acceptance, and the fact that completion evidence is
contextual rather than a universal truth score. A public ontology is
advisory; it does not overwrite a person’s private understanding merely
because it is widely published.

## 47. Extreme scarcity

Has-Needs cannot create absent physical resources. Scarcity, triage,
eligibility, rationing, lottery, or vulnerability rules can be expressed
in Need scope and contract conditions or in transparent
community/governance processes. The matching layer should not silently
invent distributive-justice rules.

## 48. Graceful degradation ladder

AI + rich UI + cloud + mesh + shared ontology  
\|  
local nodes + cached ontology  
\|  
peer-to-peer devices  
\|  
SMS / radio / terminals  
\|  
human relay  
\|  
"Who has this?" / "Who needs this?"

The primitive survives because it formalizes a human behavior that
predates the technology. The technology enhances reach, privacy,
persistence, validation, and efficiency; it should not become a
prerequisite for the underlying coordination pattern.

# Part IX - Reference prototype profile and validation plan

## 49. Prototype objective

The next reference implementation tests the complete semantic loop before
attempting industrial-strength cryptography or a production mesh. The
goal is not a polished application. It is to demonstrate that the
primitives remain sufficient under increasingly difficult scenarios.

## 50. Reference Prototype Profile A (replaceable)

The following is a deliberately conservative implementation profile for
experimentation. It is not part of the architectural core and may be
replaced without changing Has-Needs semantics.

| **Function**             | **Candidate**                                            | **Reason**                                              |
|--------------------------|----------------------------------------------------------|---------------------------------------------------------|
| Canonical encoding       | CBOR (RFC 8949)                                          | Compact, deterministic-capable binary representation    |
| Signing/container        | COSE (RFC 9052) with a standard supported signature      | Avoid inventing message-security framing                |
| Prototype signatures     | Ed25519 or equivalent audited library                    | Fast, small keys/signatures; implementation convenience |
| Recipient encryption     | HPKE (RFC 9180) or high-level audited library equivalent | OCA capability payloads / per-recipient disclosure      |
| Private spatial predicates | Owner-local checks; HE with MPC/PSI as candidates | Experimental privacy-preserving matching; no retrievable coordinates and no fixed cryptographic construction |
| Hash                     | SHA-256 or another established cryptographic hash        | Object/receipt commitments and duplicate fingerprints   |
| Object IDs               | Random 128- or 256-bit values with domain separation     | Simple prototype uniqueness; no global allocator        |
| Group messaging          | Optional MLS (RFC 9420) only where justified             | Not required in core; useful for richer communities     |
| Delay tolerant relay     | Borrow Bundle Protocol concepts; do not require BPv7     | Store/carry/forward, expiry, custody-like behavior      |
| Local-first rich replica | Optional DXOS/ECHO experiment                            | Offline CRDT state; not wire authority                  |
| Community app shell      | Optional SmallWeb experiment                             | Rapidly instantiate views/services; not identity root   |

## 51. Three-person complete-loop simulation

The first reference simulation uses three participants: Alice
creates a Need, Bob has a compatible Has, and Carol runs a semantic
Friend node. The Friend must be able to relay the object without reading
protected payload. Alice and Bob progressively disclose, accept, enter
Working, communicate, complete, receive the same canonical receipt,
append local receipt pointers, and update their local ontology/routing
evidence.

N31 CREATED  
N31 TOKEN=A4:17  
N31 DISCLOSURE=0  
  
H82 DISCOVERED  
MATCH N31 \<-\> H82 PROPOSED  
  
DISCLOSURE -\> 1  
MATCH ACCEPTED  
N31 + H82 -\> WORKING  
  
VALUE EXCHANGED  
CANONICAL RECEIPT R44 CREATED  
R44 copied to both participants  
local chain entries point to HASH(R44)  
  
Core loop records the successful value exchange and referenced objects; cancellation, expiry, and non-completion append no receipt.  
Optional distribution-subtype experiments separately define quantity and remainder behavior.  
  
Local ontology / semantic routing evidence updates

### 51.1 Additional V1 conformance cases

- **Need authority:** Multiple Hases match one Need; a match alone never assigns a resource, and only the Need's valid authority can accept an assignment.
- **Offline community delegation:** An owner preauthorizes bounded community action, becomes unreachable, and a representative progresses fulfillment; owner-addressed journal updates are delivered after reconnection. Invalid or expired delegation cannot authorize new action.
- **Parallel independent progress:** Multiple Needs advance at different times without a global recovery scheduler or institutional delivery cycle.
- **Data-use permission:** Missing, expired, revoked, wrong-purpose, and wrong-recipient tokens cannot authorize protocol-mediated disclosure.
- **Cross-border proof:** A participant selectively presents verifiable receipts and attestations without revealing unrelated private-chain entries or requiring a functioning home institution.
- **Interrupted finalization:** A partition between chain writes cannot be represented as completed bilateral receipt verification.

## 52. Required tabletop / integration tests

| **Test**                  | **Scenario**                      | **Pass condition**                                                               |
|---------------------------|-----------------------------------|----------------------------------------------------------------------------------|
| T1 Pair                   | 1 Has -\> 1 Need                  | Identical receipt; both local chain pointers verify                              |
| T2 Distribution subtype | Optional quantity-aware Need contract serves several recipients | Execute the subtype's authorized quantity and lineage rules; do not impose remainder accounting on the core |
| T3 Aggregate              | many Has -\> 1 Need               | One Need completed from independent capability sources                           |
| T4 Offline Friend         | Recipient unavailable             | Friend stores/carries/forwards without payload disclosure                        |
| T5 Fire-status query      | Agency wants local intelligence   | Agency expresses Need; citizens voluntarily answer with Has; no Need enumeration |
| T6 Aggregated food Needs  | Aid provider wants demand picture | Derived count/area appears without transferring ownership of individual Needs    |
| T7 Unfulfilled Has | Claim is not fulfilled at pickup | No exchange receipt, automatic non-completion penalty, or negative ledger entry; any demonstrated integrity discrepancy is handled separately |
| T8 Device/key loss        | Participant loses primary device  | Sufficient continuity rebuilt from backup + counterpart receipts/attestations    |
| T9 Delayed contamination  | Water source later unsafe         | Users can determine exposure lineage; historical receipt remains immutable       |
| T10 Sub-community         | Project becomes noisy             | Participants bud a scoped group; Has/Need grammar unchanged                      |
| T11 Transport degradation | Cloud and internet removed        | Local/peer/human mechanisms preserve basic coordination                          |
| T12 Ontology novelty      | Unexpected resolver succeeds      | New local resolution edge emerges without taxonomy rewrite                       |
| T13 AI action boundary    | Agent proposes a perfect match    | Agent cannot sign, mutate state, disclose data, or write a receipt                 |
| T14 Consent packet        | Recurring personal-data request   | Exact prior approval executes minimally; changed terms return to human            |
| T15 Agency deadline       | Accepted service Need is delayed  | Authorized view shows obligation and elapsed time, without inventing completion   |
| T16 Bazaar discovery      | Vendor seeks interested buyers    | No global enumeration or nonrespondent profiling required                        |
| T16a Universal geography  | Local, mobile, regional, remote, unknown and withheld objects | Each has geographic applicability without any mandatory recoverable participant position |
| T16b Non-retrievable location | Adversary inspects public objects, receipts, journals, relays and authorized APIs | No path returns actual participant coordinates or durable exact-location fields |
| T16c Protected proximity | Private position inputs and a bounded match query | Only authorized compatibility result; test collusion, adaptive repeated probes, location inference, latency and constrained-node cost |
| T16d Dynamic possibility | Need is locally scoped; rental-truck Has expands pickup range; truck later unavailable | Match scope expands and contracts with capability changes, without relocating or locating a person |
| T16e Coarse-to-fine scope | Two allowed regional possibility sets overlap at a broad level | Candidate discovered without exact coordinates, unnecessary fine disclosure, or location-recovery API |
| T16f Community-weighted discovery | Local community has repeated relevant successful exchanges, remote candidate also exists | Local resolution paths receive strong default weight, remote options remain accessible, and no trust score is created |
| T16g eUTXO/NFT design correspondence | Need has conditional transitions; Has has unique identity and provenance | Authorize, bind, and resolve through native Has-Needs objects, Pending events, and reciprocal receipts |
| T17 Receipt discrepancy   | Corresponding receipt hashes differ | Treat any difference as tampering; immediately grey-list both participants and propagate the flag peer-to-peer until resolved |
| T18 Mutual cancellation | Participants agree to end a WORKING binding | Preserve authorized Pending history and apply valid release terms; append no receipt and impose no automatic non-completion penalty |
| T19 Local chain distinction | Matching receipts have different previous-chain pointers | Compare canonical receipt hashes; local chain differences alone do not trigger grey-listing |

Additional contract-composition cases (21 October 2026):

| Test | Pass condition |
|---|---|
| C1 Simultaneous encrypted receipts | Required peers write identical canonical receipts simultaneously and mutually verify without requiring plaintext or core-chain disclosure. |
| C2 Contractual expiry | Apply only authorized release terms; append no receipt for expiry, impose no automatic penalty, and do not reoffer delivered or consumed assets. |
| C3 Non-completion | WORKING and non-completion have no receipt-chain effect; create no failure receipt, automatic penalty, or negative ledger. Bound assets remain unavailable to other goals. |
| C4 Community storage stream | The composable API preserves contributor and subgroup permissions when communications move to secure storage. |
| C5 Delegated delivery | Sender and driver record custody; departure follows terms; pooled representatives and individual delegates act only within receiving authority. |
| C6 Self-pruning tree | Actual fulfilling worker informs recent effective routing; hierarchy and authorization remain available for fallback. |
| C7 Outward hops | Each participant independently initiates outward random verification after completion, distinct from Jitterbug transport. |
| C8 Civic evidence | Existing public-funding disclosure policies govern institutional accountability; citizen exposure always remains anonymous. Optional Community-visible unmet pooled-Need streams expose no private chain and assign no automatic citizen performance score. |
| C9 Corrected amount | Cancel an original ten-item contract and mutually accept a new six-item contract; only successful completion of the new contract yields a receipt. The original gains no partial-success or cancellation receipt. |
| C10 App entry | An invitation directs an outside participant to app onboarding and account creation; no standalone off-app receipt wallet or email-only exchange is substituted. |
| C11 Duplicate assets | Bound assets cannot be silently reoffered; duplicate representations can expose integrity anomalies. Only demonstrated applicable integrity discrepancy triggers grey-listing, never mere non-completion. |

Additional Jitterbug topology conformance cases (26 November 2026):

The following cases apply when an implementation uses the Jitterbug reference architecture. They supplement, rather than replace, Has-Needs transport degradation and semantic-resolution cases. They are proposed checks, not passing test results.

| Test | Pass condition |
|---|---|
| J1 Local obstruction | When an attempted transfer is obstructed, the node opens additional locally enabled relationships without supervisory coordination. A physical contact that does not exist is not reported as a successful connection. |
| J2 Countdown and contraction | A positive count requests local expansion and decrements on onward transmission. Zero requests no additional expansion; the independent local return condition determines contraction. Only two reference connectivity states are used. |
| J3 Retained object | A successfully forwarded object remains locally stored without another attempted communication. Retention or inactivity alone is not treated as evidence of new obstruction. |
| J4 Structural observation | The implementation distinguishes potential contacts, locally enabled relationships and actual usable links. Increasing scan rate or copying alone does not demonstrate topology expansion. |
| J5 Experience | A node contracts and later encounters a similar obstruction. Useful connection experience can survive contraction; record how the declared selection policy uses it. |
| J6 Message coupling | Trace the expansion instruction accompanying ordinary communication. Separate control-wave implementations are identified as alternative profiles. |
| J7 Has-Needs separation | An expanded connection can carry an opaque authorized Need and facilitate discovery, without disclosing protected payload or extending scope. Transport arrival alone creates no match, WORKING state, successful receipt or grey-list finding. |
| J8 Partition | No delivery is claimed across a permanent separation without a feasible path. Measure the duration and aggregate resource cost of repeated expansions; do not infer a global bound from the countdown. |

Additional journal and community cases:

| Test | Pass condition |
|---|---|
| T20 Out-of-order completion | A is connected in the WORKING state before B; B completes successfully first and its receipt appends first, without rewriting history. A cancellation alone appends no receipt. |
| T21 Abandonment | Preserve the accepted obligation and progress; do not fabricate mutual closure from silence. |
| T22 Pool versus cluster | An offline pool contributor's prior delegation is honored; a cluster obtains required individual authorizations. |
| T23 Owner/delegate overlap | Hosting alone supplies no authority; reconnection cannot authorize conflicting commitments. |
| T24 Subgroup privacy | Share selected status with a parent without exposing subgroup conversations. |
| T25 Storage and departure | Identify responsible retained copies and recovery limits; a hash is not a substitute for lost payload bytes. |
| T26 Graph interpretation | Distinguish short history, cancellation, dispute, unresolved Working, and actual hash discrepancy. |
| T27 Multi-persona chain isolation | One participant exchanges under unrelated personas | Each exchange appends to one owner-held receipt history; outsiders cannot correlate personas or traverse undisclosed relationships. |
| T28 Vendor Need for one personal field | Vendor asks for shoe size and use terms | Only the relevant owner-approved field/predicate can be returned; no other persona facet, global directory lookup, or inferred consent is exposed. |
| T29 Participant-originated data Has | Participant offers an attested audience characteristic; vendor offers value | Semantic match and incentive negotiation occur before optional disclosure; no unsolicited dossier or forced transfer of a social graph. |
| T30 Revocable live API | Owner grants bounded current-data access and revokes it | Future access fails after revocation is effective; earlier authorized disclosures and signed evidence are preserved. |
| T31 Standing sovereign declaration | A participant issues a signed no-default-permission declaration | A conforming requester cannot access protected facets without a current owner-authorized grant; the declaration remains verifiable without exposing unrelated identity. |
| T32 OCA metadata versus values | Requester obtains Capture Base and sensitive overlays | No protected value becomes accessible merely because its metadata or sensitivity is known. |
| T33 Narrow predicate projection | Vendor requests one-time shoe-size compatibility | Vendor receives only the authorized result, not the size or adjacent information; adaptive probing is controlled. |
| T34 DXOS replication scope | Owner shares projection in a Space and revokes live access | Private source object was never replicated; future API release stops; previous readable copies are not claimed retractable. |
| T35 Provenance layers | Derived output cites OCA bundle, attested source, transformation, grant, and receipt | Schema, origin, permission, and outcome can be verified as separate claims without exposing all inputs. |

These are review cases, not claims of implemented or passing behavior.

## 53. Evaluation metrics

Evaluation distinguishes **architecture conformance** (does the mechanism preserve its invariants?), **operational results** (are Needs actually resolved?), and **human outcomes** (are the intended trauma-informed and prosocial effects experienced?). The first two do not prove the third.


- Time to first useful resolution, not merely time to first data
  collection.

- Number and proportion of Needs reaching completed exchange.

- Amount of personal data disclosed per successful resolution.

- Number of steps requiring institutional mediation versus direct
  resolution.

- Ability to function under partition, intermittent connectivity and
  loss of a node.

- Accuracy with which useful aggregate response pictures emerge from
  consented exchanges.

- Rate of unnecessary retransmission and duplicate processing on
  constrained transports.

- Geographic match coverage for fixed, mobile, broad-region, remote, unknown and withheld contexts, without retrievable personal location.

- Time, messages, and match quality for proximity-community-first discovery compared with wider-scope search; impact of mobility-capability changes on match coverage.

- Privacy-preserving compression of authorized geographic scope deltas at multiple resolutions, including the leakage of reusable location-adjacent region tokens.

- Location-inference exposure from repeated spatial predicates, metadata, compromised endpoints, and collusion; computational and bandwidth cost of protected matching.

- Human comprehension: can participants explain why a match was proposed
  and what will be disclosed next?

- Ontology efficiency: do successful local paths become easier/cheaper
  to discover over repeated trials?

- Recovery quality after key/device loss: can the participant resume
  useful interaction with a partially reconstructed history?

### 53.1 Participatory evaluation of prosocial effects

Field research can examine participant-reported agency, dignity, disclosure control, felt safety, belonging, reciprocal contribution, confidence in agreements, and willingness to cooperate again. It can test whether accepted obligations become more responsive, whether people can participate without institutional mediation, and whether language, literacy, disability, or connectivity change access.

Negative findings also matter: pressure to disclose, coercive pooling, exclusion from collective spaces, excessive confidence in relationship displays, unwarranted suspicion from unresolved obligations, inaccessible uniqueness attestations, and misread automated suggestions. A refusal to transact is not social failure. Data gathered about psychological or social effects remains consented and must not become an instrument of profiling or scoring.

## 54. Expert review questions

1.  Can the two-primitives-plus-binding model express the hard scenarios
    without inventing hidden central state?

2.  Can non-enumerability be maintained while still supporting useful
    emergency aggregation and public-interest situational awareness?

3.  What minimum uniqueness/anti-Sybil properties are required by risk
    class, and which cryptographic constructions best satisfy them
    without global identity exposure?

4.  Can OCA capability transitions be made compact enough for
    constrained links without creating dangerous metadata side channels?

5.  What network-rind metadata is required to implement Jitterbug's local connectivity adaptation, and what semantic-rind information is required for Has-Needs resolution? Which representations and integrity mechanisms preserve scope and privacy? Evaluate topology behavior independently of semantic discovery before assessing the integrated system.

6.  How should canonical receipts commit to match conversation without
    making private communication unnecessarily durable?

7.  What is the smallest recovery protocol that can re-establish
    continuity from counterpart receipt evidence after key/device loss?

8.  How should a Friend node learn routing success while preventing its
    local routing table from becoming a covert reputation or
    surveillance system?

9.  Which transport adapters can preserve the same semantics at radically different bandwidths, and what fields can be inferred rather than transmitted? Which HE/MPC/local-check combinations can provide useful non-retrievable spatial predicates without enabling a location oracle?

10. What formal properties can be proven about core lineage and, for quantity-aware contract subtypes, conservation,
    duplicate suppression, and non-enumerability in a reference
    implementation?

# Appendix A - Compact conceptual schemas

## A.1 Need

Need {  
relation = NEED  
need_id  
issuer_ref  
ontology_ns  
token  
satisfaction?  
scope?  
geo_context  // applicability; no shared exact position
contract?  
expiry?  
oca_ref?  
auth  
}

## A.2 Has

Has {  
relation = HAS  
has_id  
issuer_ref  
ontology_ns  
token  
capability?  
scope?  
geo_context  // applicability; no shared exact position
oca_ref?  
auth  
}

## A.3 Working

Working {  
relation = WORKING  
working_id  
need_refs\[\]  
has_refs\[\]  
agreed_terms  
geo_constraints?  // agreed applicability, not participant location
disclosure_state  
release_conditions?  
attestations  
}

## A.4 Canonical Receipt

Receipt {  
receipt_id  
working_id  
need_refs\[\]  
has_refs\[\]  
resolution_claim  
actual_exchange  
geo_evidence?  // explicitly authorized only; not exact participant location
resulting_lineage\[\]  
communications_bundle  // complete communications or protected integrity-bound attachments  
participant_metadata\[\]  // independent plaintext or encrypted choice  
readiness_attestations\[\]  // all parties on same canonical version  
completion_attestations\[\]  
}

## A.5 Participant-local chain entry

ChainEntry {  
previous_entry_hash  
canonical_receipt_hash  
local_timestamp_or_sequence?  
local_attestation  
}

The receipt fields above are illustrative. `resolution_claim` and completion attestations describe the successful value exchange under the completed contract. They MUST NOT encode cancellation, expiry, or non-completion as an exchange receipt. An accepted smaller amount is recorded only through the new contract described in §10.1, never as partial success of the cancelled original. Each party controls its own optional metadata and exposure. Exact encoding, encrypted-attachment access, obligation disposition, and pending-journal references remain open schema work.

# Appendix B - Illustrative message flow

Alice / Persona Friend node Bob / Persona  
\| \| \|  
\| NEED N31 rind ------\> \| ---- cached/relay ---\> \|  
\| \| \|  
\| \<------ candidate response / match ------------\|  
\| \|  
\| -- OCA capability / more detail --------------\> \|  
\| \<-------------- reciprocal disclosure --------- \|  
\| \|  
\| ======== humans accept; Working W44 =========== \|  
\| \|  
\| \<-------------- working conversation ----------\>\|  
\| \|  
\| ================ completion =================== \|  
\| \|  
\| \<------ identical canonical Receipt R92 ------\> \|  
\| \|  
local chain local chain  
append HASH(R92) append HASH(R92)

# Appendix C - Terms

| **Term**             | **Meaning**                                                                                                                                        |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Has                  | An independently addressable sovereign claim of available capability/resource.                                                                     |
| Need                 | Self-contained executable smart-contract object holding its conditions, permissions, and optional logic.                          |
| Working              | `WORKING` relation state entered together by accepted Has and Need objects while the Need executes.                                                                                     |
| Receipt              | Identical immutable successful-exchange record containing communications, participant-specific optional metadata and disclosure, and completion/readiness attestations.                                                    |
| Grey-list            | Shared ontology chain-level flag applied to both participants when corresponding receipt hashes differ; treated as tampering until resolved. |
| Mutual cancellation | Authorized ending of the original WORKING binding without an exchange receipt or automatic penalty; accepting a different amount requires a new contract. |
| Pending journal | Need-owned append-only evidence of accepted commitments and authorized progress, including unresolved obligations. |
| Forest of chains     | Independent private receipt histories maintained by Persona Managers; not a public ledger or global identity directory. | 
| eUTXO blueprint | The Need's model of explicit contract conditions, authorization, and state transitions. |
| NFT blueprint | The Has's model of unique identity, provenance, and continuity. |
| Persona Manager      | Concierge maintaining an individual's sacrosanct private chain and managing external interactions through their user-created personas.                             |
| Standing sovereign declaration | Owner-signed statement withholding default consent to protected identity uses and directing permission requests to an explicit agreement. |
| Revocable access capability | Per-contract, limited live API or equivalent capability enforced by Persona/OCA policy and disabled for future access upon revocation. |
| OCA | Overlays Capture Architecture; Capture Base and linked overlays supply contextual metadata, not access permission. |
| Authorized projection | A selected value, proof, view, or stream disclosed under owner-approved Persona Manager and contract policy. |
| Layered provenance | Separately verifiable schema, origin, transformation, grant, execution and resolution evidence. |
| Semantic Friend node | Volunteered local node that can cache, relay, host ontology, provide rendezvous/replication, and optionally route using local resolution evidence. |
| Ontology token       | Compact semantic reference meaningful inside a namespace.                                                                                          |
| Resolution edge      | Local evidence that a semantic/path relationship actually produced a completed outcome.                                                            |
| Candidate generator  | Search or AI component limited to discovering and ranking possible matches, without authority to execute exchange.                                |
| Consent packet       | Owner-defined or specifically approved field-scoped data projection and bounded permission for use.                                               |
| Non-enumerability    | Property that Has/Need discovery occurs by semantic encounter rather than privileged browsing of a complete central inventory.                     |
| Geographic applicability | Contextual region, route, coverage, destination, remote or unknown spatial relevance; not the participant's actual location. |
| Unretrievable actual location | No protocol operation or durable shared artifact returns a person's precise position; side-channel and query inference risk require threat-model analysis. |
| Protected proximity | Consent-bounded comparison of geographic compatibility; HE, MPC, and owner-local computation remain candidate approaches. |
| Jitterbug | Autonomous adaptive topology for sparse network resiliency: two local connectivity states, obstruction-responsive expansion, a message-carried propagation instruction, independent contraction and retained connection experience. Has-Needs uses it with permission-scoped semantic forwarding. Detailed topology behavior is defined in the independent Jitterbug specification. |
| Fast plane           | Low-bandwidth live coordination messages.                                                                                                          |
| Slow plane           | Background synchronization, validation, receipt and ontology convergence.                                                                          |

# Appendix D - Selected evidence and implementation references

These references are informative. They support the disaster rationale or
identify mature implementation components worth evaluating; none is
claimed to define Has-Needs.

**\[1\] Hobfoll et al. (2007), “Five essential elements of immediate and
mid-term mass trauma intervention.”** Identifies safety, calming,
self/community efficacy, connectedness and hope as empirically supported
principles. [<u>Source</u>](https://pubmed.ncbi.nlm.nih.gov/18181708/)

**\[2\] IASC Guidelines for Mental Health and Psychosocial Support in
Emergency Settings (2007).** Major inter-agency humanitarian guidance
spanning community mobilization, coordination, information, protection
and recovery.
[<u>Source</u>](https://www.who.int/publications/i/item/iasc-guidelines-for-mental-health-and-psychosocial-support-in-emergency-settings)

**\[3\] Norris et al. (2008), “Community resilience as a metaphor,
theory, set of capacities, and strategy for disaster readiness.”** Major
resilience synthesis emphasizing social capital,
information/communication and community competence.
[<u>Source</u>](https://pubmed.ncbi.nlm.nih.gov/18157631/)

**\[4\] UNDRR (2023), Thematic report on local, Indigenous and
traditional knowledge for disaster risk reduction in the Pacific.**
Calls for stronger integration, documentation and access to
local/Indigenous/traditional knowledge.
[<u>Source</u>](https://www.undrr.org/publication/thematic-report-local-indigenous-and-traditional-knowledge-disaster-risk-reduction)

**\[5\] RFC 8949 - Concise Binary Object Representation (CBOR).**
Compact/extensible binary data format designed for small code and
message sizes.
[<u>Source</u>](https://www.rfc-editor.org/rfc/rfc8949.html)

**\[6\] RFC 9052 - CBOR Object Signing and Encryption (COSE).**
Signatures, MACs, encryption and key structures over CBOR.
[<u>Source</u>](https://www.rfc-editor.org/rfc/rfc9052.html)

**\[7\] RFC 9171 - Bundle Protocol Version 7.** Standards-track
store-carry-forward / delay-tolerant bundle protocol.
[<u>Source</u>](https://www.rfc-editor.org/rfc/rfc9171.html)

**\[8\] RFC 9180 - Hybrid Public Key Encryption (HPKE).** Standard
hybrid public-key encryption construction suitable for
recipient-specific protected payloads.
[<u>Source</u>](https://www.rfc-editor.org/rfc/rfc9180.html)

**\[9\] RFC 9420 - Messaging Layer Security (MLS).** Asynchronous group
key establishment with forward secrecy and post-compromise security.
[<u>Source</u>](https://www.rfc-editor.org/rfc/rfc9420.html)

**\[10\] Bluetooth Mesh Protocol Specification v1.1 and Directed
Forwarding overview.** TTL, message caching, managed flooding,
friendship behavior and directed forwarding are relevant transport
precedents.
[<u>Source</u>](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/MshPRT_v1.1/out/en/index-en.html)

**\[11\] DXOS ECHO documentation.** Current example of P2P CRDT
replication, offline writes and client-held data; candidate rich-peer
substrate only.
[<u>Source</u>](https://dxos.org/docs/echo/introduction/)

**\[12\] SmallWeb documentation.** Current example of lightweight
app/service instantiation from directory/subdomain structure; candidate
community interaction shell only.
[<u>Source</u>](https://www.smallweb.run/docs/guides/http)

# Closing statement

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Has-Needs in one paragraph<br />
</strong>The protocol starts with two independently addressable
sovereign objects: Has and Need. They are not rows in a central database
and are not globally enumerable. They discover one another through
scoped semantic matching; people decide whether to bind them into
Working; accepted obligations persist in the Need-owned pending journal;
disclosure increases only as permitted; agreed final resolutions produce
identical canonical receipts. Successful fulfillment evidence informs a local,
self-pruning map of what has actually worked; cancellation does not imply success. Communities, agencies, AI, cloud services, mesh
networks, and richer applications may all participate, but none becomes
the owner of the person or the authoritative inventory of the
world.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

