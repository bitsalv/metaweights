# Metaweights · Research map

18 December 2026 · 77 papers and scholarly works across eight areas · [CSV for filtering](data/literature.csv) · [Research draft](paper.md)

## One question across the literature

Can a community transmit a disposition to heed collective guidance through the symbols it exchanges, then revise that disposition when independently checked outcomes contradict the guidance? The bicameral organization supplies a private alternative against which to evaluate the voice. A metaweight carries part of the history of that relationship. Their joint prediction is **selective revision**. The same agent should sometimes resist a stale convention and sometimes abandon a plausible private mistake.

## Start with these readings

| Reading session | What to extract | Decision it informs |
|---|---|---|
| 1 · [Heyes](#r03), [Rendell et al.](#r05), [Jaynes and critical response](#r01) | Distinguish the advice, the adviser and the rule used to select advice. | Test transfer of a disposition to a new adviser. Keep the historical analogy outside empirical claims about minds. |
| 2 · [Lorenz et al.](#r14), [Becker et al.](#r15), [Almaatouq et al.](#r16) | Social influence can help or hurt under different network and feedback conditions. | Include both a helpful minority and a misleading majority. Test a simple adaptive-attention control. |
| 3 · [Hamdi and Krishnamurthy](#r18), [Lowe et al.](#r42), [Batra et al.](#r33) | Repeated evidence, predictive messages and causal influence are different quantities. | Reconstruct ancestry, intervene on exposure and trace actual revisions. |
| 4 · [Remember and Reweight](#r30), [dynamic trust and topology](#r31), [DecentMem](#r50) | Experience retrieval, trust-weighted routing and private memory already offer plausible mechanisms for improvement. | Compare against each relevant simpler explanation before claiming a contribution. |
| 5 · [LLM conventions](#r36), [concept drift](#r45), [self-correction](#r56), [agent cost](#r74) | Conventions can carry bias. Adaptation has strong algorithmic baselines and an inference cost. | Reserve unseen partners and tasks, delay independent labels, report utility per budget. |

## Closest alternatives and decisive experiments

| Existing line | Overlap | What would distinguish our thesis | Result that would narrow our claim |
|---|---|---|---|
| Social learning strategies [R03–R06](#r03) | Agents select when and whom to copy. | Keep an identical recommendation and present competence, vary the inherited history of a learned symbol, then change adviser. | Only adviser success predicts uptake. |
| Memory and confidence in debate [R30](#r30) | Earlier experience can affect later confidence and decisions. | Match retrieval, token budget and confidence. Permute founder dispositions within matched histories. | Retrieval alone gives the same benefit within a prespecified equivalence margin. |
| Adaptive trust [R31–R32](#r31) and expert tracking [R44–R46](#r44) | Reliability drifts and attention can follow it. | Fix the graph and verified source scores while changing inheritance. Score a later conflict with a different source. | All benefit follows a simple source tracker. |
| Decentralized memory [R50–R52](#r50) | Local histories can support adaptation without a common store. | Compare memory-only agents with agents receiving the same accessible facts plus inherited authority. | Private recall explains the observed transfer. |
| Convention formation [R36–R42](#r36) | A population can converge on a vocabulary or a bias. | Use unseen referents and receiver interventions to distinguish meaning, copying and useful influence. | Only agreement increases, or a token permutation destroys performance. |
| Endogenous curricula [R57–R60](#r57) | Agents can propose their own next task. | Trace disagreement to an independently useful task and then to a better decision on a new issue at fixed cost. | More tasks are created with no measurable transfer. |

These are proposed comparisons. None of the cited studies evaluates this Krabb implementation. The strictest test is a **cross-source transfer** experiment. A symbol learned from A changes a receiver's later response to B while A is absent. Hold the recommendation, source reliability, private evidence and prompt format fixed. Report both the effect on behavior and the effect on correctness. Harmful transmission also establishes influence.

## Search and interpretation

This is a scoped, non-exhaustive literature map. Searches covered public scholarly web results, arXiv, ACL Anthology, PubMed/PMC, proceedings, publisher and author copies through 18 December 2026. Selection used titles, abstracts and available article passages. It did not include full-text critical appraisal of every entry, a citation census or a formal systematic review. An arXiv link identifies the version consulted. Publication and peer-review status should be checked before a formal submission. The last column below is our proposed use of a source.

Search families included `metacognitive social learning strategies`, `information cascades data incest`, `intermittent interaction wisdom crowds`, `LLM debate conformity majority vote`, `trust agreement adaptive weighting`, `symbol emergence positive listening`, `tracking experts drift abstention`, `decentralized agent memory self improvement`, `asymmetric self-play curriculum`, `pulse synchronization clocks replication` and `agent cost failure benchmarks`. Included a work when it supplied a mechanism, a competing explanation, an intervention, an operational failure or a measurement method. Favored primary sources, retained selected theoretical and review pieces, collapsed duplicate versions and excluded product pages and tutorials. Human, animal and RL studies motivate hypotheses with different populations and assumptions.

For updates, follow backward and forward citations from R03, R18, R30, R33, R36, R42 and R50. Record search date and version, deduplicate by DOI or arXiv ID, append stable IDs in both files and document whether a new result changes a comparator or a release decision.

## Social learning and bicameral control

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r01"></a>R01 | [Consciousness and the Voices of the Mind](https://www.julianjaynes.org/pdf/jaynes_consciousness-voices-mind.pdf) | Treat the external voice as a design inspiration. No inference about human consciousness follows from agent traces. |
| <a id="r02"></a>R02 | [The "bicameral mind" 30 years on: a critical reappraisal of Julian Jaynes' hypothesis](https://pubmed.ncbi.nlm.nih.gov/17509238/) | Read alongside Jaynes to bound the historical analogy. |
| <a id="r03"></a>R03 | [Who Knows? Metacognitive Social Learning Strategies](https://pubmed.ncbi.nlm.nih.gov/26778808/) | Separate choosing whom to copy from acquiring a rule for when to copy. Test the latter on a new source. |
| <a id="r04"></a>R04 | [Social learning strategies](https://pubmed.ncbi.nlm.nih.gov/15161136/) | Compare against simple copy-when-uncertain and copy-success rules. |
| <a id="r05"></a>R05 | [Why copy others? Insights from the social learning strategies tournament](https://pubmed.ncbi.nlm.nih.gov/20378813/) | Charge for information gathering and for copying. Change the environment while budgets stay fixed. |
| <a id="r06"></a>R06 | [The emergence and adaptive use of prestige in an online social learning task](https://pubmed.ncbi.nlm.nih.gov/32694697/) | Manipulate observed success and prestige separately to detect imitation of status. |
| <a id="r07"></a>R07 | [Optimally interacting minds](https://pubmed.ncbi.nlm.nih.gov/20798320/) | Vary the mismatch in private competence and how confidence is communicated. |
| <a id="r08"></a>R08 | [What failure in collective decision-making tells us about metacognition](https://pubmed.ncbi.nlm.nih.gov/22492752/) | Measure miscalibration of relative competence alongside aggregate errors. |
| <a id="r09"></a>R09 | [Conflict monitoring and cognitive control](https://pubmed.ncbi.nlm.nih.gov/11488380/) | Log disagreement before a reflective transition and subsequent changes of action. |
| <a id="r10"></a>R10 | [The expected value of control: An integrative theory of anterior cingulate cortex function](https://pmc.ncbi.nlm.nih.gov/articles/PMC3767969/) | Price the extra verification call against its expected reduction in errors. |

## Cascades, networks and information reuse

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r11"></a>R11 | [Reaching a Consensus](https://www.cse.cuhk.edu.hk/~cslui/CMSC5734/DeGroot-Reaching_a_concensus.pdf) | Implement a fixed-weight averaging baseline on the same eligible observations. |
| <a id="r12"></a>R12 | [A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades](https://www.journals.uchicago.edu/doi/10.1086/261849) | Randomize the first misleading reports. Measure how long private evidence is ignored. |
| <a id="r13"></a>R13 | [Naïve Learning in Social Networks and the Wisdom of Crowds](https://www.aeaweb.org/articles?id=10.1257%2Fmic.2.1.112) | Separate influence concentration from convergence speed and correctness. |
| <a id="r14"></a>R14 | [How social influence can undermine the wisdom of crowd effect](https://pmc.ncbi.nlm.nih.gov/articles/PMC3107299/) | Keep private estimates before exposure. Report dispersion even if the group agrees. |
| <a id="r15"></a>R15 | [Network dynamics of social influence in the wisdom of crowds](https://pmc.ncbi.nlm.nih.gov/articles/PMC5495222/) | Test error reduction under decentralized versus hub-dominated influence. |
| <a id="r16"></a>R16 | [Adaptive social networks promote the wisdom of crowds](https://pubmed.ncbi.nlm.nih.gov/32393632/) | Allow changing attention in one control while keeping inherited dispositions disabled. |
| <a id="r17"></a>R17 | [How Intermittent Breaks in Interaction Improve Collective Intelligence](https://pubmed.ncbi.nlm.nih.gov/30104371/) | Compare intermittent access with continuous exchange at matched message volume. |
| <a id="r18"></a>R18 | [Removal of Data Incest in Multi-agent Social Learning in Social Networks](https://arxiv.org/abs/1309.6687) | Propagate one report around a cycle and count its evidence once. |
| <a id="r19"></a>R19 | [Online Reputation and Polling Systems: Data Incest, Social Learning and Revealed Preferences](https://arxiv.org/abs/1501.00994) | Distinguish a reputation change from repeated observations of one ancestor. |
| <a id="r20"></a>R20 | [The EigenTrust Algorithm for Reputation Management in P2P Networks](https://nlp.stanford.edu/pubs/eigentrust.pdf) | Use a reputation-only comparator. Avoid introducing global trust into the deployed protocol. |
| <a id="r21"></a>R21 | [Experimental evidence for tipping points in social convention](https://pubmed.ncbi.nlm.nih.gov/29880688/) | Sweep the committed minority fraction across different graph sizes. |

## LLM deliberation and changing beliefs

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r22"></a>R22 | [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325) | Reproduce an ordinary exchange control before attributing gains to the protocol. |
| <a id="r23"></a>R23 | [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://arxiv.org/abs/2508.17536) | Score a vote over independent initial reports to separate aggregation from discussion. |
| <a id="r24"></a>R24 | [Improving Multi-Agent Debate with Sparse Communication Topology](https://arxiv.org/abs/2406.11776) | Match graph degree and report token and message savings. |
| <a id="r25"></a>R25 | [Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate](https://arxiv.org/abs/2509.05396) | Classify correct-to-wrong and wrong-to-correct transitions by round. |
| <a id="r26"></a>R26 | [Social Dynamics as Critical Vulnerabilities that Undermine Objective Decision-Making in LLM Collectives](https://aclanthology.org/2026.acl-long.1756/) | Blind speaker names and control length, presentation and apparent expertise. |
| <a id="r27"></a>R27 | [DebUnc: Improving Large Language Model Agent Communication With Uncertainty Metrics](https://aclanthology.org/2025.findings-emnlp.1265/) | Give the control the same uncertainty information as the treatment. |
| <a id="r28"></a>R28 | [Demystifying Multi-Agent Debate: The Role of Confidence and Diversity](https://aclanthology.org/2026.findings-acl.1694/) | Cross calibrated confidence with correlated errors between agents. |
| <a id="r29"></a>R29 | [Free-MAD: Consensus-Free Multi-Agent Debate](https://aclanthology.org/2026.findings-acl.1600/) | Allow durable dissent. Score individual accuracy separately from consensus. |
| <a id="r30"></a>R30 | [Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation](https://aclanthology.org/2026.findings-emnlp.1753/) | Compare with retrieval of earlier verified examples plus confidence weighting. |
| <a id="r31"></a>R31 | [Dynamic Trust-Aware Sparse Communication Topology for LLM-Based Multi-Agent Consensus](https://arxiv.org/abs/2606.01828) | Separate changing edge selection from changing the weight assigned to a fixed voice. |
| <a id="r32"></a>R32 | [Knowing Whom to Trust is not Enough: The Trust--Agreement Gap in Repeated Multi-Party LLM Negotiation](https://arxiv.org/abs/2610.31971) | Measure the gap between estimated trust and enacted choices under disagreement. |
| <a id="r33"></a>R33 | [Who Convinced Whom? Tracing How LLMs Change Their Minds in Multi-Agent Systems](https://arxiv.org/abs/2610.35930) | Mask or reattribute a message in an isolated experimental view. Hold its content fixed. |
| <a id="r34"></a>R34 | [Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not](https://arxiv.org/abs/2610.28539) | Replicate with a second model family before generalizing across capability levels. |
| <a id="r35"></a>R35 | [Minority Sentinel: When to Overturn Majority Voting in Multi-Agent LLM Debates](https://arxiv.org/abs/2606.29270) | Measure both successful minority rescues and damage caused by overriding a correct majority. |

## Symbolic conventions and causal communication

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r36"></a>R36 | [Emergent social conventions and collective bias in LLM populations](https://pubmed.ncbi.nlm.nih.gov/40367164/) | Randomize token names and initial preferences. Estimate collective bias in a no-signal condition. |
| <a id="r37"></a>R37 | [Network topology shapes consensus and vulnerability in LLM populations](https://arxiv.org/abs/2610.31165) | Test vulnerability to a misleading clique at equal connectivity cost. |
| <a id="r38"></a>R38 | [Multi-Agent Cooperation and the Emergence of (Natural) Language](https://arxiv.org/abs/1612.07182) | Use a referential game with initially meaningless tokens. |
| <a id="r39"></a>R39 | [Emergence of Grounded Compositional Language in Multi-Agent Populations](https://arxiv.org/abs/1703.04908) | Reserve novel feature combinations for held-out evaluation. |
| <a id="r40"></a>R40 | [Natural Language Does Not Emerge 'Naturally' in Multi-Agent Dialog](https://arxiv.org/abs/1706.08502) | Check whether high task reward hides a brittle or arbitrary code. |
| <a id="r41"></a>R41 | [Emergent Communication: Generalization and Overfitting in Lewis Games](https://arxiv.org/abs/2209.15342) | Test unseen referents and fresh partners before claiming generalization. |
| <a id="r42"></a>R42 | [On the Pitfalls of Measuring Emergent Communication](https://arxiv.org/abs/1903.05168) | Measure the listener’s change under message interventions separately from speaker predictability. |
| <a id="r43"></a>R43 | [Social Influence as Intrinsic Motivation for Multi-Agent Deep Reinforcement Learning](https://arxiv.org/abs/1810.08647) | Estimate influence through counterfactual receiver actions. Score usefulness separately. |

## Reliability, drift and abstention

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r44"></a>R44 | [Tracking the Best Expert](https://mlanthology.org/mlj/1998/herbster1998mlj-tracking/) | Measure regret relative to a switching expert with a declared switch budget. |
| <a id="r45"></a>R45 | [Dynamic Weighted Majority: An Ensemble Method for Drifting Concepts](https://www.jmlr.org/papers/v8/kolter07a.html) | Use an online ensemble updated only when delayed labels become available. |
| <a id="r46"></a>R46 | [Bayesian Online Changepoint Detection](https://arxiv.org/abs/0710.3742) | Compare dissonance-triggered reflection with a change detector on prior verified errors. |
| <a id="r47"></a>R47 | [Consistent Estimators for Learning to Defer to an Expert](https://arxiv.org/abs/2006.01862) | Model listen, act privately and abstain as separate decisions with different costs. |
| <a id="r48"></a>R48 | [Selective Classification for Deep Neural Networks](https://arxiv.org/abs/1705.08500) | Plot risk against coverage to expose apparent gains from passing hard cases. |
| <a id="r49"></a>R49 | [SelectiveNet: A Deep Neural Network with an Integrated Reject Option](https://arxiv.org/abs/1901.09192) | Check a fixed target coverage as a secondary analysis across conditions. |

## Memory, autonomous tasks and transfer

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r50"></a>R50 | [Self-Evolving Multi-Agent Systems via Decentralized Memory](https://arxiv.org/abs/2605.22721) | Compare private experience pools with transmission through signed symbolic ancestry. |
| <a id="r51"></a>R51 | [SwarmWorld: Stigmergic technological evolution in societies of language-model agents](https://arxiv.org/abs/2608.26081) | Test coordination via persistent artifacts when direct messages are withheld. |
| <a id="r52"></a>R52 | [Mesh Memory Protocol: Semantic Infrastructure for Multi-Agent LLM Systems](https://arxiv.org/abs/2604.19540) | Version provenance, retrieval scope and retention across session restarts. |
| <a id="r53"></a>R53 | [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) | Trace observation, reflection and subsequent task choice as separate events. |
| <a id="r54"></a>R54 | [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | Use retained verbal feedback as a control on fresh problems. |
| <a id="r55"></a>R55 | [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) | Budget an equal number of self-revision attempts without social information. |
| <a id="r56"></a>R56 | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) | Require an external check of consequences and include a no-feedback control. |
| <a id="r57"></a>R57 | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | Distinguish task generation from skill retention and usefulness on new tasks. |
| <a id="r58"></a>R58 | [Intrinsic Motivation and Automatic Curricula via Asymmetric Self-Play](https://arxiv.org/abs/1703.05407) | Separate a proposing role from a solving role in the experimental fixture. |
| <a id="r59"></a>R59 | [Absolute Zero: Reinforced Self-play Reasoning with Zero Data](https://arxiv.org/abs/2505.03335) | Require automatically checkable tasks. Keep the model frozen in our transfer study. |
| <a id="r60"></a>R60 | [From Solo to Social Learning: Characterizing Recursive Social Improvement in LLMs](https://arxiv.org/abs/2609.38516) | Test whether local improvement transfers to peers with independent rewards. |
| <a id="r61"></a>R61 | [Memory Contagion: Cross-Temporal Propagation of Evaluator Bias via Agent Memory](https://arxiv.org/abs/2606.23195) | Inject a biased evaluator in a separate stress test and track the persistence of its errors. |
| <a id="r62"></a>R62 | [MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory](https://arxiv.org/abs/2611.09721) | Verify that an untrusted remembered message cannot extend tool permissions. |

## Swarm dynamics, pulse and distributed state

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r63"></a>R63 | [Stop signals provide cross inhibition in collective decision-making by honeybee swarms](https://pubmed.ncbi.nlm.nih.gov/22157081/) | Test inhibitory evidence against simple repeated support in conflicting neighborhoods. |
| <a id="r64"></a>R64 | [A mechanism for value-sensitive decision-making](https://pubmed.ncbi.nlm.nih.gov/24023835/) | Vary decision value and time pressure together, then independently. |
| <a id="r65"></a>R65 | [Quorum responses and consensus decision making](https://pubmed.ncbi.nlm.nih.gov/19073480/) | Sweep quorum thresholds without turning them into a mandatory global vote. |
| <a id="r66"></a>R66 | [Learning to Schedule Communication in Multi-agent Reinforcement Learning](https://arxiv.org/abs/1902.01554) | Compare fixed communication opportunities with a limited transmission budget. |
| <a id="r67"></a>R67 | [Learning when to Communicate at Scale in Multiagent Cooperative and Competitive Tasks](https://arxiv.org/abs/1812.09755) | Record the value of silence separately from a missed deadline. |
| <a id="r68"></a>R68 | [Synchronization of Pulse-Coupled Biological Oscillators](https://www.clear.rice.edu/comp551/papers/MirolloStrogatz-TemporalSynchronization-SIAM1990.pdf) | Compare phase alignment and recovery from perturbations. Our current clock uses a shared manifest. |
| <a id="r69"></a>R69 | [Self-Stabilizing Byzantine Pulse Synchronization](https://arxiv.org/abs/cs/0608092) | List clock and fault assumptions before making any synchronization guarantee. |
| <a id="r70"></a>R70 | [Self-Stabilizing Pulse Synchronization Inspired by Biological Pacemaker Networks](https://arxiv.org/abs/0803.0241) | Test restart and re-entry after long isolation under measured skew. |
| <a id="r71"></a>R71 | [Time, Clocks and the Ordering of Events in a Distributed System](https://www.microsoft.com/en-us/research/publication/time-clocks-ordering-events-distributed-system/) | Separate causal dependencies from beat indices and local receipt times. |
| <a id="r72"></a>R72 | [Conflict-free Replicated Data Types](https://www.lip6.fr/Marc.Shapiro/papers/2018/CRDTs-Springer2018-authorversion.pdf) | State explicit merge and convergence assumptions before applying replicated-data terminology. |
| <a id="r73"></a>R73 | [Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529) | Measure catch-up bytes and missing prerequisites under incremental replication. |

## Evaluation and deployment

| ID | Paper and source | Application to our study |
|---|---|---|
| <a id="r74"></a>R74 | [AI Agents That Matter](https://arxiv.org/abs/2407.01502) | Plot useful outcomes versus realized cost and compare with a stronger single-agent budget. |
| <a id="r75"></a>R75 | [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) | Classify task specification, coordination and verification failures separately. |
| <a id="r76"></a>R76 | [Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation](https://arxiv.org/abs/2510.11977) | Record the exact scaffold, environment, tool policy and resource consumption. |
| <a id="r77"></a>R77 | [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) | Hold out issue families and run executable acceptance tests in isolated environments. |
