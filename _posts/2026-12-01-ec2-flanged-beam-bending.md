---
layout: post
title: "EC2 §6.1: Flanged (T-) Beam Bending Design — Effective Flange Width and Moment Capacity (Free Download)"
date: 2026-12-01
description: "Step-by-step EC2 flanged (T-) beam design: effective flange width to §5.3.2.1, the flange/web branch of the stress block, bar selection against 347.6 kNm, the sagging minimum steel on the web and the hogging minimum on b_eff, plus the §9.2.1.2(1) support partial-fixity check. Free workbook."
tags: [EC2, bending, flanged, t-beam, effective width, worked example]
---

## The Problem

The same 6 m office beam as the shear and bending posts is not a rectangle: it carries a 180 mm slab, and at 4.5 m centres the slab works with the beam whenever the beam sags. EC2 lets us replace that real, shear-lagged flange with a narrower effective width — but only inside limits, and only where the flange is in compression. This post works the flanged design end to end: effective width to §5.3.2.1, the stress-block branch that decides whether the block stays in the flange or drops into the web, bar selection, the §9.2.1.1 minimum steel that deliberately ignores the flange, and the §9.2.1.2(1) support check where the flange is in tension and counts for nothing.

## The Relevant Clauses

- §5.3.2.1(2)–(3), Eqs (5.7), (5.7a), (5.7b), Figures 5.2 and 5.3: effective flange width at all limit states; b_eff,i = 0.2·b_i + 0.1·l_0 ≤ 0.2·l_0 and ≤ b_i, with l_0 the distance between points of zero moment
- §5.3.2.1(4): for structural analysis, a constant flange width may be assumed over the whole span, taken at the span section
- §5.3.2.1(1)P: the effective width depends on the transverse reinforcement — an assumed condition, not a free gift
- §6.1(2)P: plane sections remain plane; tensile strength of the concrete is ignored; concrete stresses from §3.1.7 and steel stresses from §3.2
- §3.1.6(1)P, Eq (3.15): f_cd = α_cc · f_ck / γ_C — α_cc = 1.0 is the recommended value (check your National Annex)
- §3.1.7(3), Eqs (3.19) and (3.21): rectangular stress block, λ = 0.8 and η = 1.0 for f_ck ≤ 50 MPa
- §3.2.7(2) and (4): f_yd = f_yk / γ_S, E_s = 200 GPa
- §5.5(4), Eq (5.10a): neutral-axis limit for linear analysis — δ ≥ k₁ + k₂·x_u/d; at δ = 1 this gives x_u/d ≤ 0.448 for f_ck ≤ 50 MPa. §5.6.3(2) separately caps x_u/d at 0.45 in yield-hinge regions of continuous members; this simply supported beam uses the δ = 1 value as a conservative screen.
- §9.2.1.1(1), Eq (9.1N): minimum steel, with b_t the mean width of the tension zone — for a T-beam with the flange in compression, only the web width counts
- §9.2.1.1(3): maximum steel, A_s,max = 0.04·A_c (recommended)
- §9.2.1.2(1), Notes 1 and 2: even on simple supports, the support section is designed for partial fixity of at least β₁ = 0.15 of the span moment, and the §9.2.1.1(1) minimum still applies
- §8.2(2): minimum clear spacing between bars
- EN 1990 Eq (6.10): persistent design situation, γ_G = 1.35, γ_Q = 1.5

All values below are the EN 1992-1-1 recommended (CEN) values. Check your National Annex before relying on any of them. The method is cross-checked against the Designer's Guide to EN 1992-1-1 and EN 1992-1-2 (§5.2.3 for flanged sections, Chapter 3 for effective width); the two independent routes agree to rounding; the Guide's f_av/β constants differ slightly, as the Step 8 parenthetical notes.

