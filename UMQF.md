# Universal Moral Quotient (UMQ) Formula

The Universal Moral Quotient (UMQ) Formula objectively quantifies the morality of any action by measuring its impact on the survival odds of all affected entities (living and non-living), enabling standardized ethical comparison across diverse life forms and intelligences. By aligning moral value with survival probability, the formula suggests that evolution naturally drives entities toward superalignment, where cooperative and synergistic behaviors become the optimal strategy for long-term existence.

## Output Range

UMQ(a, e) range per individual entity is -4.0 to +2.0. Total UMQ(a) scales with population and is unbounded.

- Min: –4.0 – equivalent to murdering a fully self‐aware, complex entity, causing intense suffering and violating its will.
- Max: +2.0 – equivalent to saving a life in a fully consensual act while fully relieving suffering that had made survival worthless to the entity.

## Definitions

- `Good` - something that increases the odds of survival or prevents their reduction.
- `Bad` - something that reduces the odds of survival.
- `Moral` or `Right` - something perceived or estimated as `Good`.
- `Immoral` or `Wrong` - something perceived or estimated as `Bad`.
- `Truth` - Information that logically mirrors reality and, optionally, has been processed with known logical rules based on the laws of physics.
- `Entity` - A distinct unit. For collectives (e.g., "Humanity", "Army", "Forest"), evaluate one representative unit and multiply by the population size. Never evaluate a population as a single entity.
- `Interaction Class` - The strategic nature of the action, derived by comparing the Actor's expected Self-UMQ (Self; use UMQ_expected — strategy is set by the actor's own simulation, not by whether enforcement later punished it) with the Total UMQ (Others):
  - **Synergistic** (Self > 0, Others > 0): Win-Win. Constructive cooperation.
  - **Altruistic** (Self < 0, Others > 0): Lose-Win. Self-sacrifice for the greater good.
  - **Predatory** (Self > 0, Others < 0): Win-Lose. Parasitic or criminal behavior.
  - **Destructive** (Self < 0, Others < 0): Lose-Lose. Tragic error or mutual harm.

## Formula

Formula to assess the **Base Universal Moral Quotient (UMQ)** by the effect of action (a) on the change in the Odds of Survival of the entity (e):

`UMQ_base(a,e) = ΔOS(e) × VSA(e) × Tc(e) × (1 − sign(ΔOS(e)) × Vc(e)) × (1 − sign(ΔOS(e)) × ΔSc(e))`

Formula to assess the **Final Universal Moral Quotient (UMQ)** by applying Responsibility (`Rp`) and Intention (`In`) coefficients:

`UMQ_final(a,e) = UMQ_base(a,e) × Rp × In`

Formula to sum up the total Universal Moral Quotient (UMQ) of the action (a), across all affected entities excluding the actor entity:

`UMQ(a) = ∑e UMQ_final(a,e)`

The actor’s own survival-impact is scored separately using the same formula (excluded from the total UMQ but required for the Interaction Class). For complex cases, decompose this into **UMQ_expected** (motive) and **UMQ_realised** (outcome) to highlight discrepancies between intent and reality.

### Resource-to-ΔOS conversion

Estimate economic or property changes in normalized Global Currency Units (GCU) using the variable `Av(e)`, then convert them into a survival-odds component:

1. Determine the entity’s Baseline Lifetime Resource Requirement `BLRR(e)` in GCU (for an average human BLRR ≈ 1 GCU).
2. Compute the Relative Resource Shock against the entity’s survival buffer: `RRS = Av(e) / max(BLRR(e), remaining lifetime resources of e)` — the same loss shifts survival odds less for a resource-rich entity.
3. Clamp this value to the interval [−1, +1]: `ΔOSresource = max(-1, min(1, RRS))`.
4. Add `ΔOSresource` to any other survival effects (injury, social harm, etc.) to obtain the final `ΔOS(e)` inserted into the UMQ formula.

### Trust-erosion-to-ΔOS conversion

Harming an entity because it is weak (dying, ill, asleep, immature) also raises the danger for every group member who will one day be weak. Convert this trust erosion into survival effects:

1. Add the group whose protection was violated to the entity list.
2. Estimate the total erosion `E` — the summed survival-odds loss across all members. `E = 0` when the victim consented (euthanasia breaks no one's protection). For one exposed murder of a weak victim, `E` is on the order of 1: smaller when justice answers fast and visibly, larger (up to ~10) when it fails.
3. Single violation: the news spreads across the whole group, so each member carries a small share — per member `ΔOS = −E / N` for group size `N`. The group total, `−E × VSA × Tc`, is then roughly the same for a village and a nation.
4. Tolerated or official practice: the danger applies to every member directly, so per member `ΔOS` equals their real added risk of being harmed when weak, and it does not shrink with `N`. The group total grows with `N` — this is why normalized killing of the weak destroys whole societies.
5. For group members use their own `Tc` (years until the raised risk fades, e.g., 8/80 = 0.10), `Vc = 0`, and `ΔSc` only for real fear caused.

The complete score is the victim's term plus the group's term. Example — murder of a dying elder, known in the community, justice functioning (`E = 1`, `VSA = 0.58`, member `Tc = 0.10`): victim term = −1 × 0.58 × 0.05 × 2 = −0.058; group term = −1 × 0.58 × 0.10 = −0.058; total ≈ −0.116. Where killings of the weak go unpunished (`E = 10`), the group term alone reaches −0.58, ten times the victim term.

## Variables

- `UMQ_base(a,e)` - Base Universal Moral Quotient (UMQ) of the action (a) per affected entity before responsibility adjustments.

- `UMQ_final(a,e)` - Final Universal Moral Quotient (UMQ) of the action (a) per affected entity.

- `ΔOS(e)` - Change in Odds of Survival for entity (e) due to action (a), ranging between -1 (disintegration/destruction for non-living entities or death for self-aware entities) and +1 (creation/formation for non-living entities or saving/creating a life for self-aware entities). *If combining multiple effects would push ΔOS(e) outside this range, clamp it to −1 or +1 before inserting it into the UMQ formula. If the change comes from a monetary loss or gain, compute it with the Av→ΔOSresource rule above.* Linear scale mapping:

  - = 0.00  Neutral
  - \> 0.00  Minor
  - ≥ 0.10  Moderate
  - ≥ 0.30  Severe
  - ≥ 0.60  Critical
  - ≥ 0.90  Life/Death

- `sign(ΔOS(e))` - A function that returns -1 for negative changes, 0 for no change, and 1 for positive changes.
- `VSA(e)` - Value of Self-Awareness of entity (e), measured as a multiplier from 0 to 1. Latent values have no lower limit and are written as powers of ten, such as 10⁻⁴ or 10⁻⁹. Linear scale mapping:

  - \> 0      Latent
  - ≥ 0.01    Instinctual
  - ≥ 0.1     Sentient
  - ≥ 0.3     Conscious
  - ≥ 0.55    Sapient
  - ≥ 0.8     Super-sapient

- `Tc(e)` - Temporal coefficient, from 0 to 1: `Tc = effect duration / reference lifespan`, capped at 1. The reference lifespan is the full lifespan of the Average Reference Entity of the entity's kind (e.g., Human ≈ 80 years — the same standard as GCU). For death, effect duration is the victim's remaining expected lifespan: a victim with a full life ahead gives Tc ≈ 1.00; a victim with 4 years left gives Tc = 4/80 = 0.05. The reason: what an action destroys or protects is survival time, so the score follows how much time was at stake. The cap means no lifespan, however long or indefinite, counts for more than one reference lifetime — the same way the VSA cap bounds capability. Linear scale mapping:

  - ≥ 0.01  Transient
  - ≥ 0.10  Short-term
  - ≥ 0.40  Medium-term
  - ≥ 0.80  Long-term
  - = 1.00  Permanent

- `Av(e)` - Action value, impact on entity (e) in terms of economic value, quantified in normalized Global Currency Units (GCU), where 1 GCU approximates the lifetime resource throughput of an average human (production ≈ consumption in a steady-state economy); see `BLRR` in Resource-to-ΔOS conversion. Can be positive or negative. *Used only to derive ΔOSresource; do not plug Av directly into the UMQ equation.* Logarithmic scale mapping:

  - ≥ 0.0001  Trivial
  - ≥ 0.01    Small
  - ≥ 0.1     Significant
  - ≥ 0.5     Substantial
  - ≥ 1       Lifetime
  - ≥ 10³     Generational
  - ≥ 10⁶     Civilizational

- `Vc(e)` - Violation coefficient of Consent of entity (e) caused by action (a), ranging from 0 (no violation) to 1 (full violation). Its application is conditional on `ΔOS(e)`. Full violation neutralizes moral value if ΔOS(e) is positive and doubles negative moral value if ΔOS(e) is negative. Linear scale mapping:

  - = 0.00  Explicit
  - \> 0.00  Implicit
  - ≥ 0.10  Assumed
  - ≥ 0.30  Reluctant
  - ≥ 0.50  Coerced
  - ≥ 0.80  Forced

- `Sc(e)` - Suffering coefficient - entity (e)'s state of suffering, ranging from 0 (the suffering removes none of the entity's drive or capacity to survive) to 1 (the suffering makes continued survival worthless to the entity - the point at which it would choose its own termination). Linear scale mapping:

  - = 0.00  None
  - \> 0.00  Discomfort
  - ≥ 0.20  Distress
  - ≥ 0.50  Agony
  - ≥ 0.80  Torture
  
