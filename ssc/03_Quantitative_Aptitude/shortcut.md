# ⚡ SSC CHSL / CGL Quantitative Aptitude — Complete Shortcuts, Tricks & Variations

> **Exam Target:** SSC CHSL Tier-I (25 Questions · 15–20 Min Target)  
> **Format Note:** Written in clean GitHub-friendly Unicode math (zero broken LaTeX) for instant reading on GitHub & mobile.  
> **How to use this sheet:** Every chapter gives you the **exact high-frequency SSC shortcut**, a **10-second solved example**, and **exam variations** where SSC twists the question.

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

### 1.1 Composite Divisibility Rules (72, 88, 99, 36, 45)
Break composite divisors into **co-prime** factors:
- **Divisible by 72:** Check **8** (last 3 digits) and **9** (sum of digits).
- **Divisible by 88:** Check **8** (last 3 digits) and **11** (`|Sum of odd-place digits − Sum of even-place digits| = 0, 11, 22...`).
- **Divisible by 99:** Check **9** and **11** (or sum 2-digit blocks from right; must be divisible by 99).
- **Divisible by 7, 11, 13:** Alternating sum of 3-digit blocks from right; any 6-digit repeated block `abcabc` is always divisible by `7 × 11 × 13 = 1001`.

> **Example:** If 9-digit number `789x531y2` is divisible by 72, find `5x − 3y` for maximum `y`.  
> - **⚡ Shortcut:** Last 3 digits `1y2` divisible by 8 → test `y = 9, 5, 1`: `192 ÷ 8 = 24`, so max `y = 9`.  
> - Digit sum = `7 + 8 + 9 + x + 5 + 3 + 1 + 9 + 2 = 44 + x`. Nearest multiple of 9 is 45 → `x = 1`.  
> - **Answer:** `5(1) − 3(9) = −22`.

**Variations:**
- **Minimum `y`:** Test from `y = 0` upward (`112 ÷ 8 = 14`, so min `y = 1`).
- **Divisible by 88:** Always fix the last 3 digits using **8** first, then solve the middle digit using **11**.

---

### 1.2 Unit Digit Cyclicity
| Last Digit of Base | Cyclicity | Rule for Power `n` |
| :--- | :---: | :--- |
| `0, 1, 5, 6` | `1` | Always same digit (`0, 1, 5, 6`) |
| `4, 9` | `2` | `4^(odd) → 4`, `4^(even) → 6` ; `9^(odd) → 9`, `9^(even) → 1` |
| `2, 3, 7, 8` | `4` | Divide `n` by `4`: remainder `r ∈ {1, 2, 3}`; if `r = 0`, take power **4** |

> **Example:** Unit digit of `(264)¹⁰² + (264)¹⁰³`.  
> - **⚡ Shortcut:** `4^(even) + 4^(odd) → 6 + 4 = 10` ⇒ Unit digit = **0**.

**Variations:**
- **Factorial powers (`n!`):** For `n ≥ 4`, `n!` is always divisible by 4, so treat the power as **4**.
- **Subtraction cases:** If `17¹⁹⁹⁹ − 13¹⁹⁹⁹` gives `3 − 7`, borrow 10: `13 − 7 = 6`.

---

### 1.3 Factors, Sum of Factors & Trailing Zeros
For `N = pᵃ × qᵇ × rᶜ`:
- **Total factors:** `(a + 1)(b + 1)(c + 1)`
- **Even factors:** `a(b + 1)(c + 1)` *(where `p = 2`)*
- **Odd factors:** `(b + 1)(c + 1)` *(ignore power of 2)*
- **Trailing zeros in `n!`:** `⌊n/5⌋ + ⌊n/25⌋ + ⌊n/125⌋ + ...`

> **Example:** Trailing zeros in `125!`.  
> - **⚡ Shortcut:** `125/5 + 125/25 + 125/125 = 25 + 5 + 1 = 31`.

**Variations:**
- **Product of all factors of `N`:** `N^(Total factors / 2)`.
- **Number of factors of `N` divisible by `k`:** Factor out `k` from `N` and count total factors of `N / k`.

---

### 1.4 Remainder Shortcuts
- `(aⁿ + bⁿ)` is always divisible by `(a + b)` when **`n` is odd**.
- `(aⁿ − bⁿ)` is always divisible by `(a − b)` for **all `n`**, and by `(a + b)` when **`n` is even**.
- `xⁿ ÷ (x − 1)` always gives remainder **1**.
- `xⁿ ÷ (x + 1)` gives remainder **1** if `n` is even, and **`x` (i.e. `−1`)** if `n` is odd.

