---
id: cp2
title: Linear Algebra for Quantum Computing
---

## Concepts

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

**Quantum-specific Linear Algebra**
- [ ] Dirac (bra-ket) notation: $|\psi\rangle$, $\langle\psi|$, $\langle\phi|\psi\rangle$, $|\phi\rangle\langle\psi|$
- [ ] Tensor products (Kronecker product) $|\psi\rangle \otimes |\phi\rangle = |\psi\phi\rangle$
- [ ] Hilbert spaces (finite-dimensional)
- [ ] Projectors and projection-valued measures (PVMs)
- [ ] Spectral decomposition in bra-ket form

## Resources

- [ ] [MIT OCW 18.06 — Gilbert Strang's Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)
- [ ] [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
- [ ] *Quantum Computing: An Applied Approach* — Hidary (Appendix on math)
- [ ] Nielsen & Chuang — *Quantum Computation and Quantum Information* (Ch. 2)
- [ ] [Quantum Country — Quantum Computing for the Very Curious](https://quantum.country/qcvc)

## Projects

- [ ] Compute $\langle 0 | H | 0 \rangle$ where $H$ is the Hadamard gate
- [ ] Show that $H \otimes H$ maps $|00\rangle$ to $\frac{1}{2}(|00\rangle + |01\rangle + |10\rangle + |11\rangle)$
- [ ] Prove that the eigenvalues of a Hermitian matrix are real

## Milestone

Can write any 1-qubit or 2-qubit state in bra-ket notation, compute tensor products by hand, and identify whether a matrix is unitary.