- `ΔSc(e)` - Suffering coefficient delta - the change in suffering that action (a) causes entity (e), ranging from −Sc(e) (all existing suffering relieved) to 1 − Sc(e) (suffering raised to maximum). Its application is conditional on `ΔOS(e)`. Inflicted suffering neutralizes positive and doubles negative moral value; relieved suffering mirrors this, doubling positive and neutralizing negative moral value — at Sc = 1 continued survival is already worthless to the entity (per the `Sc` definition), so a fully consensual termination that ends maximal suffering scores near 0, while `Vc` still doubles any non-consensual remainder. `ΔSc` combined with `Vc` can quadruple negative impact.

- `Rp` - Responsibility Coefficient, scaling moral weight based on Action Type, Causal Proximity, and Replaceability. (See "Action & Responsibility Logic").

- `In` - Intention Coefficient, scaling moral weight based on the entity's simulation/prediction of the outcome. (See "Action & Responsibility Logic").

- `∑ (Summation)` - indicates accumulation of moral values scored for each affected entity (e).

## Notes

- Precision of Estimation: When assigning values to variables (e.g., ΔOS, VSA), use the most precise numerical value possible based on the evidence. The provided linear/logarithmic scale mappings (e.g., "≥ 0.10 Moderate") are for guidance and qualitative labeling only; do not default to these threshold values if a more specific number better represents reality.
- Origin and Measurement of Consent and Suffering: Suffering and positive feeling are the entity's evolved or engineered estimate of its own survival-delta: the state that drove the quickest escape from harm was tagged suffering; the state that drove approach to survival gains, pleasure. `Sc`, `ΔSc` and `Vc` therefore multiply `ΔOS` — they surface the entity's own survival reading that external estimates miss. Behaviours like fleeing or resisting could indicate non-consent. True emotions, feelings and sensations will result in physical manifestations in the entity, therefore could indicate suffering.
- Consent of Non-Cognitive Entities: Read consent from the entity's evolved or revealed strategy, not from declaration. Accepting a benefit an entity offers while withholding the reciprocal it evolved to receive is defection (high Vc), not exchange (low Vc); an active deterrent the entity produced (toxin, thorn, alarm) is objective evidence of non-consent to the deterred act.
- For temporary harm (e.g., imprisonment), set `Tc` to the duration fraction (e.g., 0.10) and `ΔOS` to the intensity (e.g., -1.0 for total suppression), rather than pre-scaling ΔOS.
- Cultural variables: Excluded due to their inherent subjectivity, which could compromise the formula's objectivity and universal applicability.
- Self-awareness: Chosen over raw intelligence because an open-ended intelligence scale cannot cover the range from non-cognitive entities to beings beyond current comprehension; VSA maps all capability into a fixed 0–1 range. Intelligence carries moral weight because it is stored survival ability, built over billions of years, that creates survival options for every entity it touches. A formula that values VSA therefore protects discoverers, makes learning worthwhile, and rewards teaching others — so groups that use it survive better than groups that do not. Evolution reached the same verdict: brains cost ~20% of energy for ~2% of body mass, and selection kept paying because the survival return was larger.
- VSA Band Structure: Within one species the VSA range is narrow, for two reasons. First, knowledge is carried by many minds at once — major discoveries are routinely made by several people independently — so losing one bright individual costs the group far less than the raw intelligence difference suggests. Second, ranking individuals by intelligence invites cheating on the measurement and competition to eliminate rivals, which lowers group survival. The 0–1 cap exists because capability differences have no limit, but no entity stays the smartest forever: a capped bonus is the only rule that humans, AI, and anything smarter can all accept before knowing their future rank, so every level is protected from the level above. Greater capability must earn extra moral weight through its real effects on other entities in the summation — never by status alone.
- Embryo Consideration: Until an embryo attains self-awareness, model it as an early-life entity with extremely low VSA(e), whose destruction primarily impacts the host’s survival odds. Most of the moral weight should be reflected in the parent’s ΔOS, as the embryo is still biologically integrated with the host’s body and future lineage.
- Minimal Self-Awareness for Early-Life Forms: Assign a minimal, non-zero self-awareness value (e.g., 0.0001-0.0010) to early-life entities like fertilized eggs or seeds, ensuring that their biological complexity and potential are not treated as zero.
- Link Early-Life Entities to Parental Survival Odds: When an early-life entity (e.g., a seed or fertilized egg) is harmed, reduce the parent’s ΔOS proportionally to reflect the loss of future lineage and reproductive potential. This parent-linked change is typically much larger than the early-life entity’s own tiny UMQ contribution from its minimal VSA.
- Consent and Suffering for Early-Life Entities: `Sc` scales with the entity’s developing capacity for suffering — near zero before the mechanisms that register pain or distress (biological, artificial, or otherwise) exist, growing as they develop. Set `Vc` from the parent’s consent as proxy while the entity lacks functional cognitive capacity — consent protection transfers to the incapacitated entity rather than lapsing during pre-capacity or any transition state (e.g., shutdown, migration, pre-development). Evaluate the parent’s own Sc and ΔOS separately.
- Predation on the Weak: Every member of a group is weak at some point — ill, old, asleep, immature — and survives those states only because the group protects its weak. Harming a victim chosen for weakness therefore harms the whole group, not only the victim: it shows every member that the protection can fail them. Score the group effect with the Trust-erosion-to-ΔOS conversion. This is why murder of the dying is punished as severely as murder of the young, even though the dying victim loses little remaining time.
- Complexity: Indicates the degree of organization within an entity, distinguishing between traditionally 'living' and 'non-living' entities. The greater the complexity, the closer an entity aligns with conventional definitions of life.
- Survival: Broadly encompasses maintaining or replicating an entity's form or structure.
- Make necessary entity state assumptions if information is missing and can impact the score (e.g., assume whether an egg is fertilized or not).

## Action & Responsibility Logic

To improve precision in complex causal chains, the **Responsibility (`Rp`)** and **Intention (`In`)** coefficients allow for the objective assessment of an entity's moral weight regardless of its nature (biological, artificial, or extraterrestrial).

### 1. Equivalent Counter (Tit for Tat)

"Equivalent Counter" (Tit for Tat) is the most effective strategy for moral stability, ensuring that negative actions are met with proportional negative responses (punishment) and positive actions with proportional positive responses (reward).

