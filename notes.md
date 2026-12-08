# Physics Notes: Classical Mechanics

## Table of Contents

- [Physics Notes: Classical Mechanics](#physics-notes-classical-mechanics)
  - [Table of Contents](#table-of-contents)
  - [Kinematic Motion](#kinematic-motion)
    - [One-Dimensional Motion](#one-dimensional-motion)
    - [Fundamental Relations](#fundamental-relations)
    - [Constant Acceleration](#constant-acceleration)
    - [Acceleration as a Function of Velocity](#acceleration-as-a-function-of-velocity)
    - [Acceleration as a Function of Position](#acceleration-as-a-function-of-position)
    - [Two-Dimensional Motion](#two-dimensional-motion)
    - [Projectile Motion](#projectile-motion)
      - [Trajectory Results](#trajectory-results)
  - [Foundational Concepts \& Newton's Three Laws](#foundational-concepts--newtons-three-laws)
  - [Free-Body Force Diagrams](#free-body-force-diagrams)
    - [System Definition](#system-definition)
    - [Free-Body Diagram Representation](#free-body-diagram-representation)
    - [Force Component Resolution](#force-component-resolution)
    - [Internal vs. External Forces](#internal-vs-external-forces)
    - [Physical Modeling](#physical-modeling)
  - [Fundamental Force Laws](#fundamental-force-laws)
  - [Constraint Forces \& Friction](#constraint-forces--friction)
  - [Tension \& Continuous Systems](#tension--continuous-systems)
  - [Fluid Drag \& Terminal Velocity](#fluid-drag--terminal-velocity)
  - [Uniform Circular Motion](#uniform-circular-motion)
    - [Core Formulas](#core-formulas)
    - [Vector Form](#vector-form)
    - [Key Properties](#key-properties)
    - [Lagrangian Form](#lagrangian-form)
  - [Rotational Mechanics](#rotational-mechanics)
    - [Rotational Kinematics](#rotational-kinematics)
    - [Moment of Inertia](#moment-of-inertia)
      - [Common Moments of Inertia (about center of mass or specified axis)](#common-moments-of-inertia-about-center-of-mass-or-specified-axis)
    - [Parallel Axis Theorem](#parallel-axis-theorem)
      - [Examples](#examples)
    - [Vector Cross Product](#vector-cross-product)
    - [Angular Momentum](#angular-momentum)
      - [Single Particle](#single-particle)
      - [Systems of Particles](#systems-of-particles)
        - [Origin Independence in the Center-of-Mass Frame](#origin-independence-in-the-center-of-mass-frame)
    - [Torque](#torque)
    - [Rotational Dynamics](#rotational-dynamics)
    - [Conservation of Angular Momentum](#conservation-of-angular-momentum)
    - [Rotational Work, Energy, and Power](#rotational-work-energy-and-power)
  - [See Also](#see-also)
  - [References](#references)

---

**Additional Resources:**

- **[dimensionless.md](dimensionless.md)** — Dimensionless variables in kinematics and the physics-first approach to scaling
- **[color-schemes.md](color-schemes.md)** — Visualization conventions and diagramming color palettes for classical mechanics
- **[calculus-reference.md](calculus-reference.md)** — Arc length, parametric curves, and related calculus topics

---

## Kinematic Motion

Kinematics describes motion relative to a chosen coordinate system or reference frame.

### One-Dimensional Motion

For motion along the $x$-axis, let $\Delta t = t_2-t_1$ and $\Delta x = x(t_2)-x(t_1)$:

| Concept | Formula |
| --- | --- |
| Position vector | $\displaystyle \vec{r}(t) = x(t)\hat{i}$ |
| Displacement | $\displaystyle \Delta\vec{r} = \vec{r}(t_2)-\vec{r}(t_1) = \Delta x\,\hat{i}$ |
| Average velocity | $\displaystyle v_{ave} = \frac{\Delta x}{\Delta t}, \quad \vec{v}_{ave} = v_{ave}\hat{i}$ |
| Instantaneous velocity | $\displaystyle v(t) = \lim_{\Delta t\to 0}\frac{\Delta x}{\Delta t} = \frac{dx}{dt}, \quad \vec{v}(t) = v(t)\hat{i}$ |
| Average acceleration | $\displaystyle a_{ave} = \frac{\Delta v}{\Delta t}, \quad \vec{a}_{ave} = a_{ave}\hat{i}$ |
| Instantaneous acceleration | $\displaystyle a(t) = \lim_{\Delta t\to 0}\frac{\Delta v}{\Delta t} = \frac{dv}{dt} = \frac{d^2x}{dt^2}, \quad \vec{a}(t) = a(t)\hat{i}$ |

### Fundamental Relations

$$
\boxed{
    \begin{aligned}
        \frac{d v}{d t} &= a(t) \\
        v_f - v_i &= \int^{t_1}_{t_0} a \, dt
    \end{aligned}
}
$$

For time-dependent velocity, the corresponding change in position is:

$$
x(t)-x(t_i) = \int_{t_i}^{t} v(t')\,dt'
$$

The signed area under an acceleration–time graph gives the change in velocity; the signed area under a velocity–time graph gives the displacement.

### Constant Acceleration

For constant $a$, with $x(0)=x_0$ and $v(0)=v_0$:

| Concept | Formula |
| --- | --- |
| Velocity | $\displaystyle v(t) = v_0 + at$ |
| Average velocity | $\displaystyle v_{ave} = \frac{v_0+v(t)}{2} = v_0 + \frac{1}{2}at$ |
| Displacement and position | $\displaystyle \Delta x = v_0t + \frac{1}{2}at^2, \quad x(t) = x_0 + \Delta x$ |

### Acceleration as a Function of Velocity

$$
\boxed{
    \begin{aligned}
        a(v) &= \frac{d v}{d t} \\
        a(v) &= \frac{d v}{d x} \frac{d x}{d t} \\
        a(v) &= v \frac{d v}{d x} \\
        dx &= \frac{v \, dv}{a(v)} \\
        \int_{x_0}^{x_1} dx &= \int_{v_0}^{v_1} \frac{v \, dv}{a(v)} \quad \Rightarrow \quad
        x_f - x_i = \int_{v_i}^{v_f} \frac{v \, dv}{a(v)}
    \end{aligned}
}
$$

### Acceleration as a Function of Position

$$
\boxed{
    \begin{aligned}
        a(x) &= \frac{d v}{d t} \\
        a(x) &= \frac{d v}{d x} \frac{d x}{d t} \\
        a(x) &= v \frac{d v}{d x} \\
        a(x) \, dx &= v \, dv \\
        \int_{x_i}^{x_f} a(x) \, dx &= \int_{v_i}^{v_f} v \, dv \quad \Rightarrow \quad
        v_f^2 - v_i^2 = 2 \int_{x_0}^{x_1} a(x) \, dx
    \end{aligned}
}
$$

### Two-Dimensional Motion

In Cartesian coordinates, motion is resolved into independent components:

| Concept | Formula |
| --- | --- |
| Position | $\displaystyle \vec{r}(t) = x(t)\hat{i} + y(t)\hat{j}$ |
| Velocity | $\displaystyle \vec{v}(t) = \frac{dx}{dt}\hat{i} + \frac{dy}{dt}\hat{j} = v_x(t)\hat{i} + v_y(t)\hat{j}$ |
| Acceleration | $\displaystyle \vec{a}(t) = \frac{dv_x}{dt}\hat{i} + \frac{dv_y}{dt}\hat{j} = a_x(t)\hat{i} + a_y(t)\hat{j}$ |

### Projectile Motion

For a launch at $t=0$, assume no air resistance and constant downward acceleration $g \approx 9.8\text{ m}\cdot\text{s}^{-2}$, with $y$ positive upward.

| Concept | Formula |
| --- | --- |
| Initial velocity components | $\displaystyle v_{x,0} = v_0\cos\theta_0, \quad v_{y,0} = v_0\sin\theta_0$ |
| Initial speed and direction | $\displaystyle v_0 = \sqrt{v_{x,0}^2+v_{y,0}^2}, \quad \theta_0 = \operatorname{atan2}(v_{y,0},v_{x,0})$ for $v_0>0$ |
| Acceleration | $\displaystyle a_x = 0, \quad a_y = -g, \quad \vec{a}(t) = -g\hat{j}$ |
| Velocity components | $\displaystyle v_x(t) = v_{x,0}, \quad v_y(t) = v_{y,0}-gt$ |
| Position components | $\displaystyle x(t) = x_0+v_{x,0}t, \quad y(t) = y_0+v_{y,0}t-\frac{1}{2}gt^2$ |
| Velocity vector | $\displaystyle \vec{v}(t) = v_{x,0}\hat{i}+(v_{y,0}-gt)\hat{j}$ |
| Position vector | $\displaystyle \vec{r}(t) = (x_0+v_{x,0}t)\hat{i}+\left(y_0+v_{y,0}t-\frac{1}{2}gt^2\right)\hat{j}$ |

#### Trajectory Results

The first two results apply to an initially upward launch that reaches its apex before impact, where $v_y(t_{\text{top}})=0$. In the height formula, $d=y_0$ is the launch height above ground.

| Concept | Formula |
| --- | --- |
| Time to maximum height | $\displaystyle t_{\text{top}} = \frac{v_0\sin\theta_0}{g}$ |
| Maximum height | $\displaystyle y_{\text{max}} = d+\frac{v_0^2\sin^2\theta_0}{2g}$ |
| Trajectory, $v_{x,0}\ne 0$ | $\displaystyle y(x) = y_0+\frac{v_{y,0}}{v_{x,0}}(x-x_0)-\frac{g}{2v_{x,0}^2}(x-x_0)^2$ |
| Trajectory from the origin | $\displaystyle y(x) = \frac{v_{y,0}}{v_{x,0}}x-\frac{g}{2v_{x,0}^2}x^2$ |
| Velocity direction | $\displaystyle \theta(t) = \operatorname{atan2}(v_y(t),v_x(t))$, provided the velocity is nonzero |

When $v_x\ne 0$, the slope is $\displaystyle \frac{dy}{dx}=\frac{v_y}{v_x}$; the signs of both components determine the velocity direction's quadrant.

---

## Foundational Concepts & Newton's Three Laws

- **Force and Inertial Mass**:
  - **Inertial Mass Calibration**: Mass ($m$) measures quantity of matter and is calibrated relative to a standard mass ($m_s$) using inverse acceleration ratios:
    $$m = m_s \left(\frac{a_s}{a}\right)$$
  - **Force Vector Definition**: Force is a vector defined by $\vec{F} \equiv m \vec{a}$. Multiple applied forces combine as vectors:
    $$\vec{F}_T = \sum \vec{F}_i$$

- **Newton's First Law (Principle of Inertia)**:
  - Every body continues in its state of rest, or of uniform motion in a right line, unless compelled to change that state by forces impressed upon it. If velocity is constant, the net force acting on the body is zero:
    $$\sum \vec{F} = 0 \iff \vec{v} = \text{constant}$$

- **Newton's Second Law & Momentum**:
  - **Momentum ($\vec{p}$)**: Vector quantity defined by velocity and mass conjointly:
    $$\vec{p} = m \vec{v}$$
  - **Impulse ($\vec{I}$)**: An applied force acting over a time interval $\Delta t$ causes a change in momentum:
    $$\vec{I} = \vec{F} \Delta t = \Delta \vec{p}$$
  - **Equation of Motion**: Force is defined as the time derivative of momentum, reducing for constant mass to mass times acceleration:
    $$\vec{F} = \frac{d\vec{p}}{dt} = m \frac{d\vec{v}}{dt} = m \vec{a}$$

- **Newton's Third Law (Action-Reaction Pairs)**:
  - To every action there is always opposed an equal reaction. The interaction forces between two bodies are equal in magnitude and opposite in direction:
    $$\vec{F}_{1,2} = -\vec{F}_{2,1}$$

---

## Free-Body Force Diagrams

### System Definition

A **system** is a specifically defined collection of objects of interest. It can consist of a single isolated object or multiple objects. Because force is a vector, the total force acting on the system is:

$$\vec{F}_{\text{total}} = \vec{F}_1 + \vec{F}_2 + \cdots$$

### Free-Body Diagram Representation

A **free-body force diagram** is a representation of the sum of all forces acting on a single system. The diagram:

- Denotes the system by a large circular dot (point), representing the center of mass
- Represents each force as an arrow emanating from the point
- Shows the direction and relative magnitude of each force
- Can be used with a Cartesian coordinate system to resolve forces into components

**Common forces appearing on free-body diagrams:**

- Contact forces
- Tension
- Gravitational force
- Friction (static or kinetic)
- Pressure forces
- Spring forces
- Electric and magnetic forces

### Force Component Resolution

In Cartesian coordinates, the total force can be decomposed into component vectors:

$$\vec{F} = F_x \hat{i} + F_y \hat{j} + F_z \hat{k}$$

Each component is the vector sum of the individual component vectors from each contributing force:

$$F_x = F_{1,x} + F_{2,x} + \cdots$$
$$F_y = F_{1,y} + F_{2,y} + \cdots$$
$$F_z = F_{1,z} + F_{2,z} + \cdots$$

### Internal vs. External Forces

| Force Type | Definition | Appears in FBD? |
| --- | --- | --- |
| **External Forces** | Forces acting on the system from outside the environment | Yes ✓ |
| **Internal Forces** | Forces between objects within the system itself | No ✗ |

**Key principle:** By Newton's Third Law, internal forces occur in equal and opposite pairs within a system, so they cancel out when analyzing the system as a whole. Only external forces affect the net motion of the system.

**Example:** For a system of (Book + Table):

- *External:* Gravity, applied push, air resistance
- *Internal:* Normal force between book and table (action-reaction pair cancels)

### Physical Modeling

Developing an accurate physical model requires deciding which forces to include:

- **Start simple** — Include only the dominant forces; exclude small-order effects
- **Validate predictions** — Check if the simple model matches observations
- **Refine incrementally** — Add complications once satisfied with the basic model

**Example consideration:** Air resistance is often neglected initially because the mathematics is complex, but can substantially change motion. Friction between surfaces, however, has a simple mathematical form and is often included without making the model intractable.

---

## Fundamental Force Laws

- **Hooke's Law (Spring Restoring Force)**:
  - Ideal springs produce a restoring force linearly proportional to compression or extension distance $x$:
    $$F_x = -k x$$
  - Accounting for spring pre-tensions ($F_0, F_1$):
    $$F_x = \begin{cases} -F_0 - kx & (x > 0) \\ +F_1 - kx & (x < 0) \end{cases}$$

- **Newton's Universal Law of Gravitation**:
  - Attractive force between two point-like masses $m_1$ and $m_2$ separated by distance $r_{1,2}$:
    $$\vec{F}_G = -G \frac{m_1 m_2}{r_{1,2}^2} \hat{r}_{1,2} \quad (G = 6.67 \times 10^{-11} \text{ N}\cdot\text{m}^2/\text{kg}^2)$$
  - Gravitational force near Earth's surface reduces to:
    $$\vec{F}_g = m \vec{g}$$

- **Coulomb's Law (Electric Force)**:
  - Electrostatic force between point charges $q_1$ and $q_2$ separated by distance $r_{1,2}$:
    $$\vec{F}_E = k_e \frac{q_1 q_2}{r_{1,2}^2} \hat{r}_{1,2} \quad (k_e = 8.9875 \times 10^9 \text{ N}\cdot\text{m}^2/\text{C}^2)$$

---

## Constraint Forces & Friction

- **Contact Force Decomposition**:
  - The contact force $\vec{C}$ decomposes into a normal component $\vec{N}$ perpendicular to the surface and a tangential friction force $\vec{f}$ parallel to the surface:
    $$\vec{C} = \vec{N} + \vec{f}$$

- **Dry Friction**:
  - **Kinetic Friction ($f_k$)**: Resists relative motion between sliding surfaces; independent of contact surface area and sliding speed:
    $$f_k = \mu_k N$$
  - **Static Friction ($f_s$)**: Prevents relative motion up to a maximum threshold:
    $$0 \le f_s \le (f_s)_{\max} = \mu_s N \quad (\mu_s > \mu_k)$$

---

## Tension & Continuous Systems

- **Tension in Ropes**:
  - **Massless Rope**: Transmits tension uniformly throughout ($T = F_{\text{applied}}$).
  - **Massive Rope Accelerating a Block**: Tension varies along distance $x$ from the block:
    $$T(x) = \mu_k m_1 g + \left(m_1 + \frac{m_2}{d} x\right) a$$
  - **Suspended Massive Rope under Gravity**: Modeled via differential element formulation $\frac{dT}{dy} = -\left(\frac{M}{L}\right) g$, resulting in:
    $$T(y) = M g \left(1 - \frac{y}{L}\right)$$
  - **Capstan Equation (Rope Wrapped Around Drum)**: Prevents slipping under tension load $T_A$ holding force $T_B$:
    $$\frac{dT}{d\theta} = -\mu_s T \implies T_B = T_A e^{-\mu_s \theta_{BA}}$$

---

## Fluid Drag & Terminal Velocity

- **Low Speed Viscous Drag (Stokes' Law)**:
  - Viscous drag on a sphere of radius $R$ in a fluid of viscosity $\eta$:
    $$F_{\text{drag}} = 6 \pi \eta R v$$
  - Falling velocity from rest:
    $$v(t) = \frac{m g}{6 \pi \eta R} \left(1 - e^{-(6\pi\eta R / m)t}\right)$$
  - Terminal velocity $v_\infty$:
    $$v_\infty = \frac{m g}{6 \pi \eta R} = \frac{2 \rho_m R^2 g}{9 \eta}$$

- **High Speed Quadratic Drag**:
  - Air drag at high velocities with drag coefficient $C_D$, area $A$, and air density $\rho$:
    $$F_{\text{drag}} = \frac{1}{2} C_D A \rho v^2$$
  - Velocity under drag deceleration alone ($\beta = \frac{1}{2} C_D A \rho$):
    $$v(t) = \frac{v_0}{1 + v_0 \beta t / m}$$
  - Terminal velocity in free fall under quadratic drag:
    $$v_\infty = \sqrt{\frac{2 m g}{C_D A \rho}}$$
  - Free fall velocity over time under quadratic drag:
    $$v(t) = v_\infty \tanh\left(\frac{v_\infty \beta}{m} t\right)$$

----

## Uniform Circular Motion

### Core Formulas

| Quantity | Symbol | Formula | Units |
| --- | --- | --- | --- |
| Period | $T$ | $\displaystyle T = \frac{2\pi r}{v} = \frac{2\pi}{\omega} = \frac{1}{f}$ | s |
| Frequency | $f$ | $\displaystyle f = \frac{1}{T} = \frac{\omega}{2\pi}$ | Hz |
| Angular velocity | $\omega$ | $\displaystyle \omega = \frac{d\theta}{dt} = \frac{2\pi}{T} = 2\pi f = \frac{v}{r}$ | rad/s |
| Angular position | $\theta$ | $\displaystyle \theta(t) = \theta_0 + \omega t$ | rad |
| Arc length | $s$ | $\displaystyle s = r\theta$ | m |
| Tangential speed | $v$ | $\displaystyle v = \omega r = \frac{2\pi r}{T}$ | m/s |
| Centripetal acceleration | $a_c$ | $\displaystyle a_c = \frac{v^2}{r} = \omega^2 r = v\omega$ | m/s² |
| Centripetal force | $F_c$ | $\displaystyle F_c = \frac{m v^2}{r} = m\omega^2 r$ | N |

### Vector Form

| Quantity | Formula |
| --- | --- |
| Position | $\displaystyle \vec{r}(t) = r\left[\cos(\omega t + \theta_0)\,\hat{i} + \sin(\omega t + \theta_0)\,\hat{j}\right]$ |
| Velocity | $\displaystyle \vec{v}(t) = r\omega\left[-\sin(\omega t + \theta_0)\,\hat{i} + \cos(\omega t + \theta_0)\,\hat{j}\right] = \vec{\omega}\times\vec{r}$ |
| Acceleration | $\displaystyle \vec{a}(t) = -r\omega^2\left[\cos(\omega t + \theta_0)\,\hat{i} + \sin(\omega t + \theta_0)\,\hat{j}\right] = -\omega^2\vec{r}$ |

### Key Properties

- $\displaystyle \vec{v}$ is tangent to the circle; $\displaystyle \vec{a}$ points toward the center, so $\displaystyle \vec{v} \cdot \vec{a} = 0$
- Speed is constant, but velocity direction changes continuously → non-zero acceleration
- Centripetal force is the *net* inward force (tension, gravity, friction, etc.), not a separate force

### Lagrangian Form

For motion on a circle of constant radius $R$:

| Quantity | Formula |
| --- | --- |
| Lagrangian | $\displaystyle L = \tfrac{1}{2} m R^2 \dot{\theta}^2 - V(\theta)$ |
| Equation of motion | $\displaystyle mR^2\ddot{\theta} = \tau \quad \text{or} \quad \ddot{\theta} = \frac{\tau}{mR^2}$ |

----

## Rotational Mechanics

### Rotational Kinematics

| Concept | Formula |
| --- | --- |
| Angular Velocity Vector | $\displaystyle \vec{\omega} = \frac{d\theta}{dt} \hat{k} = \omega_z \hat{k}$ |
| Angular Acceleration Vector | $\displaystyle \vec{\alpha} = \frac{d^2\theta}{dt^2} \hat{k} = \alpha_z \hat{k}$ |
| Tangential Velocity | $\displaystyle v_{\theta} = r \omega_z$ |
| Tangential Acceleration | $\displaystyle a_{\theta} = r \alpha_z$ |
| Centripetal Acceleration | $\displaystyle a_{r} = -r \omega_z^2$ |

### Moment of Inertia

| Concept | Formula |
| --- | --- |
| Definition (continuous, about an axis through $S$) | $\displaystyle I_S = \int_{\text{body}} r_{\text{dm}}^2 \, dm$, where $r_{\text{dm}}$ is the perpendicular distance to the axis |
| Definition (discrete) | $\displaystyle I = \sum_i m_i r_i^2$ |
| Rotational Kinetic Energy | $\displaystyle K_{\text{rot}} = \frac{1}{2} I \omega^2$ |

#### Common Moments of Inertia (about center of mass or specified axis)

| Object | Axis | Moment of Inertia |
| --- | --- | --- |
| Point mass | Distance $r$ from axis | $\displaystyle I = Mr^2$ |
| Thin hoop or ring | Through center, perpendicular to plane | $\displaystyle I = MR^2$ |
| Solid disc or cylinder | Through center, perpendicular to plane / longitudinal | $\displaystyle I = \frac{1}{2}MR^2$ |
| Hollow cylinder (thin-walled) | Longitudinal axis | $\displaystyle I = MR^2$ |
| Solid sphere | Through center | $\displaystyle I = \frac{2}{5}MR^2$ |
| Thin spherical shell | Through center | $\displaystyle I = \frac{2}{3}MR^2$ |
| Thin rod | Through center, perpendicular to rod | $\displaystyle I = \frac{1}{12}ML^2$ |
| Thin rod | Through one end, perpendicular to rod | $\displaystyle I = \frac{1}{3}ML^2$ |
| Rectangular plate | Through center, perpendicular to plate | $\displaystyle I = \frac{1}{12}M(a^2+b^2)$ |
| Annular disc (ring with inner/outer radius) | Through center, perpendicular to plane | $\displaystyle I = \frac{1}{2}M(R_o^2+R_i^2)$ |

### Parallel Axis Theorem

If $I_{\text{cm}}$ is the moment of inertia about an axis through the center of mass, then the moment of inertia about a parallel axis at distance $d$ away is:

$$
\boxed{
I = I_{\text{cm}} + Md^2
}
$$

#### Examples

| Object | Calculation | Result |
| --- | --- | --- |
| Thin rod (about one end) | $\displaystyle I = \frac{1}{12}ML^2 + M\left(\frac{L}{2}\right)^2$ | $\displaystyle I = \frac{1}{3}ML^2$ |
| Disc (about rim, perpendicular axis) | $\displaystyle I = \frac{1}{2}MR^2 + MR^2$ | $\displaystyle I = \frac{3}{2}MR^2$ |

### Vector Cross Product

| Concept | Formula |
| --- | --- |
| Magnitude | $\displaystyle \vert\vec{A} \times \vec{B}\vert = \vert\vec{A}\vert \vert\vec{B}\vert \sin\theta$ |
| Cartesian components | $\displaystyle \vec{A} \times \vec{B} = (A_y B_z - A_z B_y)\hat{i} + (A_z B_x - A_x B_z)\hat{j} + (A_x B_y - A_y B_x)\hat{k}$ |
| Cylindrical basis | $\displaystyle \hat{r} \times \hat{\theta} = \hat{k}, \quad \hat{\theta} \times \hat{k} = \hat{r}, \quad \hat{k} \times \hat{r} = \hat{\theta}$ |

### Angular Momentum

#### Single Particle

For a particle with momentum $\vec{p}=m\vec{v}$, angular momentum about a fixed point $S$ uses the position vector $\vec{r}_S$ from $S$ to the particle:

| Concept | Formula or description |
| --- | --- |
| Angular momentum | $\displaystyle \vec{L}_S = \vec{r}_S \times \vec{p}$ |
| Magnitude | $\displaystyle L_S = r_S p \sin\theta = r_{S,\perp}p = r_S p_{\perp}$, where $\theta\in[0,\pi]$ is the angle between $\vec{r}_S$ and $\vec{p}$ |
| Moment arm | $\displaystyle r_{S,\perp} = r_S\sin\theta$ |
| Perpendicular momentum | $\displaystyle p_{\perp} = p\sin\theta$, the component of momentum perpendicular to $\vec{r}_S$ |
| Direction (right-hand rule) | Curl your fingers from $\vec{r}_S$ toward $\vec{p}$; your thumb points perpendicular to their plane |
| SI units | $\displaystyle \text{kg}\cdot\text{m}^2\cdot\text{s}^{-1} = \text{N}\cdot\text{m}\cdot\text{s} = \text{J}\cdot\text{s}$ |

#### Systems of Particles

| Concept | Formula or condition |
| --- | --- |
| Total angular momentum | $\displaystyle \vec{L}_S^{\text{sys}} = \sum_{j=1}^{N}\vec{L}_{S,j} = \sum_{j=1}^{N}(\vec{r}_{S,j}\times\vec{p}_j)$ |
| External torque relation | $\displaystyle \vec{\tau}_S^{\text{ext}} = \frac{d\vec{L}_S^{\text{sys}}}{dt}$, when internal forces act along the lines joining particle pairs so that $\vec{\tau}_S^{\text{int}}=\vec{0}$ |
| Change of reference point | $\displaystyle \vec{L}_A = \vec{L}_B + \vec{r}_{A,B}\times\vec{p}_{\text{sys}}$, where $\vec{r}_{A,B}$ points from $A$ to $B$ and $\displaystyle \vec{p}_{\text{sys}}=\sum_{j=1}^{N}m_j\vec{v}_j$ |
| Center-of-mass frame | If $\vec{p}_{\text{sys}}=\vec{0}$, then $\vec{L}_A=\vec{L}_B$ |

##### Origin Independence in the Center-of-Mass Frame

Angular momentum depends on the origin used to calculate the position vectors. If the origin is shifted by a constant vector $\vec{R}_0$, then

$$
\vec{r}_j'=\vec{r}_j-\vec{R}_0
$$

and the new angular momentum is

$$
\begin{aligned}
\vec{L}'
&=\sum_j \vec{r}_j'\times m_j\vec{v}_j \\
&=\sum_j(\vec{r}_j-\vec{R}_0)\times m_j\vec{v}_j \\
&=\vec{L}-\vec{R}_0\times\vec{p}_{\text{sys}},
\end{aligned}
$$

where

$$
\vec{p}_{\text{sys}}=\sum_jm_j\vec{v}_j.
$$

Thus, in a general frame, shifting the origin changes the angular momentum by
$-\vec{R}_0\times\vec{p}_{\text{sys}}$.

In the translating, non-rotating center-of-mass (CM) frame, the CM is at rest and

$$
\vec{p}_{\text{CM}}'=\sum_jm_j\vec{v}_j'=0.
$$

Therefore,

$$
\boxed{\vec{L}'=\vec{L}}
\qquad\text{for any origin fixed in the CM frame.}
$$

This does not mean that angular momentum is independent of origin in every frame. The result follows specifically from the zero total linear momentum in the CM frame.

For example, consider two equal masses $m_1=m_2=m$ at opposite ends of a rigid massless rod. Relative to the CM,

$$
\vec{r}_2'=-\vec{r}_1',
\qquad
\vec{v}_2'=-\vec{v}_1'.
$$

Calculating about the CM gives

$$
\vec{L}_{\text{CM}}
=\vec{r}_1'\times m\vec{v}_1'
 +\vec{r}_2'\times m\vec{v}_2'
=2\left(\vec{r}_1'\times m\vec{v}_1'\right).
$$

If the origin is shifted to mass 1, the contribution from mass 1 is zero, while the contribution from mass 2 becomes

$$
(-2\vec{r}_1')\times(-m\vec{v}_1')
=2\left(\vec{r}_1'\times m\vec{v}_1'\right).
$$

Both origins give the same angular momentum because the total momentum relative to the CM is zero.

The same property explains the clean separation of translational and internal kinetic energy:

$$
T_{\text{lab}}
=\frac{1}{2}Mv_{\text{CM}}^2+T_{\text{CM}}.
$$

The cross term contains

$$
\vec{v}_{\text{CM}}\cdot\sum_jm_j\vec{v}_j'
=\vec{v}_{\text{CM}}\cdot\vec{0}
=0.
$$

Consequently, after transforming to the CM frame, a convenient point can be selected as the origin without introducing an additional $\vec{R}_0\times\vec{p}_{\text{sys}}$ term.

### Torque

| Concept | Formula |
| --- | --- |
| Torque vector about point $S$ | $\displaystyle \vec{\tau}_S = \vec{r}_{S, P} \times \vec{F}_P$ |
| Torque magnitude | $\displaystyle \tau_S = r F \sin\theta = r_{\perp} F = r F_{\perp}$ |
| Moment arm | $\displaystyle r_{\perp} = r \sin\theta$ |
| Gravitational torque | $\displaystyle \vec{\tau}_O = \vec{R}_{\text{cm}} \times M\vec{g}$ |
| Rate of change of angular momentum | For a particle about a fixed point $S$, $\displaystyle \vec{\tau}_S = \frac{d\vec{L}_S}{dt}$; this follows from $\displaystyle \frac{d\vec{r}_S}{dt}\times\vec{p}=\vec{v}\times m\vec{v}=\vec{0}$ and $\displaystyle \vec{F}=\frac{d\vec{p}}{dt}$ |

### Rotational Dynamics

| Concept | Formula |
| --- | --- |
| Newton's 2nd Law (fixed axis) | $\displaystyle \tau_{S,z}^{\text{ext}} = \frac{dL_{S,z}}{dt} = I_S\alpha_z = I_S\frac{d^2\theta}{dt^2}$ |
| Angular momentum component | For rotation about a fixed $z$-axis, $\displaystyle L_{S,z}=I_S\omega_z$ |
| Angular momentum vector | For a mass distribution symmetric about the rotation axis, $\displaystyle \vec{L}_S=I_S\omega_z\hat{k}$ |
| Angular impulse (particle) | $\displaystyle \vec{J}_S = \int_{t_i}^{t_f}\vec{\tau}_S\,dt = \Delta\vec{L}_S = \vec{L}_{S,f}-\vec{L}_{S,i}$ |
| Angular impulse (system) | $\displaystyle \vec{J}_S^{\text{ext}} = \int_{t_i}^{t_f}\vec{\tau}_S^{\text{ext}}\,dt = (\vec{L}_S^{\text{sys}})_f-(\vec{L}_S^{\text{sys}})_i$ |

### Conservation of Angular Momentum

If the net external torque on a system about point $S$ is zero, its total angular momentum about that point is constant:

| Condition | Consequence |
| --- | --- |
| $\displaystyle \vec{\tau}_S^{\text{ext}}=\vec{0}$ | $\displaystyle \frac{d\vec{L}_S^{\text{sys}}}{dt}=\vec{0}\quad\Rightarrow\quad\Delta\vec{L}_S^{\text{sys}}=\vec{0}$ |
| Initial and final states | $\displaystyle (\vec{L}_S^{\text{sys}})_f=(\vec{L}_S^{\text{sys}})_i$ |

For one particle relative to a fixed point $S$, the derivative of angular momentum is

$$
\frac{d\vec{L}_S}{dt}
= \frac{d}{dt}(\vec{r}_S\times\vec{p})
= \frac{d\vec{r}_S}{dt}\times\vec{p}
  + \vec{r}_S\times\frac{d\vec{p}}{dt}.
$$

The first term vanishes because $\frac{d\vec{r}_S}{dt}=\vec{v}$ is parallel to $\vec{p}=m\vec{v}$:

$$
\vec{v}\times m\vec{v}=\vec{0}.
$$

Therefore,

$$
\frac{d\vec{L}_S}{dt}
=\vec{r}_S\times\frac{d\vec{p}}{dt}.
$$

If $\displaystyle \frac{d\vec{p}}{dt}=\vec{0}$, then the particle experiences no net force and $\vec{\tau}_S=\vec{0}$. Consequently,

$$
\frac{d\vec{L}_S}{dt}=\vec{0}
\quad\Longrightarrow\quad
\vec{L}_S=\text{constant}.
$$

For a **system**, however, $\frac{d\vec{p}_{\text{sys}}}{dt}=\vec{0}$ only means that the net external force is zero; it does not by itself guarantee conservation of angular momentum. A pair of equal and opposite forces—a force couple—can have zero net force while producing nonzero net torque. System angular momentum is conserved only when

$$
\vec{\tau}_S^{\text{ext}}
=\sum_j \vec{r}_{S,j}\times\vec{F}_j^{\text{ext}}
=\vec{0},
$$

so the complete conservation condition is

$$
\frac{d\vec{L}_S^{\text{sys}}}{dt}
=\vec{\tau}_S^{\text{ext}}
=\vec{0}.
$$

### Rotational Work, Energy, and Power

| Concept | Formula |
| --- | --- |
| Infinitesimal work | $\displaystyle dW = \tau_z \, d\theta$ |
| Total work | $\displaystyle W = \int_{\theta_i}^{\theta_f} \tau_z \, d\theta$ |
| Work-energy theorem | $\displaystyle W = \frac{1}{2}I\omega_f^2 - \frac{1}{2}I\omega_i^2 = \Delta K_{\text{rot}}$ |
| Power | $\displaystyle P = \frac{dW}{dt} = \tau_z \omega_z$ |

----

## See Also

- **[dimensionless.md](dimensionless.md)** — Dimensionless variables in kinematics and the physics-first approach to scaling
- **[color-schemes.md](color-schemes.md)** — Visualization conventions and diagramming color palettes for classical mechanics
- **[calculus-reference.md](calculus-reference.md)** — Arc length, parametric curves, and related calculus topics

## References

[1] <https://maker.pro/custom/tutorial/what-is-torque-and-why-does-it-matter>

[2] <https://ilg.physics.ucsb.edu/Courses/6/AL/?linkfile=lab4>

[3] <https://phys.libretexts.org/Courses/Georgia_State_University/GSU-TM-Physics_I_%282211%29/03%3A__Relative_and_Rotational_Motion/3.02%3A_Rotational_Variables>

[4] <https://www.vaia.com/en-us/textbooks/physics/21st-century-astronomy-4-edition/chapter-7/problem-30-how-does-the-law-of-conservation-of-angular-momen/>

[5] <https://en.wikipedia.org/wiki/Angular_velocity>
