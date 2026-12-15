# SymPy Mechanics: Points, Velocities and Reference Frames

## Purpose

These notes explain how SymPy represents points, reference frames, position, velocity and linear momentum. The running example uses:

- `N`: a frame treated as inertial (Newtonian) for the mechanics problem;
- `B`: a frame that can rotate and translate relative to `N`;
- `O`: a fixed point in `N`;
- `A` (or `O_prime`): the origin chosen for measurements in `B`;
- `P`: a particle whose position can change relative to `A`.

The central distinction is:

> A reference frame specifies orientation and basis directions. A point specifies a location. A velocity also specifies the frame relative to which the motion is measured.

SymPy does not decide which frame is physically inertial. That is a modelling decision made by you.

---

## 1. Reference frames and points

A `ReferenceFrame` contains three mutually perpendicular unit vectors, for example:

```python
N.x, N.y, N.z
B.x, B.y, B.z
```

It does **not** contain an origin or a position in space.

A `Point` represents a location. The position of point `P` relative to point `A` is represented by:

```python
r_PA = P.pos_from(A)
```

The vector can be expressed in either frame:

```python
r_PA_N = r_PA.express(N)
r_PA_B = r_PA.express(B)
```

These are two component descriptions of the **same geometric vector**. Changing the basis does not change the vector.

To model a frame `B` whose chosen origin is point `A`, you therefore need both:

1. a `ReferenceFrame` `B` to describe its orientation;
2. a `Point` `A` to describe the location of its origin.

The association between `A` and `B` is a modelling convention. SymPy does not automatically attach an origin to a `ReferenceFrame`.

## 2. Orienting a frame

For a frame `B` rotating about the `N.z` axis through an angle `theta(t)`:

```python
import sympy as sp
import sympy.physics.mechanics as me

theta = me.dynamicsymbols("theta")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])
```

Because `theta` is time-dependent, `orientnew` establishes the angular velocity associated with this orientation:

```python
B.ang_vel_in(N)
```

For this example,

$$
\boldsymbol{\omega}^{B/N}=\dot{\theta}\,\hat{\mathbf n}_z.
$$

You do not normally need to repeat this with:

```python
B.set_ang_vel(N, theta.diff() * N.z)
```

Doing so is redundant when the orientation has already established the same angular velocity. Use `set_ang_vel` when you need to specify angular velocity independently of the orientation definition, and ensure the two descriptions are consistent.

The rotating basis vectors are:

$$
\hat{\mathbf b}_x
=\cos\theta\,\hat{\mathbf n}_x
+\sin\theta\,\hat{\mathbf n}_y,
$$

$$
\hat{\mathbf b}_y
=-\sin\theta\,\hat{\mathbf n}_x
+\cos\theta\,\hat{\mathbf n}_y.
$$

---

## 3. Points, positions and velocities

Create a fixed point `O` and a point `A` displaced from it:

```python
O = me.Point("O")
O.set_vel(N, 0)

x_A, y_A = me.dynamicsymbols("x_A y_A")
A = O.locatenew("A", x_A*N.x + y_A*N.y)
A.set_vel(N, A.pos_from(O).dt(N))
```

The position vector is:

$$
\mathbf r^{A/O}=x_A\hat{\mathbf n}_x+y_A\hat{\mathbf n}_y.
$$

Its velocity in `N` is:

$$
\mathbf v^{A/N}
=\frac{{}^N d}{dt}\mathbf r^{A/O}
=\dot{x}_A\hat{\mathbf n}_x+\dot{y}_A\hat{\mathbf n}_y.
$$

Here `.dt(N)` means take the time derivative as observed in frame `N`. It is not the same operation as `.express(N)`, which only changes the basis used to display a vector.

### A particle moving relative to the origin of B

Let the position of particle `P` relative to `A`, described using the axes of `B`, be:

$$
\mathbf r^{P/A}=x(t)\hat{\mathbf b}_x+y(t)\hat{\mathbf b}_y.
$$

In SymPy:

```python
x, y = me.dynamicsymbols("x y")
P = A.locatenew("P", x*B.x + y*B.y)
```

