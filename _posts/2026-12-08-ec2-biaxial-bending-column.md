---
layout: post
title: "EC2 §5.8.9: Biaxial Bending of a Slender Column — Complete Worked Example (Free Download)"
date: 2026-12-08
description: "Step-by-step EC2 §5.8.9 biaxial bending check for a braced 300×300 column: the Eq (5.38) exemption, the (5.39) super-ellipse, and the accurate cross-section design the same clause permits — the true M–M interaction surface, compared against the approximation. Free workbook."
tags: [EC2, column, biaxial bending, second-order, worked example]
---

## The Problem

The 300 × 300 column from my slenderness post carried one moment. Real corner columns carry two: the beams frame in on both axes, and the two bending directions feed the same axial capacity. EC2 gives you a get-out clause (§5.8.9(3)) that exempts most columns from a biaxial check entirely, and a simplified criterion, Eq (5.39), for the ones it doesn't. The same clause permits an accurate cross-section design — and its wording treats that as the primary route. This post runs both and puts a number on what the simplification costs. It runs the same column as post #4 — same axial load, same C30/37, same 4H25 — with a modest minor-axis moment added, and the section that passed the uniaxial check at 0.85 does not survive the biaxial one. The fix costs two more bars.

## The Relevant Clauses

- §5.8.9(1): the general method of §5.8.6 may also be used for biaxial bending; where simplified methods are used, take care to identify the section with the critical moment combination
- §5.8.9(2): a separate design in each principal direction, disregarding biaxial bending, may be made as a first step; imperfections need be taken into account only in the direction where they will have the most unfavourable effect
- §5.8.9(3), Eq (5.38a): λ_y/λ_z ≤ 2 and λ_z/λ_y ≤ 2
- §5.8.9(3), Eq (5.38b): (e_y/h_eq)/(e_z/b_eq) ≤ 0.2 or (e_z/b_eq)/(e_y/h_eq) ≤ 0.2, with h_eq = i_z·√12 and b_eq = i_y·√12
- §5.8.9(4), Eq (5.39): (M_Edz/M_Rdz)^a + (M_Edy/M_Rdy)^a ≤ 1.0, moments including second-order effects in each direction
- §5.8.9(4) preface: the simplified criterion applies "in the absence of an accurate cross section design for biaxial bending" — the accurate design is the primary requirement; the super-ellipse is its permitted fallback
- §5.8.9(4): the exponent a — 2 for circular and elliptical sections; for rectangular sections N_Ed/N_Rd = 0.1 / 0.7 / 1.0 gives a = 1.0 / 1.5 / 2.0, linear interpolation between; N_Rd = A_c·f_cd + A_s·f_yd

The slenderness and second-order clauses (§5.8.3, §5.8.8) were verified in the [slenderness post](/2026/11/16/ec2-column-slenderness.html); this post reuses them without re-deriving.

## Input Data

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| b × h | 300 × 300 | mm | Same column as post #4; same method as post #2 |
| Clear height l | 3 900 | mm | Braced frame |
| N_Ed | 1 500 | kN | Design axial compression |
| M₀₁,y / M₀₂,y | 40 / 65 | kNm | Major axis, single curvature |
| M₀₁,z / M₀₂,z | 15 / 22 | kNm | Minor axis — orthogonal beams, unequal spans |
| k₁ = k₂ | 0.75 | — | Beam/column stiffness at the joints |
| φ_ef | 0.90 | — | Office building |
| f_ck / f_yk | 30 / 500 | MPa | C30/37, B500B |
| c_nom / links | 35 / H8 | mm | |
| Main bars | 4H25 → 6H25 | — | A_s = 1 963.5 → 2 945.2 mm² |

![Column with moments about both axes, section at the demand point, and the normalised M–M interaction](/assets/ec2-biaxial-bending.svg)

## Step-by-Step Calculation

### Step 1: Second-Order Moments in Both Directions

A square section has i_y = i_z = 86.6 mm, and both directions are braced alike, so λ = 3 169/86.6 = **36.6** about both axes. The limits differ only through the moment-shape factor C:

- Major axis, r_m = 40/65: C = 1.085, λ_lim,y = **22.2**
- Minor axis, r_m = 15/22: C = 1.018, λ_lim,z = **20.8**

