<img src="assets/banner.jpg" alt="Vrinda — a torus of glowing filaments" width="100%">

<pre>
┌─ DEEP FIELD ─────────────────────────────────────────────────────────┐
│                                                                      │
│   V R I N D A                                                        │
│   ML research · 8 GB of RAM · no GPU · no excuses                    │
│                                                                      │
│   I strip a model until it breaks, then I write down where.          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
</pre>

<div align="right">
<img src="assets/embedding.gif" alt="a trajectory tracing a torus" width="220">
</div>

Most ML is theatre: bigger models, bigger clusters, bigger claims, no falsifier. I do the opposite. I ask how little a system can get away with — how many bytes of state, how many samples per second, how many dimensions — and I prove the floor from the data before a single weight is trained.

The question is always the same. **How much memory does intelligence actually need?**

## ▚ DOCTRINE

- **Measure, don't guess.** Every claim ships with a number, a baseline, and the condition under which it dies.
- **Kill your own results.** The caveat is part of the result. If I can't falsify it, I don't ship it.
- **Attack the state.** Compute is cheap. Memory is the bottleneck. That is where the fight is.

## ▚ SELECTED WORK

**[spectral-floor](https://github.com/vrindasaluja18/spectral-floor)** — how fast must a world model look?
An information-theoretic floor on temporal sampling rate, derived from the data's power spectrum *before any training*. A best-in-class linear predictor lands within **1.09×** of it at every stride. The spectrum is a measure on a circle and decimation is the covering map `z ↦ z^s`; miss the symmetry and the floor reads **46% low**.

**[credence](https://github.com/vrindasaluja18/credence)** — where does a POMDP agent keep its beliefs?
An agent hunts a hidden object with a noisy sensor. The Bayes-optimal memory is computed exactly, then LSTM, Transformer, RWKV, Mamba and a literal delay-embedding MLP are trained on the same stream and scored against the true posterior. The architecture is not the answer. The *kind* of memory is.

**[doom_esn](https://github.com/vrindasaluja18/doom_esn)** — how little memory does a Doom agent need?
A 48-byte 8-bit state matches a 1600-byte reservoir (**237 vs 238** return). The 1600-byte reservoir is no better than a uniform-random policy (**244**). Shrinking a working memory is nearly free — until a 1-byte codebook, where the capacity dies. The caveat matters: TakeCover rewards the current frame, so a delay line carries the whole signal.

**[luna](https://github.com/vrindasaluja18/luna)** — SLAM with no GPU and no ROS.
C++17, Eigen as the only dependency: SLAM → mapping → Morse topology → corridor planning → MPC, against a built-in simulator, in **~10 MB resident** on 8 GB and 4 cores.

**[ridge](https://github.com/vrindasaluja18/ridge)** — run a coding model on 8 GB and say *why* it works.
AVX-512 kernels and a cost model, not a wrapper. Direct SSD reads run at **0.177 GB/s**; streaming a 3 GB working set once per token is **17 s/token**. The "architect on SSD, DMA per token" design is off by **~100×**, and no engineering fixes arithmetic.

<details>
<summary><b>▚ MORE: EEG · topology · delay embedding</b></summary>

- **[eeg-preictal-esn](https://github.com/vrindasaluja18/eeg-preictal-esn)** — Takens delay embedding → echo-state network → ridge readout, on a single EEG channel. Predicting the preictal transition on a CPU.
- **[eidos](https://github.com/vrindasaluja18/eidos)** — measures the invariants of a time series (mutual information, Hankel rank, DMD, canonical correlations) and names the least-structured model class that can represent it. No training. No GPU.
- **[homeo](https://github.com/vrindasaluja18/homeo)** — persistent homology and DMD to stop a JEPA-style encoder from collapsing. Includes a short proof that VICReg's variance and covariance terms cannot tell a ring from Gaussian noise.
- **[vpden](https://github.com/vrindasaluja18/vpden)** — volume-preserving delay-embedding networks: restore the Markov property at a smaller embedding dimension than contracting GRU/LSTM/Transformer.

</details>

## ▚ OPEN SOURCE

Merged upstream — not "contributed to":

- **[thu-ml/tianshou #1316](https://github.com/thu-ml/tianshou/pull/1316)** — CQL sampled its random actions from a normal distribution and ignored the action bounds. Now uniform over the action box, pooled in log-sum-exp. **Merged.**
- **[Jittor/jittor #18033](https://github.com/Jittor/jittor/pull/18033)** — TotalCodingRate self-supervised loss (EMP-SSL). **Cherry-picked upstream as `8224841d`.**

Open patches in flight: `lerobot`, `faiss`, `candle`, `TVM`.

## ▚ ARSENAL

C++17 · Python · JAX · PyTorch · Eigen · SIMD / AVX-512 · spectral methods · delay embedding · persistent homology · reservoir computing · SLAM · MPC

## ▚ CURRENT SIGNAL

`spectral-floor` — proving the sampling floor binds on real Atari data.
`ridge` — measuring the memory roof on an EPYC 9B14.

## ▚ AVAILABLE

I don't want a job. I want a problem worth breaking.

ML research: **internship now, new-grad when I finish.** If your team measures instead of guesses, we should talk.

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18)