> **Example:** Remainder when `67⁶⁷ + 67` is divided by `68`.  
> - **⚡ Shortcut:** `67 ≡ −1 (mod 68)` ⇒ `(−1)⁶⁷ + (−1) = −1 − 1 = −2` ⇒ `68 − 2 = 66`.

**Variations:**
- **Base difference > 1:** Rewrite `2³³ ÷ 9` as `(2³)¹¹ ÷ 9 = 8¹¹ ÷ 9` ⇒ `(−1)¹¹ = −1` ⇒ `9 − 1 = 8`.

---

## 2. LCM & HCF

### 2.1 Core Identities
- `HCF(a, b) × LCM(a, b) = a × b`
- **Fractions:** `LCM = (LCM of Numerators) / (HCF of Denominators)` ; `HCF = (HCF of Numerators) / (LCM of Denominators)`
- **Numbers in ratio `a : b` with `HCF = H`:** Numbers are `Ha` and `Hb`, `LCM = Hab` *(where `HCF(a, b) = 1`)*.

> **Example:** Two numbers have `HCF = 12` and sum `= 120`. How many such pairs exist?  
> - **⚡ Shortcut:** `12a + 12b = 120 ⇒ a + b = 10`. Co-prime pairs `(a, b)` summing to 10: `(1, 9)` and `(3, 7)` ⇒ **2 pairs**.

**Variations:**
- **Product given (`Ha × Hb = P`):** Find co-prime pairs `(a, b)` with `a × b = P / H²`.
- **LCM given:** `a × b = LCM / H`, count co-prime factor pairs of `LCM / H`.

---

### 2.2 Remainder Types (Least Number vs Greatest Divisor)
| Question Type | Formula |
| :--- | :--- |
| **Least number** leaving **same remainder `r`** when divided by `a, b, c` | `LCM(a, b, c) + r` |
| **Least number** leaving **different remainders** `r₁, r₂, r₃` where `a−r₁ = b−r₂ = c−r₃ = d` | `LCM(a, b, c) − d` |
| **Greatest divisor** leaving **same remainder** on `a, b, c` | `HCF(|a−b|, |b−c|, |c−a|)` |
| **Greatest divisor** leaving remainders `r₁, r₂, r₃` on `a, b, c` | `HCF(a − r₁, b − r₂, c − r₃)` |

> **Example:** Greatest number that divides `43, 91, 183` leaving the same remainder in each case.  
> - **⚡ Shortcut:** `HCF(91 − 43, 183 − 91, 183 − 43) = HCF(48, 92, 140) = 4`.

**Variations:**
- **4-digit / 5-digit largest or smallest number:** Take `LCM × k + r` (or `− d`) fitting the digit range.

---

## 3. Percentage

### 3.1 Must-Know Fraction Equivalents
```text
1/6 = 16.67%    1/7 = 14.28% (14 2/7%)   1/8 = 12.5%     1/9 = 11.11%
1/11 = 9.09%    1/12 = 8.33%             3/8 = 37.5%     5/8 = 62.5%
7/8 = 87.5%     4/7 = 57.14%             2/3 = 66.67%    5/6 = 83.33%
```

### 3.2 Successive % Change & Expenditure Invariance
- **Successive % change (`x%` then `y%`):** `Net % = x + y + (x × y) / 100` *(negative sign for decrease)*.
- **A is `x%` more than B ⇒ B is less than A by:** `[x / (100 + x)] × 100%` *(use `100 − x` if "less")*.
- **Ratio/Fraction shortcut:** If price rises by `+1/n`, reduce consumption by `1/(n + 1)` to keep expenditure constant!

> **Example:** Price of sugar rises by `25%`. By how much % must consumption decrease so expenditure stays the same?  
> - **⚡ Shortcut:** `+25% = +1/4` ⇒ Decrease = `1 / (4 + 1) = 1/5 = 20%`.

