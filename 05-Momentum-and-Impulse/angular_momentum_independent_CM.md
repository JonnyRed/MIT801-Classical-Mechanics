# Angular Momentum Independence in the Center of Mass Frame

Angular momentum is independent of the choice of origin in the center of mass (CM) frame because **the total linear momentum of the system is zero in that frame**.

## Mathematical Proof

Consider a system of particles with masses $m_i$, positions $\vec{r}_i$, and velocities $\vec{v}_i$ measured relative to the center of mass. The total angular momentum about the CM is:
$$\vec{L}_{\text{CM}} = \sum_{i} \vec{r}_i \times m_i \vec{v}_i$$

Now, suppose we shift the origin by a constant displacement vector $\vec{R}_0$. The new position of each particle is $\vec{r}'_i = \vec{r}_i - \vec{R}_0$, while their velocities $\vec{v}_i$ remain unchanged.

The angular momentum $\vec{L}'$ about this new origin is:
$$\vec{L}' = \sum_{i} (\vec{r}_i - \vec{R}_0) \times m_i \vec{v}_i$$

Expanding the cross product gives:
$$\vec{L}' = \sum_{i} (\vec{r}_i \times m_i \vec{v}_i) - \sum_{i} (\vec{R}_0 \times m_i \vec{v}_i)$$

Since $\vec{R}_0$ is a constant vector for all particles, we can pull it outside the summation:
$$\vec{L}' = \vec{L}_{\text{CM}} - \vec{R}_0 \times \left( \sum_{i} m_i \vec{v}_i \right)$$

The term inside the parentheses is the total linear momentum of the system ($\vec{P}_{\text{total}}$) in the CM frame. By definition of the center of mass frame, the center of mass is at rest, meaning:
$$\vec{P}_{\text{total}} = \sum_{i} m_i \vec{v}_i = 0$$

Substituting this back into the equation eliminates the second term:
$$\vec{L}' = \vec{L}_{\text{CM}} - (\vec{R}_0 \times 0) = \vec{L}_{\text{CM}}$$

## Key Takeaway

* In **any general reference frame**, changing the origin adds a term ($-\vec{R}_0 \times \vec{P}_{\text{total}}$) to the angular momentum.
* In the **CM frame**, $\vec{P}_{\text{total}} = 0$, so that extra term always vanishes regardless of where you place the origin.

## Practical Implication of CM Frame Independence

Using the fact that $\vec{P}_{\text{CM}}^{\,\prime} = \vec{0}$ in the translating center-of-mass (CM) frame saves you from having to pick a "clever" pivot point in practical problems. Whether you compute internal angular momentum about the CM itself or about any convenient point fixed to that translating frame, you get the exact same answer—and you don't have to carry an extra $\vec{r}_{\text{CM}} \times \vec{P}_{\text{total}}$ term.

Here is how that works in a concrete practical problem.

---

### Practical Problem: Rolling or Sliding Object with Internal Spin

Suppose a rigid body or two-particle system moves across a surface with its center of mass moving at velocity $\vec{v}_{\text{CM}}$ in the lab frame, while also rotating or spinning about its center of mass with angular momentum $\vec{L}_{\text{CM}}$.

Suppose you want to find the **rotational kinetic energy** or **angular momentum** of the system *relative to the center of mass* without tracking every individual particle's position relative to the CM.

#### 1. Why the CM Frame Simplifies the Calculation