Both are slender. The nominal curvature chain of §5.8.8 is direction-independent for this section — same n = 0.833, same K_r = 0.597, same K_φ = 1.230, same 1/r = 1.451 × 10⁻⁵ mm⁻¹ — so the second-order moment is the same about both axes:

M₂ = N_Ed·e₂ = 1 500 × 0.01456 = **21.8 kNm** each direction

The first-order moments differ. §5.8.9(2) lets the imperfection act in the more unfavourable direction only. For this 4H25 section that is the major axis (the z-imperfection sensitivity is lower), so it is applied there:

- M₀Ed,y = 0.6 × 65 + 0.4 × 40 + 1 500 × 0.00792 = 55.0 + 11.9 = **66.9 kNm** → M_Ed,y = **88.7 kNm**
- M₀Ed,z = 0.6 × 22 + 0.4 × 15 = **19.2 kNm** → M_Ed,z = **41.0 kNm**

(The direction is re-tested for the 6H25 redesign in Step 5 — it flips.)

### Step 2: The §5.8.9(3) Exemption — Read It Carefully

Two conditions, and most columns pass both. First the slenderness ratios:

λ_y/λ_z = 1.00 ≤ 2 and λ_z/λ_y = 1.00 ≤ 2 ✓

Then the eccentricity condition. With h_eq = b_eq = i·√12 = 300 mm:

- e_y = M_Edz/N_Ed = 27.3 mm → e_y/h_eq = **0.091**
- e_z = M_Edy/N_Ed = 59.1 mm → e_z/b_eq = **0.197**

The ratios are 0.091/0.197 = 0.46 and its inverse 2.16. Eq (5.38b) exempts the column only if one ratio is ≤ 0.2 of the other — that is, when one direction is small enough that the column is effectively uniaxial. Here the two moments are the same order of magnitude, so the exemption does not apply and the check is required.

Note the naming, because it catches people: e_z is the eccentricity from the major-axis moment (M_Edy), and e_y from the minor-axis moment (M_Edz). Figure 5.8 in the code makes it clear; a calculator that swaps them passes §5.8.9(3) when it shouldn't.

### Step 3: The Simplified Criterion, Eq (5.39) — 4H25 Fails

N_Rd per §5.8.9(4) is A_c·f_cd + A_s·f_yd = 90 000 × 20 + 1 963.5 × 434.8 = **2 654 kN**, so n = 1 500/2 654 = **0.565**.

Interpolating the table between n = 0.1 (a = 1.0) and n = 0.7 (a = 1.5):

a = 1.0 + 0.5 × (0.565 − 0.1)/0.6 = **1.39**

The moment resistances at N_Ed = 1 500 kN come from the same strain-compatibility calculation as the [P-M interaction post](/2026/11/02/ec2-column-pm-interaction-rectangular.html), read at the axial load: about both axes, M_Rd = **104.7 kNm** (this square section with 4H25 is symmetrical). The §6.1(4) minimum moment N_Ed·e0 = 1 500 × max(300/30, 20)/1 000 = **30 kNm** is below both design moments (88.7 and 41.0 kNm), so it does not govern.

(M_Edz/M_Rdz)^a + (M_Edy/M_Rdy)^a = (41.0/104.7)^1.39 + (88.7/104.7)^1.39 = 0.27 + 0.79 = **1.07**

The check fails. Read the result against the uniaxial post: the major axis alone pays 0.85 of the capacity, and the minor-axis moment — 41.0/88.7 = 0.46 of the major-axis magnitude — tips the interaction over. At n = 0.565 the exponent is nearly 1.4, so the two utilisation terms add almost linearly; there is very little reserve.

### Step 4: The Accurate Cross-Section Design — and What Eq (5.39) Approximates

There is a sentence in §5.8.9(4) that is easy to skim past: the simplified criterion applies *"in the absence of an accurate cross section design for biaxial bending"*. The super-ellipse is a convenience, not the requirement. The requirement is that the section withstands the biaxial action with second-order effects — and an accurate design demonstrates that by showing the (N_Ed, M_y, M_z) triple lies inside the section's capacity surface.

