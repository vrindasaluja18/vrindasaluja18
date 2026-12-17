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

## ▚ HOW I WORK

- **Assume your result is wrong** until it survives you.
- **The caveat is part of the result.** No falsifier, no ship.
- **Attack the state.** Compute is cheap. Memory is the bottleneck.
- **I fail often.** The failure is what pushes me forward — a result that works first try teaches me nothing.
- **Coffee, mathematics, the shape of things.** Code close to the metal.

## ▚ SELECTED WORK

**[spectral-floor](https://github.com/vrindasaluja18/spectral-floor)** — how fast must a world model look?

<p align="center"><img src="assets/spectral-floor.svg" alt="The spectrum is an even measure on a circle; stride s folds s copies onto one; on a torus each axis folds separately." width="100%"></p>

An information-theoretic floor on temporal sampling rate, derived from the power spectrum *before any training*. On a long-memory AR(1) process, a best-in-class linear predictor lands within **11%** of it at every stride. Miss the symmetry and the floor reads **46% low**.

**[doom_esn](https://github.com/vrindasaluja18/doom_esn)** — how little memory does a Doom agent need?
A 48-byte 8-bit state matches a 1600-byte reservoir (**237 vs 238**), and the 1600-byte reservoir scores the same as a uniform-random policy (**244**). The caveat: TakeCover rewards the current frame, so a delay line carries the whole signal. One corpus selected for the **[XERJ Corpus Hub](https://hub.xerj.org/contributors/vrindasaluja18)** — an index that serves worked examples to coding agents.

**[luna](https://github.com/vrindasaluja18/luna)** — SLAM, mapping and planning on a CPU. **[Read the essay ↗](https://vrindasaluja18.github.io/luna/)**
C++17, Eigen as the only dependency: SLAM → mapping → Morse topology → corridor planning → MPC, validated in a built-in simulator, in **~10 MB resident** on 8 GB and 4 cores.

## ▚ OPEN SOURCE

**Landed so far:**

<p align="center"><img src="assets/open-source.svg" alt="Cycling through three contributions: drake, tianshou, jittor." width="100%"></p>

[drake #25392](https://github.com/RobotLocomotion/drake/pull/25392) · [tianshou #1316](https://github.com/thu-ml/tianshou/pull/1316) · [jittor #18033](https://github.com/Jittor/jittor/pull/18033)

**The drake change, drawn:**

<p align="center"><img src="assets/lyapunov.svg" alt="Before: one dense Kronecker system factorized at every level. After: block rows solved in order, each local system at most 4x4." width="100%"></p>

The old code built a dense `(q·n)×(q·n)` system at every level and factorized it. But `S1ᵀ` is lower quasi-triangular, so row *i* of the answer only needs rows `0..i`. Solve it in order and the big matrix never has to exist. Maintainer's timing on a 640-state input: **7.84×** continuous, **7.26×** discrete.

## ▚ ARSENAL

C++17 · Python · JAX · PyTorch · Eigen · SIMD / AVX-512 · spectral methods · delay embedding · persistent homology · reservoir computing · SLAM · MPC

## ▚ CURRENT SIGNAL

`spectral-floor` — testing whether the sampling floor binds on real Atari data.
`ridge` — measuring the memory roof on an EPYC 9B14.

## ▚ AVAILABLE

**Actively looking for a job** — full-time research and engineering roles where the numbers matter.

- **Age** 20
- **Location** New Delhi, India
- **Relocation** ready to move anywhere

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18) · [XERJ](https://hub.xerj.org/contributors/vrindasaluja18)
