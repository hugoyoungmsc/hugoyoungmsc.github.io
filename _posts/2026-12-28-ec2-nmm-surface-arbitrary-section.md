---
layout: post
title: "EC2 §5.8.9(4): Biaxial Bending of an Arbitrary Section — the N–M–M Interaction Surface (Free Download)"
date: 2026-12-28
description: "Step-by-step EC2 §5.8.9(4) accurate check for a T-section (600×150 flange, 200×450 web, 6H25) under N = 732 kN and biaxial moments: the N–M–M interaction surface by strain compatibility, one point in full, the 15° curve, the demand against a resistance of 452 kNm (utilisation 0.953) — anchored on a published FEM-Design verification example and a StructuralCodes cross-check. Free workbook."
tags: [EC2, biaxial bending, N-M-M, interaction surface, arbitrary section, worked example]
---

## The Problem

A T-section is neither a rectangle nor a circle. EC2's simplified biaxial criterion, Eq (5.39), gives the exponent a a value for circular and elliptical sections and a small table for rectangular ones — and nothing for a T. The clause leaves the other route open: "an accurate cross section design for biaxial bending". For an arbitrary outline that means the strain-compatibility interaction surface: for every neutral-axis direction θ, find the depth of the neutral axis that gives the design axial force N_Ed, and read the resistance moments M_Rd,y and M_Rd,z — a curve in the M–M plane at that axial level. This post builds the curve for a 600 × 150 flange on a 200 × 450 web with 6H25, works one point through in full numbers, and checks a demand of N_Ed = 732 kN with M_y,Ed = 400 kNm and M_z,Ed = 160 kNm against it.

## The Relevant Clauses

- §5.8.9(1): the general method of §5.8.6 may also be used for biaxial bending
- §5.8.9(4): where Expression (5.38) is not fulfilled, biaxial bending is taken into account, including second-order effects in each direction. "In the absence of an accurate cross section design for biaxial bending, the following simplified criterion may be used" — Eq (5.39): (M_Edz/M_Rdz)^a + (M_Edy/M_Rdy)^a ≤ 1.0
- §5.8.9(4) — the exponent a: a = 2 for circular and elliptical cross-sections; for rectangular cross-sections from the table N_Ed/N_Rd = 0.1 → 1.0, 0.7 → 1.5, 1.0 → 2.0, linear interpolation between. A T-section has no row: the simplified criterion gives it no a
- §6.1(2)P: plane sections remain plane; the strain in bonded reinforcement is the same as in the surrounding concrete; the tensile strength of the concrete is ignored; the concrete stresses come from §3.1.7 and the steel stresses from §3.2 (Figure 3.8)
- §6.1(3)P: the compressive strain in the concrete is limited to ε_cu2 (Table 3.1)
- §3.1.7(1), Figure 3.3 and Table 3.1: the parabola-rectangle diagram — for f_ck ≤ 50 MPa, n = 2, ε_c2 = 2.0 ‰, ε_cu2 = 3.5 ‰; σ_c = f_cd[1 − (1 − ε/ε_c2)²] up to ε_c2, then f_cd
- §3.2.7, Figure 3.8: the design stress–strain diagram for reinforcing steel — E_s = 200 GPa, design yield f_yd = f_yk/γ_s

## Input Data

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| Section | T: flange 600 × 150, web 200 × 450 | mm | A_c = 180 000 mm²; reference point = gross concrete centroid, 375 mm above the bottom face |
| Concrete | C30/37, f_cd = 20 | MPa | α_cc = 1.0; parabola-rectangle, n = 2, ε_c2 = 2.0 ‰, ε_cu2 = 3.5 ‰ |
| Steel | B500B, f_yd = 434.78 | MPa | E_s = 200 000 MPa; elastic–perfectly-plastic |
| Bars — bottom | 3H25 at y = −44.5, 0, +44.5; z = −319.5 | mm | bar centres 55.5 mm from the bottom face |
| Bars — top | 3H25 at y = −200, 0, +200; z = +169.5 | mm | bar centres 55.5 mm from the top face |
| A_s; ρ | 2 945; 1.64 | mm²; % | 6 × 490.87 mm² (H25) |
| N_Ed | 732.1 | kN | 0.15 N_Rd; N_Rd = A_c·f_cd + A_s·f_yd = 4 880.5 kN |
| M_y,Ed | 400 | kNm | demand moment about y |
| M_z,Ed | 160 | kNm | demand moment about z |
| \|M_Ed\| | 430.8 | kNm | √(400² + 160²), direction φ = atan2(160, 400) = 21.8° from the +M_y axis |

