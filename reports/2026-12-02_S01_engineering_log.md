# AEGIS Engineering Log — Session 01

**Date:** 2026-12-02  
**Duration:** approximately 60 minutes (reported by the researcher)  
**Status:** Hand calculation and sketch completed; physical experiment not started.

## Objective

Understand how a straight tendon line between an upper-arm anchor and a forearm attachment creates elbow torque in a simplified 2D model. Distinguish *anchor offset* from *effective moment arm*.

## Original handwritten notes

![AEGIS S01 handwritten free-body sketch and calculation](2026-12-02_S01_elbow_torque_notes.png)

## Model assumptions

- Elbow rotation center: `O = (0, 0) m`
- Upper-arm anchor: `A = (-0.12, 0.025) m`
- Forearm attachment: `P = (0.10, 0) m`
- Ideal straight, taut cable of tension `T = 20 N`
- Cable force on the **forearm** acts at `P` toward `A`.
- 2D planar rigid-body geometry; ignores friction, soft-tissue motion, cable routing hardware, gravity, and human-muscle forces.

## Hand calculation

Direction from `P` to `A`:

`d = A - P = (-0.22, 0.025) m`

Effective moment arm (the perpendicular distance from `O` to the cable's line of action):

`r_eff = |P_x d_y - P_y d_x| / ||d||`

`r_eff = (0.10 * 0.025) / sqrt(0.22^2 + 0.025^2)`

`r_eff = 0.011291 m = 11.29 mm`

Torque about the elbow axis:

`tau_z = (P_x * F_y) - (P_y * F_x) = +T * r_eff = +0.2258 N m`

The **positive sign** depends on the specified coordinates and rotation convention. `0.2258 N m` is the model prediction, **not an experimentally measured assistive torque**.

## What I learned

- A 25 mm anchor height does not automatically produce a 25 mm effective moment arm.
- Only the component of force perpendicular to the joint radius generates elbow torque.
- Forces also act on the upper-arm anchor in the opposite direction; a wearable design must transmit these reactions into its supporting interfaces.

## Small correction to the force diagram

Label the `20 N` **force applied at P toward A** as the forearm cable force. Label the equal-and-opposite force applied at A toward P as the upper-arm cable reaction. Both loads matter for later wearable interface design.

## Next experiment — simulation, not hardware

Keep A_x = -0.12 m and P = (0.10, 0) m. Change the height A_y from 25 mm to **35 mm**, and recompute the moment arm and torque at 20 N. Then extend the model across elbow angles to see how the torque changes with posture.

## Researcher's own notes (fill in personally)

- Why I think this matters for AEGIS:
- One uncertainty in my diagram:
- One question I want to test next:

## Data integrity

Hand calculations and any future computer-generated values must remain labeled as **theoretical/simulated** until independently validated by a physical test bench.