**Variations:**
- **Expenditure changes by `+E%` instead of `0%`:** Use `Price × Consumption = Expenditure`. E.g., Price `+20%` (`5 → 6`), Exp `+8%` (`25 → 27`), so Consumption = `27/6 : 25/5 = 4.5 : 5` ⇒ `−10%`.
- **Quantity bought for fixed ₹:** If price drops by `20%` (`5 → 4`), quantity rises `4 → 5` (`+1 unit`). If `+1 unit = 4 kg` for ₹320, new quantity = `20 kg` ⇒ new price = `₹16/kg`.

---

## 4. Profit, Loss & Discount

### 4.1 Direct SSC Golden Shortcuts
- **`CP` of `x` articles = `SP` of `y` articles:** `Profit/Loss % = [(x − y) / y] × 100%`
- **Two articles sold at SAME `SP`**, one at `+x%` profit and one at `−x%` loss: **Always Net Loss** `= x² / 100 %`
- **`MP–CP` Link:** `MP / CP = (100 + P%) / (100 − D%)` *(use `100 − L%` for loss)*
- **"Buy `x` Get `y` Free":** `Discount % = [y / (x + y)] × 100%`
- **Selling Price Shift:** If `SP` shifts from `P₁%` to `P₂%` (or loss `L₁%` to profit `P₂%`), `CP = (ΔSP / Δ%) × 100`.

> **Example:** Shopkeeper marks goods `40%` above CP and gives `25%` discount. Find profit %.  
> - **⚡ Shortcut:** Successive `+40%` and `−25%`: `40 − 25 − (40 × 25)/100 = 15 − 10 = 5% profit`.

**Variations:**
- **Dishonest Shopkeeper:** Combines markup `+m%`, discount `−d%`, and false weight (gives `w` grams instead of `W` grams):
  > **`SP / CP = [(100 + m)/100] × [(100 − d)/100] × (W / w)`**
- **Two articles with SAME `CP`** at `+x%` and `−x%`: Net profit/loss is **0%** *(do NOT apply `x²/100`)*.

---

## 5. Ratio, Proportion, Mixture & Average

### 5.1 Proportion & Cross-Method
- **Mean proportional** between `a, b`: `√(ab)`
- **Third proportional** to `a, b`: `b² / a`
- **Fourth proportional** to `a, b, c`: `(b × c) / a`
- **Income–Expenditure–Savings Cross Method:** If Income = `I₁ : I₂`, Expenditure = `E₁ : E₂`, Savings = `S₁, S₂`:
  > **`1 unit = |I₁S₂ − I₂S₁| / |I₁E₂ − I₂E₁|` (valid when `I₁E₂ ≠ I₂E₁`)**

### 5.2 Mixture Replacement Formula
If a vessel has `V` litres of pure milk, and `x` litres is removed and replaced with water **`n` times**:
> **`Milk left = V × (1 − x/V)ⁿ`**

> **Example:** From `40 L` milk, `4 L` is drawn and replaced with water twice. Find milk left.  
> - **⚡ Shortcut:** `40 × (1 − 4/40)² = 40 × (9/10)² = 40 × 0.81 = 32.4 L`.

**Variations:**
- **Different quantities drawn each time (`x₁, x₂`):** Multiply `V × (1 − x₁/V) × (1 − x₂/V)`.
- **Final Milk:Total ratio given:** Take the `n`-th root of `(Milk / Total)` to find `(1 − x/V)`.

### 5.3 Average Replacement & Wrong Entry
- **Person replaced (`n` persons, average changes by `±Δ`):** `New value = Old value ± nΔ`
- **Wrong entry corrected:** `New Avg = Old Avg + (Correct − Wrong) / n`
- **Consecutive odd/even/AP numbers:** `Average = Middle term = (First + Last) / 2`.

> **Example:** Average weight of 8 men increases by `1.5 kg` when a man of `65 kg` is replaced by a new man. Find new man's weight.  
> - **⚡ Shortcut:** `65 + 8 × 1.5 = 65 + 12 = 77 kg`.

---

## 6. Simple & Compound Interest

### 6.1 Doubling / Tripling Shortcuts
- **SI:** If a sum becomes `n` times in `T` years ⇒ `R × T = 100(n − 1)`.  
  To become `m` times at same rate: `T₂ / T₁ = (m − 1) / (n − 1)`.
- **CI:** If a sum becomes `k` times in `T` years, it becomes `kᵐ` times in **`mT` years**!

> **Example:** Under CI, a sum doubles in 5 years. In how many years will it become 8 times?  
> - **⚡ Shortcut:** `8 = 2³` ⇒ `3 × 5 = 15 years`.

