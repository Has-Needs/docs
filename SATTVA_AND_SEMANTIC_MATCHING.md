# SATTVA and Semantic Match Discovery

**Status:** architectural research and implementation proposal. This document does not add normative V1 behavior until the relevant mechanisms are adopted, specified and tested.

## 1. Purpose

SATTVA is a method for recognizing relevant situations by learning from a person's selected successes. Its smallest useful test is simple:

> Please export your favorite deals ever.

Those selected deals become wells. A well is not a copy of every event surrounding a success. It is a locally retained reference structure from which the Persona Manager can recognize related conditions in a later stream of activity.

A completed value exchange updates the relevant ontologies as a new **value-pair**. The value-pair is the completed relationship between what one side had or contributed and what the other side needed, accepted or received. It gives each participant a new, grounded reference for future recognition.

SATTVA can operate as a standalone product, such as a private deal-resonance agent, or as a matching component inside Has Needs. In either case, the user's internal deals remain under the user's control. The product supplies the method, rubric, encoding and model updates. It does not require the product operator to receive the user's deal data.

## 2. The semantic object

Has Needs already has a compact semantic grammar:

```text
[entity, relation, context]
```

The triplet is the beginning of an encoding surface, not a universal ontology. People and communities supply the meaning. A local ontology gives the triplet its additional relationships, terms, successful examples and contextual distinctions.

### 2.1 Encoding in ordinary terms

Encoding does not mean making a secret copy of a person's experience. It means finding a compact way to refer to a pattern that the person already recognizes.

Suppose a person says:

```text
This kind of customer, in this situation, responded well to this kind of deal.
```

The system can encode that as a relationship among:

```text
what was present
what was needed or offered
what conditions surrounded it
what happened next
```

The resulting reference is more like a useful shape or route marker than a duplicate of the original deal. It lets the system ask whether a new situation has the same important structure without reopening every old document.

The encoding becomes powerful when the reference is shared. Two people who use the same reference can recognize the same pattern with less explanation. They do not need to exchange their complete histories. They can share only the part of the pattern needed for the present interaction.

```text
private experience
-> selected pattern
-> shared reference
-> faster mutual recognition
```

The shared reference reduces interpretive effort. It does not transfer ownership of the underlying experience.

### 2.2 What “shared ontology” does and does not mean

“Shared ontology” is shorthand for overlapping references, not a pooled database. Each participant maintains their own meanings, history and private context. A locally relevant interpretation comes from the participant's own receipt-chain, selected wells, relationships and authorized community context.

Several declarations remain independent:

```text
self declaration       = what I say about my own state
community declaration  = what this community says about its shared context
cultural provenance    = the history carried by a meaning or relationship
receipt-chain evidence = completed exchanges held by its owner
```

None of these automatically proves or replaces the others. A community cannot speak for a person merely because the person participates in it. A person's self-declaration does not become community history without a relevant relationship. Cultural provenance can enrich meaning without becoming ownership of an individual's identity.

There is only one object in this architecture that even remotely resembles a database: the individual's own receipt-chain. Even that is not a database of the person's digital existence. The owner controls it, and it records selected evidence of completed exchanges. It does not expose the private core, unrelated relationships, locations, wells, or the most important parts of the person's digital existence unless the owner authorizes a specific projection.

### 2.3 Relevance as compression from a common reference

The most direct way to understand relevance is compression from a common starting point. If two objects begin from the same meaningful reference, the system does not need to encode everything twice. It encodes the shared part once and describes the remaining difference.

```text
common reference
-> shared structure
-> encoded difference
```

Let `R` be a common reference and `L(x | R)` be the number of information units needed to describe `x` using that reference. The distance from the reference can be expressed as:

```text
d_R(x, y) = L(y | x, R)
```

The smaller the additional description required, the closer the structures are in that reference frame. A compression gain between two objects can be expressed as:

```text
G_R(x, y) = L(x | R) + L(y | R) - L(x, y | R)
```

When `G_R` is large, the two objects share enough structure that describing them together is substantially cheaper than describing them separately. That is a mathematical basis for relevance.

The same operation appears at several scales:

```text
value-pair -> well
well -> local ontology
present node -> this-next
persona -> community reference
community -> shared cultural reference
```

At each scale, the question is similar: how much of the next object is already explained by the reference we share? Relevance is therefore not merely a label attached after matching. It is the reduction in encoding effort produced by shared structure.

### 2.4 Minimal ontology introduction and signal degradation

An ontology can introduce itself with three elements:

```text
O_i* = [reference commitment, age or shared epoch, transition signature]
```

