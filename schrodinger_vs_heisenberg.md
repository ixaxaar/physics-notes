# Schrödinger and Heisenberg Pictures: A Detailed Comparison

## Introduction

In quantum mechanics, the **picture** or **representation** refers to the mathematical framework used to describe the time evolution of quantum systems. The two primary formulations are the **Schrödinger picture** and the **Heisenberg picture**, both of which are mathematically equivalent but differ in how they distribute the time dependence between state vectors and operators.

These quantum mechanical pictures have deep connections to classical wave theory, particularly in how they handle the evolution of physical systems over time. This document explores both pictures in detail, their mathematical relationship, and their connection to classical wave mechanics.

## 1. The Schrödinger Picture

### 1.1 Fundamental Framework

In the Schrödinger picture (SP), the **state vectors evolve in time** while **operators remain constant** (unless they have explicit time dependence).

**State evolution:**
```
|ψ_S(t)⟩ = U(t,t₀)|ψ_S(t₀)⟩
```

where `U(t,t₀)` is the time evolution operator.

**Observables:**
```
Â_S (time-independent for conservative systems)
```

### 1.2 Time Evolution - Schrödinger Equation

The time evolution is governed by the Schrödinger equation:

```
iℏ ∂/∂t |ψ_S(t)⟩ = Ĥ_S |ψ_S(t)⟩
```

For a time-independent Hamiltonian `Ĥ_S`, the formal solution is:

```
|ψ_S(t)⟩ = e^(-iĤ_S(t-t₀)/ℏ) |ψ_S(t₀)⟩
```

where the time evolution operator is:

```
U(t,t₀) = e^(-iĤ_S(t-t₀)/ℏ)
```

### 1.3 Expectation Values

The expectation value of an observable `Â_S` at time `t` is:

```
⟨Â⟩_t = ⟨ψ_S(t)|Â_S|ψ_S(t)⟩
```

### 1.4 Connection to Classical Wave Theory

The Schrödinger equation has a direct analogy to classical wave equations. Consider the classical wave equation for a vibrating string:

```
∂²u/∂t² = c² ∂²u/∂x²
```

The Schrödinger equation for a free particle:

```
iℏ ∂ψ/∂t = -ℏ²/2m ∂²ψ/∂x²
```

**Key similarities:**
- Both are linear partial differential equations
- Both support superposition of solutions
- Both describe wave propagation
- Both have dispersion relations: ω(k) for classical waves, E(k) for quantum

**Key differences:**
- Schrödinger equation is first-order in time (diffusion-like with imaginary coefficient)
- Classical wave equation is second-order in time
- Schrödinger equation is complex-valued
- The presence of ℏ and the imaginary unit i

The wave function ψ(x,t) in the Schrödinger picture behaves like a classical wave field, with the probability density |ψ|² being the physically measurable quantity.

## 2. The Heisenberg Picture

### 2.1 Fundamental Framework

In the Heisenberg picture (HP), the **operators evolve in time** while **state vectors remain constant**.

**State vectors:**
```
|ψ_H⟩ = |ψ_S(t₀)⟩  (constant in time)
```

**Observables:**
```
Â_H(t) = U†(t,t₀) Â_S U(t,t₀)
```

where `U†` is the adjoint (conjugate transpose) of the time evolution operator.

### 2.2 Heisenberg Equation of Motion

The time evolution of operators is governed by the Heisenberg equation:

```
dÂ_H/dt = i/ℏ [Ĥ_H, Â_H] + (∂Â_S/∂t)_H
```

For operators with no explicit time dependence (∂Â_S/∂t = 0):

```
dÂ_H/dt = i/ℏ [Ĥ_H, Â_H]
```

where `[Ĥ_H, Â_H] = Ĥ_H Â_H - Â_H Ĥ_H` is the commutator.

### 2.3 Expectation Values

The expectation value is:

```
⟨Â⟩_t = ⟨ψ_H|Â_H(t)|ψ_H⟩
```

