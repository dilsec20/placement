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
13. [Simplification, Speed Math & Presence-of-Mind Option Tricks](#13-simplification-speed-math--presence-of-mind-option-tricks)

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

Ignore all digits except the last digit of the base, then use its repeating cycle:

```text
Last Digit   Repeating Cycle         Rule for Exponent n
0, 1, 5, 6   Same digit always       No calculation needed
4            4, 6        (cycle 2)   4^(odd) = 4  |  4^(even) = 6
9            9, 1        (cycle 2)   9^(odd) = 9  |  9^(even) = 1
2            2, 4, 8, 6  (cycle 4)   Divide n by 4 and take remainder r:
3            3, 9, 7, 1  (cycle 4)     • r = 1 → 1st element
7            7, 9, 3, 1  (cycle 4)     • r = 2 → 2nd element
8            8, 4, 2, 6  (cycle 4)     • r = 3 → 3rd element
                                       • r = 0 → LAST (4th) element! (NEVER 1st!)
```

**Example 1 (r = 0 Rule):** Unit digit of 7⁶⁸⁸.
- Step 1: Cycle of 7 is 7, 9, 3, 1 (length = 4).
- Step 2: 688 mod 4 = 0 → take the LAST element = **1**.

**Example 2 (Adding/Subtracting Powers):** Unit digit of (847)⁵⁶ + (639)⁷³ and 2¹⁰⁰¹ + 3¹⁰⁰².
- For (847)⁵⁶ + (639)⁷³:
  - 7⁵⁶ → 56 mod 4 = 0 → last element = 1.
  - 9⁷³ → odd power = 9.
  - Add: 1 + 9 = 10 → Unit digit = **0**
- For 2¹⁰⁰¹ + 3¹⁰⁰²:
  - 2¹⁰⁰¹ → 1001 mod 4 = 1 → 2.
  - 3¹⁰⁰² → 1002 mod 4 = 2 → 9.
  - Add: 2 + 9 = 11 → Unit digit = **1**

**Variations:**
- Factorial powers (n!): for n ≥ 4, n! is always divisible by 4, so use remainder r = 0 (take the 4th/last element).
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

### 1.4 Remainder Shortcuts & Remainder Cycle Method

```text
1. Algebraic Divisibility:
   (aⁿ + bⁿ) is divisible by (a + b)   → when n is ODD
   (aⁿ − bⁿ) is divisible by (a − b)   → for ALL n
   (aⁿ − bⁿ) is divisible by (a + b)   → when n is EVEN
   xⁿ ÷ (x − 1)                        → Remainder is always 1
   xⁿ ÷ (x + 1)                        → Remainder = 1 (n even), Remainder = x or −1 (n odd)

2. General Cycle Method (aⁿ ÷ d):
   Step 1: Reduce base a mod d using nearest multiple (Number − Nearest multiple of d).
   Step 2: Find powers until remainder = 1 (cycle k) or −1 (cycle 2k) or repeats!
   Step 3: Divide exponent n by cycle_length → remainder r:
           • r = 1, 2, 3... → pick r-th element | r = 0 → pick LAST element (= 1)
   Rule: NEVER permanently replace d (e.g. 47 mod 7 uses 7×7=49 only to get a = −2; keep d = 7!).

3. Special Negative-Remainder Cycles (when aᵏ ≡ −1 mod d):
   • Cycle 4 (a² ≡ −1, e.g. d = a² + 1):  r = 1: a | r = 2: d−1 | r = 3: d−a | r = 0: 1
   • Cycle 6 (a³ ≡ −1, e.g. d = a³ + 1):  1: a,  2: a²,  3: d−1,  4: d−a,  5: d−a²,  0: 1
   • Cycle 8 (a⁴ ≡ −1, e.g. d = a⁴ + 1):  1: a,  2: a²,  3: a³,  4: d−1,  5: d−a,  6: d−a²,  7: d−a³,  0: 1
   *(Reduce a, a², a³ mod d whenever bigger than d!)*

4. Common Factor Cancellation, Zero Rule & Fermat:
   • Common factor k:    (k × a) mod (k × d) = k × (a mod d)  [ALWAYS multiply back by k!]
   • Direct zero:        If d divides aᵏ, ALL higher powers n ≥ k give remainder 0!
   • Fermat's Theorem:   If p is prime and p ∤ a, then a^(p−1) mod p = 1.
   • Remainder vs Unit:  Remainder mod 9 ≠ Unit Digit! (e.g. 17 ÷ 9 → rem 8, unit 7).
```

**Example 1 (r = 0 Rule & Big Modulus):**
- 2¹⁰ ÷ 7 (cycle 2, 4, 1; length 3): 10 mod 3 = 1 → **2** ; 2⁹ ÷ 7: 9 mod 3 = 0 → **1** (LAST element!).
- 7⁶⁸⁸ ÷ 400: 7²=49, 7⁴=2401 ≡ 1 (mod 400). Since 688 mod 4 = 0 → **1**.
- 2¹¹⁰ ÷ 9: Cycle of 2 mod 9 = (2, 4, 8, 7, 5, 1), length 6. 110 mod 6 = 2 → **4**.

**Example 2 (−1 Cycle Shortcuts — Solve in 3 Seconds!):**
- 15⁹⁸⁷⁶⁵⁴³ ÷ 226: Here 15² + 1 = 226 (Cycle 4). 43 mod 4 = 3 → d − a = 226 − 15 = **211**.
- 8²⁰²⁷ ÷ 19: 8³ = 512 = 19×27 − 1 ≡ −1 (mod 19) → Cycle 6. 2027 mod 6 = 5 → d − (a² mod d) = 19 − (64 mod 19) = 19 − 7 = **12**.
- 4²⁰³¹ ÷ 257: 4⁴ = 256 ≡ −1 (mod 257) → Cycle 8. 2031 mod 8 = 7 → 257 − 4³ = 257 − 64 = **193**.
- 59²⁰³¹ ÷ 17: Reduce base: 59 − 51 = 8. Now 8² = 64 → −4; 8⁴ = 16 ≡ −1 (Cycle 8). r = 7 → 17 − (8³ mod 17) = 17 − (−32 mod 17) = 32 mod 17 = **15**.

**Example 3 (Common Factor Cancellation & Zero Rule):**
- 2⁸² ÷ 96: Note 96 = 32 × 3 = 2⁵ × 3. Cancel 2⁵: 32 × (2⁷⁷ mod 3) = 32 × ((−1)⁷⁷ mod 3) = 32 × 2 = **64**.
- 2¹⁰⁵ ÷ 48: 48 = 16 × 3 = 2⁴ × 3. Cancel 16: 16 × (2¹⁰¹ mod 3) = 16 × 2 = **32**.
- 6²⁰²⁷ ÷ 72: 6³ = 216 = 72 × 3 → remainder **0** immediately!


### Visual Quick-Reference Diagrams

![Unit Digit Three-Bucket Shortcut](./images/ns_unit_digit_cycles.svg)

![Power Remainder & Cyclicity Method](./images/ns_remainder_cycle.svg)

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


### Visual Quick-Reference Diagrams

![LCM vs HCF Remainder Patterns](./images/lcm_remainder_cases.svg)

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


### Visual Quick-Reference Diagrams

![Price x Consumption = Expenditure](./images/pct_price_consumption.svg)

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


### Visual Quick-Reference Diagrams

![Golden CP-MP-SP Bridge](./images/pld_cp_sp_mp_triangle.svg)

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


### Visual Quick-Reference Diagrams

![Mixture & Alligation Cross Diagram](./images/rpa_alligation_cross.svg)

![Average Balance & Replacement](./images/rpa_average_deviation.svg)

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


### Visual Quick-Reference Diagrams

![3-Year CI Tree Method](./images/sci_ci_tree_method.svg)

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


### Visual Quick-Reference Diagrams

![LCM Total-Work Method & Add-Back Trick](./images/twp_lcm_efficiency.svg)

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

### Visual Quick-Reference Diagrams

![Early & Late Arrival Formula](./images/tsd_early_late.svg)

![Boats & Streams — Upstream vs Downstream](./images/tsd_boats_streams.svg)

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

### Visual Quick-Reference Diagrams

![Right-Angled Triangle Altitude & Radii](./images/geo_right_triangle.svg)

![Equilateral & Isosceles Triangle Geometry](./images/geo_equilateral_isosceles.svg)

![Direct & Transverse Common Tangents (DCT & TCT)](./images/geo_two_circles_tangents.svg)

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

### Visual Quick-Reference Diagrams

![Cuboid Diagonal & Three Adjacent Face Areas](./images/mens_cuboid_faces.svg)

![Cylinder : Hemisphere : Cone = 3 : 2 : 1 Volume Ratio](./images/mens_321_comparison.svg)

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

### Visual Quick-Reference Diagrams

![Heights & Distances Ratio Triangles (30-60-90 & 45-45-90)](./images/trig_special_ratios.svg)

![Two Angles of Elevation (30 to 60 & 30 to 45)](./images/trig_two_angles.svg)

---

## 12. Algebra & Data Interpretation

### 12.1 Power Ladder for x ± 1/x = k (Positive & Negative k)

```text
Given x + 1/x = k:                 Given x − 1/x = k:
  x² + 1/x² = k² − 2                 x² + 1/x² = k² + 2
  x² − 1/x² = ±k√(k² − 4)            x² − 1/x² = k√(k² + 4)
  x³ + 1/x³ = k³ − 3k                x³ − 1/x³ = k³ + 3k
  x⁴ + 1/x⁴ = (k² − 2)² − 2          x⁴ + 1/x⁴ = (k² + 2)² − 2
  x⁵ + 1/x⁵ = P₂ × P₃ − k            x⁵ − 1/x⁵ = (k² + 2)(k³ + 3k) − k = k⁵ + 5k³ + 5k
  x⁶ + 1/x⁶ = (k³ − 3k)² − 2         x⁶ + 1/x⁶ = (k³ + 3k)² + 2
  x − 1/x   = ±√(k² − 4)             x + 1/x   = ±√(k² + 4)

5-Second Pattern Recognition:
  • See x + 1/x = k → use MINUS adjustment (−2, −3k)
  • See x − 1/x = k → use PLUS adjustment (+2, +3k)
  • Negative k works with the EXACT same formulas — watch signs: (−)ᵒᵈᵈ = −, (−)ᵉᵛᵉⁿ = +

Instant Special Cases:
  x + 1/x = 2   ⇒  x = 1             x + 1/x = −2   ⇒  x = −1
  x + 1/x = 1   ⇒  x³ = −1           x + 1/x = −1   ⇒  x³ = +1
  x + 1/x = √3  ⇒  x⁶ = −1  (any two powers differing by 6 cancel to 0!)
```

**Example 1 (Positive k):** If x + 1/x = 3, find x⁵ + 1/x⁵.
- Step 1: x² + 1/x² = 3² − 2 = 7
- Step 2: x³ + 1/x³ = 3³ − 3(3) = 18
- Step 3: x⁵ + 1/x⁵ = (7 × 18) − 3 = 126 − 3 = **123**

**Example 2 (Negative k with Plus & Minus):**
- If x + 1/x = −3, find x³ + 1/x³:
  - (−3)³ − 3(−3) = −27 + 9 = **−18**
- If x − 1/x = −2, find x³ − 1/x³:
  - (−2)³ + 3(−2) = −8 − 6 = **−14**
- If x − 1/x = −3, find x² + 1/x²:
  - (−3)² + 2 = 9 + 2 = **11**

### 12.2 Three-Variable Identities & DI

```text
a³ + b³ + c³ − 3abc = (a + b + c) × [(a + b + c)² − 3(ab + bc + ca)]
                    = ½(a + b + c) × [(a − b)² + (b − c)² + (c − a)²]

If a + b + c = 0               →  a³ + b³ + c³ = 3abc
If a, b, c have equal gap d    →  a³ + b³ + c³ − 3abc = 3d²(a + b + c)

Pie Chart Angles:   100% = 360°  |  1% = 3.6°  |  5% = 18°  |  25% = 90°
```


### Visual Quick-Reference Diagrams

![Algebra Power Ladder (x +- 1/x = k)](./images/alg_power_ladder.svg)

![Pie Chart DI (3.6 deg = 1%)](./images/di_pie_chart_36deg.svg)

---

## 13. Simplification, Speed Math & Presence-of-Mind Option Tricks

> SSC CHSL asks **3–4 Simplification / Calculation questions** every shift. Before doing full calculation, **ALWAYS look at the 4 options first** — 70% of SSC simplification questions fall in 5 seconds using Unit Digit, Digital Sum, or Remainder!

### 13.1 The 5-Second Option-First Elimination Ladder

```text
Priority  Options Pattern                        Best Method
1         Different Unit Digits                  Unit Digit (mod 10)
2         Same Unit Digits                       Digital Sum (mod 9)
3         Same Unit Digit & Digital Sum          Last 2 Digits (mod 100) / Divisibility (3, 4, 8, 9, 11)
4         Large Powers                           Cycle Method (Unit Digit / DS / Remainder)
5         Options > 5% Apart                     Approximation / Range Check
```

---

### 13.2 Digital Sum (Digit Root / Cast-Out-9s) Method

Add digits repeatedly until 0–9 remains (10ⁿ mod 9 = 1). **Cancel 9 or any digits summing to 9** (treat 9 = 0). Keep original BODMAS operations — reduce each number FIRST, NEVER combine bases before powers!

```text
1. Rules for Digital Sum (DS):
   DS(A + B) = DS(A) + DS(B)         DS(A × B) = DS(A) × DS(B)
   DS(A − B) = DS(A) − DS(B)         (if negative, add 9!)
   DS(Aⁿ)    = (DS(A))ⁿ              (ignore decimal points & % signs completely!)

2. Negative DS Trick (Makes Big Powers Effortless!):
   5 ↔ −4  |  6 ↔ −3  |  7 ↔ −2  |  8 ↔ −1  |  9 ↔ 0
   Example: 8¹⁰⁰¹ → (−1)¹⁰⁰¹ = −1 → 8  |  34 → DS 7 → replace with −2!

3. Digital Sum Power Cycles (Modulo 9, max cycle length = 6):
   Base 0, 1, 9 → 0, 1, 0 (unchanged)   |  Base 3, 6 → ANY power ≥ 2 gives 0!
   Base 8       → 8, 1 (odd: 8, even: 1)
   Base 4       → 4, 7, 1 (cycle 3)     |  Base 7 → 7, 4, 1 (cycle 3 — swaps first 2!)
   Base 2       → 2, 4, 8, 7, 5, 1 (6)  |  Base 5 → 5, 7, 8, 4, 2, 1 (6 — reverse before 1!)
   Shortcut: For ANY base not divisible by 3, a⁶ mod 9 = 1!

4. Division Rule (Convert Denominator DS to 1):
   Denom DS = 2 → × 5  |  DS = 4 → × 7  |  DS = 5 → × 2  |  DS = 7 → × 4  |  DS = 8 → × 8
   Denom DS = 3, 6, 9 → CANNOT divide directly; cancel factor 3 or 9 from both first!
```

**Example 1 (Unit Digit + DS + Cancel-9s):** Evaluate: a + b = 20, ab = 84 ⇒ find a⁴ + b⁴.
Options: (A) 39012  (B) 39112  (C) 39332  (D) 39712
- Method A (Mental a = 14, b = 6): Reduce bases: 14 → 5, 6 → 6.
  - Repeated squaring: 5² = 25 → 7; 5⁴ = 7² = 49 → **4**. And 6² = 36 → **0**.
  - Total DS = 4 + 0 = **4**.
- Method B (Identity without finding a, b): a + b → 2, ab → 3.
  - a² + b² → 2² − 2(3) = −2 → 7 (or keep −2!).
  - a⁴ + b⁴ → (−2)² − 2(3)² = 4 − 18 = −14 → −14 + 18 = **4**.
- Check options (cancel 9s + pairs): (D) 39712 → drop 9 and (7+2) → 3 + 1 = **4**! Answer: **(D) 39,712**.

**Example 2 (High Powers with DS Cycles):** Find DS of 347²⁴ + 253¹² and 32²⁰²⁷ + 25²⁰²⁶ + 17²⁰²⁵.
- For 347²⁴ + 253¹²: Bases → 5²⁴ + 1¹². Since 3 ∤ 5 and 6 ∣ 24 ⇒ 5²⁴ → 1. Answer: 1 + 1 = **2**.
- For 32²⁰²⁷ + 25²⁰²⁶ + 17²⁰²⁵: Bases → 5²⁰²⁷ + 7²⁰²⁶ + 8²⁰²⁵.
  - 5⁵ (2027 mod 6 = 5) → 2 | 7¹ (2026 mod 3 = 1) → 7 | 8¹ (odd) → 8.
  - 2 + 7 + 8 = 17 → **8**.

**Example 3 (Three-Variable Cube Identity via Unit Digit & DS):** If a + b + c = 14, ab + bc + ca = 47, abc = 15, find a³ + b³ + c³.
Options: (A) 851  (B) 859  (C) 802  (D) 815
- Step 1 (Unit Digit FIRST!): a³+b³+c³ = (a+b+c)³ − 3(a+b+c)(ab+bc+ca) + 3abc.
- Take only last digits: 4³ − 3(4)(7) + 3(5) → 4 − 4 + 5 = **5**!
- Only (D) ends in 5 → **(D) 815** (and when two terms share same last digit like 7³ − 3(7)(14) + 3(8) → 3 − 4 + 4, cancel −4 + 4 = **3**!).

**Example 4 (Percentage, Decimal & Division DS):**
- 38% of 750 + 44% of 625: (2 × 3) + (8 × 4) = 6 + 32 = 38 → 11 → **2** (matches **560**).
- 2145 ÷ 13: DS(2145) = 3, DS(13) = 4 → multiply both by 7 → 21/28 = **3**/1 = **3** (matches **165**).

---

### 13.3 Lightning-Fast Squares & Perfect Square Detection

```text
1. Numbers Ending in 5:     N5² = [ N × (N + 1) ] | 25
   • 85²  = (8 × 9)  | 25 = 7225
   • 115² = (11 × 12)| 25 = 13225

2. Base 100 (76 to 125):    (100 ± d)² = (Number ± d) | d²   [keep 2 digits on right!]
   • 97²  = (97 − 3)  | 03² = 9409
   • 88²  = (88 − 12) | 144 = 76 | 144 → carry 1 → 7744
   • 107² = (107 + 7) | 07² = 11449

3. Base 50 (26 to 75):      (50 ± d)² = (25 ± d) | d²        [keep 2 digits on right!]
   • 46²  = (25 − 4)  | 4²  = 2116
   • 57²  = (25 + 7)  | 7²  = 3249
   • 62²  = (25 + 12) | 144 = 37 | 144 → carry 1 → 3844

4. Any 2-Digit Number AB²:  A² | 2AB | B²   (add carries right-to-left)
   • 74² = 49 | 56 | 16 → 49 | 57 | 6 → 5476
```

**Perfect Square Identification (4 Instant Rejection Checks!):**
When SSC asks *"Which of the following is/is NOT a perfect square?"*:

```text
Check 1 (Unit Digit):      NEVER ends in 2, 3, 7, or 8.
Check 2 (Digital Sum):     Digital Sum MUST be 1, 4, 7, or 9 ONLY!
                           (If DS = 2, 3, 5, 6, 8 → NEVER a perfect square!)
Check 3 (Mod 4 Remainder): Dividing by 4 gives remainder 0 or 1 ONLY (never 2 or 3!).
Check 4 (Last 2 Digits):   • Must match a square from 01² to 24² (memorize: ends in 5 → tens is 2;
                             ends in 6 → tens is ODD; ends in 1, 4, 9 → tens is EVEN!)
                           • Trailing zeros must ALWAYS be in an EVEN count (00, 0000).
```

**Example:** Which of these is a perfect square? (A) 7562  (B) 4539  (C) 5329  (D) 3846
- (A) ends in 2 → OUT (Check 1).
- (B) DS = 4+5+3+9 = 21 → 3 → OUT (Check 2 — not in 1, 4, 7, 9; also ends in 39, odd tens with 9!).
- (D) ends in 6 with EVEN tens digit 4 → OUT (Check 4 — squares ending in 6 always have ODD tens digit like 16, 36, 56, 76, 96!).
- (C) 5329: DS = 5+3+2+9 = 19 → **1**; 29 is even tens with 9; 29 ÷ 4 leaves 1 → **5329 (= 73²)** ✓

---

### 13.4 2-Second Cube Root & Fast Multiplication Hacks

```text
Cube Root Last-Digit Pairs:
  Same: 0→0, 1→1, 4→4, 5→5, 6→6, 9→9  |  Swaps: 2↔8, 3↔7

Multiply Shortcuts:
  × 5    →  ÷ 2 and add one 0          (48 × 5 = 240)
  × 25   →  ÷ 4 and add two 0s         (84 × 25 = 2100)
  × 125  →  ÷ 8 and add three 0s       (64 × 125 = 8000)
  × 99   →  (Number × 100) − Number    (47 × 99 = 4700 − 47 = 4653)
  × 11   →  Copy ends, add neighbours  (453 × 11 = 4 | 4+5 | 5+3 | 3 = 4983)

Same Tens & Units Sum = 10 (like 73 × 77):
  [T × (T + 1)] | [U₁ × U₂]  →  73 × 77 = (7 × 8) | (3 × 7) = 5621

Base-100 Multiplication (96 × 93):
  96 (−4) × 93 (−7)  →  (96 − 7) | (4 × 7) = 8928
```

**Example (Cube Root):** Find ∛175616.
- Step 1: Ends in 6 → last digit is **6**.
- Step 2: Cross out last 3 digits (`616`), left with `175`.
- Step 3: Largest cube ≤ 175 is 5³ = 125 (6³ = 216 > 175) → tens digit = **5**.
- Answer: **56**

---

### 13.5 Presence-of-Mind Algebra, Higher Powers (`Sₙ = xⁿ + 1/xⁿ`) & Option Tricks

Let `S₁ = x + 1/x = A` and `Sₙ = xⁿ + 1/xⁿ`. You can solve big powers like `x⁵`, `x⁶`, `x¹⁵`, `x⁴⁰`, `x⁶²⁵`, `x¹⁰²⁴`, `x²⁷⁰⁰` in seconds without expanding!

```text
1. Check x = 1, x = −1, or Special Cycles FIRST:
   x + 1/x = 2   ⇒ x = 1      → Sₙ = 2 for all n (and xⁿ − 1/xⁿ = 0)
   x + 1/x = −2  ⇒ x = −1     → Sₙ = +2 (even n), −2 (odd n)
   x + 1/x = 1   ⇒ x³ = −1    → x⁴⁰ + 1/x⁴⁰ = −x − 1/x = −1
   x + 1/x = √3  ⇒ x⁶ = −1    → x¹⁵ + 1/x¹⁵ = x³ + 1/x³ = 0

2. 5th-Power Golden Rules (B = x⁵ + 1/x⁵):
   • P1 (Same Unit Digit):  B mod 10 = A mod 10  (also true for S₅, S₂₅, S₁₂₅, S₆₂₅...!)
   • P2 (Divisibility):     B is divisible by A  (true for ALL positive odd powers S₃, S₅, S₇, S₁₅...)
   • P3 (Mod 4 / Mod 120):  B mod 4 = A mod 4    (in fact B mod 120 = A mod 120!)
   Caution: P1 does NOT hold for every odd power (check S₁₅ via S₅ → S₃ of S₅!).

3. Universal Power-Scaling & Recurrence Shortcuts:
   • Doubling (×2):   S₂ₙ = Sₙ² − 2         (powers 2, 4, 8, 16, 32, 64, 1024...)
   • Tripling (×3):   S₃ₙ = Sₙ³ − 3Sₙ       (powers 3, 6, 9, 15, 27, 729...)
   • Step Recurrence: Sₙ = A·Sₙ₋₁ − Sₙ₋₂    (S₀ = 2, S₁ = A — run ONLY on unit digits or mod 9!)

4. Unit-Digit Cycles of S₁, S₂, S₃... by Last Digit of A:
   A ends in 2 → always 2  |  A ends in 8 → 8, 2 (len 2)
   A ends in 4 → 4, 4, 2 (len 3)  |  A ends in 7 → 7, 7, 2 (len 3)  |  A ends in 9 → 9, 9, 2 (len 3)
   A ends in 1 → 1, 9, 8, 9, 1, 2 (len 6)  |  A ends in 3 → 3, 7, 8, 7, 3, 2 (len 6)
   A ends in 6 → 6, 4, 8, 4, 6, 2 (len 6)  |  A ends in 0 → 0, 8, 0, 2 (len 4)
```

**Example 1 (5th Power 3-Property Filter — 5 Seconds!):** If x + 1/x = 6, find x⁵ + 1/x⁵.
Options: (A) 6276  (B) 2726  (C) 6726  (D) 7662
- P1 (Same unit digit = 6): Eliminates (D) 7662.
- P2 (Divisible by 6 → digit sum ÷ 3): (A) 21 ✓ | (B) 17 ✗ | (C) 21 ✓.
- P3 (Same mod 4 as 6 → remainder 2): (A) 76 ÷ 4 = rem 0 ✗ | (C) 26 ÷ 4 = rem **2** ✓!
- Answer: **(C) 6,726**

**Example 2 (6th Power with Negative Digital Sum):** If x + 1/x = 6, find x⁶ + 1/x⁶.
Options: (A) 39204  (B) 39202  (C) 39206  (D) 39208
- Step 1: S₂ = 6² − 2 = 34 → DS = 3 + 4 = 7 → replace with **−2**!
- Step 2: S₆ = S₂³ − 3S₂ → (−2)³ − 3(−2) = −8 + 6 = −2 → −2 + 9 = **7**.
- Check option (B) 39202: drop 9, 3+2+0+2 = **7** → **(B) 39,202**!

**Example 3 (4th Power Pure Unit-Digit Trick):** If x + 1/x = 8, find x⁴ + 1/x⁴.
- Step 1: S₂ ends in 8² − 2 → 4 − 2 = 2 (no need to compute 62!).
- Step 2: S₄ ends in 2² − 2 = **2** (matches **3,842** instantly!).

**Example 4 (Giant Powers via Doubling, Tripling & 5th-Power):**
- If x + 1/x = 7, unit digit of x⁶²⁵ + 1/x⁶²⁵ (5⁴): Unit digit stays **7** at every ×5 step!
- If x + 1/x = 7, digital sum of x⁷²⁹ + 1/x⁷²⁹ (3⁶): 7 → −2; (−2)³ − 3(−2) = −2 forever ⇒ DS = −2 + 9 = **7**!
- If x + 1/x = 6, unit digit of x¹⁰²⁴ + 1/x¹⁰²⁴ (2¹⁰): S₁=6 → S₂=4 → S₄=4 → stays **4**!
- If x + 1/x = 8, unit digit of x¹⁵ + 1/x¹⁵: First S₅ ends in 8 (5th-power rule); then S₁₅ = S₅³ − 3S₅ → 8³ − 3(8) = 512 − 24 → **8**!
- If x + 1/x = 4, unit digit of x²⁷⁰⁰ + 1/x²⁷⁰⁰: From cycle `4, 4, 2` (len 3), since 2700 mod 3 = 0 → **2**!

**Example 5 (Last-Two-Digits Elimination Trick when Unit Digit & DS Tie):** Find a³ + b³ + c³ − 3abc if a + b + c = 17, ab + bc + ca = 21.
Options: (A) 3100  (B) 3842  (C) 4022  (D) 5032
- Value = 17 × (17² − 3 × 21). If (B) and (C) tie on unit digit (2) and DS (8), compute **only last 2 digits**:
- 17² = 289 → 89. So 17 × (89 − 63) = 17 × 26 = 442 → ends in **42** ⇒ **(B) 3,842**!

**Example 6 (Factor Divisibility Trap):** 19 × 27 × 11 + 88 × 9.
- Both terms contain **11** and **9** ⇒ answer MUST be divisible by **99** (only **6,435** works!).

---

### 13.6 Last Two / Three Digits (`mod 100`, `mod 1000`) & Divisor Lookup

```text
Divisor → Best Shortcut:
  9     → Digital Sum cycle (max len 6)       |  10    → Last 1 digit (max len 4)
  100   → Keep ONLY last 2 digits at each step|  1000  → Keep ONLY last 3 digits at each step
  10ⁿ   → Keep ONLY last n digits             |  Multi-divisor D (k×d): aⁿ mod d = (aⁿ mod D) mod d
```

**Examples (Repeated Squaring Keeping Only Last 2 or 3 Digits):**
- **3¹⁶ ÷ 100:** 3² = 9 → 3⁴ = 81 (or −19) → 3⁸ = (−19)² = 361 → 61 → 3¹⁶ = 61² = 3721 → **21**.
- **7²⁰²⁷ ÷ 100:** Cycle of 7 mod 100 is (07, 49, 43, 01) since 7⁴ = 2401 → 01. 2027 mod 4 = 3 → **43**.
- **7¹⁸ ÷ 100:** 18 mod 4 = 2 → 2nd element = **49**.
- **12⁸ ÷ 1000:** 12² = 144 → 12⁴ = 144² = 20736 → 736 → 12⁸ = 736² = 541696 → **696**.

---

### 13.7 Continued Fractions & Infinite Nested Radicals

```text
1. Infinite Nested Square Roots:
   √[ a + √(a + √(a + ...)) ]   [where a = n(n + 1)]  =  n + 1   (larger factor)
   √[ a − √(a − √(a − ...)) ]   [where a = n(n + 1)]  =  n       (smaller factor)
   General formula for any a:     [ √(4a + 1) ± 1 ] / 2   (+ for '+', − for '−')
   Product infinite root:         √[ a · √(a · √(a ...)) ] = a

2. Finite Nested Root (k times):  √[ a√(a√(a...)) ] = a ^ ( (2ᵏ − 1) / 2ᵏ )

3. Ladder (Continued) Fraction:
   1 / [ a + 1 / (b + 1/c) ] → work bottom-up using the row method!
```

**Example (Infinite Radical):** Find √[ 42 + √(42 + √(42 + ...)) ] ÷ √[ 20 − √(20 − √(20 − ...)) ].
- Step 1: Factor 42 = 6 × 7 → '+' sign picks larger factor = **7**.
- Step 2: Factor 20 = 4 × 5 → '−' sign picks smaller factor = **4**.
- Answer: **7 / 4 = 1.75**

---
*📌 Revise the formula boxes right before your 23 Dec exam — check Unit Digit, Digital Sum, and Mod 4/9/11 on the options FIRST before doing full calculation!*
