# Has Needs — Positive Ownership and Private Data

**Preliminary legal position and protection strategy**  
Om Design · December 22, 2026

## Executive position

Has Needs is designed around **positive ownership**: the person remains the authority over their private data and grants specific permission for a defined use. The system’s protection comes from making **permission a prerequisite to data use**, then recording what the permission covered. The agent can help process a request; it does not own the data, invent authority, or silently act for the person.

This is a stronger data-governance architecture than relying on a platform’s general privacy notice alone. Permission is part of the system’s operating path: a recipient must have an authorized scope, and the system’s records can preserve the agreement and its outcome. That is a design advantage, not a claim that code by itself creates universal property rights or guarantees every legal remedy. The effect depends on faithful implementation, the parties’ agreements, the surrounding law, and what a recipient does after receiving information.

## 1. Positive ownership as an operating rule

Conventional privacy systems often let an organization collect information under its own account, service terms, and policy, then ask individuals to trust how that organization will use it. Has Needs reverses the starting point:

- The person’s core history is private and is not a globally browsable account record.
- Personas expose bounded facets for particular interactions without making the core chain or unrelated personas available.
- A participant can authorize a particular data item, stream, or derived representation for a defined purpose and context.
- An authorization does not silently grant access to neighboring information, future data, or another persona.
- A community, agency, vendor, or service provider receives only the authority described by the agreement and applicable delegation.
- The person receives the primary notice of detected unauthorized changes or exposure, subject to delivery and implementation limits.

The resulting model is not merely “the organization says it protects data.” It is a protocol boundary that is intended to prevent an interaction from proceeding without the required authorization.

## 2. The system path: validate, authorize, execute, record

The phrase “Pydantic at the front door, Ontology at the ledger, pure agent, no side effects” is a useful shorthand when applied carefully to Has Needs:

1. **Validate the request at the front door.** Check that an incoming object has the required structure and fields. Valid shape is not permission; validation must not be mistaken for authorization.
2. **Check the authority.** The Persona Manager and kernel apply the owner’s existing scope and the agreement’s conditions. A proposed expansion must be presented to the affected person and cannot take effect without specific authorization.
3. **Let the agent assist without taking authority.** AI may interpret authorized context, ask clarifying questions, and propose candidate matches. It cannot accept a match, enter WORKING, disclose personal information, execute an exchange, or write receipts.
4. **Record the event that actually occurs.** Accepted commitments and their authorized progress are distinct from successful exchange receipts. V1 records a WORKING outcome as a completed exchange or a cancelled event; only a successful exchange produces the reciprocal completion receipt. These records have different meanings and must not be collapsed into a generalized activity or reputation log.
5. **Let ontology emerge from use.** Has Needs does not impose one shared ontology on every culture or community. A person can maintain a personal ontology and choose whether relevant meaning derived from an exchange is shared locally or regionally, including encrypted semantics where the recipient’s context can decrypt them.

“Pure agent, no side effects” therefore means **no unapproved side effects**. Has Needs intentionally changes state when people authorize an agreement or record its outcome. An agent cannot create that authority on its own.

## 3. A human airgap in the agent loop

Has Needs gives AI a bounded role in candidate discovery and interpretation. The agent can search authorized context, find possible matches, and bring useful candidates into view. It does not decide which candidate is “best,” accept a match, enter WORKING, disclose personal information, execute an exchange, or write receipts. A human chooses whether to proceed.

Giving an agent the job of understanding intent and selecting the best choice turns human context into a decision problem the agent must define for itself. It starts chasing proxies for “good,” and the person is left with an approval function for a decision the system has already made. Has Needs preserves a deliberate human airgap within the automated process. Choosing a favorite is a human strength; that choice is essential to forming the match and authorizing the next step.

The agent’s search is grounded by Has Needs’ semantic data form and local relevance. Meaning and context travel with the object being matched, so the agent has a constrained, situated task: find relevant possibilities from declared information. The canonical triplet, [entity, relation, context], is readable by people and machines. It gives the agent explicit details to compare and numbers to process, rather than asking it to reconstruct a whole person or infer an ideal preference model. This narrows opportunities for hallucinated intent, while leaving the human to judge whether a candidate feels right. It cannot eliminate model error; a candidate remains a proposal, and the authorization gate prevents an AI output from becoming an action by itself.

