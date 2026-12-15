# Mechanics Notes: Rotational Motion and SymPy Reference Frames

Consolidated from five sets of notes: circular-rotation kinematics, rigid-body
rotational dynamics, the rotational formula reference, and two drafts of the
SymPy points/frames notes. Duplicated material has been merged, notation
unified, and the SymPy code re-run and checked.

## Contents

1. Conventions
2. Rotational kinematics (circular and planar motion)
3. Rigid-body rotational dynamics
4. SymPy: points, reference frames, velocity, momentum, acceleration
5. Checking the rotational formulas in SymPy
6. Quick-reference formulas

---

## 1. Conventions

- Right-handed axes; rotation is about $\hat{\mathbf k}$ (the $z$-axis). The
  angle $\theta$ increases counterclockwise (CCW).
- $\omega_z=\dot\theta$ and $\alpha_z=\dot\omega_z$ are **signed components**.
  $\omega=\lvert\omega_z\rvert$ is the **angular speed**.
- $\theta$ is the angular position of a rotating line or frame. The angle
  between a force and a position vector is written $\phi$, to avoid a clash.
- Bold symbols are vectors. A hat marks a unit vector:
  $\hat{\mathbf e}_r,\hat{\mathbf e}_\theta$ (polar), $\hat{\mathbf n}_{x,y,z}$
  (frame $N$ ),
  $\hat{\mathbf b}_{x,y,z}$ (frame $B$).
- $\mathbf v^{P/N}$ means "velocity of $P$ observed in frame $N$". Frame $N$ is
  **modelled** as inertial; SymPy does not know which frame is inertial.

---

## 2. Rotational kinematics

### 2.1 Polar coordinates and unit vectors

For circular motion of constant radius $r$:

$$\mathbf r(t)=r\,\hat{\mathbf e}_r(t)$$

$$\hat{\mathbf e}_r=\cos\theta\,\hat{\mathbf i}+\sin\theta\,\hat{\mathbf
j},\qquad
\hat{\mathbf e}_\theta=-\sin\theta\,\hat{\mathbf i}+\cos\theta\,\hat{\mathbf
j}$$

The chain rule gives the derivatives of the moving unit vectors:

$$\frac{d\hat{\mathbf e}_r}{dt}=\omega_z\,\hat{\mathbf e}_\theta,\qquad
\frac{d\hat{\mathbf e}_\theta}{dt}=-\omega_z\,\hat{\mathbf e}_r$$

### 2.2 Angular velocity and acceleration

$$\omega_z=\frac{d\theta}{dt},\quad \boldsymbol\omega=\omega_z\hat{\mathbf k}\ \
(\text{rad/s});\qquad
\alpha_z=\frac{d\omega_z}{dt}=\frac{d^2\theta}{dt^2},\quad
\boldsymbol\alpha=\alpha_z\hat{\mathbf k}\ \ (\text{rad/s}^2)$$

**Sign and direction (right-hand rule).** Curl the fingers of the right hand in
the direction of rotation and the thumb gives $\boldsymbol\omega$. CCW rotation
has $\omega_z>0$ and clockwise (CW) has $\omega_z<0$.

**Speeding up or slowing down** depends on the *relative* signs, not on the sign
of $\alpha_z$ alone:

- **Case: Speeding up**
- **Condition:** $\omega_z\alpha_z>0$
- **Example:** CCW with $\alpha_z>0$, or CW with $\alpha_z<0$
- **Case: Slowing down**
- **Condition:** $\omega_z\alpha_z<0$
- **Example:** CCW with $\alpha_z<0$, or CW with $\alpha_z>0$

**Integrals (general $\alpha_z(t)$):**

$$\omega_z(t)=\omega_{z,0}+\int_0^t\alpha_z\,dt',\qquad
\theta(t)=\theta_0+\int_0^t\omega_z\,dt'$$

**Rigid body.** Every point of a rigid body in fixed-axis rotation shares the
same $\omega_z$ and $\alpha_z$. If they differed, points would overtake one
another and the inter-point distances would change.

### 2.3 Velocity and acceleration on a circle

