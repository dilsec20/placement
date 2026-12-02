# ⚡ SSC CHSL / CGL Quantitative Aptitude — Quick Shortcuts & Variations

> **Exam Target:** SSC CHSL Tier-I (25 Questions · 15–20 Min Target)
> Clean formula boxes, plain Unicode math, and separated steps for fast revision.

---

## 📑 Chapter Index

1. [Number System & Simplification](#1-number-system--simplification)
2. [LCM & HCF](#2-lcm--hcf)
3. [Percentage](#3-percentage)
4. [Profit, Loss & Discount](#4-profit-loss--discount)
5. [Ratio, Proportion, Mixture & Average](#5-ratio-proportion-mixture--average)
6. [Simple & Compound Interest](#6-simple--compound-interest)
7. [Time, Work & Pipes-Cisterns](#7-time-work--pipes-cisterns)
8. [Time, Speed & Distance (Trains, Boats & Races)](#8-time-speed--distance-trains-boats--races)
9. [Geometry](#9-geometry)
10. [Mensuration (2D & 3D)](#10-mensuration-2d--3d)
11. [Trigonometry & Heights-Distances](#11-trigonometry--heights-distances)
12. [Algebra & Data Interpretation](#12-algebra--data-interpretation)

---

## 1. Number System & Simplification

### 1.1 Composite Divisibility Rules (72, 88, 99, 7/11/13)

```text
Divisible by 72      →  Check 8 (last 3 digits) AND 9 (sum of digits)
Divisible by 88      →  Check 8 (last 3 digits) AND 11 (odd sum − even sum = 0 or 11k)
Divisible by 99      →  Check 9 AND 11 (or sum 2-digit pairs from right)
Divisible by 7,11,13 →  Any 6-digit repeated number (abcabc) is divisible by 1001 = 7 × 11 × 13
```

**Example:** If `789x531y2` is divisible by 72, find `5x − 3y` for maximum y.
- Step 1: Last 3 digits `1y2` must be divisible by 8. Testing y = 9 gives 192 ÷ 8 = 24, so max y = 9.
- Step 2: Sum of digits = 7 + 8 + 9 + x + 5 + 3 + 1 + 9 + 2 = 44 + x.
- Step 3: Nearest multiple of 9 is 45, so x = 1.
- Answer: 5(1) − 3(9) = **−22**

**Variations:**
- For minimum y: test from y = 0 upward (112 ÷ 8 = 14 gives min y = 1).
- For 88: always fix the last 3 digits with 8 first, then find the middle digit with 11.

---

### 1.2 Unit Digit Cyclicity

```text
Last Digit 0, 1, 5, 6  →  Unit digit never changes (same digit)
Last Digit 4           →  4^(odd) = 4   |  4^(even) = 6
Last Digit 9           →  9^(odd) = 9   |  9^(even) = 1
Last Digit 2, 3, 7, 8  →  Divide power n by 4 and take remainder r:
                          • If r = 1, 2, 3 → use power r
                          • If r = 0       → use power 4
```

**Example:** Unit digit of 264¹⁰² + 264¹⁰³.
- Step 1: 4^(even) ends in 6.
- Step 2: 4^(odd) ends in 4.
- Step 3: 6 + 4 = 10 → Unit digit = **0**

**Variations:**
- Factorial powers (n!): for n ≥ 4, n! is always divisible by 4, so replace n! with power 4.
- Subtraction borrow: if 17¹⁹⁹⁹ − 13¹⁹⁹⁹ gives 3 − 7, borrow 10 → 13 − 7 = 6.

---

### 1.3 Factors & Trailing Zeros

For N = pᵃ × qᵇ × rᶜ (prime factorization, with p = 2):

```text
Total factors           = (a + 1)(b + 1)(c + 1)
Even factors            = a × (b + 1)(c + 1)
Odd factors             = (b + 1)(c + 1)
Product of all factors  = N ^ (Total factors / 2)
Trailing zeros in n!    = ⌊n/5⌋ + ⌊n/25⌋ + ⌊n/125⌋ + ...
```

**Example:** Trailing zeros in 125!
- 125/5 + 125/25 + 125/125 = 25 + 5 + 1 = **31**

**Variations:**
- Factors of N divisible by k: divide N by k first, then count total factors of (N / k).

---

### 1.4 Remainder Shortcuts

```text
(aⁿ + bⁿ) is divisible by (a + b)       → when n is ODD
(aⁿ − bⁿ) is divisible by (a − b)       → for ALL n
(aⁿ − bⁿ) is divisible by (a + b)       → when n is EVEN
xⁿ ÷ (x − 1)                            → Remainder is always 1
xⁿ ÷ (x + 1)                            → Remainder = 1 (n even), Remainder = x or −1 (n odd)
```

**Example:** Remainder when 67⁶⁷ + 67 is divided by 68.
- Step 1: 67 leaves remainder −1 when divided by 68.
- Step 2: (−1)⁶⁷ + (−1) = −1 − 1 = −2.
- Step 3: Convert negative remainder: 68 − 2 = **66**

---

## 2. LCM & HCF

### 2.1 Core Identities

```text
HCF(a, b) × LCM(a, b) = a × b

Fractions:
  LCM = (LCM of Numerators) / (HCF of Denominators)
  HCF = (HCF of Numerators) / (LCM of Denominators)

Numbers in ratio a : b with HCF = H (where a, b are co-prime):
  Numbers = Ha, Hb
  LCM     = Hab
```

**Example:** Two numbers have HCF = 12 and sum = 120. How many pairs exist?
- Step 1: Let numbers be 12a and 12b. So 12a + 12b = 120 → a + b = 10.
- Step 2: Pick co-prime pairs (a, b) summing to 10: (1, 9) and (3, 7).
- Answer: **2 pairs**

### 2.2 Remainder Types

```text
Least number leaving SAME remainder r by a, b, c
  = LCM(a, b, c) + r

Least number leaving DIFFERENT remainders r₁, r₂, r₃ (where a − r₁ = b − r₂ = c − r₃ = d)
  = LCM(a, b, c) − d

Greatest divisor leaving SAME remainder (unknown r) on a, b, c
  = HCF(|a − b|, |b − c|, |c − a|)

Greatest divisor leaving remainders r₁, r₂, r₃ on a, b, c
  = HCF(a − r₁, b − r₂, c − r₃)
```

**Example:** Greatest number dividing 43, 91, 183 leaving the same remainder each time.
- Differences: 91 − 43 = 48, 183 − 91 = 92, 183 − 43 = 140.
- Answer: HCF(48, 92, 140) = **4**

---

## 3. Percentage

### 3.1 Fraction-to-Percentage Table

```text
1/2  = 50%        1/6  = 16.67%    1/10 = 10%       3/8 = 37.5%
1/3  = 33.33%     1/7  = 14.28%    1/11 = 9.09%     5/8 = 62.5%
1/4  = 25%        1/8  = 12.5%     1/12 = 8.33%     7/8 = 87.5%
1/5  = 20%        1/9  = 11.11%    1/16 = 6.25%     4/7 = 57.14%
```

### 3.2 Successive Change & Constant Expenditure

```text
Successive change (x% then y%)       = x + y + (x × y) / 100
Equal +x% and −x% change             = Always Net Loss of x² / 100 %

A is x% MORE than B → B is less by   = [ x / (100 + x) ] × 100 %
A is x% LESS than B → B is more by   = [ x / (100 − x) ] × 100 %

Constant Expenditure Rule:
  If Price rises by +1/n → Consumption must fall by 1/(n + 1)
  If Price falls by −1/n → Consumption can rise by 1/(n − 1)
```

**Example:** Price of sugar rises by 25%. By what % should consumption decrease so expenditure stays the same?
- Step 1: +25% = +1/4.
- Step 2: Decrease = 1 / (4 + 1) = 1/5 = **20%**

**Variation (Expenditure also changes by +e%):**
- Compare (100 ± price%) directly to (100 ± expenditure%).
- E.g. Price +20% (120) and Expenditure +8% (108): Consumption changes from 120 → 108, a drop of 12/120 = **10%**.

---

## 4. Profit, Loss & Discount

```text
CP of x articles = SP of y articles   →  Profit/Loss % = [(x − y) / y] × 100 %

Two items sold at SAME SP (+x%, −x%)  →  Always Net Loss = x² / 100 %
Two items with SAME CP (+x%, −x%)     →  Net Profit/Loss = 0 %

MP / CP = (100 + Profit%) / (100 − Discount%)

"Buy x Get y Free"                    →  Discount % = [y / (x + y)] × 100 %

Selling Price Shift                   →  CP = (Change in SP / Change in %) × 100

Dishonest Shopkeeper:
  SP / CP = [(100 + Markup%) / 100] × [(100 − Discount%) / 100] × (Promised Weight / Actual Weight)
```

**Example:** Marked 40% above CP and given 25% discount. Find profit %.
- Apply successive +40% and −25%:
- 40 − 25 − (40 × 25)/100 = 15 − 10 = **5% profit**

---

## 5. Ratio, Proportion, Mixture & Average

```text
Mean proportional of a, b       = √(ab)
Third proportional to a, b      = b² / a
Fourth proportional to a, b, c  = (b × c) / a

Milk left after n replacements (Volume V, replaced x each time):
  Milk left = V × (1 − x/V)ⁿ

Average when person replaced (n persons, average shifts by ±Δ):
  New person value = Old person value ± (n × Δ)

Wrong entry corrected:
  New Average = Old Average + (Correct − Wrong) / n
```

**Example:** From 40 L milk, 4 L is removed and replaced with water twice. Find milk left.
- Step 1: Remaining fraction each time = 1 − 4/40 = 9/10.
- Step 2: 40 × (9/10)² = 40 × 0.81 = **32.4 L**

---

## 6. Simple & Compound Interest

```text
Simple Interest:
  If sum becomes n times in T years  →  R × T = 100(n − 1)
  Time to become m times             →  T₂ / T₁ = (m − 1) / (n − 1)

Compound Interest:
  If sum becomes k times in T years  →  Becomes kᵐ times in (m × T) years

CI − SI Difference:
  2 years:  D₂ = P × (R / 100)²
  3 years:  D₃ = D₂ × (3 + R/100)

Rate from 2-year SI & CI:
  R % = [ 2 × (CI − SI) / SI ] × 100 %

2 Equal Annual CI Installments X:
  P = X / (1 + R/100) + X / (1 + R/100)²
```

**Example:** For 2 years, SI = ₹400 and CI = ₹420. Find Rate and Principal.
- Step 1: 1-year SI = ₹200. Extra ₹20 is interest on ₹200.
- Step 2: R = (20 / 200) × 100 = **10%**.
- Step 3: 10% of P = 200 → P = **₹2,000**.

---

## 7. Time, Work & Pipes-Cisterns

```text
Two workers (a, b days individually)    →  Together = (a × b) / (a + b)
Together = x; A = x + a; B = x + b      →  x = √(ab)
MDH Chain Rule                          →  (M₁ × D₁ × H₁ × E₁) / W₁ = (M₂ × D₂ × H₂ × E₂) / W₂
Pipe fills in a hrs, with leak in b hrs →  Leak empties full tank in (a × b) / (b − a) hrs

Leaving k days BEFORE completion:
  Add (k × leaving person's daily work) to Total Work, then divide by total efficiency!
```

**Example:** A (12 days) and B (18 days) start together; A leaves 3 days before completion. Total days?
- Step 1: Total work = LCM(12, 18) = 36 units. Efficiencies: A = 3, B = 2.
- Step 2: Add back A's 3 missing days: 36 + (3 × 3) = 45 units.
- Step 3: Total days = 45 ÷ (3 + 2) = **9 days**

---

## 8. Time, Speed & Distance (Trains, Boats & Races)

```text
Conversion:   km/h × (5/18) = m/s   |   m/s × (18/5) = km/h

Average Speed (2 equal distances) = 2xy / (x + y)
Average Speed (3 equal distances) = 3xyz / (xy + yz + zx)

Early / Late Distance Formula:
  D = [ (S₁ × S₂) / |S₁ − S₂| ] × Δt

Stoppage Time per Hour:
  Min/hr = [ (S_without − S_with) / S_without ] × 60

Boats & Streams (u = boat speed, v = stream speed):
  Downstream D = u + v  |  Upstream U = u − v
  u = (D + U) / 2       |  v = (D − U) / 2
  Same distance times t₁ (down), t₂ (up) →  u / v = (t₂ + t₁) / (t₂ − t₁)
  Round-trip time T for distance d       →  d = T(u² − v²) / (2u)

Meeting & Continuing (times t₁, t₂ after crossing):
  S₁ / S₂ = √(t₂ / t₁)
```

**Example:** Walking at 3/4 of usual speed, a man is 15 min late. Find usual time.
- Step 1: Speed ratio = 4 : 3 → Time ratio = 3 : 4.
- Step 2: Difference 1 unit = 15 min → Usual time = 3 × 15 = **45 min**

---

## 9. Geometry

```text
Triangle Centres:
  Incentre (I)      →  ∠BIC = 90° + ∠A / 2
  Excentre (E)      →  ∠BEC = 90° − ∠A / 2
  Circumcentre (O)  →  ∠BOC = 2 × ∠A
  Orthocentre (H)   →  ∠BHC = 180° − ∠A
  Angle between Angle Bisector & Altitude from A = |∠B − ∠C| / 2

Right Triangle (legs a, b; hypotenuse c):
  Inradius r = (a + b − c) / 2   |   Circumradius R = c / 2

Equilateral Triangle (side a):
  Height h = (√3 / 2)a   |   r = a / (2√3)   |   R = a / √3   |   R : r = 2 : 1

Apollonius Median Theorem:
  AB² + AC² = 2(AD² + BD²)

Circle Power & Tangents:
  Intersecting Chords       →  PA × PB = PC × PD
  Tangent & Secant          →  PT² = PA × PB
  Direct Common Tangent     →  √[ d² − (R − r)² ]
  Transverse Common Tangent →  √[ d² − (R + r)² ]
  Two Touching Circles      →  DCT = 2√(Rr)

Regular n-sided Polygon:
  Exterior angle = 360° / n  |  Interior sum = (n − 2) × 180°  |  Diagonals = n(n − 3)/2
```

---

## 10. Mensuration (2D & 3D)

```text
Must-Know Pythagorean Triplets:
  (3, 4, 5), (5, 12, 13), (7, 24, 25), (8, 15, 17), (9, 40, 41), (11, 60, 61), (20, 21, 29)

Equal Perimeter Rule        →  Area order: Circle > Square > Equilateral Triangle
Same Base & Height (h = r)  →  Volume ratio: Cylinder : Hemisphere : Cone = 3 : 2 : 1
Melting & Recasting         →  Number of small solids = Volume(large) / Volume(small)

Percentage Scaling:
  Radius/Side +x% → Area/CSA/TSA changes by: 2x + x²/100 %
  Radius/Side +x% → Volume changes by applying +x% successively 3 times
                    (+10% → +33.1%  |  −10% → −27.1%  |  +20% → +72.8%)

Path inside/outside rectangle (l × b, width w):
  Area = 2w(l + b ± 2w)    [+ for outside, − for inside]
```

**Example:** How many spherical balls of radius 1 cm can be made from a sphere of radius 8 cm?
- Ratio of radii = 8 : 1 → Number of balls = 8³ = **512**

---

## 11. Trigonometry & Heights-Distances

```text
Reciprocal Identities:
  sec θ + tan θ = k       ⇒  sec θ − tan θ = 1/k
  cosec θ + cot θ = k     ⇒  cosec θ − cot θ = 1/k

Coefficient Swap:
  a sin θ + b cos θ = c   ⇒  a cos θ − b sin θ = ±√(a² + b² − c²)

Special Value = 2:
  sin θ + cosec θ = 2     ⇒  sinⁿθ + cosecⁿθ = 2  (same for cos/sec & tan/cot)

Complementary Angles (α + β = 90°):
  tan α × tan β = 1   |   cot α × cot β = 1   |   sin²α + sin²β = 1

Max / Min Values:
  a sin θ + b cos θ          →  Max = +√(a² + b²),  Min = −√(a² + b²)
  a sin²θ + b cosec²θ        →  Min = 2√(ab) if a ≤ b, else (a + b)

Heights & Distances:
  30°–60°–90° sides ratio    =  1 : √3 : 2
  45°–45°–90° sides ratio    =  1 : 1 : √2
  Elevation 30° → 60° (d)    →  h = (d√3) / 2  ,  remaining distance = d / 2
  Elevation 30° → 45° (d)    →  h = d(√3 + 1) / 2
```

**Example:** If sec θ + tan θ = 5, find sin θ.
- Step 1: sec θ − tan θ = 1/5.
- Step 2: Add both: 2 sec θ = 5 + 1/5 = 26/5 → sec θ = 13/5.
- Step 3: Using triplet (5, 12, 13): sin θ = **12/13**

---

## 12. Algebra & Data Interpretation

### 12.1 Power Ladder for x ± 1/x = k

```text
Given x + 1/x = k:                 Given x − 1/x = k:
  x² + 1/x² = k² − 2                 x² + 1/x² = k² + 2
  x³ + 1/x³ = k³ − 3k                x³ − 1/x³ = k³ + 3k
  x⁴ + 1/x⁴ = (k² − 2)² − 2          x⁴ + 1/x⁴ = (k² + 2)² − 2
  x⁵ + 1/x⁵ = P₂ × P₃ − k            x⁵ − 1/x⁵ = (x² + 1/x²)(x³ − 1/x³) − k
  x⁶ + 1/x⁶ = (k³ − 3k)² − 2         x⁶ + 1/x⁶ = (k³ + 3k)² + 2
  x − 1/x   = ±√(k² − 4)             x + 1/x   = ±√(k² + 4)

Instant Special Cases:
  x + 1/x = 2   ⇒  x = 1             x + 1/x = −2   ⇒  x = −1
  x + 1/x = 1   ⇒  x³ = −1           x + 1/x = −1   ⇒  x³ = +1
  x + 1/x = √3  ⇒  x⁶ = −1  (any two powers differing by 6 cancel to 0!)
```

**Example:** If x + 1/x = 3, find x⁵ + 1/x⁵.
- Step 1: x² + 1/x² = 3² − 2 = 7
- Step 2: x³ + 1/x³ = 3³ − 3(3) = 18
- Step 3: x⁵ + 1/x⁵ = (7 × 18) − 3 = 126 − 3 = **123**

### 12.2 Three-Variable Identities & DI

```text
a³ + b³ + c³ − 3abc = (a + b + c) × [(a + b + c)² − 3(ab + bc + ca)]
                    = ½(a + b + c) × [(a − b)² + (b − c)² + (c − a)²]

If a + b + c = 0               →  a³ + b³ + c³ = 3abc
If a, b, c have equal gap d    →  a³ + b³ + c³ − 3abc = 3d²(a + b + c)

Pie Chart Angles:   100% = 360°  |  1% = 3.6°  |  5% = 18°  |  25% = 90°
```

---
*📌 Revise the formula boxes right before your 23 Dec exam — clean, fast, zero clutter!*
