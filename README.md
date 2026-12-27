# FlowLab Studio

A self-contained JavaScript operations simulator and capacity planning application. It models a single FIFO service queue, then compares changes in capacity and service efficiency using reproducible, paired Monte Carlo experiments.

[![Automated Tests](https://github.com/maabdullah97/flowlab-studio/actions/workflows/test.yml/badge.svg)](https://github.com/maabdullah97/flowlab-studio/actions/workflows/test.yml)

**[Launch FlowLab Studio — Live Demo](https://maabdullah97.github.io/flowlab-studio/)**

## Application Showcase

### Interactive Simulation

![Simulation Dashboard](simulation.webp)

Visualise operational bottlenecks, queue pressure and workforce utilisation.

### Monte Carlo Experiments

![Experiments Dashboard](experiments.webp)

Compare alternative operating scenarios using reproducible statistical experiments.

### Capacity Optimisation

![Capacity Lab](capacity-lab.webp)

Evaluate staffing configurations against service targets and estimated labour costs.

---## Run locally

Open `index.html` in a recent Edge or Chrome browser. No dependencies, account, server or internet connection are required. All scenarios are synthetic. To share a scenario, use **Save scenario** and **Open scenario**.

## Demonstration

1. Select an operating environment (IT desk, coffee shop, community intake or order fulfilment).
2. Change the simulation inputs and run the experiment. Scrub or play the sampled operating day.
3. Open Experiments to compare 60 matched replications and export results.
4. Open Capacity Lab; choose a target and search through staffing levels. Apply a qualifying candidate to the simulator.

## Technical design

- A seeded pseudorandom generator creates piecewise Poisson arrivals and lognormal service durations.
- FCFS discrete-event scheduling assigns each job to the earliest available worker.
- Baseline and alternative models reuse identical arrivals and service draws. The alternative scales service duration and changes worker capacity.
- Capacity search evaluates 1–12 workers and selects the least mean daily labour cost among candidates meeting a specified mean daily service-level target.
- Canvas rendering shows the sampled day and comparative charts. CSV exports contain replication-level results; JSON captures editable scenarios.
- HTML, CSS and vanilla JavaScript; no third-party runtime dependencies.

## Verify

With Node.js 20+ installed, run `npm test` (no package installation). Tests cover deterministic seeds, common random numbers, a hand-calculated queue, parallel workers, overtime, all four presets, extreme congestion, candidate selection, stale-state handling and controller smoke checks using a lightweight DOM/Canvas stub. The GitHub Actions workflow runs the same suite on pushes and pull requests.

## Limitations

A synthetic planning model, not a calibrated digital twin or prediction of actual operations. It assumes identical workers, no priority classes, breaks, interruptions, abandonment or finite queue capacity. Labour cost excludes overheads, process improvement cost and commercial revenue. The model does not infer optimal real-world staffing. Results require validation against observed data. The capacity search and recommendations are mathematical, not generative AI.

The release was produced with AI-assisted development. Automated engine and controller tests were run; actual browser rendering and real-world use must still be verified before claiming full validation. No claim of independently writing every line or of live production use is made.

## Before publishing

Review and modify the code yourself, execute the browser checklist in `TESTING.md`, choose a licence after reviewing terms and confirm the working name is suitable. No licence has been selected on your behalf. Suggested GitHub description: *Interactive discrete-event operations simulation and capacity planning, with reproducible scenario comparisons and local reporting.*