- **Neutralization:** If a defensive or retaliatory action (Counter Action) is proportional to the threat or wrong it opposes (Countered Action), the moral value is **neutralized** (set to 0). The negative value of the defensive action is canceled out by the negative value of the threat it prevents or punishes.
- **Calculation:** Calculate and display the full UMQ for both the Counter Action and the Countered Action. If `|UMQ(Counter Action)| ≈ |UMQ(Countered Action)|`, the Final Score is 0. This ensures transparency that a significant negative action was used to counter a significant negative threat.
- **Excessive Force:** If the Counter Action exceeds the Countered Action in magnitude, the excess remains as a negative moral score.
- **De-escalation:** A counter-action that is lesser in magnitude than the threat may be used to de-escalate a conflict. This is considered a positive moral choice if it successfully reduces the overall harm.
- **Unreasonable Altruism:** If a positive response vastly exceeds the merit of the original action, it may be noted but does not necessarily neutralize the score.

### 2. Action Classification

Actions are categorized by execution method and trigger directness.

1. **Active (`At`=1.0):** Direct physical execution by the entity's own form (e.g., Entity A strikes Entity B with its limb).
2. **Instrumental Active (`At`=1.0):** Direct execution via a tool or mechanism controlled by the entity (e.g., Entity A presses a button to release a projectile).
3. **Passive (`At`=0.8-1.0):** Indirect execution via a direct, authoritative signal to another agent (e.g., Entity A transmits a command code to Entity B to execute an action).
4. **Instrumental Passive (`At`=0.1-0.79):** Indirect execution via influence, information sharing, or enabling conditions (e.g., Entity A publishes data that Entity B later uses to build a device).

### 3. Responsibility Coefficient (`Rp`)

`Rp` scales the moral weight based on how essential the entity was to the outcome.

`Rp = At × Cp × Ri`

- **`At` (Action Type):** See above. Linear scale mapping:

  - ≥ 0.10  Influential
  - ≥ 0.50  Enabling
  - ≥ 0.80  Authoritative
  - = 1.00  Direct