$$\mathbf v=\frac{d\mathbf r}{dt}=r\omega_z\,\hat{\mathbf
e}_\theta=\boldsymbol\omega\times\mathbf r,\qquad v_\theta=r\omega_z$$

Points farther from the axis move faster linearly even though all share
$\omega_z$.

$$\mathbf a=a_r\hat{\mathbf e}_r+a_\theta\hat{\mathbf e}_\theta$$

- **Tangential:** $a_\theta=r\alpha_z$. It changes the *speed*.
- **Radial (centripetal):** $a_r=-r\omega_z^2=-v_\theta^2/r$ , i.e.
  $\mathbf a_r=-r\omega_z^2\hat{\mathbf e}_r$ . It changes the *direction* of
  velocity and
  points to the centre.

### 2.4 Uniform circular motion ($a_\theta=0$, constant $\omega$)

$$v=r\omega,\qquad T=\frac{2\pi r}{v}=\frac{2\pi}{\omega},\qquad
f=\frac1T=\frac{\omega}{2\pi}\ \ (\text{Hz}),\qquad fT=1$$

$$\lvert a_r\rvert=r\omega^2=\frac{v^2}{r}=4\pi^2rf^2=\frac{4\pi^2r}{T^2}$$

### 2.5 Constant angular acceleration

$$\omega_z=\omega_{z,0}+\alpha_zt$$

$$\theta=\theta_0+\omega_{z,0}t+\tfrac12\alpha_zt^2$$

$$\omega_z^2=\omega_{z,0}^2+2\alpha_z(\theta-\theta_0)$$

$$\theta-\theta_0=\tfrac12(\omega_{z,0}+\omega_z)\,t$$

### 2.6 Planar motion with changing radius

For $\mathbf r=r(t)\hat{\mathbf e}_r(t)$:

$$\mathbf v=\dot r\,\hat{\mathbf e}_r+r\dot\theta\,\hat{\mathbf e}_\theta$$

$$a_r=\ddot r-r\dot\theta^2,\qquad a_\theta=r\ddot\theta+2\dot r\dot\theta$$

The term $2\dot r\dot\theta$ is the "Coriolis" term of polar kinematics. It is
part of the *kinematics* of polar coordinates and appears even in an inertial
frame. Setting $\dot r=\ddot r=0$ recovers the circular results of 2.3.

---

## 3. Rigid-body rotational dynamics

### 3.1 Torque

For a force $\mathbf F_P$ at point $P$, with $\mathbf r_{S,P}$ drawn from pivot
$S$ to $P$:

$$\boldsymbol\tau_S=\mathbf r_{S,P}\times\mathbf F_P,\qquad
\tau_S=rF\sin\phi=r_\perp F=rF_\perp\quad(\text{N m})$$

where $\phi$ is the angle between $\mathbf r_{S,P}$ and $\mathbf F_P$
($0\le\phi\le\pi$), $r_\perp=r\sin\phi$ is the lever arm, and
$F_\perp=F\sin\phi$ is the force component perpendicular to $\mathbf r_{S,P}$.

The direction follows the right-hand rule. For planar motion about $z$, CCW
torque has $\tau_z>0$ and CW torque has $\tau_z<0$.

**Internal torques cancel.** Suppose internal forces are equal and opposite and
act along the line joining the two particles (the *strong* form of Newton's
third law). Then

$$(\mathbf r_{S,i}-\mathbf r_{S,j})\times\mathbf F_{j,i}=\mathbf 0\ \Rightarrow\
\boldsymbol\tau_S^{\text{net}}=\boldsymbol\tau_S^{\text{ext}}$$

### 3.2 Moment of inertia

$$I_S=\sum_j\Delta m_j\,r_{\perp,j}^2\qquad\text{or}\qquad I_S=\int
r_\perp^2\,dm\quad(\text{kg m}^2)$$

$r_\perp$ is the perpendicular distance from the mass element to the rotation
axis. $I$ depends on how the mass is distributed: moving mass outward increases
$I$ through the $r_\perp^2$ factor.

