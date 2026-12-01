# Pipe Network Flow Simulator

University of Cincinnati Fluid Mechanics AI Project, Fall 2026.

Ian Snider, Drew Corbitt, Perry Meredith, and Zac Niekamp.

[Open the public simulator](https://ian-snider.github.io/AI-project-/)

## Run the simulator

Open the public site or open `index.html` in a browser. In Application, select **Calculate Network**. The solver balances energy along pipes and continuity at junctions for steady flow. Friction uses the course’s Fanning convention and Churchill correlation. In the default water example, five nodes and four pipes give a total inflow of 0.054342 m³/s. The November 28 check reported a maximum continuity residual of 5.551 × 10⁻¹⁷ m³/s.

The simulator and its illustrations are bundled in `index.html`. The Project tab links to the external YouTube presentation.

## Site sections

- **Application** contains the synchronized network editor, 2D plan, full-screen WebGL plant, pressure and flow boundaries, JSON import and export, and CSV results.
- **Theory & Math** defines the units, governing equations, numerical method, course references, and 11 built-in validation checks.
- **AI Comparison** explains the main code components and design rationale, compares the Muse and ChatGPT implementations, and records the team’s decisions. [Full comparison](AI-Model-Comparison.md)
- **Project** organizes team roles, key decisions, development history, the final video and transcript, and the practice presentation materials.

## Team

- **Ian Snider** co-created the site, built the original program and site foundation, integrated the simulator, and refined the design and written content. He assists with the in-class presentation.
- **Zac Niekamp** co-created the site and developed the network simulator and the interactive 3D plant through successive iterations.
- **Drew Corbitt** leads the in-class presentation.
- **Perry Meredith** produces the YouTube demonstration and prepares the presentation slides.

## Verification

The Theory & Math tab runs 11 built-in checks, including flow splitting, laminar friction, elevation effects, pressure and flow boundaries, reverse flow, loops, visual independence, zero driving head, multiple inlets, turbulent friction, and hydrostatic pressure.

The earlier refinery build recorded 22 Python checks and seven browser-solver cross-checks. Its laminar case matched the Hagen–Poiseuille result. The comparison record identifies the earlier build at commit `3b22c94`. The development history distinguishes hydraulic validation from WebGL testing. Its earlier 3D tests used separate scene renders, with end-to-end hardware-accelerated interaction still unverified in that environment.

## Release history

- **Iterations 01–07** follow Ian’s work on the refinery dashboard, editable solver, tank-fill example, elevation controls, Economics, title page, technical sections, and first integration of Zac’s simulator.
- **Iterations 08–11** cover Zac’s four development versions through equipment and automatic junction geometry.
- **Iterations 12–15** cover V4 integration, the Application redesign, presentation materials, and the AI Comparison and code breakdown. The packaged releases are PNFS_08 through PNFS_11.

Save each distinct site release in a `PNFS_##` folder with two-digit numbering. On GitHub Pages, publish the selected release as the repository’s root `index.html`. Upload `README.md` and `AI-Model-Comparison.md` alongside it. Repackaging the same release keeps its number.

The earlier `examples.js`, `solver.js`, `network.py`, `progress.txt`, and `ai-project-site-iteration3.zip` record the original multi-file build.

## References

University of Cincinnati Fluid Mechanics Weeks 10–13 and HW4–HW5. S. W. Churchill, “Friction-factor equation spans all fluid-flow regimes,” *Chemical Engineering*, 1977. The simulator source defines fluid presets, roughness, tolerances, and validation cases. Decorative imagery was generated with OpenAI ImageGen. The simulator renders the engineering views.