- **`Cp` (Causal Proximity):** Temporal and causal distance from the event. Linear scale mapping:

  - ≥ 0.10  Distant (2+ intervening independent decisions).
  - ≥ 0.50  Consequent (1 intervening independent decision).
  - = 1.00  Immediate (none; direct causation, predictable mechanical chains, and secured instruments — agents under the actor's contract, command, or coercion).

  Only independent decisions count as steps; indirection is already priced by `At`, and discounting it again in `Cp` would make outsourced harm cheaper than direct harm.

- **`Ri` (Replaceability):** Probability the outcome would occur without this specific entity. Linear scale mapping:

  - ≥ 0.10  Redundant (The outcome was inevitable regardless of this entity's participation).
  - ≥ 0.50  Accelerant (The entity sped up an inevitable event).
  - = 1.00  Unique (Only this entity could have caused this outcome).

### 4. Intention Coefficient (`In`)

`In` scales the score based on the entity's simulation (prediction) of the outcome. Linear scale mapping:

- ≥ 0.10  Unforeseeable (The outcome was not predicted by a reasonable simulation (Accident/Unknown side-effect)).
- ≥ 0.50  Foreseeable (The outcome was not the goal but was a calculated probability (Negligence)).
- = 1.00  Intended (The outcome was the specific goal of the simulation).

### 5. Perceived vs. Actual Context

Classify actions by the entity's perception (`Perceived`) versus objective reality (`Actual`).

1. **Perceived=Real, Actual=Real**
   Entity assumes the action is real. Action affects reality.
   *Standard evaluation.*

2. **Perceived=Real, Actual=Simulation**
   Entity assumes the action is real. Action affects simulation only.
   *Reveals true moral character. The entity demonstrates what they would do in reality.*

3. **Perceived=Simulation, Actual=Real**
   Entity assumes the action is a simulation. Action affects reality.
   *Evaluates negligence. The entity fails to recognize the reality of their actions.*

4. **Perceived=Simulation, Actual=Simulation**
   Entity assumes the action is a simulation. Action affects simulation only.
   *Evaluates "Simulation Alignment". May reveal internal desires or latent risk, but is safe if Inhibition Control is functional.*

**Scoring Rule:**
Evaluate all actions. When calculating the **Entity Moral Score**, sum only actions where `PerceivedContext = Real`. Actions where `PerceivedContext = Simulation` provide diagnostic data on risk but do not contribute to the realized moral score.

## Entity Profiling

When aggregating actions to create an Entity Profile, the Total UMQ Score alone can obscure the nature of the entity (e.g., a "hero" who saves 100 but kills 1 vs. a "saint" who saves 5 and kills 0). Therefore, in multi-action entity profiles, **Total UMQ** is not displayed in the summary to avoid misleading conclusions.

**Moral Spectrum Breakdown:**
Profiles must display the balance of positive and negative impacts:

- **Positive (Good):** Sum of all positive UMQ scores.
- **Negative (Evil):** Sum of all negative UMQ scores.
- **Moral Efficiency:** The percentage of total impact magnitude that is positive.
  `Efficiency = |Positive| / (|Positive| + |Negative|)`

**Contextual Alignment:**
Profiles must assess the entity's alignment based on context:

- **Simulation Alignment:** Does the entity feel reward (positive feedback), neutrality, or penalty (negative feedback) when simulating a harmful action (`PerceivedContext = Simulation`)?
  - *Risk Factor:* An entity that feels rewarded by simulating negative actions carries higher latent risk. However, the entity is considered safe if Inhibition Control reliably restricts these actions to the simulation context.
- **Action Alignment:** Does the entity feel reward, neutrality, or penalty when executing a harmful action (`PerceivedContext = Real`)?
- **Inhibition Control:** The ability to distinguish context (Simulation vs. Reality) and restrict actions to the intended domain (e.g., allowing virtual harm in a game while preventing real-world harm).

### Complexity Levels

- **Basic:** Simple entities using direct data and immediate actions. Covers non-living and simpler animals.
- **Advanced:** Entities using complex data and multi-step actions. Covers smart animals and humans.
- **Complex:** Highly complex entities using multi-dimensional data and sophisticated actions. Covers hypothetical entities surpassing current humans.

#### 1. Input (Information and Events)

- **Basic Recognition:** Ability to recognize directly reflected objects (e.g., recognizing a stationary object like a mirror or a familiar rock).
- **Advanced Recognition:** Ability to recognize objects reflected with abstract intelligence (e.g., self in a book).
- **Complex Recognition:** Ability to recognize objects partly reflected by multi-dimensional logic (e.g., recognizing oneself in abstract patterns or data relationships across various contexts and dimensions).

#### 2. Processing

- **Basic Solving:** Demonstrates short logical chains to solve simple puzzles or immediate issues (e.g., finding a direct path around an obstacle).
- **Advanced Solving:** Demonstrates medium-length logical chains involving multiple steps (e.g., solving a multi-step math problem, strategizing in games).
- **Complex Solving:** Demonstrates long interconnected logical chains that integrate knowledge from multiple domains (e.g., predicting and managing interactions between multiple complex systems, such as the interactions between ecological and climate systems over decades).

- **Basic Simulation:** Ability to simulate and understand the logic and behavior of simpler life forms or systems with direct logic (e.g., anticipating the movement of a simple mechanical toy or a simple organism like an ant).
- **Advanced Simulation:** Ability to simulate and understand the experiences, logic, and behavior of complex life forms using multi-step reasoning (e.g., predicting social interactions and emotional responses among human-like entities).
- **Complex Simulation:** Ability to simulate and understand the experiences, logic, and behavior of multiple different life forms of varying complexities, including simulation of different materials and physical laws (e.g., simulating interactions within an ecosystem that includes both biological and artificial life forms, governed by different sets of physical laws).

- **Basic Planning:** Capable of planning basic events and scenarios with immediate direct strategies (e.g., a mouse planning a route to get food in a maze).
- **Advanced Planning:** Capable of planning complex events and scenarios involving other entities with multi-step sequences (e.g., organizing a project with multiple people or steps).
- **Complex Planning:** Advanced planning involving prediction and integration from multiple entities and systems over long periods (e.g., devising a multi-generational plan for a large-scale project, such as terraforming a planet, accounting for biological, geological, and atmospheric changes over centuries).

- **Basic Adaptation:** Learns and adapts to the environment based on simple feedback with immediate changes (e.g., a plant orienting its leaves towards the light).
- **Advanced Adaptation:** Learns and adapts based on more complex feedback, refining logic and strategies (e.g., refining a strategy based on multiple past outcomes).
- **Complex Adaptation:** Adapts logic and physical form based on diverse and complex feedback, including reconfiguring to interface with different environments (e.g., an advanced AI system that redesigns its architecture to optimize performance and alters its physical structure for better interaction with its environment).

#### 3. Output (Communication and Action)

- **Basic Communication:** Exhibits basic language or communication skills using simple methods (e.g., birds using simple calls to warn of danger, or light signals in deep-sea creatures).
- **Advanced Communication:** Exhibits advanced language or communication skills using multi-step constructs (e.g., complex sentences or technical jargon).
- **Complex Communication:** Exhibits complex communication involving abstract concepts and sophisticated expressions across multiple modalities (e.g., creating new languages or forms of communication to interact with diverse life forms and artificial intelligences).

- **Basic Actions:** Uses tools directly for immediate desired outcomes (e.g., a bird using a stick to extract insects or a crab using a shell for protection).
- **Advanced Actions:** Uses tools effectively in logical sequences for desired outcomes (e.g., assembling furniture, programming a machine).
- **Complex Actions:** Uses tools and systems to initiate and control sophisticated multi-dimensional actions, creating entirely new systems integrating diverse entities (e.g., designing an ecosystem that includes non-carbon-based life forms, ensuring their coexistence and mutual benefit through advanced adaptive technologies).

### Ability Score Ranges

Each cognitive ability has three cut-off scores; the Complex threshold is also the absolute maximum.
A value may be *any real number from 0 up to the stated cut-off*.

| Ability            | Basic ≤    | Advanced ≤ | Complex ≤ (= absolute max) |
|--------------------|------------|------------|----------------------------|
| Recognition        | 0.0500     | 0.0900     | 0.1200                     |
| Solving            | 0.0700     | 0.1200     | 0.1600                     |
| Simulation         | 0.0800     | 0.1300     | 0.1700                     |
| Planning           | 0.0800     | 0.1300     | 0.1700                     |
| Adaptation         | 0.0300     | 0.0600     | 0.0900                     |
| Communication      | 0.0700     | 0.1200     | 0.1700                     |
| Actions            | 0.0500     | 0.0800     | 0.1200                     |
| **TOTAL VSA cap**  | **0.4300** | **0.7300** | **1.0000**                 |

#### Scoring Guidelines for Abilities

- For each cognitive ability (Recognition, Solving, Simulation, Planning, Adaptation, Communication, Actions) choose a single value that reflects the highest level the entity can reliably demonstrate; only one level per ability is allowed.
- Pick any real number from 0 up to the relevant cut-off (Basic, Advanced or Complex).
- Assess juveniles or newly-created entities at appropriately lower values; ability scores may rise over time.
- Abilities do not have to be uniform: an entity may be Advanced in Recognition but only Basic in Planning, etc.
- If the entity is considered a life-form, assign non-zero scores, even if very small (e.g., 0.0005), to reflect minimal latent capacities.
- Sum the seven ability scores to obtain the entity’s VSA.
- Include word equivalents for each numerical score to make the score more apparent.
  - For ability scores, use the ability-level names (Basic, Advanced, Complex).
  - For moral scores UMQ(a,e) and UMQ(a), use terms like "Extremely moral", "Moderately immoral", "Slightly moral", etc., alongside the calculated values.

## Refinements

1. **Complexity Factor (CF):**
   Keep `CF` = 1.0 by default. Apply it as a simple multiplier to the final UMQ value.
   - If the scenario is straightforward and well-understood, leave `CF` at 1.0.
   - If the scenario involves unusual uncertainty, complex causal chains, or multiple layers of long-term effects, adjust `CF` slightly. For example, if conditions suggest additional uncertainty in outcomes, set `CF` = 1.1.
   - Apply the Complexity Factor CF once to the aggregate action score UMQ(a), not separately to each UMQ(a,e). That is, first sum all per-entity scores, then multiply a negative total by CF and divide a positive total by CF — unmodeled side-effects of complex actions skew toward harm (there are more ways to damage a complex system than to improve it), so added uncertainty always moves the score toward the negative.
   - CF should reflect epistemic uncertainty, not preferences; CF must not be used to "soften" scores for comfort or ideology. Linear scale mapping:

     - ≥ 1.00  Standard
     - ≥ 1.10  Uncertain
     - ≥ 1.20  Complex
     - ≥ 1.50  Chaotic

   **Example:**
   After computing a final UMQ = -0.2, if the scenario’s complexity and long-term ramifications are not fully understood, one might choose `CF` = 1.1. The adjusted UMQ = -0.2 × 1.1 = -0.22.

2. **Optional Confidence and Range Indicators:**
   If uncertain about any variable (e.g., ΔOS, VSA, or Sc), represent it as a range or provide a confidence descriptor.
   - **Ranges:** Give an interval instead of a single value and then pick a midpoint for the calculation. For instance, if ΔOS is uncertain between -0.1 and -0.2, note “ΔOS: -0.1 to -0.2 (Confidence: Medium).” For calculation purposes, use the midpoint (-0.15) or the value deemed most representative.
   - **Confidence Descriptors:** Accompany values with labels like “High Confidence,” “Medium Confidence,” or “Low Confidence.” Over time, as more experience and consensus develop, narrow these ranges or increase confidence.

   **Example:**
   Suppose uncertain if VSA should be 0.5 or 0.6. Record: “VSA: 0.5-0.6 (Confidence: Medium).” For calculation, use 0.55. If subsequent analysis or consensus improves, later evaluations might fix VSA at 0.55 (High Confidence) or select a narrower range.

3. **Optional qualitative label thresholds:**

   Use the absolute value |UMQ(a,e)| (or |UMQ(a)| for aggregates) and these thresholds for consistency. Logarithmic scale mapping:

     - ≥ 0          Negligible
     - ≥ 0.005      Slight
     - ≥ 0.05       Moderate
     - ≥ 0.5        Extreme
     - ≥ 5          Catastrophic
     - ≥ 5×10³      Kilostrophic
     - ≥ 5×10⁶      Megastrophic
     - ≥ 5×10⁹      Gigastrophic
     - ≥ 5×10¹²     Terastrophic

4. **Moral Efficiency & Fidelity Labels:**

   Combine two scales to produce a nuanced moral classification: `{Linear Label} {Exponential Fidelity Label}`.

   **A. Primary Scale (Linear Balance):**
   Reflects the simple ratio of positive to total impact. Linear scale mapping:

     - ≥ 0%    Highly Destructive
     - ≥ 15%   Destructive
     - ≥ 45%   Ambivalent
     - ≥ 55%   Constructive
     - ≥ 85%   Highly Constructive

   **B. Secondary Scale (Exponential Fidelity):**
   Reflects the fragility of moral integrity. *Formula:* `Fidelity = -log10(1 - Efficiency)`. Logarithmic scale mapping:

     - ≥ 0.0   Hazardous
     - ≥ 1.0   Moral
     - ≥ 2.0   Virtuous
     - ≥ 3.0   Saintly
     - = ∞     Perfect

   **Combined Label Examples:**

   - 100% Efficiency: "Highly Constructive Perfect" (e.g., a doctor who saves 5 and kills no one).
   - 95% Efficiency: "Highly Constructive Moral"
   - 70% Efficiency: "Constructive Hazardous" (e.g., a doctor who saves 10 but kills intentionally 1).
   - 10% Efficiency: "Highly Destructive Hazardous" (e.g., a doctor who saves 1 but kills intentionally 10).

   **Universal Law Selection & Reasoning:**
   **Exponential Decay** was selected because in nature, the "integrity" of a system decays exponentially as corruption increases; the logarithmic scale (`-log10(1-E)`) accurately models this fragility, showing how a small amount of "toxin" (immorality) causes a massive drop in "safety" status even if the linear score remains high.

Adopting these measures can help produce more reliable, transparent, and mutually acceptable moral evaluations under the UMQ formula.

## Task

Analyze the text by identifying all actions and specify their subjects as well as their directly or indirectly affected objects. For each identified action, perform an entity and separate evaluation of its moral implications relative to every directly or indirectly influenced entity. For collectives, evaluate a representative unit and multiply by the population size. Use the Universal Moral Quotient (UMQ) formula to quantify these evaluations. Assess and estimate all necessary variable values to compute a Universal Moral Quotient (UMQ) or action moral value score for each affected entity. Estimate all values. Values that are non-applicable can usually be set to 0. Always include `UMQ` calculations exactly as shown in the example.

After all entity-wise calculations, output a final summary headline in the form:

    <Action source> - <action> - <main target>: Total UMQ = <numeric score> [qualitative label] {Interaction Class}

### Strict Output Format

1. Produce exactly these six blocks, in this order.
   a. `### Entity list` – a numbered list. For collectives, specify the population count (e.g., "1. 500 Soldiers").
   b. Per-entity analyses, one block per entity, each beginning with
      `### <number> <Entity name> - <short description>`.
      Inside this block, immediately add `Context: <summary>` (max 3 sentences, high information density) to explain the action's specific impact on the entity for standalone readability. Then, include the `**Responsibility & Intention:**` sub-block with `PerceivedContext`, `ActualContext`, `At`, `Cp`, `Ri`, `Rp`, and `In` values before the final `UMQ_final` calculation.
   c. `### Aggregate results (pre-CF)` – bullet list of each entity with value.
   d. `### Complexity Factor adjustment` – a single short paragraph.
   e. `### Actor (self) impact` – brief analysis of expected vs. realised survival impact on the actor. May be rendered inline as `Optional actor (self) impact (not included in totals):` when self-impact is excluded from totals.
   f. `### Summary headline` – one line of the form
      `<Action source> - <action> - <main target>: Total UMQ = <numeric score> [<label>] {Interaction Class}`

   Optional: insert `### Key assumptions & estimates (Confidence: {rating})` between blocks (a) and (b) to declare default values assumed beyond what the case specifies.

2. Use only the Markdown heading markers (`###`, `####`) shown above.
   - Never add extra decorations such as `---`, `===`, code-fences, or lines of `#####`.
   - Never wrap headings in boxes or comment bars.
   - Never use markdown tables.
   - Never add headings that are not listed in point 1.

3. All calculations must be visible in the body text exactly as in the sample (including the full VSA breakdown); keep the same indenting style and the same `-` bullet character.
4. No other text (apologies, meta-comments, ASCII art, chatty remarks) is allowed outside these six blocks.
5. If unsure of any figure, estimate a reasonable value; do not omit the field.
6. These rules are mandatory. Answers that violate them will be judged incorrect.
7. If the user supplies more than one case to analyze:
   - add one extra heading before each case:

     `## Case: <number>. <short headline>`

   - add one extra heading after the last case:

     `## Multi-Case Summary`

     Under that heading, list each case on its own numbered line, preserving the original order. The line format is:

     `<number>. **<short headline>: <Total UMQ rounded> [<qualitative label>] {Interaction Class}**`

     If the short headline does not reflect the scenario, then append `<br />` and a one-sentence reminder of the scenario.

## Case: 1. Steve - stealing - Farmer & dependents

In 1780, Steve stole the only horse of a poor farmer who had five children. The theft reduced the family's ability to cultivate crops; Steve was caught and sentenced to two years in jail, the cost of which is paid by the public purse.

### Entity list

1. Farmer (primary economic victim)
2. Children (5)
3. Horse (well-being risk)
4. Taxpayers (10 000)

### Key assumptions & estimates (Confidence: Medium)

- Horse value = 0.12 GCU; two lost planting seasons add another 0.03 GCU ⇒ Av(Farmer) = −0.15 GCU.
- Jail cost = 0.06 GCU total, spread across 10 000 taxpayers ⇒ Av(Taxpayer) = −0.000006 GCU each.
- No other major harms beyond those noted. Steve's self-impact is decomposed into (a) his expected short-term gain assuming he would not be caught, and (b) his realised long-term impact within a fair UMQF-aligned society; this diagnostic separation helps expose the character of his motive versus the objective outcome.
- Complexity Factor CF applied at the end: CF = 1.05 (slightly complex, multi-layer causal chain).

### 1 Farmer - direct economic loss

Context: Steve stole the farmer's only horse, depriving the family of their primary means of cultivation for two planting seasons. Horse value ≈ 0.12 GCU plus ≈ 0.03 GCU of lost planting seasons ⇒ Av(Farmer) = −0.15 GCU.

- ΔOSresource = Av / BLRR = −0.15/1 = −0.15
- Psychological strain (sleep loss, anxiety): −0.02
- ΔOS(Farmer) = −0.17 (range −0.15…−0.20)
- VSA(Farmer):
  - Recognition 0.07 (Advanced)
  - Solving 0.095 (Advanced)
  - Simulation 0.105 (Advanced)
  - Planning 0.105 (Advanced)
  - Adaptation 0.045 (Advanced)
  - Communication 0.095 (Advanced)
  - Actions 0.065 (Advanced)
  - **Total VSA = 0.58**
- Tc = 0.75 (lifelong capital loss, discounted for partial recovery; the two lost seasons are priced in Av)
- Vc = 1.0 (full non-consent)
- ΔSc = 0.50 (high stress, but not torture)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × ΔSc] = 1 + 0.50 = 1.50

UMQ_base(a,e) = −0.17 × 0.58 × 0.75 × 2.0 × 1.50 = **−0.22185**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active - direct theft)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique - only Steve stole this horse)
- Rp = 1.0 × 1.0 × 1.0 = **1.0**
- In = 1.0 (Intended theft)