Coordinates are measured from the gross concrete centroid: y to the right, z up. The bars sit where the StructuralCodes reference section puts them.

## Step-by-Step Calculation

### Step 1: What "an accurate cross section design" means here

§6.1(2)P fixes the model: plane sections remain plane, the strain in each bar equals the strain in the concrete at that level, concrete tension is ignored, and the stresses come from the §3.1.7(1) diagram and the §3.2.7 steel curve; §6.1(3)P limits the extreme-fibre concrete strain to ε_cu2.

For a strain plane, the concrete and steel stresses give an axial force N and moments M_y, M_z about the gross concrete centroid. The strain plane that gives N = N_Ed gives the resistance point (M_Rd,y, M_Rd,z) at that axial load — one point of the M–M curve at N_Ed. The check compares |M_Ed| with the resistance on the demand's own ray. Step 3 works the demand's point through in full numbers; Step 4 gives the curve as a table.

### Step 2: The demand direction and the neutral-axis direction

The demand is N_Ed = 732.1 kN, M_y,Ed = 400 kNm and M_z,Ed = 160 kNm: |M_Ed| = 430.81 kNm in the direction φ = atan2(160, 400) = 21.80° from the +M_y axis. The resistance along that ray is the point of the M–M curve whose (M_Rd,y, M_Rd,z) points along φ.

The neutral-axis direction is not the moment direction. For this T-section the curve point at θ = 36.48° points along 21.80° — the angle to look up is θ*, not φ.

### Step 3: One point in full — θ* = 36.48°, x = 325.59 mm

At θ* = 36.48° the extreme compression fibre is the top-right flange corner (300, 225). The neutral axis sits at a depth of **x = 325.59 mm** from it; it crosses the top edge at (−247.6, 225) and the web's right face at (100, −32.04). The compressed zone is the polygon (−247.6, 225) → (300, 225) → (300, 75) → (100, 75) → (100, −32.04), area **74 674 mm²**.

**Concrete** — the §3.1.7(1) parabola-rectangle diagram over the compressed zone, with ε_cu2 = 3.5 ‰ at the extreme fibre and zero at the neutral axis:

- N_c = **1 067.9 kN**, at (y = 114.0, z = 153.1) mm → M_y,c = **163.46**, M_z,c = **121.72** kNm

**Steel** — each bar's strain, stress and force at this neutral axis:

| Bar | (y, z) mm | ε (‰) | σ_s (MPa) | F (kN) |
|---|---|---:|---:|---:|
| 1 bottom-left | (−44.5, −319.5) | −3.408 | −434.8 | −213.42 |
| 2 bottom-middle | (0, −319.5) | −3.124 | −434.8 | −213.42 |
| 3 bottom-right | (44.5, −319.5) | −2.839 | −434.8 | −213.42 |
| 4 top-left | (−200, 169.5) | −0.175 | −35.1 | −17.23 |
| 5 top-middle | (0, 169.5) | +1.103 | +220.6 | +108.27 |
| 6 top-right | (200, 169.5) | +2.381 | +434.8 | +213.42 |

N_s = **−335.80 kN**; M_y,s = **256.17** kNm; M_z,s = **46.13** kNm.

**The sums:**

- N = 1 067.88 − 335.80 = **732.08 kN** = N_Ed ✓
- M_Rd,y = 163.46 + 256.17 = **419.63 kNm**
- M_Rd,z = 121.72 + 46.13 = **167.85 kNm**
- r(θ*) = √(419.63² + 167.85²) = **451.96 kNm**, direction atan2(167.85, 419.63) = 21.80° = φ ✓

![T-section with the neutral axis at θ* = 36.5° and the M–M resistance curve at N_Ed = 732.1 kN with the demand and resistance points on the same ray](/assets/ec2-nmm-surface-arbitrary-section.svg)

