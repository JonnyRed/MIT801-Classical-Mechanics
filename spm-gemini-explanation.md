# SymPy Mechanics: Point Velocities and Reference Frames

* `Point.vel(frame)` is not just a passive getter. If a velocity in the
  requested frame has not been set explicitly, it searches the connected point
  graph for a neighboring point whose velocity is known in that same frame. It
  then differentiates the connecting position vector in the requested frame and
  caches the result.
* In this example, once `O_prime.vel(N)` is known, `P1.vel(N)` can be found from
  the position relation between `P1` and `O_prime`. It is not necessary to set
  `P1.vel(B)` first. Differentiating the position in `N` automatically includes
  the rotation of `B` relative to `N`.

## Time-varying coordinates and constant masses

```python
import sympy.physics.mechanics as me
import sympy as sp

theta, x1, y1, x2, y2 = me.dynamicsymbols("theta x1 y1 x2 y2")
m1, m2 = sp.symbols("m1 m2", positive=True)

## 1. Frames and angular velocity of B in N

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
# Redundant for this orientation, but shown explicitly for clarity.
B.set_ang_vel(N, theta.diff() * N.z)

## 2. Origins and velocity of O_prime in N

O = me.Point("O")
O.set_vel(N, 0)

O_prime = O.locatenew("O_prime", 3 *N.x + 2* N.y)
O_prime.set_vel(N, O_prime.pos_from(O).dt(N))

## 3. Particle points in frame B

P1 = O_prime.locatenew("P1", x1 *B.x + y1* B.y)
P2 = O_prime.locatenew("P2", x2 *B.x + y2* B.y)

## Velocity of each particle in B

P1.set_vel(B, P1.pos_from(O_prime).dt(B))
P2.set_vel(B, P2.pos_from(O_prime).dt(B))

## Calling P1.vel(N) and P2.vel(N) computes and caches their N

## velocities internally

print("P1 vel in B:", P1.vel(B))
print("P1 vel in N:", P1.vel(N))
print("P2 vel in B:", P2.vel(B))
print("P2 vel in N:", P2.vel(N))

## 4. Particles and linear momenta in N and in B

pa1 = me.Particle("pa1", P1, m1)
pa2 = me.Particle("pa2", P2, m2)

L_N_total = me.linear_momentum(N, pa1, pa2)
L_B_total = me.linear_momentum(B, pa1, pa2)

print("Total momentum in N:", L_N_total)
print("Total momentum in B:", L_B_total)
```

## Two Details Worth Keeping in Mind

* **Anchor in the requested frame:** `P1.vel(N)` needs a route through the
  position graph to a point with a known velocity in `N`. It does not need
  `P1.vel(B)` to exist. For this setup, `O_prime.vel(N)` supplies the anchor.
* **Velocities in different frames are separate:** Calling `P1.vel(N)` does not
  automatically store `P1.vel(B)`. Set a velocity in `B` separately when the
  velocity observed in `B` is needed:

  ```python
  P1.set_vel(B, P1.pos_from(O_prime).dt(B))
  ```

  This uses the convention that `O_prime` is the origin whose motion is fixed
  when velocities are observed in `B`.
* **`v1pt_theory` is an explicit method:** It applies the one-point velocity
  formula using a specified reference point, output frame, and intermediate
  frame, then stores the resulting velocity. `P1.vel(N)` instead differentiates
  a connecting position vector in `N` when it can find a suitable anchor.

----
----

```python
set_vel(frame, vec) frame.
```

* Stores the velocity of this point in the given reference frame.
* The velocity Vector of this Point in the ReferenceFrame.

Parameters:
frame : ReferenceFrame

The frame in which the returned velocity vector will be defined in

Examples

```python
from sympy.physics.vector import Point, ReferenceFrame, dynamicsymbols
N = ReferenceFrame('N')
p1 = Point('p1')
p1.set_vel(N, 10 *N.x)
p1.vel(N)
10*N.x
```

