# From Lagrangian to Hamiltonian in Classical Field Theory

**Lecture Notes**



## Prerequisites

This set of notes assumes you are familiar with:
- Classical mechanics (Lagrangian formulation)
- Basic calculus of variations
- Electromagnetic theory (Maxwell's equations)
- Partial differential equations

We'll build the Hamiltonian formulation of field theory from the ground up.



## Table of Contents

1. [Review: Classical Mechanics](#1-review-classical-mechanics)
2. [What is a Field?](#2-what-is-a-field)
3. [Lagrangian Density](#3-lagrangian-density)
4. [Conjugate Momentum Density](#4-conjugate-momentum-density)
5. [The Legendre Transform](#5-the-legendre-transform)
6. [Hamiltonian Density](#6-hamiltonian-density)
7. [Hamilton's Equations for Fields](#7-hamiltons-equations-for-fields)
8. [Worked Example: Klein-Gordon Field](#8-worked-example-klein-gordon-field)
9. [Worked Example: Electromagnetic Field](#9-worked-example-electromagnetic-field)
10. [Summary and Physical Interpretation](#10-summary-and-physical-interpretation)



## 1. Review: Classical Mechanics

### 1.1 The Lagrangian Formulation

For a particle with position $q(t)$, the **Lagrangian** is:

$$L(q, \dot{q}, t) = T - V$$

where $T$ is kinetic energy and $V$ is potential energy.

**Example:** A particle of mass $m$ in a potential $V(q)$:

$$L = \frac{1}{2}m\dot{q}^2 - V(q)$$

The **action** is:

$$S = \int_{t_1}^{t_2} L(q, \dot{q}, t) \, dt$$

**Principle of least action:** The actual path taken by the particle makes $S$ stationary:

$$\delta S = 0$$

This leads to the **Euler-Lagrange equation**. To see how, consider a small variation $\delta q(t)$ of the path, keeping the endpoints fixed: $\delta q(t_1) = \delta q(t_2) = 0$.

The variation of the action is:

$$\delta S = \int_{t_1}^{t_2} \left(\frac{\partial L}{\partial q}\delta q + \frac{\partial L}{\partial \dot{q}}\delta \dot{q}\right) dt$$

Using $\delta \dot{q} = \frac{d}{dt}(\delta q)$ and integrating the second term by parts:

$$\delta S = \int_{t_1}^{t_2} \frac{\partial L}{\partial q}\delta q \, dt + \left[\frac{\partial L}{\partial \dot{q}}\delta q\right]_{t_1}^{t_2} - \int_{t_1}^{t_2} \frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}}\right)\delta q \, dt$$

The boundary term vanishes because $\delta q(t_1) = \delta q(t_2) = 0$. For $\delta S = 0$ to hold for arbitrary $\delta q(t)$, we need:

$$\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}}\right) - \frac{\partial L}{\partial q} = 0$$

This is the **Euler-Lagrange equation**, the equation of motion for the system.

### 1.2 The Hamiltonian Formulation

We define the **conjugate momentum**:

$$p = \frac{\partial L}{\partial \dot{q}}$$

For our example: $p = m\dot{q}$

The **Hamiltonian** is obtained via a **Legendre transform**:

$$H(q, p, t) = p\dot{q} - L$$

We solve for $\dot{q}$ in terms of $p$ from $p = \partial L/\partial \dot{q}$, then substitute.

**Example continued:**

$$p = m\dot{q} \implies \dot{q} = \frac{p}{m}$$

$$H = p \cdot \frac{p}{m} - \left(\frac{1}{2}m\left(\frac{p}{m}\right)^2 - V(q)\right)$$

$$H = \frac{p^2}{m} - \frac{p^2}{2m} + V(q) = \frac{p^2}{2m} + V(q) = T + V$$

The Hamiltonian is the total energy!

### 1.3 Hamilton's Equations

From $H(q, p)$, we get:

$$\dot{q} = \frac{\partial H}{\partial p}$$

$$\dot{p} = -\frac{\partial H}{\partial q}$$

These are **Hamilton's canonical equations**.

**Verify for our example:**
- $\frac{\partial H}{\partial p} = \frac{p}{m} = \dot{q}$ ✓
- $\frac{\partial H}{\partial q} = \frac{\partial V}{\partial q} = -\dot{p}$ (Newton's 2nd law) ✓



## 2. What is a Field?

### 2.1 From Particles to Fields

In classical mechanics, we track the position of a particle $q(t)$ as a function of time.

In field theory, we have a quantity defined at every point in space and time:

$$\phi(\mathbf{x}, t) = \phi(x, y, z, t)$$

**Examples:**
- Temperature distribution: $T(\mathbf{x}, t)$
- Electric field: $\mathbf{E}(\mathbf{x}, t)$
- Scalar field (e.g., Higgs field): $\phi(\mathbf{x}, t)$

### 2.2 Infinite Degrees of Freedom

Think of a field as having one "degree of freedom" at each point in space:

- Particle mechanics: finite number of $q_i(t)$
- Field theory: $\phi(\mathbf{x}, t)$ for each $\mathbf{x}$ (infinite!)

This is like taking the limit of a system with infinitely many particles.

### 2.3 Notation

We'll use:
- Spacetime coordinates: $x^\mu = (t, x, y, z)$ or $(x^0, x^1, x^2, x^3)$
- Spatial coordinates: $\mathbf{x} = (x, y, z)$ or $x^i = (x^1, x^2, x^3)$
- Time derivative: $\partial_0 \phi = \frac{\partial \phi}{\partial t} = \dot{\phi}$
- Spatial derivatives: $\partial_i \phi = \frac{\partial \phi}{\partial x^i}$, gradient $\nabla \phi$
- Spacetime derivatives: $\partial_\mu \phi = \frac{\partial \phi}{\partial x^\mu}$



## 3. Lagrangian Density

### 3.1 From Lagrangian to Lagrangian Density

For a particle: $L(q, \dot{q})$

For a field: We need something defined at each point. Define the **Lagrangian density** $\mathcal{L}$:

$$L = \int d^3x \, \mathcal{L}(\phi, \partial_\mu \phi)$$

Here:
- $\mathcal{L}$ is the Lagrangian density (energy per unit volume)
- The integral sums over all space
- $\mathcal{L}$ depends on the field $\phi$ and its derivatives $\partial_\mu \phi$

### 3.2 The Action for Fields

$$S = \int dt \, L = \int dt \int d^3x \, \mathcal{L}$$

$$S = \int d^4x \, \mathcal{L}(\phi, \partial_\mu \phi)$$

where $d^4x = dt \, dx \, dy \, dz$ is the spacetime volume element.

### 3.3 Euler-Lagrange Equations for Fields

From $\delta S = 0$, we get:

$$\frac{\partial \mathcal{L}}{\partial \phi} - \partial_\mu \left(\frac{\partial \mathcal{L}}{\partial(\partial_\mu \phi)}\right) = 0$$

This is the field equation!

**Example: Wave equation**

Let $\mathcal{L} = \frac{1}{2}(\partial_\mu \phi)(\partial^\mu \phi)$

(Using Einstein summation: $\partial_\mu \partial^\mu = \partial_t^2 - \nabla^2$)

Then:
- $\frac{\partial \mathcal{L}}{\partial \phi} = 0$
- $\frac{\partial \mathcal{L}}{\partial(\partial_\mu \phi)} = \partial^\mu \phi$

Euler-Lagrange gives:

$$\partial_\mu \partial^\mu \phi = 0 \implies \left(\frac{\partial^2}{\partial t^2} - \nabla^2\right)\phi = 0$$

This is the wave equation!



## 4. Conjugate Momentum Density

### 4.1 Definition

Just like in particle mechanics where $p = \frac{\partial L}{\partial \dot{q}}$, we define:

$$\pi(\mathbf{x}, t) = \frac{\partial \mathcal{L}}{\partial \dot{\phi}(\mathbf{x}, t)}$$

or more precisely:

$$\pi(\mathbf{x}, t) = \frac{\partial \mathcal{L}}{\partial (\partial_0 \phi)}$$

**Key points:**
- $\pi(\mathbf{x}, t)$ is the **momentum density** conjugate to $\phi(\mathbf{x}, t)$
- It has units of [momentum]/[volume]
- There's one $\pi(\mathbf{x}, t)$ for each point $\mathbf{x}$

### 4.2 Why Only Time Derivatives?

Notice we only take $\partial/\partial \dot{\phi}$, not $\partial/\partial(\nabla \phi)$.

**Reason:** In the Hamiltonian formulation, we:
- Treat time and space differently (we're doing 3+1 decomposition)
- Transform only the time derivatives via Legendre transform
- Spatial derivatives $\nabla \phi$ remain as "parameters"

This breaks Lorentz covariance temporarily, but we recover it later.

### 4.3 Example: Klein-Gordon Field

The Lagrangian density is:

$$\mathcal{L} = \frac{1}{2}[(\partial_0 \phi)^2 - (\nabla \phi)^2 - m^2 \phi^2]$$

$$\mathcal{L} = \frac{1}{2}[\dot{\phi}^2 - (\nabla \phi)^2 - m^2 \phi^2]$$

The conjugate momentum is:

$$\pi = \frac{\partial \mathcal{L}}{\partial \dot{\phi}} = \frac{\partial}{\partial \dot{\phi}}\left[\frac{1}{2}\dot{\phi}^2\right] = \dot{\phi}$$

So for Klein-Gordon: $\pi = \dot{\phi}$

This is simple because $\mathcal{L}$ is quadratic in $\dot{\phi}$.



## 5. The Legendre Transform

### 5.1 Review: Why Legendre Transform?

In classical mechanics:
- **Lagrangian formulation:** Variables are $(q, \dot{q})$
- **Hamiltonian formulation:** Variables are $(q, p)$

The Legendre transform switches from velocity space to momentum space.

**Geometrically:** We're changing coordinates on the tangent bundle.

### 5.2 The Transform for Fields

For each point $\mathbf{x}$, we perform a Legendre transform from $(\phi, \dot{\phi})$ to $(\phi, \pi)$.

The **Hamiltonian density** is:

$$\mathcal{H}(\phi, \pi, \nabla\phi) = \pi \dot{\phi} - \mathcal{L}$$

**Important steps:**

1. Start with $\mathcal{L}(\phi, \dot{\phi}, \nabla\phi)$
2. Define $\pi = \partial \mathcal{L}/\partial \dot{\phi}$
3. Solve for $\dot{\phi} = \dot{\phi}(\phi, \pi, \nabla\phi)$
4. Substitute into $\mathcal{H} = \pi \dot{\phi} - \mathcal{L}$
5. Express everything in terms of $(\phi, \pi, \nabla\phi)$

### 5.3 Total Hamiltonian

The Hamiltonian is:

$$H[\phi, \pi] = \int d^3x \, \mathcal{H}(\phi, \pi, \nabla\phi)$$

This is a **functional** - it takes field configurations $\phi(\mathbf{x})$ and $\pi(\mathbf{x})$ and returns a number (the total energy).



## 6. Hamiltonian Density

### 6.1 Step-by-Step Construction

Let's work through the Klein-Gordon example in detail.

**Given:**

$$\mathcal{L} = \frac{1}{2}[\dot{\phi}^2 - (\nabla \phi)^2 - m^2 \phi^2]$$

**Step 1:** Find $\pi$

$$\pi = \frac{\partial \mathcal{L}}{\partial \dot{\phi}} = \dot{\phi}$$

**Step 2:** Solve for $\dot{\phi}$

$$\dot{\phi} = \pi$$

(Easy in this case!)

**Step 3:** Compute $\mathcal{H} = \pi \dot{\phi} - \mathcal{L}$

$$\mathcal{H} = \pi \cdot \pi - \frac{1}{2}[\pi^2 - (\nabla \phi)^2 - m^2 \phi^2]$$

$$\mathcal{H} = \pi^2 - \frac{1}{2}\pi^2 + \frac{1}{2}(\nabla \phi)^2 + \frac{1}{2}m^2 \phi^2$$

$$\mathcal{H} = \frac{1}{2}[\pi^2 + (\nabla \phi)^2 + m^2 \phi^2]$$

**Step 4:** Total Hamiltonian

$$H = \int d^3x \, \frac{1}{2}[\pi^2 + (\nabla \phi)^2 + m^2 \phi^2]$$

### 6.2 Physical Interpretation

Look at the Hamiltonian density:

$$\mathcal{H} = \frac{1}{2}\pi^2 + \frac{1}{2}(\nabla \phi)^2 + \frac{1}{2}m^2 \phi^2$$

- $\frac{1}{2}\pi^2$: "Kinetic" energy density (time derivative term)
- $\frac{1}{2}(\nabla \phi)^2$: "Gradient" energy (spatial variation)
- $\frac{1}{2}m^2 \phi^2$: "Potential" energy (mass term)

The total energy is this integrated over all space.

### 6.3 Why is This Energy?

In the Lagrangian:
- $\mathcal{L} = T - V$ (kinetic minus potential)

In the Hamiltonian:
- $\mathcal{H} = T + V$ (kinetic plus potential)

This matches our intuition from particle mechanics!



## 7. Hamilton's Equations for Fields

### 7.1 Functional Derivatives

For a functional $F[\phi] = \int d^3x \, f(\phi, \nabla\phi, ...)$, the **functional derivative** is:

$$\frac{\delta F}{\delta \phi(\mathbf{x})} = \frac{\partial f}{\partial \phi} - \nabla \cdot \left(\frac{\partial f}{\partial \nabla\phi}\right)$$

**Intuition:** This measures how $F$ changes when we wiggle $\phi$ at point $\mathbf{x}$.

### 7.2 Hamilton's Equations

From $H[\phi, \pi]$, we get:

$$\dot{\phi}(\mathbf{x}, t) = \frac{\delta H}{\delta \pi(\mathbf{x}, t)}$$

$$\dot{\pi}(\mathbf{x}, t) = -\frac{\delta H}{\delta \phi(\mathbf{x}, t)}$$

These are the **canonical equations of motion** for fields.

### 7.3 Verification for Klein-Gordon

$$H = \int d^3x \, \frac{1}{2}[\pi^2 + (\nabla \phi)^2 + m^2 \phi^2]$$

**First equation:**

$$\frac{\delta H}{\delta \pi} = \pi$$

So $\dot{\phi} = \pi$ ✓

**Second equation:**

$$\frac{\delta H}{\delta \phi} = m^2 \phi - \nabla^2 \phi$$

So $\dot{\pi} = -m^2 \phi + \nabla^2 \phi$

Since $\dot{\pi} = \ddot{\phi}$:

$$\ddot{\phi} = \nabla^2 \phi - m^2 \phi$$

$$\left(\frac{\partial^2}{\partial t^2} - \nabla^2 + m^2\right)\phi = 0$$

This is the **Klein-Gordon equation**! ✓



## 8. Worked Example: Klein-Gordon Field

Let's work through this completely from scratch.

### 8.1 Setup

The **Klein-Gordon equation** describes a massive scalar field:

$$\left(\partial_\mu \partial^\mu + m^2\right)\phi = 0$$

In 3+1 notation:

$$\frac{\partial^2 \phi}{\partial t^2} - \nabla^2 \phi + m^2 \phi = 0$$

### 8.2 Lagrangian Density

$$\mathcal{L} = \frac{1}{2}(\partial_\mu \phi)(\partial^\mu \phi) - \frac{1}{2}m^2 \phi^2$$

Expanding:

$$\mathcal{L} = \frac{1}{2}\left[(\partial_0 \phi)^2 - (\partial_1 \phi)^2 - (\partial_2 \phi)^2 - (\partial_3 \phi)^2\right] - \frac{1}{2}m^2 \phi^2$$

$$\mathcal{L} = \frac{1}{2}\left[\dot{\phi}^2 - |\nabla \phi|^2\right] - \frac{1}{2}m^2 \phi^2$$

### 8.3 Verify Euler-Lagrange

$$\frac{\partial \mathcal{L}}{\partial \phi} = -m^2 \phi$$

$$\frac{\partial \mathcal{L}}{\partial(\partial_\mu \phi)} = \partial^\mu \phi$$

$$\partial_\mu \left(\frac{\partial \mathcal{L}}{\partial(\partial_\mu \phi)}\right) = \partial_\mu \partial^\mu \phi = \ddot{\phi} - \nabla^2 \phi$$

Euler-Lagrange:

$$-m^2 \phi - (\ddot{\phi} - \nabla^2 \phi) = 0$$

$$\ddot{\phi} - \nabla^2 \phi + m^2 \phi = 0$$

### 8.4 Conjugate Momentum

$$\pi = \frac{\partial \mathcal{L}}{\partial \dot{\phi}} = \dot{\phi}$$

### 8.5 Hamiltonian Density

$$\mathcal{H} = \pi \dot{\phi} - \mathcal{L}$$

$$= \dot{\phi} \cdot \dot{\phi} - \frac{1}{2}[\dot{\phi}^2 - (\nabla \phi)^2 - m^2 \phi^2]$$

$$= \dot{\phi}^2 - \frac{1}{2}\dot{\phi}^2 + \frac{1}{2}(\nabla \phi)^2 + \frac{1}{2}m^2 \phi^2$$

$$\boxed{\mathcal{H} = \frac{1}{2}\pi^2 + \frac{1}{2}(\nabla \phi)^2 + \frac{1}{2}m^2 \phi^2}$$

### 8.6 Total Hamiltonian

$$\boxed{H = \int d^3x \, \frac{1}{2}[\pi^2 + (\nabla \phi)^2 + m^2 \phi^2]}$$

This is the **total energy** of the Klein-Gordon field.

### 8.7 Hamilton's Equations

$$\dot{\phi} = \frac{\delta H}{\delta \pi} = \pi$$

$$\dot{\pi} = -\frac{\delta H}{\delta \phi} = -\frac{\partial \mathcal{H}}{\partial \phi} + \nabla \cdot \frac{\partial \mathcal{H}}{\partial \nabla \phi}$$

$$= -m^2 \phi + \nabla^2 \phi$$

From $\dot{\phi} = \pi$:

$$\ddot{\phi} = \dot{\pi} = \nabla^2 \phi - m^2 \phi$$

$$\boxed{\ddot{\phi} - \nabla^2 \phi + m^2 \phi = 0}$$

Klein-Gordon equation recovered! ✓



## 9. Worked Example: Electromagnetic Field

This is more complex because electromagnetism has **gauge freedom**.

### 9.1 Setup: Maxwell's Equations

In vacuum:

$$\nabla \cdot \mathbf{E} = 0, \quad \nabla \times \mathbf{E} + \frac{\partial \mathbf{B}}{\partial t} = 0$$

$$\nabla \cdot \mathbf{B} = 0, \quad \nabla \times \mathbf{B} - \frac{\partial \mathbf{E}}{\partial t} = 0$$

(Setting $c = 1$)

### 9.2 Vector Potential

Introduce the **vector potential** $A^\mu = (\phi_{\text{elec}}, \mathbf{A})$:

$$\mathbf{E} = -\nabla \phi_{\text{elec}} - \frac{\partial \mathbf{A}}{\partial t}$$

$$\mathbf{B} = \nabla \times \mathbf{A}$$

### 9.3 Field Strength Tensor

$$F^{\mu\nu} = \partial^\mu A^\nu - \partial^\nu A^\mu$$

Components:
- $F^{0i} = E^i$ (electric field)
- $F^{ij} = \epsilon^{ijk}B_k$ (magnetic field)

### 9.4 Lagrangian Density

$$\mathcal{L} = -\frac{1}{4}F_{\mu\nu}F^{\mu\nu}$$

$$= -\frac{1}{4}(\partial_\mu A_\nu - \partial_\nu A_\mu)(\partial^\mu A^\nu - \partial^\nu A^\mu)$$

After some algebra:

$$\mathcal{L} = \frac{1}{2}(\mathbf{E}^2 - \mathbf{B}^2)$$

### 9.5 Conjugate Momenta

Treat $A_\mu = (\phi_{\text{elec}}, \mathbf{A})$ as fields.

$$\pi^0 = \frac{\partial \mathcal{L}}{\partial \dot{\phi}_{\text{elec}}} = ?$$

**Problem:** $\mathcal{L}$ doesn't depend on $\dot{\phi}_{\text{elec}}$!

So: $\pi^0 = 0$ (This is a **constraint**)

$$\pi^i = \frac{\partial \mathcal{L}}{\partial \dot{A}_i} = -E^i$$

### 9.6 Hamiltonian Density

$$\mathcal{H} = \pi^i \dot{A}_i - \mathcal{L}$$

$$= -E^i \dot{A}_i - \frac{1}{2}(E^2 - B^2)$$

Using $\mathbf{E} = -\nabla \phi_{\text{elec}} - \dot{\mathbf{A}}$:

$$\dot{A}_i = -E_i - \partial_i \phi_{\text{elec}}$$

After substitution:

$$\mathcal{H} = \frac{1}{2}(E^2 + B^2) + E^i \partial_i \phi_{\text{elec}}$$

The last term involves the constraint $\pi^0 = 0$.

### 9.7 Constrained System

Electromagnetism is a **constrained Hamiltonian system**:

- Not all $(A_\mu, \pi^\mu)$ are independent
- Gauge freedom: $A_\mu \to A_\mu + \partial_\mu \lambda$
- Need **Dirac's procedure** for constrained systems

This is beyond our scope, but shows field theory can have subtleties!

### 9.8 Physical Interpretation

In **Coulomb gauge** ($\nabla \cdot \mathbf{A} = 0$):

$$H = \int d^3x \, \frac{1}{2}(E^2 + B^2)$$

This is the **total electromagnetic energy**, as expected!



## 10. Summary and Physical Interpretation

### 10.1 The Recipe

To go from Lagrangian to Hamiltonian for a field $\phi$:

1. **Start with Lagrangian density:** $\mathcal{L}(\phi, \dot{\phi}, \nabla\phi)$

2. **Define conjugate momentum:** $\pi = \frac{\partial \mathcal{L}}{\partial \dot{\phi}}$

3. **Legendre transform:** $\mathcal{H} = \pi \dot{\phi} - \mathcal{L}$

4. **Solve for $\dot{\phi}$:** Express $\dot{\phi} = \dot{\phi}(\phi, \pi, \nabla\phi)$

5. **Substitute:** Get $\mathcal{H}(\phi, \pi, \nabla\phi)$

6. **Integrate:** $H = \int d^3x \, \mathcal{H}$

7. **Hamilton's equations:** $\dot{\phi} = \delta H/\delta \pi$, $\dot{\pi} = -\delta H/\delta \phi$

### 10.2 Why Do We Care?

**Advantages of Hamiltonian formulation:**

1. **Phase space structure:** $(\phi, \pi)$ form canonical coordinates

2. **Conservation laws:** Energy is manifestly $H$

3. **Quantum field theory:** Canonical quantization uses $[\hat{\phi}, \hat{\pi}] = i\hbar$

4. **Numerical methods:** Symplectic integrators preserve $H$ better

5. **Geometric insight:** Phase space has symplectic structure

### 10.3 Physical Meaning

For Klein-Gordon:

$$H = \int d^3x \, \underbrace{\frac{1}{2}\pi^2}_{\text{kinetic}} + \underbrace{\frac{1}{2}(\nabla \phi)^2}_{\text{gradient}} + \underbrace{\frac{1}{2}m^2\phi^2}_{\text{potential}}$$

- **Kinetic term:** Energy in time variation of field
- **Gradient term:** Energy cost of spatial inhomogeneity
- **Mass term:** Energy of field excitations

Each point in space contributes to total energy!

### 10.4 Connection to Quantum Theory

In quantum field theory:
- Fields become **operators**: $\phi \to \hat{\phi}$
- Canonical commutation: $[\hat{\phi}(\mathbf{x}), \hat{\pi}(\mathbf{y})] = i\hbar \delta^3(\mathbf{x} - \mathbf{y})$
- Hamiltonian generates time evolution: $\frac{d\hat{\phi}}{dt} = \frac{i}{\hbar}[\hat{H}, \hat{\phi}]$

The Hamiltonian formulation is the starting point!
