# Canonical Quantization: From Classical Mechanics to Quantum Field Theory

## 1. Classical Mechanics: Hamiltonian Formalism

### 1.1 Phase Space

**Phase space** is the space that describes the complete state of a classical system. Each point in phase space represents one possible state.

For a system with **d degrees of freedom** (e.g., d particles in 1D, or 1 particle in 3D):
- We need d position coordinates: $q_1, q_2, \ldots, q_d$
- We need d momentum coordinates: $p_1, p_2, \ldots, p_d$

Therefore, phase space is:
```math
M = \mathbb{R}^{2d}
```

**Dimension**: 2d (we need 2d coordinates total to specify the state)

### 1.2 Hamilton's Equations

Hamilton's equations describe how the system evolves in time:

```math
\dot{q}_j = \frac{\partial H}{\partial p_j}, \quad \dot{p}_j = -\frac{\partial H}{\partial q_j}
```

where $H(q, p, t)$ is the Hamiltonian (total energy).

**Derivation from Lagrangian mechanics:**

1. Start with Lagrangian $L(q, \dot{q}, t)$

2. Define conjugate momentum:
```math
p = \frac{\partial L}{\partial \dot{q}}
```

3. Define Hamiltonian via Legendre transform:
```math
H(q, p, t) = p\dot{q} - L(q, \dot{q}, t)
```

4. Take differential of H:
```math
dH = \dot{q}dp - \frac{\partial L}{\partial q}dq - \frac{\partial L}{\partial \dot{q}}d\dot{q}
```

5. Using Euler-Lagrange equation $\frac{\partial L}{\partial q} = \dot{p}$ and $\frac{\partial L}{\partial \dot{q}} = p$:
```math
dH = \dot{q}dp - \dot{p}dq
```

6. Since $dH = \frac{\partial H}{\partial q}dq + \frac{\partial H}{\partial p}dp$, comparing coefficients gives Hamilton's equations.

### 1.3 Poisson Brackets

The **Poisson bracket** captures the dynamics of observables:

```math
\{f_1, f_2\} = \sum_i \left(\frac{\partial f_1}{\partial q_i}\frac{\partial f_2}{\partial p_i} - \frac{\partial f_1}{\partial p_i}\frac{\partial f_2}{\partial q_i}\right)
```

**Time evolution of observables:**

For any observable A:
```math
\frac{dA}{dt} = \{A, H\} + \frac{\partial A}{\partial t}
```

where:
- $\{A, H\}$: evolution due to system dynamics
- $\frac{\partial A}{\partial t}$: explicit time dependence of A

If A doesn't explicitly depend on time:
```math
\frac{dA}{dt} = \{A, H\}
```

**Key property**: The Hamiltonian H **generates time translations**. Taking the Poisson bracket with H tells you how observables evolve.

**Mathematical structure**: Poisson brackets give the space of observables F(M) a **Lie algebra** structure (satisfies antisymmetry and Jacobi identity).

## 2. Quantization in Quantum Mechanics

### 2.1 Dirac Quantization

**Quantization**: The procedure of turning a classical theory into a quantum theory.

**Dirac's prescription**: Promote classical observables to self-adjoint operators:
```math
\{f, g\} \rightarrow -\frac{i}{\hbar}[\hat{O}_f, \hat{O}_g]
```

Replace Poisson brackets with commutators (divided by $-i\hbar$).

**For position and momentum:**
```math
\{q, p\} = 1 \rightarrow [\hat{q}, \hat{p}] = i\hbar
```
```math
\{q, q\} = 0 \rightarrow [\hat{q}, \hat{q}] = 0
```
```math
\{p, p\} = 0 \rightarrow [\hat{p}, \hat{p}] = 0
```

### 2.2 Simple Example: Particle in 1D

**Classical system:**
- Phase space: (q, p)
- Poisson brackets: $\{q, p\} = 1$

**Quantization:**

Promote to operators satisfying:
```math
[\hat{q}, \hat{p}] = i\hbar
```

**Concrete representation on** $L^2(\mathbb{R})$:
- Position operator: $\hat{q}\psi(x) = x\psi(x)$ (multiply by x)
- Momentum operator: $\hat{p}\psi(x) = -i\hbar\frac{\partial\psi}{\partial x}$ (derivative)

