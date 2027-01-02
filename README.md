# ANAIS 2026 study notes

[7th Annual Nepal AI School](https://www.anais.naamii.org.np/) · December 28, 2026 – January 7, 2027 · Bhaktapur, Nepal

[Course files](resources.md) · [Speakers](speakers.md) · [Full timetable](schedule.md) · [Lecturers’ pre-reads by day](pre-reads.md) · [Transcripts and exercises](resources.md#refined-transcripts)

## Start here

**New to machine learning?** Start with the [motorbike fare example](day-01/01-machine-learning.md). Try predicting one fare by hand, then check how far off you were. That gives you a concrete way to understand a prediction, a loss and a weight update.

Choose a question to follow through the school. Each path starts with a familiar example and builds toward a harder problem.

| What do you want to learn? | Read in this order |
| --- | --- |
| How does a computer recognize a handwritten letter? | [Pixels and filters](day-01/02-computer-vision.md) → [Crooked Scanner lab](day-02/lab-crooked-scanner.md) → [What should change when the image moves?](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) |
| Why can a chatbot give a confident wrong answer? | [How text is generated](day-01/03-generative-ai.md) → [How feedback shapes answers](day-02/02-alignment.md) → [How to test an explanation](day-02/03-interpretability.md) |
| How does a model learn from a molecule? | [Rows, columns and other axes](day-02/01-tensors.md) → [Sets and graphs](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) → [Reorder a graph by hand](day-03/practice.md#4-reorder-the-graph) |
| How can a model generate a new image? | [Generative models](day-01/03-generative-ai.md) → [Autoencoder lab](day-02/lab-autoencoders.md) → [World model readings](pre-reads.md#day-5--reinforcement-learning-and-world-models) |

**How to study a session.** Read the example, cover the result and try to predict it. If you get stuck, follow the slide reference or the matching section of the transcript. Day 1 has 24 exercises across [machine learning](day-01/practice.md), [computer vision](day-01/session-2-practice.md) and [generative AI](day-01/session-3-practice.md). Day 2 has 24 exercises across [tensor computing](day-02/practice.md), [LLM alignment](day-02/session-2-practice.md) and [interpretability](day-02/session-3-practice.md). Day 3 has 22 exercises with expandable solutions across three sessions. Day 4 has 32 exercises on [graph symmetries](day-04/practice.md), [priors](day-04/session-2-practice.md), [graph generation](day-04/session-3-practice.md) and [generative modeling](day-04/session-4-practice.md). The [reading guide](pre-reads.md) gives you a question to keep in mind as you read each topic.

## Session notes

All 13 lectures on Days 1–4 and the first two lectures on January 2 have edited transcripts. Slide references count from the first PDF page or the opening slide of each presentation.

## Day 1 · December 28

- [Introduction to machine learning](day-01/01-machine-learning.md) · [Slides](day-01/slides/01-machine-learning.pdf) — Sushant Gautam. Predict a Kathmandu motorbike fare and measure uncertainty.
  - [Session 1 transcript with timestamps](day-01/transcript.md) · [Eight exercises with solutions](day-01/practice.md)
- [Deep learning for computer vision](day-01/02-computer-vision.md) · [Slides](day-01/slides/02-computer-vision.pdf) — Anirban Ray. Follow a pixel through a convolutional network.
  - [Session 2 transcript with timestamps](day-01/session-2-transcript.md) · [Eight exercises with solutions](day-01/session-2-practice.md)
- [Generative AI and governance](day-01/03-generative-ai.md) · [Slides](day-01/slides/03-generative-ai.pdf) — Dr. Jie-Huang Zhang. Connect training objectives to risks and safeguards.
  - [Session 3 transcript with timestamps](day-01/session-3-transcript.md) · [Eight exercises with solutions](day-01/session-3-practice.md)

## Day 2 · December 29

- [Tensor computing for machine learning](day-02/01-tensors.md) · [Slides](day-02/slides/01-tensors.pdf) — Prof. Yipeng Liu. Choose a decomposition for data with several axes.
  - [Session 1 transcript with timestamps](day-02/transcript.md) · [Eight exercises with solutions](day-02/practice.md)
- [LLM alignment and safety](day-02/02-alignment.md) · [Slides](day-02/slides/02-alignment.pdf) — Prof. Ashutosh Modi. Trace how preferences become a training signal.
  - [Session 2 transcript with timestamps](day-02/session-2-transcript.md) · [Eight exercises with solutions](day-02/session-2-practice.md)
- [LLM interpretability](day-02/03-interpretability.md) · [Slide archive](day-02/slides/03-interpretability.zip) — Mar Gonzàlez I Català. Test explanations by intervening in a model.
  - [Session 3 transcript with timestamps](day-02/session-3-transcript.md) · [Eight exercises with solutions](day-02/session-3-practice.md)
- [The Crooked Scanner](day-02/lab-crooked-scanner.md) · [Primer](day-02/labs/crooked-scanner.pdf) · [Notebook](day-02/labs/crooked-scanner.ipynb) — Recognize Devanagari characters despite rotation and damage.
- [Autoencoders and VAEs](day-02/lab-autoencoders.md) · [Primer](day-02/labs/autoencoders.pdf) · [Notebook](day-02/labs/autoencoders.ipynb) — Compare reconstruction, sampling and classification on the same images.

## Day 3 · December 30

- [Geometric deep learning](day-03/01-geometric-deep-learning.md) · [Slides](day-03/slides/01-geometric-deep-learning.pdf) — Michael Bronstein, 08:30–12:30. Symmetry, sets, graphs, grids and diffusion.
  - **08:30–10:00** · [Symmetry, sets and graphs](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) · [Session 1 transcript](day-03/transcript.md) · [Six exercises](day-03/practice.md)
  - **10:30–12:30** · [Graph comparisons, attention and diffusion](day-03/01-geometric-deep-learning.md#b--from-tokens-to-diffusion) · [Session 2 transcript](day-03/session-2-transcript.md) · [Eight exercises](day-03/session-2-practice.md)
  - [Reading by lecture block](pre-reads.md#day-3--geometric-deep-learning)
- **14:00–15:30** · [Session 3: Diffusion Geometry](day-03/afternoon.md) · [Slides](day-03/slides/03-diffusion-geometry.pdf) — Iolo Jones. Learn how random walks reveal the shape of a dataset and why a wall changes the distance to a goal.
  - [Session 3 transcript](day-03/session-3-transcript.md) · [Eight exercises](day-03/session-3-practice.md)
- **16:00–18:00** · [GDL lab guide](day-03/afternoon.md#16001800--gdl-lab) · [GNN tutorial notebook](day-03/labs/gnn-tutorial.ipynb) — Francesco Ruscio and Manuel Lecha. Test what a graph neural network can distinguish.

## Day 4 · December 31

- **08:30–10:00** · [Graph foundation models through the lens of symmetries](day-04/01-graph-foundation-models.md) · [Slides](day-04/slides/01-graph-foundation-models.pdf) — İsmail İlkan Ceylan. See how a model can handle new features, labels and relations.
  - [Session 1 transcript by slide range](day-04/transcript.md) · [Eight exercises with solutions](day-04/practice.md)
- **10:30–12:00** · [Graph foundation models through the lens of priors](day-04/02-graph-foundation-models-priors.md) · [PowerPoint](day-04/slides/02-graph-foundation-models-priors.pptx) — Louis Tichelman. Learn how a model uses visible labels to predict missing ones.
  - [Session 2 transcript by slide range](day-04/session-2-transcript.md) · [Eight exercises with solutions](day-04/session-2-practice.md)
- **12:00–12:30** · [Discrete methods for graph generation](day-04/03-discrete-graph-generation.md) · [Slides](day-04/slides/03-discrete-graph-generation.pdf) — Kacper Wyrwal. Build a tree one edge at a time and learn when to stop.
  - [Session 3 transcript by PDF page](day-04/session-3-transcript.md) · [Eight exercises with solutions](day-04/session-3-practice.md)
- **14:00–15:30** · [Generative modeling](day-04/04-generative-modeling.md) · [Slides](day-04/slides/04-generative-modeling.pdf) — Alexander Tong. Follow a sample from noise to data and see how flow matching works.
  - [Session 4 transcript by PDF page](day-04/session-4-transcript.md) · [Eight exercises with solutions](day-04/session-4-practice.md)
- **16:00–18:00** · [Graph foundation models lab guide](day-04/lab-graph-foundation-models.md) · [Student notebook](day-04/labs/gfm_practical.ipynb) · [Worked solution](day-04/labs/gfm_practical_solution.ipynb) — Train three models and compare how they handle new graphs.

## Day 5 · January 2, 2027

This is Day 6 counting the January 1 hike. The repo follows the lecture guide, which counts teaching days.

- **08:30–10:00** · [Foundations of reinforcement learning](day-05/01-reinforcement-learning.md) · [Slides](day-05/slides/01-reinforcement-learning.pdf) — Dr. Manoj Shakya. Train a robot to reach a diamond with tabular Q-learning.
  - [Session 1 transcript by slide range](day-05/transcript.md) · [Eight exercises with solutions](day-05/practice.md) · [Run the Python example](day-05/01-reinforcement-learning.md#train-the-robot-in-python)
- **10:30–12:30** · World Models — Dr. Loris Bazzani. Follow the path from matching images with captions to predicting how a robot’s actions change its surroundings.
  - [Session 2 transcript by topic](day-05/session-2-transcript.md) · [Predicting the effects of actions](day-05/session-2-transcript.md#predicting-the-effects-of-actions)

## Adding session notes

Use the [timetable](schedule.md) to match a transcript to its date and session start time. Record the portion covered. Keep the lecture and relevant questions, remove background conversations and identify uncertain passages. Include timestamps where available. Label study examples and exercises so readers can tell which material comes from the lecture.

The local `transcripts/` folder is ignored by Git. Published reading transcripts sit alongside the session notes. [Course files](resources.md) links the original decks and notebooks to the corresponding lessons. The [pre-reads](pre-reads.md) follow the participant lecture guide.