This gives the same result as in the Schrödinger picture (as it must):

```
⟨ψ_S(t)|Â_S|ψ_S(t)⟩ = ⟨ψ_H|Â_H(t)|ψ_H⟩
```

### 2.4 Connection to Classical Mechanics

The Heisenberg equation has a striking resemblance to **classical Hamilton's equations**. For a classical observable `A(q,p,t)`, the time evolution is:

```
dA/dt = {A, H} + ∂A/∂t
```

where `{A, H}` is the Poisson bracket.

The Heisenberg equation:

```
dÂ_H/dt = i/ℏ [Ĥ_H, Â_H] + ∂Â_H/∂t
```

The quantum commutator `i/ℏ [·,·]` is the quantum analogue of the classical Poisson bracket `{·,·}`.

**Correspondence principle:**
```
[Â, B̂] → iℏ{A, B}  (in the classical limit)
```

### 2.5 Heisenberg's Matrix Mechanics

Historically, Heisenberg developed quantum mechanics in terms of matrices before Schrödinger's wave mechanics. In the Heisenberg picture:

- Observables are represented by infinite-dimensional matrices
- State vectors are column vectors (that don't change in time)
- The matrices evolve according to the Heisenberg equation

**Example: Harmonic Oscillator**

For position and momentum operators:

```
dx̂_H/dt = i/ℏ [Ĥ, x̂_H] = p̂_H/m

dp̂_H/dt = i/ℏ [Ĥ, p̂_H] = -mω²x̂_H
```

These are exactly the classical equations of motion for the harmonic oscillator, but with operators instead of classical variables!

## 3. Unitary Transformation Between Pictures

### 3.1 Transformation Relations

The two pictures are related by a unitary transformation:

```
|ψ_H⟩ = U†(t,t₀) |ψ_S(t)⟩
Â_H(t) = U†(t,t₀) Â_S U(t,t₀)
```

Since `U†(t₀,t₀) = I`, both pictures coincide at the initial time `t₀`:

```
|ψ_H⟩ = |ψ_S(t₀)⟩
Â_H(t₀) = Â_S
```

### 3.2 Proof of Equivalence

To show that expectation values are the same:

```
⟨ψ_S(t)|Â_S|ψ_S(t)⟩
= ⟨ψ_S(t₀)|U†(t,t₀) Â_S U(t,t₀)|ψ_S(t₀)⟩
= ⟨ψ_H|Â_H(t)|ψ_H⟩
```

### 3.3 Derivation of Heisenberg Equation from Schrödinger Picture

Starting from:
```
Â_H(t) = U†(t,t₀) Â_S U(t,t₀)
```

Take the time derivative:

```
dÂ_H/dt = dU†/dt Â_S U + U† Â_S dU/dt + U† (∂Â_S/∂t) U
```

Using the Schrödinger equation for U:

```
dU/dt = -i/ℏ Ĥ_S U
dU†/dt = i/ℏ U† Ĥ_S
```

Substituting:

```
dÂ_H/dt = i/ℏ U† Ĥ_S Â_S U - i/ℏ U† Â_S Ĥ_S U + U† (∂Â_S/∂t) U
        = i/ℏ [Ĥ_H, Â_H] + (∂Â_S/∂t)_H
```

This is the Heisenberg equation of motion.

## 4. The Interaction Picture (Dirac Picture)

### 4.1 Motivation

For systems where the Hamiltonian can be split into a "free" part and an "interaction" part:

```
Ĥ = Ĥ₀ + V̂(t)
```

The interaction picture (IP) provides a middle ground:
- **State vectors evolve** due to the interaction V̂
- **Operators evolve** according to the free Hamiltonian Ĥ₀

### 4.2 Definitions

```
|ψ_I(t)⟩ = e^(iĤ₀t/ℏ) |ψ_S(t)⟩

Â_I(t) = e^(iĤ₀t/ℏ) Â_S e^(-iĤ₀t/ℏ)
```

### 4.3 Evolution Equations

State evolution:
```
iℏ ∂/∂t |ψ_I(t)⟩ = V̂_I(t) |ψ_I(t)⟩
```

Operator evolution:
```
dÂ_I/dt = i/ℏ [Ĥ₀, Â_I]
```

### 4.4 Applications

The interaction picture is particularly useful in:
- Perturbation theory
- Time-dependent perturbations
- Quantum field theory
- Scattering theory

## 5. Classical Wave Theory Connections

### 5.1 Classical Electromagnetic Waves

Maxwell's equations for electromagnetic waves in vacuum:

```
∇²E - 1/c² ∂²E/∂t² = 0
∇²B - 1/c² ∂²B/∂t² = 0
```

These are second-order wave equations. Solutions have the form:

```
E(x,t) = E₀ e^(i(k·x - ωt))
```

with dispersion relation `ω = c|k|`.

### 5.2 Quantum Plane Waves

In quantum mechanics, a free particle has wave function:

```
ψ(x,t) = A e^(i(k·x - ωt))
```

with the quantum dispersion relation:

```
ω = ℏk²/2m  (or E = ℏω = ℏ²k²/2m)
```

This is **dispersive** (unlike electromagnetic waves in vacuum), meaning different frequency components travel at different speeds.

### 5.3 Correspondence Between Pictures and Wave Descriptions

| Aspect                    | Classical Wave        | Schrödinger Picture   | Heisenberg Picture |
| ------------------------- | --------------------- | --------------------- | ------------------ |
| Time-dependent quantity   | Wave amplitude u(x,t) | State                 | ψ_S(t)⟩            | Operators Â_H(t) |
| Time-independent quantity | -                     | Operators Â_S         | State              | ψ_H⟩             |
| Governing equation        | ∂²u/∂t² = c²∇²u       | iℏ∂ψ/∂t = Ĥψ          | dÂ/dt = (i/ℏ)[Ĥ,Â] |
| Physical interpretation   | Local field value     | Probability amplitude | Dynamical variable |

### 5.4 Wave-Particle Duality

The Schrödinger picture emphasizes the **wave aspect**:
- ψ(x,t) is a wave function in configuration space
- Interference and diffraction emerge naturally
- Resembles classical field theory

The Heisenberg picture emphasizes the **particle aspect**:
- Observable properties (position, momentum) are operators that evolve
- Resembles classical mechanics with Poisson brackets → commutators
- Trajectories are ill-defined, but observables have definite time evolution

### 5.5 Group Velocity and Phase Velocity

For a quantum wave packet:

**Phase velocity:**
```
v_phase = ω/k = ℏk/2m = p/2m
```

**Group velocity:**
```
v_group = dω/dk = ℏk/m = p/m
```

The group velocity equals the classical particle velocity, demonstrating the correspondence between wave and particle pictures.

## 6. Detailed Examples

### 6.1 Free Particle

**Schrödinger Picture:**

State:
```
|ψ_S(t)⟩ = e^(-iĤt/ℏ) |ψ_S(0)⟩ = e^(-ip²t/2mℏ) |ψ_S(0)⟩
```

Position operator: `x̂_S` (time-independent)

**Heisenberg Picture:**

State:
```
|ψ_H⟩ = |ψ_S(0)⟩
```

Position operator:
```
x̂_H(t) = e^(ip²t/2mℏ) x̂_S e^(-ip²t/2mℏ)
```

Using the Baker-Campbell-Hausdorff formula or direct calculation:

```
x̂_H(t) = x̂_S + (p̂_S/m)t
```

This is exactly the classical trajectory! The momentum operator:

```
p̂_H(t) = p̂_S  (conserved)
```

### 6.2 Harmonic Oscillator

**Hamiltonian:**
```
Ĥ = p̂²/2m + mω²x̂²/2
```

**Schrödinger Picture:**

Energy eigenstates:
```
|n⟩  with  E_n = ℏω(n + 1/2)
```

State evolution:
```
|ψ_S(t)⟩ = Σ_n c_n e^(-iE_n t/ℏ) |n⟩
```

**Heisenberg Picture:**

The equations of motion:

```
dx̂_H/dt = p̂_H/m
dp̂_H/dt = -mω²x̂_H
```

Solution (for initial conditions x̂_H(0) = x̂₀, p̂_H(0) = p̂₀):

```
x̂_H(t) = x̂₀ cos(ωt) + (p̂₀/mω) sin(ωt)
p̂_H(t) = p̂₀ cos(ωt) - mω x̂₀ sin(ωt)
```

These are operator versions of the classical solutions!

**Using Creation/Annihilation Operators:**

Define:
```
â = √(mω/2ℏ) x̂ + i/(√(2mℏω)) p̂
â† = √(mω/2ℏ) x̂ - i/(√(2mℏω)) p̂
```

In the Heisenberg picture:

```
â_H(t) = â e^(-iωt)
â†_H(t) = â† e^(iωt)
```

These describe quantum oscillations at frequency ω.

### 6.3 Spin-1/2 in Magnetic Field

**Hamiltonian:**
```
Ĥ = -γB·Ŝ = -γB_z Ŝ_z  (for B = B_z ẑ)
```

**Heisenberg Picture:**

Equations of motion for spin operators:

```
dŜ_x/dt = i/ℏ [Ĥ, Ŝ_x] = -γB_z Ŝ_y
dŜ_y/dt = i/ℏ [Ĥ, Ŝ_y] = γB_z Ŝ_x
dŜ_z/dt = i/ℏ [Ĥ, Ŝ_z] = 0
```

These describe **precession** of the spin vector around the z-axis:

```
Ŝ_x(t) = Ŝ_x(0) cos(ωt) - Ŝ_y(0) sin(ωt)
Ŝ_y(t) = Ŝ_x(0) sin(ωt) + Ŝ_y(0) cos(ωt)
Ŝ_z(t) = Ŝ_z(0)
```

where ω = γB_z is the Larmor frequency.

This is **identical** to the classical precession of a magnetic moment in a magnetic field!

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
```
|ψ_S(t)⟩ → |a_i⟩  (eigenstate of Â_S)
```

**Heisenberg Picture:**
```
|ψ_H⟩ → U†(t,t₀)|a_i⟩  (rotated eigenstate)
```

The measurement process is described differently but yields identical probabilities.

### 7.3 Quantum Field Theory

In quantum field theory (QFT), the Heisenberg picture is typically used because:
- Fields φ̂(x,t) are operators that depend on both space and time
- The Heisenberg equations for field operators resemble classical field equations
- Canonical quantization naturally lives in the Heisenberg picture

The field operators satisfy:

```
∂_μ ∂^μ φ̂(x) + m²φ̂(x) = 0  (Klein-Gordon equation)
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

## 9. Connection to Classical Wave Theory: Deeper Analysis

### 9.1 Hamiltonian Formulation of Classical Fields

Consider a classical scalar field φ(x,t) with Hamiltonian:

```
H = ∫ d³x [π²/2 + (∇φ)²/2 + V(φ)]
```

where π = ∂φ/∂t is the conjugate momentum field.

Hamilton's equations:

```
∂φ/∂t = {φ, H} = π
∂π/∂t = {π, H} = ∇²φ - ∂V/∂φ
```

These yield the classical wave equation.

### 9.2 Canonical Quantization

To quantize, promote classical fields to operators:

```
φ(x,t) → φ̂(x,t)
π(x,t) → π̂(x,t)
```

with canonical commutation relations:

```
[φ̂(x,t), π̂(y,t)] = iℏδ³(x-y)
```

In the **Heisenberg picture**, these field operators evolve according to:

```
∂φ̂_H/∂t = i/ℏ [Ĥ, φ̂_H] = π̂_H
∂π̂_H/∂t = i/ℏ [Ĥ, π̂_H] = ∇²φ̂_H - ∂V/∂φ̂_H
```

These are **operator-valued wave equations**, directly generalizing the classical equations!

### 9.3 Normal Modes and Quantization

For a free field (V = 0):

```
∂²φ/∂t² = ∇²φ
```

Expand in normal modes:

```
φ(x,t) = Σ_k [a_k e^(i(k·x-ω_k t)) + a_k* e^(-i(k·x-ω_k t))]
```

Quantization:

```
a_k → â_k  (annihilation operator)
a_k* → â†_k  (creation operator)
```

with:

```
[â_k, â†_k'] = δ_kk'
```

In the **Heisenberg picture**:

```
â_k(t) = â_k e^(-iω_k t)
â†_k(t) = â†_k e^(iω_k t)
```

The field operator becomes:

```
φ̂_H(x,t) = Σ_k [â_k e^(i(k·x-ω_k t)) + â†_k e^(-i(k·x-ω_k t))]
```

This shows how the Heisenberg picture naturally describes quantum fields as operator-valued classical wave solutions!

### 9.4 Wave Packets and Localization

A classical wave packet:

```
u(x,t) = ∫ dk A(k) e^(i(k·x - ω(k)t))
```

Quantum wave packet in Schrödinger picture:

```
ψ(x,t) = ∫ dk ψ̃(k) e^(i(kx - ω(k)t))
```

Both spread due to dispersion. The uncertainty principle:

```
Δx Δp ≥ ℏ/2
```

is a direct consequence of the wave packet properties and is formally identical to the classical relation for wave packets, with ℏ setting the fundamental scale.

## 10. Advanced Topics and Modern Developments

### 10.1 Path Integral Formulation

Feynman's path integral formulation provides yet another picture. The propagator:

```
⟨x_f, t_f | x_i, t_i⟩ = ∫ 𝒟[x(t)] e^(iS[x]/ℏ)
```

integrates over all possible paths. This formulation:
- Is closer to classical mechanics (action principle)
- Makes the classical limit (ℏ → 0) transparent
- Is essential for QFT and gauge theories

### 10.2 Quantum Information Perspective

In quantum information theory:
- **Schrödinger picture**: Evolution of density matrices ρ(t)
- **Heisenberg picture**: Evolution of measurement operators

Both pictures are used in:
- Quantum computing (gate operations)
- Quantum error correction
- Open quantum systems (Lindblad equations)

### 10.3 Relativistic Generalizations

In relativistic quantum mechanics:
- Klein-Gordon equation (spin-0)
- Dirac equation (spin-1/2)
- Maxwell equations (spin-1)

These are wave equations that, when quantized, lead to quantum field theories where the Heisenberg picture is standard.

## 11. Conclusion

The Schrödinger and Heisenberg pictures represent two complementary views of quantum evolution:

1. **Schrödinger Picture** emphasizes the **wave aspect**, with evolving wave functions that propagate and interfere like classical waves. It connects naturally to:
   - Classical wave theory and wave equations
   - Field theory and wave propagation
   - The configuration space picture

2. **Heisenberg Picture** emphasizes the **observable aspect**, with evolving operators that obey equations analogous to classical mechanics. It connects naturally to:
   - Classical Hamiltonian mechanics
   - The correspondence principle (Poisson brackets → commutators)
   - The phase space picture

Both pictures are **unitarily equivalent** and produce identical physical predictions. The choice between them is often a matter of computational convenience and conceptual preference.

The connection to classical wave theory is profound:
- The Schrödinger equation is a complex-valued wave equation
- Quantum dispersion relations generalize classical ones
- Wave packets exhibit classical wave phenomena (interference, dispersion)
- The Heisenberg picture shows how quantum operators follow classical-like trajectories

Together, these formulations demonstrate the deep unity of quantum mechanics, classical mechanics, and wave theory - they are all aspects of a more fundamental mathematical structure describing the evolution of physical systems.