**Verification:**
```math
[\hat{q}, \hat{p}]\psi = \hat{q}\hat{p}\psi - \hat{p}\hat{q}\psi = i\hbar\psi \quad \checkmark
```

**Observables:**
- Position q: "where is the particle?" → operator $\hat{q}$
- Momentum p: "what's the particle's momentum?" → operator $\hat{p}$

### 2.3 The Hilbert Space $L^2(\mathbb{R})$

$L^2(\mathbb{R})$ is the space of **square-integrable functions**:

```math
L^2(\mathbb{R}) = \left\{\psi(x) \mid \int_{-\infty}^{\infty} |\psi(x)|^2 dx < \infty\right\}
```

**Physical interpretation:**
- Quantum state = wavefunction $\psi(x)$
- Must satisfy: $\int |\psi(x)|^2 dx < \infty$ (finite total probability)
- Think: "all normalizable wavefunctions on the real line"

### 2.4 What Can Be Quantized?

**Fundamental observables to quantize**: position q and momentum p

**Everything else is built from these:**
- Energy: $H = \frac{p^2}{2m} + V(q)$
- Angular momentum: $L = q \times p$
- etc.

**Why only up to quadratic polynomials?**

- **Linear** F(q,p) = aq + bp: No ambiguity
 $math
  F(q,p) \rightarrow \hat{F} = a\hat{q} + b\hat{p}
 $

- **Quadratic** F(q,p) = aq² + bqp + cp²: Small ambiguity, manageable
 $math
  F(q,p) \rightarrow \hat{F} = a\hat{q}^2 + \frac{b}{2}(\hat{q}\hat{p} + \hat{p}\hat{q}) + c\hat{p}^2
 $

- **Degree ≥ 3**: **Operator ordering ambiguity**

  Classical: q²p (unambiguous)

  Quantum: $\hat{q}^2\hat{p}$, $\hat{q}\hat{p}\hat{q}$, $\hat{p}\hat{q}^2$ all differ!

  This is because $[\hat{q}, \hat{p}] \neq 0$

**Groenewold's theorem**: You cannot consistently quantize all polynomial observables of degree ≥ 3 using Dirac's prescription.

**Heisenberg algebra**: Linear polynomials in q, p close under Poisson brackets and form a Lie algebra.

### 2.5 Stone-von Neumann Theorem

**Statement:**

1. There are **no finite dimensional representations** of the Heisenberg algebra
   - $\hat{q}$ and $\hat{p}$ cannot be finite dimensional matrices
   - Proof: take the trace of $[\hat{q}, \hat{p}] = i\hbar\mathbb{1}$ → contradiction

2. All **irreducible representations** are **unitarily equivalent** and act on $L^2(\mathbb{R})$

**Unitarily equivalent** means: related by a unitary transformation
```math
\hat{q}_2 = U\hat{q}_1 U^\dagger, \quad \hat{p}_2 = U\hat{p}_1 U^\dagger
```

They describe the same physics in different "coordinates".

### 2.6 Different Representations

**Position representation:**
- Hilbert space: wavefunctions $\psi(x)$
- $\hat{q}\psi(x) = x\psi(x)$ (simple - just multiply)
- $\hat{p}\psi(x) = -i\hbar\frac{\partial\psi}{\partial x}$ (complicated - derivative)

**Momentum representation:**
- Hilbert space: wavefunctions $\phi(p)$
- $\hat{p}\phi(p) = p\phi(p)$ (simple - just multiply)
- $\hat{q}\phi(p) = i\hbar\frac{\partial\phi}{\partial p}$ (complicated - derivative)

**Relationship**: Connected by Fourier transform (which is unitary!)
```math
\phi(p) = \int \psi(x) e^{-ipx/\hbar} dx
```

**Important**: Same Hilbert space $L^2(\mathbb{R})$, different bases/coordinates!

**Stone-von Neumann**: All ways of representing $\hat{q}$ and $\hat{p}$ are related like this.

**Consequence**: There is essentially only **one** quantum mechanics for a particle in 1D.

