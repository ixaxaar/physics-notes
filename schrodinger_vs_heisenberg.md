# Schrödinger and Heisenberg Pictures: A Detailed Comparison

## Introduction

In quantum mechanics, the **picture** or **representation** refers to the mathematical framework used to describe the time evolution of quantum systems. The two primary formulations are the **Schrödinger picture** and the **Heisenberg picture**, both of which are mathematically equivalent but differ in how they distribute the time dependence between state vectors and operators.

These quantum mechanical pictures have deep connections to classical wave theory, particularly in how they handle the evolution of physical systems over time. This document explores both pictures in detail, their mathematical relationship, and their connection to classical wave mechanics.

## 1. The Schrödinger Picture

### 1.1 Fundamental Framework
 
In the Schrödinger picture (SP), the **state vectors evolve in time** while **operators remain constant** (unless they have explicit time dependence).

**State evolution:**
```math
|ψ_S(t)⟩ = U(t,t₀)|ψ_S(t₀)⟩
```

where `U(t,t₀)` is the time evolution operator.

**Observables:**

$Â_S$ (time-independent for conservative systems)

### 1.2 Time Evolution - Schrödinger Equation

The time evolution is governed by the Schrödinger equation:

```math
iℏ \frac{\partial}{\partial t} |\psi_S(t)\rangle = \hat{H}_S |\psi_S(t)\rangle
```

For a time-independent Hamiltonian `Ĥ_S`, the formal solution is:

```math
|ψ_S(t)⟩ = e^{-\frac{i}{\hbar}\hat{H}_S(t-t_0)} |ψ_S(t_0)⟩
```

where the time evolution operator is:

```math
U(t,t_0) = e^{-\frac{i}{\hbar}\hat{H}_S(t-t_0)}
```

### 1.3 Expectation Values

The expectation value of an observable `Â_S` at time `t` is:

```math
\langle \hat{A} \rangle_t = \langle \psi_S(t) | \hat{A}_S | \psi_S(t) \rangle
```

### 1.4 Connection to Classical Wave Theory

The Schrödinger equation has a direct analogy to classical wave theory. Consider the classical wave equation for a scalar field `u(x,t)`:

```math
\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u
```

The Schrödinger equation can be viewed as a first-order time evolution equation for a complex-valued wave function `ψ(x,t)`, which describes the probability amplitude of finding a particle at position `x` and time `t`. The wave function exhibits wave-like properties such as interference and diffraction, similar to classical waves.

The action of the Langrargian in classical wave theory leads to wave equations, while in quantum mechanics, the Hamiltonian operator governs the evolution of the wave function.

In classicical wave mechanics, the euler-lagrange equation for a field `φ(x,t)` is given by:

```math
\frac{\partial \mathcal{L}}{\partial \phi} - \frac{\partial_\mu} {\partial (\partial_\mu \phi)} = 0
```

We get the action for a free scalar field as:

```math
\mathcal{L} = \frac{1}{2} (\partial_\mu \phi)(\partial^\mu \phi) - \frac{1}{2} m^2 \phi^2
```

which leads to the Klein-Gordon equation:

```math
(\partial_\mu \partial^\mu + m^2) \phi = 0
```

In quantum mechanics, the Schrödinger equation can be seen as a non-relativistic limit of such field equations.

```math
i\hbar \frac{\partial}{\partial t} \psi(x,t) = -\frac{\hbar^2}{2m} \nabla^2 \psi(x,t) + V(x) \psi(x,t)
```

which describes the evolution of the quantum wave function in a potential `V(x)`.

## 2. The Heisenberg Picture

### 2.1 Fundamental Framework

In the Heisenberg picture (HP), the **operators evolve in time** while **state vectors remain constant**.

**State vectors:**
```math
|ψ_H⟩ = |ψ_S(t₀)⟩
```

are constant in time.

**Observables:**
```math
Â_H(t) = U†(t,t₀) Â_S U(t,t₀)
```

where `U†` is the adjoint (conjugate transpose) of the time evolution operator.

