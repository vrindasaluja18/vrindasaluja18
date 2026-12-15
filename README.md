<p align="center"><img src="assets/luna_hero.gif" alt="A point cloud resolving into density and two clusters" width="100%"></p>

<h1 align="center">V R I N D A</h1>
<p align="center"><sub>ML research · 8 GB of RAM</sub></p>
<p align="center"><i>Break the model. Test what the data says. See if the computer agrees.</i></p>

<p align="center">
  <img alt="Open to work" src="https://img.shields.io/badge/Open%20to%20work-full--time%20roles-2ea44f?style=for-the-badge">
  <img alt="Age 20" src="https://img.shields.io/badge/age-20-6f42c1?style=for-the-badge">
  <img alt="New Delhi, India" src="https://img.shields.io/badge/New%20Delhi-India-1f6feb?style=for-the-badge">
  <img alt="Ready to relocate" src="https://img.shields.io/badge/relocation-ready%20to%20move-f0883e?style=for-the-badge">
</p>

<p align="center"><b>I am looking for a job.</b> Full-time ML research / engineering roles. Age 20, based in New Delhi, and ready to relocate.</p>

## ▚ DOCTRINE

- **Assume your result is wrong** until it survives you.
- **The caveat is part of the result.** No falsifier, no ship.
- **Attack the state.** Compute is cheap. Memory is the bottleneck.
- **I fail often.** The failure is what pushes me forward — a result that works first try teaches me nothing.

## ▚ SELECTED WORK

**[spectral-floor](https://github.com/vrindasaluja18/spectral-floor)** — how fast must a world model look?
An information-theoretic floor on temporal sampling rate, derived from the power spectrum *before any training*. On a long-memory AR(1) process, a best-in-class linear predictor lands within **11%** of it at every stride. Miss the symmetry and the floor reads **46% low**.

**[credence](https://github.com/vrindasaluja18/credence)** — where does a POMDP agent keep its beliefs?
The Bayes-optimal memory is computed exactly, then LSTM, Transformer, RWKV, Mamba and a delay-embedding MLP are scored against the true posterior. In the preregistered tests, the architecture was not the answer. The *kind* of memory was.

**[doom_esn](https://github.com/vrindasaluja18/doom_esn)** — how little memory does a Doom agent need?
A 48-byte 8-bit state matches a 1600-byte reservoir (**237 vs 238**). The 1600-byte reservoir is no better than a uniform-random policy (**244**). The caveat: TakeCover rewards the current frame, so a delay line carries the whole signal. One corpus selected for the **[XERJ Corpus Hub](https://hub.xerj.org/contributors/vrindasaluja18)** — an index that serves worked examples to coding agents.

**[luna](https://github.com/vrindasaluja18/luna)** — SLAM on a CPU, no ROS. **[Read the essay ↗](https://vrindasaluja18.github.io/luna/)**
C++17, Eigen as the only dependency: SLAM → mapping → Morse topology → corridor planning → MPC, against a built-in simulator (simulation only — no hardware runs yet), in **~10 MB resident** on 8 GB and 4 cores.

**[ridge](https://github.com/vrindasaluja18/ridge)** — run a coding model on 8 GB and say *why* it does — or does not — work.
AVX-512 kernels and a cost model, not a wrapper. Direct SSD reads run at **0.177 GB/s**; streaming a 3 GB working set once per token is **17 s/token**. The "architect on SSD, DMA per token" design is off by **~100×**, and no amount of IO engineering fixes arithmetic.

<details>
<summary><b>▚ MORE: EEG · topology · delay embedding</b></summary>

- **[eeg-preictal-esn](https://github.com/vrindasaluja18/eeg-preictal-esn)** — Takens delay embedding → echo-state network → ridge readout, on a single EEG channel. Trying to detect the preictal transition on a CPU.
- **[eidos](https://github.com/vrindasaluja18/eidos)** — measures the invariants of a time series (mutual information, Hankel rank, DMD, canonical correlations) and names the least-structured model class that can represent it. No training. CPU only.
- **[homeo](https://github.com/vrindasaluja18/homeo)** — persistent homology and DMD to measure when a JEPA-style encoder collapses. Includes an exact short proof that VICReg's variance and covariance terms cannot tell a ring from Gaussian noise. One synthetic system, a linear encoder, three seeds — a mechanism with numbers, not a claim about real JEPA training.
- **[vpden](https://github.com/vrindasaluja18/vpden)** — volume-preserving delay-embedding networks, testing whether they restore the Markov property at a smaller embedding dimension than contracting GRU/LSTM/Transformer.

</details>

## ▚ OPEN SOURCE

I want in on codebases that aren't mine — I love open source.

**[drake](https://github.com/RobotLocomotion/drake) · [#25392](https://github.com/RobotLocomotion/drake/pull/25392) · merged Dec 2026** — the Lyapunov solvers in Drake's math library, from **O(n⁴) to O(n³)**.
A dense Kronecker system was formed and factorized at every level of the reduced Sylvester step. Since `S1ᵀ` is lower quasi-triangular, block row *i* of the solution depends only on rows `0..i`, so block forward substitution solves it in order and no local system exceeds 4×4. The maintainer's own timing on a 640-state input: **7.84×** continuous and **7.26×** discrete on realistic dense input, **52.5×** and **35.1×** on input already in real Schur form. Largest relative Frobenius difference from the old solver: **6.23e-16**. 41 regression tests, including new leading-block cases for the 2×2 base solve.

**[tianshou](https://github.com/thu-ml/tianshou) · [#1316](https://github.com/thu-ml/tianshou/pull/1316) · merged Nov 2026** — CQL drew random actions from a Gaussian instead of the action box, and pooled the log-sum-exp over the wrong set. Both fixed.

**[jittor](https://github.com/Jittor/jittor) · [#18033](https://github.com/Jittor/jittor/pull/18033) · adopted in [`8224841d4`](https://github.com/Jittor/jittor/commit/8224841d4)** — a TotalCodingRate anti-collapse loss ported from EMP-SSL, built only from existing operators. Closed as superseded: the maintainer picked the implementation and its tests into the library directly.

## ▚ ARSENAL

C++17 · Python · JAX · PyTorch · Eigen · SIMD / AVX-512 · spectral methods · delay embedding · persistent homology · reservoir computing · SLAM · MPC

## ▚ OFF THE CLOCK

Coffee. Mathematics. The shape of things. Code close to the metal.

## ▚ CURRENT SIGNAL

`spectral-floor` — testing whether the sampling floor binds on real Atari data.
`ridge` — measuring the memory roof on an EPYC 9B14.

## ▚ AVAILABLE

**Actively looking for a job** — full-time research and engineering roles where the numbers matter.

- **Age** 20
- **Location** New Delhi, India
- **Relocation** ready to move anywhere

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18) · [XERJ](https://hub.xerj.org/contributors/vrindasaluja18)