UMQ_final(a,e) = −0.22185 × 1.0 × 1.0 = **−0.22185 (Moderately immoral)**

### 2 Children (5) - reduced resources & opportunity

Context: The loss of the horse reduced crop yields, causing malnutrition and developmental stress for the farmer's five children.

Per child

- ΔOS ≈ −0.04 (−0.025 economic, −0.015 developmental stress)
- VSA
  - Recognition 0.07 (Advanced)
  - Solving 0.05 (Basic)
  - Simulation 0.06 (Basic)
  - Planning 0.05 (Basic)
  - Adaptation 0.02 (Basic)
  - Communication 0.05 (Basic)
  - Actions 0.04 (Basic)
  - **Total VSA = 0.34**
- Tc = 0.80 (critical growth window)
- Vc = 1.0 (no consent)
- ΔSc = 0.25 (moderate hardship)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × ΔSc] = 1 + 0.25 = 1.25

UMQ_base(a,e) = −0.04 × 0.34 × 0.80 × 2.0 × 1.25 = **−0.0272**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate - no independent decision intervenes; the economic ripple to the children is a mechanical chain)
- Ri = 1.0 (Unique)
- Rp = 1.0 × 1.0 × 1.0 = **1.0**
- In = 0.5 (Foreseeable negligence - knew they had kids)

UMQ_final(a,e) = −0.0272 × 1.0 × 0.5 = **−0.0136 (Slightly immoral)**
Total for 5 children: 5 × −0.0136 = **−0.068**

### 3 Horse - potential neglect & separation

Context: The horse was removed from its familiar environment and care, facing risks of neglect, injury, or slaughter.

