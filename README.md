---
title: SUTD Quantum Initiatives — Quantum Computing Roadmap
created: 2026-05-20
updated: 2026-06-05
status: draft
---

# SUTD Quantum Initiatives
## Quantum Computing Roadmap

> **A living document for everyone** — from absolute beginners to researchers entering specialized fields.
> Find your current level, start at the matching checkpoint, complete all checkpoints through the Launch Point, then branch into a specialized track.

---

## How to Use This Roadmap

```
[CP0] Absolute Beginner
  └─► [CP1] Math Prerequisites
        └─► [CP2] Linear Algebra  ◄── Most people start here
              └─► [CP3] Quantum Mechanics
                    └─► [CP4] Quantum Information & Computing
                          └─► [CP5] Quantum Algorithms
                                └─► [CP6] Quantum Programming
                                      └─► ══ LAUNCH POINT ══
                                                    │
         ┌──────────┬──────────────┬────────────────┼─────────────┬───────────────┐
         ▼          ▼              ▼                ▼             ▼               ▼
      Hardware   Algorithms     QML          Error Correction  Cryptography  Simulation
      & Eng.    & Complexity               & Fault Tolerance   & Security
      [T1]        [T2]         [T3]              [T12]            [T4]          [T7]
```

> Also available after the Launch Point: [T5 — Sensing & Metrology](#track-5--quantum-sensing--metrology) · [T6 — Networks & Communication](#track-6--quantum-networks--communication) · [T8 — Optics & Photonics](#track-8--quantum-optics--photonics) · [T9 — Foundations & Philosophy](#track-9--quantum-foundations--philosophy) · [T10 — Consciousness & Neuroscience](#track-10--quantum-consciousness--neuroscience) · [T11 — Industry & Ecosystem](#track-11--quantum-industry--ecosystem)

**Entry points by background:**

| Background | Start at |
|---|---|
| No STEM background | CP0 |
| High school / first-year undergrad | CP1 |
| Know calculus & vectors | CP2 |
| Physics major (QM done) | CP4 |
| CS major (algorithms background) | CP4 |
| Quantum researcher (theory done) | CP6 → Track |

---

## Table of Contents

**Foundation Phase** — complete in order

1. [CP0 — What Is Quantum Computing?](#checkpoint-0--what-is-quantum-computing) *(~1–2 weeks)*
2. [CP1 — Mathematical Prerequisites](#checkpoint-1--mathematical-prerequisites) *(~2–4 weeks)*
3. [CP2 — Linear Algebra ⭐](#checkpoint-2--linear-algebra-for-quantum-computing) *(~4–8 weeks)*
4. [CP3 — Quantum Mechanics Foundations](#checkpoint-3--quantum-mechanics-foundations) *(~3–5 weeks)*
5. [CP4 — Quantum Information & Computing](#checkpoint-4--quantum-information--computing) *(~6–8 weeks)*
6. [CP5 — Quantum Algorithms](#checkpoint-5--quantum-algorithms) *(~4–6 weeks)*
7. [CP6 — Quantum Programming](#checkpoint-6--quantum-programming) *(~3–4 weeks to first project)*
8. [★ Launch Point — Choose Your Track](#-launch-point--choose-your-track-)

**Specialized Tracks** — pick one or more after CP6

| Track | Track |
|---|---|
| [T1 — Hardware & Engineering](#track-1--quantum-hardware--engineering) | [T7 — Quantum Simulation](#track-7--quantum-simulation) |
| [T2 — Algorithms & Complexity Theory](#track-2--quantum-algorithms--complexity-theory) | [T8 — Quantum Optics & Photonics](#track-8--quantum-optics--photonics) |
| [T3 — Quantum Machine Learning](#track-3--quantum-machine-learning-qml) | [T9 — Foundations & Philosophy](#track-9--quantum-foundations--philosophy) |
| [T4 — Cryptography & Security](#track-4--quantum-cryptography--security) | [T10 — Consciousness & Neuroscience](#track-10--quantum-consciousness--neuroscience) |
| [T5 — Sensing & Metrology](#track-5--quantum-sensing--metrology) | [T11 — Industry & Ecosystem](#track-11--quantum-industry--ecosystem) |
| [T6 — Networks & Communication](#track-6--quantum-networks--communication) | [T12 — Error Correction & Fault Tolerance](#track-12--quantum-error-correction--fault-tolerance) |

---

## Using This GitHub Repository

This roadmap is designed to be used interactively on GitHub. Here is how to get the most out of it.

### Tracking Your Progress

**Option A — Fork and track locally (recommended)**
1. Click **Fork** (top-right on GitHub) to create your own copy of this repo
2. Clone your fork: `git clone https://github.com/<your-username>/quantum-roadmap.git`
3. Edit `README.md` and check off boxes as you complete resources — change `- [ ]` to `- [x]`
4. Commit and push: `git add README.md && git commit -m "cp2: complete linear algebra" && git push`
5. Your progress is version-controlled and visible on your profile activity graph

**Option B — Edit directly on GitHub**
In your forked copy, click the pencil icon (✏) on the README. GitHub renders `- [ ]` as interactive checkboxes — clicking them edits the file and auto-commits. No local setup needed.

### Navigating the Document

- Use the **Table of Contents** above for instant jumps to any checkpoint or track
- On GitHub, click the outline icon (☰, top-left of the README) to open the auto-generated document outline
- Use `Ctrl+F` / `Cmd+F` to search within the page for any topic or keyword

### Contributing

Found an error, dead link, or missing resource?
- **Small fix:** Submit a [Pull Request](https://github.com/popsukss/quantum-roadmap/pulls) directly
- **Discussion / suggestions:** Open an [Issue](https://github.com/popsukss/quantum-roadmap/issues)
- Keep the format consistent — checkboxes, section headers, and concise one-line descriptions per resource

---

## Foundation Phase

---

### ◆ Checkpoint 0 — What Is Quantum Computing?

**Who:** Anyone. No math needed. Just curiosity.

**Goal:** Build intuition before equations. Understand *why* quantum computing matters and what makes it different.

**Estimated time:** 1–2 weeks at ~5 hrs/week

#### Concepts
- [ ] Classical bits vs qubits
- [ ] Superposition (intuitive understanding)
- [ ] Entanglement (intuitive understanding)
- [ ] What kinds of problems quantum computers solve (and what they don't)
- [ ] Current state of quantum hardware (NISQ era)
- [ ] Key players: IBM, Google, IonQ, PsiQuantum, QuEra, Microsoft, AWS

#### Resources

**Videos**
- [ ] [IBM — What is Quantum Computing?](https://www.ibm.com/think/topics/quantum-computing) — short, clean overview
- [ ] [Kurzgesagt — Quantum Computers Explained](https://www.youtube.com/watch?v=JhHMJCUmq28)
- [ ] [3Blue1Brown — Quantum Computing playlist](https://www.youtube.com/c/3blue1brown)
- [ ] [Quantum to Cosmos — Perimeter Institute interactive scale](https://quantumtocosmos.ca/#/scale?value=14)

**Books (popular science)**
- [ ] *Quantum Computing: An Applied Approach* — Jack Hidary (Ch. 1, non-technical intro)
- [ ] *Computing with Quantum Cats* — John Gribbin
- [ ] *Quantum Computing Since Democritus* — Scott Aaronson (Ch. 1–3, accessible)

**Milestone:** Can explain to a friend what a qubit is, why superposition isn't just "50/50", and name two real-world applications quantum computers may solve.

---

### ◆ Checkpoint 1 — Mathematical Prerequisites

**Who:** Beginners without strong math background.

**Goal:** Acquire the mathematical toolkit needed for linear algebra. If you already know complex numbers, vectors, and basic probability — skip to CP2.

**Estimated time:** 2–4 weeks at ~5–8 hrs/week

#### Concepts
- [ ] **Complex numbers** — modulus, argument, Euler's formula $e^{i\theta} = \cos\theta + i\sin\theta$
- [ ] **Trigonometry** — sin, cos, unit circle
- [ ] **Basic set theory and functions**
- [ ] **Probability & statistics** — sample spaces, conditional probability, expectation
- [ ] **Summation notation** $\sum$, products $\prod$
- [ ] **Basic calculus** (partial credit — not strictly required but helpful for QM)

#### Resources

**Linear Algebra prereqs**
- [ ] [Khan Academy — Complex Numbers](https://www.khanacademy.org/math/precalculus/x9e81a4f98389efdf:complex)
- [ ] [Khan Academy — Probability](https://www.khanacademy.org/math/statistics-probability)
- [ ] [3Blue1Brown — Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) *(optional)*

**Milestone:** Can perform arithmetic with complex numbers, compute probability of events, and read $\sum_{i=0}^{n} a_i$ without confusion.

---

### ◆ Checkpoint 2 — Linear Algebra for Quantum Computing ⭐

**Who:** Anyone with CP1 (or equivalent math background).

**Critical checkpoint.** Quantum computing is almost entirely linear algebra. This is the most important foundation.

**Estimated time:** 4–8 weeks at ~8–10 hrs/week

#### Concepts

**Core Linear Algebra**
- [ ] Vectors and vector spaces over $\mathbb{C}$
- [ ] Linear combinations, span, basis, dimension
- [ ] Inner product, norm, orthogonality
- [ ] Matrices as linear maps
- [ ] Matrix multiplication, transpose, conjugate transpose (Hermitian adjoint $A^\dagger$)
- [ ] Determinant, trace, rank
- [ ] Eigenvalues and eigenvectors
- [ ] Hermitian matrices and their properties (real eigenvalues)
- [ ] Unitary matrices ($UU^\dagger = I$) — these ARE quantum gates
- [ ] Positive semi-definite matrices
- [ ] Spectral theorem (diagonalization of Hermitian matrices)

**Quantum-specific linear algebra**
- [ ] Dirac (bra-ket) notation: $|\psi\rangle$, $\langle\psi|$, $\langle\phi|\psi\rangle$, $|\phi\rangle\langle\psi|$
- [ ] Tensor products (Kronecker product) $|\psi\rangle \otimes |\phi\rangle = |\psi\phi\rangle$
- [ ] Hilbert spaces (finite-dimensional, for now)
- [ ] Projectors and projection-valued measures (PVMs)
- [ ] Spectral decomposition in bra-ket form

#### Resources

**Primary**
- [ ] [MIT OCW 18.06 — Gilbert Strang's Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) — free, complete course
- [ ] [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) — visual intuition first
- [ ] *Quantum Computing: An Applied Approach* — Hidary, Appendix on math
- [ ] Nielsen & Chuang — *Quantum Computation and Quantum Information* (Ch. 2 — The Postulates) — **the** textbook, available as PDF online

**Supplementary**
- [ ] [Quantum Country — Quantum Computing for the Very Curious](https://quantum.country/qcvc) — spaced repetition, free, interactive
- [ ] [Brilliant.org — Linear Algebra](https://brilliant.org/learn/quantum-computing/) *(paid but excellent)*

**Practice Problems**
- [ ] Compute $\langle 0 | H | 0 \rangle$ where $H$ is the Hadamard gate
- [ ] Show that $H \otimes H$ maps $|00\rangle$ to $\frac{1}{2}(|00\rangle + |01\rangle + |10\rangle + |11\rangle)$
- [ ] Prove that the eigenvalues of a Hermitian matrix are real

**Milestone:** Can write any 1-qubit or 2-qubit state in bra-ket notation, compute tensor products by hand, and identify whether a matrix is unitary.

---

### ◆ Checkpoint 3 — Quantum Mechanics Foundations

**Who:** Has completed CP2.

**Goal:** Understand the physical theory that quantum computing is built on.

**Estimated time:** 3–5 weeks at ~6–8 hrs/week

> Note: You do not need to solve the Schrödinger equation. You need the *postulates* and the *physical intuition*.

#### Concepts

**Postulates of Quantum Mechanics**
- [ ] State postulate — quantum states as unit vectors in Hilbert space
- [ ] Evolution postulate — unitary time evolution, Schrödinger equation
- [ ] Measurement postulate — Born rule, collapse, expectation values
- [ ] Composite systems postulate — tensor product structure

**Physical Concepts**
- [ ] Wave-particle duality
- [ ] Superposition principle
- [ ] Quantum interference (double-slit)
- [ ] Entanglement — definition, non-separability
- [ ] No-cloning theorem
- [ ] Heisenberg uncertainty principle $\Delta x \Delta p \geq \hbar/2$
- [ ] Spin-1/2 systems (the physical qubit!)
- [ ] Bloch sphere representation

#### Resources

**Primary**
- [ ] *Quantum Mechanics: The Theoretical Minimum* — Leonard Susskind & Art Friedman (most accessible rigorous intro)
- [ ] [Susskind's Theoretical Minimum lectures — YouTube](https://www.youtube.com/watch?v=2h1E3YJMKfA) — free Stanford lectures
- [ ] Nielsen & Chuang — Ch. 2 (postulates of QM section)

**Supplementary**
- [ ] *Introduction to Quantum Mechanics* — David Griffiths (standard undergrad textbook, more mathematical)
- [ ] [Perimeter Institute PSI Online — Quantum Theory](https://psi-online.perimeterinstitute.ca/collections) — graduate-level, free
- [ ] [PhysicsForums — Quantum Mechanics subforum](https://www.physicsforums.com/) — for specific questions

**Milestone:** Can state the four postulates from memory, describe what measurement does to a quantum state, and draw/interpret the Bloch sphere.

---

### ◆ Checkpoint 4 — Quantum Information & Computing

**Who:** Has completed CP2 and CP3 (or has equivalent physics background).

**Goal:** Translate quantum mechanics into the language of quantum computation. This is where theory meets the computer science.

**Estimated time:** 6–8 weeks at ~8–10 hrs/week

#### Concepts

**Qubits & Multi-qubit Systems**
- [ ] Single qubit: $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$, normalization $|\alpha|^2 + |\beta|^2 = 1$
- [ ] Computational basis $\{|0\rangle, |1\rangle\}$ vs other bases
- [ ] Bloch sphere — poles, equator, what rotations mean
- [ ] Multi-qubit states — product states vs entangled states
- [ ] Bell states: $|\Phi^+\rangle, |\Phi^-\rangle, |\Psi^+\rangle, |\Psi^-\rangle$

**Quantum Gates**
- [ ] Pauli gates: $X, Y, Z$ (bit flip, phase flip, both)
- [ ] Hadamard gate $H$ — creates superposition
- [ ] Phase gates: $S, T$
- [ ] Rotation gates: $R_x(\theta), R_y(\theta), R_z(\theta)$
- [ ] CNOT gate — controlled-NOT, entangling gate
- [ ] Toffoli gate (CCNOT) — universal for classical computing
- [ ] Universal gate sets (e.g., $\{H, T, CNOT\}$)

**Quantum Circuits**
- [ ] Circuit diagrams — reading and writing
- [ ] Ancilla qubits and auxiliary systems
- [ ] Circuit depth, width, gate count
- [ ] Reversibility of quantum circuits

**Quantum Information Theory**
- [ ] Density matrices $\rho = |\psi\rangle\langle\psi|$ (pure states) and mixed states
- [ ] Partial trace and reduced density matrices
- [ ] Von Neumann entropy $S(\rho) = -\text{Tr}(\rho \log \rho)$
- [ ] Fidelity between quantum states
- [ ] Quantum channels (CPTP maps, Kraus operators)
- [ ] No-cloning and no-deleting theorems
- [ ] Quantum teleportation protocol

**Quantum Error & Noise (Intro)**
- [ ] Decoherence — $T_1$ (relaxation), $T_2$ (dephasing)
- [ ] Bit-flip and phase-flip error channels
- [ ] NISQ era — what it means, implications
- [ ] Basic error correction concepts (3-qubit bit-flip code)

#### Resources

**Primary**
- [ ] *Quantum Computation and Quantum Information* — Nielsen & Chuang (Ch. 1–4, 8) — **the bible**
- [ ] [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en) — free, structured, official IBM curriculum
- [ ] [Qiskit Textbook](https://github.com/Qiskit/textbook) — free, hands-on, code-alongside

**Supplementary**
- [ ] [Quantum Country — Quantum Computing](https://quantum.country/qcvc) — spaced repetition learning
- [ ] *An Introduction to Quantum Computing* — Kaye, Laflamme & Mosca (free PDF available)
- [ ] [Preskill's Lecture Notes — Quantum Information (Ch. 1–5)](https://www.theory.caltech.edu/~preskill/ph219/) — graduate level but freely available

**Milestone:** Can draw the quantum teleportation circuit, explain why CNOT + single-qubit gates are universal, compute the density matrix of a mixed state, and implement a Bell state preparation circuit.

---

### ◆ Checkpoint 5 — Quantum Algorithms

**Who:** Has completed CP4.

**Goal:** Understand the core algorithmic techniques that give quantum computers their power, and develop intuition for *why* quantum speedups exist.

**Estimated time:** 4–6 weeks at ~8 hrs/week

> The foundational oracle algorithms (Deutsch, Deutsch-Jozsa, Bernstein-Vazirani, Simon) are introduced here but studied in full depth — including query complexity lower bounds — in [Track 2](#track-2--quantum-algorithms--complexity-theory).

#### Concepts

**Core Techniques**
- [ ] **Quantum Fourier Transform (QFT)** — quantum analog of DFT; foundation of most exponential speedups
- [ ] **Phase Estimation (QPE)** — extracts eigenvalues; used in Shor's, HHL, quantum chemistry, and more
- [ ] **Amplitude Amplification** — generalization of Grover's; the engine behind quadratic speedups

**Major Algorithms**
- [ ] **Grover's algorithm** — quadratic speedup for unstructured search $O(\sqrt{N})$
- [ ] **Shor's algorithm** — polynomial factoring, breaks RSA
  - Order finding via QPE
  - Classical reduction to factoring
- [ ] **HHL algorithm** — linear systems, exponential speedup (with caveats)
- [ ] **QAOA** — Quantum Approximate Optimization Algorithm (near-term)
- [ ] **VQE** — Variational Quantum Eigensolver (near-term)
- [ ] **Quantum walks** — search and simulation

**Complexity & What Speedups Mean**
- [ ] P, NP, BPP review
- [ ] BQP — bounded-error quantum polynomial time
- [ ] QMA — quantum analog of NP
- [ ] Oracle separations and what they mean
- [ ] Quantum advantage vs quantum supremacy

> For deeper complexity theory — query complexity lower bounds, QIP = PSPACE, quantum de Finetti — see [Track 2](#track-2--quantum-algorithms--complexity-theory).

**Quantum State Estimation & Tomography**
- [ ] **Quantum state tomography (QST)** — reconstruct $\rho$ from repeated measurements; cost scales as $4^n$ — exponential in qubits
- [ ] **Quantum process tomography (QPT)** — characterize a quantum channel $\mathcal{E}$; essential for gate calibration
- [ ] **Randomized benchmarking (RB)** — efficient, noise-robust gate fidelity estimation; standard in hardware labs
- [ ] **Classical shadows** (Huang, Kueng, Preskill 2020) — estimate many observables with $O(\log M)$ measurements; near-optimal
- [ ] **Why tomography is hard** — full QST requires exponential resources; hardness is a fundamental limit, not a practical shortcoming
- [ ] **Shadow tomography** (Aaronson) — information-theoretic lower bounds on how many copies are needed to learn properties of $\rho$
- [ ] Connection to hardware: tomography errors reveal miscalibrated gates, crosstalk, and coherent errors before they corrupt algorithm output

#### Resources

**Primary**
- [ ] Nielsen & Chuang — Ch. 5–6
- [ ] *Quantum Computing Since Democritus* — Scott Aaronson (Ch. 9–15, deep insight)
- [ ] [Aaronson's Lecture Notes (CS 378)](https://www.scottaaronson.com/qclec.pdf) — free
- [ ] [Quantum Algorithm Zoo](https://quantumalgorithmzoo.org/) — catalogue of all known quantum algorithms

**Tomography & Benchmarking**
- [ ] Nielsen & Chuang — Ch. 8 (quantum operations and process tomography)
- [ ] [Huang, Kueng, Preskill — Predicting Many Properties of a Quantum System from Very Few Measurements](https://arxiv.org/abs/2002.08953) — classical shadows paper
- [ ] [Preskill — Lecture Notes Ch. 3](https://www.theory.caltech.edu/~preskill/ph219/) — quantum noise and tomography
- [ ] [Emerson et al. — Scalable Noise Estimation with Random Unitary Operators](https://arxiv.org/abs/quant-ph/0503243) — randomized benchmarking

**Supplementary**
- [ ] [Preskill's Lecture Notes — Ch. 6](https://www.theory.caltech.edu/~preskill/ph219/)
- [ ] [Coles et al. — Quantum Algorithm Implementations for Beginners](https://arxiv.org/abs/1804.03719) — hands-on arXiv paper

**Milestone:** Can implement Grover's algorithm from scratch, explain the structure of Shor's algorithm (both quantum and classical parts), place BQP correctly in the complexity hierarchy, and explain why full state tomography is exponentially hard and what classical shadows improve.

---

### ◆ Checkpoint 6 — Quantum Programming

**Who:** Has completed CP4 (CP5 helpful but not required to begin).

**Goal:** Write, simulate, and run real quantum circuits on actual quantum hardware.

**Estimated time:** 3–4 weeks to first hardware run; ongoing as you build more projects

#### Concepts

**Quantum Software Frameworks**
- [ ] **Qiskit** (IBM) — most widely used, largest community
- [ ] **PennyLane** (Xanadu) — best for quantum ML, differentiable programming
- [ ] **Cirq** (Google) — hardware-level control, good for research
- [ ] **Q#** (Microsoft) — functional quantum language
- [ ] **Braket SDK** (AWS) — cloud-agnostic access

**Core Skills**
- [ ] Build and simulate quantum circuits
- [ ] Understand transpilation (mapping to native gates)
- [ ] Run on real hardware via IBM Quantum Network / AWS Braket / Azure Quantum
- [ ] Read and interpret measurement histograms
- [ ] Handle noise and shot noise
- [ ] Implement Grover's algorithm in code
- [ ] Run VQE with a simple Hamiltonian

**Real Hardware Access**
- [ ] [IBM Quantum Network](https://quantum.cloud.ibm.com/) — free access to real quantum computers
- [ ] [AWS Braket](https://aws.amazon.com/braket/) — access to IonQ, Rigetti, OQC
- [ ] [Azure Quantum](https://azure.microsoft.com/en-us/solutions/quantum-computing/) — Quantinuum, IonQ
- [ ] [Google Quantum AI](https://quantumai.google/) — research access

#### Resources

**Qiskit**
- [ ] [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en) — official, free, structured curriculum
- [ ] [Qiskit GitHub](https://github.com/Qiskit/qiskit)

**PennyLane**
- [ ] [PennyLane Tutorials](https://pennylane.ai/quantum-computing) — excellent interactive tutorials
- [ ] [PennyLane Codebook](https://pennylane.ai/codebook/) — structured learning path
- [ ] [PennyLane GitHub](https://github.com/PennyLaneAI/pennylane)

**Cirq**
- [ ] [Cirq Documentation & Tutorials](https://quantumai.google/cirq/experiments)

#### Projects to build
- [ ] Bell state preparation and measurement
- [ ] Bernstein-Vazirani implementation
- [ ] Grover's algorithm (2–3 qubits)
- [ ] VQE for $H_2$ molecule ground state energy
- [ ] Quantum teleportation with mid-circuit measurement

**Milestone:** Has run a self-written quantum circuit on real IBM hardware, implemented at least one full algorithm end-to-end, and can interpret noise effects in measurement results.

---

## ═══════════════════════════════════════
## ★ LAUNCH POINT — Choose Your Track ★
## ═══════════════════════════════════════

> You have completed CP0–CP6. You understand qubits, gates, circuits, information theory, key algorithms, and quantum programming. You are now ready to specialize.

---

## Specialized Tracks

---

### Track 1 — Quantum Hardware & Engineering

**For:** Physicists and engineers who want to *build* quantum computers.

**Career paths:** Quantum hardware engineer, experimental physicist, cryogenics engineer, quantum control engineer, fab engineer.

#### Sub-tracks by modality

| Modality | Key Players | Physical qubit |
|---|---|---|
| Superconducting | IBM, Google, Rigetti | Josephson junction circuits, ~mK temperatures |
| Trapped Ion | IonQ, Quantinuum (Honeywell) | Laser-cooled ions in RF traps |
| Photonic | PsiQuantum, Xanadu | Photons, room-temperature possible |
| Neutral Atom | QuEra, Pasqal | Tweezer arrays of atoms |
| Spin Qubit | Intel, Delft | Electron spin in quantum dots |
| Topological | Microsoft | Non-Abelian anyons, Majorana fermions |

#### Core Topics
- [ ] Josephson junctions and superconducting circuit QED
- [ ] Decoherence mechanisms: $T_1, T_2, T_2^*$
- [ ] Quantum error correction — stabilizer codes, surface codes, color codes
- [ ] Fault-tolerant quantum computing (threshold theorem)
- [ ] Quantum control theory — pulse-level control, optimal control
- [ ] Readout and measurement techniques
- [ ] Cryogenic systems and dilution refrigerators
- [ ] Quantum hardware characterization: randomized benchmarking, tomography

#### Resources
- [ ] [Krantz et al. — A Quantum Engineer's Guide to Superconducting Qubits](https://arxiv.org/abs/1904.06560) — comprehensive review
- [ ] [Brylinski & Chen — Mathematics of Quantum Computation] *(theory)*
- [ ] [Gottesman — Stabilizer Codes and Quantum Error Correction](https://arxiv.org/abs/quant-ph/9705052) — PhD thesis, free
- [ ] [Preskill — Lecture Notes Ch. 7 (Error Correction)](https://www.theory.caltech.edu/~preskill/ph219/)
- [ ] *Quantum Error Correction: An Introductory Guide* — Devitt, Munro & Nemoto — arXiv:0905.2794
- [ ] [IBM Quantum Hardware Documentation](https://quantum.cloud.ibm.com/computers)
- [ ] [Perimeter Institute PSI Online — Condensed Matter](https://psi-online.perimeterinstitute.ca/collections) — graduate lectures, free

---

### Track 2 — Quantum Algorithms & Complexity Theory

**For:** Theorists, mathematicians, and CS researchers.

**Career paths:** Quantum algorithm researcher, complexity theorist, quantum software scientist at Google/IBM/AWS.

> **Difficulty gradient:** Part A is accessible after CP5. Part B requires comfort with mathematical proofs. Part C is research-level — expect to spend months, not weeks.

#### Core Topics

**Part A — Foundational Oracle Algorithms** *(accessible after CP5)*
- [ ] Deutsch's algorithm — 1 query vs 2 classical; simplest quantum speedup
- [ ] Deutsch-Jozsa — exponential query advantage; illustrates quantum parallelism
- [ ] Bernstein-Vazirani — linear to 1 query; foundation for quantum linear algebra speedups
- [ ] Simon's algorithm — exponential speedup via hidden subgroup; direct ancestor of Shor's algorithm
- [ ] Focus on *why* each algorithm works, not just implementing it — the structural reason is the lesson

**Part B — Intermediate: Algorithms & Structure** *(requires mathematical maturity)*
- [ ] Hidden subgroup problem (HSP) — unifying framework behind Shor's, Simon's, and Bernstein-Vazirani
- [ ] Advanced quantum algorithms: HHL, quantum walks, QML primitives
- [ ] Classical simulation of quantum circuits: stabilizer formalism, MPS, tensor networks
- [ ] Quantum advantage and NISQ complexity

**Part C — Advanced: Complexity Theory** *(research-level)*
- [ ] Query complexity lower bounds — polynomial method and adversary method
- [ ] Quantum complexity classes: QMA, QPCP conjecture, QMA-hardness
- [ ] Communication complexity in quantum settings
- [ ] Interactive proof systems: QIP = PSPACE
- [ ] Quantum de Finetti theorem

#### Resources
- [ ] [Aaronson — Quantum Computing Since Democritus](https://www.scottaaronson.com/democritus/) *(book — covers Parts A & B)*
- [ ] [Aaronson's Blog — Shtetl-Optimized](https://scottaaronson.blog/) — cutting-edge theory commentary
- [ ] [Watrous — Theory of Quantum Information](https://cs.uwaterloo.ca/~watrous/TQI/) — free, rigorous, complete *(Part C)*
- [ ] [Bravyi, Gosset, König — Quantum advantage with shallow circuits](https://arxiv.org/abs/1704.00690)
- [ ] [Quantum Algorithm Zoo](https://quantumalgorithmzoo.org/)

---

### Track 3 — Quantum Machine Learning (QML)

**For:** CS/ML researchers, data scientists, and AI engineers interested in quantum-classical hybrid systems.

**Career paths:** QML researcher, quantum software engineer, hybrid algorithm developer.

#### Core Topics
- [ ] Variational Quantum Algorithms (VQA) framework
- [ ] **VQE** — ground state estimation
- [ ] **QAOA** — combinatorial optimization
- [ ] Quantum Neural Networks (QNNs) — parametrized quantum circuits
- [ ] Barren plateaus — why deep QNNs fail to train
- [ ] Quantum kernel methods — SVM with quantum feature maps
- [ ] Data loading problem (amplitude encoding, basis encoding)
- [ ] Classical simulability — when is QML useful?
- [ ] Hybrid classical-quantum training loops
- [ ] Quantum generative models (QGAN, born machines)

#### Resources
- [ ] [PennyLane QML Tutorials](https://pennylane.ai/quantum-computing) — best practical resource, free
- [ ] [PennyLane Codebook](https://pennylane.ai/codebook/)
- [ ] *Machine Learning with Quantum Computers* — Schuld & Petruccione (Springer, 2nd ed.)
- [ ] [Cerezo et al. — Variational Quantum Algorithms](https://arxiv.org/abs/2012.09265) — review paper
- [ ] [McClean et al. — Barren Plateaus](https://arxiv.org/abs/1803.11173) — key paper
- [ ] [Biamonte et al. — Quantum Machine Learning](https://arxiv.org/abs/1611.09347) — Nature paper, seminal

#### Practical Projects
- [ ] Train a VQE to find ground state of $H_2$ using PennyLane
- [ ] Implement QAOA on Max-Cut problem
- [ ] Build a quantum kernel SVM on a toy dataset
- [ ] Reproduce a barren plateau experiment

---

### Track 4 — Quantum Cryptography & Security

**For:** Security researchers, cryptographers, and those working on post-quantum migration.

**Career paths:** Quantum security researcher, post-quantum cryptography engineer, government/defense analyst.

#### Core Topics

**Quantum Cryptography (using quantum)**
- [ ] Quantum Key Distribution (QKD) — information-theoretic security
- [ ] **BB84 protocol** — original QKD, photon polarization
- [ ] **E91 protocol** — entanglement-based QKD
- [ ] B92 protocol
- [ ] Continuous-variable QKD
- [ ] Device-independent QKD
- [ ] Security proofs (composable security, Shor-Preskill proof)
- [ ] Quantum random number generation (QRNG)

**Post-Quantum Cryptography (defending against quantum)**
- [ ] Threat model: Shor breaks RSA and ECC, Grover weakens AES/SHA
- [ ] Lattice-based cryptography (CRYSTALS-Kyber, CRYSTALS-Dilithium)
- [ ] Hash-based signatures (SPHINCS+)
- [ ] Code-based cryptography (McEliece)
- [ ] NIST PQC Standardization — finalized standards (2024)
- [ ] Hybrid classical-PQC schemes
- [ ] Migration strategies for existing systems

#### Resources
- [ ] [NIST PQC Project](https://csrc.nist.gov/projects/post-quantum-cryptography) — official standards, free
- [ ] *Quantum Cryptography and Secret-Key Distillation* — Gisin, Ribordy, Tittel, Zbinden — Rev. Mod. Phys.
- [ ] [Shor & Preskill — Simple Proof of Security of the BB84 Protocol](https://arxiv.org/abs/quant-ph/0003004)
- [ ] [PQCrypto conference papers](https://pqcrypto.org/)
- [ ] Bernstein & Lange — *Post-Quantum Cryptography* (Springer, ISBN 978-3-540-88701-0)

---

### Track 5 — Quantum Sensing & Metrology

**For:** Experimental physicists, engineers in precision measurement, defense/geophysical applications.

**Career paths:** Quantum sensing researcher, atomic clock engineer, quantum gravimetry specialist, medical imaging.

#### Core Topics
- [ ] Quantum Fisher information and Cramér-Rao bound
- [ ] Heisenberg limit vs standard quantum limit
- [ ] Ramsey interferometry — atomic clocks, atomic sensors
- [ ] Mach-Zehnder interferometry
- [ ] **Nitrogen-vacancy (NV) centers** — magnetometry at nanoscale
- [ ] Optomechanical sensors
- [ ] Quantum gravimetry — Mach-Zehnder atom interferometer
- [ ] Quantum imaging — ghost imaging, super-resolution
- [ ] Squeezed light in gravitational wave detection (LIGO)

#### Resources
- [ ] [Degen, Reinhard & Cappellaro — Quantum Sensing](https://arxiv.org/abs/1611.02427) — comprehensive review, free
- [ ] [Giovannetti, Lloyd & Maccone — Quantum-Enhanced Measurements](https://arxiv.org/abs/quant-ph/0412078)
- [ ] [LIGO Scientific Collaboration — Quantum noise reduction papers](https://ligo.org/)
- [ ] [Wineland Nobel Lecture — Ion traps and quantum metrology](https://www.nobelprize.org/prizes/physics/2012/wineland/lecture/)

#### Practical Projects
- [ ] Derive the quantum Cramér-Rao bound for phase estimation with $n$ qubits and verify the Heisenberg scaling
- [ ] Simulate Ramsey interferometry with shot noise in Python — plot signal-to-noise vs interrogation time
- [ ] Model NV center magnetometry: compute sensitivity from spin coherence time $T_2$ and contrast
- [ ] Reproduce a squeezed-state phase sensitivity calculation showing noise below the standard quantum limit

---

### Track 6 — Quantum Networks & Communication

**For:** Network engineers, researchers in distributed quantum computing, quantum internet architects.

**Career paths:** Quantum network researcher, quantum memory engineer, quantum repeater designer.

#### Core Topics
- [ ] Quantum teleportation (rigorous treatment)
- [ ] Entanglement swapping — extending range
- [ ] Quantum repeaters — Briegel-Dür-Cirac-Zoller scheme
- [ ] Quantum memory — rare-earth crystals, atomic ensembles
- [ ] Entanglement purification and distillation
- [ ] Quantum network protocols — link layer, network layer
- [ ] Quantum internet architecture
- [ ] Measurement-device-independent QKD in networks
- [ ] Satellite QKD (Micius satellite results)

#### Resources
- [ ] [Wehner, Elkouss & Hanson — Quantum Internet: A Vision for the Road Ahead](https://www.science.org/doi/10.1126/science.aam9288) — Science paper, seminal
- [ ] [Kimble — The Quantum Internet](https://www.nature.com/articles/nature07127)
- [ ] [Quantum Internet Alliance (QIA)](https://qia.eu/)
- [ ] [NetSQUID — Network Quantum Simulator](https://netsquid.org/) — simulation toolkit
- [ ] [QuTech Academy](https://qutechacademy.nl/) — free online courses on quantum networks

#### Practical Projects
- [ ] Implement BB84 protocol with intercept-resend attack in Python — compute QBER as a function of eavesdropping rate
- [ ] Simulate entanglement swapping: two Bell pairs → one shared Bell pair across three nodes
- [ ] Model quantum repeater chain fidelity vs distance and distillation rounds in NetSQUID
- [ ] Estimate raw key rate vs distance for satellite QKD using the PLOB bound

---

### Track 7 — Quantum Simulation

**For:** Chemists, materials scientists, and physicists using quantum computers to simulate nature.

**Career paths:** Quantum chemistry researcher, pharma/drug discovery, materials scientist, condensed matter physicist.

#### Core Topics
- [ ] Second quantization — creation/annihilation operators
- [ ] Fermionic Hamiltonians — electronic structure problem
- [ ] Molecular Hamiltonians in first quantization
- [ ] **Jordan-Wigner transformation** — map fermions to qubits
- [ ] **Bravyi-Kitaev transformation** — more efficient encoding
- [ ] VQE for molecular ground states
- [ ] Trotterization — simulating time evolution
- [ ] Quantum phase estimation for energy levels
- [ ] Classically hard molecules: FeMoco, cytochrome P450
- [ ] Quantum simulation of condensed matter models (Hubbard, Ising)

#### Resources
- [ ] [Aspuru-Guzik et al. — Simulated Quantum Computation of Molecular Energies](https://www.science.org/doi/10.1126/science.1113479) — first quantum chemistry paper
- [ ] [McArdle et al. — Quantum Computational Chemistry](https://arxiv.org/abs/1808.10402) — review, free
- [ ] [PennyLane Quantum Chemistry Tutorials](https://pennylane.ai/quantum-computing) — hands-on
- [ ] [Qiskit Nature](https://github.com/qiskit-community/qiskit-nature) — quantum chemistry in Qiskit
- [ ] *The Wigner Function in Science and Technology* — (for phase space methods)

#### Practical Projects
- [ ] VQE for $H_2$ ground state energy using Qiskit Nature or PennyLane — compare to exact diagonalization
- [ ] Manually apply Jordan-Wigner transform to a 4-mode fermionic Hamiltonian and verify qubit operator form
- [ ] Trotterize the transverse-field Ising model, run on simulator, compare fidelity vs Trotter step count
- [ ] Estimate qubit and T-gate count for simulating FeMoco at chemical accuracy using resource estimation tools

---

### Track 8 — Quantum Optics & Photonics

**For:** Optical physicists, photonic engineers, experimental quantum information.

**Career paths:** Quantum photonics researcher, integrated photonics engineer, fiber quantum communication.

#### Core Topics
- [ ] Quantization of the electromagnetic field
- [ ] Fock states (photon number states) $|n\rangle$
- [ ] Coherent states $|\alpha\rangle$ — closest to classical light
- [ ] Squeezed states — below standard quantum limit in one quadrature
- [ ] Beam splitters as quantum gates
- [ ] Linear optical quantum computing (KLM theorem)
- [ ] Continuous-variable (CV) quantum computing
- [ ] Single-photon sources and detectors (SNSPD)
- [ ] Photonic integrated circuits (PICs)
- [ ] Boson sampling — quantum advantage demonstration

#### Resources
- [ ] [Coursera — Quantum Optics 1: Single Photons](https://www.coursera.org/learn/quantum-optics-single-photon) — free audit, excellent course
- [ ] *Introductory Quantum Optics* — Gerry & Knight (Cambridge) — standard textbook
- [ ] *Quantum Optics: An Introduction* — Mark Fox
- [ ] Leonhardt — *Measuring the Quantum State of Light* (Cambridge University Press)
- [ ] [KLM Paper — Knill, Laflamme, Milburn — A Scheme for Efficient Quantum Computation with Linear Optics](https://www.nature.com/articles/35051009)

#### Practical Projects
- [ ] Simulate the Hong-Ou-Mandel effect: two-photon input to a 50/50 beam splitter, show photon bunching in Fock basis
- [ ] Model squeezed state generation: compute quadrature variances and verify one is below shot noise
- [ ] Run a boson sampling circuit in Strawberry Fields (PennyLane photonics plugin) and compare to classical sampler
- [ ] Implement a simple linear-optical CNOT gate and verify truth table via simulation

---

### Track 9 — Quantum Foundations & Philosophy

**For:** Physicists and philosophers interested in the deep nature of reality.

**Career paths:** Foundations researcher, philosopher of physics, quantum gravity theorist.

#### Core Topics
- [ ] **Interpretations of quantum mechanics:**
  - Copenhagen interpretation (Bohr, Heisenberg)
  - Many-Worlds / Everett interpretation
  - Bohmian mechanics (pilot wave theory)
  - QBism (quantum Bayesianism)
  - Relational quantum mechanics
  - Transactional interpretation
- [ ] Bell inequalities — CHSH form, experiments (Aspect, Zeilinger)
- [ ] Bell's theorem — no local hidden variables
- [ ] Kochen-Specker theorem — contextuality
- [ ] Quantum entanglement as a resource
- [ ] Quantum nonlocality vs quantum correlations
- [ ] Quantum information and the arrow of time
- [ ] Quantum gravity connections (Penrose, loop quantum gravity)
- [ ] Quantum cosmology

#### Resources
- [ ] *Speakable and Unspeakable in Quantum Mechanics* — John Bell (collected papers)
- [ ] *The Emperor's New Mind* — Roger Penrose (broad, accessible)
- [ ] *Quantum Theory and Measurement* — Wheeler & Zurek (anthology)
- [ ] [Stanford Encyclopedia of Philosophy — Quantum Mechanics](https://plato.stanford.edu/entries/qm/)
- [ ] [Perimeter Institute — Foundations of Quantum Theory lectures](https://psi-online.perimeterinstitute.ca/collections)
- [ ] [Bell test experiments — Delft 2015 loophole-free test](https://www.nature.com/articles/nature15759)

---

### Track 10 — Quantum Consciousness & Neuroscience

**For:** Researchers at the intersection of quantum physics, neuroscience, and philosophy of mind. Highly speculative and frontier — approach critically.

> This is an active and contested area of research. The evidence for quantum effects playing a computational role in the brain is not consensus science. Engage with both proponents and critics.

#### Core Topics
- [ ] **Orchestrated Objective Reduction (Orch-OR)** — Penrose & Hameroff
  - Quantum coherence in microtubules
  - Objective reduction as quantum gravity event
  - Role in consciousness and collapse
- [ ] **Quantum biology** — established quantum effects in biological systems
  - Quantum coherence in photosynthesis (FMO complex)
  - Radical pair mechanism in bird navigation
  - Proton tunneling in enzyme catalysis
- [ ] Decoherence problem — why the brain seems too warm/wet for quantum computation
- [ ] Classical models of consciousness (Integrated Information Theory, Global Workspace)
- [ ] Quantum models of consciousness — alternatives to Orch-OR
- [ ] Neuroscience basics: neurons, synapses, oscillations, binding problem

#### Key Papers
- [ ] [Penrose & Hameroff — Orchestrated Reduction of Quantum Coherence in Brain Microtubules](https://www.sciencedirect.com/science/article/abs/pii/0378475496804769) — original Orch-OR paper
- [ ] Tegmark — Why the Brain is Probably Not a Quantum Computer — Phys Rev E 2000 (critical response)
- [ ] Engel et al. — Evidence for wavelike energy transfer through quantum coherence in photosynthetic systems — Nature 2007
- [ ] Ritz et al. — Resonance effects indicate a radical-pair mechanism for avian magnetic compass — Nature 2004

#### Resources
- [ ] *The Emperor's New Mind* — Roger Penrose
- [ ] *Shadows of the Mind* — Roger Penrose
- [ ] [Quantum to Cosmos — Perimeter Institute](https://quantumtocosmos.ca/#/scale?value=14) *(interactive scale of nature)*
- [ ] [Hameroff & Penrose — Consciousness in the Universe: A Review of the Orch-OR Theory](https://www.sciencedirect.com/science/article/pii/S1571064513001188)

---

### Track 11 — Quantum Industry & Ecosystem

**For:** Those pursuing quantum careers in industry, startups, consulting, policy, or investment.

**Career paths:** Quantum product manager, quantum business analyst, policy advisor, quantum investor, quantum consultant.

#### Core Topics
- [ ] Quantum computing landscape — who the players are and what they build
- [ ] Quantum advantage timeline — realistic expectations
- [ ] Quantum cloud platforms and business models
- [ ] Quantum software stack (from hardware to applications)
- [ ] Vertical markets: finance, pharma, logistics, materials, defense
- [ ] Post-quantum cryptography migration — enterprise-scale
- [ ] Quantum workforce development and skills gaps
- [ ] Quantum policy: US, EU, China, Singapore initiatives
- [ ] Quantum investment and funding landscape
- [ ] Standards bodies: IEEE Quantum, ISO/IEC, NIST

#### Key Companies to Study

| Layer | Companies |
|---|---|
| Hardware | IBM, Google, IonQ, Quantinuum, PsiQuantum, QuEra, Pasqal, Rigetti |
| Cloud | AWS Braket, Azure Quantum, IBM Quantum, Google Quantum AI |
| Software | Zapata, QC Ware, Classiq, Q-CTRL, Strangeworks |
| Post-Quantum Security | PQShield, evolutionQ, Sandbox AQ |
| Sensing | Q-Next, SandboxAQ, Atom Computing |

#### Resources
- [ ] [McKinsey — Quantum Technology Monitor](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/quantum-technology-sees-record-investments-progress-on-talent-gap) — annual landscape report
- [ ] [BCG — The Quantum Advantage](https://www.bcg.com/publications/2021/building-quantum-advantage)
- [ ] [Quantum Economic Development Consortium (QED-C)](https://quantumconsortium.org/)
- [ ] [National Quantum Initiative (US)](https://www.quantum.gov/)
- [ ] [Quantum Flagship (EU)](https://qt.eu/)

---

### Track 12 — Quantum Error Correction & Fault Tolerance

**For:** Researchers and engineers working on the path from NISQ devices to fault-tolerant quantum computers. QEC is now one of the largest subfields in quantum computing, with dedicated teams at every major hardware company.

**Career paths:** Fault-tolerant quantum computing researcher, QEC engineer (IBM, Google, Microsoft, Quantinuum), quantum compiler developer, logical qubit architect.

**Prerequisites:** CP4 (noise and decoherence concepts are essential). Track 1 (hardware) is complementary but not required.

> Every useful quantum algorithm (Shor's, fault-tolerant chemistry, etc.) requires logical error rates far below what physical qubits achieve today. Bridging this gap — through encoding, decoding, and fault-tolerant gate synthesis — is the central engineering challenge of the field. Current estimates require 1,000–10,000 physical qubits per logical qubit for surface codes at useful fidelities.

#### Core Topics

**Stabilizer Formalism**
- [ ] Pauli group and stabilizer groups
- [ ] Stabilizer states and the stabilizer formalism (Gottesman)
- [ ] Clifford circuits — efficient classical simulation (Gottesman-Knill theorem)
- [ ] Syndrome measurement without collapsing logical state

**Quantum Error Correcting Codes**
- [ ] 3-qubit bit-flip and phase-flip codes (warm-up)
- [ ] **Shor code** — first 9-qubit code correcting arbitrary single-qubit errors
- [ ] CSS codes (Calderbank-Shor-Steane) — constructed from classical linear codes
- [ ] **Steane [[7,1,3]] code** — smallest CSS code, pedagogically central
- [ ] Codeword distances and error correction capacity
- [ ] Bounds: Singleton bound, Hamming bound, quantum Singleton (Knill-Laflamme)

**Surface Codes & Topological Codes**
- [ ] **Surface code (toric code)** — dominant near-term architecture; 2D grid of physical qubits
- [ ] Logical operators on the surface code (string operators)
- [ ] Threshold theorem — below the threshold error rate, arbitrarily low logical error is achievable
- [ ] Color codes — transversal gates, alternative to surface codes
- [ ] Floquet codes and honeycomb codes (recent; Microsoft/Hastings-Haah-Freedman)

**Decoding Algorithms**
- [ ] **Minimum Weight Perfect Matching (MWPM)** — standard surface code decoder
- [ ] Union-Find decoder — near-linear time, hardware-friendly
- [ ] Neural network decoders — learned from syndrome data
- [ ] Renormalization group decoders

**Fault-Tolerant Gate Synthesis**
- [ ] Transversal gates — simplest fault-tolerant gates; not universal alone
- [ ] **Magic state distillation** — how to implement the $T$ gate fault-tolerantly
- [ ] Gate teleportation — implement non-Clifford gates via resource states
- [ ] Universal fault-tolerant gate sets $\{H, S, T, CNOT\}$
- [ ] Overhead estimates — physical qubit cost per logical qubit for practical algorithms

**Quantum LDPC Codes** *(frontier)*
- [ ] Classical LDPC codes — background
- [ ] Quantum LDPC (qLDPC) codes — constant rate, potentially lower overhead than surface codes
- [ ] Hypergraph product codes and fiber bundle codes
- [ ] Recent progress: good qLDPC codes achieving constant rate and linear distance (Panteleev-Kalachev, Leverrier et al.)

#### Resources

**Foundational**
- [ ] [Gottesman — Stabilizer Codes and Quantum Error Correction](https://arxiv.org/abs/quant-ph/9705052) — PhD thesis, the definitive reference, free
- [ ] [Preskill — Lecture Notes Ch. 7 (Quantum Error Correction)](https://www.theory.caltech.edu/~preskill/ph219/) — free, graduate level
- [ ] Nielsen & Chuang — Ch. 10 (quantum error-correcting codes)
- [ ] [Devitt, Munro & Nemoto — Quantum Error Correction for Beginners](https://arxiv.org/abs/0905.2794) — accessible review, free

**Surface Codes**
- [ ] [Fowler et al. — Surface Codes: Towards Practical Large-Scale Quantum Computation](https://arxiv.org/abs/1208.0928) — comprehensive surface code review
- [ ] [Dennis et al. — Topological Quantum Memory](https://arxiv.org/abs/quant-ph/0110143) — toric code and MWPM decoder
- [ ] [Litinski — A Game of Surface Codes](https://arxiv.org/abs/1808.02892) — practical fault-tolerant architecture, readable

**Fault Tolerance & Overhead**
- [ ] [Aharonov & Ben-Or — Fault-Tolerant Quantum Computation with Constant Error Rate](https://arxiv.org/abs/quant-ph/9906129)
- [ ] [Bravyi & Haah — Magic state distillation with low overhead](https://arxiv.org/abs/1209.2426)
- [ ] [Campbell, Terhal & Vuillot — Roads Towards Fault-Tolerant Universal Quantum Computation](https://arxiv.org/abs/1612.07330) — review of gate synthesis approaches

**Quantum LDPC (frontier)**
- [ ] [Panteleev & Kalachev — Asymptotically Good Quantum and Locally Testable Classical LDPC Codes](https://arxiv.org/abs/2202.13641)
- [ ] [Leverrier, Tillich & Zémor — Quantum Expander Codes](https://arxiv.org/abs/1504.00822)

**Courses**
- [ ] [Preskill's Ph219 — Quantum Information and Computation](https://www.theory.caltech.edu/~preskill/ph219/) — Ch. 7 covers QEC in depth
- [ ] [Perimeter Institute PSI Online — Quantum Error Correction lectures](https://psi-online.perimeterinstitute.ca/collections)

#### Practical Projects
- [ ] Implement the Steane [[7,1,3]] code in Qiskit — encode, inject an error, run syndrome measurement, decode
- [ ] Simulate surface code rounds using [Stim](https://github.com/quantumlib/Stim) — fast stabilizer simulator by Google
- [ ] Implement MWPM decoder from scratch on a distance-3 surface code
- [ ] Estimate magic state distillation overhead for a target $T$-gate infidelity of $10^{-10}$

---

## Supplementary Resources (Cross-Track)

### Free Course Collections
- [ ] [Perimeter Institute PSI Online](https://psi-online.perimeterinstitute.ca/collections) — full graduate curriculum: QFT, quantum information, condensed matter, GR, cosmology. Completely free.
- [ ] [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en) — structured, hands-on, free
- [ ] [PennyLane Codebook](https://pennylane.ai/codebook/) — best for QML and programming, free
- [ ] [Coursera — Quantum Optics 1: Single Photons](https://www.coursera.org/learn/quantum-optics-single-photon) — free audit available

### Essential Textbooks

| Book | Author(s) | Level | Notes |
|---|---|---|---|
| *Quantum Computation and Quantum Information* | Nielsen & Chuang | Grad | The bible. Read it. |
| *Quantum Computing: An Applied Approach* | Hidary | Undergrad | Code-first approach |
| *Quantum Mechanics: The Theoretical Minimum* | Susskind & Friedman | Undergrad | Best accessible intro to QM |
| *An Introduction to Quantum Computing* | Kaye, Laflamme, Mosca | Undergrad | Free PDF available |
| *Quantum Computing Since Democritus* | Aaronson | All levels | Mind-expanding, complexity focus |
| *Machine Learning with Quantum Computers* | Schuld & Petruccione | Grad | Best QML reference |
| *Quantum Error Correction* | Devitt, Munro, Nemoto | Grad | arXiv:0905.2794, free |
| *Theory of Quantum Information* | Watrous | Grad | Free online, rigorous |
| *Introductory Quantum Optics* | Gerry & Knight | Grad | Standard photonics text |

### Key arXiv Papers (Read These)
- [ ] [Preskill — Quantum Computing in the NISQ Era and Beyond](https://arxiv.org/abs/1801.00862) — coined "NISQ", essential read
- [ ] [Farhi et al. — QAOA](https://arxiv.org/abs/1411.4028) — original QAOA paper
- [ ] [Peruzzo et al. — A variational eigenvalue solver on a photonic chip](https://arxiv.org/abs/1304.3061) — original VQE paper
- [ ] [Arute et al. — Quantum supremacy using a programmable superconducting processor](https://www.nature.com/articles/s41586-019-1666-5) — Google's quantum supremacy claim
- [ ] [Krantz et al. — A Quantum Engineer's Guide to Superconducting Qubits](https://arxiv.org/abs/1904.06560)
- [ ] [Fowler et al. — Surface Codes: Towards Practical Large-Scale Quantum Computation](https://arxiv.org/abs/1208.0928)
- [ ] [Huang, Kueng, Preskill — Predicting Many Properties of a Quantum System from Very Few Measurements](https://arxiv.org/abs/2002.08953) — classical shadows

### Communities & Events
- [ ] [Quantum Computing Stack Exchange](https://quantumcomputing.stackexchange.com/) — Q&A community
- [ ] [Qiskit Slack](https://qisk.it/join-slack) — IBM quantum community
- [ ] [PennyLane Forum](https://discuss.pennylane.ai/)
- [ ] [IEEE Quantum Week](https://qce.quantum.ieee.org/)
- [ ] [QIP Conference](https://qipconference.org/) — premier quantum information theory conference
- [ ] [APS March Meeting](https://www.aps.org/meetings/march) — major physics conference, large quantum section

---

## SUTD-Specific Resources & Opportunities

- [ ] SUTD Quantum Initiatives internal seminars and reading groups
- [ ] Singapore Quantum Engineering Programme (QEP) — national effort
- [ ] Centre for Quantum Technologies (CQT), NUS — collaborations and internships
- [ ] A\*STAR quantum-related research groups
- [ ] IMDA Quantum-Safe Singapore initiative — industry partnerships

---

## Suggested Learning Schedules

### Intensive (6 months, ~20 hrs/week)
| Month | Checkpoints / Content |
|---|---|
| 1 | CP1–CP2: Math + Linear Algebra complete |
| 2 | CP3: Quantum Mechanics fundamentals |
| 3 | CP4: Quantum Information (Nielsen & Chuang Ch. 1–4 + IBM Quantum Learning) |
| 4 | CP5: Quantum Algorithms (QFT, QPE, Amplitude Amplification, Grover's, Shor's, tomography) |
| 5 | CP6: Quantum Programming (build 5 projects in Qiskit/PennyLane) |
| 6 | Track exploration: start specialized track |

### Moderate (1 year, ~8 hrs/week)
| Quarter | Content |
|---|---|
| Q1 | CP1–CP3 |
| Q2 | CP4 |
| Q3 | CP5–CP6 |
| Q4 | Track specialization begins |

### Track Entry Points
| Goal | Recommended Track(s) |
|---|---|
| Build quantum hardware | T1 (Hardware) |
| Prove quantum speedups | T2 (Algorithms & Complexity) |
| Quantum AI / ML | T3 (QML) |
| Cryptography / security | T4 (Cryptography) |
| Path to fault tolerance | T12 (Error Correction) |
| Simulate molecules | T7 (Simulation) |

### Part-time / Self-paced
Complete each checkpoint before moving. No rush. Physics and math take time to internalize.

---

*Document maintained by SUTD Quantum Initiatives. Last updated: 2026-06-05.*
*Contributions and corrections welcome — open an issue or submit a pull request.*