In the translating CM frame (where a particle's position is $\vec{r}_i^{\,\prime}$ and its velocity is $\vec{v}_i^{\,\prime}$):

* The total linear momentum is $\vec{P}_{\text{CM}}^{\,\prime} = \sum_i m_i \vec{v}_i^{\,\prime} = \vec{0}$.
* If you pick any point $A$ on the object (for instance, a contact point or an off-center pin) and write $\vec{r}_i^{\,\prime} = \vec{r}_{i,A}^{\,\prime} + \vec{r}_{A,\text{CM}}^{\,\prime}$, expanding $\sum_i \vec{r}_i^{\,\prime} \times m_i \vec{v}_i^{\,\prime}$ gives:

$$\vec{L}_{\text{CM}} = \vec{L}_A^{\,\prime} + \vec{r}_{A,\text{CM}}^{\,\prime} \times \underbrace{\sum_i m_i \vec{v}_i^{\,\prime}}_{\vec{0}} = \vec{L}_A^{\,\prime}$$

* Because $\sum_i m_i \vec{v}_i^{\,\prime} = \vec{0}$, the shift term drops out completely.

---

### 2. Concrete Example: Two-Mass Dumbbell on Frictionless Ice

Consider two equal masses $m_1 = m_2 = m$ connected by a massless rigid rod of length $2\ell$, sliding and spinning on frictionless horizontal ice.

* In the lab frame, the CM moves with velocity $\vec{v}_{\text{CM}} = v_0 \hat{i}$, and the rod rotates in the $xy$-plane with angular speed $\omega$ about the CM.
* Relative to the CM, mass 1 is at $\vec{r}_1^{\,\prime} = (\ell\cos\theta, \ell\sin\theta, 0)$ with velocity $\vec{v}_1^{\,\prime} = (-\omega\ell\sin\theta, \omega\ell\cos\theta, 0)$, and mass 2 is at $\vec{r}_2^{\,\prime} = -\vec{r}_1^{\,\prime}$ with velocity $\vec{v}_2^{\,\prime} = -\vec{v}_1^{\,\prime}$.

#### Step A: Check Zero Total Momentum in the CM Frame

$$\vec{P}_{\text{CM}}^{\,\prime} = m\vec{v}_1^{\,\prime} + m\vec{v}_2^{\,\prime} = m\vec{v}_1^{\,\prime} - m\vec{v}_1^{\,\prime} = \vec{0}$$

#### Step B: Evaluate Angular Momentum from Two Different Origins in the CM Frame

1. **Origin at the CM:**

$$\vec{L}_{\text{CM}} = \vec{r}_1^{\,\prime} \times m\vec{v}_1^{\,\prime} + \vec{r}_2^{\,\prime} \times m\vec{v}_2^{\,\prime} = 2\left(m\ell^2\omega\right)\hat{k}$$

2. **Origin shifted to mass 1 (still in the translating CM frame):**
Relative to mass 1, $\vec{\rho}_1 = \vec{0}$ and $\vec{\rho}_2 = \vec{r}_2^{\,\prime} - \vec{r}_1^{\,\prime} = -2\vec{r}_1^{\,\prime}$, while mass 2's velocity in this translating frame is still $\vec{v}_2^{\,\prime} = -\vec{v}_1^{\,\prime}$:

$$\vec{L}_{\text{about } m_1}^{\,\prime} = \vec{0} + (-2\vec{r}_1^{\,\prime}) \times m(-\vec{v}_1^{\,\prime}) = 2\left(\vec{r}_1^{\,\prime} \times m\vec{v}_1^{\,\prime}\right) = 2m\ell^2\omega\,\hat{k}$$

Both give the exact same result, $2m\ell^2\omega\,\hat{k}$.

---

### 3. Practical Payoffs in Problem Solving

* **Decoupling Translation and Rotation in Energy:** Because $\vec{P}_{\text{CM}}^{\,\prime} = \vec{0}$, the cross-term $\vec{v}_{\text{CM}} \cdot \sum_i m_i \vec{v}_i^{\,\prime}$ vanishes when expanding kinetic energy from the lab frame:

$$T_{\text{lab}} = \frac{1}{2}M v_{\text{CM}}^2 + T_{\text{CM}}$$

You can compute translational kinetic energy of the whole mass $M$ at the CM and add the internal rotational kinetic energy $T_{\text{CM}}$ cleanly.

* **Choosing Convenient Reference Axes:** When setting up moments of inertia or checking angular momentum conservation about a moving center of mass (such as a body after an impulse or collision in free space), you don't have to worry about shifting the origin within the translating CM frame—the total angular momentum about the CM is already well-defined and origin-independent.
* **Sanity-Checking Solutions:** If you compute $\vec{L}$ in the CM frame from two different reference points (while keeping the frame non-rotating and tied to the CM's velocity) and get different answers, you immediately know either a velocity was evaluated in the wrong frame or the frame itself is rotating.

Where would you like to apply this next—for instance, to a collision problem or a rigid body rolling/sliding with friction?
