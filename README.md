# Diffusion Formula Deck

**Every diffusion formula, seen, coded and trained.** An interactive slide deck that walks through every
numbered formula of *The Principles of Diffusion Models* (Lai, Song, Kim, Mitsufuji & Ermon) and turns each
one into a picture, a step-by-step derivation, tested PyTorch, and finally image models you can train yourself.

<!-- After you turn on GitHub Pages, put your site's address here: -->
**▶ Open the deck:** `https://<your-user>.github.io/<this-repo>/`  ·  **📖 The book:** [arXiv 2510.21890](https://arxiv.org/abs/2510.21890)  ·  **⬇ The code:** [downloads/diffusion-deck-code.zip](downloads/diffusion-deck-code.zip)

![The cover of the deck](readme/cover.png)

## At a glance

| | |
|---|---|
| **1,230 slides** | Chapters 1–11 and Appendices A–D, in the book's order |
| **72 formula groups** | every numbered formula, from the ELBO to MeanFlow |
| **206 visual slides** | each formula drawn term by term, with a labelled brace under every term |
| **206 "By hand" slides** | Every formula with small numbers, next to PyTorch that prints the same result |
| **17 "Try it" slides** | Every chapter: sliders that move the formula and its charts |
| **Search and glossary** | press `/` to find a slide, a symbol or a word |
| **131 chain slides** | the derivations, one line at a time, with the move that gets you there |
| **195 PyTorch slides** | the formula as code; colours link each term to its lines |
| **70 full-program · 72 run slides** | complete scripts and their real output: numbers that check the math, plots |
| **30 "Train on images" slides** | 29 models trained on CIFAR-10, with the real samples they produced |
| **11 chapter summaries** | one page per chapter that ties its formulas together |

Everything is plain HTML and SVG: no server, no build step to view it. Slides load as you reach them,
so the deck opens fast even at 1,000+ slides.

## How each formula is taught

Every formula follows the same sequence, so you always know where you are. Here is the DDPM reverse
step (Eqs. 2.21–2.24) as an example:

![One formula, six slides](readme/sequence.png)

| Slide | What it gives you |
|---|---|
| **Why it matters** | The problem diffusion models had before this formula, what it fixes, and an everyday analogy |
| **Visual** | The formula with a labelled brace under each term, side panels and the key intuition |
| **By hand** | Small numbers put into the formula, line by line, with a question to try yourself |
| **Try it** | Sliders that move the formula, calculated live in the browser |
| **In pictures** | What the formula does to real images: noising, sampling, reconstructions |
| **Chain** | The book's derivation, every line shown, each step explained |
| **PyTorch** | The same formula as runnable code, colour-matched term by term to the math |
| **Full program** | A complete script the formula lives in; click a card to jump to its lines |
| **Run it** | The real output of that code: numbers that check the math, plots of the result |
| **Train on images** | For the formulas that define a real model: train it on CIFAR-10 or your own photos |

![A visual slide](readme/visual.png)

### One colour code, everywhere

The colour of a term tells you its role, on every slide and in every code panel:

| Colour role | Examples | Meaning |
|---|---|---|
| **Output** | ELBO, KL | what the formula defines: a loss, a bound, a divergence |
| **Average** | 𝔼 over data | expectations, sums, integrals over data or noise |
| **Learned network** | ε_φ, q_θ | anything learned: networks and their parameters |
| **Target** | p_data, ε | ground truth: real data, the true noise, true posteriors |
| **Schedule / time** | α, ᾱ, β | the noise schedule and time |
| **Input / sample** | x_i, z | inputs, samples and noise draws |
| **Operator** | log, ∇, ‖·‖² | operators, and the KL as a penalty term |

### Not every formula is a generator

Each section carries a label saying what kind of formula it is, so you can tell a whole model from a
loss, a sampler or a piece of math:

![The kinds of formula](readme/types.png)

**Model family** · **Training objective** · **Noise process** · **Sampler** · **Parameterization** ·
**Guidance & control** · **Distillation** · **Few-step generator** · **Transport** ·
**Divergence & likelihood** · **Core idea** · **Failure mode** · **Math tool** · **Proof**

## What the deck covers

**Part A · Introduction to Deep Generative Modeling**
1. Deep Generative Modeling: EBMs, autoregressive models, normalizing flows, GANs, divergences

**Part B · Origins and Foundations of Diffusion Models**

2. Variational Perspective: from VAEs to DDPMs
3. Score-Based Perspective: from EBMs to NCSN
4. Diffusion Models Today: the Score SDE framework
5. Flow-Based Perspective: from normalizing flows to flow matching
6. A Unified and Systematic Lens on Diffusion Models
7. Diffusion Models and Optimal Transport (Schrödinger bridges)

**Part C · Sampling of Diffusion Models**

8. Guidance and Controllable Generation: classifier-free guidance, DPS, preference tuning
9. Sophisticated Solvers for Fast Sampling: DDIM, DPM-Solver(++), DEIS, DPM-Solver-v3, ParaDiGMS

**Part D · Toward Learning Fast Diffusion-Based Generators**

10. Distillation-Based Methods: knowledge, score and progressive distillation
11. Learning Fast Generators from Scratch: consistency models, sCM, CTM, MeanFlow

**Appendices**

- A · Differential equations · B · Change of variables to Fokker–Planck · C · Itô calculus and Girsanov ·
  D · EDM and the book's proofs

## Train real image models

The **difflab** package behind the "Train on images" slides is one shared trainer with 29 recipes, one
per model family in the book. Every recipe trains on 2-D points, CIFAR-10, or a folder of your own photos,
and saves sample images as it goes.

![The difflab slide](readme/difflab.png)

Each "Train on images" slide shows the recipe's key code, the commands to run it, and the real result
of a short CIFAR-10 run on a laptop (Apple M2 Max, 1–30 minutes each):

![A train slide](readme/train.png)

Some of those short-run results, 64 samples each:

![CIFAR-10 samples from 12 recipes](readme/results.jpg)

| Family | Recipes |
|---|---|
| Early generative models | energy-based model, PixelCNN, RealNVP, GAN, VAE, hierarchical VAE |
| Diffusion | DDPM, NCSN, score SDE, variational diffusion, the unified recipe, EDM |
| Flows and transport | continuous normalizing flow, flow matching, rectified flow, OT flow matching, Schrödinger bridges |
| Control | classifier-free guidance, DPS (inverse problems), Diffusion-DPO (preferences) |
| Fast generators | knowledge, score (VSD/DMD) and progressive distillation; consistency distillation and training; sCM; CTM; MeanFlow |

The sampler slide also runs every Chapter 9 solver on one trained model and compares their error at
5, 10 and 20 steps.

## Get the code

Press **Download all the code (.zip)** in the deck, on the difflab slide or in the sidebar, or take
[`downloads/diffusion-deck-code.zip`](downloads/diffusion-deck-code.zip). Inside:

- `ch01/` … `ch11/`, `appA/` … `appD/`: one self-contained file per formula, the code on the slides
- `full/`: the full programs
- `difflab/`: the training package; `difflab_queue.py` re-creates the deck's CIFAR-10 runs
- `README.md` and `requirements.txt` (PyTorch, NumPy, Pillow, PyYAML)

```bash
pip install -r requirements.txt
python ch02/F2_28_ddpm.py                                             # one formula
python -m difflab train edm --preset quick32 --data cifar.tar.gz     # a short CIFAR-10 run
python -m difflab train edm --preset folder128 --data ~/photos       # your own photos
```

Every code slide also has **Copy runnable file** and **Download .py** buttons.

## Using the deck

- **← →**, swipe, or two-finger swipe to move; **m** opens the chapter menu; **f** is full screen
- The sidebar lists every chapter and formula, with its kind-of-formula labels
- Hover any line, dot or curve on a chart for a plain-English explanation; click to pin it in the
  reading panel beside the slide, so you can read and look at the chart at once
- Chain slides show every step at once, each with its own explanation

## Put it on GitHub Pages

This folder is the whole site: `index.html` is the deck.

1. Make a new GitHub repository and copy everything in this folder into it (including the hidden
   `.nojekyll` file), then commit and push.
2. On GitHub: **Settings → Pages → Source: Deploy from a branch → `main`, `/ (root)` → Save**.
3. After a minute the deck is live at `https://<your-user>.github.io/<repo>/`. Put that address at the
   top of this README.

To look at it on your own machine:

```bash
python -m http.server 8000      # then open http://localhost:8000
```

(Opening `index.html` straight from disk does not work: browsers only load the slides on demand over http.)

## Credits

- The book: Chieh-Hsin Lai, Yang Song, Dongjun Kim, Yuki Mitsufuji and Stefano Ermon,
  *The Principles of Diffusion Models*, [arXiv:2510.21890](https://arxiv.org/abs/2510.21890). Formula
  numbers follow the book. The deck quotes it only briefly; the explanations, pictures and code are our own.
- This is an independent study companion, not affiliated with the authors.
- Fonts: [Inter](https://github.com/rsms/inter) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono),
  both under the SIL Open Font License (included in `fonts/`).
