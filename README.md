# Math for LLMs: MIT OpenCourseWare study kit

This folder holds the official lecture notes and slides for the 8 MIT OpenCourseWare math courses listed on the
[Free resources page](https://kdellis135.github.io/llm_deep_dive/math-in-depth/reference/resources/#mit-opencourseware),
plus 3 MIT courses on **machine learning, deep learning and LLMs** that come after the math (folders `09`–`11`),
in the order you should learn them. The end goal is to fully understand how ML, deep learning and LLMs work.

> **On GitHub:** the PDFs themselves are not stored in this repo. Every file link in the course READMEs and in
> [PROGRESS.md](PROGRESS.md) points to the original online copy on MIT OpenCourseWare or the course's own site.
Each course folder has a `README.md` with:

- links to the course's YouTube video series
- every note and slide PDF, sorted in course order and grouped by unit
- the matching lecture video next to each session, where OCW provides one

> **Rule of thumb for every session:** watch the lecture first, then read its notes, then do problems.
> Don't move on until you can explain the main idea without looking.

---

## ⭐ The order (read this first)

| # | Folder | Course | Site phase | Videos |
|---|--------|--------|-----------|--------|
| 1 | [01_mit-6.042j_math-for-cs](01_mit-6.042j_math-for-cs/) | **6.042J** Math for Computer Science, *Unit 1 only at first* | 1 Foundations | [playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP60UlabZBeeqOuoLuj_KNphQ) |
| 2 | [02_mit-18.01sc_single-variable-calculus](02_mit-18.01sc_single-variable-calculus/) | **18.01SC** Single Variable Calculus | 2 Calculus | [playlist](https://www.youtube.com/playlist?list=PL590CCC2BC5AF3BC1) |
| 3 | [03_mit-18.06sc_linear-algebra](03_mit-18.06sc_linear-algebra/) | **18.06SC** Linear Algebra (Strang) | 3 Linear Algebra | [playlist](https://www.youtube.com/playlist?list=PLE7DDD91010BC51F8) |
| 4 | [07_mit-18.065_matrix-methods-ml](07_mit-18.065_matrix-methods-ml/) | **18.065** Matrix Methods, *lectures 1–9 only for now* | 3 (SVD, PCA) | [playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP63oMNUHXqIUcrkS2PivhN3k) |
| 5 | [04_mit-18.02sc_multivariable-calculus](04_mit-18.02sc_multivariable-calculus/) | **18.02SC** Multivariable Calculus | 4 Multivariable | [playlist](https://www.youtube.com/playlist?list=PL4C4C8A7D06566F38) |
| 6 | [05_mit-18.05_probability-and-statistics](05_mit-18.05_probability-and-statistics/) | **18.05** Probability and Statistics, *probability half* | 5 Probability | none on OCW (see below) |
| 7 | [06_mit-6.041sc_probabilistic-systems](06_mit-6.041sc_probabilistic-systems/) | **6.041SC** Probabilistic Systems (Tsitsiklis) | 5 Probability, deeper | [playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP61MdtwGTqZA0MreSaDybji8) |
| 8 | [05_mit-18.05_probability-and-statistics](05_mit-18.05_probability-and-statistics/) | **18.05**, *statistics half* + 6.041SC L21–25 | 6 Statistics | — |
| 9 | [07_mit-18.065_matrix-methods-ml](07_mit-18.065_matrix-methods-ml/) | **18.065**, *lectures 10–36* | 7 Optimization | (same playlist) |
| 10 | *(no MIT course in the list)* | MacKay, *Information Theory, Inference, and Learning Algorithms* | 8 Information Theory | — |
| | | **🤖 The ML / deep learning / LLM track starts here** (see below) | | |
| 11 | [09_mit-6.036_intro-machine-learning](09_mit-6.036_intro-machine-learning/) | **6.036** Introduction to Machine Learning (Broderick) | 11 Machine Learning | [playlist](https://www.youtube.com/playlist?list=PLxC_ffO4q_rW0bqQB80_vcQB09HOA3ClV) |
| 12 | [10_mit-15.773_hands-on-deep-learning](10_mit-15.773_hands-on-deep-learning/) | **15.773** Hands-On Deep Learning: CNNs, transformers, LLMs, RAG, fine-tuning | 12 Deep Learning in practice | [playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP60YyhMjYmXuVmX562QcClSp) |
| 13 | [11_mit-6.7960_deep-learning](11_mit-6.7960_deep-learning/) | **6.7960** Deep Learning (graduate): transformers, scaling laws, language models | 13 Deep Learning in depth | [playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP63URZnh5iqBzDTDYPUTQT-8) |
| | | *Optional, alongside or after the ML track:* | | |
| 14 | [01_mit-6.042j_math-for-cs](01_mit-6.042j_math-for-cs/) | **6.042J**, *Units 2–3* | 9 Discrete Math | (same playlist) |
| 15 | [08_mit-18.03sc_differential-equations](08_mit-18.03sc_differential-equations/) | **18.03SC** Differential Equations | 10 Signals & Dynamics | [playlist](https://www.youtube.com/playlist?list=PL64BDFBDA2AF24F7E) |

Folders `01`–`08` are numbered by when you **start** each course. 6.042J and 18.065 are split: you come back to them later.
Folders `09`–`11` are the ML track, in order. Stages 9 and 10 (discrete math, differential equations) are not needed
to start it, so they moved to the end. Do them alongside the ML track or after it.

---

## 🤖 When can I start the ML / deep learning / LLM courses?

**Start the ML track after Stage 8, at about week 50 (month 12).** By then you have every piece of math the three courses use:

| ML course | Math it needs | Stage that covers it |
|-----------|---------------|----------------------|
| 6.036 Intro to ML | vectors and matrices, dot products, projections | 3 |
| | gradients and the chain rule (for gradient descent and backprop) | 4 |
| | probability, likelihood, MLE | 5–6 |
| 15.773 Hands-On DL | 6.036-level ML and Python. Light on math. | 11 |
| 6.7960 Deep Learning | eigenvalues, SVD, norms | 3 |
| | optimization: gradient descent, momentum, SGD, convexity | 7 |
| | entropy, cross-entropy, KL divergence (the loss of every language model, and generative models) | 8 |

- **Earliest possible start:** after Stage 6 (week 41), take 6.036 *alongside* Stage 7. 6.036 teaches gradient descent
  itself, so you don't need 18.065 first. But **don't start 6.7960 before finishing Stages 7 and 8.**
- **Not needed first:** Stage 9 (discrete math) and Stage 10 (differential equations). ODEs do help with diffusion models
  and with 6.7960's generative-model lectures (L14–L16), so do Stage 10 before or alongside 6.7960 if you can.
- **You also need Python.** 6.036 uses NumPy, 15.773 uses Keras/TensorFlow, and 6.7960 uses PyTorch. If you can't
  program yet, learn Python during the math stages, for example with
  [MIT 6.0001 Introduction to CS and Programming in Python](https://www.youtube.com/playlist?list=PLUl4u3cNGP63WbdFxL8giv4yhgdMGaZNA)
  at 1–2 hours a week.

**Why this order: 6.036 → 15.773 → 6.7960.** 6.036 lays the ML foundations: models, loss, gradient descent,
overfitting, neural nets. 15.773 makes deep learning concrete: you build CNNs, transformers and LLM apps (RAG,
LoRA fine-tuning) with real code. 6.7960 then explains *why* it all works: approximation, generalization,
transformers, scaling laws, language models. After that you are ready for the LLM-specific courses in
[Stage 14](#stage-14-beyond-mit-build-an-llm-yourself).

**The short path to LLMs.** Do stages 1 → 2 → 3 → 4 (Units 1–2) → 5 → 6 → 7 → 8, then 11 → 12 → 13. Skip stages 9–10.
That is about **17 months** at the pace below (50 weeks of math + 25 weeks of ML).

---

## 📅 The plan

The weeks assume **8–10 hours a week**: about 3 sessions of 2–3 hours. At 15+ hours a week, halve them.
The math (stages 1–8) takes about **12 months**, and the ML track (stages 11–13) about **6 more**.
The optional stages 9–10 add about 3 months if you do them after the ML track instead of alongside it.

### Stage 1: Foundations, proofs and logic (Weeks 1–3)
**6.042J Unit 1: Proofs**, `session_readings/S01`–`S11` + `lecture_slides/S01`–`S11`
- Propositions, proof methods, well-ordering, logic, sets and functions, induction, recursive data, infinite sets.
- Watch the matching short videos in the 6.042J playlist. Skip state machines (S09) if you're short on time.
- ✅ Done when you can write a clean induction proof and a proof by contradiction without notes.

### Stage 2: Single-variable calculus (Weeks 4–11)
**18.01SC**, all of `lecture_notes/` (sessions 1–101)
- Unit 1 Differentiation → Unit 2 Applications (approximations, optimization, Newton's method)
  → Unit 3 Definite integral → Unit 4 Techniques of integration → Unit 5 Series and Taylor expansions.
- Unit 4 is the least important for ML. Learn substitution and integration by parts, and skim the rest.
- **Unit 5 (Taylor series) is essential.** Second-order Taylor expansions come back in optimization.
- Pair it with 3Blue1Brown's *Essence of Calculus*.

### Stage 3: Linear algebra (Weeks 12–22). This is the most important stage.
**18.06SC**, `lecture_notes/U1_01` → `U3_*` (35 lectures), then **18.065 lectures 1–9**
- Unit 1: Ax = b and the four subspaces. Unit 2: least squares, determinants, eigenvalues.
  Unit 3: positive definite matrices, SVD, linear transformations.
- Then 18.065 L01–L09 (watch the videos and use `lecture_transcripts/` plus `readings/ZoomNotes`):
  column space, factorizations, eigenvalues, positive definiteness, **SVD, Eckart–Young (low rank), norms, least squares.**
- Pair it with 3Blue1Brown's *Essence of Linear Algebra*.
- ✅ Done when you can explain the SVD geometrically and say why PCA = the SVD of centered data.

### Stage 4: Multivariable calculus (Weeks 23–28)
**18.02SC**, `lecture_notes/` + video clips listed in its README
- **Unit 1 Vectors and matrices** and **Unit 2 Partial derivatives** (gradient, chain rule, Lagrange multipliers, least squares) are the core.
- Unit 3 (double and line integrals): do double integrals and change of variables. Line integrals are optional.
- Unit 4 (triple and surface integrals, Stokes): optional for ML.
- Then watch **18.065 L15–L16** (derivatives of matrices) as a bridge to matrix calculus and backprop.

### Stage 5: Probability (Weeks 29–36)
1. **6.042J S25–S27** (counting rules, pigeonhole): 1 week.
2. **18.05 classes 1–8**: read `readings/R01…R07` first, then `slides/C01…C08`. This is the gentle, readable pass.
3. **6.041SC L01–L20**: the deeper pass with Tsitsiklis. Conditioning, random variables, derived distributions,
   iterated expectations, Bernoulli/Poisson processes, Markov chains, **law of large numbers and CLT (L19–L20)**.
   If you're short on time, do L01–L12 and L19–L20, and skip L13–L18.
- Since 18.05 has no videos, use the 6.041SC lectures or [RES.6-012](https://www.youtube.com/playlist?list=PLUl4u3cNGP60hI9ATjSFgLZpbNJ7myAg6) for video.

### Stage 6: Statistics (Weeks 37–41)
- **18.05 classes 10–26**: MLE, Bayesian updating, conjugate priors, NHST, confidence intervals, bootstrap, linear regression.
- **6.041SC L21–L25**: Bayesian and classical inference, from a second angle.
- ✅ Done when you can derive the MLE for a Gaussian and explain MAP as MLE plus a prior.

### Stage 7: Optimization and the math of deep learning (Weeks 42–47)
**18.065 lectures 10–36**
- L10–L14: solving Ax = b in practice, randomized methods, low-rank updates.
- **L19–L25: saddle points, convexity, gradient descent, momentum, LP and duality, SGD.**
- **L26–L27, L32–L33: neural net structure, backpropagation, CNNs, the learning function.**
- L30–L31, L34–L36: circulants and Fourier, distance matrices, graph clustering.
- Pair it with Boyd & Vandenberghe's *Convex Optimization* (free) for constraints and KKT.

### Stage 8: Information theory (Weeks 48–50)
- No MIT course in the list covers this. Use **MacKay**, *Information Theory, Inference, and Learning Algorithms*
  (free at inference.org.uk/itila), chapters 1–2 and 4–6: entropy, KL divergence, coding.
- ✅ Done when you can explain why minimizing cross-entropy loss = maximizing likelihood = minimizing KL divergence.
  That one idea is how every LLM is trained.

**🤖 You're ready for the ML track now.** Go to Stage 11. Do stages 9–10 alongside it or afterwards.

### Stage 11: Machine learning foundations (Weeks 51–58)
**6.036** ([folder](09_mit-6.036_intro-machine-learning/)): watch lecture N, read its slides in `slides/LN_*`, then read the matching
chapter of `lecture_notes/6.390_lecture_notes_spring2025.pdf` (the folder README maps each lecture to its chapter).
- L1–L5: the ML setup, linear classifiers, features, logistic regression, regression with **gradient descent**.
- **L6, L8, L11: neural networks, backprop, CNNs, RNNs.** These are the core for everything that follows.
- L9–L10 (MDPs, reinforcement learning) are the background for RLHF. L12–L13: trees, clustering.
- Then read the notes' **Transformers** and **Autoencoders** chapters (not in the 2020 lectures).
- Do the free exercises and labs on the [Open Learning Library](https://openlearninglibrary.mit.edu/) version of 6.036.
- Pair it with 3Blue1Brown's [*Neural networks*](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
  series (its last chapters animate transformers and attention).
- ✅ Done when you can write logistic regression and a 2-layer net with backprop in NumPy, from scratch.

### Stage 12: Deep learning in practice: transformers and LLMs (Weeks 59–63)
**15.773** ([folder](10_mit-15.773_hands-on-deep-learning/)): 11 lectures, hands-on with Keras/TensorFlow and Hugging Face.
- L01–L04: training deep nets, CNNs, transfer learning.
- **L05–L08: text vectorization, embeddings, transformers, self-supervised learning.**
- **L09–L10.5: LLMs, retrieval-augmented generation (RAG), parameter-efficient fine-tuning (LoRA).** L11: diffusion models.
- Run every Colab notebook from the course page. This course is about building, not proofs.
- ✅ Done when you can fine-tune a small pretrained transformer on your own data and explain what attention computes.

### Stage 13: Deep learning in depth (Weeks 64–75)
**6.7960** ([folder](11_mit-6.7960_deep-learning/)): MIT's graduate deep learning course, 23 lectures. Read
`readings/math_notation.pdf` first, and watch the PyTorch tutorial if you're new to PyTorch.
- L01–L03, L06–L07: training, approximation theory, generalization, how hyperparameters should scale with model size.
- **L08 Transformers, L10 memory and sequence models.** L04–L05: CNNs and graph neural nets.
- L11–L13: representation learning (contrastive learning, what embeddings capture).
- L14–L16: generative models (VAEs, GANs, diffusion). Stage 10's ODEs help here.
- **L18–L21: transfer learning, scaling laws, language models.** L23–L24: metrized deep learning, inference methods.
- Do the 5 problem sets from the course page. They use PyTorch.
- ✅ Done when you can explain scaling laws, and why transformers replaced RNNs for language.

### Stage 14: Beyond MIT: build an LLM yourself
MIT OCW has no dedicated LLM course yet, so finish with these free ones (videos only, no notes downloaded here):
1. **Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)**:
   build backprop, then a character model, then a GPT, then a tokenizer, all from scratch in Python. Start right after Stage 12.
2. **Stanford CS224N, [*NLP with Deep Learning* (Spring 2024)](https://www.youtube.com/playlist?list=PLoROMvodv4rOaMFbaqxPDoLWjDaRAdP9D)**:
   word vectors to transformers, pretraining, RLHF. Optional if you've done 15.773 and 6.7960.
3. **Stanford CS336, [*Language Modeling from Scratch* (Spring 2026)](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV)**:
   tokenization, architecture, GPU kernels, parallelism, scaling laws, data, alignment. You build and train a whole LLM. This is the capstone.

### Stage 9 (optional): Discrete math and algorithms (4 weeks)
**6.042J Units 2–3**, `session_readings/S12`–`S24` + `lecture_slides/S12`–`S20`
- Number theory (S12–S15, through RSA), digraphs and partial orders (S16–S18), simple graphs (S19–S22),
  sums and **asymptotics / Big-O (S23–S24)**.
- Optional: S28–S35 (6.042J's probability unit) is good extra practice that overlaps with stage 5.

### Stage 10 (optional): Differential equations and signals (8 weeks)
**18.03SC**, `lecture_notes/S00` → `S35`
- Unit I first-order ODEs → Unit II second-order (oscillators, resonance)
  → **Unit III Fourier series and Laplace transform** → Unit IV first-order systems (matrix exponentials, phase portraits).
- Unit IV uses the eigenvalues from stage 3, and gradient flow and the dynamics of training are ODEs.

---

## How the notes are organized

| Course | What OCW officially publishes as notes | Folder(s) |
|--------|----------------------------------------|-----------|
| 6.042J | Per-session textbook readings + full textbook (OCW); 55 lecture slide decks by Prof. Meyer (from the MIT class website, not OCW) | `session_readings/`, `lecture_slides/`, `textbook/` |
| 18.01SC | 272 session notes (several per session) | `lecture_notes/` |
| 18.06SC | 35 lecture summaries + ZoomNotes | `lecture_notes/`, `extra/` |
| 18.02SC | 34 session lecture notes | `lecture_notes/` |
| 18.05 | 38 readings (main notes) + 26 class slide decks | `readings/`, `slides/` |
| 6.041SC | 25 lecture slide decks | `lecture_notes/` |
| 18.065 | No notes exist (it uses Strang's book): ZoomNotes + 34 official lecture transcripts | `readings/`, `lecture_transcripts/` |
| 18.03SC | 213 session notes (intro → text → applications per session) | `lecture_notes/` |
| 6.036 | Nothing downloadable on OCW: the official 6.390 notes book (from introml.mit.edu) + 12 lecture slide decks (from the instructor's site) | `lecture_notes/`, `slides/` |
| 15.773 | 14 lecture slide decks + a convolution spreadsheet | `lecture_notes/` |
| 6.7960 | 23 lecture slide decks + math notation sheet | `lecture_notes/`, `readings/` |

Apart from the 6.042J slides and the 6.036 files, all files are official MIT OCW material (CC BY-NC-SA 4.0). They come from each course's full download on
ocw.mit.edu. The 6.036 notes and slides are © MIT and the instructor, for personal study only. Problem sets and exams are not included. Get them from each
course page linked in its README.
