<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/matterbench-hero-dark.png">
    <img src="./assets/matterbench-hero-light.png" alt="MatterBench" width="920">
  </picture>
</p>

<p align="center">
  <a href="https://matterbench.github.io/"><img alt="Public Leaderboard" src="./assets/readme-leaderboard-badge.svg"></a>
  <a href="https://matterbench.github.io/"><img alt="112 Finalized Tasks" src="./assets/readme-tasks-badge.svg"></a>
  <img alt="Harbor 2-Container Format" src="./assets/readme-harbor-badge.svg">
  <img alt="Outcome-Only 0/1 Scoring" src="./assets/readme-scoring-badge.svg">
</p>

### Evaluating AI agents on materials science and chemistry research

**MatterBench** comprises **112 tasks** drawn from real research across **Tsinghua University**, **Peking University**, and **Shanghai AI Laboratory**. Tasks span **11 material systems (`M1–M11`)** and **8 research activities (`T1–T8`)**, running in isolated Harbor Linux containers with pass/fail (`0/1`) grading in separate networkless verifiers.

- **Public Leaderboard:** [https://matterbench.github.io/](https://matterbench.github.io/)
- **Benchmark Repository (`Private` during pre-release):** [MatterBench/MatterBench](https://github.com/MatterBench/MatterBench)

<p align="center">
  <img src="./assets/institutions-strip.png" width="900" alt="Collaborating Institutions: Tsinghua University, Peking University, and Shanghai AI Laboratory">
</p>

<p align="center">
  <img src="./assets/taxonomy-distribution.png" width="900" alt="MatterBench soft-label task coverage across 11 material systems (M1-M11) and 8 research activities (T1-T8)">
</p>

<p align="center">
  <img src="./assets/architecture-pipeline.png" width="900" alt="MatterBench Harbor Two-Container Evaluation Pipeline">
</p>

> **Anti-Contamination Policy:** Full task prompts, input datasets, reference solutions, and independent verifiers are maintained privately prior to public release. The public leaderboard exposes only scrubbed, taxonomy-indexed `0/1` evaluation results.
