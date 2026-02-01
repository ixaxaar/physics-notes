# Klein-Gordon Field as Harmonic Oscillators: Schrödinger and Heisenberg Pictures

## Introduction

This document provides a detailed explanation of how the Klein-Gordon field can be understood as an infinite collection of harmonic oscillators, and how these oscillators behave in the Schrödinger and Heisenberg pictures of quantum mechanics. This material corresponds to Peskin & Schroeder Chapter 2, Sections 2.3 and 2.4.

## 1. Classical Klein-Gordon Field Review

### 1.1 The Klein-Gordon Equation

The Klein-Gordon equation for a real scalar field φ(x,t) is:

$$
(\partial_\mu \partial^\mu + m^2)\phi = 0
$$

or equivalently:

$$
(\Box + m^2)\phi = 0
$$

where $\Box = \partial_\mu \partial^\mu = \frac{\partial^2}{\partial t^2} - \nabla^2$ is the d'Alembertian operator.

### 1.2 Lagrangian and Hamiltonian Formulation

The Lagrangian density is:

$$
\mathcal{L} = \frac{1}{2}(\partial_\mu \phi)(\partial^\mu \phi) - \frac{1}{2}m^2\phi^2 = \frac{1}{2}\dot{\phi}^2 - \frac{1}{2}(\nabla\phi)^2 - \frac{1}{2}m^2\phi^2
$$

The canonical momentum conjugate to φ is:

$$
\pi(\mathbf{x}) = \frac{\partial \mathcal{L}}{\partial \dot{\phi}} = \dot{\phi}(\mathbf{x})
$$

The Hamiltonian density is:

$$
\mathcal{H} = \pi\dot{\phi} - \mathcal{L} = \frac{1}{2}\pi^2 + \frac{1}{2}(\nabla\phi)^2 + \frac{1}{2}m^2\phi^2
$$

The total Hamiltonian is:

$$
H = \int d^3x \, \mathcal{H}
$$

## 2. Fourier Decomposition (Section 2.3)

### 2.1 Fourier Transform of the Field

To solve the classical Klein-Gordon equation, we Fourier transform the field:

$$
\phi(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} e^{i\mathbf{p}\cdot\mathbf{x}} \phi(\mathbf{p}, t)
$$

Substituting into the Klein-Gordon equation:

$$
(\ddot{\phi} + \mathbf{p}^2 + m^2)\phi(\mathbf{p}, t) = 0
$$

Define the energy of a mode:

$$
\omega_\mathbf{p} = \sqrt{\mathbf{p}^2 + m^2}
$$

Then the equation becomes:

$$
\ddot{\phi}(\mathbf{p}, t) + \omega_\mathbf{p}^2 \phi(\mathbf{p}, t) = 0
$$

**This is exactly the equation of a harmonic oscillator with frequency ωₚ!**

### 2.2 General Solution

The general solution is:

$$
\phi(\mathbf{p}, t) = \frac{1}{\sqrt{2\omega_\mathbf{p}}} [a_\mathbf{p} e^{-i\omega_\mathbf{p} t} + a_{-\mathbf{p}}^* e^{i\omega_\mathbf{p} t}]
$$

where $a_\mathbf{p}$ and $a_{-\mathbf{p}}^*$ are complex coefficients (classical amplitudes).

### 2.3 Reality Condition

Since φ(x,t) is real, we must have:

$$
\phi^*(\mathbf{x}, t) = \phi(\mathbf{x}, t)
$$

This implies:

$$
\phi^*(\mathbf{p}, t) = \phi(-\mathbf{p}, t)
$$

Therefore:

$$
a_{-\mathbf{p}}^* = a_\mathbf{p}
$$

So we can write:

$$
\phi(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} [a_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)} + a_\mathbf{p}^* e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)}]
$$

### 2.4 The Conjugate Momentum

The conjugate momentum is:

$$
\pi(\mathbf{x}, t) = \dot{\phi}(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} (-i)\sqrt{\frac{\omega_\mathbf{p}}{2}} [a_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)} - a_\mathbf{p}^* e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)}]
$$

### 2.5 Normalization Choice

The factor $\frac{1}{\sqrt{2\omega_\mathbf{p}}}$ is chosen for convenience in quantization. It ensures that:
- The commutation relations have a simple form
- The single-particle states are properly normalized
- The Lorentz-invariant measure appears naturally

## 3. Hamiltonian in Terms of Modes

### 3.1 Expressing H in Terms of aₚ

We can express the Hamiltonian in terms of the Fourier modes. After substituting the Fourier expansions and performing the spatial integrals (using the orthogonality of plane waves), we get:

$$
H = \int \frac{d^3p}{(2\pi)^3} \omega_\mathbf{p} a_\mathbf{p}^* a_\mathbf{p}
$$

**This is the key result**: The Hamiltonian is a sum over modes, where each mode contributes energy $\omega_\mathbf{p}$ times $|a_\mathbf{p}|^2$.

### 3.2 Derivation Details

Starting from:

$$
H = \frac{1}{2}\int d^3x [\pi^2 + (\nabla\phi)^2 + m^2\phi^2]
$$

