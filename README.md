<div align="center">

<img src="assets/topology.jpg" alt="a torus of glowing filaments" width="100%">

<pre>
┌─ DEEP FIELD ─────────────────────────────────────────────┐
│                                                          │
│    V R I N D A                                           │
│                                                          │
│    delay embeddings · world models · RL systems          │
│    the maths is cheap · memory is precious               │
│                                                          │
└──────────────────────────────────────────────────────────┘
</pre>

</div>

I am obsessed with maths, and the shapes keep arriving on their own: cluster the points and the
density separates, delay-embed a signal and a torus appears, follow the level sets and the
corridors are already there. So each repo here answers one measurable question, then publishes
the number, the compute it cost, and the ways it can be wrong.

## ▚ 00 · TELEMETRY

| field | value |
| :-- | :-- |
| operator | Vrinda |
| orbit | India |
| status | third-year undergrad, ML systems |
| open to | research engineering and ML systems roles |
| doctrine | bound first, measure second, falsify third |
| budget | 8 GB RAM · CPU only · no CUDA |
| reads | power spectra, persistence diagrams, level sets |
| transmit | [salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) |
| signal | [linkedin.com/in/vrinda-saluja-rl](https://www.linkedin.com/in/vrinda-saluja-rl/) |

## ▚ 01 · INSTRUMENTS

| instrument | the question | what the numbers say | stack |
| :-- | :-- | :-- | :-- |
| **[spectral-floor](https://github.com/vrindasaluja18/spectral-floor)** | How fast must a world model look? | A floor `ε² = exp(⟨log S⟩)/⟨S⟩` computable from the power spectrum before any training. A best-in-class linear predictor lands within **11%** of it at every stride; at `a = 0.99`, stride 16 buys **16×** fewer samples for **13.8×** worse best-possible linear error. A reservoir still beats the floor **~30×** on the logistic map, so the bound is linear-only and the README says so on the first screen. | `numpy, scipy` |
| **[doom_esn](https://github.com/vrindasaluja18/doom_esn)** | How little memory does a Doom agent need? | A **48-byte** 8-bit state matches a **1600-byte** reservoir (237 vs 238 return); the 1600-byte reservoir is no better than a uniform-random policy (244). The real deliverable is the method: a shared-latent benchmark that fits every memory in seconds, plus a probe that measures memory instead of inferring it from noisy return. | `torch, ViZDoom` |
| **[credence](https://github.com/vrindasaluja18/credence)** | How is a belief actually stored in a sequence model? | Exact Bayes and Kalman posteriors as ground truth, five architectures (LSTM, Transformer, RWKV, Mamba, delay-MLP null), scored by skill `1 − excess/KL`. 87 tests, including a statistics module checked against its own deliberately broken mutants. | `torch, mamba, rwkv` |
| **[ridge](https://github.com/vrindasaluja18/ridge)** | Can a 7B model run in 8 GB without CUDA? | The SSD cannot sit in the token path: 0.177 GB/s means 17 s/token, off by **~100×**. Quantisation buys residency, not speed: the int8 VNNI layer runs **28.4×** the float path, and 2-bit is *slower* per weight than int8. A 32k-context KV is **8.15 GB**; a recurrent state is **17.9 MB**. | `C, AVX-512` |
| **[homeo](https://github.com/vrindasaluja18/homeo)** | What shape does the data have? | Persistent homology separates a 2-torus **(1,2,1)** from a ring (1,1,0) and from noise with identical covariance. VICReg cannot tell them apart (exact proof); a Koopman regulariser plus a dimension floor keeps the torus in **3/3** seeds. | `jax, ripser` |
| **[luna](https://github.com/vrindasaluja18/luna)** | SLAM with no GPU and no ROS? | C++17, Eigen as the only dependency: SLAM → Morse complex → corridor A\* → MPC on 8 GB / 4 cores, ~10 MB resident. Every number in the benchmark report is regenerated from a real run. | `C++17, Eigen` |

Also in the rack: **[vpden](https://github.com/vrindasaluja18/vpden)** (does volume-preserving state restore the Markov property at smaller embedding dimension?), **[eeg-preictal-esn](https://github.com/vrindasaluja18/eeg-preictal-esn)** (Takens embedding + reservoir for EEG seizure prediction, CPU).

## ▚ 02 · SHAPES

<div align="center">
<img src="assets/embedding.gif" alt="a closed trajectory tracing a torus" width="620">
</div>

*One closed trajectory on a torus. Sample it at a coarser stride and the same picture comes back with fewer points: that is the whole of [spectral-floor](https://github.com/vrindasaluja18/spectral-floor).*

Three shapes cover almost everything I work on, and each one has a number attached.

- **Clusters.** Two Gaussians with the same mean and covariance are still two clusters by density, and a covariance penalty cannot see the difference (exact proof in [homeo](https://github.com/vrindasaluja18/homeo)). Clustering is the cheapest shape test I know, so it is the first thing I run on a new dataset.
- **Rings and tori.** Delay-embed a quasi-periodic signal and the points land on a 2-torus: a Hankel matrix with a sharp singular-value gap at rank 4, Betti numbers (1,2,1), frequencies recovered to 5 digits. The same fold appears in [spectral-floor](https://github.com/vrindasaluja18/spectral-floor), where decimating by stride `s` is the map `z ↦ z^s` on the spectrum.
- **Corridors.** Take the level sets of a map and keep the critical points, and free space becomes a graph of corridors and saddles. [luna](https://github.com/vrindasaluja18/luna) plans on exactly that graph, with passage width as the edge weight.

The maths is cheap and the shape is already in the data. The job is to compute it without inventing it.

## ▚ 03 · SIGNALS

**Merged upstream**

- [thu-ml/tianshou #1316](https://github.com/thu-ml/tianshou/pull/1316): CQL drew its random actions from a normal distribution and ignored the action box. Now uniform over the box and pooled in the log-sum-exp.
- [Jittor/jittor #18033](https://github.com/Jittor/jittor/pull/18033): TotalCodingRate self-supervised loss (ported from EMP-SSL). Cherry-picked upstream as [8224841d](https://github.com/Jittor/jittor/commit/8224841d4).

**Open**

- [huggingface/lerobot #4945](https://github.com/huggingface/lerobot/pull/4945): RTC guidance did not backpropagate through the denoiser.
- [facebookresearch/faiss #5892](https://github.com/facebookresearch/faiss/pull/5892): out-of-bounds read in `kmeans1d` when a cluster start is infeasible.
- [apache/tvm #20790](https://github.com/apache/tvm/pull/20790) · [huggingface/candle #3768](https://github.com/huggingface/candle/pull/3768) · [PINA-org/PINA #828](https://github.com/PINA-org/PINA/pull/828) · [scikit-learn-contrib/skglm #341](https://github.com/scikit-learn-contrib/skglm/pull/341) · [nv-tlabs/lyra #74](https://github.com/nv-tlabs/lyra/pull/74)

Each one started as `A ≠ B` where `A` should equal `B`, measured over N trials, with a test that fails on `main`.

## ▚ 04 · PROTOCOL

- A claim ships as **bound, measurement, falsifier**. Anything less is a topic, not a result.
- The negative result goes on the first screen, before the good news.
- A test that cannot fail is not a test. Tests that must fail are run on purpose.
- If the answer is a shape, it should be an integer (a Betti number) with a refusal, not a score.
- Compute is a budget: state the FLOPs, bytes, memory and wall clock, then say what they buy.
- Every repo here runs on a laptop CPU. No cluster, no accelerator, no excuse.

## ▚ 05 · AVAILABLE

I am looking for a research engineering or ML systems role: an internship now, a new-grad position
when I finish. Small teams, tight constraints, problems where a number settles the argument.

| what I bring | the repo that proves it |
| :-- | :-- |
| a floor you can compute before training anything | [spectral-floor](https://github.com/vrindasaluja18/spectral-floor) |
| a memory budget argued in bytes, not vibes | [doom_esn](https://github.com/vrindasaluja18/doom_esn), [ridge](https://github.com/vrindasaluja18/ridge) |
| shape certificates that refuse when they cannot decide | [homeo](https://github.com/vrindasaluja18/homeo) |
| a C++ stack with no GPU, no ROS, and benchmarks from real runs | [luna](https://github.com/vrindasaluja18/luna) |

If you have a problem where the answer should be a number, send it. I will reply with the bound,
the measurement, and the place where it breaks.

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18)

<sub>end of transmission</sub>