| Body (uniform, mass $m$) | Axis | $I$ |
|---|---|---|
| Thin rod, length $L$ | Through centre, perpendicular | $\tfrac1{12}mL^2$ |
| Thin rod, length $L$ | Through one end, perpendicular | $\tfrac13mL^2$ |
| Solid disc or cylinder, radius $R$ | Central symmetry axis | $\tfrac12mR^2$ |
| Solid sphere, radius $R$ | Any axis through centre | $\tfrac25mR^2$ |

**Parallel-axis theorem.** For parallel axes separated by perpendicular distance
$d$:

$$I_S=I_{\text{cm}}+md^2$$

$I_{\text{cm}}$ is the *minimum* moment of inertia over all axes parallel to a
given direction.

### 3.3 Equation of motion

For fixed-axis rotation, with torque and $I$ taken about the same axis:

$$\tau^{\text{ext}}_{S,z}=I_S\,\alpha_z$$

### 3.4 Energy, work, power

$$K_{\text{rot}}=\tfrac12I_S\omega_z^2\quad(\ge0,\ \text{independent of rotation
direction})$$

$$W_{\text{rot}}=\int_{\theta_i}^{\theta_f}\tau_{S,z}\,d\theta=\Delta
K_{\text{rot}}=\tfrac12I_S\omega_{z,f}^2
-\tfrac12I_S\omega_{z,i}^2\quad(\text{constant }I_S)$$

$$P_{\text{rot}}=\frac{dW_{\text{rot}}}{dt}=\tau_{S,z}\,\omega_z$$

For a body that both translates and rotates in a plane,
$K=\tfrac12Mv_{\text{cm}}^2+\tfrac12I_{\text{cm}}\omega_z^2$.

---

## 4. SymPy: points, reference frames, velocity, momentum, acceleration

The central distinction:

> A reference frame specifies orientation and basis directions. A point
  specifies a location. A velocity also needs the frame in which the motion is
  observed.

SymPy does not decide which frame is inertial. That is a modelling decision.

### 4.1 Frames and points

A `ReferenceFrame` holds three perpendicular unit vectors (`N.x, N.y, N.z`). It
has **no origin**. A `Point` is a location. To model a frame $B$ with origin $A$
you need both: the frame gives the orientation and the point gives the origin.
Attaching $A$ to $B$ is a convention that you must also state to SymPy (see
4.4).

A vector can be written in either basis: `r.express(N)` and `r.express(B)` give
two component descriptions of the **same** geometric vector.

- `vector.dt(F)` differentiates as **observed in** frame `F` (changes the
  observer).
- `vector.express(F)` rewrites components along the axes of `F` (changes only
  the basis).

### 4.2 Orienting a frame

```python
import sympy as sp
import sympy.physics.mechanics as me

theta = me.dynamicsymbols("theta")
N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
print(B.ang_vel_in(N))        # theta' * N.z, already set by orientnew
```

`orientnew` with a time-dependent angle already establishes
$\boldsymbol\omega^{B/N}=\dot\theta\,\hat{\mathbf n}_z$. Calling
`B.set_ang_vel(N, theta.diff()*N.z)` is redundant, and could contradict the
orientation if you got it wrong. Use `set_ang_vel` only when you specify angular
velocity independently.

$$\hat{\mathbf b}_x=\cos\theta\,\hat{\mathbf n}_x+\sin\theta\,\hat{\mathbf
n}_y,\qquad
\hat{\mathbf b}_y=-\sin\theta\,\hat{\mathbf n}_x+\cos\theta\,\hat{\mathbf n}_y$$

### 4.3 Positions and the relative-velocity equation

Let $O$ be fixed in $N$, let $A$ (the origin of $B$) move in $N$, and let $P$ be
a particle moving relative to $A$:

```python
x_A, y_A, x, y = me.dynamicsymbols("x_A y_A x y")

O = me.Point("O")
O.set_vel(N, 0)

A = O.locatenew("A", x_A*N.x + y_A*N.y)
A.set_vel(N, A.pos_from(O).dt(N))

P = A.locatenew("P", x*B.x + y*B.y)
```

The velocity observed in $N$ has three contributions: translation of $A$, motion
of $P$ relative to $B$, and the rotation of $B$:

$$\boxed{\mathbf v^{P/N}=\mathbf v^{A/N}+\mathbf
v^{P/B}+\boldsymbol\omega^{B/N}\times\mathbf r^{P/A}}$$