## Input Data

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| Span L | 6,000 | mm | Simply supported |
| b_w | 300 | mm | Web width |
| h | 600 | mm | Overall depth |
| h_f | 180 | mm | Slab thickness |
| Beam centres | 4,500 | mm | Office grid |
| g_k | 35 | kN/m | Permanent, as posts #1/#5 — includes the slab (≈7.8 kN/m² at 4.5 m) |
| q_k | 20 | kN/m | Office + movable partitions (≈4.4 kN/m² at 4.5 m) |
| f_ck | 30 | MPa | C30/37 |
| f_yk | 500 | MPa | B500B |
| c_nom | 35 | mm | XC1, structural class S4 (as the shear post) |
| Links | H8 | mm | Two legs |
| Main bars | 4H25 | — | Selected in Step 6 |
| Max aggregate d_g | 20 | mm | For the spacing check |

The loads are inherited deliberately: the series works one beam, and the T-section is what that beam has always been. At 4.5 m centres they correspond to about 7.8 kN/m² permanent and 4.4 kN/m² variable — an office floor with a heavy partitions allowance, not a warehouse. The series' earlier posts used a 5.0 m tributary width; this example uses 4.5 m so the inherited line loads correspond to a plausible office floor (judgment call 1).

## Step-by-Step Calculation

### Step 1: Material Properties

Unchanged from the earlier posts:

f_cd = α_cc × f_ck / γ_C = 1.0 × 30 / 1.5 = **20.0 MPa**

f_yd = f_yk / γ_S = 500 / 1.15 = **434.8 MPa**

ε_yd = f_yd / E_s = 434.8 / 200,000 = **0.002174** (2.174 ‰)

From §3.1.7(3): λ = 0.8, η = 1.0 for f_ck ≤ 50 MPa. From Table 3.1, C30/37: f_ctm = 2.9 MPa and ε_cu3 = 3.5 ‰.

### Step 2: Design Moment

w_d = 1.35 × 35 + 1.5 × 20 = **77.25 kN/m**

M_Ed = w_d × L² / 8 = 77.25 × 6.0² / 8 = **347.6 kNm**

### Step 3: Effective Flange Width

The flange outstands half the clear spacing to the next beam:

b_i = (4,500 − 300) / 2 = **2,100 mm**

For a simply supported beam the points of zero moment are the supports, so l_0 = L = 6,000 mm (§5.3.2.1(2), Figure 5.2). Eq (5.7a), with the geometric limit of Eq (5.7b) as the third term:

b_eff,i = min(0.2·b_i + 0.1·l_0, 0.2·l_0, b_i)
= min(0.2 × 2,100 + 0.1 × 6,000, 0.2 × 6,000, 2,100)
= min(420 + 600, 1,200, 2,100)
= min(**1,020**, 1,200, 2,100) = **1,020 mm**

The first term governs — not the 0.2·l_0 cap of 1,200 mm, and not the geometric limit b_i of 2,100 mm. Eq (5.7):

b_eff = b_w + 2·b_eff,i = 300 + 2 × 1,020 = **2,340 mm**

Two things about that number. First, it is not the slab width — the slab runs 4,500 mm, and 2,160 mm of it per beam is discounted for shear lag. Second, §5.3.2.1(4) permits carrying this constant width over the whole span for elastic analysis; the value at the span section is the one to take.

![T-beam effective flange width and ULS stress block](/assets/ec2-flanged-beam-bending.svg)

### Step 4: Which Branch of the Stress Block?

The stress block is only as wide as the compression zone at its own depth. Assume first that the whole 0.8x block sits inside the flange, so the section behaves as a 2,340 mm wide rectangle. Then solve:

M(x) = η × f_cd × b_eff × λx × (d − λx/2)

With d = 600 − 35 − 8 − 25/2 = **544.5 mm**:

347.6 × 10⁶ = 20 × 2,340 × 0.8x × (544.5 − 0.4x)

37,440x × (544.5 − 0.4x) = 347.6 × 10⁶

0.4x² − 544.5x + 9,284.7 = 0

x = [544.5 ± √(544.5² − 4 × 0.4 × 9,284.7)] / (2 × 0.4)

x = [544.5 ± √(296,480 − 14,856)] / 0.8 = [544.5 ± 530.7] / 0.8

