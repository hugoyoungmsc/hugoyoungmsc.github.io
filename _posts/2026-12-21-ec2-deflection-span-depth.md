---
layout: post
title: "EC2 §7.4.2: Deflection Control by Span/Depth — Complete Worked Example (Free Download)"
date: 2026-12-21
description: "Step-by-step EC2 §7.4.2 deflection check: the ρ/ρ₀ branch of Eqs (7.16a)/(7.16b), the §7.4.2(2) 310/σ_s factor, the 0.8 flanged-section factor, and the 7 m partition rule — one slab that fails by 18 % and one beam that passes. Free workbook."
tags: [EC2, deflection, serviceability, span-depth, worked example]
---

## The Problem

A slab that passes bending can still be unserviceable. EC2 offers two routes: limit the span/depth ratio under §7.4.2 — the "calculations may be omitted" route — or calculate the deflection under §7.4.3. Most design offices use the first, and most of the time it is right. This post runs it on two members with the same 6 m span: the JRC slab on beams from the verification case, and the 300 × 600 beam from posts #1/#5.

The slab fails. At ρ = 0.44 % the base limit is 26.4; the §7.4.2(2) steel-stress adjustment raises it to 33.9; the actual ratio is 40.1. On the source's 310/σ_s route the slab needs about 18 % more steel (0.52 % provided); on the Eq (7.17) route the module uses it needs about 52 % (≈0.67 % provided), or a §7.4.3 check. The beam passes comfortably: ρ = 1.01 % puts it in the other branch of Eq (7.16), where the limit is 18.4 against an actual 11.0. The difference is not the span. It is which side of ρ₀ the reinforcement ratio falls on.

## The Relevant Clauses

- §7.4.1(4)–(5): the deflection limits — span/250 where the deflection is visible, span/500 after construction where it could damage adjacent parts
- §7.4.2(1)P: explicit calculation is generally unnecessary where simple rules, such as span/depth limits, are adequate
- §7.4.2(2): the limiting span/depth ratio from Expressions (7.16a) and (7.16b), multiplied by correction factors
- §7.4.2(2), Eq (7.16a): for ρ ≤ ρ₀ — l/d ≤ K[11 + 1.5√f_ck·ρ₀/ρ + 3.2√f_ck·(ρ₀/ρ − 1)^1.5]
- §7.4.2(2), Eq (7.16b): for ρ > ρ₀ — l/d ≤ K[11 + 1.5√f_ck·ρ₀/(ρ − ρ′) + (1/12)√f_ck·√(ρ′/ρ₀)]
- §7.4.2(2): ρ₀ = 10⁻³√f_ck; ρ is the required tension reinforcement ratio at mid-span (at the support for cantilevers); ρ′ is the required compression reinforcement ratio
- §7.4.2(2): the expressions assume σ_s = 310 MPa; where another stress applies, multiply by 310/σ_s
- §7.4.2(2), Eq (7.17): 310/σ_s = 500/(f_yk·A_s,req/A_s,prov) — the normally conservative assumption
- §7.4.2(2): multiply by 0.8 where b_eff/b_w > 3 for a flanged section
- §7.4.2(2): multiply by 7/l_eff for beams and slabs (not flat slabs) with spans over 7 m supporting partitions liable to damage; by 8.5/l_eff for flat slabs with a greater span over 8.5 m
- Table 7.4N: K = 1.0 simply supported, 1.3 end span, 1.5 interior span, 1.2 flat slab, 0.4 cantilever; for two-way slabs use the shorter span, for flat slabs the longer span

All values are the EN 1992-1-1 CEN recommended values. The JRC worked example uses its own suggested safety factors (γ_G = 1.3, γ_Q = 1.5); the series beam uses EN 1990 Eq (6.10) with γ_G = 1.35, γ_Q = 1.5. The clause does not care where the moment came from.