### 2.7 Standard Quantization Procedure

**To quantize a system described by a Lagrangian:**

1. **Start with Lagrangian** $L(q, \dot{q})$

2. **Find conjugate momentum:**
  $math
   p = \frac{\partial L}{\partial \dot{q}}
  $

3. **Build Hamiltonian** (Legendre transform):
  $math
   H(q, p) = p\dot{q} - L(q, \dot{q})
  $

4. **Promote to operators:**
  $math
   q \rightarrow \hat{q}, \quad p \rightarrow \hat{p}
  $
   with canonical commutation relations:
  $math
   [\hat{q}, \hat{p}] = i\hbar
  $

5. **Hamiltonian becomes operator:**
  $math
   H(q,p) \rightarrow \hat{H}(\hat{q}, \hat{p})
  $

**Note**: Fourier transform is choosing a representation AFTER quantization, not part of quantization itself.

**Choosing a representation**: Pick which observable you want to be "simple" (diagonal):
- Position rep: work with $\psi(x)$, position is simple
- Momentum rep: work with $\phi(p)$, momentum is simple

These are related by Fourier transform - same state, different coordinates.

## 3. Quantization in Quantum Field Theory

### 3.1 Classical Field Theory

**Key difference from particle mechanics:**
- Particles: L, H (integrated quantities)
- Fields: $\mathcal{L}$, $\mathcal{H}$ (densities at each point in space)

**Action:**
```math
S[\phi] = \int dt\, L[\phi] = \int d^4x\, \mathcal{L}(\phi, \partial_\mu\phi)
```

where $d^4x = dt\, d^3q$ (spacetime volume element).

**Free real scalar field** of mass m:

**Lagrangian density:**
```math
\mathcal{L} = -\frac{1}{2}(\partial_\mu\phi)^2 - \frac{1}{2}m^2\phi^2
```

Expanding $(\partial_\mu\phi)^2 = (\partial_t\phi)^2 - (\nabla\phi)^2$:
```math
\mathcal{L} = \frac{1}{2}\dot{\phi}^2 - \frac{1}{2}(\nabla\phi)^2 - \frac{1}{2}m^2\phi^2
```

**Equation of motion** (Euler-Lagrange):
```math
(\partial^2 - m^2)\phi(t,q) = 0
```

where $\partial^2 = \partial_t^2 - \nabla^2$ is the d'Alembertian operator.

**Conjugate momentum density:**
```math
\pi(t,q) = \frac{\partial\mathcal{L}}{\partial\dot{\phi}} = \dot{\phi}
```

(Analogous to $p = \frac{\partial L}{\partial\dot{q}}$ for particles!)

**Hamiltonian density:**

Using $\mathcal{H} = \pi\dot{\phi} - \mathcal{L}$:
```math
\mathcal{H} = \dot{\phi}^2 - \left[\frac{1}{2}\dot{\phi}^2 - \frac{1}{2}(\nabla\phi)^2 - \frac{1}{2}m^2\phi^2\right]
```
```math
\mathcal{H} = \frac{1}{2}\dot{\phi}^2 + \frac{1}{2}(\nabla\phi)^2 + \frac{1}{2}m^2\phi^2
```
```math
\mathcal{H} = \frac{1}{2}\pi^2 + \frac{1}{2}(\nabla\phi)^2 + \frac{1}{2}m^2\phi^2
```

**Total Hamiltonian:**
```math
H = \int d^3q\, \mathcal{H}
```

### 3.2 Fourier Transforms: n-Dimensional Case

**n-dimensional Fourier transform pair:**

**Forward transform (position → momentum):**
```math
\tilde{f}(p) = \int d^nq\, f(q) e^{-ip \cdot q}
```

**Inverse transform (momentum → position):**
```math
f(q) = \int \frac{d^np}{(2\pi)^n} \tilde{f}(p) e^{ip \cdot q}
```

where:
- $q = (q_1, q_2, \ldots, q_n)$ - position vector
- $p = (p_1, p_2, \ldots, p_n)$ - momentum vector
- $d^nq = dq_1 dq_2 \cdots dq_n$ - volume element
- $d^np = dp_1 dp_2 \cdots dp_n$ - momentum space volume element
- $p \cdot q = p_1q_1 + p_2q_2 + \cdots + p_nq_n$ - dot product

