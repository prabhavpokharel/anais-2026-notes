# ANAIS 2026 course files

[Study notes](README.md) · [Speakers](speakers.md) · [Timetable](schedule.md) · [Pre-reads](pre-reads.md)

The course files come from the participant folder and the slides and notebooks shared during the school. The filenames here follow the session order. Open a session’s notes for worked examples and page references.

## Lecture slides

| Session | Lecturer | Course file | Study notes |
| --- | --- | --- | --- |
| Day 1 · 08:30 | Sushant Gautam | [From Math to Machine Learning](day-01/slides/01-machine-learning.pdf) · 48 pages | [Fares and predictions](day-01/01-machine-learning.md) |
| Day 1 · 10:30 | Anirban Ray | [Deep Learning for Computer Vision](day-01/slides/02-computer-vision.pdf) · 200 pages | [Pixels and filters](day-01/02-computer-vision.md) |
| Day 1 · 14:00 | Jie-Huang Zhang | [Generative AI](day-01/slides/03-generative-ai.pdf) · 31 pages | [Generation and governance](day-01/03-generative-ai.md) |
| Day 2 · 08:30 | Yipeng Liu | [Tensor Computing for Machine Learning](day-02/slides/01-tensors.pdf) · 125 pages | [Tensor operations](day-02/01-tensors.md) |
| Day 2 · 10:30 | Ashutosh Modi | [LLM Alignment](day-02/slides/02-alignment.pdf) · 324 pages | [Learning from preferences](day-02/02-alignment.md) |
| Day 2 · 14:00 | Mar Gonzàlez I Català | [Interpretability of LLMs](day-02/slides/03-interpretability.zip) · ZIP | [How to open the deck](day-02/03-interpretability.md) |
| Day 3 · 08:30 and 10:30 | Michael Bronstein | [Geometric Deep Learning](day-03/slides/01-geometric-deep-learning.pdf) · 323 pages | [Symmetry, graphs and diffusion](day-03/01-geometric-deep-learning.md) |
| Day 3 · 14:00 | Iolo Jones | [Diffusion geometry: finding and using the structure of data](day-03/slides/03-diffusion-geometry.pdf) · 118 pages | [Diffusion geometry notes](day-03/afternoon.md) |
| Day 4 · 08:30 | İsmail İlkan Ceylan | [Graph Foundation Models through the Lens of Symmetries](day-04/slides/01-graph-foundation-models.pdf) · 85 pages | [Graph symmetries and transfer](day-04/01-graph-foundation-models.md) |
| Day 4 · 10:30 | Louis Tichelman | [Graph Foundation Models through the Lens of Priors](day-04/slides/02-graph-foundation-models-priors.pptx) · 84 slides | [Priors and in-context learning](day-04/02-graph-foundation-models-priors.md) |
| Day 4 · 12:00 | Kacper Wyrwal | [Discrete Methods for Graph Generation](day-04/slides/03-discrete-graph-generation.pdf) · 35 pages | [Building valid graphs](day-04/03-discrete-graph-generation.md) |
| Day 4 · 14:00 | Alexander Tong | [Generative Modeling](day-04/slides/04-generative-modeling.pdf) · 100 pages | [Density, sampling and flow matching](day-04/04-generative-modeling.md) |
| Day 5 · January 2 · 08:30 | Manoj Shakya | [Foundations of Reinforcement Learning](day-05/slides/01-reinforcement-learning.pdf) · 62 pages | [Grid world and Q-learning](day-05/01-reinforcement-learning.md) |