The reference commitment identifies the shared semantic starting point for this interaction. The age or epoch carries shared history and cultural provenance. The transition signature combines the currently active wells with the predicted `this-next` relationship.

The Contract supplies permissions and capabilities. The relevant persona or chain supplies authority through a scoped challenge when the interaction requires it. Those elements remain available to the execution layer without enlarging the ontology's introduction packet.

This arrangement makes the shared reference a compression dictionary. The first interaction establishes or confirms the dictionary. Later messages reuse it and send only what has changed:

```text
first message:  reference + age + transition
later message:  age delta + transition delta
```

The information cost can be described as:

```text
L(packet) = L(reference) + L(age) + L(transition)
L(next packet | shared reference) = L(age delta) + L(transition delta)
```

The shared reference can therefore make later packets much smaller without discarding meaning. Common terms, common well patterns and common transition structures receive short codes. Unusual changes receive longer descriptions because they require more information.

Signal degradation should reduce detail in a controlled order:

| Available signal | Remaining function |
|---|---|
| Reference + age + transition | Identify the shared frame, carry provenance and derive the next local step |
| Reference + age | Identify the shared frame and its historical context |
| Reference + transition | Recognize a structural pathway and attempt local resolution using cached age |
| Transition only | Present a local hypothesis that requires further context or challenge |

Each reduced form has a narrower meaning. A node can decline to advance when the remaining signal cannot support a valid interpretation. Signal loss reduces resolution and actionability; it does not create an invented meaning or expose unrelated data.

The smallest useful packet therefore depends on the interaction. A cached friend relationship may need only an age delta and a transition delta. A first encounter requires the reference commitment. A Contract requiring authority adds the scoped challenge. This is graceful degradation through semantic layers rather than repeated transmission of complete records.

### 2.5 The shared reference can shift

A shared reference is not frozen vocabulary. Friends can encounter a new case, notice that the old interpretation was incomplete, and adjust the reference together.

```text
shared reference
-> new experience
-> local correction or addition
-> updated shared reference
```

The older reference remains useful for the cases it describes. The newer reference helps with cases that have changed. The shift is authorized by the people using the reference and can be limited to the relevant friends, community or Need.

This creates a form of internal trust without creating a public reputation system. Friends improve one another's ability to recognize conditions, explain decisions and anticipate useful next steps. The benefit comes from reduced misunderstanding and accumulated shared experience, not from exposing private histories or ranking people.

No one has to surrender their complete ontology. A person can share a small, purpose-specific projection while keeping the deeper wells, identities, locations and chain contents private. Sharing the reference improves the interaction at nobody else's expense and does not require anyone to endanger themselves to make the system useful.

For a local ontology `O_i`, define an encoding function:

```text
Enc(O_i, x) -> z_i
Dec(O_i, z_i) -> x'
```

`x` is an authorized semantic object, usually a triplet with context. `z_i` is its representation in the local ontology. `x'` is the locally recoverable interpretation. The same source object can have different encodings in different ontologies without either ontology being globally wrong.

This is semantic compression. The system reduces the effort required to recognize and interpret a recurring structure. It does not need to store or manage a copy of every underlying document, message, or data stream.

## 3. Wells and hypertraining

Let a well be a set of selected successful exemplars:

```text
W_k = {x_1, x_2, ..., x_m}
```

The well's useful output is a learned local pattern, not a replacement for the exemplars:

```text
P_k = Learn(W_k, O_i)
```

Hypertraining means giving unusually strong weight to these selected successes when the local ontology is updated. It does not mean that the system declares every similar event successful. It means that the user's own chosen examples become a high-value reference for subsequent recognition.

For a live activity `a`, SATTVA computes correspondence with a well:

```text
s(a, W_k) = Similarity(Enc(O_i, a), P_k)
```

The similarity function may compare the entity, relation, context, temporal conditions, quantities, participants, sequence and outcome conditions. The comparison is local to the authorized ontology and its available wells.

## 4.1 The `this-next` pathway

SATTVA's semantic encoding can carry a `this-next` relationship: a pointer from the current situation toward the next resource, community, persona endpoint or relevant object.

```text
this-next = [resource reference, permitted context, validity]
```

The pointer is not a precomputed route and does not contain a global coordinate. Each node resolves it through its own local ontology and current relationships:

```text
LocalResolve(O_i, this-next, context_i)
    -> azimuth_i
    -> range_i
    -> next permitted encounter
```

The same pointer can therefore produce different local results:

```text
same pointer
-> different local ontology
-> different relevance
-> different possible next step
```