### Step 4: The M–M curve at N_Ed = 732.1 kN

The same calculation at 15° steps (θ = 0–180°; the T is symmetric about the M_y axis, so the other half mirrors with M_z negated):

| θ (°) | M_Rd,y (kNm) | M_Rd,z (kNm) | r (kNm) |
|---:|---:|---:|---:|
| 0 | 451.62 | 0.00 | 451.62 |
| 15 | 436.73 | 120.91 | 453.16 |
| 30 | 424.43 | 159.59 | 453.44 |
| 45 | 406.68 | 178.05 | 443.95 |
| 60 | 322.09 | 199.58 | 378.91 |
| 75 | 220.62 | 218.58 | 310.56 |
| 90 | 93.66 | 231.33 | 249.57 |
| 105 | −98.05 | 204.88 | 227.13 |
| 120 | −316.16 | 125.39 | 340.12 |
| 135 | −451.75 | 44.17 | 453.90 |
| 150 | −509.25 | 10.18 | 509.36 |
| 165 | −517.71 | 3.57 | 517.73 |
| 180 | −518.78 | 0.00 | 518.78 |

The curve is not an ellipse and not symmetric about M_y. With the flange in compression (θ = 0°) the section resists 451.62 kNm; inverted (θ = 180°) it resists 518.78 kNm. The weakest part of the curve is near θ = 100.5°, where the resistance drops to about 218.3 kNm (the 105° sample in the table reads 227.13 kNm). So the check has to be read at the demand's own direction: the two axis values do not bracket it.

### Step 5: The check

| Quantity | Value |
|---|---:|
| \|M_Ed\| | 430.81 kNm |
| r(θ*), θ* = 36.48° | 451.96 kNm |
| Utilisation = \|M_Ed\|/r(θ*) | **0.953** ✓ (≤ 1.0) |

**PASS** with a 4.7 % margin.

### Step 6: The anchor — the FEM-Design verification example and the StructuralCodes cross-check

Before trusting the surface on a T-section, run the same method on a case with a published independent answer.