With $\boldsymbol\omega^{B/N}=\dot\theta\hat{\mathbf b}_z$ ,
$\hat{\mathbf b}_z\times\hat{\mathbf b}_x=\hat{\mathbf b}_y$ and
$\hat{\mathbf b}_z\times\hat{\mathbf b}_y=-\hat{\mathbf b}_x$ :

$$\boxed{\mathbf v^{P/N}=\mathbf v^{A/N}+(\dot x-\dot\theta y)\,\hat{\mathbf
b}_x+(\dot y+\dot\theta x)\,\hat{\mathbf b}_y}$$

Note the signs: $-\dot\theta y$ in the $x$ component and $+\dot\theta x$ in the
$y$ component.

**Subtracting the origin velocity is not enough.** In general
$\mathbf v^{P/B}\ne\mathbf v^{P/N}-\mathbf v^{A/N}$ . Instead

$$\boxed{\mathbf v^{P/B}=\mathbf v^{P/N}-\mathbf
v^{A/N}-\boldsymbol\omega^{B/N}\times\mathbf r^{P/A}}$$

Subtraction alone works only if $B$ does not rotate relative to $N$. Limiting
check: if $P$ is fixed in $B$ then $\mathbf v^{P/B}=\mathbf 0$ , yet
$\mathbf v^{P/N}\neq\mathbf 0$ because $A$ may translate and $B$ may rotate.

### 4.4 How `Point.vel(frame)` works

`Point.vel(frame)` is not a passive getter. Conceptually it:

1. returns the velocity if it was stored by `set_vel(frame, vec)` or an earlier
   `vel(frame)` call;
2. otherwise searches the points connected to this one by position vectors,
   looking for a neighbour $Q$ whose velocity is **known in the requested
   frame**;
3. computes
   $$\mathbf v^{P/F}=\mathbf v^{Q/F}+\frac{{}^Fd}{dt}\,\mathbf r^{P/Q}$$
   (the neighbour's velocity **plus** the derivative of the connecting position
   vector, taken in the requested frame);
4. caches the result.

Consequences:

- `P.vel(N)` works because `A.vel(N)` is known. It does **not** need `P.vel(B)`.
- Velocities in different frames are separate. Computing `P.vel(N)` does not
  define `P.vel(B)`.
- If no complete chain exists, SymPy raises `ValueError`. Check which link
  (position, velocity or angular velocity) is missing.
- If several paths exist, the points defined most directly relative to this one
  are used.
- SymPy does **not** check that your definitions are mutually consistent.
  Contradictory positions and velocities can give wrong answers silently.

**Telling SymPy that $A$ is the origin of $B$.** Without any velocity for $A$ in
$B$, `P.vel(B)` fails:

```python
# P.vel(B) raises ValueError because B has no velocity for P yet.
A.set_vel(B, 0)  # A is the origin of B, so it is at rest in B
print(P.vel(B))  # x'*B.x + y'*B.y, now computed automatically
```

(Equivalently, `P.set_vel(B, P.pos_from(A).dt(B))`.)

**`v1pt_theory`** applies the one-point formula explicitly: `P.v1pt_theory(A, N,
B)` returns
$\mathbf v^{A/N}+\mathbf v^{P/B}+\boldsymbol\omega^{B/N}\times\mathbf r^{P/A}$
and stores it. It requires
`P.vel(B)` and `A.vel(N)` to be known already.

### 4.5 Worked example: fixed offset

Take $\mathbf r^{A/O}=3\hat{\mathbf n}_x+2\hat{\mathbf n}_y$ (constant, so $A$
is at rest in $N$ ) and
$\mathbf r^{P/A}=x_1\hat{\mathbf b}_x+y_1\hat{\mathbf b}_y$ . Then, in the $N$
basis,

$$\mathbf r^{P/O}=(3+x_1\cos\theta-y_1\sin\theta)\,\hat{\mathbf
n}_x+(2+x_1\sin\theta+y_1\cos\theta)\,\hat{\mathbf n}_y$$

and, since $\mathbf v^{A/N}=\mathbf 0$,