A node with relevant shared ontology, community context or prior successful relationship may derive a useful bearing and range. The same local instruction can be presented to every reachable node. Only the node whose own frame resolves the instruction correctly advances toward the resource. Other nodes do not need to know which node succeeded or where the successful traversal went. They may find the pointer meaningless, return no route, or remain silent. That is a property of locality, not a failure of universal interpretation.

The pathway is recursive:

```text
this-next
-> local bearing and range
-> encounter
-> new this-next
-> local bearing and range
-> encounter
```

The origin carries a semantic direction. Each node supplies its own navigation. No participant needs a global map, a precomputed hop chain, the destination's address or the origin's actual location. The successful node is identified only when it presents the expected hash and the next valid evidence.

## 5. Resonance and epiphany threshold

The user's working rule is:

```text
number of wells resonating × log of distance = epiphany threshold
```

Let:

```text
R(a) = {k : s(a, W_k) >= τ_k}
N_R(a) = |R(a)|
```

Then a first formal expression is:

```text
E(a) = N_R(a) × log(d(a))
```

where `d(a)` is the relevant semantic or structural distance between the live activity and the resonating well pattern. Term age is a separate signal. The distance is not automatically temporal or geographic.

In a practical implementation, the logarithm would normally use a normalized positive quantity such as `log(1 + d)`. The important architectural point is preserved: a single resemblance is weak evidence; multiple independently resonating wells can make a previously obscure relationship salient. Distance changes the amount of convergence needed before the system presents the pattern for human attention.

SATTVA should expose the wells and correspondences that produced the signal. It should not return an unexplained scalar or silently convert resonance into a decision.

### 5.1 Temporal age and semantic distance

Temporal data has a specific place in the model: the age of a term, ontology, well or relevant contract condition. Age is shared history. It carries cultural provenance: evidence that a meaning, relationship or interpretive structure has existed across time and has been available to a community of participants. That historical depth is itself a form of value. Older ontology can therefore contribute to a trust signal because it carries accumulated provenance, not merely because the data structure has survived.

For ordinary match relevance, the primary distance is semantic distance:

```text
d_sem(x, y) = distance between the encoded structures of x and y
```

Temporal age and semantic distance therefore play different roles:

```text
age        -> depth of shared history and cultural provenance
semantic distance -> closeness of the current structure
```

They should not be collapsed into one undifferentiated distance value.

### 5.2 Resonance as a transition signature

The last step in a chain can have a recognizable signature even when the next resource belongs to a different domain. Its signature is the statistical pattern of well activations produced by the encryptor's output, together with the transition from present state to likely next state.

For node `i`, define:

```text
A_i(present) = [s(present, W_1), s(present, W_2), ..., s(present, W_m)]
```

The node's transition signature is:

```text
Σ_i = [A_i(present), P_Oi(next | present, history), this-next]
```

The signature does not require the receiving node to know the original domain. A well in another domain may recognize the same transition pattern: the same kind of movement from the current condition toward the next useful condition. This is structural resemblance across domains, not an assertion that the objects themselves are identical.

The local ontology can therefore be expressed as a predictive relation:

```text
based on where you have been here,
here is where you are likely going
```

That prediction is the connection between encoding and traversal. Well activations identify the current pattern; `this-next` carries the predicted direction; the receiving node derives its own azimuth and range from its local context.

### 5.3 Completion feedback and search release

A completed value-pair returns a success vector to the local ontology:

```text
V_success = Feedback(completed_value_pair, intended_outcome, actual_outcome)
```

The vector strengthens, weakens or differentiates the relevant well activations according to the result. It also changes search state. Once an asset has been successfully consumed or committed to the completed value-pair, the system releases it from ordinary search history and stops proposing that same object as available.

```text
successful completion
-> success vector updates local wells
-> asset is removed from ordinary matching
-> search stops for that consumed object
```

This is not a reputation event. It is a state transition from searchable availability to completed disposition.

## 6. Recursive prequential encoding

SATTVA can be understood as recursive prequential coding at several scales:

1. The user encodes experience by selecting a successful deal.
2. The well encodes recurring structure from selected deals.
3. The local ontology encodes the meanings and distinctions that make the well usable.
4. A live activity is encoded using the current ontology.
5. The system predicts which wells may correspond.
6. The user observes, accepts, rejects or ignores the suggested relevance.
7. The completed value-pair updates the ontology for the next prediction.

For a sequence of events `x_t`, an ontology `O_t` assigns a code length:

```text
L_t(x_t) = -log P_Ot(x_t | x_<t)
```

A recurring value-pair pattern becomes cheaper to recognize because the local ontology has a better code for it. This is the mathematical sense in which semantic compression can reduce interpretive load without reducing the underlying world to a single database.