Velocities will be automatically calculated if possible, otherwise a
ValueError will be returned. If it is possible to calculate multiple
different velocities from the relative points, the points defined most
directly relative to this point will be used. In the case of inconsistent
relative positions of points, incorrect velocities may be returned.
It is up to the user to define prior relative positions and velocities
of points in a self-consistent way.

----

The docstring for `Point.vel(frame)` describes how SymPy resolves and
caches point velocities across a network of `Point` and `ReferenceFrame`
objects.

## How `Point.vel(frame)` Works

* **Direct lookup vs. automatic calculation:** If a velocity for this `Point`
  in `frame` has already been stored via `set_vel(frame, vec)` or an earlier
  `vel(frame)` call, SymPy returns it directly. Otherwise, it searches adjacent
  `Point`s connected by position vectors and looks for a point whose velocity
  is already known in the same requested frame. It then differentiates the
  connecting position vector in that frame.
* **When a `ValueError` happens:** If there is no complete chain of known
  positions, velocities, and angular velocities linking the point to `frame`,
  SymPy cannot determine the velocity and raises a `ValueError`.
* **Precedence for multiple paths ("most directly relative"):** If a point can
  reach a known velocity through more than one intermediate point or path,
  SymPy prioritizes connections that are most directly attached to that point
  rather than taking a longer indirect route.
* **User responsibility for self-consistency:** SymPy does not automatically
  validate whether your chosen positions, velocities, and angular velocities
  contradict one another (for example, setting `p2.set_pos(p1, r)` while also
  setting conflicting `p1.set_vel(N, ...)` and `p2.set_vel(N, ...)` values).
  If the definitions conflict, the calculated result can be wrong.

### Practical Takeaway for Your Frames Setup

In the `N` and `B` particle setup:

1. Anchor `O_prime` in `N` with `O_prime.set_vel(N, ...)`. Establish the
   orientation relationship between `B` and `N`.
2. Call `P1.vel(N)` after the position relation and anchor velocity are
   consistent. `P1.vel(B)` is separate and need only be set when required.
3. If you ever get a `ValueError`, check which link in the chain between `O`,
   `O_prime`, `B`, and `P_i` is missing a velocity or angular velocity.

----

Q2:

So if O_prime  has a position and velocity in  N. Set the velocities of
particles in B as relative velocities in B i.e. velocity in N - velocitity of
O_prime. Is this correct?

**Not quite—that is only true if frame `B` does not rotate relative to frame `N`
($\boldsymbol{\omega}^{B/N} = \mathbf{0}$).**