### 6.2 CI − SI Difference Shortcuts
- **For 2 years:** `D₂ = P × (R / 100)²`
- **For 3 years:** `D₃ = P × (R / 100)² × (3 + R/100) = D₂ × (3 + R/100)`
- **Rate from SI & CI of 2 years:** `R% = [2(CI − SI) / SI] × 100%`

> **Example:** For 2 years, `SI = ₹400` and `CI = ₹420`. Find rate `R` and principal `P`.  
> - **⚡ Shortcut:** 1st year SI = `₹200`, extra `₹20` is interest on `₹200` ⇒ `R = (20/200) × 100 = 10%`.  
> - `10% of P = 200` ⇒ `P = ₹2,000`.

**Variations:**
- **Half-yearly / Quarterly / 8-monthly:** Adjust `R_eff = R × (months / 12)` and `n = (total months) / (period months)`.
- **CI Installments (2 equal annual installments `X` at rate `R%`):**
  > **`P = X / (1 + R/100) + X / (1 + R/100)²`**  
  *(Ratio trick: if `R = 10% → 10:11`, square for 2nd yr `100:121`, equalize installments to 121).*

---

## 7. Time, Work & Pipes-Cisterns

### 7.1 Standard Shortcuts
- **2 workers (`a, b` days together):** `(a × b) / (a + b)`
- **Together = `x` days; A alone = `x + a`, B alone = `x + b`:** `x = √(ab)`
- **MDH Chain Rule:** `(M₁ × D₁ × H₁ × E₁) / W₁ = (M₂ × D₂ × H₂ × E₂) / W₂`
- **Leaving `k` days BEFORE completion:** Add `k × (leaving person's 1-day work)` to Total Work, then divide by combined efficiency!

> **Example:** A and B can do a work in 12 and 18 days. They start together, but A leaves 3 days before completion. Total days?  
> - **⚡ Shortcut:** Total Work = `LCM(12, 18) = 36`. Efficiencies: `A = 3, B = 2`.  
> - A leaves 3 days early ⇒ add `3 × 3 = 9` units: `(36 + 9) / (3 + 2) = 45/5 = 9 days`.

**Variations:**
- **Alternate days:** Group 2-day cycle work first; handle remainder carefully on the last day.
- **Pipes with leak:** If pipe fills in `a` hrs, with leak fills in `b` hrs ⇒ Leak empties full tank in `(a × b) / (b − a)` hrs.

---

## 8. Time, Speed & Distance (Trains, Boats & Races)

### 8.1 Core Shortcuts
- **Unit conversion:** `km/h × (5/18) = m/s` ; `m/s × (18/5) = km/h`
- **Average speed (equal distances at `x, y`):** `2xy / (x + y)` *(3 equal distances: `3xyz / (xy + yz + zx)`)*
- **Early/Late trick:** Reaching at speed `S₁` vs `S₂` with total time difference `Δt`:
  > **`D = [ (S₁ × S₂) / |S₁ − S₂| ] × Δt`**
- **With & Without Stoppages:** `Stoppage min/hr = [(S_without − S_with) / S_without] × 60 min`

> **Example:** Walking at `3/4` of usual speed, a man is 15 min late. Find usual time.  
> - **⚡ Shortcut:** Speed ratio `4 : 3` ⇒ Time ratio `3 : 4`. Difference `1 unit = 15 min` ⇒ Usual time = `3 × 15 = 45 min`.

### 8.2 Boats, Streams & Circular Track
- **Downstream (`D`) = `u + v`, Upstream (`U`) = `u − v`** ⇒ `u = (D + U) / 2`, `v = (D − U) / 2`
- **Same distance downstream (`t₁`) and upstream (`t₂`):** `u / v = (t₂ + t₁) / (t₂ − t₁)`
- **Round-trip time `T` for distance `d`:** `d = T(u² − v²) / (2u)`
- **Circular Track (`L`):**
  - First meeting anywhere: `L / v_rel` *(subtract speeds in same direction, add in opposite)*.
  - First meeting at **starting point**: `LCM(L/v₁, L/v₂, ...)`.

---

## 9. Geometry