**Note**: Inverse transform has the $(2\pi)^n$ factor!

**For our field theory in 3D space:**

$n = 3$, so:
- $d^3q = dq_1 dq_2 dq_3$ (often written as dx dy dz)
- $d^3p = dp_1 dp_2 dp_3$ (or $dp_x dp_y dp_z$)
- $(2\pi)^3$ normalization factor

**Field in momentum space:**

**Inverse transform:**
```math
\phi(t,q) = \int \frac{d^3p}{(2\pi)^3} \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Forward transform:**
```math
\tilde{\phi}(t,p) = \int d^3q\, \phi(t,q) e^{-ip \cdot q}
```

**Physical meaning**: $\tilde{\phi}(t,p)$ tells you "how much of momentum mode p is present in the field at time t"

**Natural units**: We use $\hbar = 1$, so no $\hbar$ appears in exponents.

### 3.3 Conjugate Momentum in Momentum Space

Starting with:
```math
\pi(t,q) = \dot{\phi}(t,q)
```

Transform to momentum space:
```math
\pi(t,q) = \frac{\partial}{\partial t}\left[\int \frac{d^3p}{(2\pi)^3} \tilde{\phi}(t,p) e^{ip \cdot q}\right]
```

Since $e^{ip \cdot q}$ doesn't depend on t:
```math
\pi(t,q) = \int \frac{d^3p}{(2\pi)^3} \dot{\tilde{\phi}}(t,p) e^{ip \cdot q}
```

where $\dot{\tilde{\phi}}(t,p) = \frac{\partial \tilde{\phi}(t,p)}{\partial t}$

**In momentum space:**
```math
\tilde{\pi}(t,p) = \dot{\tilde{\phi}}(t,p)
```

### 3.4 Computing $\nabla^2\phi(t,q)$ in Momentum Space

Start with:
```math
\phi(t,q) = \int \frac{d^3p}{(2\pi)^3} \tilde{\phi}(t,p) e^{ip \cdot q}
```

where $p \cdot q = p_1q_1 + p_2q_2 + p_3q_3$

**First derivative with respect to** $q_1$:
```math
\frac{\partial\phi}{\partial q_1} = \int \frac{d^3p}{(2\pi)^3} \tilde{\phi}(t,p) \cdot \frac{\partial}{\partial q_1}\left[e^{ip \cdot q}\right]
```

Computing the derivative:
```math
\frac{\partial}{\partial q_1}\left[e^{ip_1q_1 + ip_2q_2 + ip_3q_3}\right] = ip_1 e^{ip \cdot q}
```

So:
```math
\frac{\partial\phi}{\partial q_1} = \int \frac{d^3p}{(2\pi)^3} (ip_1) \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Second derivative:**
```math
\frac{\partial^2\phi}{\partial q_1^2} = \int \frac{d^3p}{(2\pi)^3} (ip_1)^2 \tilde{\phi}(t,p) e^{ip \cdot q}
```

