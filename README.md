# ANAIS 2026 study notes

[7th Annual Nepal AI School](https://www.anais.naamii.org.np/) · December 28, 2026 – January 7, 2027 · Bhaktapur, Nepal

[Full timetable](schedule.md) · [Lecturers’ pre-reads by day](pre-reads.md) · [Day 3 transcript](day-03/transcript.md) · [Day 3 exercises](day-03/practice.md)

## Start here

**New to machine learning?** Start with the [motorbike fare example](day-01/01-machine-learning.md). Try predicting one fare by hand, then check how far off you were. That gives you a concrete way to understand a prediction, a loss and a weight update.

Choose a question to follow through the school. Each path starts with a familiar example and builds toward a harder problem.

| What do you want to learn? | Read in this order |
| --- | --- |
| How does a computer recognize a handwritten letter? | [Pixels and filters](day-01/02-computer-vision.md) → [Crooked Scanner lab](day-02/lab-crooked-scanner.md) → [What should change when the image moves?](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) |
| Why can a chatbot give a confident wrong answer? | [How text is generated](day-01/03-generative-ai.md) → [How feedback shapes answers](day-02/02-alignment.md) → [How to test an explanation](day-02/03-interpretability.md) |
| How does a model learn from a molecule? | [Rows, columns and other axes](day-02/01-tensors.md) → [Sets and graphs](day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs) → [Reorder a graph by hand](day-03/practice.md#4-reorder-the-graph) |
| How can a model generate a new image? | [Generative models](day-01/03-generative-ai.md) → [Autoencoder lab](day-02/lab-autoencoders.md) → [World model readings](pre-reads.md#day-5--reinforcement-learning-and-world-models) |

**How to study a session.** Read the example, cover the result and try to predict it. If you get stuck, follow the slide reference or the matching section of the transcript. For Day 3, the [practice page](day-03/practice.md) has six questions with expandable solutions. The [reading guide](pre-reads.md) gives you a question to keep in mind as you read each topic.

## Session notes

Days 1 and 2 use the shared materials because I missed those recordings. Day 3 includes an edited transcript for 08:30–10:00 and slide-based notes for 10:30–12:30. The afternoon page has study prompts. Slide references count from the first PDF page.

## Day 1 · December 28

- [Introduction to machine learning](day-01/01-machine-learning.md) — Sushant Gautam. Predict a Kathmandu motorbike fare and measure uncertainty.
- [Deep learning for computer vision](day-01/02-computer-vision.md) — Anirban Ray. Follow a pixel through a convolutional network.
- [Generative AI and governance](day-01/03-generative-ai.md) — Dr. Jie-Huang Zhang. Connect training objectives to risks and safeguards.

## Day 2 · December 29

- [Tensor computing for machine learning](day-02/01-tensors.md) — Prof. Yipeng Liu. Choose a decomposition for data with several axes.
- [LLM alignment and safety](day-02/02-alignment.md) — Prof. Ashutosh Modi. Trace how preferences become a training signal.
- [LLM interpretability](day-02/03-interpretability.md) — Mar Gonzàlez I Català. Test explanations by intervening in a model.
- [The Crooked Scanner](day-02/lab-crooked-scanner.md) — Recognize Devanagari characters despite rotation and damage.
- [Autoencoders and VAEs](day-02/lab-autoencoders.md) — Compare reconstruction, sampling and classification on the same images.

## Day 3 · December 30

- [Geometric deep learning](day-03/01-geometric-deep-learning.md) — Michael Bronstein, 08:30–12:30. Symmetry, sets, graphs, grids and diffusion.
  - [Session 1 edited transcript](day-03/transcript.md) · [Six exercises with solutions](day-03/practice.md) · [Reading by lecture block](pre-reads.md#day-3--geometric-deep-learning)
- [Diffusion Geometry and GDL lab](day-03/afternoon.md) — Iolo Jones, 14:00–15:30. Lab, 16:00–18:00. Schedule and study questions pending session notes.

## Adding session notes

Use the [timetable](schedule.md) to match a transcript to its date and session start time. Record the portion covered and add the discussion to the relevant note. Include timestamps where available and mark unclear passages. Keep the study examples and exercises labeled so readers can tell which material comes from the lecture.

The local `transcripts/` folder is ignored by Git. Published reading transcripts sit alongside the session notes. Source paths refer to the shared `ANAIS_2026_shared-with-participants` folder. The lecture guide is in `Prereads/[ANAIS 2026] Lecture Details and Pre-reads.docx`.
