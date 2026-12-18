# Metaweights

**How a decentralized bicameral swarm might learn when to heed its own voice**

Research draft · Revised 18 December 2026 · [Literature and comparison map](literature.md)

## Abstract

An agent contributes to a collective voice that it later encounters as advice. We hypothesize that symbols exchanged in this process can transfer a disposition to heed that voice. We call this property a metaweight. A private judgment makes disagreement observable, repeated disagreement can reduce the authority of a convention, and independently checked consequences can help revise future reliance. Together these dynamics describe one proposed mechanism for selective social learning. In 20 paired numerical simulations, inheritance changed 24.4% of symbol choices, with uncertain decoding gains. In four exploratory paired native Krabb trials after a hidden reversal, the protocol scored 17/24 against 10/24 for staged ordinary exchange and 17/24 for a post-hoc private-reading reference. The data are compatible with simply preserving private information. Whether symbolic transmission helps agents accept useful advice while resisting stale advice remains open.

## One hypothesis about a bicameral swarm

Consider an agent that repeatedly hears a convention contradict its own measurements. It may become less willing to defer. If it creates a symbol in that state, another agent can acquire both the symbol and a trace of that reluctance. Later the recipient may face a different adviser. **Our prediction is that the earlier exchange can change the recipient's response to this new advice, even when the new adviser's track record is held fixed.** Whether this change helps is a second empirical question about the same mechanism.

At each shared opportunity, an agent can express a private judgment before the current neighborhood voice is disclosed. It can follow, dissent or pass. Local signed exchanges form the collective memory, and the voice is the projection available to this agent at this moment. The pulse supplies opportunities. Interactions between opportunities can change what will be heard next. A convention may accumulate authority, enter a period of dissonance and lose influence during reflection. A later convention can emerge from subsequent exchanges. These phases are hypothesized dynamics. An engineered threshold crossing alone cannot establish a spontaneous cycle.

### Mechanism and boundaries

In the current signed profile, sensitivity is the mean of the inherited values attached to inventory entries, with a default of 0.60 for an empty inventory. For an eligible proposal, dissonance retains 70% of its prior value and adds 0.30 on conflict. Reflection begins at 0.60 and ends at 0.30 or below. It halves the effective sensitivity. The native choice interface also accounts for the leading symbol's support and, when enabled, independently verified reliability. Integer rounding and eligibility belong to the implementation. A displayed weight leaves the enacted choice to the model.

A source's measured reliability concerns its record on a task. A metaweight concerns how strongly the founder heeded collective guidance when the symbol arose. A reliable dissenter can therefore transmit low deference. These quantities interact in a single decision. Testing them separately lets us tell whether a downstream choice actually depended on the symbol's history. A signed origin establishes provenance but cannot establish statistical independence or truth.

### Relation to prior work

