# AI Model Comparison

Fluid Mechanics AI Project, University of Cincinnati, Fall 2026. This comparison is adapted from the team’s November 29 report and its November 30 attribution addendum. The report records the site as observed on November 28. PNFS_11 moves this comparison and the code breakdown into their own site tab.

[Live site](https://ian-snider.github.io/AI-project-/) · [Repository](https://github.com/Ian-snider/AI-project-)

## Implementations

- **A. Muse, directed by Ian Snider.** The November 19–24 build used a Python/SciPy reference and a separate browser solver. It contained six examples, including the two-source over-the-top tank fill, and organized its technical sources as R1–R7. The report identifies the archived build at commit `3b22c94`.
- **B. ChatGPT, directed by Zac Niekamp.** The group’s presentation outline attributes Zac’s V1–V4 workspace to ChatGPT. The comparison report does not identify a specific model version. The V4 release combined a passive network solver with synchronized editors, a 2D plan, a full-screen 3D plant, JSON network import and export, and CSV results. The report identifies the November 28 publication at commit `20199f5`.

## Side-by-side comparison

| Area | A. Muse refinery build | B. ChatGPT V4 workspace |
| --- | --- | --- |
| Model scope | Fixed-head networks with pump curves, speed ratio, fitting losses, and open-tank filling | Passive networks with wall friction, physical elevation, and pressure or flow boundaries |
| Boundary conditions | Known head at sources and sinks, unknown junction heads | Fixed gauge pressure gives a head from pressure and elevation. Specified external flow and junction continuity determine unknown heads. |
| Friction | Churchill correlation in Fanning form | Same Fanning convention, with the Darcy factor equal to four times the Fanning factor |
| Interface | Editable tables, generated 2D schematic, and limits of 12 nodes, 10 pipes, and four pumps | Synchronized canvas and tables, 2D and full-screen 3D views, editable network, JSON exchange, and CSV results |
| Verification | 22 Python checks and seven browser cross-checks. The browser and Python values agreed to about 10⁻⁹ on the examples. A laminar series case matched Hagen–Poiseuille. | 11 built-in checks cover equal splitting, laminar flow, elevation, fixed flow, reversal, loops, visual independence, zero driving head, multiple inlets, turbulent friction, and hydrostatic pressure. |
| Reported default example | Crude refinery case. Junction head 14.78 m, split head 29.27 m, trunk flow 0.1402 m³/s, pump head 22.3 m, pump power 34.8 kW. | Water case with five nodes and four pipes. Total flow 0.054342 m³/s, N1 head 18.345 m, manifold head 14.117 m, and maximum continuity residual 5.551 × 10⁻¹⁷ m³/s. |
| Documentation | Symbol key, course tags, R1–R7 references, decisions table, and internal development tags | Symbol and unit tables, equations, course links, references, and a version-by-version development history |
| Tank-fill example | 29.7 m³ to the maximum fill level in 17.2 min, with a pump-feasibility check | The Project history documents the earlier demo. The live solver covers passive steady flow. |

The reported defaults use different networks and fluids. They illustrate each implementation’s scope. The comparison rests on the formulation, supported features, and verification evidence. The earlier build’s laminar test caught a solver sign error, and screenshot review caught an empty-page navigation fault. Zac’s history records a friction-factor correction during development.

## Student decisions

1. **Accept an editable network in both builds.** The team can compare layouts and boundaries using the same formulation.
2. **Accept Fanning friction in both builds.** It matches course notation, and showing the Darcy conversion makes the factor of four explicit.
3. **Modify the final demo.** The group’s November 24 plan used the above-liquid tank-fill case. The final V4 workspace uses passive networks, and Project records the earlier fixed-backpressure reasoning and sizing demonstration.
4. **Accept both forms of verification.** The V4 checks are runnable in the browser. The Python/browser comparison documents independent evidence for the earlier implementation.
5. **Retire the original navigation and citation layout.** The V4 release prioritized the visualization and single-file delivery. The earlier course tags and R1–R7 citations remain in the archived build.
6. **Accept the integrated development history.** The site records both tracks and uses this comparison and the decision log for the earlier implementation’s evidence.

## Assessment

The Muse build offered pump operating points, fitting losses, tank filling, detailed course citations, and an independent verification path. The ChatGPT workspace offered more accessible visualization and editing, pressure and flow boundaries, file exchange, and validation a visitor can run in the browser. The final site uses Zac’s workspace. The earlier build remains the process-engineering and cross-implementation comparison case.

## Sources

Team comparison report compiled November 29, 2026, with the November 30 attribution addendum. The report references `DECISIONS.md` entries 1–13 and 19, the November 24 group meeting, the November 28 live check, and repository commits `8a008ca`, `3b22c94`, `08e3008`, and `20199f5`.