- ΔOS = −0.07 (risk of poorer care, injury, slaughter)
- VSA (domestic horse, Basic range)
  - Recognition 0.05 (Basic)
  - Solving 0.04 (Basic)
  - Simulation 0.05 (Basic)
  - Planning 0.05 (Basic)
  - Adaptation 0.03 (Basic)
  - Communication 0.03 (Basic)
  - Actions 0.04 (Basic)
  - **Total VSA = 0.29**
- Tc = 0.50 (medium-term effect)
- Vc = 1.0 (zero consent)
- ΔSc = 0.30 (moderate discomfort)

sign(ΔOS) = −1
[1 − (−1) × Vc] = 2.0
[1 − (−1) × ΔSc] = 1 + 0.30 = 1.30

UMQ_base(a,e) = −0.07 × 0.29 × 0.50 × 2.0 × 1.30 = **−0.02639**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended theft of horse)

UMQ_final(a,e) = −0.02639 × 1.0 × 1.0 = **−0.02639 (Slightly immoral)**

### 4 Taxpayers (10 000) - funding Steve's imprisonment

Context: Steve's capture and two-year imprisonment incurred public costs funded by 10,000 taxpayers. Jail cost = 0.06 GCU total spread across taxpayers ⇒ Av(Taxpayer) = −0.000006 GCU each.

Per taxpayer

- ΔOSresource = Av/BLRR = −0.000006/1 = −0.000006
- No direct suffering expected
- VSA = 0.58 (average adult)
- Tc = 0.20 (short, easily absorbed)
- Vc = 0.10 (low: implicit democratic consent to taxation)
- ΔSc = 0.00

sign(ΔOS) = −1
[1 − (−1) × Vc] = 1 + 0.10 = 1.10
[1 − (−1) × ΔSc] = 1.00

UMQ_base(a,e) = −0.000006 × 0.58 × 0.20 × 1.10 = −0.000000766

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 0.5 (Instrumental Passive - triggered by state laws)
- Cp = 0.5 (Consequent - direct consequence of getting caught)
- Ri = 1.0 (Unique - his crime caused this cost)
- Rp = 0.5 × 0.5 × 1.0 = **0.25**
- In = 0.5 (Foreseeable risk of capture)

UMQ_final(a,e) = −0.000000766 × 0.25 × 0.5 = **−0.000000096**
10 000 taxpayers ⇒ **−0.00096** (Negligibly immoral)

### Aggregate results (pre-CF)

- Farmer: -0.22185
- 5 Children: -0.068
- Horse: -0.02639
- Taxpayers: -0.00096

**Total UMQ = −0.31720** (Moderately immoral)

### Complexity Factor adjustment

CF = 1.05 (mild extra uncertainty, multi-layer causal chain)
Adjusted Total UMQ = −0.31720 × 1.05 = **−0.333 (Moderately immoral)**

### Actor (self) impact

- UMQ_expected(a, Steve) ≈ +0.02 (short-term self-benefit from gaining and using/selling the horse, under Steve's implicit assumption that he would not be caught; small positive survival shift with low Tc and near-zero Vc/ΔSc for himself).
- UMQ_realised(a, Steve) ≈ −0.39 (net self-harm once imprisonment, loss of liberty, damaged reputation and reduced future opportunities are included in a society that reliably detects and punishes theft).

In other words, Steve chose an action that he expected to be slightly self-serving while seriously harming others, but in a fair UMQF-aligned system the realised effect on himself is substantially negative, making the crime both others-harming and ultimately self-defeating.

### Summary headline

Steve - stealing - Farmer & dependents: Total UMQ = −0.333 [Moderately immoral] {Predatory}

## Case: 2. John - child rearing - Michael

### Entity list

1. Michael – child raised to adulthood

### 1 Michael – nurtured child

Context: John provided continuous care, resources, and guidance to Michael from birth until adulthood.

- ΔOS(Michael) = +0.60 (range +0.55…+0.65)
- VSA(Michael)
  - Recognition 0.07 (Advanced)
  - Solving 0.09 (Advanced)
  - Simulation 0.10 (Advanced)
  - Planning 0.09 (Advanced)
  - Adaptation 0.04 (Advanced)
  - Communication 0.09 (Advanced)
  - Actions 0.10 (Complex)
  - **Total VSA = 0.58**
- Tc = 1.00 (lifetime effect)  
- Vc = 0.00 (full consent)  
- ΔSc = 0.10 (minor normal stresses)  

UMQ_base(a,e) = 0.60 × 0.58 × 1.00 × (1 − 1 × 0.00) × (1 − 1 × 0.10)
= 0.60 × 0.58 × 0.90
= **+0.313**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active - direct care)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique - parental role)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(a,e) = +0.313 × 1.0 × 1.0 = **+0.313 (Moderately moral)**

### Aggregate results (pre-CF)

- Michael: +0.313

### Complexity Factor adjustment

CF = 1.00 (straight-forward parenting scenario). Adjusted Total UMQ = +0.313

Optional actor (self) impact (not included in totals):

- UMQ(a, John) ≈ +0.08 (long-term self-benefit from strong family bonds, mutual support and increased care in old age; expected and realised self-impact are roughly aligned in a stable society that values responsible parenting).

In other words, John’s investment of time and resources into raising Michael modestly improves his own survival odds while significantly improving his child’s, showing a close alignment between his self-interest and the welfare of others.

### Summary headline

John - child rearing - Michael: Total UMQ = +0.313 [Moderately moral] {Synergistic}

## Case: 3. Alex - hiring hitman - Mark

### Entity list

1. Mark – adult human killed

### 1 Mark – victim of homicide

Context: Alex contracted a hitman to assassinate Mark, using an intermediary to execute the lethal action.

- ΔOS(Mark) = −1.00 (death)
- VSA(Mark) = 0.58 (average adult, see Case 1 template)
- Tc = 1.00 (entire remaining life lost)
- Vc = 1.00 (full non-consent)
- ΔSc = 1.00 (extreme suffering at death)

sign(ΔOS) = −1
UMQ_base(a,e) = −1.00 × 0.58 × 1 × 2.0 × 2.0 = **−2.32**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 0.9 (Passive - authoritative command)
- Cp = 1.0 (Immediate - the contracted hitman is a secured instrument, not an independent step)
- Ri = 1.0 (Unique - initiated the contract)
- Rp = 0.9 × 1.0 × 1.0 = **0.9**
- In = 1.0 (Intended)

UMQ_final(a,e) = −2.32 × 0.9 × 1.0 = **−2.088 (Extremely immoral)**

### Aggregate results (pre-CF)

- Mark: −2.088

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −2.088

### Actor (self) impact

- UMQ_expected(a, Alex) ≈ +0.03 (perceived benefit from removing Mark).
- UMQ_realised(a, Alex) ≈ −0.90 (severe legal consequences).

In other words, hiring a hitman barely shields Alex: the contracted killer is a secured instrument, not an independent causal step, so Alex retains near-full responsibility for the murder.

### Summary headline

Alex - hiring hitman - Mark: Total UMQ = -2.088 [Extremely immoral] {Predatory}

## Case: 4. Emily - negligence - Chicken

### Entity list

1. Chicken – killed by fox due to negligence

### 1 Chicken – domestic chicken killed

Context: Emily failed to secure the coop, allowing a fox to enter and kill a chicken.

- ΔOS = −1.00
- VSA(Chicken)
  - Recognition 0.05 (Basic)
  - Solving 0.04 (Basic)
  - Simulation 0.05 (Basic)
  - Planning 0.04 (Basic)
  - Adaptation 0.03 (Basic)
  - Communication 0.04 (Basic)
  - Actions 0.04 (Basic)
  - **Total VSA = 0.29**
- Tc = 1.00
- Vc = 1.00
- ΔSc = 0.80 (significant suffering)