Jaynes supplies a design analogy, with [substantial historical questions](literature.md#r02) outside this experiment. [Metacognitive social learning](literature.md#r03) motivates studying the acquisition of copying rules. Experiments on [loss of diversity](literature.md#r14) and [beneficial network influence](literature.md#r15) motivate testing both helpful and harmful advice. Work on [reused evidence](literature.md#r18) explains why multiple paths to one observation matter. [Experience-weighted debate](literature.md#r30), [trust-aware routing](literature.md#r31) and [decentralized memory](literature.md#r50) supply competing explanations. We make no priority claim for adaptive trust or decentralized memory.

Following work on [measuring communication](literature.md#r42) and [intervening on peer messages](literature.md#r33), the decisive test holds content and the current adviser fixed while changing a symbol's inherited history. A change in the receiver's behavior establishes influence under that intervention. A reproducible improvement over strong controls at comparable cost is additionally required for useful adaptation. We use “collective unconscious” for locally reconstructed symbolic traces that shape later options. The experiment makes no claim about subjective experience.

## Numerical experiment

We compared 20 pairs of simulations using seeds 0–19. Each pair includes 240 matched encounters and observations. Within a pair, only the coefficient α changes. At α = 0, agent sensitivity stays at its initial value. At α = 1, sensitivity is determined by the metaweights of the symbols the agent has acquired. The voice uses neighborhood traces, with γ = 0. The learning rate for directed social weights is 0.4 in both arms. Realized social weights may diverge as a consequence of different symbol histories. One group's environment changes at encounter 121.

An external decoder predicts the speaker's observation before adding the current label to its history. The baseline uses the listener's identity and observation, with half a pseudo-observation per class. The symbol-aware decoder adds the received symbol and smooths toward the baseline with four pseudo-observations. Both decoders are trained on the verified labels of earlier encounters. Decoder gain is baseline log loss minus symbol-aware log loss, in bits per encounter. Positive values indicate more predictive information from the symbols under this decoder. The history is retained through the environmental change.

## Results

| Measure | Estimate |
|---|---:|
| Different choices | 1,171 / 4,800 (24.4%) |
| Different choices per seed | Median 38 / 240, observed range 0–220 |
| Effect of α on symbol gain before the change | −0.0007 bits / encounter [−0.0061, +0.0049] |
| Effect of α on symbol gain after the change | +0.0090 bits / encounter [−0.0029, +0.0232] |
| Effect of α on balanced accuracy after the change | +0.06 percentage points [−0.44, +0.64] |

Intervals are exploratory 95% percentile intervals from 10,000 paired bootstrap resamples by seed. The experiment demonstrates divergent symbol choices under the model. The observed data leave the effect on decoding utility uncertain. Because the decoder has supervised access to earlier labels, its performance measures recoverable information under this decoder, rather than the listener's own task performance.

## Distributed conformance demonstration

Two Alpine peers exchanged signed events over mutually authenticated TLS. Carla submitted three controlled proposals that disagreed with the cited local voice. Her next symbol inherited a weight of 0.30. Both peers reconstructed that value, and Anna's sensitivity after incorporating it was 0.525, down from a baseline of 0.60. Each decision names its evidence, including relevant past exchanges and the voice available at that beat. The demonstration exercises transport and deterministic replay under a scripted intervention.

## Native model feasibility update

A local Krabb 0.1.1 development pilot used Gemma 4 8B through Ollama.
The model recorded a private judgment before it received the current
neighborhood voice. In one controlled turn the private judgment was
`east`, the neighborhood reported `west`, and the model published
`east`. A signed proposal cited the agent's previous exchange. Replay
assigned 3,000 basis points of dissonance. The observations and history
were experimentally supplied. The result establishes one native model
path from a prior judgment to a signed event.

A separate controlled run exposed a sensor recheck generated from a
disagreement. The agent staged the check, committed a decision, and a
separate test evaluator signed a fresh observation. The evaluator's
measurement followed a predefined fixture. A development transport
pilot also ran two agents on separate Krabb daemons and authenticated
peers sharing one machine and model server. With a 50-second period and
the two-call decision workflow, the agents signed 38 of 40 scheduled
slots, including 19 each. Independent signature verification passed and
both peers replayed all published events consistently. An earlier four-call
workflow produced eight decisions in the first twelve slots and was stopped
when it could no longer meet the engineering coverage target. These results
concern feasibility and timing. They leave the effect on task performance open.

## Excluded six-arm feasibility pilot

A single paired seed with two agents and two beats per condition exercised
the comparison harness. All 24 slots produced a published answer.
Balanced accuracy was 0.25 for independent Krabb and 0.50 for ordinary
exchange, retained reports, frozen authority, staggered phase and the
full protocol. Median receipt time was about 14 seconds for ordinary
exchange and 36 seconds for the full protocol on the same local model setup.
This seed showed no difference in balanced accuracy between ordinary exchange
and the full protocol. There are insufficient independent seeds for an
interval, and one post-change beat cannot measure sustained recovery.

## Excluded reversal pilot

A second seed provided six scheduled beats per actor. The environment
changed after the third beat. Ordinary exchange, the full protocol and a
two-call communication control published in all twelve slots each.
Balanced accuracy was 0.50, 0.833 and 0.583 respectively. The three
post-change beats comprised six actor decisions. Ordinary exchange had no
correct decisions during that interval. The full protocol had five and
the two-call control had one. None produced three consecutive beats
with both agents correct.

In the full protocol, one agent reached the reflective threshold at the
last beat. Several correct decisions preceded that transition, so the
observed recovery cannot be attributed to reflection alone. The
two-call control was added after the initial comparison, and matches
tool stages without equating compute. These runs remain excluded from
confirmatory analysis.

## Fixed three-seed recovery study

An exploratory replication compared Bicameral with the two-stage exchange
control using Krabb 0.1.1 and the same local Gemma 4 8B quantized model.
Each pair used two actors, six slots per actor, a seed-derived 50-second
period and a hidden reversal after the third slot. Each condition received
the same assigned observations. The control retained ordinary reports,
with a private provisional answer before the model received them.

Bicameral was correct on 15 of 18 scheduled post-reversal actor slots,
compared with 9 of 18 for the control. The mean paired difference was
33.3 percentage points across three independent task seeds. The descriptive
seed bootstrap interval ranged from 0 to 66.7 points. Both conditions
sustained recovery on the same one of three seeds. Run-wide balanced accuracy
was 75.0% and 69.4%, publication coverage was 35/36 and 36/36, and median
receipt times were 36.17 and 28.37 seconds, respectively.

The seeded order ran the control first on all three seeds. The experiment
uses one provider and three paired units, with the supplied east and west
labels. A separate metered smoke showed equal HTTP call counts and higher
provider-reported token counts for Bicameral. The advantage in post-reversal
accuracy therefore motivates a counterbalanced, resource-matched replication.
The current evidence leaves sustained recovery and transfer to new software
tasks open. In a separate bounded native software fixture, one of six
scheduled slots produced a verified patch and four missed the deadline.

## Counterbalanced recovery replication

A fixed exploratory replication used four fresh paired seeds, two actors
and six opportunities per actor. Arm order alternated within the frozen
sequence. Both arms shared the provider context setting, slot deadline,
maximum call allowance and generation cap. Both arms published all 48
answers. After the reversal Bicameral was correct on 17 of 24 scheduled
actor slots and ordinary two-stage exchange on 10 of 24. The paired
difference was 29.2 percentage points, with a descriptive seed bootstrap
interval of 0 to 58.3 points. Both arms had zero sustained recoveries.
One seed favored the exchange control after the reversal. A post-hoc
reference that publishes the assigned private reading scores 33/48 overall
and 17/24 after reversal, equal to Bicameral on both endpoints. This
deterministic reference motivates a dedicated independent-agent control
under the same paired design. Bicameral repeated the assigned sensor label
in 46 of 48 slots. Its two deviations corrected one error and introduced
one error. The two F-first pairs account for the net post-change gain.
The G-first pairs cancel. Each order contains different seeds, leaving
order effects unresolved.

Each arm completed 144 provider calls under the common cap. Bicameral used
677,329 prompt tokens and 5,812 generated tokens, versus 610,366 and
4,071 for ordinary exchange. Median receipt times were 36.84 and 30.29
seconds. Three of eight actor runs entered reflection, all after the
reversal. Several improvements therefore occurred in actor runs without
a reflective transition. The treatment combines authority, signed evidence
and collective state. The experiment leaves attribution to individual
components, robustness across providers and efficacy at matched realized
compute open.

## Software feedback feasibility

Two new bounded repair fixtures compared fresh sessions that received
verified feedback from an earlier repair with fresh sessions that did not
receive it. One of eight scheduled decisions produced the signed generic
label `repair`, outside the candidate set. Zero approved patches reached
the acceptance suite. A troubleshooting run with a concise prompt recorded
zero signed publications in eight slots, with unusually
long wall-clock gaps between blocks. After enforcement of the approved
candidate set at the signing peer, all eight scheduled slots published
approved patches under the same 50-second deadline. Both retained feedback
and reset accepted three of four repairs on the two new issues. The
result provides a working bounded task and leaves broader transfer and
long-term improvement open.

## Next test of the hypothesis

Start with matched private judgments and advice in isolated native Krabb sessions. Randomize inherited symbol histories before introducing a fresh adviser. Measure switching when the private answer is wrong and advice is right, and when the reverse is true. Keep procedures identical across conditions, including access to the private answer as a final choice. A constant refusal to listen can prevent social harm while forfeiting all social gains.

Then test five agents under independently varied environmental changes and source reliability changes. Compare against independent Krabb agents, staged ordinary reports, a vote over private estimates and a delayed-feedback source tracker. Keep a complete signed journal for the treatment. Use lawful alternative histories or explicitly versioned experimental projections for component interventions. No alteration of signed history is required.

The primary utility comparison uses paired held-out task seeds, the same horizon and a resource-matched independent Krabb control. Score timely accuracy across scheduled slots including passes and misses, report coverage separately and quantify uncertainty across seeds. Evaluate recovery over twenty post-change opportunities. Repeat on a second host and model family. Only after establishing influence should a broader transfer study ask whether disagreement-generated tasks improve performance on unseen issues. [The study map](literature.md#closest-alternatives-and-decisive-experiments) lists alternative explanations and results that would narrow our interpretation.

## Reproduction

Run `python3 scripts/summarize.py data/metaweights-alpha.csv` to regenerate the aggregate statistics. The [Bicameral Protocol repository](https://github.com/bitsalv/bicameral-protocol) contains the numerical engine, the protocol, and the Docker conformance checks.