### 2.2 Heisenberg Equation of Motion

The time evolution of operators is governed by the Heisenberg equation:

```math
\frac{d\hat{A}_H}{dt} = \frac{i}{\hbar} [\hat{H}_H, \hat{A}_H] + \left(\frac{\partial \hat{A}_S}{\partial t}\right)_H
```

For operators with no explicit time dependence (∂Â_S/∂t = 0):

```math
\frac{d\hat{A}_H}{dt} = \frac{i}{\hbar} [\hat{H}_H, \hat{A}_H]
```

where $[\hat{H}_H, \hat{A}_H] = \hat{H}_H \hat{A}_H - \hat{A}_H \hat{H}_H$ is the commutator.

### 2.3 Expectation Values

The expectation value is:

```math
\langle \hat{A} \rangle_t = \langle \psi_H|\hat{A}_H(t)|\psi_H\rangle
```

This gives the same result as in the Schrödinger picture (as it must):

```math
\langle \psi_S(t)|\hat{A}_S|\psi_S(t)\rangle = \langle \psi_H|\hat{A}_H(t)|\psi_H\rangle
```

## 7. Conceptual and Philosophical Differences

### 7.1 Ontological Interpretation

**Schrödinger Picture:**
- The wave function ψ(x,t) evolves in time
- Suggests a wave-like nature of quantum reality
- Physical properties (observables) are extracted via measurement operators
- More "field-theoretic" flavor

**Heisenberg Picture:**
- Observable quantities evolve in time
- The "state" of the system is fixed
- Suggests reality consists of evolving dynamical variables
- More "particle-like" or "mechanical" flavor
- Closer to classical mechanics intuition

### 7.2 Measurement and the Copenhagen Interpretation

In both pictures, measurement causes:
- Collapse of the wave function (Schrödinger)
- Or equivalently, projection of the state onto an eigenspace

**Schrödinger Picture:**
```math
|ψ_S(t)⟩ → |a_i⟩
```

**Heisenberg Picture:**
```math
|ψ_H⟩ → U†(t,t₀)|a_i⟩
```

The measurement process is described differently but yields identical probabilities.

### 7.3 Quantum Field Theory

In quantum field theory (QFT), the Heisenberg picture is typically used because:
- Fields φ̂(x,t) are operators that depend on both space and time
- The Heisenberg equations for field operators resemble classical field equations
- Canonical quantization naturally lives in the Heisenberg picture

The field operators satisfy:

```math
\partial_\mu \partial^\mu \hat{\phi}(x) + m^2 \hat{\phi}(x) = 0  \quad \text{(Klein-Gordon equation)}
```

This is a quantum version of a classical wave equation!

## 8. Summary and Comparison Table

| Feature                     | Schrödinger Picture                | Heisenberg Picture                    |
| --------------------------- | ---------------------------------- | ------------------------------------- |
| **States**                  | Time-dependent: \|ψ_S(t)⟩          | Time-independent: \|ψ_H⟩ = \|ψ_S(t₀)⟩ |
| **Operators**               | Time-independent: Â_S              | Time-dependent: Â_H(t)                |
| **Evolution equation**      | iℏ∂\|ψ⟩/∂t = Ĥ\|ψ⟩                 | dÂ/dt = (i/ℏ)[Ĥ,Â]                    |
| **Classical analogy**       | Wave equation                      | Hamilton's equations                  |
| **Time evolution operator** | Acts on states                     | Acts on operators (conjugation)       |
| **Physical observables**    | ⟨ψ(t)\|Â\|ψ(t)⟩                    | ⟨ψ\|Â(t)\|ψ⟩                          |
| **Relation to classical**   | Wave propagation                   | Particle mechanics                    |
| **Historical development**  | Schrödinger (1926, wave mechanics) | Heisenberg (1925, matrix mechanics)   |
| **Typical use**             | Non-relativistic QM, bound states  | QFT, scattering, perturbation theory  |
| **Conceptual emphasis**     | Wave nature                        | Particle/observable nature            |