## 7. Semantic traversal without a global overview

The traversal mechanism is separate from RoPE-style sequence position. Each node maintains a local frame. A directed connection can carry:

```text
T_i→j = [this-next, bearing, range, expected_hash, challenge, partner_pointer]
```

`this-next` is the carried semantic instruction. The bearing and range are the receiving node's local resolution of that instruction. They do not require a global map. The encountered entity presents the expected hash, supplies a random transaction and returns its pointer to the partner chain from its own local perspective.

The traverser evaluates one relationship at a time:

```mermaid
flowchart LR
    A[Local direction] --> B[Encounter node]
    B --> C[Hash correspondence]
    C --> D[Random transaction]
    D --> E[Partner-chain pointer]
```

The traversal does not complete a Has Needs exchange and does not write a completion receipt. It produces local evidence for discovery or corroboration. Only the actual successful exchange consumes the asset and writes reciprocal receipts to the participating chains.

## 8. Shared ontology and statistical relevance

Let a local ontology be represented as weighted concepts and relationships:

```text
O_i = (V_i, E_i, w_i)
```

For two authorized ontology projections, a simple weighted concept overlap is:

```text
Ω_V(O_i, O_j) =
  Σ_v min(w_i(v), w_j(v))
  -----------------------
  Σ_v max(w_i(v), w_j(v))
```

Relationship overlap can be calculated similarly over `E_i` and `E_j`. A combined overlap can then be defined as:

```text
Ω(O_i, O_j) = λΩ_V + (1 - λ)Ω_E
```

This does not mean that two people with shared vocabulary must trust one another. It means that their signals are more likely to be mutually decodable and therefore more likely to produce a useful candidate match.

For a Need `n` and a Has `h`, a local relevance function may combine:

```text
M(n, h) =
  αΩ(O_n, O_h)
  + βS_success(n, h)
  + γC_contract(n, h)
  + δF_execution(n, h)
```

Where:

- `Ω` is shared ontology overlap.
- `S_success` is correspondence with authorized successful wells or completed exchanges.
- `C_contract` is compatibility with the Need's stated terms.
- `F_execution` is local feasibility, including authorized fuzzy geographic applicability when the executing Contract permits it.

The coefficients and thresholds are local or profile-specific. `M` is a candidate-generation measure, not a universal reputation score and not an authority to accept the match. The Need owner chooses. The Has owner consents. Mutual acceptance creates WORKING.

### 8.1 Multiplying evidence

The additive expression above can be understood as a log-likelihood form. In ordinary likelihood terms, each compatible signal contributes a factor:

```text
Odds(useful match | evidence)
=
Prior odds
× LR_ontology
× LR_value-pair
× LR_transition
× LR_provenance
× LR_contract
```

The value-pair matters because it is completed, grounded evidence rather than a predicted resemblance. If a current Need resembles a well, shares an ontology projection, follows a similar `this-next` transition and corresponds to an older shared value-pair, the statistical likelihood of a useful candidate can rise substantially.

This does not mean that the system predicts successful completion with certainty. It means that several compatible pieces of evidence make the candidate more relevant to present for human judgment. The likelihood factors must be calibrated because the signals may be correlated. Repeated copies of the same evidence must not be counted as independent value-pairs.

The statistical claim is therefore narrow and useful:

```text
greater shared ontology overlap
→ lower interpretive distance
→ greater probability of useful correspondence
→ faster local discovery
```

The probability should be measured against actual human-selected outcomes, not assumed from vocabulary overlap alone. Shared ontology is a relevance prior, not proof of value.

## 9. SATTVA as a standalone product

The standalone product can use the same mechanics without requiring Has Needs:

```mermaid
flowchart TD
    A[Export selected successful deals] --> B[Create private wells]
    B --> C[Build local ontology]
    C --> D[Observe authorized activity stream]
    D --> E[Find resonating wells]
    E --> F[Present matched patterns and reasons]
    F --> G[User accepts or rejects relevance]
    G --> C
```

A practical first product could accept a user's exported deal history and flag potentially relevant messages in Slack or another internal stream. The customer keeps the deal corpus in-house. The product operator can provide a prompt, paid API, rubric, model-specific tuning and version updates without receiving the underlying deals.

The output should show:

- which wells resonated;
- which semantic structures overlapped;
- what distance separated the current activity from the wells;
- what evidence was used;
- what the user can accept, reject or leave unresolved.

The system amplifies the user's expertise. It does not replace the user's judgment with an opaque general-purpose AI ranking.