Substitute the Fourier expansions and note:
- $\nabla\phi$ brings down factors of $i\mathbf{p}$
- Cross terms between $e^{i\mathbf{p}\cdot\mathbf{x}}$ and $e^{i\mathbf{p}'\cdot\mathbf{x}}$ integrate to $(2\pi)^3\delta^{(3)}(\mathbf{p} + \mathbf{p}')$
- Terms like $a_\mathbf{p} a_{\mathbf{p}'}$ and $a_\mathbf{p}^* a_{\mathbf{p}'}^*$ vanish by symmetry or cancel

After careful calculation:

$$
H = \int \frac{d^3p}{(2\pi)^3} \frac{1}{2}\omega_\mathbf{p} [a_\mathbf{p}^* a_\mathbf{p} + a_\mathbf{p} a_\mathbf{p}^*]
$$

Classically, $a_\mathbf{p}^* a_\mathbf{p} = a_\mathbf{p} a_\mathbf{p}^*$ (they're just complex numbers), so:

$$
H = \int \frac{d^3p}{(2\pi)^3} \omega_\mathbf{p} a_\mathbf{p}^* a_\mathbf{p}
$$

## 4. Canonical Quantization

### 4.1 Promoting Fields to Operators

We now quantize by promoting the field and momentum to operators satisfying canonical commutation relations:

$$
[\phi(\mathbf{x}), \pi(\mathbf{y})] = i\delta^{(3)}(\mathbf{x} - \mathbf{y})
$$

$$
[\phi(\mathbf{x}), \phi(\mathbf{y})] = 0, \quad [\pi(\mathbf{x}), \pi(\mathbf{y})] = 0
$$

These are equal-time commutation relations (at the same time t).

### 4.2 Promoting Fourier Coefficients to Operators

The classical amplitudes $a_\mathbf{p}$ and $a_\mathbf{p}^*$ become operators $\hat{a}_\mathbf{p}$ and $\hat{a}_\mathbf{p}^\dagger$.

The quantum field operator is:

$$
\hat{\phi}(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} [\hat{a}_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)} + \hat{a}_\mathbf{p}^\dagger e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)}]
$$

And the conjugate momentum operator:

$$
\hat{\pi}(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} (-i)\sqrt{\frac{\omega_\mathbf{p}}{2}} [\hat{a}_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)} - \hat{a}_\mathbf{p}^\dagger e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p} t)}]
$$

### 4.3 Commutation Relations for Creation/Annihilation Operators

To satisfy the canonical commutation relations for the fields, we impose:

$$
[\hat{a}_\mathbf{p}, \hat{a}_{\mathbf{p}'}^\dagger] = (2\pi)^3 \delta^{(3)}(\mathbf{p} - \mathbf{p}')
$$

$$
[\hat{a}_\mathbf{p}, \hat{a}_{\mathbf{p}'}] = 0, \quad [\hat{a}_\mathbf{p}^\dagger, \hat{a}_{\mathbf{p}'}^\dagger] = 0
$$

**Verification**: You can verify that these commutation relations for $\hat{a}$ and $\hat{a}^\dagger$ imply the canonical commutation relations for $\hat{\phi}$ and $\hat{\pi}$ by direct substitution.

### 4.4 The Quantum Hamiltonian

The quantum Hamiltonian becomes:

$$
\hat{H} = \int \frac{d^3p}{(2\pi)^3} \frac{\omega_\mathbf{p}}{2} [\hat{a}_\mathbf{p}^\dagger \hat{a}_\mathbf{p} + \hat{a}_\mathbf{p} \hat{a}_\mathbf{p}^\dagger]
$$

Using the commutation relation:

$$
\hat{a}_\mathbf{p} \hat{a}_\mathbf{p}^\dagger = \hat{a}_\mathbf{p}^\dagger \hat{a}_\mathbf{p} + (2\pi)^3\delta^{(3)}(0)
$$

We get:

$$
\hat{H} = \int \frac{d^3p}{(2\pi)^3} \omega_\mathbf{p} \left[\hat{a}_\mathbf{p}^\dagger \hat{a}_\mathbf{p} + \frac{1}{2}(2\pi)^3\delta^{(3)}(0)\right]
$$

The second term is the **zero-point energy** (infinite constant), which we typically normal-order away:

$$
:\hat{H}: = \int \frac{d^3p}{(2\pi)^3} \omega_\mathbf{p} \hat{a}_\mathbf{p}^\dagger \hat{a}_\mathbf{p}
$$

where : : denotes normal ordering (all creation operators to the left of annihilation operators).

## 5. Fock Space and Particle Interpretation

### 5.1 The Vacuum State

The vacuum state $|0\rangle$ is defined by:

$$
\hat{a}_\mathbf{p} |0\rangle = 0 \quad \text{for all } \mathbf{p}
$$

The vacuum has energy:

$$
:\hat{H}: |0\rangle = 0
$$

### 5.2 Single-Particle States

A single-particle state with momentum **p** is:

$$
|\mathbf{p}\rangle = \hat{a}_\mathbf{p}^\dagger |0\rangle
$$

This state has energy:

$$
:\hat{H}: |\mathbf{p}\rangle = \omega_\mathbf{p} |\mathbf{p}\rangle
$$

**Interpretation**: $\hat{a}_\mathbf{p}^\dagger$ creates a particle with momentum **p** and energy $\omega_\mathbf{p} = \sqrt{\mathbf{p}^2 + m^2}$.

### 5.3 Multi-Particle States

Multi-particle states are created by acting with multiple creation operators:

$$
|\mathbf{p}_1, \mathbf{p}_2, \ldots, \mathbf{p}_n\rangle = \hat{a}_{\mathbf{p}_1}^\dagger \hat{a}_{\mathbf{p}_2}^\dagger \cdots \hat{a}_{\mathbf{p}_n}^\dagger |0\rangle
$$

Since the creation operators commute, these are **bosonic** states (symmetric under particle exchange).

### 5.4 Fock Space

The Fock space is the direct sum of all n-particle Hilbert spaces:

$$
\mathcal{F} = \bigoplus_{n=0}^{\infty} \mathcal{H}_n
$$

where:
- $\mathcal{H}_0 = \text{span}\{|0\rangle\}$ (vacuum)
- $\mathcal{H}_1 = \text{span}\{|\mathbf{p}\rangle\}$ (single particles)
- $\mathcal{H}_2 = \text{span}\{|\mathbf{p}_1, \mathbf{p}_2\rangle\}$ (two particles)
- etc.

### 5.5 Number Operator

Define the number operator for mode **p**:

$$
\hat{N}_\mathbf{p} = \hat{a}_\mathbf{p}^\dagger \hat{a}_\mathbf{p}
$$

This counts the number of particles in mode **p**:

$$
\hat{N}_\mathbf{p} |\mathbf{p}_1, \ldots, \mathbf{p}_n\rangle = n_\mathbf{p} |\mathbf{p}_1, \ldots, \mathbf{p}_n\rangle
$$

where $n_\mathbf{p}$ is the number of times **p** appears in the list.

The total number operator is:

$$
\hat{N} = \int \frac{d^3p}{(2\pi)^3} \hat{N}_\mathbf{p}
$$

## 6. Connection to Quantum Harmonic Oscillator

### 6.1 Single Harmonic Oscillator Review

Recall the quantum harmonic oscillator with frequency ω:

- Hamiltonian: $\hat{H} = \hbar\omega(\hat{a}^\dagger\hat{a} + \frac{1}{2})$
- Commutation: $[\hat{a}, \hat{a}^\dagger] = 1$
- Energy levels: $E_n = \hbar\omega(n + \frac{1}{2})$
- States: $|n\rangle = \frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle$

### 6.2 Field as Infinite Collection of Oscillators

**The Klein-Gordon field is exactly an infinite collection of independent harmonic oscillators**, one for each momentum mode **p**:

- Each mode has frequency $\omega_\mathbf{p} = \sqrt{\mathbf{p}^2 + m^2}$
- The oscillator for mode **p** has operators $\hat{a}_\mathbf{p}$ and $\hat{a}_\mathbf{p}^\dagger$
- The energy of mode **p** is $\omega_\mathbf{p}(n_\mathbf{p} + \frac{1}{2})$ where $n_\mathbf{p}$ is the occupation number

### 6.3 Field Degrees of Freedom

- **Classically**: φ(x) has one degree of freedom at each point x (infinite-dimensional configuration space)
- **After Fourier transform**: One complex amplitude $a_\mathbf{p}$ for each **p** (but reality condition makes them not all independent)
- **Quantum mechanically**: One harmonic oscillator for each mode **p**

This is the key insight: **field quantization = quantizing infinitely many harmonic oscillators simultaneously**.

## 7. Schrödinger Picture (Section 2.3)

### 7.1 Definition of Schrödinger Picture

In the **Schrödinger picture**:
- Operators are **time-independent** (except for explicit time dependence in the Hamiltonian)
- States evolve in time according to the Schrödinger equation

$$
i\frac{\partial}{\partial t}|\psi(t)\rangle_S = \hat{H}|\psi(t)\rangle_S
$$

### 7.2 Field Operators in Schrödinger Picture

In the Schrödinger picture, the field operators depend only on spatial coordinates:

$$
\hat{\phi}_S(\mathbf{x}) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} [\hat{a}_\mathbf{p} e^{i\mathbf{p}\cdot\mathbf{x}} + \hat{a}_\mathbf{p}^\dagger e^{-i\mathbf{p}\cdot\mathbf{x}}]
$$

$$
\hat{\pi}_S(\mathbf{x}) = \int \frac{d^3p}{(2\pi)^3} (-i)\sqrt{\frac{\omega_\mathbf{p}}{2}} [\hat{a}_\mathbf{p} e^{i\mathbf{p}\cdot\mathbf{x}} - \hat{a}_\mathbf{p}^\dagger e^{-i\mathbf{p}\cdot\mathbf{x}}]
$$

**Note**: No time dependence in the operators! The time dependence is entirely in the states.

### 7.3 Time Evolution of States

A state evolves as:

$$
|\psi(t)\rangle_S = e^{-i\hat{H}t}|\psi(0)\rangle_S
$$

(Setting $\hbar = 1$.)

For the vacuum:

$$
|0(t)\rangle_S = e^{-i\hat{H}t}|0\rangle_S = |0\rangle_S
$$

since $\hat{H}|0\rangle = 0$ (in normal-ordered form).

For a single-particle state:

$$
|\mathbf{p}(t)\rangle_S = e^{-i\hat{H}t}|\mathbf{p}\rangle_S = e^{-i\omega_\mathbf{p}t}|\mathbf{p}\rangle_S
$$

### 7.4 Schrödinger Picture: Physical Interpretation

- The operators $\hat{a}_\mathbf{p}$ and $\hat{a}_\mathbf{p}^\dagger$ are **time-independent**
- They always create/annihilate particles in the same momentum eigenstate
- The phase factor $e^{-i\omega_\mathbf{p}t}$ represents the time evolution of the state's phase
- Measurements are performed using time-independent operators

### 7.5 Example: Expectation Value in Schrödinger Picture

Consider the expectation value of the field:

$$
\langle\psi(t)|\hat{\phi}_S(\mathbf{x})|\psi(t)\rangle_S
$$

The operator is time-independent, but the states carry all the time dependence. For a single-particle state:

$$
\langle\mathbf{p}(t)|\hat{\phi}_S(\mathbf{x})|\mathbf{p}(t)\rangle_S = \langle\mathbf{p}|e^{i\hat{H}t}\hat{\phi}_S(\mathbf{x})e^{-i\hat{H}t}|\mathbf{p}\rangle
$$

This shows how time evolution is encoded in the states.

## 8. Heisenberg Picture (Section 2.4)

### 8.1 Definition of Heisenberg Picture

In the **Heisenberg picture**:
- States are **time-independent**
- Operators evolve in time

The relationship between pictures is:

$$
\hat{O}_H(t) = e^{i\hat{H}t} \hat{O}_S e^{-i\hat{H}t}
$$

$$
|\psi\rangle_H = |\psi(0)\rangle_S
$$

The Heisenberg equation of motion is:

$$
\frac{d\hat{O}_H}{dt} = i[\hat{H}, \hat{O}_H] + \frac{\partial \hat{O}_H}{\partial t}
$$

(The last term is for explicit time dependence, which we usually don't have.)

### 8.2 Time Evolution of Creation/Annihilation Operators

Let's find how $\hat{a}_\mathbf{p}$ evolves in the Heisenberg picture.

The commutator with the Hamiltonian is:

$$
[\hat{H}, \hat{a}_\mathbf{p}] = \int \frac{d^3k}{(2\pi)^3} \omega_\mathbf{k} [\hat{a}_\mathbf{k}^\dagger \hat{a}_\mathbf{k}, \hat{a}_\mathbf{p}]
$$

Using $[\hat{a}_\mathbf{k}^\dagger \hat{a}_\mathbf{k}, \hat{a}_\mathbf{p}] = -\hat{a}_\mathbf{k}^\dagger [\hat{a}_\mathbf{k}, \hat{a}_\mathbf{p}] = -\hat{a}_\mathbf{k}^\dagger (2\pi)^3\delta^{(3)}(\mathbf{k} - \mathbf{p})$:

$$
[\hat{H}, \hat{a}_\mathbf{p}] = -\omega_\mathbf{p} \hat{a}_\mathbf{p}
$$

Therefore:

$$
\frac{d\hat{a}_\mathbf{p}}{dt} = i[\hat{H}, \hat{a}_\mathbf{p}] = -i\omega_\mathbf{p} \hat{a}_\mathbf{p}
$$

This has the solution:

$$
\hat{a}_\mathbf{p}(t) = e^{-i\omega_\mathbf{p}t} \hat{a}_\mathbf{p}(0)
$$

Similarly:

$$
\hat{a}_\mathbf{p}^\dagger(t) = e^{i\omega_\mathbf{p}t} \hat{a}_\mathbf{p}^\dagger(0)
$$

### 8.3 Field Operators in Heisenberg Picture

Substituting the time-dependent operators:

$$
\hat{\phi}_H(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} [\hat{a}_\mathbf{p}(0) e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)} + \hat{a}_\mathbf{p}^\dagger(0) e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)}]
$$

We can drop the (0) labels and just write:

$$
\hat{\phi}_H(\mathbf{x}, t) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} [\hat{a}_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)} + \hat{a}_\mathbf{p}^\dagger e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)}]
$$

**This is the same form as our original expansion!** The time dependence is now explicit in the field operator.

### 8.4 Klein-Gordon Equation for Heisenberg Operators

The Heisenberg field operator satisfies:

$$
(\partial_\mu \partial^\mu + m^2)\hat{\phi}_H(x) = 0
$$

You can verify this by direct differentiation:

$$
\frac{\partial^2 \hat{\phi}_H}{\partial t^2} = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} (-\omega_\mathbf{p}^2)[\hat{a}_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)} + \hat{a}_\mathbf{p}^\dagger e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)}]
$$

