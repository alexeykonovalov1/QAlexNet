# QAlexNet · December 17, 2026

[PDF report](reports/17.12.2026%20Helios%20cuts%20logical%20T%20gate%20errors%20as%20code%20distance%20rises%20report.pdf) · [Change log](CHANGELOG.md) · [Milestone index](TRACKED_MILESTONES.md)

## The strongest change is in live logical gates

On December 16, the Helios team reported that increasing code distance from 3 to 5 reduced errors in logical T gates by factors of 1.8 and 1.6 on two layouts. These gates require the processor to act on measurements during a calculation. That makes the result a stronger test of computation than storing a qubit alone. [Helios preprint](https://arxiv.org/abs/2612.27134)

**Verdict.** No application in this review demonstrated a durable, independently verified end-to-end advantage over the strongest relevant classical methods. The evidence changes which experiments to watch, but it does not support a calendar prediction.

An “AlexNet moment” here means a repeatable advantage on a useful problem that changes how people solve it. The result must survive independent checks, improved classical algorithms and a fair comparison of accuracy, time and total cost on new instances.

## Selected records and remaining gaps

| Pillar | Measured result | Remaining test |
| --- | --- | --- |
| Logical operations | d = 5 T-gate infidelity of 0.035% and 0.041% with live feedback [L04]. | Show the same scaling on many logical qubits, including entangling gates. |
| Live decoding | 550 ns at d = 3 on hardware [D02]. The 11.886 μs loop at d = 9 used emulation [D08]. | Run live at d ≥ 9 under drift with bounded queues and measured logical errors. |
| Modular links | Best IBM transfer error 0.71%, best remote CZ error 3.58% [M04]. | Reach ≤0.1% on concurrent links and disclose loss and success rate. |
| Practical advantage | Two classical methods challenge the 65-qubit Willow result [A01–A03]. | Keep a useful lead after independent tests at matched accuracy and full cost. |

**How to read the longest run.** For the distance-5 T gates, median individual Bootstrap decodes took 15 μs. Median gate execution took 402 ms on 4.8.8 and 358 ms on 6.6.6. A decoder call covers only part of a gate. The longest 6.6.6 test allowed six attempts per resource state. Its 55 successes among 79 completed shots give 69.6% conditional fidelity and 55 successes per 100 starts [L04, supplementary tables 5 and 8]. [Measurement tables](https://arxiv.org/pdf/2612.27134#page=31)

## Coverage and evidence

The review covers public evidence available on December 17, 2026, Pacific time. Dates refer to first public posting, identified revision, online publication or announcement. Peer-reviewed work uses the journal date when available. Some records use the latest estimates in a revised preprint. Status describes the primary evidence. A linked lab release provides context. Unindexed results may be missing.

The 45 entries count distinct measurements or challenges. One paper can support multiple entries. Figures are author-reported unless identified as calculations. Selected benchmarks use different codes, noise, retention and timing, so the table compares each with its own next test. No hardware or simulation was independently rerun for this review.

The search covered Nature, Science, PRX Quantum, other primary journals and conference papers, arXiv, laboratory releases, supplementary tables and published challenges. In a code written [[n,k,d]], n is the number of data qubits, k counts encoded qubits and d is the code distance. Higher distances generally allow more faults to be corrected. Hardware overhead also includes measurement qubits. A shot is one attempted run. Postselection discards runs based on measured checks.

## 1. Fault-tolerant logical qubits

### Logical errors fall during computation

A logical qubit uses multiple physical qubits to protect one unit of information. A larger code distance d should reduce logical errors if hardware quality is high enough.

#### L01 Willow crosses the surface-code threshold

2024-12-09 · Peer-reviewed · Nature · [DOI 10.1038/s41586-024-08449-y](https://doi.org/10.1038/s41586-024-08449-y)

Google measured 0.143 ± 0.003% logical error per correction cycle on a 101-qubit, d = 7 memory. Adding two units of distance cut error by a factor of 2.14 ± 0.02. Lifetime reached 2.4 ± 0.3 times that of the best physical qubit.

This established a benefit from adding hardware. The real-time run used d = 5. The d = 7 result measures storage.

#### L02 Helios prepares a 94-logical-qubit state

2026-02-25 · Preprint · [arXiv 2602.22211](https://arxiv.org/abs/2602.22211) · [Quantinuum lab report](https://www.quantinuum.com/blog/skinny-logic-quantum-codes-go-on-a-diet)

On 98 trapped ions, the team tested 48–94 encoded qubits. Quantinuum reports 94.9% fidelity for its best 94-qubit GHZ entangled state using the distance-2 Iceberg code.

This is evidence of wide entanglement with error detection. Some shots are discarded. The deeper, error-correcting tests use different encodings and smaller widths.

#### L03 Helios separates memory from gate performance

2026-10-16 · Preprint · [arXiv 2610.24077](https://arxiv.org/abs/2610.24077)

Color-code memory errors per cycle fell from 5.5 × 10⁻⁴ at d = 3 to 3.8 × 10⁻⁵ at d = 5 and 5 (+4/−2) × 10⁻⁶ at d = 7. The fitted suppression factor was 12 (+3/−2). Two-qubit Clifford error was (7 ± 3) × 10⁻⁵ per Clifford at d = 5.

The memory trend spans three distances. Decoding was offline and the gate benchmark stopped at d = 5, so the lowest number cannot be assigned to gates.

#### L04 Live logical T gates improve at distance 5

2026-12-16 · Preprint · [arXiv 2612.27134](https://arxiv.org/abs/2612.27134) · [Supplement, tables 5–8](https://arxiv.org/pdf/2612.27134)

Helios reduced T-gate entanglement infidelity from 6.39 × 10⁻⁴ at d = 3 to (3.5 ± 0.5) × 10⁻⁴ and 4.1 (+0.6/−0.5) × 10⁻⁴ on the d = 5 lattices 4.8.8 and 6.6.6. Suppression was 1.8× and 1.6× with real-time corrections.

The fits use 40, 80 and 160 gates. At 1,000 T gates on 6.6.6, 79 of 100 shots finished and 55 succeeded (69.6% of completions). Each long shot took about six minutes and 200,000 physical two-qubit gates. Median d = 5 decoder calls took 15 μs, versus 402 and 358 ms per gate.

> The next test is a multi-qubit algorithm that keeps this advantage as both depth and distance grow. Count every attempt, including failed resource preparation.

### Supplying gates and packing qubits

Magic states supply the non-Clifford operations needed for universal circuits. Quantum low-density parity-check codes, or qLDPC codes, aim to protect more qubits with less hardware.

#### L05 Neutral atoms distill logical magic states

2025-07-14 · Peer-reviewed · Nature · [DOI 10.1038/s41586-025-09367-3](https://doi.org/10.1038/s41586-025-09367-3) · [arXiv 2412.15165](https://arxiv.org/abs/2412.15165)

Five inputs yielded one candidate. With selection, fidelity rose from 95.1% to 99.4% at d = 3 and from 92.5% to 98.6% at d = 5.

This demonstrates purification at two distances. Success requires favorable measurement outcomes. The output values alone reveal little about factory throughput.

#### L06 Trapped-ion qLDPC memory reaches breakeven

2026-06-04 · Preprint · [arXiv 2606.06455](https://arxiv.org/abs/2606.06455)

A trapped-ion processor ran nine codes. One protected four logical qubits in 18 data qubits and showed up to 9× lower logical error than a similar earlier superconducting demonstration.

Some encoded lifetimes equaled or slightly exceeded physical lifetimes. The 9× comparison is across devices and cannot establish suppression with distance.

#### L07 Willow cultivates high-fidelity magic states

2026-10-15 · Peer-reviewed · Science · [DOI 10.1126/science.aee7961](https://doi.org/10.1126/science.aee7961) · [arXiv 2512.13908](https://arxiv.org/abs/2512.13908)

Cultivation and code switching gave a reported fidelity bound of at least 0.9999(1), a 40× reduction in error, while retaining 8% of attempts.

About 12.5 attempts per retained output at that yield makes production cost a central question. A prepared state still has to be consumed in a gate.

#### L08 A lattice-surgery transfer protects T states

2026-11-17 · Preprint · [arXiv 2611.22035](https://arxiv.org/abs/2611.22035)

On IBM Nighthawk, a d = 5 surface code retained T-state fidelity above 0.99 ten rounds after transfer at about 5% retention. The alternative grafting method fell below 0.95 at comparable retention.

A controlled comparison favors surgery after preparation. The reported 2 × 10⁻⁵ error at the injection angle measures a different stage. Selection remains costly.

#### L09 Bicycle codes move from memory to gates

2026-12-14 · Preprint · [arXiv 2612.22522](https://arxiv.org/abs/2612.22522)

A 36-qubit superconducting processor encoded four d = 4 logical qubits. Memory error was 5.83% per logical qubit per cycle. Six transversal Clifford operations added 1.17% per logical qubit per gate. Shifts and fold-Hadamard averaged 6.69% effective error.

A high-rate block can perform logic, but its memory cost dominates. This single distance cannot demonstrate a threshold.

> Compare factories by usable outputs per second at a specified error and total qubit count. For qLDPC, include ancillary qubits and the cost of moving information.

## 2. Real-time error correction

### What real-time feedback can do

Throughput measures how quickly each new round can enter the decoder. Latency measures how long a decision takes. A pipeline can accept new rounds while previous decisions are still in flight.

#### D01 Willow sustains a stream of measurements

2024-12-09 · Peer-reviewed · Nature · [DOI 10.1038/s41586-024-08449-y](https://doi.org/10.1038/s41586-024-08449-y)

At d = 5, real-time decoding averaged 63 μs of latency with 1.1 μs cycles for up to one million cycles. Roughly 57 new rounds fit in the time taken by an average decision.

This shows a sustained pipeline. A branch needing an immediate answer faces a different timing constraint. The d = 7 memory result belongs to L01.

#### D02 An FPGA returns a correction inside one cycle

2026-05-06 · Preprint · [arXiv 2605.04892](https://arxiv.org/abs/2605.04892)

A neural decoder on a field-programmable gate array took 124 ns. Total deterministic feedback latency was 550 ns in a 1.25 μs d = 3 superconducting cycle, or 44% of that cycle.

The experiment included corrections during non-Clifford circuits on physical hardware. Scaling the decoder and its wiring to larger distances remains open.

#### D03 Removing leakage during measurement

2026-09-21 · Peer-reviewed · PRX Quantum · [DOI 10.1103/y66v-988s](https://doi.org/10.1103/y66v-988s)

A superconducting reset protocol removed 98.4% of leakage while retaining 99.2% two-level readout assignment fidelity with zero additional readout time. Leakage-aware neural decoding improved memory and stability tests without postselection.

Qubits that leave their operating states can cause correlated errors. Clearing them during readout helps preserve cycle time. No d ≥ 9 adaptive feedback result follows.

#### D04 A GPU controls universal logic on Helios

2026-12-01 · Preprint · [arXiv 2612.02257](https://arxiv.org/abs/2612.02257)

A 98-ion processor used a [[30,8,3]] code and a GPU decoder. Across 61,428 calls in 31,600 shots, median processing took 1.17 ms, the 99th percentile 11.54 ms and the maximum 34.17 ms. Live Toffoli calls reached 13.14 ms at the 99th percentile.

Seven live decisions per Toffoli demonstrate adaptive computation. The aggregate includes final calls. The 40 ms reference measures a depth-one circuit. Individual branch deadlines vary. Distance is 3.

> At d ≥ 9, look for a continuous live run that records drift, recalibration, queue growth, deadline misses, error rates and the slowest decisions as well as the median.

### Which larger codes kept up?

Fast classical hardware can be tested before a matching quantum processor exists. The source of each measurement stream determines what the test establishes.

#### D05 An ASIC runs on fabricated silicon

2025-06-27 · Peer-reviewed · IEEE ISCAS · [DOI 10.1109/ISCAS56072.2025.11044096](https://doi.org/10.1109/ISCAS56072.2025.11044096) · [Chip measurements](https://www-vlsi.es.kit.ac.jp/thesis/papers/pdfs/ISCAS2025.pdf)

A 22 nm application-specific chip supported d = 15 and drew 0.16 mW at 10 MHz on synthetic inputs. At 1,275 clocks per decode, that implies 127.5 μs. The authors estimated 12.75 μs at 100 MHz.

This measures power on real silicon. The faster clock was a design estimate and the experiment used no live quantum feedback. Date refers to IEEE indexing.

#### D06 AlphaQubit 2 scales neural decoding

2025-12-08 · Preprint · [arXiv 2512.07737](https://arxiv.org/abs/2512.07737)

The March 11, 2026 revision reports accelerator throughput faster than 1 μs per cycle through surface-code d = 11 and color-code d = 9. The large-distance speed tests used simulated inputs.

This gives a plausible route to accurate high-throughput decoding. Hardware data through d = 7 and the larger synthetic tests answer separate questions. End-to-end latency is still needed.

#### D07 Parallel CPU windows reach distance 19

2026-08-04 · Preprint · [arXiv 2608.03948](https://arxiv.org/abs/2608.03948)

THQLink sustained one surface-code round per 1 μs through d = 19. Its network round trip averaged 2.944 μs with an extra 130 ns per hop.

Parallel work on a high-performance computing cluster could ease scaling. The network figure excludes parts of the feedback path. The benchmark does not show live d = 19 logical gates.

#### D08 Riverlane and Qblox close an emulated loop

2026-09-11 · Vendor announcement · [Riverlane technical report](https://www.riverlane.com/blog/riverlane-and-qblox-have-closed-a-full-real-time-qec-loop)

Controllers measured 6.886 μs round trip for Surface-17 at d = 3 and 11.886 μs for Surface-161 at d = 9, including readout integration and conditional correction.

Physical electronics met the vendors’ 20 μs target with emulated qubit measurements. A drifting processor would expose accuracy and latency risks absent here.

#### D09 A fast path reduces average latency

2026-12-06 · Preprint · [arXiv 2612.10090](https://arxiv.org/abs/2612.10090)

A d = 3 controller test used a 236 ns embedded path for all-zero ancillas and a CPU otherwise. Mean latency was 349 ns at 0.1% modeled physical error and 558 ns at 0.3%.

The speedup depends on how frequently a shot needs the slow path. This adaptive phase estimation workload ran without physical qubits.

> The d = 9 controller result and d = 19 CPU result address different parts of the problem. Neither certifies logical performance on a drifting d ≥ 9 processor.

## 3. Modular scaling and connectivity

### How close are links to 0.1% error?

The project target corresponds to 99.9% fidelity. For these comparisons, infidelity is 100% minus reported fidelity. Transfer, a remote gate and a heralded pair are different operations.

#### M01 Photonic chips exchange qubits

2025-02-26 · Peer-reviewed · Nature · [DOI 10.1038/s41586-025-08820-7](https://doi.org/10.1038/s41586-025-08820-7)

PsiQuantum reported 99.72 ± 0.04% chip-to-chip fidelity and 99.22 ± 0.12% fusion fidelity conditional on detection. Their central infidelities are 0.28% and 0.78%.

The interconnect is within a factor of 2.8 of the target on detected photons. Optical loss and repeated attempts still affect delivered throughput.

#### M02 A static coupler joins chiplets

2026-02-11 · Peer-reviewed · EPJ Quantum Technology · [DOI 10.1140/epjqt/s40507-026-00469-z](https://doi.org/10.1140/epjqt/s40507-026-00469-z) · [arXiv 2503.12603](https://arxiv.org/abs/2503.12603)

A carrier with four qubit modules supported a 100 ns controlled-Z (CZ) gate across two modules. Interleaved randomized benchmarking gave 0.7% gate error, seven times the target.

A direct gate benchmark tests a building block of modular computing. It covers a selected pair, leaving simultaneous operation across many boundaries unresolved.

#### M03 Microwaves connect separate refrigerators

2025-05-31 · Peer-reviewed · npj Quantum Information · [DOI 10.1038/s41534-025-01046-5](https://doi.org/10.1038/s41534-025-01046-5)

Two dilution refrigerators 6.6 m apart transferred squeezing up to 2.10 ± 0.02 dB. Distributed microwave entanglement reached negativity 0.501 ± 0.011.

This is a cross-cryostat quantum channel. Negativity measures entanglement and cannot be converted into a remote qubit gate error. The 0.1% comparison remains open.

#### M04 Four cables link two IBM processors

2026-10-21 · Preprint · [arXiv 2610.29986](https://arxiv.org/abs/2610.29986)

Two 120-qubit Nighthawk R1 modules shared four 80 cm links. Transfer fidelity averaged 99.00%, best 99.29 ± 0.07%. Remote CZ averaged 94.75%, best 96.42 ± 0.28%. Two adjacent links generated Bell pairs simultaneously.

This tests repeatability at processor scale. Mean transfer and CZ infidelities were 1.00% and 5.25%. Both modules shared a cryostat, so the result does not certify a gate between refrigerators.

> For IBM’s best links, transfer infidelity is 7.1 times the target and CZ infidelity is 35.8 times the target. These central estimates describe a single cryostat.

### Scaling the hardware around a link

Storage capacity, transport, and the number of simultaneous interactions answer different questions. A system-wide median can conceal the weakest links between chips.

#### M05 A large neutral-atom register stays coherent

2025-09-24 · Peer-reviewed · Nature · [DOI 10.1038/s41586-025-09641-4](https://doi.org/10.1038/s41586-025-09641-4)

A tweezer array held 6,100 atomic qubits with 12.6 ± 0.1 s coherence and 99.98952(1)% imaging survival.

The array offers space for data and helper qubits. Imaging survival says little about how many simultaneous entangling gates or logical cycles the array can execute.

#### M06 Ten optical time slots speed ion entanglement

2026-07-07 · Peer-reviewed · Physical Review Letters · [DOI 10.1103/9h14-sc8t](https://doi.org/10.1103/9h14-sc8t)

Over 1.2 km of fiber, ten temporal modes accelerated entanglement generation by 4.59×. Heralded ion-pair fidelity was 95.9 ± 1.5%.

Parallel attempts help offset optical loss. The central 4.1% pair infidelity is 41 times the target before conversion to a distributed gate.

#### M07 Two trapped-ion modules share error checks

2026-09-11 · Preprint · [arXiv 2609.13065](https://arxiv.org/abs/2609.13065)

A distributed [[2,1,1]] code detected phase flips in real time. Two remote parity checks enabled active correction on a shared Bell state. Prepared data Bell-state fidelity was 82.5 ± 1.5%.

This connects a photonic link to active correction. The extra checks cost fidelity at zero injected error, and the initial state fidelity measures more than link quality.

#### M08 A 108-qubit chiplet system improves

2026-11-10 · Vendor announcement · [Rigetti results](https://investors.rigetti.com/news-releases/news-release-details/rigetti-computing-reports-third-quarter-2026-financial-results)

Rigetti reported 99.5% median two-qubit gate fidelity on Cepheus-1-108Q, rising to 99.6% on 80 qubits and 99.7% on 50.

The full-system measurement tests integration. Its 0.5% median infidelity mixes gate types and locations. Separate inter-chip results are needed for the link target.

#### M09 Neutral atoms move between layers

2026-12-10 · Preprint · [arXiv 2612.17313](https://arxiv.org/abs/2612.17313)

In rubidium, 30 μm of axial transport preserved 98.5% of echo contrast. Strontium arrays achieved over 99.8% retention per atom during parallel interlayer block permutations, with over 95% layer-selective success.

Three-dimensional routing can reduce congestion. Contrast and survival came from separate species and neither measures an entangling gate.

> For scale-up claims, ask for a distribution of concurrent gate errors, the number of working links, their success rate and the cost of replacing lost atoms or photons.

## 4. Verifiable practical advantage

### Quantum Echoes faces two new tests

An out-of-time-order correlator tracks how a local disturbance spreads. An approximate classical calculation can challenge a speed claim when it recovers the requested observable within experimental uncertainty.

#### A01 Willow measures interference on 65 qubits

2025-10-22 · Peer-reviewed · Nature · [DOI 10.1038/s41586-025-09526-6](https://doi.org/10.1038/s41586-025-09526-6)

Google reported 2.1 hours of acquisition per circuit versus about 3.2 years estimated on Frontier for a tensor-network calculation, a roughly 13,000× comparison. The projected signal-to-noise ratio was 2–3.

This supplied a measurable physics benchmark. Frontier time was an estimate for a particular method. The scientific measurement can remain valid when cheaper approaches emerge.

#### A02 A coherent-core calculation recovers fluctuations

2026-12-10 · Preprint · [arXiv 2612.17283](https://arxiv.org/abs/2612.17283)

A classical method treated a small set of qubits coherently and approximated the rest with correlated fields. It achieved signal-to-noise ratio 2.24 against the 65-qubit second-order off-diagonal data.

Agreement in the projected experimental range weakens the original cost comparison. Finite averaging affects the metric. There is no claim of an exact wavefunction.

#### A03 A reduced register challenges the runtime gap

2026-12-15 · Preprint · [arXiv 2612.25068](https://arxiv.org/abs/2612.25068)

Across 50 Willow circuits, keeping 34 qubit histories gave correlation about 0.925 and signal-to-noise about 2.6. A separate 30-history calculation reached the expected correlation band in seconds per circuit on four GPUs.

Five cases differed by up to three experimental error bars at 43 histories. This is strong evidence against using the old estimate as a practical speed guarantee. It leaves accuracy on new circuits open.

#### A04 The same method tests two other echo claims

2026-12-15 · Preprint · [arXiv 2612.25068](https://arxiv.org/abs/2612.25068)

For IBM and Algorithmiq’s 56-qubit echo, the calculation grouped 35 kicked qubits and reached more than twice the experimental depth. At BlueQubit charge 50, the prediction lay within two combined standard deviations.

The challenge extends beyond one processor. It exploits observable structure and does not imply general efficient circuit sampling. This is a second benchmark from the A03 paper.

> Keep the circuits public and fix a target error in advance. Test unseen circuits, report outliers and charge the full cost of finding a useful approximation to each method.

### Where classical physics catches up

A useful observable can be easier to calculate than the full quantum state. Two cases show why benchmarks must specify the output, error tolerance, lattice and evolution time.

#### A05 D-Wave tests spin-glass dynamics

2025-03-12 · Peer-reviewed · Science · [DOI 10.1126/science.ado6285](https://doi.org/10.1126/science.ado6285) · [arXiv 2609.01719](https://arxiv.org/abs/2609.01719)

Advantage2 sampled quenches on two-, three- and infinite-dimensional graph families. Comparisons included 7 and 20 ns anneals and two-spin correlation errors. Matrix-product simulations became expensive with system width.

The task connects annealing to magnetic materials. Physical evolution time excludes sampling, control and readout. Subsequent work challenged how broadly the classical costs apply.

#### A06 Tensor networks beat selected annealer errors

2026-05-21 · Peer-reviewed · Science · [DOI 10.1126/science.adx2728](https://doi.org/10.1126/science.adx2728) · [arXiv 2503.05693](https://arxiv.org/abs/2503.05693) · [D-Wave response](https://www.dwavequantum.com/company/newsroom/press-release/d-wave-s-quantum-supremacy-result-stands)

Tindall and colleagues used an 8 × 8 cylinder, 20 disorder realizations and evolution bond dimension 32. With sufficient final bond dimension, their correlation error was below the annealer’s even at 20 ns.

Using the geometry of the lattice improved accuracy in a peer-reviewed test. D-Wave disputes extension to the hardest instances and the entire measurement set.

#### A07 Monte Carlo extends the spin-glass challenge

2026-09-01 · Preprint · [arXiv 2609.01719](https://arxiv.org/abs/2609.01719)

Time-dependent variational Monte Carlo approached final two-spin correlation errors on cylinder, three-dimensional dimer, diamond and biclique cases at 7 and 20 ns. A difficult biclique instance also showed close agreement.

The challenge now covers another method and more geometries. Agreement on selected correlations leaves full-distribution sampling and equal-cost scaling open.

#### A08 IBM and Qedma resolve driven magnetism

2026-07-27 · Preprint · [arXiv 2607.24937](https://arxiv.org/abs/2607.24937)

The Heron r3 experiment measured magnetization at percent-level precision on up to 74 qubits. Selected cycles were checked on H2 and Helios. Leading tensor networks failed to converge and Fugaku results depended on truncation.

This produced a physical inference about persistent oscillations. Different classical methods may still recover those observables even if direct time evolution fails.

#### A09 One GPU recovers late-time observables

2026-12-02 · Preprint · [arXiv 2612.04039](https://arxiv.org/abs/2612.04039)

For 51 and 74 qubits, a thermal approximation ran in under one hour on one GPU. The authors report agreement to 0.016 in magnetization and 0.008 in two correlators, about 3–4%. Patches up to 34 qubits recovered oscillations.

The result narrows the case for advantage in the prethermal window. A few percent agreement may miss finer effects. It does not match every time step at every required precision.

> Spin-glass and Floquet results provide physical information. A lasting advantage would require a regime in which classical approximations miss a scientifically important quantity by more than the allowed error.

### Verifying a sample is only half the test

A certificate can establish output quality while a circuit remains feasible to simulate. The doped line, undoped line and doped ring below are separate benchmark instances.

#### A10 The first doped line earns a certificate

2026-07-28 · Preprint · [arXiv 2607.25941v1](https://arxiv.org/abs/2607.25941v1)

IBM and partners used 97 physical qubits for a 70-qubit, depth-70 line circuit with 468 T gates. The 95% lower confidence bound on fidelity was 0.284 after syndrome selection.

Built-in checks add evidence for a classically difficult task. Its device-dependent certificate says little about classical runtime or practical use. This is the original version.

#### A11 Classical contraction checks the original line

2026-08-13 · Preprint · [arXiv 2608.13110](https://arxiv.org/abs/2608.13110)

A tensor-network calculation evaluated 2,051 amplitude batches in 37.3 minutes on 32 nodes with eight H100 GPUs each. The revised paper reports log-XEB 0.35034 with a 95% interval of 0.29763–0.40305.

The probabilities help check the output and lower the estimated classical cost. Evaluating given strings differs from generating fresh samples.

#### A12 A revised ring changes the sampling test

2026-09-02 · Preprint · [arXiv 2607.25941v3](https://arxiv.org/abs/2607.25941v3)

Version 3 used 76 physical qubits for a 64-qubit depth-73 circuit with 314 T gates. After selection the certified lower fidelity bound rose to 0.349 at 95% confidence.

The geometry and task changed. The higher bound cannot be interpreted as a hardware improvement on the same circuit. Compare with the ring in A13.

#### A13 Eight GPUs sample two posted instances

2026-11-24 · Preprint · [arXiv 2611.32757](https://arxiv.org/abs/2611.32757)

Qiu and colleagues reported ideal-distribution sampling for the undoped RGS70 line and certified fidelity at least 0.908 for the DCS64 ring, versus hardware’s 0.349 lower bound, in comparable or shorter time.

These samplers directly challenge tracker cases 151 and 245. The certificates differ, and neither case is the original 468-T line. The conclusions are instance-specific.

> Track each circuit version. A revised challenge with more early T gates may be harder. The November authors report that tracker entry 264 lowers the fidelity certificate to 0.162 while raising their contraction width to 61.

### What would count as practical utility?

These experiments supply application results or a more restricted kind of advantage. Each needs a comparison at the accuracy, scale and cost that matter to a user of the answer.

#### A14 Iron-sulfur chemistry approaches a reference

2026-11-12 · Vendor announcement · [Qunova results](https://qunovacomputing.com/news/148)

Qunova reported an 80-qubit IBM and Fugaku workflow for a 4Fe–4S cluster. Its extrapolated energy was −327.2482 ± 0.0007 hartree versus −327.2471 from density-matrix renormalization, a 0.0011 hartree difference.

The chemistry comparison has a concrete target. Classical input, extrapolation and end-to-end resources need independent accounting before inferring a speedup.

#### A15 Encoded optimization reaches a known target

2026-12-09 · Preprint · [arXiv 2612.14493](https://arxiv.org/abs/2612.14493)

Infleqtion encoded 30 logical qubits in 80 physical qubits. The sampling benchmark estimated 20.5% normalized linear cross-entropy fidelity. A synthetic nine-mortgage optimization reached 89.7% of the maximum payoff.

The workflow turns a logical sample into a scored solution. The small instance, discarded shots and missing equal-budget solver comparison leave utility unproven.

#### A16 A memory experiment certifies a restricted gain

2026-12-12 · Preprint · [arXiv 2612.20125](https://arxiv.org/abs/2612.20125)

A store-and-query test required at least 18.16 classical bits to match the score for 12 stored qubits after 8.32 μs. At 16.64 μs the bound fell to 11.84 bits.

An information bound avoids relying on slow simulation code. It assumes trusted isolation and accounts for heralding. It establishes no runtime or application cost advantage.

#### A17 Gauge dynamics reaches three dimensions

2026-12-15 · Preprint · [arXiv 2612.25299](https://arxiv.org/abs/2612.25299)

Helios represented a 4 × 4 × 2 matter lattice using 96 link qubits. Each added time step scheduled 512 two-qubit gates in 16 layers. The team followed flux loops and membrane decay.

Depth stayed fixed per step as volume grew in the proposed layout. Selected tensor-network checks support interpretation. A cost comparison for the same scientific precision is still needed.

#### A18 A spin-ice model tracks emergent monopoles

2026-12-16 · Preprint · [arXiv 2612.27222](https://arxiv.org/abs/2612.27222) · [Quantinuum lab report](https://www.quantinuum.com/blog/three-new-studies-cap-a-breakthrough-year-for-quantinuum)

A 96-qubit simulation on the 98-ion Helios processor tracked the separation of two effective magnetic charges on a three-dimensional lattice. The December 17 lab report describes both confined and unbound motion.

This offers a testable materials model. Observing excitations in a finite simulation does not establish a new elementary particle or an advantage over classical methods.

> The most convincing next evidence would be an independently repeated result that changes a scientific or operational decision, beats a tuned classical pipeline and keeps its lead on larger unseen cases.

## What would change this assessment?

- **Move the estimate closer** if a larger live processor reduces total failed runs on a universal workload as distance increases, or an application retains a cost advantage after independent replication.
- **Move it further out** if longer runs reveal an error floor, discarded attempts consume the gains from improved gates, or classical methods catch up at the required precision.
- **Keep separate clocks** for fault tolerance and practical advantage. A useful specialized simulator could earn a durable win before a large general-purpose fault-tolerant machine exists.

For every application comparison include calibration, data preparation, failed shots, mitigation, classical pre- and post-processing, and verification. Require the same uncertainty and distinguish data acquisition from wall-clock time. The 0.1% link target and d ≥ 9 live test are specific to this project.