**FEM-Design 19 Verification Examples v1.6, §9.2.7** (StruSoft — a commercial structural analysis program; the case is listed as B-25 in Civion's verification report) gives the biaxial N–M–M surface of a 300 × 300 column, C20/30 (f_cd = 13.33 MPa), 4φ20 (d = 262 mm), at N = 500 kN. The published resistances are M_Rd = 104.1 kNm about each principal axis and 81.96 kNm at 45° (57.95 kNm per axis). The same strain-compatibility calculation returns 104.08 kNm and 81.95 kNm (57.95 per axis) — −0.02 % and −0.01 %.

![FEM-Design 9.2.7 published values on the Civion M–N interaction curves for the 300 × 300 column — principal axis θ = 0° and the 45° direction resultant — at N = 500 kN: 104.1 against 104.08 kNm principal, 81.96 against 81.95 kNm at 45°](/assets/ec2-nmm-surface-arbitrary-section-fem-design-chart.svg)

**StructuralCodes 0.8.0** (fib — International Federation for Structural Concrete, open source, Apache-2.0; the cross-check is listed as S9 in the verification report) is an independent Python implementation of EC2 that computes the N–M–M surface from the same material laws. Its reference set covers eight sections — rectangular, circular, T, hollow box, asymmetric bars and stadium — at six axial levels and 24 directions each: 1,152 resistance points, over the shared domain of neutral axis inside the section and axial levels up to 60 % of the compression capacity. The Civion engine agrees with all 1,152 within 0.002 %. This T-section (flange 600 × 150, web 200 × 450, 6H25) is section 5 of the eight: all 144 of its reference points were re-derived for this post and match.

![Eight-panel M–M diagram: Civion M–M curves at the six axial levels with the StructuralCodes 0.8.0 reference points, 24 directions per curve — 1,152 points, greatest difference 0.002 %; the T-section is section 5 of the eight](/assets/ec2-nmm-surface-arbitrary-section-structuralcodes-chart.svg)

**The verification report.** The same two charts, the comparison table for the module and the scope of what it does not check are on the Civion platform: [civion.cloud/verification.html#section-nmm](https://civion.cloud/verification.html#section-nmm). The per-quantity comparison tables are at [civion.cloud/verification-report.html](https://civion.cloud/verification-report.html), and the detailed PDF report at [civion.cloud/verification-report.pdf](https://civion.cloud/verification-report.pdf) carries the same two figures in its Section N-M-M Analysis chapters and the published comparisons for all the Civion modules — 31 comparable cases from 11 reference sources. Every row is a published example with its source, the published value, the Civion value and the difference.

Basis note: these numbers place the steel on the full bar area, the same basis as the FEM-Design value and the StructuralCodes comparison. Civion's module default also deducts the concrete displaced by the bars; at the demand point that reads r = 450.3 kNm and utilisation 0.957 — about half a per cent more conservative.

## Result Summary

| Check | Value | Reference | Result |
|---|---|---|---|
| N_Rd = A_c·f_cd + A_s·f_yd | 4 880.5 kN | N_Ed = 732.1 kN (0.15 N_Rd) | — |
| Demand | M_y 400, M_z 160 kNm; \|M\| 430.8 kNm at 21.8° | — | — |
| Neutral axis | θ* = 36.48°, x = 325.59 mm | through (−247.6, 225) and (100, −32.04) | — |
| Resistance point | M_Rd,y 419.63, M_Rd,z 167.85 kNm | r = 451.96 kNm | — |
| Utilisation | 430.81 / 451.96 = **0.953** | ≤ 1.0 | **PASS** |
| Axis resistances | 451.62 kNm (θ = 0°); 231.33 kNm (θ = 90°) | — | — |
| Weakest direction | ≈ 218.3 kNm near θ = 100.5° (105° sample: 227.13) | — | — |
| Module default basis (bars deducted) | r = 450.3 kNm → 0.957 | conservative | PASS |
| Anchor — FEM-Design 19 §9.2.7 | 104.08 vs 104.1; 81.95 vs 81.96 kNm | −0.02 % / −0.01 % | ✓ |
| Cross-check — StructuralCodes 0.8.0 | 1 152 points; T-section 144 points | ≤ 0.002 % | ✓ |

## What This Post Does Not Cover

This is the cross-section check only: N_Ed and the moments are the design values already found, and slenderness and second-order effects (§5.8.6–§5.8.8) are the subject of [post #4](https://blog.civion.cloud/2026/11/16/ec2-column-slenderness.html), [post #7](https://blog.civion.cloud/2026/12/08/ec2-biaxial-bending-column.html) and post #11 (coming 18 January 2027). Shear, crack width and detailing are separate checks.

The surface is built on the §3.1.7(1) parabola-rectangle diagram — the basis of both anchors. The §3.1.7(3) rectangular block (and its Note's 10 % reduction) is the other EC2 alternative and is not used here.

Eq (5.39) is not applied: the exponent table has no value for a T-section. The §5.8.9(3) exemption concerns separate uniaxial checks and is not part of this surface check.

## Download

📥 [Download the full calculation spreadsheet](/assets/ec2-nmm-surface-arbitrary-section.xlsx)

The workbook carries the inputs, the demand and the resistance point, the full point at θ* (the bar table, the concrete resultants and the compression-zone polygon), the 24-direction M–M table at N_Ed, the FEM-Design anchor and the StructuralCodes cross-check — as values only. It is free, no email gate. If something does not reconcile with your own calculation, email me at hugo@civion.cloud and I will look at it.

## What I'm Building

T-sections, hollow sections, wall piers — the shapes where the simplified biaxial tables run out — are what Civion's Section N-M-M Analysis module is for: an arbitrary outline with straight edges and arcs, holes and any bar layout; the N–M–M surface at the axial levels you choose; a load-case grid that finds the governing demand; the check read on the surface; PDF and Excel reports. If that sounds useful, Civion is live in early access — free during early access, no payment details. Create an account at [app.civion.cloud](https://app.civion.cloud/register) and run this calculation yourself — or open it in the designer without an account — the section and demand above are preloaded — at [app.civion.cloud](https://app.civion.cloud/app/modules/section-analysis?example=nmm-post13).

---