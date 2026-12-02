# AEGIS — Engineering Report S01

**Date:** 2026-12-02  
**Project:** AEGIS — Upper-Limb Augmentation  
**Stage:** V1, planar elbow tendon geometry  
**Record type:** Analytical notebook and theoretical calculations (not hardware measurements)  
**Status:** Completed initial hand calculations; experiments and code validation are future work.

## 1. Objective

Establish the basic geometry and torque calculation for a simplified one-degree-of-freedom elbow testbed. Distinguish an *externally applied force directed toward A* from a *physical tendon attached at A*. Understand why cable tension, cable length, and effective moment arm must be modeled separately.

## 2. Original research notes

![Original handwritten force diagram and calculations](./2026-12-02_S01_handwritten_notes.webp)

*Primary record: researcher's handwritten notes, shared on 2026-12-02. The image is retained unchanged as submitted. Numerical results below were independently checked for arithmetic consistency.*

## 3. Coordinate System and Idealized Assumptions

### 3.1 Coordinate System

The elbow is represented as a two-dimensional mechanical system.

- **O = (0, 0) m** — Elbow rotation center.
- **A = (−0.120, 0.025) m** — Upper-arm reference point defining the pulling direction.
- **P(0°) = (0.100, 0) m** — Forearm attachment point at the initial position.
- **θ** — Forearm rotation angle, measured counterclockwise from the positive x-axis.
- **T** — Applied tensile force (N).
- **L** — Straight-line distance between A and P (m).
- **r_eff** — Effective moment arm (m).
- **τ_z** — Signed torque about the elbow rotation axis (N·m).

### 3.2 Geometric Model

The forearm is modeled as a rigid link rotating around O.

The position of P changes with joint angle θ:

**P(θ) = (0.10 × cos θ, 0.10 × sin θ) m**

The vector pointing from P toward A is:

**d(θ) = A − P(θ)**

The distance between these points is:

**L(θ) = |d(θ)| = √(dₓ² + dᵧ²)**

The unit vector defining the pulling direction is:

**û = d / L**

The effective moment arm is calculated using the two-dimensional cross product:

**r_eff = (Pₓ × dᵧ − Pᵧ × dₓ) / L**

The signed torque about O is:

**τ_z = T × r_eff**

A positive torque indicates counterclockwise rotation. The magnitude |r_eff| represents the perpendicular distance between O and the force's line of action.

### 3.3 Physical Assumptions and Limitations

1. The forearm is a rigid planar link.
2. The applied force at P always points toward A.
3. Cable tension T is prescribed independently of joint angle.
4. The straight-line distance L changes as the forearm rotates.
5. Maintaining constant tension as L changes would require an appropriate external force source or an actuator capable of adjusting cable length.
6. Point A is a geometric reference in the external-pulling model. If A becomes a physical cable anchor, it must also carry a reaction load.
7. Friction, cable slack, compliance, actuator limitations, gravity, and human soft-tissue movement are excluded.

**Important:** This is an idealized geometric model, not a validated wearable exoskeleton design.

---

## 4. Hand-Calculation Results

### 4.1 Summary of Results

| Joint angle | Applied force | A–P distance | Effective moment arm | Torque |
|---|---:|---:|---:|---:|
| 0° | 20 N | 221.416 mm | 11.291 mm | +0.2258 N·m |
| 0° | 30 N | 221.416 mm | 11.291 mm | +0.3387 N·m |
| 30° | 20 N | 208.110 mm | 39.234 mm | +0.7847 N·m |

All values are theoretical results based on the prescribed-force model.

### 4.2 Case A — 0° Joint Angle, 20 N Force

**Step 1 — Determine the pulling direction**

A = (−0.120, 0.025) m

P = (0.100, 0) m

d = A − P = (−0.220, 0.025) m

**Step 2 — Calculate the distance**

L = √(0.220² + 0.025²)

**L ≈ 0.221416 m**

**Step 3 — Calculate the effective moment arm**

r_eff = (0.100 × 0.025) / 0.221416

**r_eff ≈ 0.011291 m = 11.291 mm**

**Step 4 — Calculate torque**

τ_z = 20 × 0.011291

**τ_z ≈ +0.226 N·m**

**Observation:** A 25 mm vertical anchor offset produces an effective moment arm of only approximately 11.29 mm in this configuration.

### 4.3 Case B — 0° Joint Angle, 30 N Force

