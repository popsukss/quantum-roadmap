---
id: cp4
title: Quantum Information & Computing
---

## Concepts

**Qubits & Multi-qubit Systems**
- [ ] Single qubit: $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$, normalization $|\alpha|^2 + |\beta|^2 = 1$
- [ ] Computational basis $\{|0\rangle, |1\rangle\}$ vs other bases
- [ ] Bloch sphere — poles, equator, what rotations mean
- [ ] Multi-qubit states — product states vs entangled states
- [ ] Bell states: $|\Phi^+\rangle, |\Phi^-\rangle, |\Psi^+\rangle, |\Psi^-\rangle$

**Quantum Gates**
- [ ] Pauli gates: $X, Y, Z$
- [ ] Hadamard gate $H$ — creates superposition
- [ ] Phase gates: $S, T$
- [ ] Rotation gates: $R_x(\theta), R_y(\theta), R_z(\theta)$
- [ ] CNOT gate — controlled-NOT, entangling gate
- [ ] Toffoli gate (CCNOT)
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

**Quantum Error & Noise**
- [ ] Decoherence — $T_1$ (relaxation), $T_2$ (dephasing)
- [ ] Bit-flip and phase-flip error channels
- [ ] NISQ era — what it means, implications
- [ ] Basic error correction concepts (3-qubit bit-flip code)

## Resources

- [ ] *Quantum Computation and Quantum Information* — Nielsen & Chuang (Ch. 1–4, 8)
- [ ] [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en)
- [ ] [Qiskit Textbook](https://github.com/Qiskit/textbook)
- [ ] [Quantum Country — Quantum Computing](https://quantum.country/qcvc)
- [ ] *An Introduction to Quantum Computing* — Kaye, Laflamme & Mosca
- [ ] [Preskill's Lecture Notes (Ch. 1–5)](https://www.theory.caltech.edu/~preskill/ph219/)

## Milestone

Can draw the quantum teleportation circuit, explain why CNOT + single-qubit gates are universal, compute the density matrix of a mixed state, and implement a Bell state preparation circuit.