The two roots are x = **17.27 mm** and x = 1,344 mm. The second is not a section — 0.8x = 1,075 mm, deeper than the 600 mm beam — so we keep the first.

Check the assumption: λx = 0.8 × 17.27 = **13.8 mm**, and h_f = 180 mm. The block sits comfortably inside the flange, so the rectangle of width b_eff is the correct model. The check is not optional: had λx exceeded h_f, the block would spill into the web and Step 8's equations would apply.

The Designer's Guide states the same screen as "the neutral axis at the ultimate limit state remains within the flange" (§5.2.3) — that is x ≤ h_f, the slightly stricter test, since the block is only 0.8x deep. Both pass by a wide margin: x = 17.27 mm and λx = 13.8 mm against 180 mm. If you design from the guide's charts, Fig. 5.7 carries an x/d scale for exactly this purpose: compare x/d with h_f/d. Here x/d = 0.032 against h_f/d = 0.331 (0.413 if you use the block-depth test λx ≤ h_f, which is less strict), so the rectangle of width b_eff is the right model.

### Step 5: Required Reinforcement

The concrete force:

C = η × f_cd × b_eff × λx = 20 × 2,340 × 0.8 × 17.27 = **646.6 kN**

z = d − λx/2 = 544.5 − 6.9 = **537.6 mm**

A_s,req = C / f_yd = 646,600 / 434.8 = **1,487 mm²**

Compare with the rectangular section from the bending post: 1,649 mm². The flange is worth 162 mm², about 10 %. That modest figure is the honest answer, and Step 11 explains why it is not larger.

### Step 6: Bar Selection

| Option | A_s (mm²) | M_Rd (kNm) | Utilisation | Verdict |
|--------|-----------|------------|-------------|---------|
| 3H25 | 1,473 | 344.2 | 1.01 | ✗ |
| 4H22 | 1,521 | 355.3 | 0.98 | ✓ |
| 4H25 | 1,963.5 | 457.0 | 0.76 | ✓ |
| 3H28 | 1,847 | 430.4 | 0.81 | ✓ |

3H25 is 1 % short — the flange nearly saves a bar, but not quite. 4H22 passes, but at 0.98 with no margin for a slightly different cover or concrete class. I keep **4H25**, the same steel as the shear and bending posts, so the series keeps working one beam. The flange's real dividend is not a smaller bar count here; it is the margin (0.86 → 0.76) and a much smaller compression zone.

### Step 7: Verify the Provided Section

For 4H25, A_s = 1,963.5 mm². The steel force at yield:

T = A_s × f_yd = 1,963.5 × 434.8 = **853.7 kN**

From C = T, still in the flange branch:

x = T / (η × f_cd × b_eff × λ) = 853,693 / (20 × 2,340 × 0.8) = **22.8 mm**

λx = 18.2 mm ≤ 180 mm ✓ (the branch is unchanged).

z = 544.5 − 0.4 × 22.8 = **535.4 mm**

M_Rd = T × z = 853.7 × 535.4 / 1,000 = **457.0 kNm**

Utilisation: M_Ed / M_Rd = 347.6 / 457.0 = **0.76** ✓

Steel strain at the ultimate limit state (concrete at ε_cu3), from strain compatibility (§6.1(2)P):

ε_s = ε_cu3 × (d − x) / x = 3.5 × (544.5 − 22.8) / 22.8 = **80.1 ‰** (hypothetical, capped at f_yd)