When `B` **does** rotate relative to `N`, subtracting $\mathbf{v}^{O'/N}$ from
$\mathbf{v}^{P/N}$ does **not** give $\mathbf{v}^{P/B}$ because of the
$\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P/O'}$ term.

### Why Subtraction Alone Misses Rotation

By the transport theorem, the velocity of particle $P$ in $N$ is:

$$
\mathbf{v}^{P/N} = \mathbf{v}^{O'/N} + \mathbf{v}^{P/B} +
\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P/O'}
$$

Rearranging for $\mathbf{v}^{P/B}$ (the velocity of $P$ observed by someone
fixed in frame $B$):

$$
\mathbf{v}^{P/B} = \mathbf{v}^{P/N} - \mathbf{v}^{O'/N} -
\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P/O'}
$$

* **If `B` translates only ($\boldsymbol{\omega}^{B/N} = \mathbf{0}$):**
  $\mathbf{v}^{P/B} = \mathbf{v}^{P/N} - \mathbf{v}^{O'/N}$ holds.
* **If `B` rotates ($\boldsymbol{\omega}^{B/N} \neq \mathbf{0}$):** You must
  also subtract $\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P/O'}$—or, even
  cleaner when $P$ is defined relative to `O_prime` in `B`, compute
  $\mathbf{v}^{P/B}$ directly from `P.pos_from(O_prime).dt(B)`.

### How to Set It Up Cleanly in `sympy.physics.mechanics`

Rather than starting from $\mathbf{v}^{P/N} - \mathbf{v}^{O'/N}$ and trying to
undo rotation manually, define the particle's position relative to `O_prime` in
`B` and differentiate in `B`:

```python
import sympy.physics.mechanics as me

theta, x1, y1 = me.dynamicsymbols("theta x1 y1")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
# orientnew already established this angular velocity.
B.set_ang_vel(N, theta.diff() * N.z)

O = me.Point("O")
O.set_vel(N, 0)

O_prime = O.locatenew("O_prime", 3 * N.x + 2 * N.y)
O_prime.set_vel(N, O_prime.pos_from(O).dt(N))

P1 = O_prime.locatenew("P1", x1 * B.x + y1 * B.y)

# O_prime is treated as the origin fixed in B for this convention.
# This is the velocity of P1 observed in B.
v_P1_B = P1.pos_from(O_prime).dt(B)
P1.set_vel(B, v_P1_B)

# If you instead started from a known velocity v_P1_N in N:
# v_P1_B_from_N = (
#     v_P1_N
#     - O_prime.vel(N)
#     - B.ang_vel_in(N).cross(P1.pos_from(O_prime))
# ).express(B)

```

Notice that if `P1` is stationary in frame `B` ($x_1$ and $y_1$ constant), then
`P1.pos_from(O_prime).dt(B)` is $\mathbf{0}$, even though `P1.vel(N)` is
non-zero because `O_prime` moves and `B` rotates.

A `ReferenceFrame` in SymPy describes orientation and basis vectors; it does
not contain an origin. Here, the modeling convention makes `O_prime` the point
fixed at the origin of the moving frame. SymPy must be given the corresponding
point velocities and positions explicitly.

---

Q3:
Given the above senario how are the positions and velocities of P1 in N

### 1. Position of $P_1$ in Newtonian Frame $N$

Starting from the fixed Newtonian origin $O$, the position of $P_1$ is the sum
of the offset to $O'$ and the local coordinates of $P_1$ in frame $B$:

$$\mathbf{r}^{P_1/O} = \mathbf{r}^{O'/O} + \mathbf{r}^{P_1/O'}$$

In the script setup ($\mathbf{r}^{O'/O} = 3\hat{n}_x + 2\hat{n}_y$ and
$\mathbf{r}^{P_1/O'} = x_1(t)\hat{b}_x + y_1(t)\hat{b}_y$), this vector is:

$$\mathbf{r}^{P_1/O} = 3\hat{n}_x + 2\hat{n}_y + x_1\hat{b}_x + y_1\hat{b}_y$$

Because frame $B$ is rotated by $\theta(t)$ about $\hat{n}_z$, we have
$\hat{b}_x = \cos\theta\,\hat{n}_x + \sin\theta\,\hat{n}_y$ and
$\hat{b}_y = -\sin\theta\,\hat{n}_x + \cos\theta\,\hat{n}_y$.
Expressing $\mathbf{r}^{P_1/O}$ purely in $N$'s basis gives:

$$
\mathbf{r}^{P_1/O} = \left(3 + x_1\cos\theta - y_1\sin\theta\right)\hat{n}_x
+ \left(2 + x_1\sin\theta + y_1\cos\theta\right)\hat{n}_y
$$

----

### 2. Velocity of $P_1$ in Newtonian Frame $N$

There are two equivalent ways to get $\mathbf{v}^{P_1/N}$:

* **Transport / relative velocity formula:**

$$
\mathbf{v}^{P_1/N} = \mathbf{v}^{O'/N} + \mathbf{v}^{P_1/B} +
\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P_1/O'}
$$

With $\mathbf{v}^{P_1/B} = \dot{x}_1\hat{b}_x + \dot{y}_1\hat{b}_y$ and
$\boldsymbol{\omega}^{B/N} = \dot{\theta}\hat{b}_z$:

$$
\boldsymbol{\omega}^{B/N} \times \mathbf{r}^{P_1/O'} =
(\dot{\theta}\hat{b}_z) \times (x_1\hat{b}_x + y_1\hat{b}_y) =
-\dot{\theta}y_1\hat{b}_x + \dot{\theta}x_1\hat{b}_y
$$

So in frame $B$'s basis (plus $\mathbf{v}^{O'/N}$):

$$
\mathbf{v}^{P_1/N} = \mathbf{v}^{O'/N} + \left(\dot{x}_1 -
\dot{\theta}y_1\right)\hat{b}_x + \left(\dot{y}_1 +
\dot{\theta}x_1\right)\hat{b}_y
$$

* **Direct time derivative of $\mathbf{r}^{P_1/O}$ in $N$:**
Differentiating the $N$-basis components directly gives the exact same vector in
$N$:

$$\mathbf{v}^{P_1/N} = \frac{{}^N d}{dt}\mathbf{r}^{P_1/O}$$

----

### 3. SymPy Check in Frame $N$

```python
import sympy.physics.mechanics as me

theta, x1, y1 = me.dynamicsymbols("theta x1 y1")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
B.set_ang_vel(N, theta.diff() * N.z)

O = me.Point("O")
O.set_vel(N, 0)

O_prime = O.locatenew("O_prime", 3 * N.x + 2 * N.y)
O_prime.set_vel(N, O_prime.pos_from(O).dt(N))

P1 = O_prime.locatenew("P1", x1 * B.x + y1 * B.y)
P1.set_vel(B, P1.pos_from(O_prime).dt(B))

# Position and velocity of P1 expressed in N
r_P1_O_in_N = P1.pos_from(O).express(N)
v_P1_N_in_N = P1.vel(N).express(N)

# Cross-check: differentiating r_P1_O directly in N
v_check = (r_P1_O_in_N.dt(N) - v_P1_N_in_N).simplify()

print("r_P1_O in N:", r_P1_O_in_N)
print("v_P1_N in N:", v_P1_N_in_N)
print("Diff vs d/dt_N(r_P1_O):", v_check)  # 0

```

Q4:

### 1. Linear Momentum of Particle $P_1$ in Frame $N$ vs. Frame $B$

For a particle `pa1` of mass $m_1$ located at point $P_1$:

* **Momentum in Newtonian frame $N$:**

$$
\mathbf{L}^{P_1/N} = m_1 \mathbf{v}^{P_1/N} = m_1 \left[ \mathbf{v}^{O'/N} +
\left(\dot{x}_1 - \dot{\theta}y_1\right)\hat{b}_x + \left(\dot{y}_1 +
\dot{\theta}x_1\right)\hat{b}_y \right]
$$

* **Momentum relative to frame $B$:**

$$
\mathbf{L}^{P_1/B} = m_1 \mathbf{v}^{P_1/B} = m_1 \left(\dot{x}_1\hat{b}_x +
\dot{y}_1\hat{b}_y\right)
$$

Notice two key differences:

1. **Frame choice ($N$ vs. $B$):** $\mathbf{L}^{P_1/N}$ uses the velocity
   $\mathbf{v}^{P_1/N}$, while $\mathbf{L}^{P_1/B}$ uses the different velocity
   $\mathbf{v}^{P_1/B}$. The code does not identify one frame as physically
   inertial; we model $N$ as inertial for a Newtonian interpretation.
2. **Basis choice (`.express(N)` vs. `.express(B)`):** Expressing a particular
   vector in another basis only rewrites its components. It does not change the
   vector or its frame-dependent velocity. In contrast, changing the argument
   to `linear_momentum` from `N` to `B` computes a different velocity.

----

### 2. SymPy Script Expressing Both Momenta in $N$ and $B$

```python
import sympy as sp
import sympy.physics.mechanics as me

theta, x1, y1 = me.dynamicsymbols("theta x1 y1")
m1 = sp.symbols("m1", positive=True)

# Frames and angular velocity
N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
# orientnew already established this angular velocity.
B.set_ang_vel(N, theta.diff() * N.z)

# Points and velocities
O = me.Point("O")
O.set_vel(N, 0)

O_prime = O.locatenew("O_prime", 3 * N.x + 2 * N.y)
O_prime.set_vel(N, O_prime.pos_from(O).dt(N))

P1 = O_prime.locatenew("P1", x1 * B.x + y1 * B.y)
P1.set_vel(B, P1.pos_from(O_prime).dt(B))

# Particle
pa1 = me.Particle("pa1", P1, m1)

# Linear momenta
L_N = pa1.linear_momentum(N)
L_B = pa1.linear_momentum(B)

print("L_N in B basis:", L_N.express(B).simplify())
print("L_N in N basis:", L_N.express(N).simplify())
print("L_B in B basis:", L_B.express(B).simplify())
print("L_B in N basis:", L_B.express(N).simplify())

```

----

### 3. What You See in Each Basis

* **`L_N.express(B)`** keeps the velocity components compact in terms
  of $\dot{x}_1 - \dot{\theta}y_1$ and $\dot{y}_1 + \dot{\theta}x_1$
  (plus $\mathbf{v}^{O'/N}$), which is often easiest to read when
  coordinates are defined in $B$.
  
* **`L_N.express(N)`** expands $\hat{b}_x$ and $\hat{b}_y$ into
  $\cos\theta\,\hat{n}_x + \sin\theta\,\hat{n}_y$ and
  $-\sin\theta\,\hat{n}_x + \cos\theta\,\hat{n}_y$, showing the Cartesian
  components directly in the Newtonian frame—handy when taking
  $\mathbf{F} = \frac{{}^N d}{dt}\mathbf{L}^N$.

* **`L_B.express(B)` vs. `L_B.express(N)`** both represent
  $m_1(\dot{x}_1\hat{b}_x + \dot{y}_1\hat{b}_y)$, differing only in
  whether the unit vectors are written in the
  $\{\hat{b}_x, \hat{b}_y\}$ or $\{\hat{n}_x, \hat{n}_y\}$ basis.

----

### 4. Key Takeaways

1. The choice of frame for the linear momentum vector affects the velocity
   used: $N$ includes all motion relative to the inertial frame, while
   $B$ only includes motion relative to the body frame.
2. The choice of basis for expressing the vector does not change
   the physical vector itself; it only changes how the components are written.
3. Expressing $L_N$ in $B$ is often more compact when coordinates are defined
   in $B$, while expressing it in $N$ is useful for Newtonian calculations.
4. $L_B$ is simpler because it only depends on the relative motion within
   $B$, and its expression in different bases is straightforward.

----
----

## Position and Velocity in Multiple Frames

When two reference frames—say frame $N$, which we model as inertial, and a
moving/rotating frame $B$—interact, there are two separate things to keep
straight. SymPy itself does not mark a `ReferenceFrame` as inertial.

* Position: Where a point P is located relative to a chosen origin ($O$ in this
  $N$ example vs. $A$ attached to $B$), and how to express that vector in either
  frame's basis ($N.x$, $N.y$, $N.z$ or $B.x$, $B.y$, $B.z$).
* Velocity: Which observer is watching the motion ($N$ vs. $B$) and whether $B$
  is translating and rotating relative to $N$.

1. How Position Works Across Two Frames
A ReferenceFrame defines a set of unit basis vectors
($N.x$, $N.y$, $N.z$ and $B.x$, $B.y$, $B.z$), while a Point defines a
location in space. A ReferenceFrame has no built-in origin; the origin must be
represented by a Point and attached to the frame by modeling conventions. If
frame $B$ is rotated by angle $\theta(t)$ about $N.z$ and the chosen origin $A$
is at position $(x_A(t), y_A(t))$ from fixed point $O$ in $N$:

* Position of $A$ from $O$:
  $\mathbf{r}_{O \to A} = x_A N.\mathbf{x} + y_A N.\mathbf{y}$
* Position of $P$ from $A$ (measured in $B$'s coordinates):
  $\mathbf{r}_{A \to P} = r\cos\phi B.\mathbf{x} + r\sin\phi B.\mathbf{y}$
* Total position of $P$ from $O$:
  $\mathbf{r}_{O \to P} = \mathbf{r}_{O \to A} + \mathbf{r}_{A \to P}$

Because $\mathbf{r}_{O \to P}$ is a geometric vector, it is the same physical
vector regardless of which basis you write it in—me.express(r_OP, $N$) projects
it onto $N$'s axes, while me.express(r_OP, $B$) projects it onto $B$'s axes.
2. How Velocity Differs Between Frame B and Frame N
Velocity is not basis-independent in the same way a static position vector is—it
depends on which frame takes the time derivative:

* Velocity of P relative to A, observed in frame B ($\mathbf{v}_{P/B}$):

   An observer locked to frame B sees A as stationary and only sees P moving at
   (r, \phi) within B.
* Velocity of P in frame N ($\mathbf{v}_{P/N}$):

   An observer in N sees three contributions:
  * $\mathbf{v}_{A/N}$: the chosen origin A translating in N.
  * $\mathbf{v}_{P/B}$: P moving inside B.
  * $\mathbf{\omega}_{B/N} \times \mathbf{r}_{A \to P}$: extra velocity from B
    rotating at $\mathbf{\omega}_{B/N} = \dot{\theta}\, N.\mathbf{z}$.
Once $\mathbf{v}_{P/N}$ is computed in N, you can still choose to express that
vector in either basis (me.express(v_P_in_N, N) or me.express(v_P_in_N, B)).
Note that differentiating in frame N (.dt(N)) and expressing components in basis
B (.express(B)) are two distinct operations:
* `.dt(frame)` changes which observer's time derivative you take.
* `.express(frame)` changes which coordinate axes you write the components
  along.

3. Complete SymPy Example: Translating & Rotating Frame B

```python
import sympy as sp
import sympy.physics.mechanics as me

### Time-varying coordinates

x_A, y_A = me.dynamicsymbols('x_A y_A') # origin A of frame B in N
theta = me.dynamicsymbols('theta') # rotation of B about N.z
r, phi = me.dynamicsymbols('r phi') # polar coords of P relative to A in B

### Frames: N (inertial) and B (translating + rotating)

N = me.ReferenceFrame('N')
B = N.orientnew('B', 'Axis', [theta, N.z])

### Points: O fixed in N, A moves with B, P moves relative to A

O = me.Point('O')
O.set_vel(N, 0)

A = O.locatenew('A', x_A *N.x + y_A* N.y)
A.set_vel(N, A.pos_from(O).dt(N))

P = A.locatenew('P', r *(sp.cos(phi)* B.x + sp.sin(phi) * B.y))

### Position from O, velocity observed in B, and velocity observed in N


r_OP = P.pos_from(O)
v_P_in_B = P.pos_from(A).dt(B)
v_P_in_N = r_OP.dt(N)

print(
   "r_OP in N basis:\n", 
   me.express(r_OP, N).applyfunc(sp.trigsimp)
)

print(
   "\nv_P relative to A, observed in B:\n", 
   me.express(v_P_in_B, B).applyfunc(sp.trigsimp)
)

print(
   "\nv_P observed in N, expressed in B basis:\n", 
   me.express(v_P_in_N, B).applyfunc(sp.trigsimp)
)
```

In the final output, notice how $\mathbf{v}_{P/N}$ expressed in B's basis
combines $r'$ and $\phi'$ (motion in B), $\theta'$ (rotation of B), and $x_A'$,
$y_A'$ (translation of B's origin A, rotated into B via $\cos\theta$ and
$\sin\theta$).
Would you like to see how this same two-frame setup feeds into acceleration or a
RigidBody attached to frame B?