Since $(i)^2 = -1$:
```math
\frac{\partial^2\phi}{\partial q_1^2} = \int \frac{d^3p}{(2\pi)^3} (-p_1^2) \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Similarly for** $q_2$ **and** $q_3$:
```math
\frac{\partial^2\phi}{\partial q_2^2} = \int \frac{d^3p}{(2\pi)^3} (-p_2^2) \tilde{\phi}(t,p) e^{ip \cdot q}
```
```math
\frac{\partial^2\phi}{\partial q_3^2} = \int \frac{d^3p}{(2\pi)^3} (-p_3^2) \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Laplacian** $\nabla^2 = \frac{\partial^2}{\partial q_1^2} + \frac{\partial^2}{\partial q_2^2} + \frac{\partial^2}{\partial q_3^2}$:
```math
\nabla^2\phi = \int \frac{d^3p}{(2\pi)^3} \left[-(p_1^2 + p_2^2 + p_3^2)\right] \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Result:**
```math
\nabla^2\phi(t,q) = \int \frac{d^3p}{(2\pi)^3} (-p^2) \tilde{\phi}(t,p) e^{ip \cdot q}
```

where $p^2 = p_1^2 + p_2^2 + p_3^2 = |p|^2$

**Key rule:** In momentum space, $\nabla^2$ becomes multiplication by $-p^2$

### 3.5 Equation of Motion in Momentum Space

**Starting equation in position space:**
```math
(\partial_t^2 - \nabla^2 - m^2)\phi(t,q) = 0
```

**Step 1**: Write $\phi(t,q)$ using inverse Fourier transform:
```math
\phi(t,q) = \int \frac{d^3p}{(2\pi)^3} \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Step 2**: Compute $\partial_t^2 \phi(t,q)$:
```math
\partial_t \phi(t,q) = \int \frac{d^3p}{(2\pi)^3} \partial_t \tilde{\phi}(t,p) e^{ip \cdot q}
```
```math
\partial_t^2 \phi(t,q) = \int \frac{d^3p}{(2\pi)^3} \partial_t^2 \tilde{\phi}(t,p) e^{ip \cdot q}
```

