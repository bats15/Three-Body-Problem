# Learning the Three-Body Problem

A comparative study of supervised, operator-based and physics-informed models for forecasting Newtonian three-body trajectories. The central challenge is maintaining accurate, physically consistent predictions as small errors accumulate in a chaotic system.

**Authors:** Basit Warsi, Nishchay Singh, Tanmay Sharma and Induj Tyagi (IIT Jammu).

[Read the full project report](NM_project%20%281%29.pdf)

## Main result

![Ground-truth RK4 trajectory and PINO prediction](assets/pino-vs-rk4.png)

*Figure 5 from the report: a qualitative comparison of the numerical reference and the physics-informed neural operator.*

We compared four approaches:

| Model | Approach | Reported behavior |
| --- | --- | --- |
| 3D FCN | Supervised single-step prediction | Reasonable short-term predictions; rapid divergence |
| 3D neural operator | Sequence-to-sequence operator learning | Unstable orbital structure |
| 2D PINN | Data, kinematic and gravity constraints | Better short-term stability |
| 3D PINO | Fourier Neural Operator with physics and conservation penalties | Best overall balance in the reported experiments |

## Physics-informed neural operator (PINO)

The final model takes the positions, velocities and masses of three bodies as input. A Fourier Neural Operator (six spectral layers, 32 modes, width 128) predicts state updates for autoregressive rollout.

Training combines a supervised prediction loss with residual penalties for Newtonian dynamics, kinetic consistency, energy drift, linear momentum and angular momentum. The report describes 100 randomly initialized training trajectories generated with RK4, a normalized integration horizon of 50 time units and 200 timesteps. The model was trained for 300 epochs using AdamW.

## Results and limitations

The report lists the following PINO evaluation figures for a 200-step test rollout:

- Rollout MSE: `3.2e-4` to `8.7e-3`, varying by system.
- Relative energy drift: `2.4e-4` (RK4 reference: `1.1e-8`).
- Reported inference time: 0.08 s versus 8.2 s for RK4.

These numbers describe the report's experiment, not a general speed or accuracy guarantee. The repository does not currently include training code, data, or timing hardware details needed to reproduce the benchmark independently. PINO still accumulates physical drift and loses accuracy on highly chaotic or out-of-distribution systems.

![Reported position error against time for the three bodies](assets/pino-position-error.png)

*Figure 6: reported position-error curves. The plotted one-second scale differs from the report's textual 10-second summary; the relationship between these evaluations is not specified.*

## Other model comparisons

<details>
<summary>3D fully connected network and neural operator</summary>

![FCN predicted and reference trajectories](assets/fcn-trajectories.png)

*Figure 1: supervised FCN.*

![Neural operator predicted and reference trajectories](assets/operator-trajectories.png)

*Figure 2: basic neural operator.*

</details>

<details>
<summary>2D physics-informed neural network</summary>

![PINN predictions at 2000 and 6000 steps](assets/pinn-step-comparison.png)

*Figure 3: predictions over two rollout horizons.*

![Learned two-dimensional PINN trajectories](assets/pinn-trajectories.png)

*Figure 4: qualitative PINN trajectories.*

</details>

## References and attribution

The methods build on Physics-Informed Neural Networks (Raissi et al., 2019) and Fourier Neural Operators (Li et al., 2020). See the report for the full references, equations, training setup and author acknowledgments. All six figures are extracted from the original project report without regenerating the data.