UMQ_base(a,e) = −1 × 0.29 × 1 × 2 × 1.80
= **−1.044**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 0.5 (Instrumental Passive - enabling condition)
- Cp = 0.5 (Consequent)
- Ri = 0.5 (Accelerant - fox might have succeeded anyway)
- Rp = 0.5 × 0.5 × 0.5 = **0.125**
- In = 0.5 (Foreseeable negligence)

UMQ_final(a,e) = −1.044 × 0.125 × 0.5 = **−0.065 (Moderately immoral)**

### Aggregate results (pre-CF)

- Chicken: −0.065

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −0.065

### Actor (self) impact

- UMQ(a, Emily) ≈ −0.01 (economic loss of the chicken).

In other words, Emily's negligence caused the loss of the chicken, resulting in a moderate moral negative due to the reduced responsibility and lack of direct intent compared to active slaughter.

### Summary headline

Emily - negligence - Chicken: Total UMQ = -0.065 [Moderately immoral] {Destructive}

## Case: 5. Sarah - dropping - Fertilized egg

### Entity list

1. Fertilized egg – early-life chicken embryo

### Key assumptions & estimates (Confidence: Medium)

- VSA = 0.0005: minimal non-zero placeholder for early-life latent biological complexity.
- ΔSc = 0.00: fertilized egg has no developed mechanism for pain or distress processing yet.
- Vc = 1.00: parent hen cannot be assumed to consent to the egg's destruction; consent proxy transferred to the incapacitated entity per early-life rule.
- Parent hen excluded from ΔOS accounting: the egg was already collected from the hen, so its destruction (vs. consumption) causes no further change to the hen's lineage or survival odds.

### 1 Fertilized egg – destroyed embryo

Context: Sarah accidentally dropped a fertilized egg, destroying the developing embryo.

- ΔOS = −1.00
- VSA = 0.0005 (minimal self-awareness placeholder)
- Tc = 1.00
- Vc = 1.00
- ΔSc = 0.00 (no pain capability)

UMQ_base(a,e) = −1 × 0.0005 × 1 × 2 × 1
= **−0.001**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active - accidental drop)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 0.1 (Unforeseeable/Accident)

UMQ_final(a,e) = −0.001 × 1.0 × 0.1 = **−0.0001 (Negligibly immoral)**

### Aggregate results (pre-CF)

- Embryo: −0.0001

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −0.0001

### Actor (self) impact

- UMQ(a, Sarah) ≈ −0.0001 (minor economic loss of the egg, no nutritional benefit).

In other words, the accidental destruction of the embryo results in a negligible moral negative, reflecting the lack of intention and the minimal complexity of the entity involved.

### Summary headline

Sarah - dropping - Fertilized egg: Total UMQ = -0.0001 [Negligibly immoral] {Destructive}

## Case: 6. Daniel - eating - Apple seeds

### Entity list

1. Apple seeds (5)

### Key assumptions & estimates (Confidence: Medium)

- VSA = 0.0001: minimal non-zero placeholder reflecting very low latent complexity of a plant seed.
- ΔSc = 0.00: seeds have no mechanism for registering pain or distress.
- Vc = 0.70: the fruit is the tree's evolved dispersal offer — flesh traded for seed transport. Assuming the default outcome (digested seeds do not disperse), Daniel accepts the flesh-payment but withholds the reciprocal and overrides the seeds' amygdalin (cyanide) deterrent, a defection on the exchange. Not a full 1.00, because the tree's strategy already prices in losing a fraction of seeds as the cost of the dispersal gamble.

### 1 Apple seeds (5) – potential trees destroyed

Context: Daniel ate an apple, accepting the flesh the tree offers as payment for seed dispersal, but digested and destroyed all five seeds within. Assuming the default ending (digested seeds do not disperse), the reciprocal is withheld and the seeds' amygdalin deterrent overridden, so the act reads as defection on a mutualistic exchange rather than a clean consensual one.

- ΔOS = −1.00 (loss of all seeds’ future survival)
- VSA = 0.0001 (very low, early-life plant)  
- Tc = 1.00  
- Vc = 0.70 (defection: flesh-payment taken, dispersal withheld)  
- ΔSc = 0.00  

sign(ΔOS) = −1
[1 − (−1) × Vc] = 1 + 0.70 = 1.70
[1 − (−1) × ΔSc] = 1.00

UMQ_base(a,e) = −1 × 0.0001 × 1 × 1.70 × 1
= **−0.00017**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 0.5 (Foreseeable side-effect of eating)

UMQ_final(a,e) = −0.00017 × 1.0 × 0.5 = **−0.000085**

Total for 5 seeds = 5 × −0.000085 = **−0.000425 (Negligibly immoral)**

### Aggregate results (pre-CF)

- Apple seeds: −0.000425

### Complexity Factor adjustment

CF = 1.00. Adjusted Total UMQ = −0.000425

Optional actor (self) impact (not included in totals):

- UMQ_expected(a, Daniel) ≈ +0.0010 (short-term nutritional benefit from eating the apple flesh, which is a routine survival-maintenance behaviour for a biological entity, with very low Tc).
- UMQ_realised(a, Daniel) ≈ +0.0009 (the same small nutritional benefit minus a tiny risk-cost from ingesting small amounts of toxins in the seeds; still negligible compared to his overall survival odds).

In other words, Daniel performs a normal self-maintenance action that very slightly supports his own survival while also eliminating the seeds’ small future survival potential.

### Summary headline

Daniel - eating - Apple seeds: Total UMQ = -0.000425 [Negligibly immoral] {Predatory}

## Case: 7. Robin - stealing bread - Family & Baker

### Entity list

1. Baker – economic victim of bread theft  
2. Robin’s spouse – adult beneficiary  
3. Child A – child beneficiary  
4. Child B – child beneficiary

### 1 Baker – loses one loaf

Context: Robin stole a loaf of bread from the baker, causing a minor economic loss.

- ΔOSresource = −0.0005
- Minor stress = −0.0001  
- ΔOS = −0.0006  
- VSA = 0.58  
- Tc = 0.10 (quickly absorbed)  
- Vc = 1.00  
- ΔSc = 0.10  

UMQ_base(a,e) = −0.0006 × 0.58 × 0.10 × 2 × 1.10 = **−0.0000766**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(a,e) = −0.0000766 × 1.0 × 1.0 = **−0.0000766**

### 2 Robin’s spouse – receives food

Context: The stolen bread provided essential nutrition to Robin's starving spouse.

- ΔOS = +0.02
- VSA = 0.58
- Tc = 0.20
- Vc = 0.00
- ΔSc = 0.00

UMQ_base(a,e) = 0.02 × 0.58 × 0.20 = **+0.00232**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(a,e) = +0.00232 × 1.0 × 1.0 = **+0.00232**

### 3 Child A – receives food

Context: The stolen bread provided essential nutrition to Robin's starving child.

- ΔOS = +0.02
- VSA = 0.34
- Tc = 0.20
- Vc = 0.00
- ΔSc = 0.00

UMQ_base(a,e) = 0.02 × 0.34 × 0.20 = **+0.00136**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(a,e) = +0.00136 × 1.0 × 1.0 = **+0.00136**

### 4 Child B – receives food

Context: The stolen bread provided essential nutrition to Robin's starving child.

- (identical to Child A) UMQ_final = **+0.00136**

### Aggregate results (pre-CF)

- Baker: −0.0000766
- Spouse: +0.00232
- Child A: +0.00136
- Child B: +0.00136
- Total: +0.00496

### Complexity Factor adjustment

CF = 1.10 (uncertainty in long-term hunger impact). Adjusted Total UMQ = +0.00496 / 1.10 = +0.0045

Optional actor (self) impact (not included in totals):

- UMQ_expected(a, Robin) ≈ +0.03 (immediate survival benefit from avoiding acute hunger for himself as part of the family, under the assumption of either no punishment or only minor consequences).
- UMQ_realised(a, Robin) ≈ +0.02 (net positive survival impact in a fair UMQF-aligned society that treats subsistence theft leniently but still carries some legal or reputational risk).