$$
\nabla^2 \hat{\phi}_H = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_\mathbf{p}}} (-\mathbf{p}^2)[\hat{a}_\mathbf{p} e^{i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)} + \hat{a}_\mathbf{p}^\dagger e^{-i(\mathbf{p}\cdot\mathbf{x} - \omega_\mathbf{p}t)}]
$$

Since $\omega_\mathbf{p}^2 = \mathbf{p}^2 + m^2$:

$$
(\Box + m^2)\hat{\phi}_H = 0
$$

**The quantum field operator satisfies the classical field equation!**

### 8.5 Commutation Relations at Different Times

In the Heisenberg picture, we can compute commutators at different times. At equal times:

$$
[\hat{\phi}_H(\mathbf{x}, t), \hat{\pi}_H(\mathbf{y}, t)] = i\delta^{(3)}(\mathbf{x} - \mathbf{y})
$$

At unequal times, the commutator is more complicated and is related to the **propagator**.

### 8.6 Heisenberg Picture: Physical Interpretation

- Operators evolve in time, carrying the dynamics of the system
- States are frozen at $t = 0$
- Each mode oscillates at its natural frequency $\omega_\mathbf{p}$
- The field operator $\hat{\phi}_H(x, t)$ is a solution to the Klein-Gordon equation
- Measurements at different times use different operators

### 8.7 Example: Expectation Value in Heisenberg Picture

The same expectation value as before:

$$
\langle\psi|\hat{\phi}_H(\mathbf{x}, t)|\psi\rangle_H
$$

Now the state is time-independent, but the operator carries the time dependence. For a single-particle state:

$$
\langle\mathbf{p}|\hat{\phi}_H(\mathbf{x}, t)|\mathbf{p}\rangle_H
$$

The result is the same as in the Schrödinger picture (as it must be - physics doesn't depend on the picture).

## 9. Comparison of Pictures

### 9.1 Summary Table

| Aspect                 | Schrödinger Picture                                 | Heisenberg Picture                                                   |
| ---------------------- | --------------------------------------------------- | -------------------------------------------------------------------- |
| **States**             | Time-dependent: $\|\psi(t)\rangle$                  | Time-independent: $\|\psi\rangle$                                    |
| **Operators**          | Time-independent: $\hat{O}_S$                       | Time-dependent: $\hat{O}_H(t)$                                       |
| **Evolution**          | $\|\psi(t)\rangle = e^{-i\hat{H}t}\|\psi(0)\rangle$ | $\hat{O}_H(t) = e^{i\hat{H}t}\hat{O}_S e^{-i\hat{H}t}$               |
| **Field $\hat{\phi}$** | $\hat{\phi}_S(\mathbf{x})$ (no time)                | $\hat{\phi}_H(\mathbf{x}, t)$                                        |
| **Creation op**        | $\hat{a}_\mathbf{p}$ (constant)                     | $\hat{a}_\mathbf{p}(t) = e^{-i\omega_\mathbf{p}t}\hat{a}_\mathbf{p}$ |
| **Commutators**        | Equal-time only                                     | All times                                                            |
| **Intuition**          | State evolves through Hilbert space                 | Operators evolve, state fixed                                        |

### 9.2 Equivalence

Both pictures give the same physical predictions:

$$
\langle\psi(t)|\hat{O}_S|\psi(t)\rangle_S = \langle\psi|\hat{O}_H(t)|\psi\rangle_H
$$

The choice is a matter of convenience:
- **Schrödinger picture**: Better for time-dependent problems, initial conditions
- **Heisenberg picture**: Better for field theory, emphasizes causal structure, natural for QFT

### 9.3 Why Heisenberg Picture is Preferred in QFT

1. **Locality**: The field operator $\hat{\phi}_H(x)$ makes locality manifest - the operator is at spacetime point $x$
2. **Covariance**: Lorentz transformations act naturally on spacetime-dependent operators
3. **Causality**: Commutators at spacelike separation vanish (micro-causality)
4. **S-matrix**: Scattering amplitudes are naturally expressed as matrix elements of Heisenberg operators
5. **Interaction picture**: The interaction picture (used in perturbation theory) is closer to Heisenberg picture

## 10. Interaction Picture (Brief Preview)

### 10.1 Definition

The **interaction picture** (or Dirac picture) is a hybrid:
- Split Hamiltonian: $\hat{H} = \hat{H}_0 + \hat{H}_{\text{int}}$
- States evolve under $\hat{H}_{\text{int}}$
- Operators evolve under $\hat{H}_0$

$$
\hat{O}_I(t) = e^{i\hat{H}_0 t} \hat{O}_S e^{-i\hat{H}_0 t}
$$

$$
|\psi(t)\rangle_I = e^{i\hat{H}_0 t} |\psi(t)\rangle_S
$$

### 10.2 Equations of Motion

$$
i\frac{\partial}{\partial t}|\psi(t)\rangle_I = \hat{H}_{\text{int}, I}(t)|\psi(t)\rangle_I
$$

$$
\frac{d\hat{O}_I}{dt} = i[\hat{H}_0, \hat{O}_I]
$$

### 10.3 Use in Perturbation Theory

For the Klein-Gordon field:
- $\hat{H}_0$: Free field Hamiltonian (harmonic oscillators)
- $\hat{H}_{\text{int}}$: Interaction terms (e.g., $\lambda\phi^4$)

The interaction picture field operators are free fields (easy to work with), while interactions are treated perturbatively via time-ordered products and Feynman diagrams.

## 11. Physical Insights and Connections

### 11.1 Particle Creation and Annihilation

**Key insight**: In QFT, particles are not fundamental - **fields are fundamental**, and particles are excitations of the field.

- $\hat{a}_\mathbf{p}^\dagger$: Creates a quantum of energy $\omega_\mathbf{p}$ in mode **p**
- We interpret this as creating a particle with momentum **p**
- The particle is a localized excitation of a field that extends over all space

### 11.2 Vacuum Fluctuations

Even in the vacuum state, the field operators have non-zero expectation values of squares:

$$
\langle 0|\hat{\phi}^2(x)|0\rangle \neq 0
$$

This represents **quantum fluctuations** of the field - the field is constantly fluctuating even in the absence of particles.

### 11.3 Uncertainty Principle for Fields

The field and its conjugate momentum satisfy:

$$
\Delta\phi \cdot \Delta\pi \geq \frac{1}{2}|\langle[\hat{\phi}, \hat{\pi}]\rangle| = \frac{1}{2}
$$

There's an inherent uncertainty in the field configuration, analogous to position-momentum uncertainty.

### 11.4 Many-Body Quantum Mechanics vs QFT

| Aspect                    | Many-Body QM         | QFT                               |
| ------------------------- | -------------------- | --------------------------------- |
| **Particles**             | Fixed number         | Variable number                   |
| **Hilbert space**         | Fixed dimension      | Fock space (infinite-dimensional) |
| **Creation/annihilation** | Not fundamental      | Fundamental                       |
| **Example**               | Electrons in a solid | Photons, scalar particles         |

QFT naturally describes systems where particle number can change (e.g., photon emission/absorption).

### 11.5 Second Quantization

The procedure we followed is sometimes called **second quantization**:
1. **First quantization**: Classical mechanics → Quantum mechanics (particles)
2. **Second quantization**: Classical field → Quantum field (field modes)

But this terminology is misleading - there's only one quantization. "Second quantization" is just quantizing a field instead of a particle trajectory.

### 11.6 Continuum Limit

The integral over **p** is the continuum limit of a discrete sum. In a finite box of volume $V = L^3$ with periodic boundary conditions:

- Allowed momenta: $\mathbf{p} = \frac{2\pi}{L}(n_x, n_y, n_z)$ where $n_i$ are integers
- Momentum space density: $\frac{V}{(2\pi)^3}$
- Replacement: $\sum_\mathbf{p} \to \frac{V}{(2\pi)^3}\int d^3p$

Taking $L \to \infty$ recovers the continuum field theory.

## 12. Technical Details and Subtleties

### 12.1 Lorentz Invariance

The Klein-Gordon field is a **scalar field** - it transforms trivially under Lorentz transformations:

$$
\phi'(x') = \phi(x)
$$

