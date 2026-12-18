# QAlexNet

When will a quantum computer solve a useful problem so convincingly that others change how they work? QAlexNet tracks evidence for that “AlexNet moment” in quantum computing.

## Latest report · December 17, 2026

**[17.12.2026 Helios cuts logical T gate errors as code distance rises report.pdf](reports/17.12.2026%20Helios%20cuts%20logical%20T%20gate%20errors%20as%20code%20distance%20rises%20report.pdf)** · 11 pages · 45 evidence records

A [December 16 preprint](https://arxiv.org/abs/2612.27134) reports that Helios cut logical T-gate errors by factors of 1.8 and 1.6 on two code layouts when distance increased from 3 to 5. The processor used measurement results to correct the calculation while it ran. In a separate 1,000-gate test, 79 of 100 runs finished and 55 passed.

**The open question is practical advantage.** Two classical studies from [December 10](https://arxiv.org/abs/2612.17283) and [December 15](https://arxiv.org/abs/2612.25068) recovered much of the signal in Google’s 65-qubit Quantum Echoes experiment. A persuasive advantage needs to survive comparisons with these newer methods at the same accuracy and total cost.

## Explore the evidence

| File | Contents |
| --- | --- |
| [Reports](reports/) | The PDF archive, with a dated file for each review |
| [Baseline](BASELINE.md) | The December 17 snapshot, measured results, caveats and primary sources |
| [Change log](CHANGELOG.md) | Dated updates in chronological order, newest at the bottom |
| [Milestone index](TRACKED_MILESTONES.md) | Permanent IDs, source links and publication status for deduplication |

## Four questions guide each review

1. **Logical qubits.** Do memory and gate errors fall with code distance? How many usable logical qubits and magic states remain after discarding failed attempts?
2. **Real-time decoding.** Can live hardware at distance 9 or higher keep up through drift, return decisions before each deadline and maintain logical accuracy?
3. **Modular hardware.** Can simultaneous links reach 0.1% error or less? Gate error, transfer error, optical loss and success probability are tracked separately.
4. **Practical advantage.** Does an independently checked result in chemistry, materials, optimization or physics beat competitive classical methods on the same task at the required accuracy?

## Review cycle

Every other Thursday from December 31, 2026, the review covers the preceding 14 days. Each report records new results, significant deployments, publication changes and corrections. A quiet period receives a dated PDF and a short log entry. Earlier reports stay intact.
