<p align="center">
<img src="assets/luna_scenario.png" alt="LUNA: estimated path against truth, the Morse corridor graph, and passage widths" width="100%">
</p>

<p align="center"><sub><b>LUNA</b> · SLAM → Morse corridor graph → MPC · ATE RMSE <b>0.01 m</b> · <b>0 collisions</b></sub></p>

<pre>
┌─ DEEP FIELD ────────────────────────────────────────────────────┐
│                                                                 │
│   V R I N D A                                                   │
│   ML research · 8 GB of RAM · no GPU · no excuses               │
│                                                                 │
│   I strip a model until it breaks, then I write down where.     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
</pre>

Your benchmark is probably lying to you. Mine might be too — so I ship the falsifier with the result.

## ▚ DOCTRINE

- **Assume your result is wrong** until it survives you.
- **The caveat is part of the result.** No falsifier, no ship.
- **Attack the state.** Compute is cheap. Memory is the bottleneck.

## ▚ SELECTED WORK

**[spectral-floor](https://github.com/vrindasaluja18/spectral-floor)** — how fast must a world model look?
An information-theoretic floor on temporal sampling rate, derived from the power spectrum *before any training*. A best-in-class linear predictor lands within **1.09×** of it at every stride. Miss the symmetry and the floor reads **46% low**.

**[credence](https://github.com/vrindasaluja18/credence)** — where does a POMDP agent keep its beliefs?
The Bayes-optimal memory is computed exactly, then LSTM, Transformer, RWKV, Mamba and a delay-embedding MLP are scored against the true posterior. The architecture is not the answer. The *kind* of memory is.

**[doom_esn](https://github.com/vrindasaluja18/doom_esn)** — how little memory does a Doom agent need?
<img src="assets/doom_return_vs_bytes.png" alt="greedy return against resident state bytes on three ViZDoom tasks" width="100%">
A 48-byte 8-bit state matches a 1600-byte reservoir (**237 vs 238**). The 1600-byte reservoir is no better than a uniform-random policy (**244**). The caveat: TakeCover rewards the current frame, so a delay line carries the whole signal. Indexed in the **[XERJ Corpus Hub](https://hub.xerj.org/contributors/vrindasaluja18)** — the reference memory AI coding agents search before they write code.

**[luna](https://github.com/vrindasaluja18/luna)** — SLAM with no GPU and no ROS. **[Read the essay ↗](https://vrindasaluja18.github.io/luna/)**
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

I want in on codebases that aren't mine. Merged so far:

- **[thu-ml/tianshou #1316](https://github.com/thu-ml/tianshou/pull/1316)** — CQL ignored the action bounds: it sampled random actions from a normal distribution. Fixed to uniform over the box, pooled in log-sum-exp. **Merged.**
- **[Jittor/jittor #18033](https://github.com/Jittor/jittor/pull/18033)** — TotalCodingRate self-supervised loss (EMP-SSL). **Cherry-picked upstream as `8224841d`.**

Still trying, still hungry: `lerobot`, `faiss`, `candle`, `TVM`.
I'll take the unglamorous bug — the one nobody wants.

## ▚ ARSENAL

C++17 · Python · JAX · PyTorch · Eigen · SIMD / AVX-512 · spectral methods · delay embedding · persistent homology · reservoir computing · SLAM · MPC

## ▚ OFF THE CLOCK

Coffee. Mathematics. The shape of things. Code close to the metal.

## ▚ CURRENT SIGNAL

`spectral-floor` — proving the sampling floor binds on real Atari data.
`ridge` — measuring the memory roof on an EPYC 9B14.

## ▚ AVAILABLE

I don't want a job. I want a problem worth breaking.

Open to research and engineering work where the numbers matter.

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18) · [XERJ](https://hub.xerj.org/contributors/vrindasaluja18)
