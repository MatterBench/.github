<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/matterbench-hero-dark.svg">
    <img src="./assets/matterbench-hero-light.svg" alt="MatterBench" width="900">
  </picture>
</p>

<p align="center">
  <a href="https://matterbench.github.io/"><img alt="Public Leaderboard" src="./assets/readme-leaderboard-badge.svg"></a>
  <a href="https://matterbench.github.io/"><img alt="109 Finalized Tasks" src="./assets/readme-tasks-badge.svg"></a>
  <img alt="Harbor 2-Container Format" src="./assets/readme-harbor-badge.svg">
  <img alt="Outcome-Only 0/1 Scoring" src="./assets/readme-scoring-badge.svg">
</p>

### Evaluating Autonomous AI Agents on Scientific Discovery Workflows in Materials Research

**MatterBench** is a containerized benchmark of **109 finalized research workflows** co-developed with collaborating research groups across **Tsinghua University**, **Peking University**, **UC Berkeley**, and **Shanghai AI Laboratory**. Spanning **11 material systems (`M1–M11`)** and **8 research activities (`T1–T8`)**, every task runs inside an isolated Harbor Linux sandbox and is graded under strict **Outcome-Only `0/1`** verification inside a separate networkless verifier container.

- **Public Leaderboard:** [https://matterbench.github.io/](https://matterbench.github.io/)
- **Benchmark Repository (`Private` during pre-release):** [MatterBench/MatterBench](https://github.com/MatterBench/MatterBench)

<p align="center">
  <img src="./assets/institutions-strip.png" width="880" alt="Collaborating Institutions: Tsinghua University, Peking University, UC Berkeley, and Shanghai AI Laboratory">
</p>

<p align="center">
  <img src="./assets/task-coverage.svg" width="880" alt="MatterBench 109-task coverage across M1-M11 material systems and T1-T8 research activities">
</p>

> **Anti-Contamination Policy:** Full task prompts, input datasets, reference solutions, and independent verifiers are maintained privately prior to public release. The public leaderboard exposes only scrubbed, taxonomy-indexed `0/1` evaluation results.