## 10. SATTVA inside Has Needs discovery

Inside Has Needs, SATTVA becomes part of the private matching space surrounding each sovereign participant:

```mermaid
flowchart TD
    N[Need owner expresses Need] --> PN[Need Persona Manager encodes locally]
    H[Has owner expresses Has] --> PH[Has Persona Manager encodes locally]
    PN --> O[Compare authorized overlapping ontologies]
    PH --> O
    O --> W[Consult successful wells and exchange evidence]
    W --> T[Carry this-next through local resolution]
    T --> L[Each node derives its own azimuth and range]
    L --> T
    T --> M[Present candidate match]
    M --> D[Human decision and Has consent]
    D --> X[WORKING and Contract execution]
    X --> R[Successful exchange writes reciprocal receipts]
    R --> U[Authorized ontology update]
    U --> PN
    U --> PH
```

Has Needs supplies the sovereign contracts, authorization boundaries, private chains, reciprocal receipts and local execution space. SATTVA supplies a method for making authorized local meaning more useful during discovery.

The ontology is not a shared database. Shared ontology means overlapping structures that allow two local systems to decode one another well enough to identify a possible relationship. Each participant may retain a deeper private ontology and expose only the projection needed for the specific Need.

The structural alignment is direct:

| SATTVA function | Has Needs function | Structural relationship |
|---|---|---|
| Selected successful deal | Completed Has/Need exchange | A human-selected outcome becomes a new value-pair and evidence for future relevance |
| Well | Local ontology reference pattern | A compact semantic reference replaces repeated interpretation of the full history |
| Resonance | Private candidate discovery | The Persona Manager finds possible relevance without exposing every private match |
| `this-next` | Authorized next resource or persona endpoint | A semantic pointer moves through the network without carrying a global route |
| Local azimuth and range | Permission-scoped local traversal | Each node resolves the next step from its own relationships and context |
| Random transaction and partner pointer | Chain corroboration | A hop supplies locally testable evidence without exposing the whole chain |
| User acceptance | Need-owner choice and Has-owner consent | Resonance proposes; humans authorize the relationship |
| Value-pair completion | COMPLETE and reciprocal receipts | Only the fulfilled exchange consumes the asset, writes the canonical evidence and updates local ontology |

This alignment keeps the layers purpose-built. SATTVA does not become a contract engine, Has Needs does not become a universal data warehouse, and traversal does not become a global location service. Each layer carries the minimum state needed for the next local decision.

### 10.1 Community as the execution space

Has Needs can treat Community as a smart-contract execution space. The Community contract provides the shared container for members, purpose, scope, permissions, activity epoch, governance rules, responsibilities and completion conditions.

The contract shell is reusable while its governance module changes:

| Community use | Contract module |
|---|---|
| Two people trading a refrigerator for a washing machine | Mutual consent, asset handoff and completion |
| Knitting group | Membership, contributions, shared patterns and group decisions |
| DAO-governed Community | Proposals, quorum, delegation, treasury and dispute rules |

The same Community mechanism can therefore ingest a DAO's governance model or use a minimal bilateral rule set. The module governs activity inside the stated Community scope. It does not obtain authority over a member's private chain, unrelated assets, location or other personas.

Community activity can advance a shared epoch. Each participant separately tracks age from their own Contract Entry into WORKING. Shared epoch records Community history; individual WORKING age records the participant's contract history. This gives the execution space a common historical reference without requiring a separate version registry or a central membership database.

## 11. Open engineering decisions

The following decisions remain necessary before this becomes a protocol profile:

- the exact representation of a well and its version history;
- whether ontology overlap compares concepts, relationships, contexts, or all three;
- how semantic distance is normalized in the epiphany-threshold formula and how term age contributes separately;
- how ontology poisoning and manufactured successful examples are detected;
- how random transaction selection is challenged without exposing chain contents;
- what amount of node-local response variation is expected during traversal;
- how repeated observation of one chain is interpreted under different population and activity levels;
- how a `this-next` pointer is versioned, scoped and expired;
- how each node derives azimuth and range without turning local relationships into a global location map;
- whether a node may translate a `this-next` pointer toward a related resource or must return no route when the exact resource is not locally meaningful;
- how encrypted well-activation outputs expose an authorized transition signature without exposing the underlying wells;
- how the success vector updates wells and removes a consumed asset from ordinary search;
- how the system prevents repeated candidate outputs from reconstructing a protected origin or private graph;
- how human acceptance and rejection update SATTVA without creating a universal reputation score.

These are implementation and evaluation questions. They do not require Has Needs to become a central store of the data being compared.