$$\mathbf v^{P/N}=(\dot x_1-\dot\theta y_1)\hat{\mathbf b}_x+(\dot
y_1+\dot\theta x_1)\hat{\mathbf b}_y$$

```python
import sympy as sp
import sympy.physics.mechanics as me

theta, x1, y1 = me.dynamicsymbols("theta x1 y1")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])

O = me.Point("O"); O.set_vel(N, 0)
A = O.locatenew("A", 3*N.x + 2*N.y)
A.set_vel(N, A.pos_from(O).dt(N))     # zero: A is fixed in N
A.set_vel(B, 0)                        # A is the origin of B

P = A.locatenew("P", x1*B.x + y1*B.y)

r_PO = P.pos_from(O).express(N).simplify()
v_PN = P.vel(N)

# Independent check using the transport (relative-velocity) formula:
v_formula = A.vel(N) + P.vel(B) + B.ang_vel_in(N).cross(P.pos_from(A))
check = (v_PN - v_formula).express(N).simplify()

print("r_PO in N:", r_PO)
print("v_PN in B:", v_PN.express(B).simplify())
print("check (zero):", check)
```

`P.vel(N)` is itself built from differentiating a position vector in $N$, so
comparing it with $d/dt$ of the total position is nearly the same calculation
twice. The transport formula is the genuinely independent route.

### 4.6 Linear momentum: two separate choices

For a particle of constant mass $m$:

$$\mathbf p^{P/N}=m\,\mathbf v^{P/N},\qquad \mathbf p^{P/B}=m\,\mathbf v^{P/B}$$

These differ because the velocities differ. Separately, `p.express(N)` and
`p.express(B)` only change the **basis** used to write one and the same vector,
whereas `linear_momentum(N)` versus `linear_momentum(B)` selects **different
observers**.

```python
m = sp.symbols("m", positive=True)
pa = me.Particle("pa", P, m)

p_N = pa.linear_momentum(N)
p_B = pa.linear_momentum(B)

# Compact when coordinates live in B:
print("p_N in B basis:", p_N.express(B).simplify())
# Cartesian components in N:
print("p_N in N basis:", p_N.express(N).simplify())
print("p_B in B basis:", p_B.express(B).simplify())   # m*(x1' B.x + y1' B.y)
```

**Newton's second law uses the inertial frame.** With $N$ inertial,

$$\sum\mathbf F=\frac{{}^Nd\,\mathbf p^{P/N}}{dt}=m\,\mathbf a^{P/N}$$

You may express this in the $B$ basis, but the derivative stays ${}^N d/dt$. Do
**not** write $\sum\mathbf F={}^Bd\mathbf p^{P/B}/dt$ without the extra terms of
4.8.

### 4.7 Worked example: moving origin, polar coordinates in $B$

```python
import sympy as sp
import sympy.physics.mechanics as me

x_A, y_A, theta, r, phi = me.dynamicsymbols("x_A y_A theta r phi")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])

O = me.Point("O"); O.set_vel(N, 0)
A = O.locatenew("A", x_A*N.x + y_A*N.y)
A.set_vel(N, A.pos_from(O).dt(N))
A.set_vel(B, 0)

P = A.locatenew("P", r*(sp.cos(phi)*B.x + sp.sin(phi)*B.y))

r_OP = P.pos_from(O)
v_P_B = P.pos_from(A).dt(B)
v_P_N = r_OP.dt(N)

print(me.express(r_OP, N).applyfunc(sp.trigsimp))
print(v_P_B.express(B).applyfunc(sp.trigsimp))
print(v_P_N.express(B).applyfunc(sp.trigsimp))

v_formula = A.vel(N) + v_P_B + B.ang_vel_in(N).cross(P.pos_from(A))
print((v_P_N - v_formula).express(B).applyfunc(sp.trigsimp))   # zero
```

In $\mathbf v^{P/N}$ expressed in $B$: $\dot r,\dot\phi$ come from motion in
$B$, $\dot\theta$ from the rotation of $B$, and $\dot x_A,\dot y_A$ from the
translation of $A$ (rotated into $B$ through $\cos\theta,\sin\theta$).

### 4.8 Acceleration in a translating, rotating frame