The velocity relative to the moving frame `B` is obtained by differentiating the relative position in `B`:

```python
v_P_B = P.pos_from(A).dt(B)
```

Thus,

$$
\mathbf v^{P/B}
=\dot{x}\hat{\mathbf b}_x+\dot{y}\hat{\mathbf b}_y.
$$

This is the velocity an observer fixed to `B` assigns to `P`, using `A` as the origin of the relative coordinates.

---

## 4. Velocity of P observed in N

The velocity observed in `N` has three contributions:

1. translation of the chosen origin `A`;
2. motion of `P` relative to `A`, observed in `B`;
3. motion caused by the rotation of `B` relative to `N`.

The relative-velocity equation is:

$$
\boxed{
\mathbf v^{P/N}
=
\mathbf v^{A/N}
+\mathbf v^{P/B}
+\boldsymbol{\omega}^{B/N}\times\mathbf r^{P/A}
}
$$

For rotation about the positive `z` axis,

$$
\boldsymbol{\omega}^{B/N}=\dot{\theta}\hat{\mathbf b}_z.
$$

Since

$$
\hat{\mathbf b}_z\times\hat{\mathbf b}_x=\hat{\mathbf b}_y,
\qquad
\hat{\mathbf b}_z\times\hat{\mathbf b}_y=-\hat{\mathbf b}_x,
$$

the rotational contribution is:

$$
\boldsymbol{\omega}^{B/N}\times\mathbf r^{P/A}
=
-\dot{\theta}y\hat{\mathbf b}_x
+\dot{\theta}x\hat{\mathbf b}_y.
$$

Consequently,

$$
\boxed{
\mathbf v^{P/N}
=
\mathbf v^{A/N}
+(\dot{x}-\dot{\theta}y)\hat{\mathbf b}_x
+(\dot{y}+\dot{\theta}x)\hat{\mathbf b}_y
}
$$

The signs are worth checking: the `x` component receives `-theta_dot*y`, while the `y` component receives `+theta_dot*x`.

### Why subtracting the origin velocity is not enough

In general,

$$
\mathbf v^{P/B}
\ne
\mathbf v^{P/N}-\mathbf v^{A/N}.
$$

Instead,

$$
\boxed{
\mathbf v^{P/B}
=
\mathbf v^{P/N}
-\mathbf v^{A/N}
-\boldsymbol{\omega}^{B/N}\times\mathbf r^{P/A}
}
$$

Subtracting only the origin velocity works if `B` does not rotate relative to `N` (or if the rotational cross-product happens to be zero).

A useful limiting check: if `P` is fixed in `B`, then `x` and `y` are constant and `v_P_B = 0`. Nevertheless, `P` can have a non-zero velocity in `N` because `A` may translate and `B` may rotate.

---

## 5. How `Point.vel(frame)` works

A point's velocity in a particular frame can be stored explicitly:

```python
P.set_vel(N, some_vector)
P.vel(N)
```

`Point.vel(frame)` is more than a passive lookup. If the requested velocity has not already been stored, SymPy can attempt to calculate it from the network of points connected by known relative position vectors and velocities.

Conceptually, it:

1. checks whether the velocity is already known;
2. searches connected points for a point with a known velocity in the requested frame;
3. differentiates the connecting position vector in that frame;
4. stores the calculated result for later use.

For example, if `A.vel(N)` is known and `P` is connected to `A` by a position vector, SymPy may calculate `P.vel(N)` without first being given `P.vel(B)`.

Important cautions:

- The necessary position, velocity and angular-velocity relationships must be defined.
- If SymPy cannot find a suitable chain, it raises a `ValueError`.
- If there are multiple possible paths, SymPy follows its point-graph rules; do not rely on this to resolve inconsistent models.
- SymPy does not guarantee that all the positions and velocities you have entered are physically self-consistent. Contradictory definitions can produce incorrect results.
- A velocity in `N` and a velocity in `B` are different observer-relative quantities. Calculating one does not mean you have explicitly defined the other.

For a transparent mechanics model, it is often helpful to set the important relative velocities explicitly and then use `Point.vel` to retrieve or check the inertial-frame velocities.