The structured, context-rich format can also make matching far less computationally expensive than repeatedly asking a general-purpose model to infer intent from unstructured descriptions. Agents can compare declared fields and contextual relevance directly, reserving heavier interpretation for cases that actually need it. The expected cost reduction may be orders of magnitude, depending on the data, workload, and implementation; the realized savings should be measured rather than assumed.

The dog analogy describes both the agent’s energy and its boundary. An eager dog let loose to chase squirrels can become absorbed in its own hunt, then in its own reasoning about what makes a good choice. In Has Needs, “running” is the agent’s ongoing work across the circulating field of available Has and Need objects. Each agent searches the objects it can reach under the owner’s permissions and local relevance, looking for candidates that matter to its own person. This lets the dog spend its energy on what it is good at and enjoys: running, crunching numbers, and comparing details. It need not pretend to understand human preference or choose for its person. The agents do not need a global inventory of everyone or every object. They bring back more useful “sticks,” and leave the human to choose a favorite. The agent has no role in copying or overriding its person.

A useful completed exchange adds new, contextual evidence through the chain and, where the owner authorizes it, can enrich local or shared ontology. That evidence helps the agent recognize relevant possibilities sooner on its next run. The “satisfaction goal” is an analogy for this emergent performance: a shorter turnaround from search to a useful, human-chosen outcome. No one gives the agent a universal theory of human preference or dictates each step toward improvement. Its matching gets better through use, as authorized, recorded outcomes give it more grounded context. The person experiences the satisfying sequence of seeking, finding, choosing, and reaching a goal, with tangible connection and benefit in the local community. The familiar seek-to-result experience that Amazon is famous for can be directed toward that reciprocal local outcome.

The loop does not guarantee a safe model by itself. Implementations must specify what event data is used, how it is minimized and retained, whether model training occurs, and how authorization and deletion limits apply. Under V1, the AI must not possess capabilities that bypass the authorization gate or infer additional permission.

## 4. What the record can establish

Has Needs uses agreements, cryptographic integrity, and reciprocal receipts to preserve evidence of what participants recorded. In appropriate cases, this can support evidence of:

- which personas participated in a recorded interaction;
- what terms and scope the parties accepted;
- whether a receipt has remained intact and corresponds to the other participant’s receipt;
- whether an authorized exchange was recorded as completed; and
- the provenance of a claim within the chain that made it.

The federal E-SIGN Act generally prevents an electronic signature or record from being denied legal effect solely because it is electronic, for covered transactions. That rule does not make every digital agreement valid: formation, intent, authority, notice, required disclosures, capacity, and transaction-specific rules still matter. See [15 U.S.C. § 7001](https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title15-section7001&num=0&edition=prelim).

A signature, hash match, or receipt establishes only the properties it is designed to establish. It can show integrity, authorship under the relevant key, authorization, or consistency between records. It does not independently prove that a physical event occurred as described, that a claim is true, that a person had legal authority, or that a court will enforce every term.

## 5. The legal boundary of “ownership”

“Ownership” is the project’s architectural principle: the person controls access to their private data and can grant bounded uses. It should not be presented as a blanket assertion that all information about a person is property, that all statutory rights are transferable, or that one contract binds every downstream recipient.

In the United States, legal protections for personal information are distributed across consumer-protection law, sector-specific privacy rules, state statutes, contract, intellectual-property and publicity rights, and other doctrines. Which rules apply depends on the data, the parties, their activities, and the jurisdictions involved. The stronger Has Needs claim is specific: **the architecture makes authorized permission the precondition for system-mediated use and preserves evidence of the permission’s scope.**

That can give an individual more direct and inspectable control than an arrangement where a platform’s policy is the primary governance mechanism. It does not eliminate legal obligations or physical realities outside the system.

## 6. Application to major legal areas

### Privacy promises and actual practice