If GitHub skips a large PDF preview, use **Download raw file** on the file page. The [Day 3 morning deck](https://raw.githubusercontent.com/prabhavpokharel/anais-2026-notes/main/day-03/slides/01-geometric-deep-learning.pdf) is about 64 MB. For the [interpretability archive](https://raw.githubusercontent.com/prabhavpokharel/anais-2026-notes/main/day-02/slides/03-interpretability.zip), extract the ZIP and open the included `index.html` in Chrome or Edge.

## Day 2 foundation lab

Both labs use 32 × 32 grayscale images of handwritten Devanagari characters. Start with the primer, then open the notebook in Colab and save a copy before editing. The setup cells download the datasets during the session.

| Lab | Guide | Slides | Student notebook |
| --- | --- | --- | --- |
| The Crooked Scanner · Aritra Ambudh Dutta | [Five exercises](day-02/lab-crooked-scanner.md) | [CNN primer](day-02/labs/crooked-scanner.pdf) | [View](day-02/labs/crooked-scanner.ipynb) · [Open in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-02/labs/crooked-scanner.ipynb) |
| Autoencoders and VAEs · Megh Jesalpura | [Reconstruction and classification](day-02/lab-autoencoders.md) | [VAE primer](day-02/labs/autoencoders.pdf) | [View](day-02/labs/autoencoders.ipynb) · [Open in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-02/labs/autoencoders.ipynb) |

## Day 3 GDL lab

[GNN tutorial notebook](day-03/labs/gnn-tutorial.ipynb) · [Lab guide and worked example](day-03/afternoon.md#16001800--gdl-lab)

Francesco Ruscio and Manuel Lecha’s tutorial includes seven core exercises and an optional diffusion exercise. Open the notebook in Colab to run the interactive diagrams. The student copy has its saved outputs cleared.

## Day 4 GDL lab

[Learning across graphs](day-04/lab-graph-foundation-models.md) · [Student notebook](day-04/labs/gfm_practical.ipynb) · [Solution with saved outputs](day-04/labs/gfm_practical_solution.ipynb)

The lab guide explains the posterior calculation, the class permutation check and the comparison of three training priors. It includes Colab links for both notebooks.

## Refined transcripts

The transcripts are edited for readability and omit background conversations. The January 2 World Models transcript uses topic headings. Day 1 and Day 2 transcripts include elapsed timestamps. The four Day 4 transcripts and the January 2 RL transcript use slide or PDF page ranges. The two morning sessions on Day 3 use the [Geometric Deep Learning deck](day-03/slides/01-geometric-deep-learning.pdf). The afternoon lecture uses the [Diffusion Geometry deck](day-03/slides/03-diffusion-geometry.pdf).

| Day and time | Topic | Transcript | Practice |
| --- | --- | --- | --- |
| Day 1 · 08:30–10:00 | [From Math to Machine Learning](day-01/01-machine-learning.md) | [Session 1](day-01/transcript.md) | [Eight exercises](day-01/practice.md) |
| Day 1 · 10:30–12:30 | [Deep Learning for Computer Vision](day-01/02-computer-vision.md) | [Session 2](day-01/session-2-transcript.md) | [Eight exercises](day-01/session-2-practice.md) |
| Day 1 · 14:00–15:30 | [Generative AI and governance](day-01/03-generative-ai.md) | [Session 3](day-01/session-3-transcript.md) | [Eight exercises](day-01/session-3-practice.md) |
| Day 2 · 08:30–10:00 | [Tensor Computing for Machine Learning](day-02/01-tensors.md) | [Session 1](day-02/transcript.md) | [Eight exercises](day-02/practice.md) |
| Day 2 · 10:30–12:30 | [LLM alignment and safety](day-02/02-alignment.md) | [Session 2](day-02/session-2-transcript.md) | [Eight exercises](day-02/session-2-practice.md) |
| Day 2 · 14:00–15:30 | [Interpretability of LLMs](day-02/03-interpretability.md) | [Session 3](day-02/session-3-transcript.md) | [Eight exercises](day-02/session-3-practice.md) |
| Day 3 · 08:30–10:00 | [Symmetry, sets and graphs](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) | [Session 1](day-03/transcript.md) | [Six exercises](day-03/practice.md) |
| Day 3 · 10:30–12:30 | [Graph comparisons, attention, diffusion and Fourier transforms](day-03/01-geometric-deep-learning.md#b--from-tokens-to-diffusion) | [Session 2](day-03/session-2-transcript.md) | [Eight exercises](day-03/session-2-practice.md) |
| Day 3 · 14:00–15:30 | [Diffusion geometry, interpolation and world models](day-03/afternoon.md) | [Session 3](day-03/session-3-transcript.md) | [Eight exercises](day-03/session-3-practice.md) |
| Day 4 · 08:30–10:00 | [Graph foundation models through the lens of symmetries](day-04/01-graph-foundation-models.md) | [Session 1](day-04/transcript.md) | [Eight exercises](day-04/practice.md) |
| Day 4 · 10:30–12:00 | [Graph foundation models through the lens of priors](day-04/02-graph-foundation-models-priors.md) | [Session 2](day-04/session-2-transcript.md) | [Eight exercises](day-04/session-2-practice.md) |
| Day 4 · 12:00–12:30 | [Discrete methods for graph generation](day-04/03-discrete-graph-generation.md) | [Session 3](day-04/session-3-transcript.md) | [Eight exercises](day-04/session-3-practice.md) |
| Day 4 · 14:00–15:30 | [Generative modeling](day-04/04-generative-modeling.md) | [Session 4](day-04/session-4-transcript.md) | [Eight exercises](day-04/session-4-practice.md) |
| Day 5 · January 2 · 08:30–10:00 | [Foundations of reinforcement learning](day-05/01-reinforcement-learning.md) | [Session 1](day-05/transcript.md) | [Eight exercises](day-05/practice.md) |
| Day 5 · January 2 · 10:30–12:30 | World Models · Loris Bazzani | [Session 2](day-05/session-2-transcript.md) | — |