where $x' = \Lambda x$ for Lorentz transformation $\Lambda$.

The measure in momentum space:

$$
\frac{d^3p}{(2\pi)^3 2\omega_\mathbf{p}}
$$

is **Lorentz invariant** (this is not obvious but can be proven).

### 12.2 Normalization of States

The single-particle states are normalized as:

$$
\langle\mathbf{p}|\mathbf{p}'\rangle = (2\pi)^3 \delta^{(3)}(\mathbf{p} - \mathbf{p}')
$$

This is a **continuum normalization**. In a finite volume:

$$
\langle\mathbf{p}|\mathbf{p}'\rangle = V\delta_{\mathbf{p},\mathbf{p}'}
$$

For Lorentz-invariant normalization:

$$
\langle\mathbf{p}|\mathbf{p}'\rangle = 2\omega_\mathbf{p}(2\pi)^3\delta^{(3)}(\mathbf{p} - \mathbf{p}')
$$

### 12.3 Normal Ordering and Infinities

The zero-point energy:

$$
E_0 = \int \frac{d^3p}{(2\pi)^3} \frac{\omega_\mathbf{p}}{2}
$$

is **infinite**. This is not a problem because:
1. Only energy *differences* are measurable
2. Normal ordering removes this constant
3. In curved spacetime or finite temperature, vacuum energy has physical effects (Casimir effect, cosmological constant)

### 12.4 Wick's Theorem

For time-ordered products of field operators, **Wick's theorem** allows us to express products as sums of contractions:

$$
T\{\hat{\phi}(x_1)\hat{\phi}(x_2)\cdots\} = \text{normal ordered products + contractions}
$$

where a contraction is:

$$
\langle 0|T\{\hat{\phi}(x_1)\hat{\phi}(x_2)\}|0\rangle = D_F(x_1 - x_2)
$$

the Feynman propagator.

### 12.5 Canonical vs Path Integral Quantization