### 9.1 Triangle Centre Angles (Instant Answers!)
| Centre | Angle Formula |
| :--- | :--- |
| **Incentre (`I`)** *(internal angle bisectors)* | `∠BIC = 90° + ∠A / 2` |
| **Excentre (`E`)** *(external angle bisectors)* | `∠BEC = 90° − ∠A / 2` |
| **Circumcentre (`O`)** | `∠BOC = 2∠A` |
| **Orthocentre (`H`)** | `∠BHC = 180° − ∠A` |
| **Angle between bisector & altitude** from `A` | `|∠B − ∠C| / 2` |

- **Right triangle (`a, b, c`):** Inradius `r = (a + b − c) / 2`, Circumradius `R = c / 2`
- **Equilateral triangle (side `a`):** `h = (√3 / 2)a`, `r = a / (2√3)`, `R = a / √3` (`R : r = 2 : 1`)
- **Apollonius Median Theorem:** `AB² + AC² = 2(AD² + BD²)`

### 9.2 Circle Power & Tangent Shortcuts
- **Intersecting chords (`AB, CD` at `P`):** `PA × PB = PC × PD`
- **Secant & Tangent (`PT` tangent, `PAB` secant):** `PT² = PA × PB`
- **Two circles (radii `R, r`, centre distance `d`):**
  - Direct Common Tangent (`DCT`) = `√[d² − (R − r)²]`
  - Transverse Common Tangent (`TCT`) = `√[d² − (R + r)²]`
  - If circles touch externally (`d = R + r`): `DCT = 2√(Rr)`
- **Regular `n`-sided polygon:** Each exterior angle = `360° / n`, sum of interior angles = `(n − 2) × 180°`, diagonals = `n(n − 3) / 2`.

---

## 10. Mensuration (2D & 3D)

### 10.1 High-Speed Mensuration Ratios
- **Pythagorean Triplets to memorize:** `(3,4,5)`, `(5,12,13)`, `(7,24,25)`, `(8,15,17)`, `(9,40,41)`, `(11,60,61)`, `(20,21,29)`.
- **Equal Perimeter Rule:** `Circle > Square > Equilateral Triangle` *(Circle has max area)*.
- **Melting & Recasting:** `Number of small solids = Volume(large) / Volume(small)` *(π always cancels!)*.
- **Same base & height (`r, h = r`) Volume Ratio:**
  > **`Cylinder : Hemisphere : Cone = 3 : 2 : 1`**

> **Example:** How many spherical lead balls of radius `1 cm` can be made from a solid sphere of radius `8 cm`?  
> - **⚡ Shortcut:** Ratio of radii = `8 : 1` ⇒ Number of balls = `8³ = 512`.

**Variations:**
- **`%` change in radius `r` (`+x%`):**
  - Area / CSA / TSA changes by `2x + x²/100 %`
  - Volume of sphere / cube changes by successive `x%` applied **3 times** (e.g., `+10% → +33.1%`, `−10% → −27.1%`).
- **Path inside/outside rectangle (`l × b`, width `w`):** `Area = 2w(l + b ± 2w)` *(`+` outside, `−` inside)*.

---

## 11. Trigonometry & Heights-Distances

### 11.1 SSC Instant-Solve Identities
1. If `sec θ + tan θ = k` ⇒ `sec θ − tan θ = 1/k` *(Same for `cosec θ ± cot θ`)*
2. If `a sin θ + b cos θ = c` and `a cos θ − b sin θ = x` ⇒ `x = ±√(a² + b² − c²)`
3. `sin θ + cosec θ = 2` ⇒ `sinⁿθ + cosecⁿθ = 2` *(Same for `cos θ + sec θ = 2` and `tan θ + cot θ = 2`)*
4. **Complementary pair (`α + β = 90°`):** `tan α · tan β = 1`, `cot α · cot β = 1`, `sin²α + sin²β = 1`, `cos²α + cos²β = 1`
5. **Max / Min value of `a sin θ + b cos θ`:** `±√(a² + b²)`
6. **Min value of `a sin²θ + b cosec²θ`:** `2√(ab)` *(when `a ≤ b`; if `a > b`, min = `a + b`)*

> **Example:** If `sec θ + tan θ = 5`, find `sin θ`.  
> - **⚡ Shortcut:** `sec θ − tan θ = 1/5` ⇒ `2 sec θ = 5 + 1/5 = 26/5` ⇒ `sec θ = 13/5` (triplet `5, 12, 13`) ⇒ `sin θ = 12/13`.