At a fixed N_Ed that surface is a curve in the M–M plane, and tracing it costs little more than the uniaxial check: the same plane sections, the same λx stress block, the same bars at steel stress. I rotate the neutral axis through 90° in equal steps; for each angle I solve for the depth that puts the axial force at exactly N = 1 500 kN and record (M_y, M_z). Ninety-one points trace the true boundary. The demand point is compared along its own ray — inside the curve, the section carries the combination.

The demand ray at 24.8° to the major axis: the surface lies at **0.979 times the demand** (equivalently, the demand is 1.022 times the surface radius) — the point sits outside the true interaction curve. I tested the trace's own accuracy, because a numerical route is only as good as its resolution: a tenfold refinement moves the ratio by less than 0.001, while interpolating between points instead of taking the nearest moves it by up to 0.002. The number is converged; what limits it is the section model, not the method.

Both methods agree: 4H25 does not carry this load combination. (How close the margin is matters; I keep 1.022 visible rather than rounding to "fails" and walking away.)

The comparison is the useful part. For 4H25 the simplified criterion sits about 5% above the accurate result; on the redesigned 6H25 it is within about 1% of it (0.879 against 0.883, and 0.886 marginally above 0.884). Two things follow. The verdict does not depend on which permitted route you use. And the accurate route tells you where the demand sits on the surface — when a section sits close to the limit, that is the difference between a design that clearly fails and one where the approximation is doing the deciding.

The honest limitation: "accurate" here means accurate in the biaxial interaction, not in the material model — both routes share the stress block and the bar idealisation, so this checks the criterion, not the section model itself. The model's own anchors are in Step 6: the Designer's Guide example and the exact regression against the uniaxial posts.

### Step 5: Redesign — 6H25, and a Lesson in Bar Layout

Six H25 bars, three per face: ρ = 2 945.2/90 000 = **3.27%**, inside the §9.5.2 limits. More steel raises K_r (0.597 → 0.670) and with it the second-order moment:

By Eq (5.35), the effective depth depends on the bar layout: with 3+3 bars the z-bending case has two middle bars at y = 0, so i_s = 94.5·√(2/3) = 77.2 mm and d_z = 150 + 77.2 = **227.2 mm** (d_y stays 244.5 mm because all bars sit at z = ±94.5). Then M₂,y = **24.5 kNm**, M₂,z = **26.4 kNm** → M_Ed,y = 55.0 + 11.9 + 24.5 = **91.4 kNm**, M_Ed,z = 19.2 + 26.4 = **45.6 kNm**

N_Rd = 3 081 kN, n = 0.487, and the exponent interpolates to **a = 1.32**.

Now the resistances are no longer equal about the two axes:

- M_Rd,y = **137.2 kNm** (bending about the face with three bars in the outer layer)
- M_Rd,z = **114.8 kNm** (bending across the width — only two of the three bars sit in each outer layer)

With the imperfection about y, as in Step 1:

(45.6/114.8)^1.32 + (91.4/137.2)^1.32 = 0.29 + 0.59 = **0.88** ✓ — rigorous **0.88**

Now re-test the direction, which §5.8.9(2) requires at each design stage: more steel has changed the balance. With the imperfection about z instead, M_Ed,y = 55.0 + 24.5 = **79.5 kNm** and M_Ed,z = 19.2 + 11.9 + 26.4 = **57.5 kNm**, and

(57.5/114.8)^1.32 + (79.5/137.2)^1.32 = 0.40 + 0.49 = **0.89** ✓ — rigorous **0.88**

That is the governing case. The section passes either way — but 16% of the steel's potential is lost about z because of the layout. If this column were in a real frame, a perimeter layout (bars in the corners plus mid-sides, 8H20 or a 4+4 arrangement) would buy the same capacity with less steel. The 3+3 layout was chosen here because it steps straight from the 4H25 of the earlier posts.

### Step 6: Three Cross-Checks

**Moment magnifier.** The nominal stiffness route of §5.8.7 works per axis, with I_s taken about the axis of bending: about y all six bars sit at z = ±94.5 mm (N_B = 7 280 kN, factor 1.32), while about z only the four bars at y = ±94.5 mm count (N_B = 5 557 kN, factor 1.46). So M_Ed,y = 1.32 × 66.9 = 88.3 kNm and M_Ed,z = 1.46 × 19.2 = 28.0 kNm — a check of 0.71. It passes comfortably, and it disagrees with the nominal curvature route in the minor direction by more than I expected. The reason is structural: the magnifier scales the first-order moment, and the minor-axis first-order moment is small, while the nominal-curvature M₂ depends on the section's ultimate curvature and barely knows how small the first-order moment is. §5.8.9(4) requires second-order effects in each direction; the nominal curvature value is the one I would design to. When two permitted methods disagree, this post uses the larger moment.