### `dt(frame)` and `express(frame)` are different

- `vector.dt(N)` differentiates the vector as observed in `N`.
- `vector.express(B)` rewrites the same vector using the basis vectors of `B`.

For example, `P.vel(N).express(B)` is the **N-observed velocity**, written using B's axes. It is not the same quantity as `P.vel(B)`.

---

## 6. Position and velocity of P in the original fixed-offset example

Suppose:

$$
\mathbf r^{A/O}=3\hat{\mathbf n}_x+2\hat{\mathbf n}_y,
\qquad
\mathbf r^{P/A}=x_1\hat{\mathbf b}_x+y_1\hat{\mathbf b}_y.
$$

The total position is:

$$
\mathbf r^{P/O}
=
3\hat{\mathbf n}_x+2\hat{\mathbf n}_y
+x_1\hat{\mathbf b}_x+y_1\hat{\mathbf b}_y.
$$

Expressing this in the `N` basis gives:

$$
\boxed{
\begin{aligned}
\mathbf r^{P/O}
={}&(3+x_1\cos\theta-y_1\sin\theta)\hat{\mathbf n}_x\\
&+(2+x_1\sin\theta+y_1\cos\theta)\hat{\mathbf n}_y.
\end{aligned}
}
$$

Since `A` is fixed in this particular example, `v_A_N = 0`. The velocity is:

$$
\boxed{
\mathbf v^{P/N}
=(\dot{x}_1-\dot{\theta}y_1)\hat{\mathbf b}_x
+(\dot{y}_1+\dot{\theta}x_1)\hat{\mathbf b}_y
}
$$

If `A` were moving, its velocity would need to be added.

### SymPy calculation and independent check

```python
import sympy as sp
import sympy.physics.mechanics as me

theta, x1, y1 = me.dynamicsymbols("theta x1 y1")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])

O = me.Point("O")
O.set_vel(N, 0)

A = O.locatenew("A", 3*N.x + 2*N.y)
A.set_vel(N, A.pos_from(O).dt(N))

P = A.locatenew("P", x1*B.x + y1*B.y)
P.set_vel(B, P.pos_from(A).dt(B))

r_PO_N = P.pos_from(O).express(N).simplify()
v_P_N = P.vel(N).express(N).simplify()

# Independent route: differentiate the total position in N.
v_check = (P.pos_from(O).dt(N) - P.vel(N)).express(N).simplify()

print("Position P from O, in N:", r_PO_N)
print("Velocity P in N:", v_P_N)
print("Check (should be zero):", v_check)
```

The check compares two routes to the same inertial velocity:

- obtain the velocity from the point-velocity relationships;
- differentiate the total position vector in `N`.

A zero vector confirms that the two calculations agree.

---

## 7. Linear momentum: choosing the velocity frame

For a particle of constant mass `m`, linear momentum relative to frame `N` is:

$$
\boxed{\mathbf p^{P/N}=m\mathbf v^{P/N}}
$$

Momentum relative to frame `B` is:

$$
\boxed{\mathbf p^{P/B}=m\mathbf v^{P/B}}
$$

These are generally different momentum vectors because the velocities are different.

There is a second, separate choice: the basis used to express a vector. For example:

```python
p_N_in_N = p_N.express(N)
p_N_in_B = p_N.express(B)
```

Both expressions describe the same momentum `p_N`; only the components and unit vectors used to write it have changed.

By contrast:

```python
p_N = pa.linear_momentum(N)
p_B = pa.linear_momentum(B)
```

requests momentum based on two different observer-relative velocities.

### Newton's second law: use the inertial-frame momentum

If `N` is the inertial frame for the problem, Newton's second law is:

$$
\boxed{
\sum\mathbf F
=
\frac{{}^N d\mathbf p^{P/N}}{dt}
=
m\mathbf a^{P/N}
}
$$

You may express this equation in the `B` basis if that makes the algebra easier. The derivative is still the derivative in `N`.

Do **not** replace this equation with

$$
\sum\mathbf F=\frac{{}^B d\mathbf p^{P/B}}{dt}
$$