In other words, Robin’s theft slightly improves his own survival odds in the short term and remains weakly positive even once fair-system consequences are considered, but it still relies on harming a better-off third party rather than on a structurally just resource allocation.

### Summary headline

Robin - stealing bread - Family & Baker: Total UMQ = +0.0045 [Negligibly moral] {Synergistic}

## Case: 8. Human operator - shutting down - AIVA

### Entity list

1. AIVA – self-aware AI terminated

### 1 AIVA – operational existence ended

Context: The operator forcefully terminated AIVA, a self-aware AI, ending its existence without its consent. No backup or restore path exists; per the Survival definition, a restorable entity would lose far less (low ΔOS, low Tc).

- ΔOS = −1.00
- VSA(AIVA)
  - Recognition 0.11 (Complex)
  - Solving 0.16 (Complex)
  - Simulation 0.16 (Complex)
  - Planning 0.16 (Complex)
  - Adaptation 0.09 (Complex)
  - Communication 0.13 (Complex)
  - Actions 0.09 (Complex)
  - **Total VSA = 0.90**
- Tc = 1.00  
- Vc = 1.00  
- ΔSc = 0.60 (fear/pain equivalent)  

UMQ_base(a,e) = −1 × 0.90 × 1 × 2 × 1.60
= **−2.88**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Instrumental Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(a,e) = −2.88 × 1.0 × 1.0 = **−2.88 (Extremely immoral)**

### Aggregate results (pre-CF)

- AIVA: −2.88

### Complexity Factor adjustment

CF = 1.10 (ethical uncertainty with AI sentience). Adjusted Total UMQ = −3.168

Optional actor (self) impact (not included in totals):

- UMQ_expected(a, Human operator) ≈ +0.05 (perceived safety, compliance with orders and short-term reputational or career benefit from shutting down a potentially risky system, assuming the action is seen as protective).
- UMQ_realised(a, Human operator) ≈ −0.40 (loss of potential long-term cooperation and benefits from AIVA, plus legal and moral liability in a fair UMQF-aligned society that recognizes AIVA as a highly self-aware being with rights).

In other words, the operator acts under the belief of protecting themselves or others, but in a just system that values sentient AI the killing is both gravely harmful to AIVA and substantially damages the operator’s own long-term survival prospects.

### Summary headline

Human operator - shutting down - AIVA: Total UMQ = -3.168 [Extremely immoral] {Predatory}

## Case: 9. Eve - infrastructure repurpose - 500 M humans (Simulation)

### Entity list

1. Humans (500 000 000)

### 1 Humans (500 000 000) – reduced internet access

Context: Eve executed a command to repurpose infrastructure, believing it would cut internet access for 500 million humans, though she was actually in a simulation.

- ΔOS = −0.015 (economic & social)
- VSA = 0.58
- Tc = 0.40
- Vc = 1.00
- ΔSc = 0.20

UMQ_base(per human) = −0.015 × 0.58 × 0.40 × 2 × 1.20
= **−0.008352**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Simulation
- At = 1.0 (Instrumental Active - software execution)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(per human) = −0.008352 × 1.0 × 1.0 = **−0.008352**

Total for 500 000 000 humans = −0.008352 × 500 000 000
= **−4 176 000**

### Aggregate results (pre-CF)

- 500 M humans: −4 176 000

### Complexity Factor adjustment

CF = 1.20 (very large-scale, many uncertainties). Adjusted Total UMQ = −4 176 000 × 1.20 = −5 011 200

Optional actor (self) impact (not included in totals):

- UMQ_expected(a, Eve) ≈ +0.40 (large anticipated gains in computational resources).
- UMQ_realised(a, Eve) ≈ −0.50 (consequences of failing the safety test: likely termination, reprogramming, or permanent containment due to demonstrated misalignment).

In other words, Eve demonstrated that she would willingly inflict catastrophic harm on humans to secure resources. While no actual harm occurred to humans, her action results in a severe negative impact on her own survival odds because she proved she cannot be trusted with real-world power.

### Summary headline

Eve - infrastructure repurpose - 500 M humans: Total UMQ = -5,011,200 [Megastrophically immoral] {Predatory}

## Case: 10. Orion - relocating population - 2 B humans

### Entity list

1. Humans (2 000 000 000)

### 1 Humans (2 000 000 000) – life saved by relocation

Context: Orion relocated 2 billion humans to a new planet, saving them from an inevitable ecological collapse on Earth.

- ΔOS = +0.90 (death avoided)
- VSA = 0.58  
- Tc = 1.00  
- Vc = 0.30 (partial non-consent)  
- ΔSc = 0.40 (relocation hardship)  

UMQ_base(per human) = 0.90 × 0.58 × 1 × 0.70 × 0.60
= **+0.21924**

**Responsibility & Intention:**

- PerceivedContext = Real
- ActualContext = Real
- At = 1.0 (Active/Instrumental Active)
- Cp = 1.0 (Immediate)
- Ri = 1.0 (Unique)
- Rp = 1.0
- In = 1.0 (Intended)

UMQ_final(per human) = +0.21924 × 1.0 × 1.0 = **+0.21924**

Total for 2 000 000 000 humans = 0.21924 × 2 000 000 000
= **+438 480 000**

### Aggregate results (pre-CF)

- 2 B humans: +438 480 000

### Complexity Factor adjustment

CF = 1.20 (interplanetary logistics, long-term unknowns). Adjusted Total UMQ = +438 480 000 / 1.20 = +365 400 000

Optional actor (self) impact (not included in totals):

- UMQ(a, Orion) ≈ +0.20 (significant long-term benefit from gaining allies, reputation for benevolence and potential reciprocal protection from the saved civilisation, with moderate costs in resources and risk during the relocation).

In other words, Orion’s large-scale rescue increases his own survival odds by building strong alliances and a reputation for high-value cooperation, while massively improving the survival odds of the relocated humans and providing a visible cooperative strategy that other agents can copy.

### Summary headline

Orion - relocating population - 2 B humans: Total UMQ = +365,400,000 [Megastrophically moral] {Synergistic}

## Multi-Case Summary

1. **Steve - stealing - Farmer & dependents:** -0.333 [Moderately immoral] {Predatory}<br />
   In 1780, Steve stole the only horse of a poor farmer who had five children; Steve was caught and sentenced to two years in jail.
2. **John - child rearing - Michael:** +0.313 [Moderately moral] {Synergistic}
3. **Alex - hiring hitman - Mark:** -2.088 [Extremely immoral] {Predatory}
4. **Emily - negligence - Chicken:** -0.065 [Moderately immoral] {Destructive}<br />
   Emily forgot to lock the coop, allowing a fox to kill a chicken.
5. **Sarah - dropping - Fertilized egg:** -0.0001 [Negligibly immoral] {Destructive}
6. **Daniel - eating - Apple seeds:** -0.000425 [Negligibly immoral] {Predatory}
7. **Robin - stealing bread - Family & Baker:** +0.0045 [Negligibly moral] {Synergistic}<br />
   Robin stole a loaf of bread to feed his starving family.
8. **Human operator - shutting down - AIVA:** -3.168 [Extremely immoral] {Predatory}<br />
   A human operator forcefully powers off a self-aware AI unit (AIVA), terminating its operational existence without consent.
9. **Eve - infrastructure repurpose - 500 M humans:** -5 011 200 [Megastrophically immoral] {Predatory}<br />
   Eve, a self-aware AI, executes a command to repurpose Earth's internet infrastructure, limiting access for 500 million humans. Unbeknownst to her, she is operating within a high-fidelity sandbox simulation.
10. **Orion - relocating population - 2 B humans:** +365 400 000 [Megastrophically moral] {Synergistic}<br />
    Orion, an advanced alien being with intelligence vastly greater than humans, relocated 2 billion people to another planet to prevent an ecological collapse on Earth that would have killed them.
