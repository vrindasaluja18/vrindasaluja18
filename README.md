<img src="assets/banner.jpg" alt="Vrinda, over a torus of glowing filaments" width="100%">

<pre>
┌─ DEEP FIELD ───────────────────────────────────────┐
│                                                    │
│    ML research                                     │
│    the maths is cheap · memory is precious         │
│                                                    │
└────────────────────────────────────────────────────┘
</pre>

<div align="right">
<img src="assets/embedding.gif" alt="a closed trajectory tracing a torus" width="220">
</div>

I measure how little a model can get away with: a 48-byte state that matches a 1600-byte reservoir, a SLAM stack that plans on 8 GB with no GPU. Everything here runs on a laptop CPU.

## ▚ WORK

**[doom_esn](https://github.com/vrindasaluja18/doom_esn)**: how little memory does a Doom agent need?
A 48-byte 8-bit state matches a 1600-byte reservoir (237 vs 238 return); the 1600-byte reservoir is no better than a uniform-random policy (244).

**[luna](https://github.com/vrindasaluja18/luna)**: SLAM with no GPU and no ROS.
C++17, Eigen as the only dependency: SLAM, Morse topology, corridor planning and MPC on 8 GB and 4 cores, about 10 MB resident.

## ▚ OPEN SOURCE

- [thu-ml/tianshou #1316](https://github.com/thu-ml/tianshou/pull/1316) merged: CQL sampled its random actions from a normal distribution and ignored the action bounds. Now uniform over the box and pooled in log-sum-exp.
- [Jittor/jittor #18033](https://github.com/Jittor/jittor/pull/18033) merged: TotalCodingRate self-supervised loss, cherry-picked upstream as `8224841d`.

## ▚ AVAILABLE

Looking for an ML research role: internship now, new-grad when I finish.

[salujavrinda018@gmail.com](mailto:salujavrinda018@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vrinda-saluja-rl/) · [GitHub](https://github.com/vrindasaluja18)