Velocity has three contributions. Acceleration has five:

$$\boxed{\mathbf a^{P/N}=\mathbf a^{A/N}+\mathbf
a^{P/B}+2\,\boldsymbol\omega^{B/N}\times\mathbf
v^{P/B}+\boldsymbol\alpha^{B/N}\times\mathbf
r^{P/A}+\boldsymbol\omega^{B/N}\times(\boldsymbol\omega^{B/N}\times\mathbf
r^{P/A})}$$

where $\boldsymbol\alpha^{B/N}={}^Nd\boldsymbol\omega^{B/N}/dt$.

- **Term: $\mathbf a^{A/N}$**
- **Meaning:** Acceleration of the moving origin
- **Term: $\mathbf a^{P/B}$**
- **Meaning:** Acceleration of $P$ relative to $B$
- **Term: $2\boldsymbol\omega\times\mathbf v^{P/B}$**
- **Meaning:** Coriolis: frame rotates and particle moves in it
- **Term: $\boldsymbol\alpha\times\mathbf r^{P/A}$**
- **Meaning:** Tangential: angular velocity of $B$ changing
- **Term: $\boldsymbol\omega\times(\boldsymbol\omega\times\mathbf r^{P/A})$**
- **Meaning:** Centripetal

For constant rotation $\boldsymbol\alpha=\mathbf 0$ but the centripetal term
remains. If $B$ does not rotate, all three rotational terms vanish.

Verify against direct differentiation (continuing from 4.7):

```python
a_direct = P.pos_from(O).dt(N).dt(N)

omega = B.ang_vel_in(N)
alpha = omega.dt(N)
a_P_B = P.pos_from(A).dt(B).dt(B)

a_formula = (A.acc(N) + a_P_B + 2*omega.cross(v_P_B)
             + alpha.cross(P.pos_from(A))
             + omega.cross(omega.cross(P.pos_from(A))))

print((a_direct - a_formula).express(N).applyfunc(sp.trigsimp))   # zero
```

### 4.9 Modelling checklist

