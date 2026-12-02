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

## 3. Coordinate system and idealized assumptions

- Elbow rotation center: **O = (0, 0) m**.
- Upper-arm reference point: **A = (-0.120, 0.025) m**.
- Forearm attachment point at 0°: **P(0°) = (0.100, 0) m**.
- The forearm is treated as a rigid planar link rotating counterclockwise about O.
- The force applied at P is directed from P toward A. For the torque calculations, tension **T is prescribed**, regardless of joint angle.
- This model ignores friction, pulley wrap, slack, compliance, actuator limitations, gravity, and human soft-tissue movement. It is not a validated exoskeleton design.

The general forearm attachment coordinates are

\[
P(\theta)=(0.10\cos\theta,\ 0.10\sin\theta)\ \mathrm{m}.
\]

Let \(\mathbf d(\theta)=A-P(\theta)\) and \(L(\theta)=\|\mathbf d(\theta)\|\). The cable / external-force direction is \(\hat{\mathbf u}=\mathbf d/L\). The signed torque about O is

\[
\tau_z(\theta)=\left(P_x\frac{d_y}{L}-P_y\frac{d_x}{L}\right)T.
\]

The signed effective moment arm is \(r_{\mathrm{eff}}=\tau_z/T\). Its magnitude is the perpendicular distance from O to the force's line of action.

## 4. Hand-calculation results, independently verified

| Joint angle | Assumed force | Point P (m) | P-to-A distance L (mm) | Effective moment arm (mm) | Ideal torque about O (N·m) |
|---|---:|---|---:|---:|---:|
| 0° | 20 N | (0.1000, 0.0000) | 221.416 | 11.291 | +0.2258 |
| 0° | 30 N | (0.1000, 0.0000) | 221.416 | 11.291 | +0.3387 |
| 30° | 20 N | (0.0866, 0.0500) | 208.110 | 39.234 | +0.7847 |

### Case A — 0°, 20 N

\[
\mathbf d=(-0.22,0.025)\ \mathrm m,\quad
r_{\mathrm{eff}}=\frac{0.1(0.025)}{\sqrt{0.22^2+0.025^2}}\approx0.011291\ \mathrm m.
\]

\[
\tau_z=20(0.011291)\approx+0.226\ \mathrm{N\cdot m}.
\]

### Case B — 0°, 30 N

The geometry is unchanged, so the lever arm remains 11.291 mm:

\[
\tau_z=30(0.011291)\approx+0.339\ \mathrm{N\cdot m}.
\]

### Case C — 30°, 20 N

\[
P=(0.1\cos30^\circ,0.1\sin30^\circ)=(0.086603,0.05)\ \mathrm m.
\]

\[
\mathbf d=(-0.206603,-0.025)\ \mathrm m,\quad
L\approx0.208110\ \mathrm m.
\]

\[
r_{\mathrm{eff}}=\frac{|0.086603(-0.025)-0.05(-0.206603)|}{0.208110}
\approx0.039234\ \mathrm m,
\quad \tau_z\approx+0.785\ \mathrm{N\cdot m}.
\]

Small discrepancies in handwritten rounded values are normal; the values above use more digits before rounding.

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
- Existing GitHub research baseline remains a separate document and does not need to be re-uploaded.