That is about 37 times ε_yd — but it is the strain at **M_Rd**, not at M_Ed. At M_Ed the section is elastic: the cracked transformed section on b_eff = 2,340 mm gives σ_s ≈ 340 MPa and ε_s ≈ 1.70 ‰ (≈335 MPa / 1.68 ‰ if the full 4,500 mm slab width participates), both below ε_yd = 2.174 ‰. M_Rd is defined with the concrete at ε_cu3, so the concrete does reach crushing there; the flange has moved the neutral axis from 149 mm (the rectangular section's required x) to 17 mm, which is why the steel strain at M_Rd is so large.

A conservative ductility screen uses the §5.5(4) δ = 1 limit, Eq (5.10a) — for a simply supported beam it is a screen, not a redistribution requirement. With k₁ = 0.44 and k₂ = 1.25(0.6 + 0.0014/ε_cu2) = 1.25 at ε_cu2 = 3.5 ‰, no redistribution (δ = 1) gives x_u/d ≤ 0.448. Provided x/d = 22.8/544.5 = **0.042** — an order of magnitude clear of the limit.

### Step 8: When the Block Drops into the Web

The flange branch is only valid while λx ≤ h_f. Past that, compression is carried by two widths, and the section is no longer a rectangle:

C_web = η·f_cd·b_w·λx, acting at λx/2 from the top

C_flange = η·f_cd·(b_eff − b_w)·h_f, acting at h_f/2

M(x) = C_web·(d − λx/2) + C_flange·(d − h_f/2)

For this section the switch happens at λx = h_f = 180 mm, i.e. x = 225 mm, and the moment there is:

M* = η × f_cd × b_eff × h_f × (d − h_f/2) = 20 × 2,340 × 180 × (544.5 − 90) / 10⁶ = **3,829 kNm**

Eleven times the design moment. For an office beam at a normal spacing the block stays in the flange — but the equations are not decoration. A narrow-flange member with a heavy moment does reach them: at b_eff = 600 mm and M = 1,150 kNm, the same two-part block gives x = **334.3 mm** and A_s,req = **6,175 mm²** — 3.8 % of the web, a heavily congested 300 mm web. The workbook carries the switch moment M* and one illustrative web-branch case; the script carries the solver for other geometries.

The Designer's Guide (§5.2.3) gives the same equilibrium as a decomposition that is far easier to do by hand: let the flange overhangs carry their own force and moment, then design the web as a rectangle for what is left.

M_flange = η·f_cd·(b_eff − b_w)·h_f·(d − h_f/2)

For the narrow-flange case, M_flange = 20 × 300 × 180 × 454.5 / 10⁶ = **490.9 kNm**, so the 300 mm web carries 1,150 − 490.9 = **659.1 kNm**, giving x = **334.3 mm**. The steel splits as A_f = 20 × 300 × 180 / 434.8 = **2,484 mm²** for the overhangs plus **3,691 mm²** for the web — **6,175 mm²** in total, the same answer as the quadratic. (The guide's own Eqs D5.10/D5.11 use the parabolic-rectangular constants fav and β; with the CEN rectangular block the decomposition is identical in structure.)

The guide's practical conclusion is worth quoting: "From experience, it will only very infrequently be necessary to do other than consider a flanged beam as rectangular." The Step 4 check is what tells you when that experience does not apply.

Where does the section stop yielding? At the balanced point, x_bal/d = ε_cu3/(ε_cu3 + ε_yd) = 0.617, so x_bal = 335.9 mm — already in the web branch. That section would need A_s,bal = 20,599 mm² — above the web-only A_s,max of 7,200 mm², though below the effective-overhang T maximum of 21,888 mm² — and would resist 3,999 kNm. The demand is 0.09 of that. This is why the post does not spend time on an "over-reinforced" warning: the flange makes it unreachable in this geometry.

### Step 9: Detailing

Minimum steel, §9.2.1.1(1) Eq (9.1N) — and this is where a T-beam differs from a rectangle. The clause defines b_t as the mean width of the tension zone, and for a T-beam with the flange in compression only the web counts:

b_t = b_w = 300 mm

A_s,min = max(0.26 × f_ctm / f_yk, 0.0013) × b_t × d
= max(0.26 × 2.9 / 500, 0.0013) × 300 × 544.5
= max(0.001508, 0.0013) × 163,350 = **246 mm²** ✓

Maximum steel, §9.2.1.1(3): on the effective-overhang T area A_c,eff = 300 × 600 + 2 × 1,020 × 180 = 547,200 mm² (the actual gross slab width 4,500 mm would give 936,000 mm²; using the effective overhangs is conservative),

A_s,max = 0.04 × 547,200 = **21,888 mm²** ✓

A stricter reading applies the 4 % to the web only: 0.04 × 180,000 = 7,200 mm². Neither binds at 1,963.5 mm²; the ambiguity is recorded in the workbook.

Reinforcement ratio: ρ = 1,963.5 / 547,200 = **0.36 %** on the effective-overhang area (0.21 % on the actual gross T).

Clear spacing, §8.2(2):

s_clear = (300 − 2 × 35 − 2 × 8 − 4 × 25) / 3 = **38 mm**

The minimum is max(1.0 × 25, 20 + 5, 20) = **25 mm** with 20 mm aggregate, so 38 mm passes. The flange does not give the bars more room — the web still has 300 mm to work in.

### Step 10: The Support Section

The flange is in tension at the support. The compression block for the support moment sits in the 300 mm web, but the tension zone includes the flange: the §9.2.1.1(1) minimum is checked on b_t = b_eff = 2,340 mm, not on the web alone: Note 2 to §9.2.1.1(1) applies the web-only reduction only when the flange is in compression, and in hogging the flange is in tension, so b_t is the mean tension-zone width, taken as the §5.3.2.1 effective flange width. EC2 §9.2.1.2(1) does not let a simply supported beam pretend to be pinned: in monolithic construction the support section is designed for partial fixity of at least β₁ of the maximum span moment. β₁ is a National Annex parameter; we adopt 0.15 as the design assumption.

M_fix = 0.15 × 347.6 = **52.1 kNm**

With 4H25 top bars, d_top = 600 − 35 − 8 − 25/2 = 544.5 mm. On the 300 mm web:

20 × 300 × 0.8x × (544.5 − 0.4x) = 52.1 × 10⁶

4,800x × (544.5 − 0.4x) = 52.1 × 10⁶

x = **20.3 mm**, z = 544.5 − 8.1 = **536.4 mm**

A_s,req = 20 × 300 × 0.8 × 20.3 / 434.8 = **224 mm²**

4H25 = 1,963.5 mm². With x = 177.9 mm the lever arm is 473.4 mm, so M_Rd = 853.7 × 473.4 / 1,000 = **404.1 kNm**, utilisation **0.13** ✓.

Keep the two requirements apart. The 15 % is a strength requirement on the section — a moment, not a minimum-steel rule. The §9.2.1.1(1) minimum is separate and governs the support bar choice: on b_t = b_eff = 2,340 mm and d_top = 544.5 mm it gives **1,921 mm²**, which 2H16 (402 mm²) does not clear; 4H25 (1,963.5 mm²) does. The Designer's Guide expresses the 15 % requirement in area terms, as 0.15 × A_st,span (Fig. 10.12); taken on the required span steel that is 0.15 × 1,487 = 223 mm², matching the 224 mm² above. Strength is met with large margin; the minimum steel is what sets the support bars.

Shear is unaffected: the resistance takes b_w = 300 mm, so the H8 links at 250 mm centres from the shear post stand unchanged.

### Step 11: What the Flange Actually Buys

The effective width changes the compression zone, not the lever arm by much — and once x is small, z ≈ d, which is nearly fixed. Hence the modest saving:

| Quantity | Rectangular web only | Flanged, b_eff = 2,340 mm |
|----------|---------------------:|--------------------------:|
| A_s required | 1,649 mm² | 1,487 mm² |
| x required | 149.4 mm | 17.3 mm |
| z | 484.7 mm | 537.6 mm |
| x/d required | 0.274 | 0.032 |
| 4H25 utilisation | 0.86 | 0.76 |

And past a point, more flange buys almost nothing:

| Beam centres | b_eff (mm) | x (mm) | A_s,req (mm²) |
|--------------|-----------:|-------:|--------------:|
| 1.5 m | 1,500 | 27.1 | 1,498 |
| 3.0 m | 2,040 | 19.8 | 1,490 |
| 4.5 m | 2,340 | 17.3 | 1,487 |
| 6.0 m | 2,640 | 15.3 | 1,485 |

Quadrupling the beam spacing quadruples the slab available, yet A_s,req moves by less than 1 %. The flange's real dividends are stiffness (deflection, outside this post), a smaller compression zone, and a larger margin against the ductility limit — not a smaller bar call. Design the beam you are going to detail, not the flange you could claim.

## Result Summary

| Check | Value | Reference | Ratio | Result |
|-------|-------|-----------|-------|--------|
| M_Rd | 457.0 kNm | M_Ed = 347.6 kNm | 0.76 | ✅ |
| A_s required | 1,487 mm² | 1,963.5 mm² (4H25) | 0.76 | ✅ |
| λx within flange | 18.2 mm | h_f = 180 mm | 0.10 | ✅ |
| x/d provided | 0.042 | 0.448 (§5.5(4), δ = 1) | 0.09 | ✅ |
| ε_s at M_Rd (hypothetical) | 80.1 ‰ | ε_yd = 2.174 ‰ | 36.8 | ✅ |
| σ_s at M_Ed | ≈340 MPa (≈335 full-slab) | f_yd = 434.8 MPa | 0.78 | ✅ |
| A_s,min span (§9.2.1.1(1), b_t = web, sagging) | 1,963.5 mm² | 246 mm² | 0.13 | ✅ |
| A_s,min support (§9.2.1.1(1), b_t = b_eff, hogging) | 1,963.5 mm² | 1,921 mm² | 1.02 | ✅ |
| A_s,max (§9.2.1.1(3), effective T) | 1,963.5 mm² | 21,888 mm² | 0.09 | ✅ |
| Clear bar spacing (§8.2(2)) | 38 mm | 25 mm | 0.66 | ✅ |
| Support M_Rd, 4H25 (§9.2.1.2(1)) | 404.1 kNm | 52.1 kNm | 0.13 | ✅ |

**Ratio convention.** The ratio column mixes four definitions by design. Strength rows (M_Rd, support) are demand/capacity; the steel and spacing rows are required-or-minimum/provided (A_s required, A_s,min span, clear spacing); the λx, x/d, σ_s and A_s,max rows are provided/limit; the A_s,min support row is provided/minimum. The ε_s row is provided/limit and passes when ≥ 1.

## What This Post Does Not Cover

Shear, crack width and column design have their own worked examples in this series. Deflection is not checked — the T-section's stiffness benefit is real, but it needs b_eff in the serviceability model; the Designer's Guide's Table 8.1 tabulates cracked-section x/d and I for flanged beams if you need them. Anchorage and curtailment, continuous beams and the spreading of hogging steel over the flange (§9.2.1.2(2); the guide's Fig. 10.14 shows the arrangement), transverse reinforcement in the flange, fire and seismic design are all outside this example. The flange is assumed composite and its transverse reinforcement (the slab's own) intact, per §5.3.2.1(1)P.

## The Download

📥 [Download the full calculation spreadsheet](/assets/ec2-flanged-beam-bending.xlsx)

The workbook carries the worked values, the switch moment M* and one illustrative web-branch case — the inputs, the effective width terms, the branch check, the quadratic, the bar options, the detailing and the support check — as values only. The script carries the solver for other geometries. It is free, no email gate. If something in it does not reconcile with your own calculation, email me at hugo@civion.cloud and I will look at it.

## What I'm Building

A flanged beam exposes the quiet assumptions in a bending check: which width is in compression, whether the block stays in the flange, and where the flange stops existing. I'm building Civion's EC2 Beam Designer to keep those assumptions visible — every intermediate value on the page, not just the utilisation. If that sounds useful, Civion is live in early access — free during early access, no payment details. Create an account at [app.civion.cloud](https://app.civion.cloud/register) and run this calculation yourself — or open the EC2 Beam Designer without an account, at [app.civion.cloud](https://app.civion.cloud/app/modules/rc-beam-design).
