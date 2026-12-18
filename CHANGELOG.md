# QAlexNet change log

Append new dated sections at the end. Keep historical claims and link later corrections to their IDs. The next interval covers December 18–31, 2026, inclusive, in Pacific time.

## 2026-12-17 · Initial baseline

[Full snapshot](BASELINE.md) · [PDF report](reports/17.12.2026%20Helios%20cuts%20logical%20T%20gate%20errors%20as%20code%20distance%20rises%20report.pdf) · [45 tracked evidence records](TRACKED_MILESTONES.md)

- **Logical qubits · L01–L09.** [Helios, December 16](https://arxiv.org/abs/2612.27134) reduced T-gate error 1.8× and 1.6× going from distance 3 to 5. Of 100 attempts at the longest sequence, 79 completed and 55 succeeded.
- **Decoding · D01–D09.** [Live d = 3 FPGA feedback](https://arxiv.org/abs/2605.04892) took 550 ns. The [d = 9 loop](https://www.riverlane.com/blog/riverlane-and-qblox-have-closed-a-full-real-time-qec-loop) took 11.886 μs on emulated data. Sustained live d ≥ 9 feedback under drift remains unverified in this review.
- **Scaling · M01–M09.** [IBM’s four interconnects](https://arxiv.org/abs/2610.29986) had best transfer and remote CZ errors of 0.71% and 3.58%. Both exceed 0.1%.
- **Applications · A01–A18.** [December 10](https://arxiv.org/abs/2612.17283) and [December 15](https://arxiv.org/abs/2612.25068) classical results challenge the Willow speed comparison. No durable practical lead was verified across the reviewed applications.