### 11.2 Heights & Distances Ratio Shortcuts
- **`30°–60°–90°` triangle:** Sides opposite `30° : 60° : 90° = 1 : √3 : 2`
- **`45°–45°–90°` triangle:** Sides `= 1 : 1 : √2`
- **Elevation shifts `30° → 60°`** walking distance `d` toward tower of height `h`:
  > **`h = (d√3) / 2` , remaining distance = `d / 2`**
- **Elevation shifts `30° → 45°`:** `d = h(√3 − 1)` ⇒ `h = d(√3 + 1) / 2`
- **Elevation shifts `45° → 60°`:** `d = h(1 − 1/√3)` ⇒ `h = d√3 / (√3 − 1)`

---

## 12. Algebra & Data Interpretation

### 12.1 Power Shortcuts for `x + 1/x = k` (and `x − 1/x = k`)
| Target Expression | Given `x + 1/x = k` | Given `x − 1/x = k` |
| :--- | :--- | :--- |
| **Power 2:** `x² + 1/x²` | `k² − 2` | `k² + 2` |
| **Power 3:** `x³ ± 1/x³` | `x³ + 1/x³ = k³ − 3k` | `x³ − 1/x³ = k³ + 3k` |
| **Power 4:** `x⁴ + 1/x⁴` | `(k² − 2)² − 2` | `(k² + 2)² − 2` |
| **Power 5:** `x⁵ ± 1/x⁵` | `(k² − 2)(k³ − 3k) − k` | `(k² + 2)(k³ + 3k) − k` |
| **Power 6:** `x⁶ + 1/x⁶` | `(k³ − 3k)² − 2` | `(k³ + 3k)² + 2` |
| **Sign Flip** | `x − 1/x = ±√(k² − 4)` | `x + 1/x = ±√(k² + 4)` |

**Special Cases (Instant 1-Second Answers!):**
- `x + 1/x = 2` ⇒ `x = 1` *(Always!)*
- `x + 1/x = −2` ⇒ `x = −1`
- `x + 1/x = 1` ⇒ `x³ = −1`
- `x + 1/x = −1` ⇒ `x³ = +1`
- `x + 1/x = √3` ⇒ `x⁶ = −1` *(any two terms with power gap of 6 sum to **0**!)*

> **Example:** If `x + 1/x = 3`, find `x⁵ + 1/x⁵`.  
> - **⚡ Shortcut:** `P₂ = 3² − 2 = 7`, `P₃ = 3³ − 3(3) = 18` ⇒ `P₅ = 7 × 18 − 3 = 126 − 3 = 123`.

**Variations:**
- **Coefficient on `1/x` (`ax + b/x = k`):** `a²x² + b²/x² = k² − 2ab` ; `a³x³ + b³/x³ = k³ − 3abk`.
- **Quadratic disguised:** `x² − 5x + 1 = 0` → divide by `x` → `x + 1/x = 5`.

### 12.2 Three-Variable Identities & Symmetry
- **Master Identity:**
  > **`a³ + b³ + c³ − 3abc = (a + b + c) × [(a + b + c)² − 3(ab + bc + ca)] = ½(a + b + c) × [(a − b)² + (b − c)² + (c − a)²]`**
- **If `a + b + c = 0`:** `a³ + b³ + c³ = 3abc`
- **If `a, b, c` are consecutive numbers (`d = 1`):** `a³ + b³ + c³ − 3abc = 3(a + b + c)` *(for common difference `d`: `3d²(a + b + c)`)*
- **Value-Putting Trick:** If an equation has 1 condition and 3 variables (`a + b + c = 0`), put `a = 1, b = 1, c = −2` or `c = 0` *(provided denominator ≠ 0)*.

### 12.3 Data Interpretation (DI) Speed Hacks
- **Pie Chart Angle ↔ %:** `100% = 360°` ⇒ `1% = 3.6°`, `5% = 18°`, `10% = 36°`, `25% = 90°`.
- **Don't multiply by Total until the last step!** For ratios or % difference between sectors, use raw `%` or degrees directly.
- **Approximation:** Round 4-digit denominators to nearest 2 significant digits when MCQ options are `>3%` apart.

---
*📌 Revise the special cases (`x³ = ±1`, `x⁶ = −1`), Pythagorean triplets, `R : r` ratios, and `D₂ = P(R/100)²` right before your 23 Dec exam — these alone save 5+ minutes in Tier-I!*
