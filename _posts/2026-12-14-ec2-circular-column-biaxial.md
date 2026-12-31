---
layout: post
title: "EC2 §5.8.9: Circular Column Design — Biaxial Bending and the True M–M Surface (Free Download)"
date: 2026-12-14
description: "Step-by-step EC2 circular column design: slenderness, the §3.1.7(3) 10 % circular stress-block reduction, the §6.1(4) minimum eccentricity, Eq (5.39) with a = 2, and the true M–M surface for a six-bar layout — scalloped by the bar pattern, as the Designer's Guide's charts imply. Free workbook."
tags: [EC2, column, circular, biaxial bending, worked example]
---

## The Problem

Every column in this series so far has been a rectangle. Circular columns are just as common — architectural columns, piles, bridge piers — and EC2 treats them kindly: the biaxial exponent is simply a = 2, no table, no interpolation. The catch is that the outline is a circle but the reinforcement is not. Six bars form a hexagon, and a hexagon's bending capacity depends on which way the moment points. The Designer's Guide draws its circular interaction charts as *lower-bound envelopes over bar arrangements* for exactly this reason.

This post runs the series' frame on a 400 mm circular column: same beams, same end moments, 2 500 kN axial on the same 3 169 mm effective length. The code minimum — four longitudinal bars, §9.5.2(4) — turns out to fail; six H25 pass. EC2 also hands circular sections a 10 % discount on the stress block (§3.1.7(3), Step 4) and puts a floor under each design moment (§6.1(4)) — both bite at this axial level. Then the post puts a number on what the simplified criterion hides: the true M–M surface, traced bar by bar, is scalloped, and Eq (5.39) with a = 2 sits on the conservative side of it almost everywhere — by a few per cent at design axial loads, by far more as the section approaches its squash load.

## The Relevant Clauses

