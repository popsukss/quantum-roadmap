---
id: cp5
title: Quantum Algorithms
---

## Concepts

**Core Techniques**
- [ ] Quantum Fourier Transform (QFT) — quantum analog of DFT
- [ ] Phase Estimation (QPE) — extracts eigenvalues
- [ ] Amplitude Amplification — generalization of Grover's

**Major Algorithms**
- [ ] Grover's algorithm — quadratic speedup for unstructured search $O(\sqrt{N})$
- [ ] Shor's algorithm — polynomial factoring, breaks RSA
- [ ] HHL algorithm — linear systems solver
- [ ] QAOA — Quantum Approximate Optimization Algorithm
- [ ] VQE — Variational Quantum Eigensolver
- [ ] Quantum walks — search and simulation

**Complexity**
- [ ] P, NP, BPP review
- [ ] BQP — bounded-error quantum polynomial time
- [ ] QMA — quantum analog of NP
- [ ] Oracle separations and what they mean
- [ ] Quantum advantage vs quantum supremacy

**Quantum State Estimation & Tomography**
- [ ] Quantum state tomography (QST) — reconstruct $\rho$ from measurements
- [ ] Quantum process tomography (QPT) — characterize a quantum channel
- [ ] Randomized benchmarking (RB) — gate fidelity estimation
- [ ] Classical shadows (Huang, Kueng, Preskill 2020)
- [ ] Why full QST is exponentially hard

## Resources

- [ ] Nielsen & Chuang — Ch. 5–6
- [ ] *Quantum Computing Since Democritus* — Scott Aaronson (Ch. 9–15)
- [ ] [Aaronson's Lecture Notes (CS 378)](https://www.scottaaronson.com/qclec.pdf)
- [ ] [Quantum Algorithm Zoo](https://quantumalgorithmzoo.org/)
- [ ] [Huang, Kueng, Preskill — Classical Shadows](https://arxiv.org/abs/2002.08953)
- [ ] [Preskill — Lecture Notes Ch. 3](https://www.theory.caltech.edu/~preskill/ph219/)

## Milestone

Can implement Grover's algorithm from scratch, explain Shor's algorithm structure, place BQP in the complexity hierarchy, and explain why classical shadows improve over full state tomography.