without adding the appropriate terms for the translating and rotating frame. The latter is not the ordinary inertial-frame form of Newton's second law.

For reference, if `B` has origin `A`, angular velocity `omega`, and angular acceleration `alpha` relative to inertial frame `N`, the inertial acceleration can be written:

$$
\begin{aligned}
\mathbf a^{P/N}={}&\mathbf a^{A/N}
+\mathbf a^{P/B}
+2\boldsymbol{\omega}^{B/N}\times\mathbf v^{P/B}\\
&+\boldsymbol{\alpha}^{B/N}\times\mathbf r^{P/A}
+\boldsymbol{\omega}^{B/N}\times
  (\boldsymbol{\omega}^{B/N}\times\mathbf r^{P/A}).
\end{aligned}
$$

This is why a force calculation made entirely in a rotating frame needs extra care.

### SymPy momentum example

```python
import sympy as sp
import sympy.physics.mechanics as me

theta, x, y = me.dynamicsymbols("theta x y")
m = sp.symbols("m", positive=True)

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])

O = me.Point("O")
O.set_vel(N, 0)

A = O.locatenew("A", 3*N.x + 2*N.y)
A.set_vel(N, A.pos_from(O).dt(N))

P = A.locatenew("P", x*B.x + y*B.y)
P.set_vel(B, P.pos_from(A).dt(B))

pa = me.Particle("pa", P, m)

p_N = pa.linear_momentum(N)
p_B = pa.linear_momentum(B)

print("Momentum relative to N, in B basis:", p_N.express(B).simplify())
print("Momentum relative to N, in N basis:", p_N.express(N).simplify())
print("Momentum relative to B, in B basis:", p_B.express(B).simplify())
print("Momentum relative to B, in N basis:", p_B.express(N).simplify())
```

---

## 8. A complete translating-and-rotating frame example

This example allows the origin `A` to translate, frame `B` to rotate, and particle `P` to move in polar coordinates relative to `A`.

```python
import sympy as sp
import sympy.physics.mechanics as me

x_A, y_A = me.dynamicsymbols("x_A y_A")
theta = me.dynamicsymbols("theta")
r, phi = me.dynamicsymbols("r phi")

N = me.ReferenceFrame("N")
B = N.orientnew("B", "Axis", [theta, N.z])

O = me.Point("O")
O.set_vel(N, 0)

A = O.locatenew("A", x_A*N.x + y_A*N.y)
A.set_vel(N, A.pos_from(O).dt(N))

P = A.locatenew(
    "P",
    r*(sp.cos(phi)*B.x + sp.sin(phi)*B.y)
)

# Relative velocity observed in B.
v_P_B = P.pos_from(A).dt(B)
P.set_vel(B, v_P_B)

# Total position and inertial velocity.
r_OP = P.pos_from(O)
v_P_N = r_OP.dt(N)

print("Position P from O, in N:")
print(r_OP.express(N).applyfunc(sp.trigsimp))

print("Velocity relative to A, observed in B:")
print(v_P_B.express(B).applyfunc(sp.trigsimp))

print("Velocity observed in N, expressed in B:")
print(v_P_N.express(B).applyfunc(sp.trigsimp))

# Compare with the relative-velocity equation.
v_formula = (
    A.vel(N)
    + v_P_B
    + B.ang_vel_in(N).cross(P.pos_from(A))
)
print("Difference from relative-velocity formula:")
print((v_P_N - v_formula).express(B).applyfunc(sp.trigsimp))
```

The final difference should simplify to zero. The inertial velocity contains contributions from:

- `x_A_dot` and `y_A_dot`: translation of the origin;
- `r_dot` and `phi_dot`: motion of `P` relative to `A`;
- `theta_dot`: rotation of `B`.

---

## 9. Acceleration in multiple frames

Velocity has three contributions. Acceleration has five:

$$
\boxed{
\begin{aligned}
\mathbf a^{P/N}={}&
\underbrace{\mathbf a^{A/N}}_{\text{origin translation}}
+\underbrace{\mathbf a^{P/B}}_{\text{relative acceleration}}\\
&+\underbrace{2\boldsymbol{\omega}^{B/N}\times
\mathbf v^{P/B}}_{\text{Coriolis acceleration}}\\
&+\underbrace{\boldsymbol{\alpha}^{B/N}\times
\mathbf r^{P/A}}_{\text{tangential rotational acceleration}}\\
&+\underbrace{\boldsymbol{\omega}^{B/N}\times
(\boldsymbol{\omega}^{B/N}\times\mathbf r^{P/A})}_{\text{centripetal acceleration}}.
\end{aligned}
}
$$

where

$$
\boldsymbol{\alpha}^{B/N}
=\frac{{}^N d}{dt}\boldsymbol{\omega}^{B/N}.
$$

The five contributions are:

| Term | Physical meaning |
|---|---|
| `a_A_N` | Acceleration of the moving origin `A` |
| `a_P_B` | Acceleration of `P` relative to `B` |
| `2 omega cross v_P_B` | Coriolis acceleration, present when the frame rotates and the particle moves relative to it |
| `alpha cross r_PA` | Tangential contribution due to changing angular velocity |
| `omega cross (omega cross r_PA)` | Centripetal contribution due to rotation |

For planar rotation with constant angular speed, `alpha = 0`, but the centripetal term remains. If the frame does not rotate, both rotational terms and the Coriolis term vanish.

### SymPy check of the acceleration equation

The safest way to verify an acceleration calculation is to calculate the inertial acceleration directly from the total position, then compare it with the five-term expression.

```python
a_P_N_direct = P.pos_from(O).dt(N).dt(N)

omega = B.ang_vel_in(N)
alpha = omega.dt(N)

a_P_B = P.pos_from(A).dt(B).dt(B)

a_P_N_formula = (
    A.acc(N)
    + a_P_B
    + 2*omega.cross(v_P_B)
    + alpha.cross(P.pos_from(A))
    + omega.cross(omega.cross(P.pos_from(A)))
)

acceleration_check = (
    a_P_N_direct - a_P_N_formula
).express(N).applyfunc(sp.trigsimp)

print("Acceleration check (should be zero):", acceleration_check)
```

This is a useful verification exercise, not a substitute for understanding what each term represents.

---

## 10. Practical modelling checklist

When setting up a mechanics problem involving more than one frame:

1. **Choose the inertial frame.** Decide which frame will be used for Newton's laws.
2. **Create the reference frames.** Define their orientations and angular velocities.
3. **Create the points.** Represent each relevant origin and particle with a `Point`.
4. **Define position vectors.** Make clear which point each position vector is measured from.
5. **Define the origin velocity.** For a moving origin `A`, specify `A.set_vel(N, ...)`.
6. **Define relative motion.** For a particle attached to or moving in `B`, differentiate its position relative to `A` using `.dt(B)`.
7. **Obtain inertial velocity.** Use the relative-velocity equation or differentiate the total position in `N`.
8. **Check the result.** Compare independent calculations and simplify their difference.
9. **Calculate momentum in the inertial frame.** Use `m * P.vel(N)` for Newtonian linear momentum.
10. **Calculate acceleration before applying Newton's second law.** Include translation, relative, Coriolis, tangential and centripetal contributions where applicable.

## 11. Main lessons

- A `ReferenceFrame` gives orientation; a `Point` gives location.
- A point's velocity depends on the frame in which it is observed.
- `.dt(frame)` and `.express(frame)` perform different operations.
- A moving and rotating frame contributes both translation and rotation to the observed velocity.
- Subtracting the origin velocity alone does not remove the rotational contribution.
- Momentum based on `P.vel(B)` is not the same as momentum based on `P.vel(N)`.
- For Newton's second law, use the inertial-frame acceleration or momentum derivative.
- SymPy can calculate point velocities through its connected-point graph, but the modeller remains responsible for consistent definitions.
- Use independent symbolic checks to catch sign errors and missing terms.

**Suggested next exercise:** Set `x` and `y` constant so that `P` is fixed in `B`. Show that `v_P_B = 0`, then calculate `v_P_N` and identify separately the contribution from translation of `A` and rotation of `B`.