The Federal Trade Commission can challenge unfair or deceptive practices under Section 5 of the FTC Act. Product descriptions, privacy disclosures, consent screens, and actual technical behavior need to match. A promise that access is “permission-gated” must be tested against direct disclosure, metadata, inference, software updates, partner integrations, and compromised devices. See the [FTC’s overview of its enforcement authority](https://www.ftc.gov/about-ftc/mission/enforcement-authority).

### Third-party content and platform functions

Section 230 may limit certain claims that would treat a qualifying interactive computer service as the publisher or speaker of information provided by another content provider. It is not a general immunity for a product, its own conduct, its own content, privacy or security failures, or every claim involving user information. The statute has express exceptions, and application depends on the claim and facts. See [47 U.S.C. § 230](https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title47-section230&num=0&edition=prelim).

Has Needs’ architecture may help distinguish user-authored claims from system conduct, but legal status follows actual functions and conduct, not project terminology.

### Health and other sensitive information

HIPAA applies to covered entities and business associates as defined by the statute and regulations; it does not cover every app that handles health information. HHS explains that an app facilitating access at an individual’s request alone does not automatically become a business associate. A service operating on behalf of a covered entity and handling protected health information may have a different role. See [HHS guidance on app access](https://www.hhs.gov/hipaa/for-professionals/faq/does-hipaa-require-a-covered-entity-or-its-ehr-system-developer-to-enter-into-a-business-associate-agreement.html) and [HHS guidance on business associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html).

Some consumer health apps outside HIPAA may be covered by the FTC Health Breach Notification Rule. Whether Has Needs or a particular deployment is covered depends on its actual functions and data flows. Review the [FTC’s Health Breach Notification Rule guidance](https://www.ftc.gov/business-guidance/resources/health-breach-notification-rule-basics-business) before handling health-related data.

Location, children’s information, biometrics, intimate communications, and community knowledge may trigger additional legal or ethical obligations. Has Needs’ granular authorization model helps define intended access, but does not replace those obligations.

### Data after disclosure

Permission can limit what a participant is authorized to do and create an evidentiary record if they exceed that scope. But once information has been disclosed, the protocol cannot guarantee recovery of every copy, deletion from every device, or erasure of a model’s prior influence. Agreements, technical controls, data minimization, retention limits, and legal remedies must work together. The system should never imply that revoking future access automatically recalls previously disclosed data.

## 7. Protection work before deployment

Positive ownership is most credible when product behavior, contracts, and operations reinforce the same boundary. Before a public deployment:

- Define the operator’s legal entity, ownership of code and documentation, contributor terms, and responsibility for maintenance.
- Write participant and partner agreements that identify each party, authorized purposes, permitted data, retention, onward disclosure, security duties, incident notice, and remedies.
- Make consent interfaces show the actual data, recipient, purpose, duration, and consequences. Separate permission to receive data from permission to create or use derivatives.
- Maintain a written security program, threat model, access controls, key-management plan, software-update process, and incident-response procedure.
- Minimize collection and metadata; document what the operator, vendors, AI components, and partners can technically observe.
- Establish rules for model inputs, learning, retention, and deletion. Keep rejected candidates and private deliberation outside learning inputs unless a person specifically authorizes another use.
- Review each agency, health, payment, research, and service integration for the legal role it creates. Use appropriate partner agreements where required.
- Substantiate public claims about privacy, ownership, AI behavior, and security with implementation evidence. Avoid claims of absolute privacy, guaranteed deletion, universal legal ownership, or automatic enforceability.
- Evaluate cyber, technology errors-and-omissions, general, and directors-and-officers coverage with qualified counsel and an insurance professional.

## Conclusion

Has Needs’ distinctive legal and technical proposition is **positive ownership**: the individual’s permission is the gate, and the record preserves the scope of permission and the outcome of the authorized interaction. AI may help people find relevant possibilities and learn from executed events, but it does not own the data, choose on the person’s behalf, or manufacture authority.

That architecture can make private-data governance more direct, testable, and evidentiary than a policy-only model. Its legal strength will come from aligning the protocol, implementation, agreements, and real-world practices around the same rule.

---

*This is a preliminary systems-focused legal analysis, not a legal opinion or a substitute for advice from counsel reviewing the specific entity, implementation, contracts, and deployment.*