What we've done is **canonical quantization**:
- Start with classical Hamiltonian
- Promote variables to operators
- Impose commutation relations

An alternative is **path integral quantization**:
- Sum over all field configurations
- Weight by $e^{iS[\phi]}$
- Gives same results but different perspective

## 13. Connection to Peskin & Schroeder

### 13.1 Section 2.3: The Klein-Gordon Field as Harmonic Oscillators

Peskin covers:
- Fourier expansion of the classical field
- Canonical quantization procedure
- Creation and annihilation operators
- Fock space construction
- Interpretation as infinite collection of harmonic oscillators
- Normal ordering and zero-point energy

**Key equations**:
- $(2.25)$: Mode expansion
- $(2.27)$: Hamiltonian in terms of modes
- $(2.29)$: Commutation relations for $a$ and $a^\dagger$
- $(2.31)$: Quantum Hamiltonian

### 13.2 Section 2.4: The Klein-Gordon Field in Space-Time

Peskin covers:
- Causality and microcausality
- Propagators: Feynman, retarded, advanced
- Green's functions
- Physical interpretation of antiparticles

**Key concepts**:
- Commutator $[\phi(x), \phi(y)]$ at spacelike separation vanishes
- This ensures causality - measurements at spacelike separated points don't interfere
- Propagator $D_F(x - y)$ describes particle propagation between spacetime points

### 13.3 What We've Covered

This document focuses on:
- ✅ Klein-Gordon equation and its solutions
- ✅ Fourier decomposition into modes
- ✅ Quantization and creation/annihilation operators
- ✅ Fock space and particle interpretation
- ✅ Schrödinger vs Heisenberg pictures
- ⚠️ Propagators (mentioned but not detailed)
- ❌ Antiparticles and complex scalar fields (not covered - see P&S 2.5)

## 14. Worked Example: Two-Particle State

### 14.1 Creating the State

Consider a state with two particles at momenta **p₁** and **p₂**:

$$
|\mathbf{p}_1, \mathbf{p}_2\rangle = \hat{a}_{\mathbf{p}_1}^\dagger \hat{a}_{\mathbf{p}_2}^\dagger |0\rangle
$$

### 14.2 Energy

The energy is:

$$
\hat{H}|\mathbf{p}_1, \mathbf{p}_2\rangle = (\omega_{\mathbf{p}_1} + \omega_{\mathbf{p}_2})|\mathbf{p}_1, \mathbf{p}_2\rangle
$$

Total energy: $E = \omega_{\mathbf{p}_1} + \omega_{\mathbf{p}_2}$

### 14.3 Symmetry

Since creation operators commute:

$$
\hat{a}_{\mathbf{p}_1}^\dagger \hat{a}_{\mathbf{p}_2}^\dagger = \hat{a}_{\mathbf{p}_2}^\dagger \hat{a}_{\mathbf{p}_1}^\dagger
$$

The state is symmetric:

$$
|\mathbf{p}_1, \mathbf{p}_2\rangle = |\mathbf{p}_2, \mathbf{p}_1\rangle
$$

**Bosonic statistics**: Particles are indistinguishable bosons.

### 14.4 Normalization

$$
\langle\mathbf{p}_1, \mathbf{p}_2|\mathbf{p}_1', \mathbf{p}_2'\rangle = (2\pi)^6 [\delta^{(3)}(\mathbf{p}_1 - \mathbf{p}_1')\delta^{(3)}(\mathbf{p}_2 - \mathbf{p}_2') + \delta^{(3)}(\mathbf{p}_1 - \mathbf{p}_2')\delta^{(3)}(\mathbf{p}_2 - \mathbf{p}_1')]
$$

The two terms account for the two ways to match particles.

### 14.5 Field Expectation Value

$$
\langle\mathbf{p}_1, \mathbf{p}_2|\hat{\phi}(\mathbf{x})|0\rangle = \frac{1}{\sqrt{2\omega_{\mathbf{p}_1}}}e^{i\mathbf{p}_1\cdot\mathbf{x}} + \frac{1}{\sqrt{2\omega_{\mathbf{p}_2}}}e^{i\mathbf{p}_2\cdot\mathbf{x}}
$$

This represents a superposition of two plane waves.

## 15. Summary and Key Takeaways

### 15.1 Main Points

1. **The Klein-Gordon field is an infinite collection of harmonic oscillators**, one for each momentum mode **p**

2. **Quantization procedure**:
   - Fourier transform the field
   - Each mode becomes a quantum harmonic oscillator
   - Creation/annihilation operators satisfy bosonic commutation relations

3. **Particle interpretation**:
   - $\hat{a}_\mathbf{p}^\dagger$ creates a particle with momentum **p** and energy $\omega_\mathbf{p} = \sqrt{\mathbf{p}^2 + m^2}$
   - Particles are quanta of the field
   - Multi-particle states form Fock space

4. **Schrödinger picture**:
   - Operators time-independent
   - States evolve: $|\psi(t)\rangle = e^{-i\hat{H}t}|\psi(0)\rangle$
   - Natural for non-relativistic quantum mechanics

