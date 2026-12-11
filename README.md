# Vena Contracta and Sudden-Contraction Losses

A CFD study for Fluid Mechanics II: steady turbulent water flow through a sharp-edged sudden contraction from a 40 mm to a 20 mm pipe, simulated in ANSYS Fluent with the k-ω SST model. My assigned case had a Reynolds number of 50,000 in the large pipe. The flow separates at the sharp edge and forms a vena contracta just downstream of the step, where the velocity peaks at 7.24 m/s, before it re-expands to fill the small pipe.

![Geometry of the contraction: the 40 mm upstream pipe, the step and the 20 mm downstream pipe](docs/images/geometry.png)

## Case

| Quantity | Value |
|:--|:--|
| Pipe diameters | 40 mm upstream, 20 mm downstream (area ratio 0.25) |
| Reynolds number | 50,000 in the large pipe, 100,000 in the small pipe |
| Mean velocity | 1.256 m/s upstream, 5.025 m/s downstream |
| Dynamic pressure | 788 Pa upstream, 12,600 Pa downstream |
| Pipe lengths | 1.2 m upstream; 1.0 m downstream, extended from 0.4 m after estimating a development length of about 0.6 m |
| Meshes | three hexahedral meshes with 1.15, 1.61 and 2.23 million elements; all gave an inlet gauge pressure of about 30 kPa |

## Flow field

![Velocity magnitude on the symmetry plane around the step, showing the jet contracting downstream of the sharp edge](docs/images/velocity-at-the-step.png)

![Pathlines from the inlet colored by velocity, with small recirculation zones at the corner of the step and behind the edge](docs/images/pathlines.png)

## Contraction loss

The loss is the static-pressure drop across the step minus the rise in dynamic pressure, and the loss coefficient refers it to the small-pipe velocity:

$$\Delta p_{loss} = \Delta p_{step} - \frac{\rho}{2}\left(\alpha_2 V_2^2 - \alpha_1 V_1^2\right), \qquad K = \frac{\Delta p_{loss}}{\rho V_2^2 / 2}$$

Extrapolating the fully developed pressure lines of both pipes to the step on the fine mesh gives a step drop of 17.7 kPa. With uniform-velocity kinetic energy ($\alpha$ = 1) that leaves a loss of 5.8 kPa, K = 0.46; with a kinetic-energy factor of 1.06 for the turbulent profiles, 5.2 kPa and K = 0.41.

![Static gauge pressure along the pipe axis with the pressure lines of both pipes extrapolated to the step](docs/images/centerline-pressure.png)

| Source | Basis | K |
|:--|:--|--:|
| White | 0.42 (1 − D₂²/D₁²) | 0.315 |
| Crane | 0.5 (1 − D₂²/D₁²) | 0.375 |
| Idelchik | 0.5 (1 − A₂/A₁)^(3/4) | 0.403 |
| My course report | linear extrapolation | 0.342 |
| This study, α = 1 | extrapolation shown above | 0.464 |
| This study, α = 1.058 | extrapolation shown above | 0.409 |

In the course report I gave a loss of 4.30 kPa and K = 0.342, within 9% of the Crane estimate. Re-reading the fine-mesh pressure for the rewritten report, I could not reproduce that value. A hand pressure budget with smooth-pipe friction leaves 6.2 kPa for the contraction and the developing flow around it, which supports the higher estimate.

## Files

| Path | Contents |
|:--|:--|
| `original/fluid-mechanics-2-report-fa.pdf` | The report I submitted for the course (in Persian), with the Fluent setup and screenshots |
| `docs/` | The rewritten project report (PDF and Word) and the figures used here |

The Fluent case and data files were not kept, so the simulation cannot be reopened from this repository; the geometry, mesh and solver settings needed to rebuild it are in both reports. The course brief and the class allocation sheet are not included.

## Limitations

- The continuity residual leveled off near 3 × 10⁻³.
- Only one turbulence model was used.
- The loss coefficient depends on how the pressure lines are extrapolated to the step and on the kinetic-energy factor.

## Report

[docs/Vena Contracta and Contraction Losses - Project Report.pdf](docs/Vena%20Contracta%20and%20Contraction%20Losses%20-%20Project%20Report.pdf) ([Word version](docs/Vena%20Contracta%20and%20Contraction%20Losses%20-%20Project%20Report.docx)) covers the case definition, mesh and solver setup, the flow field, the loss calculation, the comparison with correlations and the sources of error.

Course project for Fluid Mechanics II (instructor: Dr. Maryam Kamran), Sharif University of Technology, June to July 2026.

## License

The text and figures are released under the MIT License. See [LICENSE](LICENSE).

---

Reza Barzegar, B.Sc. student in Mechanical Engineering, Sharif University of Technology · [github.com/iamrezabarzegar](https://github.com/iamrezabarzegar)