- §5.8.9(1): the general method of §5.8.6 may also be used; identify the section with the critical moment combination
- §5.8.9(2): separate design in each principal direction first; imperfections only in the most unfavourable direction
- §5.8.9(3), Eq (5.38a): λ_y/λ_z ≤ 2 and λ_z/λ_y ≤ 2
- §5.8.9(3), Eq (5.38b): (e_y/h_eq)/(e_z/b_eq) ≤ 0.2 or the inverse; b_eq = i_y·√12 and h_eq = i_z·√12 — for a circle i = D/4, so h_eq = b_eq = 0.866D
- §5.8.9(4), Eq (5.39): (M_Edz/M_Rdz)^a + (M_Edy/M_Rdy)^a ≤ 1.0, with **a = 2 for circular sections — no table**
- §5.8.9(4) preface: the simplified criterion applies "in the absence of an accurate cross section design for biaxial bending" — the true M–M surface is the other permitted route ([post #7](https://blog.civion.cloud/2026/12/08/ec2-biaxial-bending-column.html) runs it on a rectangle; this post runs it on a circle)
- §3.1.7(3), Eq (3.21) and its Note: the rectangular stress block has λ = 0.8 and η = 1.0 for f_ck ≤ 50 MPa; where the width of the compression zone decreases toward the extreme compression fibre — a circle does, in every direction; the rectangular sections in this series, bent about a principal axis, have a constant width — the value η·f_cd is reduced by **10 %**, so the block in this post runs at 0.9·f_cd
- §6.1(4): for cross-sections loaded by the compression force, a minimum eccentricity e₀ = h/30 but not less than 20 mm is assumed. Applying it **in each bending direction** is the design interpretation adopted for this example; the clause itself states only the single minimum — here 20 mm, i.e. a 50.0 kNm floor on each design moment
- §9.5.2(2), Eq (9.12N): A_s,min = max(0.10·N_Ed/f_yd, 0.002·A_c)
- §9.5.2(3): A_s,max = 0.04·A_c outside laps
- §9.5.2(4): **"The number of longitudinal bars in a circular column should not be less than four."**
- §9.5.3(1): link diameter ≥ max(6 mm, φ_max/4)
- Slenderness and second-order clauses (§5.8.3, §5.8.8) as verified in posts #4 and #7

## Input Data

| Item | Value |
|---|---|
| Section | circle, D = 400 mm; A_c = 125 664 mm² |
| Concrete / steel | C30/37, B500; α_cc = 1.0 (house convention) |
| Cover / links / bars | c_nom 35 mm, H8 links, 6H25 on a ring at R_s = 144.5 mm (d/h = 0.722) |
| N_Ed | 2 500 kN |
| End moments (same beams as posts #4/#7) | M01y/M02y = 40/65 kNm; M01z/M02z = 15/22 kNm, single curvature |
| l0 / φ_ef | 3 169 mm / 0.90 |
| Fire / seismic | out of scope (see the end of the post) |

## Step-by-Step Calculation

### Step 1: Slenderness

For a circle the radius of gyration of the gross section is exactly D/4:

i = 400/4 = **100 mm** → λ = l0/i = 3 169/100 = **31.7**, both axes

Eq (5.13N) with A = 0.7, B = 1.1 (ω not yet known — the series' convention), n = N_Ed/(A_c·f_cd) = 2.5 × 10⁶/(125 664 × 20) = 0.995:

- C_y = 1.7 − 40/65 = 1.0846 → λ_lim,y = 20 × 0.7 × 1.1 × 1.0846/√0.9947 = **16.7**
- C_z = 1.7 − 15/22 = 1.018 → λ_lim,z = **15.7**

31.7 > 16.7 — slender about both axes. Second-order effects are required, and the circular section gives no choice of axis for the concrete but the bars will, as Step 6 shows.

### Step 2: Second-Order Moments

Nominal curvature, §5.8.8. For 6H25 (A_s = 2 945 mm², ω = 0.510, n_u = 1.510):

- K_r = (1.510 − 0.995)/(1.510 − 0.40) = **0.464** (Eq 5.36, n_bal = 0.40 as posts #4/#7)
- β = 0.35 + 30/200 − 31.7/150 = 0.289 → K_φ = 1 + 0.289 × 0.90 = **1.260**
- 1/r0 = (434.8/200 000)/(0.45 × 344.5) = 1.402 × 10⁻⁵ mm⁻¹ → 1/r = 0.464 × 1.260 × 1.402 × 10⁻⁵ = **8.20 × 10⁻⁶ mm⁻¹**
- e2 = (1/r)·l0²/10 = **8.23 mm** → M2 = 2 500 × 0.00823 = **20.6 kNm** each direction

Imperfection, §5.2(7): e_i = 3 169/400 = 7.92 mm → M_i = **19.8 kNm**, applied about the y-axis (§5.8.9(2); the direction is re-tested below).

First-order moments (Eq 5.32): M0e,y = 0.6 × 65 + 0.4 × 40 = **55.0 kNm**; M0e,z = 0.6 × 22 + 0.4 × 15 = **19.2 kNm**. With second-order and imperfection:

- M_Ed,y = 55.0 + 19.8 + 20.6 = **95.4 kNm**
- M_Ed,z = 19.2 + 20.6 = **39.8 kNm**

Then §6.1(4) sets a floor under each of them: a cross-section loaded by the compression force is designed for at least e₀ = max(h/30, 20 mm) of eccentricity; applying it **in each bending direction** is the design interpretation adopted here. Here h = D = 400 mm, so e₀ = 20 mm and the minimum design moment is 2 500 × 0.020 = **50.0 kNm per axis**. The y-axis moment already carries e = 38.2 mm and passes unchanged; the z-axis moment carries only 15.9 mm and is raised:

- M_Ed,y = max(95.4, 50.0) = **95.4 kNm**
- M_Ed,z = max(39.8, 50.0) = **50.0 kNm**

### Step 3: The §5.8.9(3) Exemption

For a circular section the "equivalent rectangular section" of §5.8.9(3) follows from the radii of gyration: h_eq = b_eq = i·√12 = 100 × 3.464 = **346.4 mm**.

- e_y = M_Edz/N_Ed = 20.0 mm → e_y/h_eq = **0.058**
- e_z = M_Edy/N_Ed = 38.2 mm → e_z/b_eq = **0.110**

The ratios are 0.52 and 1.91 — neither ≤ 0.2 of the other, so the exemption does not apply and the biaxial check is required.

### Step 4: Eq (5.39) — the Four-Bar Trial Fails

§9.5.2(4) allows four longitudinal bars in a circular column, and four H20 satisfy the minimum steel by a wide margin: A_s,min = max(0.10 × 2 500 000/434.8, 0.002 × 125 664) = **575 mm²**, while 4H20 give 1 257 mm².

Before the section check, one material rule specific to this shape. The rectangular stress block runs at η·f_cd with η = 1.0 for f_ck ≤ 50 MPa (Eq 3.21) — but the Note under §3.1.7(3) says that *if the width of the compression zone decreases in the direction of the extreme compression fibre, the value η f_cd should be reduced by 10 %*. A rectangle's width doesn't; a circle's does, in every direction. The block in this post therefore runs at **0.9·f_cd = 18.0 MPa** — and at this axial level the reduction is not cosmetic: the section sits high on its interaction diagram, where a tenth off the concrete strength costs a large share of the moment capacity.

But four bars are a square pattern, not a circle. The two axis capacities are equal (M_Rd,y = M_Rd,z = **37.8 kNm** at N_Ed, from the same strain-compatibility method as post #7) and the check reads (its own moments: y 86.8 kNm, z floored at 50.0):

(50.0/37.8)² + (86.8/37.8)² = 1.75 + 5.27 = **7.01** — fails, by a wide margin

The accurate M–M trace agrees: the demand sits at **2.529** times the true surface along its ray (29.9°). Both permitted routes reject the section. At 2 500 kN the four-bar layout sits at 0.93 of its model's pure-compression limit (2 679 kN), and near that limit the residual moment capacity collapses — the 10 % reduction costs it half its M_Rd. Note the pattern of the numbers: the code check (equivalent radius 2.648) is 4.7% above the true 2.529 — the a = 2 super-ellipse remains a fair fit even here; the failure is real, not an artefact of the approximation.

### Step 5: Six Bars — 6H25 Passes

Six H25, evenly spaced (one bar at the top and bottom, two bars on each side of the hexagon): A_s = **2 945 mm²**, ρ = 2.34% — inside §9.5.2(2)/(3) (575 ≤ 2 945 ≤ 5 027 mm²). More steel raises K_r to 0.464 and M2 to 20.6 kNm — already in Step 2.

N_Rd = A_c·f_cd + A_s·f_yd = 2 513 + 1 281 = **3 794 kN**, n = 2 500/3 794 = **0.659**, and §5.8.9(4) gives **a = 2** for a circular section directly. (N_Rd follows the clause's definition with plain f_cd; the 0.9 factor applies to the stress-block ordinate that builds M_Rd, not to this n.)

The axis capacities are no longer equal, because the hexagon is not isotropic:

- M_Rd,y = **117.7 kNm** (a bar at top and bottom — the strong direction)
- M_Rd,z = **113.0 kNm** (bars at ±30° — the weak direction)

(50.0/113.0)² + (95.4/117.7)² = 0.196 + 0.657 = **0.853** ✓

The accurate trace gives **0.953** ✓ — the section passes, with a 4.7% margin on the true surface. The code check is 3.1% conservative against it (equivalent radius 0.924 against 0.953).

### Step 6: What the True Surface Shows — the Hexagon

Tracing the M–M surface at N_Ed for the six-bar arrangement (neutral axis rotated through 90° in equal steps, the same strain-compatibility method as post #7) gives a curve that is *nearly* the a = 2 ellipse but not quite: the six bars make it scalloped.

![Circular column — section and the scalloped M–M surface](/assets/ec2-circular-column.svg)

A direction sweep of M_Rd about each axis (the pattern repeats every 60°):

- 0° (bar axis): **117.7 kNm** — the strong direction
- 30° (between bars): **113.0 kNm** — the weak direction
- spread: **4.2%**

The layout comparison, each row with its own second-order moments (more steel raises M2; §6.1(4) floors each minor moment at 50.0 kNm):

| Layout | A_s (mm²) | M_Rd,y / M_Rd,z (kNm) | Eq (5.39) | Accurate | Spread | Verdict |
|---|---:|---|---:|---:|---:|---|
| 4H20 | 1 257 | 37.8 / 37.8 | 7.01 | 2.529 | 5.5% | **fails** |
| 4H25 | 1 963 | 73.7 / 73.7 | 1.99 | 1.369 | 3.6% | **fails** |
| 6H20 | 1 885 | 72.7 / 71.1 | 2.04 | 1.454 | 2.5% | **fails** |
| **6H25** | **2 945** | **117.7 / 113.0** | **0.853** | **0.953** | **4.2%** | **passes** |
| 8H20 | 2 513 | 98.3 / 98.3 | 1.16 | 1.064 | 2.2% | **fails** |

Under the §3.1.7(3) reduction only one of the five layouts survives — the adopted 6H25. The two lighter layouts — 4H25 and 6H20, each about a third less steel — fail on the true surface as well as on the criterion, and 8H20 — almost the same steel as 6H25 (2 513 mm²) in eight smaller bars — fails too (1.06 on the true surface).

Read the two result columns together. With the §6.1(4) floor under every layout's minor moment, the a = 2 criterion is conservative in all five rows — 4H25 reads 1.99 against a true 1.37, 6H20 2.04 against 1.45, 8H20 1.16 against 1.06, 6H25 0.853 against 0.953 — and every verdict stands either way. The criterion's conservatism grows sharply as the section approaches its squash load, where the axis resistances have collapsed and the fixed exponent a = 2 no longer tracks the shape of the true surface (the 4H20 row's 7.01 against 2.53). At the adopted 6H25 the equivalent radius sits 3.1% inside the true surface — the few per cent that decide a marginal design, and the reason both routes are worth running.

This is why the Designer's Guide's circular charts (Fig 5.10) are drawn as lower-bound envelopes over the possible bar arrangements: there is no single arrangement that is worst for every moment direction, and the charts are drawn to the worst for each. The reinforcement pattern matters: with eight H20 the spread falls to **2.2%**; with four H25 it is **3.6%** and the strong/weak axes swap depending on how the square sits relative to the bending axes.

### Step 7: Validation Against the Designer's Guide

The circular calculation was checked three ways:

1. **Brute-force integration** of the stress-block segment area and centroid at five depths (agreement < 2 × 10⁻⁵).
2. **The Designer's Guide's Fig 5.10(c) charts** (d/h = 0.7, six bars, f_ck ≤ 50): with the Guide's basis (α_cc = 0.85, f_yd = 435 MPa; the axes are normalised so the α_cc factor cancels) the calculation reproduces the chart's lower-bound envelope: seven of the nine comparison points are within 2%, the worst 6.3% at the low-steel, high-axial corner. The chart was digitised from a 600-dpi page render with gridline-calibrated axes.

   The residual has two sources, and it is worth splitting them. **Digitisation**: reading the curve crossings gives ±0.002 in M̄, which at the worst point (M̄ ≈ 0.09) is about 2% of the value. **Stress model**: the Guide's charts are computed with the parabolic-rectangular diagram (Guide §5.2.5), while this calculation uses EC2's λ-block; an independent parabolic-rectangular calculation gives moments 1.1–3.0% below the λ-block at the nine chart points — not a few tenths. The cited Guide page states the parabolic-rectangular derivation only for the rectangular charts; the circular charts' stress model is an inference, not a stated fact. Neither source changes the conclusion: the envelope is reproduced.

   One basis note, because this post uses two of them. The chart comparison runs the block at **η = 1.0**, on the assumption that the circular charts follow the Guide's parabolic-rectangular basis (stated only for the rectangular charts) — its plateau is f_cd and it carries no η at all, so the charts embody no circular reduction. The design numbers in this post use the block with the §3.1.7(3) Note at 0.9·f_cd, which is exactly why they sit below the Guide's envelopes: re-run at the Note's basis, the calculation lands 5–10% under the digitised curves. That is the Note doing its work, not a discrepancy.
3. **Strain-field limit**: as x → ∞ the axial force tends to (A_c − A_s)·0.9f_cd + A_s·ε_c3·E_s = 2 209 + 1 031 = **3 240 kN**. The limit being above N_Ed does not by itself mean the section is not in full compression: at N_Ed the solved neutral axis is x = 357.1 mm < D = 400 mm, so the section is not in full compression. The ε_c3 pivot is the bilinear-diagram convention used throughout the series; an ε_c2-basis variant would move the 4H20 M_Rd by about 2 % and the limit to 3,387 kN, with no verdict change.

### Sensitivities

| Variation | Eq (5.39) | Accurate | Verdict |
|---|---:|---:|---|
| Baseline (imperfection about y) | 0.853 | 0.953 | PASS |
| Imperfection about z instead | 0.691 | 0.848 | PASS — y is more unfavourable |
| Imperfection about both axes | 0.935 | 0.995 | PASS — 0.5% margin |
| c = 8 instead of 10 (pure) | 0.926 | 0.993 | PASS — the design uses c = 10; a pure c = 8 case, both directions at the c = 8 moment, passes with a 0.7% margin. The c = 8 + z-imperfection hybrid is 0.985/1.019 |
| Bars rotated 30° (bar gap at the y-axis) | 0.893 | 0.915 | PASS — axis capacities swap |

## Result Summary

| Check | Value | Reference | Result |
|---|---|---|---|
| Stress block (§3.1.7(3) Note) | η·f_cd = 0.9 × 20 = 18.0 MPa | — | Circular shape: width decreases toward the extreme fibre |
| §6.1(4) minimum eccentricity | e₀ = max(400/30, 20) = 20 mm → 50.0 kNm per axis | — | Applied in each bending direction |
| λ | 31.7 | 16.7 / 15.7 | Slender both axes |
| M2 | 20.6 kNm | — | K_r 0.464, K_φ 1.260 |
| §5.8.9(3) exemption | ratios 1.91 / 0.52 | ≤ 0.2 | Not exempt |
| 4H20: Eq (5.39) / accurate | 7.01 / 2.529 | ≤ 1.0 | **Fails** |
| 6H25: M_Ed,y / M_Ed,z | 95.4 / 50.0 kNm | M_Rd 117.7 / 113.0 kNm | Eq (5.39) **0.853**, accurate **0.953** — **passes** |
| M_Rd direction spread, 6H25 | 113.0–117.7 kNm | — | 4.2% across 60° |
| A_s / ρ, 6H25 | 2 945 mm² / 2.34% | 0.2–4%, min 575 mm² | ✓ |
| Guide Fig 5.10(c) reproduction | 7/9 within 2%, worst 6.3% | chart envelope | ✓ (block at η = 1.0, the chart basis) |

## What This Post Does Not Cover

Column shear, fire and seismic design, and global sway analysis are outside this example — the frame is braced and the moments are taken as given. Detailing (lap lengths, anchorage, confinement and the spiral or hoop arrangement) and the design of the beams that deliver the moments are separate checks. The nominal-stiffness second-order route is not repeated here; [post #4](https://blog.civion.cloud/2026/11/16/ec2-column-slenderness.html) covers it and [post #7](https://blog.civion.cloud/2026/12/08/ec2-biaxial-bending-column.html) compares it against nominal curvature. The circular section is checked under biaxial bending only; torsion, punching at any slab connection and the column base are out of scope.

## Download

📥 [Download the full calculation spreadsheet](/assets/ec2-circular-column.xlsx)

The workbook carries the inputs, the slenderness and second-order chain, all five bar layouts, the direction sweep, the sensitivities and the Guide-chart comparison — as values only. The three validation anchors (3,240 kN strain-field limit, 2,679 kN squash, 27.7°/29.9° accurate angles) are recorded in the tables above. It is free, no email gate. If something does not reconcile with your own calculation, email me at hugo@civion.cloud and I will look at it.

## What I'm Building

Circular columns are where spreadsheet checks quietly stop: the axes are handled by symmetry, the bars rarely are, and the a = 2 shortcut hides the difference. I'm building Civion's EC2 RC Column Section Designer to run the §5.8.9 chain on rectangular and circular sections and — where a section sits near the limit — trace the true M–M interaction, including the direction a layout is weakest in, the same way this post does by hand. If that sounds useful, Civion is live in early access — free during early access, no payment details. Create an account at [app.civion.cloud](https://app.civion.cloud/register) and run this calculation yourself — or open the EC2 Column Designer without an account, at [app.civion.cloud](https://app.civion.cloud/app/modules/rc-column-design).

---