# Metaweights

**How symbolic exchange can transfer authority in a decentralized bicameral swarm**

Research draft · December 14, 2026

## Abstract

A shared symbol can encode an association and carry a rule that changes how agents weigh collective guidance. We study this possibility with Bicameral Protocol, where an agent derives a local voice from traces left by its neighbors. Symbols inherit an aspect of their founder's sensitivity to that voice. In an exploratory study of 20 paired simulations, enabling the inheritance mechanism changed 24.4% of symbol choices. The estimated gain in decoding a speaker's observation after an environmental change was small and uncertain. A separate distributed test shows that two peers can verify the same inherited weight and resulting update from signed evidence.

## Hypothesis

Each agent observes its own environment, exchanges symbols with neighbors, and derives a voice from past exchanges. The bicameral hypothesis concerns the relation between participation and authority. Each agent contributes to a voice that it can subsequently treat as external guidance. A symbol carries a metaweight that can change how its recipients balance this voice against their own observations.

We also hypothesize a cycle. A convention accumulates authority, conflicting observations increase dissonance, and a reflective interval permits alternatives to gain ground. The collective voice may then reform around a new convention. A shared decision beat gives agents repeated occasions to act. The phase changes describe the dynamics of their decisions.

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

## Next experiments

Cross a shared beat enabled or disabled with inherited or permuted metaweights. Measure time to convention, verified task quality, and recovery after repeated environmental changes. Compare against agent models with fixed sensitivity to separate the effect of inherited authority from generic behavioral variability. Test whether bicameral cycles emerge under autonomous policies, before claiming evidence for spontaneous cycles or criticality.

## Reproduction

Run `python3 scripts/summarize.py data/metaweights-alpha.csv` to regenerate the aggregate statistics. The [Bicameral Protocol repository](https://github.com/bitsalv/bicameral-protocol) contains the numerical engine, the protocol, and the Docker conformance checks.
