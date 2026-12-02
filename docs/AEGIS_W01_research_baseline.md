# AEGIS — Week 01 Research Baseline

**Started:** 2026-12-02  
**Phase:** V1 | Tendon-Driven Elbow Testbed  
**Evidence status:** Research plan and idealized calculations only — no hardware or human data.

## Long-term vision

AEGIS explores modular, lightweight upper-limb augmentation that can assist human movement while respecting freedom of motion and the wearer's agency. The long-term concept includes a soft–rigid hybrid design, selectively placed load-bearing interfaces, and potential shoulder–elbow coordination. These are **design goals, not demonstrated results**.

## The first narrow research question

**RQ1:** How does upper-arm cable anchor position influence the **effective elbow moment arm** across joint angles in a simplified two-link mechanism?

We start with a mechanical testbed rather than a powered device worn on a person. Later questions include friction, cuff-interface loads, passive resistance, controlled release, and intent-aware assistance.

## Falsifiable hypothesis

**H1:** In an idealized straight-cable model, increasing the upper anchor's transverse offset changes the effective moment arm, but the effective moment arm is generally **not numerically equal** to the anchor height.

A computational counterexample or a correct derivation showing equality under all tested configurations would challenge the hypothesis as worded. Bench experiments will subsequently test whether actual measured torques follow the idealized prediction.

## Minimal geometry and assumptions

- Elbow hinge is at `(0, 0)` in a **2D test rig**, not a human anatomical coordinate system.
- Upper-arm anchor A is `(-0.12 m, h)`.
- Forearm cable attachment P at elbow angle `theta` is `(0.10 cos(theta), 0.10 sin(theta))` m.
- Cable is straight, taut, massless, frictionless; force is directed from P toward A.
- Test `h = 0, 0.025, 0.050 m`, and angles `0°–120°`.
- Illustrative tension, if needed, is `T = 20 N` **only for arithmetic**; it is not a suitable human-worn force setting.

Let `u = (A-P)/||A-P||`. The signed moment arm is

`r_eff(theta) = P_x*u_y - P_y*u_x` (metres).

The idealized elbow torque is `tau(theta) = T*r_eff(theta)` (newton-metres).

At `theta = 0°`, `h = 25 mm`:

`r_eff = 0.10*(0.025/sqrt(0.22^2 + 0.025^2)) = 0.01129 m ≈ 11.29 mm`.

With illustrative `T = 20 N`, `tau ≈ 0.226 N·m`.

**Interpretation:** A 25-mm *anchor offset* does not mean a 25-mm *moment arm*. This numerical result is a model prediction, not a measured assistance effect.

## Week 01, three sessions of at least two hours

| Session | Focus | Evidence to save |
| --- | --- | --- |
| S01 (today) | Establish RQ1/H1, independently check one calculation, draw a free-body/load-path sketch, and record a commit | This edited brief + a dated engineering log |
| S02 | Run a no-extra-packages Python geometry sweep and inspect CSV outputs | Python source + clearly labelled simulated CSV |
| S03 | Compare three anchor configurations, annotate model weaknesses, and outline the first adjustable test rig | Comparison notes + hand sketch/CAD concept + log |

## Later testbench measurement plan (not this week)

Measure elbow angle, cable tension and output torque using calibrated equipment. Compare cable-free, slack, and guided-cable configurations. Record sensor uncertainty, friction and return resistance. Human-powered tensile actuation is **out of scope** for this unsupervised phase.

## Known limitations and risks

- Real cables do not remain straight and frictionless across every angle.
- A one-axis bench does not capture shoulder motion or real arm anatomy.
- Tissue deformation, cuff migration, shear/pressure, and skin contact are excluded.
- Force transmitted at attachment points produces reaction forces; a floating guide does not eliminate the need for a load path.
- The motor-off or broken-cable state needs explicit safety design before active testing.
- No powered-on-body or high-load demonstrations, climbing, suspension or jumping.

## Sources to investigate (not yet a literature review)

1. *Validation of Cable-Driven Experimental Setup to Assess Movements Made with Elbow Joint Assistance*, **Applied Sciences** 15(4), 1892 (2025): https://doi.org/10.3390/app15041892
2. *A Comprehensive Review of Elbow Exoskeletons: Classification by Structure, Actuation, and Sensing Technologies*, **Sensors** 25(14), 4263 (2025): https://doi.org/10.3390/s25144263

## Researcher's own notes (fill in after doing the work)

- **My reason for choosing upper-limb augmentation:** [write in your own words]
- **What I now understand about the difference between anchor height and moment arm:** [write]
- **What seems most uncertain in this model:** [write]
- **Sketch filename / link:** [add only after sketch exists]
- **First observation that changed my mind:** [add only after an actual observation]

*This is an AI-assisted research planning template, not an admissions essay. Preserve an accurate record of what was actually checked, simulated, fabricated and measured.*