The geometry remains unchanged.

r_eff = 0.011291 m

T = 30 N

τ_z = 30 × 0.011291

**τ_z ≈ +0.339 N·m**

**Observation:** Increasing the tensile force from 20 N to 30 N increases torque by 50%, provided the effective moment arm remains unchanged.

### 4.4 Case C — 30° Joint Angle, 20 N Force

**Step 1 — Calculate the new position of P**

P = (0.10 × cos 30°, 0.10 × sin 30°)

**P ≈ (0.086603, 0.050000) m**

**Step 2 — Calculate the pulling direction**

d = A − P

d = (−0.120 − 0.086603, 0.025 − 0.050000)

**d ≈ (−0.206603, −0.025000) m**

**Step 3 — Calculate the A–P distance**

L = √(0.206603² + 0.025000²)

**L ≈ 0.208110 m = 208.110 mm**

**Step 4 — Calculate the effective moment arm**

r_eff = |0.086603 × (−0.025) − 0.050000 × (−0.206603)| / 0.208110

**r_eff ≈ 0.039234 m = 39.234 mm**

**Step 5 — Calculate the torque**

τ_z = 20 × 0.039234

**τ_z ≈ +0.785 N·m**

### 4.5 Additional Finding — Cable Length Variation

At 0°:

L₀ = 221.416 mm

At 30°:

L₃₀ = 208.110 mm

Change in straight-line distance:

ΔL = L₃₀ − L₀

ΔL = 208.110 − 221.416

**ΔL ≈ −13.306 mm**

The distance between A and P decreases by approximately **13.31 mm**.

**Engineering implication:** A fixed-length, inextensible cable would become slack if initially taut at 0° and the two attachment points were allowed to move into the 30° configuration. Maintaining 20 N tension at 30° would require an appropriate active or passive tensioning mechanism.

### 4.6 Key Findings

1. Effective moment arm depends on the geometry of the force's line of action, not simply on anchor height.
2. Torque increases linearly with applied force when geometry remains constant.
3. Joint rotation changes both effective moment arm and the distance between the reference points.
4. A larger theoretical moment arm does not automatically guarantee greater practical assistance because tension may change with cable length.
5. Future AEGIS designs must account for actuator travel, tension regulation, cable slack, and the reaction-load path.

**Next research question:** How can the anchor geometry and actuator travel be optimized to provide useful torque throughout the elbow's range of motion?

## 5. Main physical insights and model correction

**Force reaction and anchoring.** If A is merely a geometric point defining the direction of an *external* pull on P, there is no applied cable force at A on the arm. The external pulling agent carries the opposite load; the hinge may also have a reaction force. In a wearable tendon attached to the upper-arm anchor A and forearm point P, the tendon pulls on *both* points; the structure/body must support the corresponding loads. These are different free-body diagrams, even though the force direction at P may initially match.

**Constant tension does not mean constant length.** A-to-P distance changes from 221.416 mm at 0° to 208.110 mm at 30°, a reduction of **13.306 mm**. The calculated 0.785 N·m at 30° therefore assumes a mechanism that can accommodate this length change **while still delivering 20 N tension**. With a fixed-length, inextensible tendon that was initially taut, the tendon would become slack at 30° rather than maintain this force (unless an additional mechanism or elastic element changes the constraints).

**Moment arm is not anchor offset.** An upper-arm anchor 25 mm above the joint center gives only 11.291 mm effective moment arm at 0° for the chosen geometry. Geometric arrangement strongly affects torque even without changing the assumed force magnitude.

**Limit of interpretation.** These are idealized force/geometry calculations, not measured assistance, muscle unloading, or evidence that a wearable device can safely produce the quoted forces.

## 6. Next session — planned, not yet completed

- Implement the 2D coordinates and cross-product formula in Python.
- Plot A-to-P distance and signed moment arm across a range of joint angles.
- Compare 25 mm and 35 mm anchor offsets, changing only one parameter at a time.
- Record assumptions about actuator take-up, slack, and the reaction-force path.
- Later: design a non-wearable, low-energy elbow test rig to validate the model.

## 7. Research integrity / file provenance

- Source: hand-drawn research notes by the project owner.
- Validation: arithmetic checked separately using the stated coordinates.
- Data type: **THEORETICAL / ANALYTICAL**; no experimental measurements taken in S01.