**The Designer's Guide, Example 5.4.** Run the same criterion on the Guide's 300 × 400, C50/60 biaxially bent column (N = 2 000 kN, M = 234/100 kNm, 4H32) and the check gives M_Rd = 328.5/216.3 kNm against the Guide's chart-derived 331.2/219 — within about 1% — and a check of 1.028 against the Guide's 1.02, on the Guide's own f_yd = 434.78 MPa basis. Chart interpolation and strain-compatibility bookkeeping account for the difference; the conclusion (that section is close to, but just over, the limit with 4H32) is the same.

**Previous posts.** Post #4 now quotes M_Rd = 104.7 kNm for this section at the same axial load, matching this post's 104.7 kNm after the 2026-12-04 section-accounting correction. No verdict in either post changes.

### Sensitivities

| Variation | Eq (5.39) at 6H25 | Verdict |
|---|---|---|
| Imperfection about y (baseline, 6H25) | 0.879 | PASS |
| Imperfection about z (governs the 6H25 check) | 0.886 | PASS |
| Imperfection about both axes (conservative) | 0.985 | PASS |
| c = 8 instead of 10 | 0.989 | PASS |

## Result Summary

| Check | Value | Reference | Result |
|-------|-------|-----------|--------|
| λ_y / λ_z | 36.6 / 36.6 | 22.2 / 20.8 | Slender both axes |
| Eq (5.38a) | 1.00 / 1.00 | ≤ 2 | ✓ — but (5.38b) fails: ratios 2.16/0.46 > 0.2 |
| 4H25: M_Ed,y / M_Ed,z | 88.7 / 41.0 kNm | M_Rd 104.7 kNm | Eq (5.39) **1.07**, rigorous **1.022** — **fails** |
| 6H25: governing, imperfection about z | 79.5 / 57.5 kNm | M_Rd 137.2 / 114.8 kNm | Eq (5.39) **0.89**, rigorous **0.88** — **passes** |
| 6H25: imperfection about y | 91.4 / 45.6 kNm | M_Rd 137.2 / 114.8 kNm | Eq (5.39) 0.88, rigorous 0.88 — passes |
| 6H25: magnifier cross-check | 88.3 / 28.0 kNm | — | 0.71 ✓ (not governing) |
| ρ, 6H25 | 3.27% | 0.2–4% | ✓ |

## What This Post Does Not Cover

The frame is braced and the moments are taken as given — no sway analysis. Column shear, fire and seismic design are outside this example, as are detailing (lap lengths, anchorage, confinement) and the design of the beams that deliver the moments. Only rectangular sections are worked; circular sections take a = 2 with no interpolated exponent. The imperfection is l₀/400 and is taken about one axis only, per §5.8.9(2), re-tested for each section.

## Download

📥 [Download the full calculation spreadsheet](/assets/ec2-biaxial-bending.xlsx)

The workbook carries the inputs, every intermediate value, both reinforcement cases, the exponent interpolation, the sensitivity runs — and the governing 6H25 M–M interaction curve at N_Ed in table form, if you want to plot it against your own section analysis. The 4H25 design values are in the tables above. Fully free — no gate, no signup.

## What I'm Building

Biaxial bending is the check most spreadsheets skip, and it is the one that decides the corner columns. I'm building Civion's EC2 RC Column Section Designer to run the §5.8.9 exemption and Eq (5.39) directly on the P-M interaction it already computes — and, where a section sits near the limit, the accurate M–M interaction this post traces by hand. The simplified criterion and the true surface, from one model, the same numbers this post produces in one step. If that sounds useful, Civion is live in early access — free during early access, no payment details. Create an account at [app.civion.cloud](https://app.civion.cloud/register) and run this calculation yourself — or open the EC2 Column Designer without an account, at [app.civion.cloud](https://app.civion.cloud/app/modules/rc-column-design).

---