($e^{ip \cdot q}$ doesn't depend on t)

**Step 3**: From previous section:
```math
\nabla^2\phi(t,q) = \int \frac{d^3p}{(2\pi)^3} (-p^2) \tilde{\phi}(t,p) e^{ip \cdot q}
```

**Step 4**: Substitute into equation of motion:
```math
\int \frac{d^3p}{(2\pi)^3} \partial_t^2 \tilde{\phi}(t,p) e^{ip \cdot q} - \int \frac{d^3p}{(2\pi)^3} (-p^2)\tilde{\phi}(t,p) e^{ip \cdot q} - \int \frac{d^3p}{(2\pi)^3} m^2 \tilde{\phi}(t,p) e^{ip \cdot q} = 0
```

Combine:
```math
\int \frac{d^3p}{(2\pi)^3} \left[\partial_t^2 \tilde{\phi}(t,p) + p^2 \tilde{\phi}(t,p) - m^2 \tilde{\phi}(t,p)\right] e^{ip \cdot q} = 0
```

**Step 5**: This must hold for all q, therefore:
```math
\partial_t^2 \tilde{\phi}(t,p) + p^2 \tilde{\phi}(t,p) - m^2 \tilde{\phi}(t,p) = 0
```

**Rearranging:**
```math
\partial_t^2 \tilde{\phi}(t,p) + (p^2 + m^2) \tilde{\phi}(t,p) = 0
```

**Define the frequency:**
```math
\omega_p^2 = p^2 + m^2
```

**Final form:**
```math
\ddot{\tilde{\phi}}(t,p) + \omega_p^2 \tilde{\phi}(t,p) = 0
```

**This is the harmonic oscillator equation!**

### 3.6 Degrees of Freedom

**Key observation**: The equation
```math
\ddot{\tilde{\phi}}(t,p) + \omega_p^2 \tilde{\phi}(t,p) = 0
```

holds **for each momentum value** $p \in \mathbb{R}^3$

For each fixed p, this is a **harmonic oscillator** with frequency $\omega_p = \sqrt{p^2 + m^2}$

**Degrees of freedom:**
- One harmonic oscillator for each momentum $p$
- Since $p$ is continuous, we have a **continuum of harmonic oscillators**

**This is a generic feature of free QFTs**: The field decomposes into independent harmonic oscillators in momentum space.

### 3.7 Canonical Quantization of the Field

From quantum mechanics, we know how to quantize a harmonic oscillator!

**For each momentum mode** $p$:

The classical oscillator $\tilde{\phi}(t,p)$ becomes an operator that can be written as:
```math
\hat{\tilde{\phi}}(t,p) = \frac{1}{\sqrt{2\omega_p}} \left(\hat{a}_p e^{-i\omega_p t} + \hat{a}_p^\dagger e^{i\omega_p t}\right)
```

where $\hat{a}_p$ and $\hat{a}_p^\dagger$ are **ladder operators** satisfying:
```math
[\hat{a}_p, \hat{a}_{p'}^\dagger] = (2\pi)^3 \delta^{(3)}(p - p')
```
```math
[\hat{a}_p, \hat{a}_{p'}] = [\hat{a}_p^\dagger, \hat{a}_{p'}^\dagger] = 0
```

**Mode expansion in position space:**

Transforming back to position space:
```math
\hat{\phi}(t,q) = \int \frac{d^3p}{(2\pi)^3} \frac{1}{\sqrt{2\omega_p}} \left(\hat{a}_p e^{-i\omega_p t + ip \cdot q} + \hat{a}_p^\dagger e^{i\omega_p t - ip \cdot q}\right)
```

**This is one of the most important equations in QFT!**

**Canonical momentum:**
```math
\hat{\pi}(t,q) = \partial_t\hat{\phi}(t,q) = -i\int \frac{d^3p}{(2\pi)^3} \sqrt{\frac{\omega_p}{2}} \left(\hat{a}_p e^{-i\omega_p t + ip \cdot q} - \hat{a}_p^\dagger e^{i\omega_p t - ip \cdot q}\right)
```

### 3.8 Canonical Commutation Relations

**Two equivalent ways to quantize:**

**Method 1**: Canonical commutation for fields (analogous to $[\hat{q}, \hat{p}] = i$)
```math
[\hat{\phi}(t,q), \hat{\phi}(t,q')] = [\hat{\pi}(t,q), \hat{\pi}(t,q')] = 0
```
```math
[\hat{\phi}(t,q), \hat{\pi}(t,q')] = i\delta^{(3)}(q - q')
```

**Method 2**: Commutation for ladder operators (harmonic oscillators)
```math
[\hat{a}_p, \hat{a}_{p'}^\dagger] = (2\pi)^3 \delta^{(3)}(p - p')
```
```math
[\hat{a}_p, \hat{a}_{p'}] = [\hat{a}_p^\dagger, \hat{a}_{p'}^\dagger] = 0
```

**These two methods are equivalent!** One can verify this using the mode expansions.

### 3.9 The Hilbert Space and Particle Interpretation

**Fock space**: The Hilbert space is generated by acting creation operators on the vacuum:

```math
\mathcal{H} = \bigoplus_{n=0}^{\infty} \mathcal{H}_n
```

where:
- $\mathcal{H}_0 = \{|0\rangle\}$ (vacuum state)
- $\mathcal{H}_n = \text{span}\{\hat{a}_{p_1}^\dagger \cdots \hat{a}_{p_n}^\dagger |0\rangle\}$ (n-particle states)

**Key difference from QM:**
- In QM: creation operators create energy quanta
- In QFT: $\hat{a}_p^\dagger$ creates a **particle** with momentum $p$

**Particle creation and annihilation are intrinsic to the theory!**

In non-relativistic QM, we work in a fixed particle sector $\mathcal{H}_n$. QFT naturally allows moving between sectors.

### 3.10 Summary: Classical Field → Quantum Field

**Quantization procedure for fields:**

1. Start with Lagrangian density $\mathcal{L}(\phi, \partial_\mu\phi)$

2. Find conjugate momentum: $\pi = \frac{\partial\mathcal{L}}{\partial\dot{\phi}}$

3. Build Hamiltonian density: $\mathcal{H} = \pi\dot{\phi} - \mathcal{L}$

4. Transform to momentum space (Fourier transform)

5. Identify degrees of freedom: one harmonic oscillator per momentum mode

6. Quantize each oscillator: $[\hat{a}_p, \hat{a}_{p'}^\dagger] = (2\pi)^3 \delta^{(3)}(p - p')$

7. Build field operator using mode expansion

**The result**: A quantum field theory where particles emerge as excitations of the field!

---

## Key Takeaways

1. **Classical mechanics**: Phase space, Hamilton's equations, Poisson brackets
2. **Quantization**: Replace Poisson brackets with commutators
3. **Stone-von Neumann**: Essentially one way to quantize (up to unitary equivalence)
4. **Fields**: Generalize from point particles to fields (infinite degrees of freedom)
5. **Mode decomposition**: Field = continuum of harmonic oscillators in momentum space
6. **Particles**: Emerge as quanta of field excitations