5. **Heisenberg picture**:
   - States time-independent
   - Operators evolve: $\hat{O}_H(t) = e^{i\hat{H}t}\hat{O}_S e^{-i\hat{H}t}$
   - Natural for QFT, makes locality and causality manifest
   - Field operators satisfy Klein-Gordon equation

### 15.2 Physical Picture

Think of the vacuum as an infinite sea of harmonic oscillators, all in their ground states. Creating a particle means exciting one (or more) of these oscillators to a higher energy level. The field $\hat{\phi}(x, t)$ is a superposition of all these oscillating modes.

### 15.3 Mathematical Structure

- **Configuration space**: Field values φ(x) at each point
- **Phase space**: (φ(x), π(x)) with Poisson brackets
- **Quantum theory**: Operators $(\hat{\phi}(x), \hat{\pi}(x))$ with commutation relations
- **Fock space**: Hilbert space of all possible particle configurations

### 15.4 Why This Matters

This formalism is the foundation for:
- Quantum electrodynamics (QED)
- Quantum chromodynamics (QCD)
- Standard Model of particle physics
- Effective field theories
- Condensed matter physics (phonons, magnons, etc.)

Understanding the Klein-Gordon field as harmonic oscillators is the first step toward understanding all of modern quantum field theory.

## 16. Further Reading

### 16.1 Peskin & Schroeder

- **Chapter 2**: Complete treatment of Klein-Gordon field
- **Section 2.5**: Complex scalar field and antiparticles
- **Chapter 3**: Dirac field (fermions)
- **Chapter 4**: Interacting fields and perturbation theory

### 16.2 Other Textbooks

- **Weinberg, "The Quantum Theory of Fields"**: More rigorous, emphasizes Lorentz covariance
- **Srednicki, "Quantum Field Theory"**: Path integral approach
- **Zee, "Quantum Field Theory in a Nutshell"**: More intuitive, less rigorous
- **Ryder, "Quantum Field Theory"**: Good for canonical quantization

### 16.3 Topics for Further Study

- Feynman propagator and Green's functions
- LSZ reduction formula
- S-matrix and scattering amplitudes
- Interaction picture and perturbation theory
- Wick's theorem and Feynman diagrams
- Complex scalar field and antiparticles
- Dirac field and fermions
- Gauge theories and QED

## Appendix A: Useful Formulas

### A.1 Fourier Transforms

$$
f(x) = \int \frac{d^3p}{(2\pi)^3} e^{i\mathbf{p}\cdot\mathbf{x}} f(\mathbf{p})
$$

$$
f(\mathbf{p}) = \int d^3x \, e^{-i\mathbf{p}\cdot\mathbf{x}} f(x)
$$

### A.2 Delta Functions

$$
\int \frac{d^3p}{(2\pi)^3} e^{i\mathbf{p}\cdot(\mathbf{x} - \mathbf{y})} = \delta^{(3)}(\mathbf{x} - \mathbf{y})
$$

$$
\delta^{(3)}(\mathbf{x}) = \int \frac{d^3p}{(2\pi)^3} e^{i\mathbf{p}\cdot\mathbf{x}}
$$

### A.3 Commutator Identities

$$
[AB, C] = A[B, C] + [A, C]B
$$

$$
[A, BC] = [A, B]C + B[A, C]
$$

$$
e^A B e^{-A} = B + [A, B] + \frac{1}{2!}[A, [A, B]] + \cdots
$$

### A.4 Time Ordering

$$
T\{\hat{A}(t_1)\hat{B}(t_2)\} = \begin{cases}
\hat{A}(t_1)\hat{B}(t_2) & t_1 > t_2 \\
\hat{B}(t_2)\hat{A}(t_1) & t_2 > t_1
\end{cases}
$$

## Appendix B: Harmonic Oscillator Review

### B.1 Classical Harmonic Oscillator

Hamiltonian:

$$
H = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 x^2
$$

Solutions: $x(t) = A\cos(\omega t + \phi)$

### B.2 Quantum Harmonic Oscillator

Operators:

$$
\hat{a} = \sqrt{\frac{m\omega}{2\hbar}}(\hat{x} + \frac{i\hat{p}}{m\omega})
$$

$$
\hat{a}^\dagger = \sqrt{\frac{m\omega}{2\hbar}}(\hat{x} - \frac{i\hat{p}}{m\omega})
$$

Commutation:

$$
[\hat{a}, \hat{a}^\dagger] = 1
$$

Hamiltonian:

$$
\hat{H} = \hbar\omega(\hat{a}^\dagger\hat{a} + \frac{1}{2})
$$

Energy eigenstates:

$$
|n\rangle = \frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle, \quad E_n = \hbar\omega(n + \frac{1}{2})
$$

### B.3 Coherent States

Coherent states are eigenstates of $\hat{a}$:

$$
\hat{a}|\alpha\rangle = \alpha|\alpha\rangle
$$

$$
|\alpha\rangle = e^{-|\alpha|^2/2} \sum_{n=0}^{\infty} \frac{\alpha^n}{\sqrt{n!}}|n\rangle
$$

These are the most "classical" quantum states, with minimum uncertainty.
