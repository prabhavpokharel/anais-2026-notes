# ANAIS 2026 · Lecturers’ pre-reads

[Start here](README.md) · [Timetable](schedule.md)

The reading list follows the lecturers’ *Lecture Details and Pre-reads* guide. I added the study questions, review suggestions for Days 4 and 8, and a few links to related versions of the readings. If a paper feels difficult, start with its abstract and first figure. Write down the problem, the input and the output before trying to follow the math.

[Day 1](#day-1--generative-ai) · [Day 2](#day-2--tensors-and-interpretability) · [Day 3](#day-3--geometric-deep-learning) · [Day 4](#day-4--structured-data-and-generation) · [Day 5](#day-5--reinforcement-learning-and-world-models) · [Day 6](#day-6--neurosymbolic-ai) · [Day 7](#day-7--hallucination-and-benchmarks) · [Day 8](#day-8--health-ai) · [Day 9](#day-9--3d-vision) · [Day 10](#day-10--energy-and-quantum-memory)

## Day 1 · Generative AI

[Session notes](day-01/03-generative-ai.md) · The lecturer suggests about two hours of preparation. Start with the two visual lessons.

1. Track what happens to a word as the model turns it into a vector and uses surrounding words to update it. [3Blue1Brown on GPT](https://www.3blue1brown.com/lessons/gpt/) · [Attention step by step](https://www.3blue1brown.com/lessons/attention/)
2. Pick one harm from Weidinger et al. Who experiences it, and what would you need to measure to detect it? [Taxonomy of Risks Posed by Language Models](https://www.research.ed.ac.uk/en/publications/taxonomy-of-risks-posed-by-language-models/)
3. Find one action an organization could take before releasing its model and one after an incident. [Singapore’s Model AI Governance Framework for Generative AI](https://aiverifyfoundation.sg/wp-content/uploads/2024/06/Model-AI-Governance-Framework-for-Generative-AI-19-June-2024.pdf)

## Day 2 · Tensors and interpretability

### Tensor computing

[Session notes](day-02/01-tensors.md) · [Transcript](day-02/transcript.md) · [Exercises](day-02/practice.md) · Start with a table of temperatures measured at different sites over time. Add another axis for the sensor type. What relationships would you want to preserve if you compressed the data?

- For a concrete application, identify the axes of a brain recording. [He, Liu and Zhu on tensor decomposition for brain data](https://ieeexplore.ieee.org/document/11264279)
- For the underlying operations, use the book by Liu, Liu, Long and Zhu. [Tensor Computation for Data Analysis](https://link.springer.com/book/10.1007/978-3-030-74386-4)
- For prediction, look for how a tensor enters a regression model. [Liu, Zhu and Long on Tensor Regression](https://doi.org/10.1561/2200000105) · [Publisher preview](https://www.nowpublishers.com/article/DownloadSummary/MAL-105)

### Interpretability

[Session notes](day-02/03-interpretability.md) · [Transcript](day-02/session-3-transcript.md) · [Exercises](day-02/session-3-practice.md) · Revisit the [GPT](https://www.3blue1brown.com/lessons/gpt/) and [attention](https://www.3blue1brown.com/lessons/attention/) lessons. Then pick a feature in [Neuronpedia](https://www.neuronpedia.org/) and compare examples that activate it. Can you think of a sentence that would test your interpretation?

## Day 3 · Geometric deep learning

[Session notes](day-03/01-geometric-deep-learning.md) · [Session 1 transcript](day-03/transcript.md) · [Session 1 practice](day-03/practice.md) · [Session 2 transcript](day-03/session-2-transcript.md) · [Session 2 practice](day-03/session-2-practice.md)

**First pass.** Try the cat and three-node graph examples in the notes. Then open the [Geometric Deep Learning textbook](https://geometricdeeplearning.com/book/) by Bronstein, Bruna, Cohen and Veličković. The authors provide free draft chapters. The [mathematical background by Sáez de Ocáriz Borde and Bronstein](https://arxiv.org/abs/2508.02723) is a reference when you need a definition.

| Block | What to look for | Reading |
| --- | --- | --- |
| A1 | Which properties survive a change of viewpoint? | [Introduction](https://geometricdeeplearning.com/book/introduction.html) |
| A2 | Why can a powerful network still need too many examples? | [Foundations of supervised learning](https://geometricdeeplearning.com/book/foundations.html) |
| A3 | What happens to a prediction when you transform the input? | [Equivariance](https://geometricdeeplearning.com/book/algebraicpriors.html) |
| A4 | How do local patterns combine into larger ones? | [Geometric priors](https://geometricdeeplearning.com/book/geometricpriors.html) |
| A5–A6 | Which information survives reordering? What changes when we add edges? | [Graphs and sets](https://geometricdeeplearning.com/book/graphs.html) |
| B1 | Why can two graphs look identical to a message-passing network? | [Expressive power and the WL test](https://medium.com/data-science/expressive-power-of-graph-neural-networks-and-the-weisfeiler-lehman-test-b883db3c7c49) · [Transformers are Graph Neural Networks](https://thegradient.pub/transformers-are-graph-neural-networks/) |
| B2 | How can a model tell which token came first? | [Rotary embeddings](https://blog.eleuther.ai/rotary-embeddings/) · [RoFormer paper](https://arxiv.org/abs/2104.09864) |
| B3–B4 | Which properties of a molecule change when you rotate it? | [Geometric graphs](https://geometricdeeplearning.com/book/geometricgraphs.html) |
| B5–B6 | Why can one filter detect a pattern at many positions? | [Grids and convolution](https://geometricdeeplearning.com/book/grids.html) |
| B7–B8 | How does smoothing change values on a graph? | [Graphs](https://geometricdeeplearning.com/book/graphs.html) · [GNNs as neural diffusion equations](https://medium.com/towards-data-science/graph-neural-networks-as-neural-diffusion-pdes-8571b8c0c774) |

For the lecture’s orchestra analogy, ask which parts of a calculation can run at once. [Sara Hooker’s The Hardware Lottery](https://arxiv.org/abs/2009.06489)

### Afternoon · Diffusion geometry

[Session 3 notes](day-03/afternoon.md) · [Transcript](day-03/session-3-transcript.md) · [Practice](day-03/session-3-practice.md)

Start with the two-room example on slides 108–112. Why do both goal images look equally different from the starting image, even though one route takes almost five times as many steps? Then return to slides 76–86 to see how a random walk can reveal local directions. [Lecture slides](day-03/slides/03-diffusion-geometry.pdf)

## Day 4 · Structured data and generation

[Session 1 notes](day-04/01-graph-foundation-models.md) · [Transcript](day-04/transcript.md) · [Exercises](day-04/practice.md)

[Session 2 notes](day-04/02-graph-foundation-models-priors.md) · [Transcript](day-04/session-2-transcript.md) · [Exercises](day-04/session-2-practice.md)

[Session 3 notes](day-04/03-discrete-graph-generation.md) · [Transcript](day-04/session-3-transcript.md) · [Exercises](day-04/session-3-practice.md)

[Session 4 notes](day-04/04-generative-modeling.md) · [Transcript](day-04/session-4-transcript.md) · [Exercises](day-04/session-4-practice.md) · [Graph foundation models lab](day-04/lab-graph-foundation-models.md)

The guide lists foundation models on structured data and generative modeling without a separate reading list. Review [sets and graphs](day-03/01-geometric-deep-learning.md) and [generative models](day-01/03-generative-ai.md). What would a model need to learn to generate a graph with plausible connections?

## Day 5 · Reinforcement learning and world models

### Reinforcement learning

[Session 1 notes](day-05/01-reinforcement-learning.md) · [Transcript](day-05/transcript.md) · [Exercises](day-05/practice.md)

The optional reference is Sutton and Barto’s *Reinforcement Learning: An Introduction*. Start with a small grid where an agent can move left or right. What is the state, what is an action and when does the agent receive a reward? [Book draft](https://www.incompleteideas.net/book/bookdraft2018mar21.pdf)

### See, think, act

1. **See.** How can a model learn from image and caption pairs? Which details can it miss? [CLIP](https://arxiv.org/abs/2103.00020) · [Eyes Wide Shut?](https://arxiv.org/abs/2401.06209)
2. **Think.** What changes when a model is trained to answer instructions about images? [Visual Instruction Tuning (LLaVA)](https://arxiv.org/abs/2304.08485)
3. **Act.** What should a model predict if a robot moves its arm? [V-JEPA 2](https://arxiv.org/abs/2506.09985)

### World models for reasoning and planning

A world model predicts something about what happens next. Compare predicting pixels with predicting a compact description of the scene. Review the [autoencoder lab](day-02/lab-autoencoders.md) if the term *latent space* is new.

- **Foundations.** What does the model predict in each paper? [Latent diffusion](https://arxiv.org/abs/2112.10752) · [V-JEPA 2](https://arxiv.org/abs/2506.09985) · [Representation autoencoders, optional](https://arxiv.org/abs/2510.11690)
- **Robotics.** Which details of the scene matter for planning? Start with the demonstrations. [Project page](https://hskalin.github.io/semantic-wm/) · [Reconstruction or Semantics?](https://arxiv.org/abs/2605.06388)
- **Reasoning.** Can more computation at prediction time help a model answer spatial questions? How can an agent discover different patterns of motion? [Spatial reasoning](https://arxiv.org/abs/2512.05809) · [Dream to Explore](https://openreview.net/pdf?id=qn20QuYDVm)

## Day 6 · Neurosymbolic AI

The core preparation goes from logical rules to testing a language model’s answer. If every red object is heavy and a box is red, does it follow that the box is heavy? This is an example of **entailment**.

1. Learn how to write rules and check what follows from them. [Stanford CS221 on propositional logic](https://www.youtube.com/watch?v=xL0kNw5TudI)
2. Compare a model’s explanation with a checkable argument. [Denny Zhou on LLM reasoning](https://sha-huang.github.io/ucb_agentic_ai/24fa/ucb_cs294-196_24fa_lec01.html) · [Programming Z3, opening section](https://www.youtube.com/watch?v=TgAVIqraCHo)
3. Read the abstracts and introductions. What evidence would show that a written explanation is faithful? What can a separate checker contribute to planning? [Language Models Don’t Always Say What They Think](https://arxiv.org/abs/2305.04388) · [LLMs Can’t Plan, But Can Help Planning](https://arxiv.org/abs/2402.01817)

## Day 7 · Hallucination and benchmarks

### Mechanics of hallucination

Start with the first two readings. Imagine a model answering a question about a report that omits a crucial fact. When would guessing improve its score? How might you detect that it lacked evidence?

1. [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)
2. [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) — focus on the introduction and the section on entity recognition and hallucinations.

**Optional technical readings**

- How does the model copy a pattern from context? [Induction heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html) · [Confidence regulation neurons](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e21955c93dede886af1d0d362c756757-Abstract-Conference.html)
- What can attention tell us about uncertainty? [Topological divergence on attention graphs](https://aclanthology.org/2026.acl-long.704/) · [INTRYGUE](https://aclanthology.org/2026.emnlp-main.2236/)
- Can we detect unsupported answers cheaply? [DarkLens](https://arxiv.org/abs/2610.23182) · [FlashAttention with Statistics](https://arxiv.org/abs/2610.21483)

### Benchmarking

Choose two or three core readings. For each, identify one way a high score could mislead a user.

- [The Leaderboard Illusion](https://arxiv.org/abs/2504.20879) · [Benchmark contamination and rephrased samples](https://arxiv.org/abs/2311.04850)
- [GPT-4 Vision in medicine](https://doi.org/10.1038/s41746-024-01185-7) · [MediQ and question asking](https://arxiv.org/abs/2406.00922) · [Evaluation metrics for medical AI](https://www.nature.com/articles/s41598-022-09954-8)

Optional resources include [HealthBench](https://openai.com/index/healthbench/), [AbstentionBench](https://arxiv.org/abs/2506.09038), [Sequential Diagnosis](https://arxiv.org/abs/2506.22405), [Comparative safety scoring](https://arxiv.org/abs/2605.06652) and [SimpleAudit](https://github.com/kelkalot/simpleaudit).

## Day 8 · Health AI

The guide lists two healthcare sessions without separate readings. For preparation, revisit the [Day 7 benchmarking readings](#day-7--hallucination-and-benchmarks). What happens to a model’s error rate when the available images, equipment or patient population change?

## Day 9 · 3D vision

Begin with the [computer vision notes](day-01/02-computer-vision.md). How can a model learn about images without a human labeling every example?

1. Compare reconstructing hidden image patches, learning from multiple views and pairing images with text. [Masked autoencoders](https://arxiv.org/abs/2111.06377) · [DINO](https://arxiv.org/abs/2104.14294) · [CLIP](https://proceedings.mlr.press/v139/radford21a.html)
2. Compare the inputs and outputs of two 3D vision systems. Which one predicts camera information, and what does each recover about the scene? [DUSt3R](https://arxiv.org/abs/2312.14132) · [VGGT](https://arxiv.org/abs/2503.11651)

## Day 10 · Energy and quantum memory

**Sustainable NLP.** Which quantities would you need to compare the cost of training two models? How would the comparison change if you measured the cost of answering a single request? [Energy and Policy Considerations for Deep Learning in NLP](https://arxiv.org/abs/1906.02243) · [Energy ratings for chatbots](https://www.nature.com/articles/d41586-024-02680-3)

**Quantum-native ML.** Start with the lecture if quantum dynamics is new. Look for what it means for a system to retain information about its initial state. [Ivan Khaymovich’s lecture](https://www.youtube.com/watch?v=jmMGuMexqdQ) · [Many-body localization, thermalization, and entanglement](https://arxiv.org/abs/1804.11065)

[Back to the timetable](schedule.md)