1. Choose the inertial frame (the one used for Newton's laws).
2. Create the frames; define orientations and angular velocities.
3. Create a `Point` for each origin and particle.
4. Define position vectors, being clear which point each is measured from.
5. Give moving origins a velocity in the inertial frame (`A.set_vel(N, ...)`)
   and state that $A$ is at rest in $B$ (`A.set_vel(B, 0)`).
6. Describe relative motion by differentiating relative position with `.dt(B)`.
7. Get inertial velocity from `P.vel(N)` or from the relative-velocity equation.
8. Check with an independent calculation and simplify the difference to zero.
9. Use `m * P.vel(N)` for Newtonian momentum.
10. Compute the inertial acceleration before applying $\sum\mathbf F=m\mathbf a$
    .

### 4.10 Main lessons

- A `ReferenceFrame` gives orientation; a `Point` gives location.
- A velocity depends on the observing frame; `.dt(F)` and `.express(F)` do
  different things.
- Translation and rotation of $B$ both contribute to velocity observed in $N$.
- `Point.vel` follows the point graph, adding neighbour velocity to the
  differentiated position. The modeller is responsible for consistent
  definitions.
- Momentum from `P.vel(B)` is not momentum from `P.vel(N)`; Newton's law needs
  the inertial-frame quantity.
- Use independent symbolic checks to catch sign errors and missing terms.

**Exercise:** make $x,y$ constant so $P$ is fixed in $B$ . Show
$\mathbf v^{P/B}=\mathbf 0$ , then separate the contributions to
$\mathbf v^{P/N}$ from
translation of $A$ and rotation of $B$.

---

## 5. Checking the rotational formulas in SymPy

**Polar kinematics (2.1, 2.3, 2.6).** The frame `R` rotates with the polar
angle, so `R.x` is $\hat{\mathbf e}_r$ and `R.y` is $\hat{\mathbf e}_\theta$.

```python
import sympy as sp
import sympy.physics.mechanics as me

th, r = me.dynamicsymbols("theta r")
N = me.ReferenceFrame("N")
R = N.orientnew("R", "Axis", [th, N.z])
O = me.Point("O"); O.set_vel(N, 0)
P = O.locatenew("P", r*R.x)

# unit-vector derivatives
assert (R.x.dt(N) - th.diff()*R.y).simplify() == 0
assert (R.y.dt(N) + th.diff()*R.x).simplify() == 0

# velocity and acceleration components
v = P.pos_from(O).dt(N)
a = v.dt(N)
print(v.to_matrix(R).applyfunc(sp.simplify).T)   # [r', r*theta', 0]
# [r'' - r*theta'^2, r*theta'' + 2*r'*theta', 0]
print(a.to_matrix(R).applyfunc(sp.simplify).T)
```

**Moments of inertia and the parallel-axis theorem (3.2).**

```python
import sympy as sp

m, L, a, s, x, ph, th_ = sp.symbols("m L a s x phi theta_", positive=True)

# thin rod (linear density m/L)
I_cm  = sp.integrate(x**2 * m/L, (x, -L/2, L/2))
I_end = sp.integrate(x**2 * m/L, (x, 0, L))
# Expected: m*L**2/12, m*L**2/3, 0
print(I_cm, I_end, sp.simplify(I_end - (I_cm + m*(L/2)**2)))

# solid disc of radius a, axis through centre, perpendicular to disc
print(sp.integrate(s**2 * m/(sp.pi*a**2) * 2*sp.pi*s, (s, 0, a)))   # a**2*m/2

# solid sphere of radius a, axis z through centre
rho = 3*m/(4*sp.pi*a**3)
print(sp.integrate(rho*(s*sp.sin(ph))**2 * s**2*sp.sin(ph),
                   (th_, 0, 2*sp.pi), (ph, 0, sp.pi), (s, 0, a)))   # 2*a**2*m/5
```

**$H_z=I\omega_z$, $K=\tfrac12I\omega_z^2$ and $\tau_z=I\alpha_z$ for particles
in rigid rotation (3.3, 3.4).**

```python
import sympy as sp
import sympy.physics.mechanics as me

th = me.dynamicsymbols("theta")
N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [th, N.z])
O = me.Point("O"); O.set_vel(N, 0)

ms = sp.symbols("m1:4", positive=True)
rs = sp.symbols("r1:4", positive=True)

parts = []
for i, (mi, ri) in enumerate(zip(ms, rs), start=1):
    # Fixed in B at distance ri from the axis:
    Pi = O.locatenew(f"P{i}", ri*B.x)
    Pi.set_vel(N, Pi.pos_from(O).dt(N))
    parts.append(me.Particle(f"p{i}", Pi, mi))

I = sum(mi*ri**2 for mi, ri in zip(ms, rs))
H_z = me.angular_momentum(O, N, *parts).dot(N.z)
K = me.kinetic_energy(N, *parts)

print(sp.simplify(H_z - I*th.diff()))                 # 0   (H_z = I*omega_z)
print(sp.simplify(K - I*th.diff()**2/2))              # 0   (K = I*omega_z^2/2)
t = me.dynamicsymbols._t
# Zero: tau_z = dH_z/dt = I*alpha_z
print(sp.simplify(H_z.diff(t) - I*th.diff(t, 2)))
```

---

## 6. Quick-reference formulas

### 6.1 Polar coordinates and angular kinematics

| Quantity | Formula | Condition | Units |
|---|---|---|---|
| Position | $\mathbf r=r\hat{\mathbf e}_r$ | Constant radius | m |
| Unit vectors | $\dot{\hat{\mathbf e}}_r=\omega_z\hat{\mathbf e}_\theta$ | | |
| | $\dot{\hat{\mathbf e}}_\theta=-\omega_z\hat{\mathbf e}_r$ | | |
| | Use $\omega_z=\dot\theta$ | | s$^{-1}$ |
| Angular velocity | $\omega_z=\dot\theta$ | Fixed axis | rad/s |
| | $\boldsymbol\omega=\omega_z\hat{\mathbf k}$ | | |
| Ang. accel. | $\alpha_z=\dot\omega_z=\ddot\theta$ | Fixed axis | rad/s$^2$ |
| | $\boldsymbol\alpha=\alpha_z\hat{\mathbf k}$ | | |
| Speeding up/down | $\omega_z\alpha_z>0$ / $<0$ | Sign test | none |
| Integrals | $\omega_z=\omega_{z,0}+\int\alpha_z dt'$ | General | rad/s |
| | $\theta=\theta_0+\int\omega_z dt'$ | | rad |

### 6.2 Circular and uniform circular motion

| Quantity | Formula | Condition | Units |
|---|---|---|---|
| Velocity | $\mathbf v=r\omega_z\hat{\mathbf e}_\theta$ | Circle | m/s |
| | $\mathbf v=\boldsymbol\omega\times\mathbf r$ | | |
| Tangential acceleration | $a_\theta=r\alpha_z$ | Circle | m/s$^2$ |
| Radial acceleration | $a_r=-r\omega_z^2=-v_\theta^2/r$ | Inward | m/s$^2$ |
| Centripetal magnitude | $r\omega^2=v^2/r$ | Uniform | m/s$^2$ |
| | $r\omega^2=4\pi^2rf^2=4\pi^2r/T^2$ | | |
| Speed | $v=r\omega$ | Uniform | m/s |
| Period, frequency | $T=2\pi/\omega$ | Uniform | s |
| | $f=1/T=\omega/2\pi,\ fT=1$ | | Hz, 1 |

### 6.3 Constant angular acceleration

| Quantity | Formula | Units |
|---|---|---|
| Angular velocity | $\omega_z=\omega_{z,0}+\alpha_zt$ | rad/s |
| Angular position | $\theta=\theta_0+\omega_{z,0}t$ | rad |
| | $+\tfrac12\alpha_zt^2$ | |
| Timeless | $\omega_z^2=\omega_{z,0}^2$ | rad$^2$/s$^2$ |
| | $+2\alpha_z(\theta-\theta_0)$ | |
| Average velocity | $\theta-\theta_0=\tfrac12(\omega_{z,0}+\omega_z)t$ | rad |

### 6.4 Variable-radius planar motion

| Quantity | Formula | Units |
|---|---|---|
| Velocity | $\mathbf v=\dot r\hat{\mathbf e}_r$ | m/s |
| | $+r\dot\theta\hat{\mathbf e}_\theta$ | |
| Radial acceleration | $a_r=\ddot r-r\dot\theta^2$ | m/s$^2$ |
| Tangential accel. | $a_\theta=r\ddot\theta+2\dot r\dot\theta$ | m/s$^2$ |

### 6.5 Torque, inertia, energy

| Quantity | Formula | Condition | Units |
|---|---|---|---|
| Torque | $\boldsymbol\tau_S$ | Pivot $S$ | N m |
| | $=\mathbf r_{S,P}\times\mathbf F_P$ | | |
| | $\tau=rF\sin\phi=r_\perp F=rF_\perp$ | | |
| Net torque | $\boldsymbol\tau^{\text{net}}_S$ | Central forces | N m |
| | $=\boldsymbol\tau^{\text{ext}}_S$ | | |
| Equation of motion | $\tau^{\text{ext}}_{S,z}=I_S\alpha_z$ | Fixed | N m |
| Moment $I$ | $I_S=\sum\Delta m_jr_{\perp,j}^2$ | Through $S$ | kg m$^2$ |
| | $I_S=\int r_\perp^2dm$ | | |
| Rod (centre, end) | $\tfrac1{12}mL^2,\ \tfrac13mL^2$ | Perp. | kg m$^2$ |
| Disc / cylinder | $\tfrac12mR^2$ | Symmetry axis | kg m$^2$ |
| Sphere | $\tfrac25mR^2$ | Through centre | kg m$^2$ |
| Parallel axis | $I_S=I_{\text{cm}}+md^2$ | Parallel axes | kg m$^2$ |
| Kinetic energy | $K_{\text{rot}}=\tfrac12I_S\omega_z^2$ | Fixed axis | J |
| Work | $W_{\text{rot}}=\int\tau_{S,z}d\theta$ | Constant $I_S$ | J |
| | $W_{\text{rot}}=\Delta K_{\text{rot}}$ | | |
| Power | $P_{\text{rot}}=\tau_{S,z}\omega_z$ | Fixed axis | W |