## Input Data

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| **Slab — JRC slab on beams** | | | |
| h | 180 | mm | JRC §3.2.1.5 |
| d | 144 | mm | JRC §3.3.1.3 (the JRC's §3.2.1.5 gives d = 143 mm) |
| Shorter span l | 6,000 | mm | Two-way slab |
| Effective span | 5,775 | mm | 6,000 − 100 − 125, as the JRC check |
| ρ | 0.44 | % | Required at mid-span 2–3 |
| f_ck | 25 | MPa | C25/30 |
| K | 1.3 | — | End span, Table 7.4N |
| M_Ek | 20.5 | kNm/m | Quasi-permanent SLS moment |
| M_Ed | 36.95 | kNm/m | ULS moment |
| **Beam — posts #1/#5** | | | |
| b_w × h | 300 × 600 | mm | Same beam as the series |
| d | 544.5 | mm | 600 − 35 − 8 − 12.5 |
| f_ck | 30 | MPa | C30/37 |
| f_yk | 500 | MPa | B500B |
| M_Ed | 347.6 | kNm | 77.25 kN/m over 6 m |
| A_s,req | 1,649 | mm² | Bending post |
| A_s,prov | 1,963.5 | mm² | 4H25 |
| K | 1.0 | — | Simply supported |

![Slab and beam span/depth limits against actual ratios](/assets/ec2-deflection-span-depth.svg)

## Step-by-Step Calculation

### Step 1: The Threshold — ρ₀

The clause has two equations, and the reinforcement ratio decides which one applies. The reference ratio is:

ρ₀ = 10⁻³√f_ck

For the slab (f_ck = 25): ρ₀ = 10⁻³ × 5.0 = **0.50 %**. The slab's required ratio is 0.44 %, so ρ ≤ ρ₀ and Eq (7.16a) applies.

For the beam (f_ck = 30): ρ₀ = 10⁻³ × 5.477 = **0.548 %**. The beam's required ratio is A_s,req/(b_w·d) = 1,649/(300 × 544.5) = **1.01 %**, so ρ > ρ₀ and Eq (7.16b) applies.

That is the whole story of this post in two lines. The slab is lightly reinforced for its depth; the beam is heavily reinforced. The two branches are not two ways of saying the same thing — they were fitted to different behavioural regimes, and the limit ratio moves accordingly.

### Step 2: The Slab Base Limit — Eq (7.16a)

With ρ ≤ ρ₀, the ratio ρ₀/ρ = 0.50/0.44 = 1.136:

l/d ≤ K[11 + 1.5√f_ck·ρ₀/ρ + 3.2√f_ck·(ρ₀/ρ − 1)^1.5]
= 1.3 × [11 + 1.5 × 5.0 × 1.136 + 3.2 × 5.0 × (0.136)^1.5]
= 1.3 × [11 + 8.52 + 0.81]
= 1.3 × 20.33
= **26.4**

The K = 1.3 is the end span of a continuous slab. If this were a simply supported slab, K = 1.0 and the limit would be 20.3; if it were an interior span, K = 1.5 and the limit would be 30.5. The structural system matters more than most of the terms.

### Step 3: The Steel-Stress Adjustment — §7.4.2(2)

Eq (7.16) was derived assuming σ_s = 310 MPa. The JRC example has the quasi-permanent moment M_Ek = 20.5 kNm/m against the ULS moment M_Ed = 36.95 kNm/m, so the steel stress under the SLS design load is estimated as:

σ_s = (M_Ek/M_Ed) × f_yd = (20.5/36.95) × 435 = **241.2 MPa**

The clause allows the limit to be multiplied by:

310/σ_s = 310/241.2 = **1.285**

so the adjusted limit is 26.4 × 1.285 = **33.9**.

Eq (7.17) gives the alternative without calculating σ_s explicitly:

500/(f_yk·A_s,req/A_s,prov) = 500/(500 × 1.0) = **1.0**

Here the source provides exactly what ULS requires, so the alternative factor is 1.0 and the base limit stands. Eq (7.17) estimates σ_s = 310·(f_yk/500)·A_s,req/A_s,prov; for f_yk = 500 MPa that is 310·A_s,req/A_s,prov, which overestimates σ_s when A_s,prov > A_s,req and is normally conservative. The 500 is the yield-strength reference in the estimate, not a stress replacing the 310.

### Step 4: The Slab Actual Ratio

The JRC check uses the effective span after deducting the support widths:

l_eff = 6,000 − 100 − 125 = **5,775 mm**

l/d = 5,775/144 = **40.1**

40.1 > 33.9. The slab fails the adjusted check by:

(40.1/33.9) − 1 = **18 %**

To pass on the source's 310/σ_s route, the provided steel must be about 18 % above the required 0.44 %, i.e. about 0.52 % provided (A_s,prov/A_s,req ≈ 1.18); ρ in Eq (7.16) remains the required 0.44 % — the JRC's conclusion. On the Eq (7.17) route the module uses, the alternative factor is A_s,prov/A_s,req, so the same slab needs 40.1/26.4 ≈ 1.52 — about 0.67 % provided (52 % more), not 0.52 %. The two routes answer different questions: the source's 18 % is the 310/σ_s first step, and it is not the steel that passes the Eq (7.17) check. The alternative is the refined §7.4.3 calculation, where the actual curvature is integrated instead of relying on the span/depth chart.

### Step 5: The Beam — Eq (7.16b)

The beam is a different branch. With ρ = 1.01 % > ρ₀ = 0.548 %, and a singly reinforced section (ρ′ = 0):

l/d ≤ K[11 + 1.5√f_ck·ρ₀/ρ + (1/12)√f_ck·√(ρ′/ρ₀)]
= 1.0 × [11 + 1.5 × 5.477 × 0.548/1.01 + 0]
= 11 + 4.46
= **15.46**

The Eq (7.17) factor uses the provided steel:

500/(f_yk·A_s,req/A_s,prov) = 500/(500 × 1,649/1,963.5) = **1.19**

Adjusted limit: 15.46 × 1.19 = **18.4**. The actual ratio is 6,000/544.5 = **11.02**. Utilisation: **0.60**. The beam passes with room to spare — and the extra steel is doing real work here, because the Eq (7.17) factor is what turns 15.5 into 18.4.

### Step 6: The Flanged-Section Factor

The beam in the flanged post is not a rectangle: b_eff = 2,340 mm against b_w = 300 mm, a ratio of 7.8. §7.4.2(2) requires the 0.8 factor when b_eff/b_w > 3:

limit = 18.4 × 0.8 = **14.7**

Actual 11.02 ≤ 14.7. The T-beam still passes, at 0.75 utilisation. That is a conservative hybrid: it applies the 0.8 factor to the rectangular beam's required steel. The flanged design's A_s,req = 1,487 mm² gives ρ = 0.910 %, a base limit of about 15.9, an Eq (7.17) factor of about 1.32 and a limit of about 16.8, utilisation 0.65; the conclusion is the same.

### Step 7: The Rules That Were Not Triggered

Two corrections in §7.4.2(2) do not apply here, but they catch people out:

- **The 7 m partition rule.** For beams and slabs other than flat slabs with spans over 7 m supporting partitions liable to be damaged, multiply by 7/l_eff (l_eff in metres). A 9 m span takes 7/9 = 0.78 on top of everything else.
- **The flat-slab rule.** For flat slabs with a greater span over 8.5 m, multiply by 8.5/l_eff.

The JRC flat slab is the useful comparison. Its Table 7.4N base value is 24 (K = 1.2, ρ ≈ 0.5 %), the 310/241 adjustment gives 30.9, and the actual ratio is 6,900/172 = 40.1 — the longer span less the support widths. That is 30 % on the 0.5 % table basis (0.5 → 0.65 %), or about 16 % on the actual 0.56 % required — not the slab-on-beams' 18 %. The longer span and the lower K both work against it.

### Step 8: The §7.4.2 Route in the Tool

Civion's beam module implements the complete §7.4.2 route below; the slab module shares it except for the flanged-section factor, since the slab route is rectangular:

- ρ = A_s,req/(b·d), the required ratio, as the clause says;
- Eq (7.16a) or (7.16b) by the ρ ≤ ρ₀ test, with ρ′ = 0 for singly reinforced sections;
- the Eq (7.17) factor 500/(f_yk·A_s,req/A_s,prov), with the provided area;
- the 0.8 flanged-section factor when b_eff/b_w > 3 (beam module only);
- actual ratio = span/d, with the span the analysis used.

It does not calculate σ_s, so it does not apply the 310/σ_s increase. That is deliberate: σ_s needs the SLS moment and a cracked-section estimate, and the conservative Eq (7.17) factor is the code's normally conservative route. On the JRC slab the module gives 26.43 against the published 26.4 and 40.0 against the published 40.1 — the verdict is the same. The module mapping uses d = 150 mm, a 6,000 mm span and A_s,req = A_s,prov = 660 mm²/m; the JRC source uses d = 144 mm and l_eff = 5,775 mm. The actual-ratio agreement is a numerical coincidence of the mapping, not a like-for-like reproduction. On the beam it gives 18.4 against an actual 11.0. If you want the σ_s route, the calculation is Step 3 above; the result is a longer limit, and it does not rescue the JRC slab.

## Result Summary

| Check | Value | Reference | Ratio | Result |
|-------|-------|-----------|-------|--------|
| Slab ρ / ρ₀ | 0.44 % / 0.50 % | Eq (7.16a) branch | — | — |
| Slab base l/d limit | 26.4 | Eq (7.16a), K = 1.3 | — | — |
| Slab σ_s | 241.2 MPa | M_Ek/M_Ed × f_yd | — | — |
| Slab 310/σ_s | 1.285 | §7.4.2(2) | — | — |
| Slab adjusted l/d limit | 33.9 | Base × 1.285 | — | — |
| Slab actual l/d | 40.1 | 5,775/144 | 1.18 | ✗ |
| Slab steel increase needed | 18 % (310/σ_s) / 52 % (Eq 7.17) | provided 0.44 → 0.52 % / → 0.67 % (ρ required stays 0.44 %) | — | — |
| Beam ρ / ρ₀ | 1.01 % / 0.548 % | Eq (7.16b) branch | — | — |
| Beam base l/d limit | 15.46 | Eq (7.16b), K = 1.0 | — | — |
| Beam Eq (7.17) factor | 1.19 | A_s,req/A_s,prov | — | — |
| Beam adjusted l/d limit | 18.4 | Base × 1.19 | — | — |
| Beam actual l/d | 11.02 | 6,000/544.5 | 0.60 | ✅ |
| Beam as T-beam, × 0.8 | 14.7 | b_eff/b_w = 7.8; conservative hybrid | 0.75 | ✅ |
| Flat slab actual l/d | 40.1 | 6,900/172 | — | (comparison) |

## What This Post Does Not Cover

§7.4.3 calculated deflection — the curvature-integration route — is the alternative when the span/depth check fails; it is not worked here. Creep and shrinkage, the derivation of the quasi-permanent combination, vibration, pre-camber and the deflection of cantilevers are outside the example. The 7 m and 8.5 m partition rules are stated but not triggered by these spans. The slab is treated as a one-way strip for the deflection check; a two-way slab uses the shorter span, as the clause says, but its load distribution and support stiffness are an analysis question, not a §7.4.2 question. The JRC example's load factors are its own; do not mix them with the EN 1990 1.35/1.5 series without re-deriving the moments.

The beam is the same section as posts #1/#5; the slab is the JRC verification case, not a designed floor. The Civion module reproduces the base limit and the actual ratio within 0.25 %; the 310/σ_s route is not implemented. The verification worksheet records the mapping and the route difference.

## The Download

📥 [Download the full calculation spreadsheet](/assets/ec2-deflection-span-depth.xlsx)

The workbook carries the principal values in this post — the two branches, the Eq (7.17) factors, the flanged factor, the flat-slab comparison — as values only. It is free, no email gate. If something in it does not reconcile with your own calculation, email me at hugo@civion.cloud and I will look at it.

## What I'm Building

Deflection is where a calculation that looked finished quietly stops being finished. I'm building Civion's EC2 Beam and Slab Designers to keep the §7.4.2 branch, the ρ/ρ₀ test and the correction factors visible on the results page, with the utilisation next to the limit rather than buried in a report. If that sounds useful, Civion is live in early access — free during early access, no payment details. Create an account at [app.civion.cloud](https://app.civion.cloud/register) and run this calculation yourself — or open the EC2 Beam Designer without an account, at [app.civion.cloud](https://app.civion.cloud/app/modules/rc-beam-design).