# 📘 Chapter 02: LCM & HCF (Highest Common Factor & Least Common Multiple) — Complete Concept Book for SSC CHSL / CGL

> **SSC Exam Weightage:** 1–2 direct questions in Tier-I & Tier-II + used in Time & Work / Circular Tracks  
> **Coverage:** **18 Exhaustive SSC Concepts** · **54 Fully Solved Examples** *(Basic Method + 10-Second Exam Shortcut for every question)*  
> **Format:** Clean GitHub-friendly Unicode math — zero broken LaTeX, ready for desktop & mobile revision.

---

## 📑 Concept Index

| # | Topic |
| :---: | :--- |
| **01** | [Concept 1: Prime Factorization & Common Division Methods for LCM and HCF](#concept-1-prime-factorization--common-division-methods-for-lcm-and-hcf) |
| **02** | [Concept 2: Euclidean / Long Division Method & Reverse-Quotient Last-Divisor Problems](#concept-2-euclidean--long-division-method--reverse-quotient-last-divisor-problems) |
| **03** | [Concept 3: LCM & HCF of Fractions and Decimals](#concept-3-lcm--hcf-of-fractions-and-decimals) |
| **04** | [Concept 4: LCM & HCF of Algebraic Expressions, Polynomials & Exponential Powers](#concept-4-lcm--hcf-of-algebraic-expressions-polynomials--exponential-powers) |
| **05** | [Concept 5: Fundamental Property (LCM × HCF = Product) & Why It Fails for Three Numbers](#concept-5-fundamental-property-lcm--hcf--product--why-it-fails-for-three-numbers) |
| **06** | [Concept 6: Counting Co-Prime Pairs Given HCF and Sum of Two Numbers](#concept-6-counting-co-prime-pairs-given-hcf-and-sum-of-two-numbers) |
| **07** | [Concept 7: Counting Co-Prime Pairs Given HCF and Product (or Given LCM & HCF)](#concept-7-counting-co-prime-pairs-given-hcf-and-product-or-given-lcm--hcf) |
| **08** | [Concept 8: Ratio of Two or Three Numbers with Given HCF or LCM](#concept-8-ratio-of-two-or-three-numbers-with-given-hcf-or-lcm) |
| **09** | [Concept 9: Least Number Divisible by Multiple Divisors & Smallest Perfect Square or Cube Divisible by Given Numbers](#concept-9-least-number-divisible-by-multiple-divisors--smallest-perfect-square-or-cube-divisible-by-given-numbers) |
| **10** | [Concept 10: Least Number Leaving the Same Remainder r When Divided by a, b, c](#concept-10-least-number-leaving-the-same-remainder-r-when-divided-by-a-b-c) |
| **11** | [Concept 11: Least Number Leaving Different Remainders r1, r2, r3 (Constant Difference a−r1 = b−r2 = d)](#concept-11-least-number-leaving-different-remainders-r1-r2-r3-constant-difference-ar1--br2--d) |
| **12** | [Concept 12: Least Number Leaving Remainder r with a, b, c AND Exactly Divisible by k](#concept-12-least-number-leaving-remainder-r-with-a-b-c-and-exactly-divisible-by-k) |
| **13** | [Concept 13: Largest & Smallest n-Digit Number Divisible by (or Leaving Remainder with) Given Numbers](#concept-13-largest--smallest-n-digit-number-divisible-by-or-leaving-remainder-with-given-numbers) |
| **14** | [Concept 14: Greatest Divisor Leaving the Same Remainder r (Known r vs Unknown r Difference Method)](#concept-14-greatest-divisor-leaving-the-same-remainder-r-known-r-vs-unknown-r-difference-method) |
| **15** | [Concept 15: Greatest Divisor Leaving Different Remainders r1, r2, r3 on Dividing a, b, c](#concept-15-greatest-divisor-leaving-different-remainders-r1-r2-r3-on-dividing-a-b-c) |
| **16** | [Concept 16: Bells Ringing Together, Traffic Lights & Clock Synchronization Problems](#concept-16-bells-ringing-together-traffic-lights--clock-synchronization-problems) |
| **17** | [Concept 17: Runners on a Circular Track Meeting Together at Starting Point (LCM of Lap Times)](#concept-17-runners-on-a-circular-track-meeting-together-at-starting-point-lcm-of-lap-times) |
| **18** | [Concept 18: Real-Life HCF Applications (Least Number of Square Tiles, Maximum Equal Length Cuts, Fruit Packing)](#concept-18-real-life-hcf-applications-least-number-of-square-tiles-maximum-equal-length-cuts-fruit-packing) |

---

## Concept 1: Prime Factorization & Common Division Methods for LCM and HCF

### 📖 Theory & Core Formulas

**1. Core Definitions**
- **Factor (Divisor)**: An integer d is a factor of n if d divides n with remainder 0 (written d | n).
- **Multiple**: An integer m is a multiple of n if m = k · n for some integer k.
- **HCF (Highest Common Factor / GCD)**: The **largest** positive integer that divides every number in a given set without leaving a remainder.
- **LCM (Least Common Multiple)**: The **smallest** positive integer that is a multiple of (i.e., exactly divisible by) every number in a given set.

**2. Prime Factorization Method**
Write every number in its canonical prime-power form: N = p₁^(a₁) · p₂^(a₂) ... pₖ^(aₖ).
- HCF = Product of common prime factors, each raised to its smallest exponent. (If no prime is common, HCF = 1, and the numbers are **co-prime**.)
- LCM = Product of all prime factors appearing in any number, each raised to its highest exponent.

*Why it works*: A common divisor can only contain primes present in *every* number, at most up to the minimum exponent. A common multiple must contain *every* prime present in *any* number, at least up to the maximum exponent.

**3. Common Division (Ladder) Method**
| Feature | For HCF | For LCM |
| :--- | :--- | :--- |
| **Divisor Rule** | Divide ONLY by primes that divide **all** numbers simultaneously. | Divide by primes that divide **at least two** numbers (bring non-divisible numbers down unchanged). |
| **When to Stop** | Stop when no prime divides all numbers in the row. | Stop when the bottom row consists of **pairwise co-prime** numbers (no two share a factor > 1). |
| **Final Answer** | Product of the left-column divisors only. | Product of left-column divisors × all numbers in the bottom row. |

**4. Quick Reference Identities**
- HCF of two consecutive integers = 1; LCM = their product.
- HCF of two consecutive even integers = 2; HCF of two consecutive odd integers = 1.
- HCF of any two prime numbers = 1; LCM = their product.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Difference Trick for HCF**: The HCF of a set of numbers always divides the difference between any two numbers in the set. Pick the **smallest gap** |a - b|; the HCF must be this gap or one of its factors. Test factors from largest to smallest.
2. **Largest-Number Multiplier for LCM**: Start with the largest number M and multiply it only by the **missing prime powers** from the other numbers (or mentally test M, 2M, 3M, ... until all numbers divide it).

**Common Student Traps & SSC Twists:**
- **Trap 1 (Zero-Exponent Trap in HCF)**: Confusing "lowest power of *common* primes" with lowest power of *all* primes. If a prime is absent in even one number, its exponent there is 0, so it **cannot** appear in the HCF.
- **Trap 2 (Stopping LCM Ladder Early)**: In the Common Division Method for 3+ numbers, you must keep dividing as long as **any two** numbers share a common prime factor—do not stop just because no prime divides *all* of them.
- **Trap 3 (HCF vs LCM Magnitude Confusion)**: Always sanity-check: HCF ≤ smallest number and LCM ≥ largest number. Also, HCF must always divide LCM.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the HCF and LCM of 24, 36, and 60.

- **Basic Method:** Write the prime factorization of each number:
  24 = 2 × 2 × 2 × 3 = 2³ × 3¹
  36 = 2 × 2 × 3 × 3 = 2² × 3²
  60 = 2 × 2 × 3 × 5 = 2² × 3¹ × 5¹
  1. **HCF**: Take common primes (2 and 3) with their smallest powers:
  HCF = 2² × 3¹ = 4 × 3 = 12.
  2. **LCM**: Take all primes (2, 3, 5) with their highest powers:
  LCM = 2³ × 3² × 5¹ = 8 × 9 × 5 = 360.
- **⚡ Exam Shortcut:** - **HCF**: Smallest gap = 36 - 24 = 12. Since 12 divides 24, 36, and 60, HCF = 12.
- **LCM**: Divide all three by HCF = 12 to get 2, 3, 5 (pairwise co-prime).
  LCM = 12 × (2 × 3 × 5) = 12 × 30 = 360.
- **✅ Answer:** **HCF = 12, LCM = 360**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the HCF of 204, 1190, and 1445.

- **Basic Method:** Prime factorize each number:
  - 204 = 4 × 51 = 2² × 3 × 17
  - 1190 = 10 × 119 = 2 × 5 × 7 × 17
  - 1445 = 5 × 289 = 5 × 17²
  The only prime factor common to all three numbers is 17, and its smallest exponent is 1.
  Therefore, HCF = 17¹ = 17.
- **⚡ Exam Shortcut:** Use the **Smallest Difference Trick**:
1. Smallest gap = 1445 - 1190 = 255.
2. Factorize 255 = 3 × 5 × 17.
3. Eliminate non-common factors quickly:
   - 5 does not divide 204 (ends in 4).
   - 3 does not divide 1190 (digit sum 1 + 1 + 9 + 0 = 11).
4. Check the remaining factor 17: 204 ÷ 17 = 12, 1190 ÷ 17 = 70, 1445 ÷ 17 = 85.
Hence, HCF = 17.
- **✅ Answer:** **17**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** While finding the LCM of 168, 252, and 360 by prime factorization, a student mistakenly takes the **minimum** power of every prime factor (treating an absent prime as exponent 0) instead of the maximum power. By what value is his result less than the true LCM?

- **Basic Method:** Prime factorize each number:
  - 168 = 8 × 21 = 2³ × 3¹ × 7¹
  - 252 = 4 × 63 = 2² × 3² × 7¹
  - 360 = 8 × 45 = 2³ × 3² × 5¹
  1. **True LCM** (highest power of every prime present):
  LCM = 2³ × 3² × 5¹ × 7¹ = 8 × 9 × 5 × 7 = 2520.
  2. **Student's Result** (minimum power of every prime, treating absent primes as power 0):
  2^(min(3,2,3)) × 3^(min(1,2,2)) × 5^(min(0,0,1)) × 7^(min(1,1,0)) = 2² × 3¹ × 5⁰ × 7⁰ = 4 × 3 = 12 (which is actually the HCF!).
  3. **Difference** = 2520 - 12 = 2508.
- **⚡ Exam Shortcut:** Notice that taking the minimum power of every prime yields the **HCF**!
1. Find HCF by difference: 252 - 168 = 84. Factor 84 = 12 × 7. Since 7 ∤ 360, check 12: 12 divides 168 (14), 252 (21), and 360 (30). Thus HCF = 12.
2. Find LCM of reduced quotients (14, 21, 30): 30 × 7 = 210.
3. Difference = LCM - HCF = 12 × (210 - 1) = 12 × 209 = 2508.
- **✅ Answer:** **2508**

---

## Concept 2: Euclidean / Long Division Method & Reverse-Quotient Last-Divisor Problems

### 📖 Theory & Core Formulas

**1. Euclid's Division Lemma & Why the Method Works**
For any two positive integers a > b, we can write a = bq + r where 0 ≤ r < b.
The fundamental property is:

> **HCF(a, b) = HCF(b, r)**

*Why it works*: Any integer dividing both a and b must also divide r = a - bq. Conversely, any integer dividing both b and r must also divide a = bq + r. Hence the set of common divisors remains identical at every division step until r = 0, at which point the divisor divides the dividend cleanly and is the HCF.

**2. Long Division (Continued Division) Algorithm**
1. Divide the larger number by the smaller number.
2. If the remainder is 0, the divisor is the HCF.
3. Otherwise, make the **remainder the new divisor** and the **previous divisor the new dividend**, and divide again.
4. Repeat until the remainder becomes 0. The **last non-zero divisor** is the HCF.

*(For 3 numbers a, b, c: first find h = HCF(a, b), then find HCF(h, c).)*

**3. Reverse-Quotient Last-Divisor Problems**
SSC frequently gives the successive quotients q₁, q₂, ..., qₙ (from top to bottom) and the **last divisor** d (which equals the HCF), and asks for the original two numbers.
To reconstruct them **bottom-up**:
- **At the last step (n)**: Remainder = 0, Divisor = d, Quotient = qₙ ⇒ Dividendₙ = d · qₙ.
- **At every step k moving upward** (k = n-1 down to 1):
  - New Divisor = Previous Dividend
  - New Remainder = Previous Divisor
  - New Dividend = (New Divisor × qₖ) + New Remainder
- At the top (Step 1), the two original numbers are Dividend₁ (larger) and Divisor₁ (smaller).

### ⚡ Exam Shortcut & Common Traps

**10-Second Reverse-Chain Shortcut (Unit-Ratio Method):**
Given quotients q₁, q₂, ..., qₙ (top to bottom) and last divisor d:
1. Start with the sequence 0, 1 (setting d = 1 temporarily to keep numbers tiny).
2. Moving through the quotients **from right to left** (qₙ back to q₁), generate the next term using:
   
> **N_next = N_current × q + N_previous**

3. The last two terms generated are the co-prime ratio (y, x) of the two numbers.
4. Multiply by d at the very end! (Sum = d(x+y), Difference = d|x-y|, LCM = d · x · y).

**Common Student Traps & SSC Twists:**
- **Trap 1 (Reversing the Quotients)**: Always put the **last** quotient qₙ at the bottom with remainder 0, and work backward to q₁. Applying q₁ at the bottom completely scrambles the numbers.
- **Trap 2 (Confusing Last Remainder with Zero)**: The last *non-zero* divisor (which was the previous remainder) is the HCF, not 0.
- **Trap 3 (Asking for Sum/Difference/LCM Instead of the Numbers)**: SSC rarely stops at finding the two numbers; always read the final line carefully—asking for sum, difference, or LCM is standard. Using the Unit-Ratio shortcut avoids multiplying large numbers until the very last step.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the HCF of 527 and 1020 using the long division method.

- **Basic Method:** Divide the larger number (1020) by the smaller number (527) and continue until remainder = 0:
  1. 1020 ÷ 527: Quotient = 1, Remainder = 1020 - 527 = 493.
  2. 527 ÷ 493: Quotient = 1, Remainder = 527 - 493 = 34.
  3. 493 ÷ 34: 34 × 14 = 476, Quotient = 14, Remainder = 493 - 476 = 17.
  4. 34 ÷ 17: Quotient = 2, Remainder = 0.
  The last non-zero divisor is 17. Hence, HCF(527, 1020) = 17.
- **⚡ Exam Shortcut:** Notice 2 × 527 = 1054, which is very close to 1020.
Gap = 1054 - 1020 = 34 = 2 × 17.
The HCF must divide 34. Since 527 is odd, 2 and 34 cannot divide it. Check 17: 527 ÷ 17 = 31 and 1020 ÷ 17 = 60.
Thus HCF = 17.
- **✅ Answer:** **17**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** In finding the HCF of two numbers by the long division method, the successive quotients from top to bottom are 1, 5, and 2, and the last divisor is 12. Find the sum of the two numbers.

- **Basic Method:** Work **bottom-up** starting from the last step where remainder = 0:
  - **Step 3** (Last divisor = 12, quotient = 2, remainder = 0):
  Dividend₃ = 12 × 2 + 0 = 24.
  - **Step 2** (Divisor = 24, quotient = 5, remainder = 12):
  Dividend₂ = 24 × 5 + 12 = 132.
  - **Step 1** (Divisor = 132, quotient = 1, remainder = 24):
  Dividend₁ = 132 × 1 + 24 = 156.
  The two numbers are 156 and 132.
  Sum = 156 + 132 = 288.
- **⚡ Exam Shortcut:** Use the **Unit-Ratio Reverse Chain** (set d = 1 first, multiply by d = 12 at the end):
Start with 0, 1 and apply N_new = N_curr × q + N_prev using quotients in reverse (2, 5, 1):
- 1 × 2 + 0 = 2
- 2 × 5 + 1 = 11
- 11 × 1 + 2 = 13

The co-prime ratio of the two numbers is 13 : 11.
Sum = (13 + 11) × 12 = 24 × 12 = 288.
- **✅ Answer:** **288**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** In finding the HCF of two numbers by the division method, the successive quotients are 1, 8, and 2 respectively, and the last divisor is 105. What is the LCM of these two numbers?

- **Basic Method:** Reconstruct the two numbers bottom-up with last divisor d = 105 and quotients 1, 8, 2:
  - **Step 3**: Dividend₃ = 105 × 2 + 0 = 210.
  - **Step 2**: Dividend₂ = 210 × 8 + 105 = 1680 + 105 = 1785.
  - **Step 1**: Dividend₁ = 1785 × 1 + 210 = 1995.
  So the two numbers are A = 1995 and B = 1785, and their HCF = 105.
  Using LCM(A, B) = (A × B)/HCF:
  > **LCM = (1995 × 1785)/105 = 19 × 1785 = 33,915.**
- **⚡ Exam Shortcut:** Run the **Unit-Ratio Reverse Chain** (d = 1) with quotients 2, 8, 1 from right to left:
0, 1 →(× 2 + 0) 2 →(× 8 + 1) 17 →(× 1 + 2) 19.
The co-prime ratio is 19 : 17 (since HCF = 105).
Since LCM = HCF × x × y:

> **LCM = 105 × 19 × 17 = 105 × 323 = 32300 + 1615 = 33,915.**
- **✅ Answer:** **33,915**

---

## Concept 3: LCM & HCF of Fractions and Decimals

### 📖 Theory & Core Formulas

**1. Formulas for Fractions (In Lowest Terms)**
Let a₁/b₁, a₂/b₂, ..., aₙ/bₙ be fractions **reduced to their simplest (irreducible) form**, meaning HCF(aᵢ, bᵢ) = 1 for every i. Then:

> **HCF of Fractions = (HCF of Numerators)/(LCM of Denominators)**


> **LCM of Fractions = (LCM of Numerators)/(HCF of Denominators)**


*Why it works*: For p/q to divide a/b, the quotient (a/b)/(p/q) = aq/bp must be an integer. Because gcd(a, b) = 1, p must divide a (so p | HCF of numerators) and b must divide q (so LCM of denominators | q). Maximizing p/q requires maximizing p and minimizing q. A symmetric argument gives the LCM formula.

**2. The Fraction Simplification Trap (Why Reduction is Mandatory)**
If a fraction is NOT simplified (e.g., using 4/6 instead of 2/3), the common factor 2 artificially inflates the numerator or denominator and violates gcd(a, b) = 1, producing an incorrect HCF or LCM. **Always reduce every fraction to lowest terms first.**

**3. LCM and HCF of Decimals (Two Methods)**
- **Method 1: Equal-Decimal-Places (Integer Conversion) Method** *(Recommended)*
  1. Find the maximum number of decimal places k among all numbers.
  2. Multiply all numbers by 10ᵏ to make them integers (mentally pad trailing zeros).
  3. Find the HCF or LCM of these integers.
  4. Divide the result by 10ᵏ.
- **Method 2: Fraction Method**
  Convert each decimal to a fraction, **reduce to lowest form**, and apply the fraction formulas. Both methods give the exact same result.

### ⚡ Exam Shortcut & Common Traps

**10-Second Shortcuts:**
1. **Memory Hook ("What you want goes on TOP")**:
   - Want **H**CF? Put **H**CF on top: (HCF(N))/(LCM(D)).
   - Want **L**CM? Put **L**CM on top: (LCM(N))/(HCF(D)).
2. **Equal-Decimal-Places Trick**: Never convert clean decimals to fractions unless forced. Just pad trailing zeros so every number has the same number of decimal places k, remove the decimal point, find HCF/LCM of the integers, and shift the decimal point back by k places.

**Common Student Traps & SSC Twists:**
- **Trap 1 (THE FRACTION SIMPLIFICATION TRAP)**: Applying the formulas before reducing fractions to lowest terms! For example, 6/27 MUST be reduced to 2/9 first, otherwise the numerator and denominator share hidden factors that corrupt both LCM and HCF.
- **Trap 2 (Decimal Alignment Trap)**: Taking HCF(1.2, 0.24) as 0.12 by looking at 12 and 24. Equalize decimal places first: 1.20 → 120 and 0.24 → 24 ⇒ HCF = 24 ⇒ 0.24!
- **Trap 3 (Mixed Fractions)**: Always convert mixed numbers like 21/4 into improper fractions (9/4) before applying the rules.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the HCF and LCM of 2/3, 8/9, 16/81, and 10/27.

- **Basic Method:** First verify that every fraction is in lowest terms: gcd(2,3)=1, gcd(8,9)=1, gcd(16,81)=1, gcd(10,27)=1. All are simplified.
  - Numerators: 2, 8, 16, 10
  - HCF(2, 8, 16, 10) = 2
  - LCM(2, 8, 16, 10) = 80
  - Denominators: 3, 9, 81, 27
  - HCF(3, 9, 81, 27) = 3
  - LCM(3, 9, 81, 27) = 81
  Apply the fraction formulas:
  > **HCF = (HCF of Numerators)/(LCM of Denominators) = 2/81**
  > **LCM = (LCM of Numerators)/(HCF of Denominators) = 80/3 (or 262/3)**
- **⚡ Exam Shortcut:** "What you want goes on **TOP**":
- All fractions are already irreducible.
- Denominators are powers of 3 (3¹, 3², 3⁴, 3³), so immediately HCF_den = 3 and LCM_den = 81.
- Numerators (2, 8, 16, 10): smallest is 2 (divides all ⇒ HCF = 2); largest is 16 (16 × 5 = 80 is div by 10 ⇒ LCM = 80).
- Answer: HCF = 2/81, LCM = 80/3.
- **✅ Answer:** **HCF = 2/81, LCM = 80/3**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the HCF and LCM of 1.75, 5.6, and 7.

- **Basic Method:** Convert each decimal to a simplified fraction:
  - 1.75 = 175/100 = 7/4
  - 5.6 = 56/10 = 28/5
  - 7 = 7/1
  Apply the fraction formulas:
  - HCF = (HCF(7, 28, 7))/(LCM(4, 5, 1)) = 7/20 = 0.35
  - LCM = (LCM(7, 28, 7))/(HCF(4, 5, 1)) = 28/1 = 28
- **⚡ Exam Shortcut:** Use the **Equal-Decimal-Places Trick** (max decimal places = 2, multiply by 100):
Numbers become 175, 560, 700.
- HCF(175, 560, 700): Gap 700 - 560 = 140. Factor 140 = 4 × 35. Since 4 ∤ 175, check 35: 175=35× 5, 560=35× 16, 700=35× 20. So HCF_int = 35.
- LCM_int = 35 × LCM(5, 16, 20) = 35 × 80 = 2800.
Divide back by 100:
HCF = 0.35, LCM = 28.
- **✅ Answer:** **HCF = 0.35, LCM = 28**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the LCM of 6/27, 8/30, 15/18, and 14/24.

- **Basic Method:** First reduce every fraction to its **lowest (irreducible) form**:
  - 6/27 = 2/9 (divided by 3)
  - 8/30 = 4/15 (divided by 2)
  - 15/18 = 5/6 (divided by 3)
  - 14/24 = 7/12 (divided by 2)
  Now apply the LCM formula to 2/9, 4/15, 5/6, 7/12:
  - LCM of Numerators = LCM(2, 4, 5, 7) = 4 × 5 × 7 = 140.
  - HCF of Denominators = HCF(9, 15, 6, 12) = 3.
  > **LCM = 140/3 (or 462/3).**
- **⚡ Exam Shortcut:** **Spot the Trap First!** Every given fraction is unreduced. Simplify mentally in 3 seconds:
2/9, 4/15, 5/6, 7/12.
- Numerators (2, 4, 5, 7) → LCM = 4 × 5 × 7 = 140.
- Denominators (9, 15, 6, 12) → HCF = 3.
- LCM = 140/3.
*(Note: Skipping simplification would give the wrong answer 840/3 = 280!)*
- **✅ Answer:** **140/3**

---

## Concept 4: LCM & HCF of Algebraic Expressions, Polynomials & Exponential Powers

### 📖 Theory & Core Formulas

**1. Powers of the Same Base**
For any integer base a > 1 and exponents m, n, p:

> **HCF(aᵐ, aⁿ, a^p) = a^(min(m, n, p))**


> **LCM(aᵐ, aⁿ, a^p) = a^(max(m, n, p))**

*Negative Exponents*: The exact same rule holds, using signed comparison! Since -8 < -5, min(-5, -8) = -8 and max(-5, -8) = -5. Thus HCF(a⁻⁵, a⁻⁸) = a⁻⁸ and LCM(a⁻⁵, a⁻⁸) = a⁻⁵.

**2. Exponential Binomials (aᵐ ± 1)**
- **Minus Form (Always Valid)**:
  
> **HCF(aᵐ - 1, aⁿ - 1) = a^(HCF(m, n)) - 1**

- **Plus Form (Parity Dependent)**: Let g = HCF(m, n).
  - If **both** m/g and n/g are **odd**, then HCF(aᵐ + 1, aⁿ + 1) = a^g + 1.
  - Otherwise (if either quotient is even), HCF(aᵐ + 1, aⁿ + 1) = 1 (if a is even) or 2 (if a is odd).

**3. Algebraic Monomials and Polynomials**
1. Compute the HCF/LCM of the numerical coefficients.
2. Factorize every polynomial completely into irreducible factors using standard identities:
   - a² - b² = (a - b)(a + b)
   - a³ ± b³ = (a ± b)(a² ∓ ab + b²)
   - a⁴ + a²b² + b⁴ = (a² + ab + b²)(a² - ab + b²)
3. Apply the prime-power rule to the irreducible algebraic factors:
   - HCF = (HCF of coefficients) × (common irreducible factors to lowest powers)
   - LCM = (LCM of coefficients) × (all irreducible factors to highest powers)

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Exponential Identity**: For HCF(aᵐ - 1, aⁿ - 1), skip expanding—just find HCF(m, n) and write a^(HCF(m,n)) - 1.
2. **Value-Substitution Check for Polynomials**: In MCQs, plug in small values like x = 2, y = 1 (avoid 0 or x=y where factors collapse to 0) or check common roots (x = a making both polynomials 0 ⇒ (x - a) divides the HCF).

**Common Student Traps & SSC Twists:**
- **Trap 1 (Negative Exponent Reversal)**: Thinking HCF(5⁻³, 5⁻⁷) = 5⁻³ because 3 < 7. Remember -7 < -3, so HCF = 5⁻⁷ and LCM = 5⁻³!
- **Trap 2 (Blindly Applying a^(HCF(m,n)) + 1)**: HCF(2² + 1, 2⁴ + 1) = HCF(5, 17) = 1 ≠ 2² + 1! The +1 formula ONLY gives a^g + 1 when **both** m/g and n/g are **odd**.
- **Trap 3 (Forgetting Numerical Coefficients)**: Always compute the HCF/LCM of the leading numerical constants separately and multiply them by the algebraic HCF/LCM.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the HCF and LCM of 7⁻⁵, 7⁻⁸, 7⁻¹², and 7⁻³.

- **Basic Method:** Compare the exponents of the common base 7: {-5, -8, -12, -3}.
  On the number line, -12 < -8 < -5 < -3.
  - Smallest exponent = -12 ⇒ HCF = 7⁻¹².
  - Largest exponent = -3 ⇒ LCM = 7⁻³.
  *(Verification via fractions: 1/(7⁵), 1/(7⁸), 1/(7¹²), 1/(7³) gives HCF = 1/(LCM(7⁵, 7⁸, 7¹², 7³)) = 1/(7¹²) = 7⁻¹² and LCM = 1/(HCF(7⁵, 7⁸, 7¹², 7³)) = 1/(7³) = 7⁻³.)*
- **⚡ Exam Shortcut:** For **negative** exponents of a base > 1:
- **Biggest negative magnitude** (-12) is the smallest value ⇒ HCF = 7⁻¹².
- **Smallest negative magnitude** (-3) is the largest value ⇒ LCM = 7⁻³.
- **✅ Answer:** **HCF = 7^(-12), LCM = 7^(-3)**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the HCF and LCM of 12(x³ - y³) and 18(x² - y²).

- **Basic Method:** Factorize both expressions completely into numerical primes and irreducible polynomial factors:
  - 12(x³ - y³) = 2² · 3 · (x - y)(x² + xy + y²)
  - 18(x² - y²) = 2 · 3² · (x - y)(x + y)
  1. **HCF**: Common numerical factor × common algebraic factor to lowest power:
  HCF = (2¹ · 3¹)(x - y) = 6(x - y).
  2. **LCM**: All numerical and algebraic factors to highest powers:
  LCM = (2² · 3²)(x - y)(x + y)(x² + xy + y²) = 36(x + y)(x³ - y³).
- **⚡ Exam Shortcut:** 1. Numerically: HCF(12, 18) = 6, LCM(12, 18) = 36.
2. Algebraically: (x³ - y³) and (x² - y²) share ONLY the root x = y, i.e. factor (x - y).
3. Hence HCF = 6(x - y), and LCM = Product/HCF = (12(x³-y³) · 18(x²-y²))/(6(x-y)) = 36(x+y)(x³-y³).
- **✅ Answer:** **HCF = 6(x - y), LCM = 36(x + y)(x^3 - y^3)**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the HCF of (3^{3³³³} + 1) and (3^{3³³⁴} + 1).

- **Basic Method:** Let m = 3³³³ and n = 3³³⁴ = 3 × 3³³³.
  First find g = HCF(m, n) = 3³³³.
  Check the parity of the quotients:
  - m / g = 1 (odd)
  - n / g = 3 (odd)
  Since both quotients are odd, let X = 3^{3³³³}. Then:
  - First number = X + 1
  - Second number = X³ + 1 = (X + 1)(X² - X + 1)
  Because (X + 1) divides (X³ + 1) cleanly, their HCF is X + 1 = 3^{3³³³} + 1.
- **⚡ Exam Shortcut:** Substitute X = 3^{3³³³}. Since 3³³⁴ = 3 × 3³³³, the two numbers are simply (X + 1) and (X³ + 1).
Since X + 1 directly divides X³ + 1, the HCF is immediately 3^{3³³³} + 1.
- **✅ Answer:** **3^(3^333) + 1**

---

## Concept 5: Fundamental Property (LCM × HCF = Product) & Why It Fails for Three Numbers

### 📖 Theory & Core Formulas

**1. The Fundamental Property (Valid ONLY for Two Numbers)**
For any two positive integers A and B:

> **LCM(A, B) × HCF(A, B) = A × B**


*Why it works*: If a prime p has exponent α in A and β in B, its exponent in HCF is min(α, β) and in LCM is max(α, β). Because min(α, β) + max(α, β) = α + β for any two numbers, the prime factorizations of LCM × HCF and A × B are identical.

**2. Why It FAILS for Three (or More) Numbers**
For three numbers A, B, C with prime exponents α, β, γ:

> **min(α, β, γ) + max(α, β, γ) ≠ α + β + γ**

The **middle** exponent is lost! Thus, in general:

> **LCM(A, B, C) × HCF(A, B, C) ≤ A × B × C**

Equality holds **if and only if** A, B, C are pairwise co-prime (in which case HCF = 1 and LCM = ABC).
*Counterexample*: Take 2, 4, 8. HCF = 2, LCM = 8, so HCF × LCM = 16 ≠ 2 × 4 × 8 = 64.

**3. Exact Three-Number Identities (Tier-II Reference)**

> **LCM(A, B, C) = (A · B · C · HCF(A, B, C))/(HCF(A, B)· HCF(B, C)· HCF(A, C))**


> **HCF(A, B, C) = (A · B · C · LCM(A, B, C))/(LCM(A, B)· LCM(B, C)· LCM(A, C))**

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Simplify Before Multiplying**: When solving B = (LCM × HCF)/A, divide LCM or HCF by A *first* (e.g., 455/13 or LCM/A), then multiply. Use unit-digit matching on MCQs.
2. **Sanity Check**: HCF must *always* divide LCM evenly. If not, no such numbers exist.

**Common Student Traps & SSC Twists:**
- **Trap 1 (Applying LCM × HCF = A × B × C to 3 Numbers)**: This is **FALSE** unless A, B, C are pairwise co-prime! For 2, 4, 8: HCF × LCM = 2 × 8 = 16, whereas 2 × 4 × 8 = 64.
- **Trap 2 (Assuming Uniqueness When Only HCF & LCM Are Given)**: Knowing HCF = 12 and LCM = 180 does NOT uniquely determine (A, B): both (12, 180) and (36, 60) work! Always read constraints like "both numbers are > 12" or "both are 2-digit numbers".
- **Trap 3 (Dividing Product by H Instead of H²)**: When given Product P and HCF H, xy = P / H²; when given LCM L and HCF H, xy = L / H.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** The HCF and LCM of two numbers are 13 and 455, respectively. If one of the numbers lies between 75 and 125, find that number.

- **Basic Method:** Let the two numbers be A and B.
  Given HCF = 13 and LCM = 455.
  Using LCM × HCF = A × B:
  > **A × B = 13 × 455 = 5915.**
  Let A = 13x and B = 13y where HCF(x, y) = 1. Then:
  > **(13x)(13y) = 13 × 455 ⇒ 13xy = 455 ⇒ xy = 35.**
  Co-prime factor pairs (x, y) of 35:
  - (1, 35) ⇒ (13, 455) — neither lies between 75 and 125.
  - (5, 7) ⇒ (65, 91) — 91 lies between 75 and 125.
  Therefore, the required number is 91.
- **⚡ Exam Shortcut:** Divide LCM/HCF = 455/13 = 35 = 5 × 7.
Ignoring (1, 35), the co-prime parts are 5 and 7.
Numbers are 13 × 5 = 65 and 13 × 7 = 91.
Only 91 lies in (75, 125).
- **✅ Answer:** **91**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** The product of two numbers is 2160 and their HCF is 12. If both numbers are greater than 12, find the sum of the two numbers.

- **Basic Method:** Let the two numbers be 12x and 12y, where HCF(x, y) = 1.
  Given product = 2160:
  > **(12x)(12y) = 2160 ⇒ 144xy = 2160 ⇒ xy = 2160/144 = 15.**
  Possible co-prime pairs (x, y) with product 15:
  1. (1, 15) ⇒ numbers are 12 × 1 = 12 and 12 × 15 = 180 (rejected, since both numbers must be > 12).
  2. (3, 5) ⇒ numbers are 12 × 3 = 36 and 12 × 5 = 60 (both > 12, valid!).
  Sum of the two numbers = 36 + 60 = 96.
- **⚡ Exam Shortcut:** Divide Product by HCF²: xy = 2160/(12²) = 2160/144 = 15.
Since both numbers > 12, neither x nor y can be 1, leaving only (3, 5).
Sum = HCF(x + y) = 12(3 + 5) = 12 × 8 = 96.
- **✅ Answer:** **96**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** The HCF and LCM of three numbers A, B, and C are 6 and 420, respectively. Given that A = 12, B = 30, HCF(B, C) = 6, and HCF(A, C) = 12, find the value of C.

- **Basic Method:** Factorize the known values:
  - A = 12 = 2² × 3
  - B = 30 = 2 × 3 × 5
  - LCM(A, B, C) = 420 = 2² × 3 × 5 × 7
  Determine the prime factors of C:
  1. Since HCF(A, C) = 12, 12 must divide C, so 2² × 3 | C.
  2. Since HCF(B, C) = 6 = 2 × 3 (and B = 2 × 3 × 5), C cannot be divisible by 5 (otherwise HCF(B, C) would be divisible by 30).
  3. Since 7 divides LCM = 420 and neither A nor B has 7, 7 must divide C.
  4. C must divide LCM = 420, and we found 2² × 3 × 7 = 84 divides C, while 5 ∤ C.
  The only divisor of 420 divisible by 84 and not by 5 is 84. Hence C = 84.
  *(Note: Here A × B × C = 30,240 ≠ HCF × LCM = 2,520.)*
- **⚡ Exam Shortcut:** Use the **Exact 3-Number Identity**:

> **LCM(A, B, C) = (A · B · C · HCF(A, B, C))/(HCF(A, B)· HCF(B, C)· HCF(A, C))**

First note HCF(12, 30) = 6. Substitute all values:

> **420 = (12 × 30 × C × 6)/(6 × 6 × 12) = (30 C)/6 = 5C ⇒ C = 420/5 = 84.**
- **✅ Answer:** **84**

---

## Concept 6: Counting Co-Prime Pairs Given HCF and Sum of Two Numbers

### 📖 Theory & Core Formulas

**1. Algebraic Setup**
Suppose two positive integers A and B have HCF = H and Sum = S.
Write A = Hx and B = Hy, where x, y are positive integers that are **co-prime** (HCF(x, y) = 1).
Then:

> **Hx + Hy = S ⇒ x + y = S/H = k**

*(If H does not divide S, then 0 pairs exist.)*

**2. Counting Co-Prime Pairs (x, y) Summing to k**
By Euclid's property:

> **HCF(x, y) = HCF(x, x + y) = HCF(x, k)**

This gives a powerful equivalence: **x and k - x are co-prime if and only if x is co-prime to k!**

**3. Euler's Totient Formula for Exact Count**
The count of integers x ∈ {1, 2, ..., k-1} with HCF(x, k) = 1 is given by Euler's totient function φ(k). If k = p₁^(a₁) p₂^(a₂) ... p_r^(a_r):

> **φ(k) = k(1 - 1/p₁)(1 - 1/p₂)...(1 - 1/p_r)**

Since each valid x pairs with k - x (and for k > 2, x ≠ k - x because HCF(k/2, k/2) = k/2 > 1), dividing by 2 removes duplicate unordered pairs:

> **Number of unordered pairs {A, B} = (φ(k))/2 (for k > 2)**

*(For k = 2, the only pair is (1, 1), giving 1 pair.)*

### ⚡ Exam Shortcut & Common Traps

**10-Second Euler's Totient Shortcut (Best When k > 15):**
1. Compute k = Sum/HCF. (If k is not an integer, answer is 0).
2. Factorize k = p₁^(a₁) p₂^(a₂) ....
3. Compute φ(k) = k (1 - 1/p₁)(1 - 1/p₂)....
4. For k > 2, answer = (φ(k))/2! *(For small k ≤ 15, listing (x, k-x) with x ≤ k/2 and skipping multiples of prime factors of k is equally fast.)*

**Common Student Traps & SSC Twists:**
- **Trap 1 (Double-Counting Ordered Pairs)**: (1, 10) and (10, 1) produce the same two numbers {11, 110}. Unless the problem says "ordered pairs", always divide φ(k) by 2 (or restrict x ≤ y).
- **Trap 2 (Forgetting Co-Primality Check)**: For x + y = 12, (2, 10) sums to 12, so 2H and 10H sum to 12H, **but** their HCF becomes 2H, not H!
- **Trap 3 (Range Constraints)**: Questions adding "both numbers are 2-digit/3-digit" or "both > 50" eliminate small values of x (like x = 1, 2, ...). Always subtract ONLY those excluded x values that were actually co-prime to k.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** The sum of two numbers is 121 and their HCF is 11. How many such pairs of numbers can be formed?

- **Basic Method:** Let the two numbers be 11x and 11y, where HCF(x, y) = 1.
  Given their sum = 121:
  > **11x + 11y = 121 ⇒ x + y = 121/11 = 11.**
  List all positive integer pairs (x, y) with x ≤ y and x + y = 11:
  (1, 10), (2, 9), (3, 8), (4, 7), (5, 6).
  Since 11 is prime, every pair is co-prime (HCF(x, y) = 1).
  Hence, 5 pairs of numbers can be formed.
- **⚡ Exam Shortcut:** Compute k = 121/11 = 11.
Since 11 is prime, φ(11) = 11 - 1 = 10.
Number of unordered co-prime pairs = (φ(11))/2 = 10/2 = 5.
- **✅ Answer:** **5 pairs**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** The HCF and sum of two numbers are 15 and 270, respectively. How many such pairs of numbers are possible?

- **Basic Method:** Let the two numbers be 15x and 15y, with HCF(x, y) = 1.
  > **15x + 15y = 270 ⇒ x + y = 270/15 = 18.**
  List pairs (x, y) with x ≤ y and x + y = 18:
  - (1, 17): HCF = 1 (Valid)
  - (2, 16): HCF = 2 (Invalid)
  - (3, 15): HCF = 3 (Invalid)
  - (4, 14): HCF = 2 (Invalid)
  - (5, 13): HCF = 1 (Valid)
  - (6, 12): HCF = 6 (Invalid)
  - (7, 11): HCF = 1 (Valid)
  - (8, 10): HCF = 2 (Invalid)
  - (9, 9): HCF = 9 (Invalid)
  Valid pairs: (1, 17), (5, 13), (7, 11) ⇒ 3 pairs (namely (15, 255), (75, 195), (105, 165)).
- **⚡ Exam Shortcut:** k = 270/15 = 18 = 2 × 3².
Apply Euler's Totient formula:

> **φ(18) = 18 (1 - 1/2)(1 - 1/3) = 18 × 1/2 × 2/3 = 6.**

Number of unordered pairs = (φ(18))/2 = 6/2 = 3.
- **✅ Answer:** **3 pairs**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** The sum of two numbers is 540 and their HCF is 12. How many such pairs of numbers exist in which **both numbers are greater than 50**?

- **Basic Method:** Let the numbers be 12x and 12y with x ≤ y and HCF(x, y) = 1.
  > **12(x + y) = 540 ⇒ x + y = 540/12 = 45.**
  For both numbers to be > 50: 12x > 50 ⇒ x ≥ 5 (since 12 × 4 = 48 ≤ 50, 12 × 5 = 60 > 50).
  Also x ≤ 45/2 = 22.5 ⇒ 5 ≤ x ≤ 22.
  Since 45 = 3² × 5, x is co-prime to 45 (and hence to 45 - x) iff x is NOT divisible by 3 or 5.
  List integers x ∈ [5, 22] not divisible by 3 or 5:
  7, 8, 11, 13, 14, 16, 17, 19, 22.
  Count = 9 values of x, giving 9 valid pairs: (84, 456), (96, 444), (132, 408), (156, 384), (168, 372), (192, 348), (204, 336), (228, 312), and (264, 276).
- **⚡ Exam Shortcut:** 1. k = 540/12 = 45 = 3² × 5.
2. Total co-prime pairs = (φ(45))/2 = 1/2 × 45(2/3)(4/5) = 24/2 = 12.
3. Exclude pairs with 12x ≤ 50, i.e., x ≤ 4:
   Check x ∈ {1, 2, 3, 4} for gcd(x, 45) = 1:
   - x = 1, 2, 4 are co-prime to 45 (3 pairs excluded).
   - x = 3 is already not co-prime to 45 (was never counted).
4. Valid pairs = 12 - 3 = 9.
- **✅ Answer:** **9 pairs**

---

## Concept 7: Counting Co-Prime Pairs Given HCF and Product (or Given LCM & HCF)

### 📖 Theory & Core Formulas

**1. Two Equivalent Reductions to Product xy = M**
Let the two numbers be A = Hx and B = Hy with HCF(x, y) = 1:
- **Case A (Given HCF H and Product P)**:
  
> **(Hx)(Hy) = P ⇒ xy = P/(H²) = M**

  *(If H² does not divide P, 0 pairs exist.)*
- **Case B (Given HCF H and LCM L)**:
  
> **Hxy = L ⇒ xy = L/H = M**

  *(If H does not divide L, 0 pairs exist.)*

**2. The Exact Counting Theorem (2ʳ⁻¹ Formula)**
Factorize M into distinct prime powers:

> **M = p₁^(a₁) · p₂^(a₂) ... p_r^(a_r)**

Because HCF(x, y) = 1, x and y **cannot share any prime factor**. Therefore, each entire prime-power block pᵢ^(aᵢ) must be assigned **as a single unit** either wholly to x or wholly to y.
- Each of the r prime-power blocks has 2 choices (x or y), giving 2^r ordered pairs (x, y).
- Since (x, y) and (y, x) represent the same pair of numbers (and for M > 1, x ≠ y because x = y ⇒ xy = x² with gcd(x, x) = x > 1), divide by 2:

> **Number of unordered co-prime pairs = 1 & if M = 1 ; 2^(r - 1) & if M > 1**

where r is the **number of distinct prime factors** of M. Remarkably, the exponents a₁, a₂, ..., a_r do not affect the count at all!

### ⚡ Exam Shortcut & Common Traps

**10-Second 2ʳ⁻¹ Shortcut:**
1. Find M:
   - Given Product P and HCF H: M = P/(H²).
   - Given LCM L and HCF H: M = L/H.
2. Prime-factorize M and simply count how many **distinct primes** r appear (ignore all exponents!).
3. If M = 1, answer = 1; otherwise, answer = 2ʳ⁻¹.

**Common Student Traps & SSC Twists:**
- **Trap 1 (Dividing Product P by H Instead of H²)**: Since A = Hx and B = Hy, A · B = H² xy. Always divide Product by H², whereas divide LCM by H.
- **Trap 2 (Counting All Factor Pairs Instead of Co-Prime Pairs)**: For M = 12 = 2² × 3, there are 3 factor pairs (1,12), (2,6), (3,4), **but** (2,6) fails co-primality! Distinct primes r = 2 ⇒ 2²⁻¹ = 2 pairs.
- **Trap 3 (Ignoring Extra Digit/Size Conditions)**: Always check whether the question says "both numbers are > H" (removes (1, M)) or "both are 3-digit numbers". Also remember: if M is square-free (p₁ p₂ ... p_r), *every* factor pair of M is automatically co-prime!

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** The product of two numbers is 4107. If the HCF of these numbers is 37, how many such pairs of numbers can be formed?

- **Basic Method:** Let the two numbers be 37x and 37y, where HCF(x, y) = 1.
  Given their product = 4107:
  > **(37x)(37y) = 4107 ⇒ 1369xy = 4107 ⇒ xy = 4107/1369 = 3.**
  The only co-prime factor pair of 3 (with x ≤ y) is (1, 3), giving the numbers (37, 111).
  Hence, only 1 such pair exists.
- **⚡ Exam Shortcut:** M = P/(H²) = 4107/(37²) = 4107/1369 = 3.
Since M = 3 has r = 1 distinct prime factor, number of pairs = 2¹⁻¹ = 2⁰ = 1.
- **✅ Answer:** **1 pair**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** The HCF and LCM of two numbers are 12 and 720, respectively. How many such pairs of numbers are possible?

- **Basic Method:** Let the two numbers be 12x and 12y, where HCF(x, y) = 1.
  Then LCM = 12xy = 720 ⇒ xy = 720/12 = 60.
  List all factor pairs (x, y) of 60 with x ≤ y:
  - (1, 60): HCF = 1 (Valid)
  - (2, 30): HCF = 2 (Invalid)
  - (3, 20): HCF = 1 (Valid)
  - (4, 15): HCF = 1 (Valid)
  - (5, 12): HCF = 1 (Valid)
  - (6, 10): HCF = 2 (Invalid)
  There are 4 valid co-prime pairs: (1, 60), (3, 20), (4, 15), (5, 12).
- **⚡ Exam Shortcut:** M = LCM/HCF = 720/12 = 60.
Prime factorize 60 = 2² × 3¹ × 5¹.
Count distinct prime factors: r = 3 (primes 2, 3, 5).
Number of pairs = 2ʳ⁻¹ = 2³⁻¹ = 2² = 4.
- **✅ Answer:** **4 pairs**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** The product of two numbers is 30,240 and their HCF is 12. How many pairs of such numbers exist in which **both numbers are 3-digit numbers**?

- **Basic Method:** Let the numbers be 12x and 12y (x ≤ y, HCF(x, y) = 1).
  > **144xy = 30240 ⇒ xy = 30240/144 = 210.**
  Prime factorize 210 = 2 × 3 × 5 × 7.
  List all 2⁴⁻¹ = 8 co-prime pairs (x, y) and multiply by 12:
  1. (1, 210) → (12, 2520)
  2. (2, 105) → (24, 1260)
  3. (3, 70) → (36, 840)
  4. (5, 42) → (60, 504)
  5. (6, 35) → (72, 420)
  6. (7, 30) → (84, 360)
  7. (10, 21) → (120, 252) — both 3-digit!
  8. (14, 15) → (168, 180) — both 3-digit!
  Only 2 pairs consist of two 3-digit numbers.
- **⚡ Exam Shortcut:** 1. M = 30240/144 = 210 = 2 × 3 × 5 × 7.
2. For both 12x and 12y (x < y) to be 3-digit (100 ≤ 12x ≤ 999), we need 9 ≤ x < √210 ≈ 14.5 (and y = 210/x ≤ 210/9 < 24, so 12y ≤ 280 is automatically 3-digit!).
3. Divisors of 210 in [9, 14] are ONLY 10 and 14.
4. Both (10, 21) and (14, 15) are co-prime (since 210 is square-free, *every* factor pair of 210 is automatically co-prime!).
Hence, **2 pairs**!
- **✅ Answer:** **2 pairs**

---

## Concept 8: Ratio of Two or Three Numbers with Given HCF or LCM

### 📖 Theory & Core Formulas

**1. Two Numbers in Ratio a : b**
Always ensure the ratio is in **simplest form** (HCF(a, b) = 1).
- If HCF = H, the numbers are **Ha** and **Hb**, and LCM = H · a · b.
- If LCM = L, then H = L/(a · b), so the numbers are L/b and L/a.

**2. Three Numbers in Ratio a : b : c**
Ensure HCF(a, b, c) = 1 (if not, divide all three parts by their common factor first).
- If HCF = H, the numbers are **Ha, Hb, Hc**.
- Their LCM is:
  
> **LCM(Ha, Hb, Hc) = H × LCM(a, b, c)**


**3. Crucial Distinction Between 2 and 3 Numbers**
For two numbers in reduced ratio a : b, a and b are guaranteed co-prime, so LCM(a, b) = a · b.
For three numbers in reduced ratio a : b : c, HCF(a, b, c) = 1 does **NOT** mean a, b, c are pairwise co-prime (for example, in 2 : 3 : 4, HCF(2, 3, 4) = 1, yet 2 and 4 share a factor of 2, so LCM(2, 3, 4) = 12 ≠ 2 × 3 × 4 = 24). Only when a, b, c are **pairwise co-prime** does LCM = H · a · b · c.

### ⚡ Exam Shortcut & Common Traps

**10-Second Ratio-Unit Shortcut:**
Think of the HCF as **1 ratio unit** (once the ratio is in simplest integer form):
- **2 numbers (a : b)**: LCM = (a × b) units ⇒ HCF = LCM/(a × b).
- **3 numbers (a : b : c)**: LCM = LCM(a, b, c) units ⇒ HCF = LCM/(LCM(a, b, c)).
- Sum = (a + b + c) × (1 unit), Difference = (c - a) × (1 unit).

**Common Student Traps & SSC Twists:**
- **Trap 1 (THE 3-NUMBER PRODUCT TRAP)**: For 2 : 3 : 4, assuming LCM = 2 × 3 × 4 × H = 24H instead of LCM(2, 3, 4) × H = 12H! Even when gcd(a, b, c) = 1, pairs like (2, 4) share a factor of 2, so you MUST compute LCM(a, b, c), never a · b · c blindly!
- **Trap 2 (Fractional Ratios)**: Never apply HCF/LCM directly to 1/2 : 2/3 : 3/4. Multiply by the LCM of denominators first to get integer ratio 6 : 8 : 9.
- **Trap 3 (Unsimplified Integer Ratios)**: If a ratio is given as 6 : 9 : 12, reduce it to 2 : 3 : 4 first so that the common multiplier equals the true HCF.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Three numbers are in the ratio 3 : 4 : 5 and their LCM is 2400. Find their HCF.

- **Basic Method:** Let the three numbers be 3H, 4H, and 5H, where H is their HCF (valid since HCF(3, 4, 5) = 1).
  > **LCM(3H, 4H, 5H) = H × LCM(3, 4, 5) = H × 60 = 60H.**
  Given LCM = 2400:
  > **60H = 2400 ⇒ H = 2400/60 = 40.**
  Thus, their HCF is 40 (and the numbers are 120, 160, 200).
- **⚡ Exam Shortcut:** Treat HCF = 1 unit.
LCM(3, 4, 5) = 60 units = 2400 ⇒ 1 unit (HCF) = 2400/60 = 40.
- **✅ Answer:** **40**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Three numbers are in the ratio 2 : 3 : 4 and their LCM is 180. Find the sum of the three numbers.

- **Basic Method:** Since HCF(2, 3, 4) = 1, let the three numbers be 2H, 3H, and 4H, where H is their HCF.
  Find their LCM carefully:
  > **LCM(2H, 3H, 4H) = H × LCM(2, 3, 4) = H × 12 = 12H.**
  Given LCM = 180:
  > **12H = 180 ⇒ H = 180/12 = 15.**
  The numbers are 30, 45, and 60.
  Sum = 30 + 45 + 60 = 135.
- **⚡ Exam Shortcut:** LCM(2, 3, 4) = 12 units (NOT 2 × 3 × 4 = 24!).
12 units = 180 ⇒ 1 unit = 15.
Sum = (2 + 3 + 4) × 15 = 9 × 15 = 135.
- **✅ Answer:** **135**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Three numbers are in the ratio 1/2 : 2/3 : 3/4. If the difference between the greatest and the smallest number is 27, find the LCM of the three numbers.

- **Basic Method:** First convert the fractional ratio into simplest integer form by multiplying by LCM(2, 3, 4) = 12:
  > **(1/2 × 12) : (2/3 × 12) : (3/4 × 12) = 6 : 8 : 9.**
  Since HCF(6, 8, 9) = 1, let the three numbers be 6H, 8H, and 9H.
  Given Greatest - Smallest = 27:
  > **9H - 6H = 27 ⇒ 3H = 27 ⇒ H = 9.**
  The three numbers are 54, 72, and 81.
  Their LCM is H × LCM(6, 8, 9) = 9 × 72 = 648.
- **⚡ Exam Shortcut:** Multiply ratio by 12 → 6 : 8 : 9.
Gap = 9 - 6 = 3 units = 27 ⇒ 1 unit = 9.
LCM(6, 8, 9) = 72 units = 72 × 9 = 648.
- **✅ Answer:** **648**

---

## Concept 9: Least Number Divisible by Multiple Divisors & Smallest Perfect Square or Cube Divisible by Given Numbers

### 📖 Theory & Core Formulas

**1. Least Number Exactly Divisible by Given Divisors**
The smallest positive integer exactly divisible by a, b, c, ... is simply L = LCM(a, b, c, ...).
Every other common multiple has the form k · L for integers k ≥ 1.

**2. Smallest Perfect Square Divisible by a, b, c, ...**
A positive integer is a **perfect square** if and only if **every** exponent in its prime factorization is **even** (divisible by 2).
- **Step 1**: Find L = LCM(a, b, c, ...) and write it in prime-power form: L = p₁^(e₁) p₂^(e₂) ... pₖ^(eₖ).
- **Step 2**: For every prime pᵢ whose exponent eᵢ is **odd**, multiply L by pᵢ¹ to raise its exponent to eᵢ + 1 (even).
- The resulting product is the **smallest** perfect square multiple of L.

**3. Smallest Perfect Cube Divisible by a, b, c, ...**
A positive integer is a **perfect cube** if and only if **every** exponent in its prime factorization is a **multiple of 3**.
- **Step 1**: Find and prime-factorize L = LCM(a, b, c, ...).
- **Step 2**: For each prime pᵢ whose exponent eᵢ is not divisible by 3, multiply by the minimal power of pᵢ needed to reach the next multiple of 3 (e.g., eᵢ = 1 → multiply by pᵢ²; eᵢ = 2 → multiply by pᵢ¹; eᵢ = 4 → multiply by pᵢ² to reach 6).

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Unpaired-Prime Completion**: Never square or cube the LCM! Simply prime-factorize LCM and multiply ONLY by the minimum prime powers needed to make every exponent a multiple of 2 (square) or 3 (cube).
2. **MCQ Elimination for Squares/Cubes**:
   - A perfect square can NEVER end in 2, 3, 7, 8, or an odd number of trailing zeros.
   - If 3 | LCM, then 9 | Square and 27 | Cube (check digit sum divisible by 9).
   - Check the smallest option satisfying divisibility by all given divisors.

**Common Student Traps & SSC Twists:**
- **Trap 1 (Squaring the LCM)**: For 12, 15, 20, LCM = 60 = 2² × 3 × 5. Squaring 60 gives 3600, which is **wrong** because 2² is already a square! The smallest square is 60 × (3 × 5) = 900.
- **Trap 2 (Exponents > 3 in Cubes)**: If LCM contains 2⁴, do NOT leave it as 2⁴ or multiply by 2³! Round the exponent 4 up to the next multiple of 3, which is 6, by multiplying by 2².
- **Trap 3 (Range / n-Digit Constraint)**: If asked for the smallest **4-digit** square divisible by 12, 15, 20, find the smallest square 900 first, then multiply by the smallest square k² (2² = 4) to cross 1000 ⇒ 900 × 4 = 3600.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the least number which is exactly divisible by 12, 15, 18, and 27.

- **Basic Method:** The least number exactly divisible by 12, 15, 18, and 27 is their LCM:
  - 12 = 2² × 3¹
  - 15 = 3¹ × 5¹
  - 18 = 2¹ × 3²
  - 27 = 3³
  Take the highest exponent of each prime:
  > **LCM = 2² × 3³ × 5¹ = 4 × 27 × 5 = 540.**
- **⚡ Exam Shortcut:** Start with the largest number 27 (3³).
Multiply by the missing prime powers from the other numbers: 2² (from 12) and 5 (from 15).
LCM = 27 × 4 × 5 = 27 × 20 = 540.
- **✅ Answer:** **540**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the least perfect square which is divisible by each of 21, 36, and 66.

- **Basic Method:** Step 1: Find LCM(21, 36, 66):
  - 21 = 3 × 7
  - 36 = 2² × 3²
  - 66 = 2 × 3 × 11
  > **LCM = 2² × 3² × 7¹ × 11¹ = 2772.**
  Step 2: Make every prime exponent even. The primes with odd exponents are 7¹ and 11¹.
  Multiply the LCM by 7 × 11 = 77:
  > **Least Perfect Square = 2772 × 77 = 2² × 3² × 7² × 11² = 462².**
  Calculate 2772 × 77 = 2772 × (70 + 7) = 194040 + 19404 = 213,444.
- **⚡ Exam Shortcut:** The square must contain primes 2, 3, 7, 11 with even exponents (at least 2 each, since 36 = 2² × 3²).
Smallest square = (2 × 3 × 7 × 11)² = 462².
Expand mentally: (460 + 2)² = 211600 + 1840 + 4 = 213,444.
*(In MCQs, check unit digit 2² = 4, divisibility by 9, and divisibility by 11!)*
- **✅ Answer:** **213,444**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Let N be the smallest perfect cube divisible by 12, 16, 20, and 24. What is the sum of the digits of N?

- **Basic Method:** Step 1: Find LCM(12, 16, 20, 24):
  - 12 = 2² × 3
  - 16 = 2⁴
  - 20 = 2² × 5
  - 24 = 2³ × 3
  > **LCM = 2⁴ × 3¹ × 5¹ = 240.**
  Step 2: For N to be a perfect cube, every prime exponent must be a multiple of 3:
  - 2⁴ must be raised to 2⁶ (multiply by 2²).
  - 3¹ must be raised to 3³ (multiply by 3²).
  - 5¹ must be raised to 5³ (multiply by 5²).
  > **N = 2⁶ × 3³ × 5³ = (2² × 3 × 5)³ = 60³ = 216,000.**
  Sum of digits of N = 2 + 1 + 6 + 0 + 0 + 0 = 9.
- **⚡ Exam Shortcut:** Primes needed from (12, 16, 20, 24): max power of 2 is 2⁴ (round up to 2⁶), plus 3¹ → 3³ and 5¹ → 5³.
So N = (2² × 3 × 5)³ = 60³ = 216,000.
Digit sum = 2 + 1 + 6 = 9.
*(Even faster: since 9 | N because 3³ | N, and N = 60³ clearly has small digits, digit sum is a multiple of 9 → 9!)*
- **✅ Answer:** **9**

---

## Concept 10: Least Number Leaving the Same Remainder r When Divided by a, b, c

### 📖 Theory & Core Formulas

### Core Concept

Suppose we want to find the **least number `N`** (greater than the divisors) which, when divided separately by `a, b, c, ...`, leaves the **same remainder `r`** in every case (where `0 ≤ r < min(a, b, c, ...)`).

> **Formula:**
> `Required Least Number (N) = LCM(a, b, c, ...) + r`

> **General Family of All Such Numbers:**
> `N = k × LCM(a, b, c, ...) + r`, where `k = 1, 2, 3, ...`

---

### Why Does This Work? (Intuition)

If `N` leaves remainder `r` when divided by `a, b,` and `c`, then removing that extra `r` makes the remaining number `(N − r)` **perfectly divisible** by `a, b,` and `c`.

- `(N − r)` is a common multiple of `a, b, c`.
- The **smallest positive** common multiple of `a, b, c` is `L = LCM(a, b, c)`.
- Therefore: `N − r = L` ⇒ **`N = L + r`**.

---

### Sub-Cases Tested in SSC Exams

| Sub-Case | Condition in Question | Exact Expression |
| :--- | :--- | :--- |
| **1. Direct Case** | Least number leaving remainder `r` | `LCM(a, b, c) + r` |
| **2. Exact Divisibility** | `r = 0` (leaves no remainder) | `LCM(a, b, c)` |
| **3. Bounded / `k`-th Number** | Least number `> M` or between `M₁` and `M₂` | Choose smallest `k ≥ 1` such that `k × LCM(a, b, c) + r` falls in the range |
| **4. 2nd / 3rd Least Number** | "Second smallest number..." | Put `k = 2` (or `k = 3`) in `k × LCM(a, b, c) + r` |

> **Important Validity Check:** Always ensure `r < min(a, b, c)`. A remainder can never be greater than or equal to the divisor!

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Option-Elimination (Subtract `r` First):**
   Compute `(Option − r)` for each choice and immediately test divisibility rules of the divisors (especially `9`, `11`, `8`, `5`, `4`, `3`).
   - Example: If one divisor is `10` or `20` and `r = 7`, the answer **must end in `7`**.
   - If `9` or `27` is a divisor, the digit sum of `(Option − r)` **must be a multiple of `9`**.

2. **Quick Range Scaling for `k`:**
   When a lower bound `M` is given (`N > M`), compute `⌊(M − r) / L⌋ + 1` to jump directly to the exact `k` without trial and error.

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Using `LCM − r` instead of `LCM + r`** | Confusing Concept 10 (same remainder) with Concept 11 (constant difference). | Remember: to leave a **surplus** remainder `r`, the number must be **`r` MORE** than a multiple (`+ r`). |
| **Multiplying divisors instead of taking LCM** | Using `(a × b × c) + r` instead of `LCM(a, b, c) + r`. | Always factorize and take **highest powers** of primes (LCM) so you get the *least* number. |
| **Forgetting the `k > 1` constraint** | Stopping at `LCM + r` even when the question specifies `"greater than 1000"` or `"between 2000 and 3000"`. | Always write `N = k × LCM + r` first, then apply the range condition. |
| **The `k = 0` (`N = r`) technicality** | Technically `5 ÷ 12` gives quotient `0` and remainder `5`. | In SSC exams, `"least number"` here conventionally means the least number greater than the divisors (`k = 1`, i.e., `LCM + r`), unless options explicitly include `r`. |
| **Digit-sum / Remainder twist** | Tier-II questions ask for `"sum of digits of x"` or `"remainder when x is divided by 13"` to block option plugging. | Master the `N = k × L + r` method cleanly so you don't rely solely on options. |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the least number which when divided by 12, 15, 20, and 24 leaves a remainder of 5 in each case.

- **Basic Method:** Step 1: Find LCM(12, 15, 20, 24) using prime factorization:
  - 12 = 2² × 3
  - 15 = 3 × 5
  - 20 = 2² × 5
  - 24 = 2³ × 3
  - LCM = 2³ × 3 × 5 = 8 × 3 × 5 = 120.
  Step 2: Apply the formula N = LCM(a, b, c, d) + r:
  - N = 120 + 5 = 125.
  Verification: 125 ÷ 12 = 10 (remainder 5), 125 ÷ 15 = 8 (remainder 5), 125 ÷ 20 = 6 (remainder 5), 125 ÷ 24 = 5 (remainder 5).
- **⚡ Exam Shortcut:** Multiple of 20 ends in 0, so N = multiple of 20 + 5 must end in 5. Check multiples of the largest divisor 24: 24, 48, 72, 96, 120. Since 120 ends in 0 and is divisible by 15 and 12, LCM = 120. Add 5 → 125 (10 seconds).
- **✅ Answer:** **125**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the least number greater than 1000 which when divided by 16, 24, 36, and 54 leaves a remainder of 7 in each case.

- **Basic Method:** Step 1: Find LCM(16, 24, 36, 54):
  - 16 = 2⁴
  - 24 = 2³ × 3
  - 36 = 2² × 3²
  - 54 = 2 × 3³
  - LCM = 2⁴ × 3³ = 16 × 27 = 432.
  Step 2: Write the general family of numbers leaving remainder 7:
  - N = 432k + 7, where k = 1, 2, 3, ...
  Step 3: Find the smallest k such that N > 1000:
  - For k = 1: N = 432(1) + 7 = 439 (< 1000)
  - For k = 2: N = 432(2) + 7 = 871 (< 1000)
  - For k = 3: N = 432(3) + 7 = 1296 + 7 = 1303 (> 1000).
  Thus, the required least number greater than 1000 is 1303.
- **⚡ Exam Shortcut:** Compute LCM = 16 × 27 = 432. Divide 1000 by 432 → quotient ≈ 2.31, so take k = 3. Then 432 × 3 + 7 = 1296 + 7 = 1303. In options, subtract 7 and test divisibility by 9 (digit sum = 9 or 18) and 16.
- **✅ Answer:** **1303**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Let x be the least number between 2000 and 3000 which when divided by 18, 24, 30, and 36 leaves a remainder of 11 in each case. What is the sum of the digits of x?

- **Basic Method:** Step 1: Find LCM(18, 24, 30, 36):
  - 18 = 2 × 3²
  - 24 = 2³ × 3
  - 30 = 2 × 3 × 5
  - 36 = 2² × 3²
  - LCM = 2³ × 3² × 5 = 8 × 9 × 5 = 360.
  Step 2: Write the general number form:
  - x = 360k + 11.
  Step 3: Apply the range constraint 2000 < x < 3000:
  - 2000 < 360k + 11 < 3000
  - 1989 < 360k < 2989
  - Since 360 × 5 = 1800 and 360 × 6 = 2160, the smallest valid integer is k = 6.
  Step 4: Compute x and the sum of its digits:
  - x = 360 × 6 + 11 = 2160 + 11 = 2171.
  - Sum of digits of x = 2 + 1 + 7 + 1 = 11.
- **⚡ Exam Shortcut:** LCM(18, 24, 30, 36) = 360. Notice 360 × 5 = 1800 (< 2000), so the first multiple above 2000 is 1800 + 360 = 2160. Add 11 → x = 2171. Digit sum = 2 + 1 + 7 + 1 = 11. (Even faster: every multiple of 360 is divisible by 9; 2160 has digit sum 9, and adding 11 adds 1 + 1 = 2 → 11.)
- **✅ Answer:** **11**

---

## Concept 11: Least Number Leaving Different Remainders r1, r2, r3 (Constant Difference a−r1 = b−r2 = d)

### 📖 Theory & Core Formulas

### Core Concept

When a number `N` is divided by different divisors `a, b, c`, it leaves different remainders `r₁, r₂, r₃` respectively, such that the **difference between each divisor and its corresponding remainder is constant**:

`a − r₁ = b − r₂ = c − r₃ = d` (constant)

> **Formula:**
> `Required Least Number (N) = LCM(a, b, c) − d`
> where `d = a − r₁ = b − r₂ = c − r₃`

> **General Family of All Such Numbers:**
> `N = k × LCM(a, b, c) − d`, where `k = 1, 2, 3, ...`

---

### Why Does This Work? (Intuition)

Think in terms of **shortfall (negative remainder)**:
- Dividing `N` by `a` leaves remainder `r₁`, meaning `N` is **short by `d = a − r₁`** from the next multiple of `a`. So `(N + d)` is divisible by `a`.
- Similarly, `(N + d)` is divisible by `b`, and `(N + d)` is divisible by `c`.
- Therefore, `(N + d)` is a **common multiple** of `a, b, c`.
- Taking the smallest positive common multiple `L = LCM(a, b, c)`:
  `N + d = L` ⇒ **`N = L − d`**.

---

### Comparison: Concept 10 vs Concept 11

| Feature | Concept 10 (Same Remainder `r`) | Concept 11 (Constant Difference `d`) |
| :--- | :--- | :--- |
| **Remainders** | Same `r` for all divisors | Different `r₁, r₂, r₃`, with `a − r₁ = b − r₂ = c − r₃ = d` |
| **Divisible Expression** | `(N − r)` is divisible by `a, b, c` | `(N + d)` is divisible by `a, b, c` |
| **Formula** | `k × LCM(a, b, c) + r` | `k × LCM(a, b, c) − d` |

*(Note: If `a − r₁`, `b − r₂`, `c − r₃` are NOT equal, the `LCM − d` shortcut cannot be used; you must test numbers satisfying `a·m + r₁` against the other divisors.)*

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Option-Elimination (`Option + d` Check):**
   Spot `d = a − r₁` in 2 seconds. Add `d` to each option and check which `(Option + d)` is divisible by `a, b, c`.
   - Example: If `d = 4` and one divisor is `25` or `20`, then `(Option + 4)` must end in `00, 20, 40, 60, 80` (for `20`) or `00, 25, 50, 75` (for `25`). This instantly eliminates 2–3 options!

2. **Quick Check for Constant `d`:**
   Always compute `(a − r₁)` and `(b − r₂)` first; if they match, check `(c − r₃)` to confirm before applying `LCM − d`.

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Using `LCM + d` instead of `LCM − d`** | Mixing up Concept 10 (`+ r`) with Concept 11 (`− d`). | Remember: `N` is **short** of being a multiple by `d`, so you must **subtract `d`** from `LCM`. |
| **Subtracting `r₁` instead of `d`** | Writing `LCM − r₁` directly. | Never subtract `r₁`! Subtract `d = (divisor − remainder)`. |
| **Non-constant `d` (rare twist)** | If `a − r₁ ≠ b − r₂`, the `LCM − d` formula does NOT apply. | Check all differences first. If non-constant, solve step-by-step using `N = a·x + r₁ = b·y + r₂`. |
| **Greatest number below `M` check** | Testing `k` only up to `M / L` without checking if `(k+1)·L − d < M`. | Solve `k·L − d < M ⇒ k·L < M + d` carefully! |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the least number which when divided by 12, 16, 24, and 36 leaves remainders 7, 11, 19, and 31 respectively.

- **Basic Method:** Step 1: Check the difference between each divisor and its remainder:
  - 12 − 7 = 5
  - 16 − 11 = 5
  - 24 − 19 = 5
  - 36 − 31 = 5
  Since the difference is constant, d = 5.
  Step 2: Find LCM(12, 16, 24, 36):
  - 12 = 2² × 3
  - 16 = 2⁴
  - 24 = 2³ × 3
  - 36 = 2² × 3²
  - LCM = 2⁴ × 3² = 16 × 9 = 144.
  Step 3: Apply N = LCM − d:
  - N = 144 − 5 = 139.
  Verification: 139 ÷ 12 = 11 (R 7), 139 ÷ 16 = 8 (R 11), 139 ÷ 24 = 5 (R 19), 139 ÷ 36 = 3 (R 31).
- **⚡ Exam Shortcut:** Check 12 − 7 = 5 (constant difference d = 5). LCM(12, 16, 24, 36) = 144 (since 144 = 16 × 9 is divisible by 12 and 24). Required number = 144 − 5 = 139. In options, check which (Option + 5) is divisible by 16 and 9.
- **✅ Answer:** **139**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the least 4-digit number which when divided by 15, 20, 25, and 30 leaves remainders 11, 16, 21, and 26 respectively.

- **Basic Method:** Step 1: Verify the constant difference d:
  - 15 − 11 = 4
  - 20 − 16 = 4
  - 25 − 21 = 4
  - 30 − 26 = 4
  So d = 4.
  Step 2: Find LCM(15, 20, 25, 30):
  - 15 = 3 × 5
  - 20 = 2² × 5
  - 25 = 5²
  - 30 = 2 × 3 × 5
  - LCM = 2² × 3 × 5² = 4 × 3 × 25 = 300.
  Step 3: Form the general family N = 300k − 4:
  - For k = 3: 300(3) − 4 = 896 (3-digit number, too small)
  - For k = 4: 300(4) − 4 = 1200 − 4 = 1196 (smallest 4-digit number).
  Hence, the required least 4-digit number is 1196.
- **⚡ Exam Shortcut:** Constant difference d = 4. LCM = 300. Since N + 4 must be a 4-digit multiple of 300, the smallest multiple of 300 that is ≥ 1000 is 1200 (check: 900 − 4 = 896 is 3 digits). Therefore, N = 1200 − 4 = 1196. Note that any valid answer must end in 96!
- **✅ Answer:** **1196**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Let N be the greatest number less than 5000 which when divided by 14, 21, 28, and 35 leaves remainders 9, 16, 23, and 30 respectively. What is the remainder when N is divided by 11?

- **Basic Method:** Step 1: Verify the constant difference d:
  - 14 − 9 = 5
  - 21 − 16 = 5
  - 28 − 23 = 5
  - 35 − 30 = 5
  Thus d = 5.
  Step 2: Find LCM(14, 21, 28, 35):
  - 14 = 2 × 7
  - 21 = 3 × 7
  - 28 = 2² × 7
  - 35 = 5 × 7
  - LCM = 2² × 3 × 5 × 7 = 420.
  Step 3: Find the greatest number N < 5000 of the form N = 420k − 5:
  - 420k − 5 < 5000 ⇒ 420k < 5005
  - 420 × 11 = 4620
  - 420 × 12 = 5040 (giving 5040 − 5 = 5035 > 5000, invalid)
  - So k = 11 ⇒ N = 4620 − 5 = 4615.
  Step 4: Divide N = 4615 by 11:
  - 4615 = 11 × 419 + 6.
  - Remainder = 6.
- **⚡ Exam Shortcut:** d = 5, LCM = 420. Since 420 × 12 − 5 = 5035 > 5000, we immediately know k = 11 and N = 420 × 11 − 5. Do NOT even multiply 420 × 11! Since (420 × 11) is already divisible by 11, N = (multiple of 11) − 5 leaves remainder 11 − 5 = 6 when divided by 11.
- **✅ Answer:** **6**

---

## Concept 12: Least Number Leaving Remainder r with a, b, c AND Exactly Divisible by k

### 📖 Theory & Core Formulas

### Core Concept

This is one of the highest-frequency SSC CGL / CHSL patterns, combining **Concept 10 (or 11)** with an extra divisibility condition:

> Find the least number `N` which, when divided by `a, b, c`, leaves the same remainder `r` in each case (or constant difference `d`), **AND is completely divisible by `k`**.

---

### Standard Step-by-Step Method

> **Step 1:** Find `L = LCM(a, b, c)`.
> **Step 2:** Write the general form:
>   - Same remainder `r`: `N = L × m + r` (`m = 1, 2, 3, ...`)
>   - Constant difference `d`: `N = L × m − d` (`m = 1, 2, 3, ...`)
> **Step 3:** Find the **smallest positive integer `m`** such that `N` is exactly divisible by `k`.

---

### Fast Algebraic Remainder Reduction (How to Find `m` Instantly)

Never multiply `L × m` for large `m` by brute force! Instead, divide `L` by `k` to get a small remainder `L₀`:

`L = k × q + L₀`

Then:
`L × m + r = (k × q) × m + (L₀ × m + r)`

Since `(k × q) × m` is already a multiple of `k`, **`N` is divisible by `k` if and only if `(L₀ × m + r)` is divisible by `k`!**

Now just plug `m = 1, 2, 3, ...` into the tiny expression `(L₀ × m + r)` until you hit a multiple of `k`.

*(Similarly, for constant difference `d`, test `(L₀ × m − d)` for divisibility by `k`.)*

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Dual Option Filter (Fastest in Tier-I):**
   Every valid answer in MCQ options must pass **both** checks simultaneously:
   - **Check 1:** The option itself MUST be divisible by `k` (test `9`, `11`, `7`, `13`).
   - **Check 2:** `(Option − r)` MUST be divisible by `a, b, c` (check trailing zeros/digits first!).
   *Most questions are solved in 5 seconds without even computing `LCM`!*

2. **Remainder Reduction Shortcut (When Options Can't Be Tested):**
   Instead of computing `840 × 1`, `840 × 2`, `840 × 3`, ... and dividing huge numbers by `k`, replace `L` by its small remainder `L₀ = L mod k`. Solve `L₀ × m + r ≡ 0 (mod k)` mentally!

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Computing `LCM(a, b, c, k) + r`** | Treating `k` like another divisor that leaves remainder `r`. | Read carefully: `N` leaves remainder `r` with `a, b, c`, NOT with `k`! `k` divides `N` **exactly**. |
| **Stopping at `m = 1` (`L + r`)** | Forgetting to check divisibility by `k`. | `L + r` is only step 1; keep testing `m = 1, 2, 3, ...` via `L₀ × m + r` until `k` divides it. |
| **Constant difference `d` combined with `k`** | Tier-II merges Concept 11 and Concept 12. | Same method! Just write `N = L × m − d` and solve `(L₀ × m − d)` divisible by `k`. |
| **No-solution check** | If `HCF(L₀, k)` does not divide `r`, no such `N` exists. | Not an issue in standard SSC problems with valid answers, unless an option says "No such number exists". |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the least number which when divided by 5, 6, 7, and 8 leaves a remainder 3, but when divided by 9 leaves no remainder.

- **Basic Method:** Step 1: Find L = LCM(5, 6, 7, 8):
  - 5 = 5, 6 = 2 × 3, 7 = 7, 8 = 2³
  - L = 2³ × 3 × 5 × 7 = 840.
  Step 2: Write the general form of the number:
  - N = 840m + 3, where m = 1, 2, 3, ...
  Step 3: Find the smallest m such that (840m + 3) is divisible by 9:
  - Divide 840 by 9: 840 = 9 × 93 + 3 (remainder is 3).
  - Thus, remainder of (840m + 3) ÷ 9 is the same as remainder of (3m + 3) ÷ 9.
  - Try m = 1: 3(1) + 3 = 6 (not divisible by 9).
  - Try m = 2: 3(2) + 3 = 9 (divisible by 9!).
  Step 4: Substitute m = 2:
  - N = 840 × 2 + 3 = 1680 + 3 = 1683.
  Verification: 1 + 6 + 8 + 3 = 18 (divisible by 9), and 1683 − 3 = 1680 is divisible by 5, 6, 7, and 8.
- **⚡ Exam Shortcut:** L = LCM(5, 6, 7, 8) = 840. Reduce 840 mod 9 using digit sum: 8 + 4 + 0 = 12 → 3. So 3m + 3 must be divisible by 9 → m = 2. Answer = 840 × 2 + 3 = 1683. (With options: pick the smallest option whose digit sum is divisible by 9 and whose last digit is 3 or 8.)
- **✅ Answer:** **1683**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the least number which when divided by 12, 15, 18, and 27 leaves a remainder of 5 in each case, and is completely divisible by 11.

- **Basic Method:** Step 1: Find L = LCM(12, 15, 18, 27):
  - 12 = 2² × 3
  - 15 = 3 × 5
  - 18 = 2 × 3²
  - 27 = 3³
  - L = 2² × 3³ × 5 = 4 × 27 × 5 = 540.
  Step 2: Form N = 540m + 5, divisible by 11.
  Step 3: Reduce 540 modulo 11:
  - 540 = 11 × 49 + 1 (remainder is 1).
  - So (540m + 5) leaves the same remainder as (1 × m + 5) = (m + 5) when divided by 11.
  Step 4: Find smallest positive integer m so that (m + 5) is divisible by 11:
  - m + 5 = 11 ⇒ m = 6.
  Step 5: Compute N:
  - N = 540 × 6 + 5 = 3240 + 5 = 3245.
  Verification: 3245 ÷ 11 = 295 (exact), and 3240 is divisible by 12, 15, 18, 27.
- **⚡ Exam Shortcut:** LCM = 540. Using 11-divisibility (5 − 4 + 0 = 1), 540 leaves remainder 1 mod 11. So we need m + 5 = 11 ⇒ m = 6. Therefore N = 540 × 6 + 5 = 3245. In MCQ options, check divisibility by 11 and ensure the number ends in 5 (since 20/10-like product 12×15 ends in 0).
- **✅ Answer:** **3245**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Let x be the least number which when divided by 8, 12, 16, and 20 leaves remainders 5, 9, 13, and 17 respectively, and x is exactly divisible by 13. What is the sum of the digits of x?

- **Basic Method:** Step 1: Identify the constant difference d:
  - 8 − 5 = 3, 12 − 9 = 3, 16 − 13 = 3, 20 − 17 = 3 ⇒ d = 3.
  Step 2: Find L = LCM(8, 12, 16, 20):
  - 8 = 2³, 12 = 2² × 3, 16 = 2⁴, 20 = 2² × 5
  - L = 2⁴ × 3 × 5 = 16 × 15 = 240.
  Step 3: Write x = 240m − 3, such that x is divisible by 13.
  Step 4: Reduce 240 modulo 13:
  - 13 × 18 = 234, so 240 = 13 × 18 + 6 (remainder is 6).
  - Hence (6m − 3) must be divisible by 13.
  - Factor out 3: 3(2m − 1) must be divisible by 13. Since 3 and 13 are coprime, (2m − 1) must be a multiple of 13.
  Step 5: Solve for smallest m:
  - 2m − 1 = 13 ⇒ 2m = 14 ⇒ m = 7.
  - (Check m = 1..6: 6m − 3 gives 3, 9, 15, 21, 27, 33 — none divisible by 13; at m = 7, 42 − 3 = 39 = 13 × 3.)
  Step 6: Find x and sum of its digits:
  - x = 240 × 7 − 3 = 1680 − 3 = 1677.
  - Verification: 1677 ÷ 13 = 129 (exact).
  - Sum of digits = 1 + 6 + 7 + 7 = 21.
- **⚡ Exam Shortcut:** Notice d = 3 and L = 240. Reduce 240 mod 13: 240 − 234 = 6. Solve 6m − 3 ≡ 0 (mod 13) ⇒ 2m − 1 = 13 ⇒ m = 7. Thus x = 240 × 7 − 3 = 1677, digit sum = 1 + 6 + 7 + 7 = 21.
- **✅ Answer:** **21**

---

## Concept 13: Largest & Smallest n-Digit Number Divisible by (or Leaving Remainder with) Given Numbers

### 📖 Theory & Core Formulas

### Core Concept

Let `L = LCM(a, b, c)`. We use the standard boundaries for `n`-digit numbers:
- **Largest `n`-digit number (`Max_n`):** `999...9` (`n` nines, e.g., `999` for 3-digit, `9999` for 4-digit).
- **Smallest `n`-digit number (`Min_n`):** `100...0` (`1` followed by `n − 1` zeros, e.g., `100` for 3-digit, `1000` for 4-digit).

---

### Case 1: Exact Divisibility (No Remainder)

1. **Largest `n`-digit number divisible by `a, b, c`:**
   Divide `Max_n` by `L` to get remainder `R`.
   > **Formula:** `Largest = Max_n − R`

2. **Smallest `n`-digit number divisible by `a, b, c`:**
   Divide `Min_n` by `L` to get remainder `R`.
   > **Formula:**
   > - If `R = 0`: `Smallest = Min_n`
   > - If `R ≠ 0`: `Smallest = Min_n + (L − R)`

---

### Case 2: Leaving Same Remainder `r` (`r < min(a, b, c)`)

Do **NOT** just find the divisible `n`-digit number and blindly add `r` — that can overflow past `Max_n` or miss a smaller valid `n`-digit number near `Min_n`! Use the **bulletproof boundary adjustment**:

1. **Largest `n`-digit number leaving remainder `r`:**
   We need the largest multiple of `L` that is `≤ (Max_n − r)`, then add `r`.
   - Let `R = (Max_n − r) mod L`.
   > **Formula:** `Largest = (Max_n − r) − R + r = Max_n − R` *(Wait: check carefully! Subtracting `R` from `(Max_n − r)` gives `(Max_n − r − R)`, which is the largest multiple of `L` ≤ `Max_n − r`. Adding `r` back gives `Max_n − R` where `R = (Max_n − r) mod L`!)*

2. **Smallest `n`-digit number leaving remainder `r`:**
   We need the smallest multiple of `L` that is `≥ (Min_n − r)`, then add `r`.
   - Let `R = (Min_n − r) mod L`.
   > **Formula:**
   > - If `R = 0`: `Smallest = Min_n`
   > - If `R ≠ 0`: `Smallest = Min_n + (L − R)` *(where `R = (Min_n − r) mod L`)*

---

### Case 3: Constant Difference `d` (`a − r₁ = d`)

- **Largest `n`-digit:** Find largest multiple of `L` ≤ `(Max_n + d)`, then subtract `d`.
- **Smallest `n`-digit:** Find smallest multiple of `L` ≥ `(Min_n + d)`, then subtract `d`.

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Target `10ⁿ` Adjustment (For Largest `n`-Digit):**
   Instead of dividing `9999` by `L` via long division, find a clean multiple of `L` near `10,000` (or `100,000`), and step back by `L` until it drops below `10,000`!
   - Example: `L = 540` ⇒ `540 × 20 = 10,800` ⇒ `10,800 − 2(540) = 9,720`. Done in 3 seconds!

2. **Divisibility Check on Options:**
   Start checking from the **largest** option (if `"largest"` is asked) or **smallest** option (if `"smallest"` is asked) using `(Option − r)` divisibility rules.

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **The Overflow Trap (Largest `n`-digit + `r`)** | Finding `Largest_div` (e.g., `9996`) and blindly adding `r` (`+ 7 = 10003`, 5 digits!). | Always divide `(Max_n − r)` by `L` first, NOT `Max_n`! Or check if `Largest_div + r > Max_n`; if so, subtract `L`. |
| **The Missed Candidate Trap (Smallest `n`-digit + `r`)** | Finding `Smallest_div` (e.g., `1080`) and adding `r` (`+ 45 = 1125`), missing `1080 − 120 + 45 = 1005`! | Always divide `(Min_n − r)` by `L` and round **up** to the next multiple of `L`, then add `r`. |
| **Adding `R` instead of `(L − R)` for smallest `n`-digit** | Writing `Min_n + R` instead of `Min_n + (L − R)`. | Remember: `Min_n − R` goes *below* `Min_n`, so you must step forward by `(L − R)`. |
| **Adding `L` when `R = 0`** | Turning `1000` into `1000 + L` even though `1000` is already divisible by `L`. | If `R = 0`, `Min_n` itself is the answer! |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the largest 4-digit number that is exactly divisible by 12, 15, 18, and 27.

- **Basic Method:** Step 1: Find L = LCM(12, 15, 18, 27):
  - 12 = 2² × 3, 15 = 3 × 5, 18 = 2 × 3², 27 = 3³
  - L = 2² × 3³ × 5 = 4 × 27 × 5 = 540.
  Step 2: Divide the largest 4-digit number (9999) by L = 540:
  - 9999 ÷ 540: 540 × 18 = 9720.
  - Remainder R = 9999 − 9720 = 279.
  Step 3: Subtract the remainder R from 9999:
  - Required number = 9999 − 279 = 9720.
- **⚡ Exam Shortcut:** L = 540. Check multiples of 540 near 10,000: 540 × 20 = 10800. Subtract 540 twice: 10800 − 1080 = 9720 (immediately < 10000). Answer = 9720. In options, pick the largest option ending in 0 whose digit sum is divisible by 9 (and ÷ 27).
- **✅ Answer:** **9720**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the smallest 4-digit number which when divided by 8, 12, 18, and 24 leaves a remainder of 5 in each case.

- **Basic Method:** Step 1: Find L = LCM(8, 12, 18, 24):
  - 8 = 2³, 12 = 2² × 3, 18 = 2 × 3², 24 = 2³ × 3
  - L = 2³ × 3² = 8 × 9 = 72.
  Step 2: We need the smallest 4-digit number of the form 72k + 5 ≥ 1000:
  - Equivalently, 72k ≥ 1000 − 5 = 995.
  Step 3: Divide 995 by 72:
  - 72 × 13 = 936 (remainder 59).
  - Next multiple: 72 × 14 = 1008 (≥ 995).
  Step 4: Add remainder 5:
  - Required number = 1008 + 5 = 1013.
  Verification: 1013 − 72 = 941 (only 3 digits), so 1013 is indeed the smallest 4-digit number.
- **⚡ Exam Shortcut:** L = 72. Divide 1000 by 72: 72 × 13 = 936 (R = 64). Smallest 4-digit multiple of 72 is 1000 + (72 − 64) = 1008. Check if (1008 − 72 + 5 = 941) is 4-digit: No! So 1008 + 5 = 1013.
- **✅ Answer:** **1013**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Find the largest 4-digit number which when divided by 12, 14, 21, and 28 leaves a remainder of 7 in each case.

- **Basic Method:** Step 1: Find L = LCM(12, 14, 21, 28):
  - 12 = 2² × 3, 14 = 2 × 7, 21 = 3 × 7, 28 = 2² × 7
  - L = 2² × 3 × 7 = 84.
  Step 2: We need the largest 4-digit number of the form 84k + 7 ≤ 9999:
  - Notice the overflow trap if done carelessly: 9999 ÷ 84 gives 84 × 119 = 9996 (remainder 3). If you blindly add 7 to 9996, you get 10003, which is a 5-digit number!
  Step 3: Apply the safe rule: find the largest multiple of 84 ≤ (9999 − 7) = 9992:
  - Divide 9992 by 84: 84 × 118 = 9912 (remainder 80).
  Step 4: Add remainder 7:
  - Required number = 9912 + 7 = 9919.
  Verification: 9919 − 7 = 9912 = 84 × 118, and the next valid number is 9919 + 84 = 10003 (5 digits).
- **⚡ Exam Shortcut:** L = 84. Since 84 × 120 = 10080, stepping back by 84 gives 9996. Adding 7 overflows 9999 (9996 + 7 = 10003), so step back one more L: 9996 − 84 + 7 = 9912 + 7 = 9919! Always verify the answer is ≤ 9999.
- **✅ Answer:** **9919**

---

## Concept 14: Greatest Divisor Leaving the Same Remainder r (Known r vs Unknown r Difference Method)

### 📖 Theory & Core Formulas

### Core Concept

Here we want the **greatest divisor `D`** that divides `a, b, c` leaving the **same remainder `r`** in every case. Depending on whether `r` is given in the question, there are **two distinct methods**:

---

### Case A: Remainder `r` is KNOWN

> **Formula (Known `r`):**
> `D = HCF(a − r, b − r, c − r)`

- **Why it works:** Since dividing `a, b, c` by `D` leaves remainder `r`, subtracting `r` makes `(a − r)`, `(b − r)`, and `(c − r)` completely divisible by `D`. The greatest such divisor is their HCF.
- **Validity condition:** `D > r`.

---

### Case B: Remainder `r` is UNKNOWN (Difference Method)

When the question says *"leaves the same remainder in each case"* **without stating `r`**, let the numbers be sorted as `a < b < c`.

> **Formula (Unknown `r`):**
> `D = HCF(b − a, c − b, c − a) = HCF(b − a, c − b)`

- **Why it works:** Let `a = D·q₁ + r`, `b = D·q₂ + r`, and `c = D·q₃ + r`.
  When we subtract any two of them, the unknown remainder `r` cancels out completely:
  - `b − a = D·(q₂ − q₁)`
  - `c − b = D·(q₃ − q₂)`
  - `c − a = D·(q₃ − q₁)`
  Hence `D` divides all pairwise differences, and the greatest such `D` is `HCF(b − a, c − b, c − a)`.

- **Finding the Unknown Remainder `r` (Bonus):** Once `D` is found, simply divide `a` by `D` to find the exact common remainder `r`! SSC Tier-II frequently asks for `(D + r)`, `(D − r)`, or the sum of digits of `D`.

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Two Adjacent Differences Are Enough (Unknown `r`):**
   Sort the three numbers `a < b < c`. You only need `HCF(b − a, c − b)`! Because `(c − a) = (b − a) + (c − b)`, any common divisor of `(b − a)` and `(c − b)` automatically divides `(c − a)`.

2. **Difference-of-Differences Trick:**
   If `(b − a)` and `(c − b)` are still somewhat large, subtract them again: `|(b − a) − (c − b)|`! Factorize that tiny number and test its largest factor.

3. **Instant Keyword Identification:**
   - `"Least number which WHEN divided BY a, b, c..."` → **LCM**
   - `"Greatest number which DIVIDES a, b, c..."` → **HCF**

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Taking `HCF(a, b, c)` directly when `r` is unknown** | Thinking no remainder is given means `r = 0`. | `"Same remainder"` means `r` is an **unknown constant**, NOT zero! Always take differences first. |
| **Confusing HCF with LCM** | Using LCM on `"greatest number that divides..."`. | Notice **divides** `a, b, c` ⇒ divisor `≤ min(a, b, c)` ⇒ **HCF**. |
| **Stopping at `x` when `(x − y)` or `(x + y)` is asked** | Missing the second half of Tier-II questions asking for `x − y`, `x + y`, or `y` alone. | Once you find `D = x`, always divide the smallest number `a` by `x` to get `y = r`. |
| **Invalid `D ≤ r` in Known `r` case** | Misreading `"remainder r"` or miscalculating HCF. | Always check `D > r`. |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the greatest number that will divide 135, 187, and 265 leaving a remainder of 5 in each case.

- **Basic Method:** Step 1: Subtract the known remainder r = 5 from each number:
  - 135 − 5 = 130
  - 187 − 5 = 182
  - 265 − 5 = 260
  Step 2: Find HCF(130, 182, 260) via prime factorization:
  - 130 = 2 × 5 × 13
  - 182 = 2 × 7 × 13
  - 260 = 2² × 5 × 13
  - Common factors with minimum powers: 2¹ × 13¹ = 26.
  Step 3: Validity check: 26 > 5 (valid divisor!).
  Verification: 135 = 26×5 + 5, 187 = 26×7 + 5, 265 = 26×10 + 5.
- **⚡ Exam Shortcut:** Subtract 5: 130, 182, 260. Take the difference between the two closest numbers: 182 − 130 = 52. Factors of 52 are 52, 26, 13, ... Check 52: doesn't divide 130. Check 26: divides 130 (26×5), 182 (26×7), and 260 (26×10). Answer = 26!
- **✅ Answer:** **26**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the greatest number that divides 419, 678, and 863 leaving the same remainder in each case.

- **Basic Method:** Step 1: Since the remainder r is unknown, apply the Difference Method to 419, 678, and 863:
  - 678 − 419 = 259
  - 863 − 678 = 185
  - 863 − 419 = 444
  Step 2: Find HCF(259, 185, 444) using Euclidean division on the two smaller differences:
  - 259 ÷ 185 = 1 (remainder 74)
  - 185 ÷ 74 = 2 (remainder 37)
  - 74 ÷ 37 = 2 (remainder 0)
  - So HCF(259, 185) = 37.
  - Check 444 ÷ 37 = 12 (exact).
  Thus, the greatest such divisor is 37. (Note: the common remainder is 419 mod 37 = 12.)
- **⚡ Exam Shortcut:** Compute the two adjacent differences: 678 − 419 = 259 and 863 − 678 = 185. Take their difference again: 259 − 185 = 74 = 2 × 37. Since 259 and 185 are odd, 2 cannot divide them, so test 37: 37 × 5 = 185, 37 × 7 = 259. Answer = 37.
- **✅ Answer:** **37**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** When 1062, 1134, and 1182 are divided by the greatest number x, the remainder in each case is y. What is the value of (x − y)?

- **Basic Method:** Step 1: Use the Difference Method to find x:
  - 1134 − 1062 = 72
  - 1182 − 1134 = 48
  - 1182 − 1062 = 120
  Step 2: Compute x = HCF(72, 48, 120):
  - 72 = 24 × 3
  - 48 = 24 × 2
  - 120 = 24 × 5
  - Since HCF(3, 2, 5) = 1, x = 24.
  Step 3: Find the common remainder y by dividing 1062 by x = 24:
  - 24 × 44 = 1056
  - y = 1062 − 1056 = 6.
  - (Check: 1134 = 24×47 + 6; 1182 = 24×49 + 6.)
  Step 4: Compute (x − y):
  - x − y = 24 − 6 = 18.
- **⚡ Exam Shortcut:** Adjacent differences: 1134 − 1062 = 72 and 1182 − 1134 = 48. Immediately x = HCF(72, 48) = 24. To get y = 1062 mod 24 mentally: 1062 is divisible by 3 (1+0+6+2=9) and leaves remainder 6 mod 8 (62 = 8×7 + 6), so y = 6. Therefore (x − y) = 24 − 6 = 18.
- **✅ Answer:** **18**

---

## Concept 15: Greatest Divisor Leaving Different Remainders r1, r2, r3 on Dividing a, b, c

### 📖 Theory & Core Formulas

### Core Concept

Suppose we want to find the **greatest divisor `D`** which divides `a, b, c` leaving **different remainders `r₁, r₂, r₃`** respectively (with no constant difference pattern required).

> **Formula:**
> `D = HCF(a − r₁, b − r₂, c − r₃)`

> **Essential Validity Condition:**
> `D > max(r₁, r₂, r₃)`
> *(Every remainder must be strictly less than the divisor `D`!)*

---

### Why Does This Work? (Intuition)

- `a` divided by `D` leaves remainder `r₁` ⇒ `(a − r₁)` is an exact multiple of `D`.
- `b` divided by `D` leaves remainder `r₂` ⇒ `(b − r₂)` is an exact multiple of `D`.
- `c` divided by `D` leaves remainder `r₃` ⇒ `(c − r₃)` is an exact multiple of `D`.

Therefore, `D` is a common divisor of `(a − r₁)`, `(b − r₂)`, and `(c − r₃)`. Since we want the **greatest** such divisor, `D` is their **HCF**.

---

### Related Phrasing Twists

- **Two-number case:** `D = HCF(a − r₁, b − r₂)`.
- **How many such divisors `D` exist?** Find `H = HCF(a − r₁, b − r₂, c − r₃)`, then count all factors of `H` that are **strictly greater than `max(r₁, r₂, r₃)`**.
- **"Falls short by `s₁, s₂, s₃`":** If dividing `a, b, c` by `D` falls short of exact divisibility by `s₁, s₂, s₃`, use `D = HCF(a + s₁, b + s₂, c + s₃)`.

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Difference-of-Adjusted-Numbers Trick:**
   After computing `A = a − r₁`, `B = b − r₂`, `C = c − r₃`, do NOT fully factorize all three big numbers! Just subtract the two closest ones (`B − A`), factorize that single difference, and check which factor divides `A` and `C`.

2. **Test Options Directly:**
   In Tier-I MCQs, check `Option > max(r₁, r₂, r₃)` first (often eliminates 1–2 options immediately!), then check if `Option` divides `(a − r₁)` and `(b − r₂)`.

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Adding remainders instead of subtracting** | Confusing `"leaves remainder r₁"` with `"constant difference"` (`LCM − d`). | Always subtract: `(number − remainder)` is what gets divided cleanly! |
| **Mismatching remainders** | Subtracting `r₁` from `b` or `r₂` from `a`. | Match them strictly in order (`"respectively"`): `a − r₁`, `b − r₂`, `c − r₃`. |
| **Accepting a common factor `≤ max(r)`** | Getting e.g. `15` when one remainder is `19`. | A remainder MUST be strictly smaller than the divisor: `D > max(r₁, r₂, r₃)`. |
| **"Short by `s₁, s₂`"** | Inverse phrasing: `"what number divides a, b falling short by s₁, s₂?"` | `"Short by s"` means you must **add** `s`: `D = HCF(a + s₁, b + s₂)`. |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the greatest number that divides 59, 98, and 155 leaving remainders 5, 8, and 11 respectively.

- **Basic Method:** Step 1: Subtract the respective remainders from each number:
  - 59 − 5 = 54
  - 98 − 8 = 90
  - 155 − 11 = 144
  Step 2: Find HCF(54, 90, 144) by prime factorization:
  - 54 = 2 × 3³ = 18 × 3
  - 90 = 2 × 3² × 5 = 18 × 5
  - 144 = 2⁴ × 3² = 18 × 8
  - Common prime factors with minimum powers: 2¹ × 3² = 2 × 9 = 18.
  Step 3: Check condition D > max(5, 8, 11): 18 > 11 (valid).
  Answer = 18.
- **⚡ Exam Shortcut:** Subtract remainders: 54, 90, 144. Take difference of the two smallest: 90 − 54 = 36. Does 36 divide 54? No. Try 36 / 2 = 18: 18 × 3 = 54, 18 × 5 = 90, 18 × 8 = 144. Answer = 18.
- **✅ Answer:** **18**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Find the greatest number which divides 1356, 1874, and 2777 leaving remainders 12, 18, and 25 respectively.

- **Basic Method:** Step 1: Subtract the respective remainders:
  - 1356 − 12 = 1344
  - 1874 − 18 = 1856
  - 2777 − 25 = 2752
  Step 2: Find HCF(1344, 1856, 2752) using Euclidean subtraction / factorization:
  - 1856 − 1344 = 512 = 2⁹
  - Divide 1344 by powers of 2: 1344 = 64 × 21 (where 21 is odd).
  - Thus HCF(1344, 1856) = 64.
  - Verify 2752 ÷ 64 = 43 (exact, and 43 is prime).
  Step 3: Condition check: 64 > max(12, 18, 25) = 25.
  Thus, the greatest divisor is 64.
- **⚡ Exam Shortcut:** Adjusted numbers: 1344, 1856, 2752. Notice 1856 − 1344 = 512 = 2⁹! That means the HCF MUST be a pure power of 2! Check the highest power of 2 dividing 1344: 1344 ÷ 64 = 21 (odd), so HCF = 64. Check 2752 ÷ 64 = 43. Answer = 64 in 8 seconds!
- **✅ Answer:** **64**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Find the sum of the digits of the greatest number D that divides 877, 1351, and 1825 leaving remainders 19, 25, and 31 respectively.

- **Basic Method:** Step 1: Subtract the respective remainders:
  - 877 − 19 = 858
  - 1351 − 25 = 1326
  - 1825 − 31 = 1794
  Step 2: Find HCF(858, 1326, 1794):
  - Difference 1326 − 858 = 468
  - Difference 1794 − 1326 = 468
  - Factorize 468: 468 = 4 × 117 = 4 × 9 × 13 = 2² × 3² × 13.
  - Now check which prime powers of 468 divide 858:
  - 858 = 2 × 429 = 2 × 3 × 143 = 2 × 3 × 11 × 13 = 78 × 11.
  - Common factors of 858 and 468 = 2 × 3 × 13 = 78.
  - Check 1326 = 78 × 17, and 1794 = 78 × 23.
  - So D = HCF(858, 1326, 1794) = 78 (> 31).
  Step 3: Compute sum of digits of D:
  - 7 + 8 = 15.
- **⚡ Exam Shortcut:** Adjusted numbers: 858, 1326, 1794. Adjacent difference is 1326 − 858 = 468 = 6 × 78. Notice 858 ends in 8 (even, not div by 4: 58 ÷ 4 R 2) and 8+5+8 = 21 (div by 3, not 9). Dividing 468 by (2 × 3) removes one 2 and one 3 → 468 / 6 = 78. Verify 78 × 11 = 858! So D = 78, digit sum = 7 + 8 = 15.
- **✅ Answer:** **15**

---

## Concept 16: Bells Ringing Together, Traffic Lights & Clock Synchronization Problems

### 📖 Theory & Core Formulas

### Core Concept

When multiple events (bells tolling, traffic lights changing, clocks chiming, gears/beacons flashing) repeat periodically at fixed intervals `T₁, T₂, T₃, ...` and start simultaneously at `t = 0`:

> **Formula 1 (Next Simultaneous Occurrence):**
> `Interval between consecutive simultaneous events = L = LCM(T₁, T₂, T₃, ...)`

---

### Counting Occurrences in a Given Time `T_total`

Suppose the total duration is `T_total` (converted into the **same unit** as `L`):

> **Formula 2 (Total Count):**
> - **Including the initial event at `t = 0`** (standard phrasing: *"commence together... how many times in `T_total`"*):
>   `Count = ⌊ T_total / L ⌋ + 1`
>
> - **Excluding the initial event at `t = 0`** (phrasing: *"how many times **again** in the next `T_total`"*):
>   `Count = ⌊ T_total / L ⌋`

*(Here `⌊ x ⌋` means the greatest integer ≤ `x`, i.e., drop any remainder/decimal.)*

---

### Essential Rules & Sub-Cases

1. **Unit Consistency First:** Convert all given intervals and `T_total` into a **single unit** (usually seconds) before taking LCM:
   `1 minute = 60 seconds`, `1 hour = 3600 seconds`.
2. **Fractional / Decimal Intervals:** Convert decimals to reduced fractions `(p/q)` and apply:
   `LCM of fractions = LCM(numerators) / HCF(denominators)`.
3. **Why `⌊ T_total / L ⌋ + 1`?** Think of fenceposts: in `30` minutes with `2`-minute gaps, there are `15` gaps, which have `15 + 1 = 16` fenceposts (`0, 2, 4, ..., 30`).

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Always Check "+ 1 vs No + 1" Before Picking the Option:**
   SSC almost always puts **both** `n` and `(n + 1)` in the four options (e.g., `15` and `16`, or `5` and `6`)!
   - `"Commence together... how many times in X minutes"` → **`⌊T_total / L⌋ + 1`**
   - `"How many times AGAIN"` / `"excluding the first"` / `"after starting"` → **`⌊T_total / L⌋`**

2. **Quick Seconds-to-Minutes Conversion:**
   Keep common multiples of `60` handy: `120 s = 2 min`, `180 s = 3 min`, `240 s = 4 min`, `360 s = 6 min`, `420 s = 7 min`, `432 s = 7 min 12 sec`, `600 s = 10 min`.

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **The `+ 1` Fencepost Error** | Blindly adding `+ 1` (or forgetting `+ 1`) without reading the wording. | Look for trigger words: **"including the start / commence together"** ⇒ `+ 1`; **"again / excluding the first"** ⇒ NO `+ 1`. |
| **Mixing Minutes and Seconds** | Taking `LCM(2 min, 45 sec)` as `LCM(2, 45) = 90`. | Convert ALL intervals to the same unit (seconds) **before** taking LCM. |
| **Rounding Up Non-Exact Division** | Getting `30 / 12 = 2.5` and rounding up to `3 + 1 = 4`. | Always take the **floor** `⌊T_total / L⌋`! An incomplete interval hasn't reached the next ring yet. |
| **End-Boundary "Before" vs "Till"** | When `T_total` is an exact multiple of `L` and the question says `"strictly before 9:00 AM"`. | Check if the last ring falls *on* `9:00:00 AM`; `"before"` excludes an exact boundary hit, `"in X minutes"` / `"up to"` includes it. |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Four bells ring at intervals of 6, 8, 12, and 18 seconds. If they start ringing together at 10:00 AM, at what time will they next ring together?

- **Basic Method:** Step 1: Find the time interval after which they ring together again = LCM(6, 8, 12, 18):
  - 6 = 2 × 3
  - 8 = 2³
  - 12 = 2² × 3
  - 18 = 2 × 3²
  - LCM = 2³ × 3² = 8 × 9 = 72 seconds.
  Step 2: Convert 72 seconds into minutes and seconds:
  - 72 seconds = 1 minute 12 seconds.
  Step 3: Add to the starting time 10:00:00 AM:
  - 10:00:00 AM + 1 min 12 sec = 10:01:12 AM.
- **⚡ Exam Shortcut:** LCM(6, 8, 12, 18): ignore 6 (divides 12) and check 8 × 9 = 72 sec = 1 min 12 sec. Add to 10:00 AM → 10:01:12 AM.
- **✅ Answer:** **10:01:12 AM**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** Six bells commence tolling together and toll at intervals of 2, 4, 6, 8, 10, and 12 seconds respectively. In 30 minutes, how many times do they toll together (including the initial toll)?

- **Basic Method:** Step 1: Find LCM(2, 4, 6, 8, 10, 12):
  - 2 = 2, 4 = 2², 6 = 2 × 3, 8 = 2³, 10 = 2 × 5, 12 = 2² × 3
  - LCM = 2³ × 3 × 5 = 8 × 3 × 5 = 120 seconds.
  Step 2: Convert 120 seconds to minutes:
  - 120 seconds = 120 ÷ 60 = 2 minutes.
  Step 3: Count how many times they toll together in 30 minutes (including t = 0):
  - Number of 2-minute intervals = 30 ÷ 2 = 15.
  - Add 1 for the initial toll at t = 0:
  Total count = 15 + 1 = 16 times.
- **⚡ Exam Shortcut:** LCM(2, 4, 6, 8, 10, 12) = 120 sec = 2 min (just take 8 × 3 × 5). In 30 minutes: 30 / 2 + 1 = 16 times. Always remember "+ 1" for the start!
- **✅ Answer:** **16 times**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Three traffic lights at three different crossings change after every 48 seconds, 72 seconds, and 108 seconds respectively. If they all change simultaneously at 8:20:00 AM, how many times will they change simultaneously again before 9:00:00 AM?

- **Basic Method:** Step 1: Find LCM(48, 72, 108):
  - 48 = 2⁴ × 3
  - 72 = 2³ × 3²
  - 108 = 2² × 3³
  - LCM = 2⁴ × 3³ = 16 × 27 = 432 seconds (= 7 min 12 sec).
  Step 2: Find the total duration from 8:20:00 AM to 9:00:00 AM:
  - Duration = 40 minutes = 40 × 60 = 2400 seconds.
  Step 3: Divide total duration by LCM:
  - 2400 ÷ 432: 432 × 5 = 2160 seconds; 432 × 6 = 2592 seconds (> 2400).
  - Quotient = 5 (remainder 240 seconds).
  - (Specifically, they change together at 8:27:12, 8:34:24, 8:41:36, 8:48:48, and 8:56:00 AM.)
  Step 4: Check wording — "how many times will they change simultaneously AGAIN before 9:00:00 AM?":
  - "Again" excludes the initial 8:20:00 AM change, so do NOT add + 1.
  - Total count = 5 times.
- **⚡ Exam Shortcut:** LCM(48, 72, 108) = 16 × 27 = 432 sec. Duration = 40 min = 2400 sec. Compute ⌊2400 / 432⌋ = 5 (since 432 × 5 = 2160 ≤ 2400 < 2592). Because the question asks "again", DO NOT add 1 → 5 times!
- **✅ Answer:** **5 times**

---

## Concept 17: Runners on a Circular Track Meeting Together at Starting Point (LCM of Lap Times)

### 📖 Theory & Core Formulas

### Core Concept

Suppose `n` runners start simultaneously from the **same starting point** on a circular track. Each runner `i` returns to the starting point at exact multiples of their own lap time `tᵢ`. Therefore, **all** runners arrive at the starting point together at common multiples of `t₁, t₂, t₃, ...`.

> **Formula 1 (When Lap Times `t₁, t₂, t₃` Are Given):**
> `Time of First Meeting at Starting Point (T_start) = LCM(t₁, t₂, t₃, ...)`

> **Formula 2 (When Track Length `D` and Speeds `v₁, v₂, v₃` Are Given):**
> `T_start = LCM(D/v₁, D/v₂, D/v₃) = D / HCF(v₁, v₂, v₃)`
> *(Ensure `D` and speeds are in consistent units, e.g., `m` and `m/s`, or `km` and `km/h`.)*

> **Formula 3 (Rounds Completed by Runner `i` at First Meeting):**
> `Number of Rounds = T_start / tᵢ = (vᵢ × T_start) / D`

---

### Crucial Distinction: "At Starting Point" vs "Anywhere on Track"

| Question Type | Formula (for 2 runners A & B) | Does Direction Matter? |
| :--- | :--- | :--- |
| **First meeting AT STARTING POINT** | `LCM(t_A, t_B)` = `D / HCF(v_A, v_B)` | **NO!** Works identically for same or opposite directions. |
| **First meeting ANYWHERE on track** | Same dir: `D / |v_A − v_B|` <br> Opposite dir: `D / (v_A + v_B)` | **YES!** Depends on relative speed. |

*(Why doesn't direction matter at the starting point? Whether Runner C runs clockwise or anti-clockwise, C crosses the starting line at `t = t_C, 2t_C, 3t_C, ...`!)*

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **`D / HCF(speeds)` Direct Formula:**
   When track length `D` and speeds `v₁, v₂, v₃` are given (in matching units), **do not waste time** calculating individual lap times `D/v₁`, `D/v₂`, `D/v₃`! Directly compute `D / HCF(v₁, v₂, v₃)`.

2. **Fraction-Free Decimal HCF Trick:**
   If speeds have decimals like `13.5` or `2.5`, multiply all speeds by `2` (or `10`) to make them integers, take `HCF`, then divide back by `2` (or `10`).

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Adding/subtracting speeds for opposite/same direction** | Confusing *"meet ANYWHERE on the track"* with *"meet AT THE STARTING POINT"*. | For **starting point**, direction NEVER matters! Each runner returns to start every `tᵢ` seconds regardless of clockwise or anti-clockwise motion. |
| **Unit Mismatch (`km` vs `m`, `km/h` vs `m/s`)** | Dividing `D` in metres by `v` in `km/h`. | Multiply `km/h` by `(5/18)` to get `m/s`, OR keep `D` in `km` and `v` in `km/h` and multiply final hours by `60` for minutes. |
| **"Second time" / "`k`-th time"** | Stopping at the 1st meeting time `T_start`. | Multiply `T_start` by `k` (or check if the start `t = 0` was counted!). |
| **Rounds completed question** | Taking `LCM / total_time` upside down. | Rounds by Runner `i` = `T_start / tᵢ` (must be an integer!). |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Three runners A, B, and C start running simultaneously from the same point on a circular track in the same direction. They take 12 minutes, 15 minutes, and 18 minutes respectively to complete one round. After how much time will they all meet again at the starting point?

- **Basic Method:** Step 1: List the individual lap times of A, B, and C:
  - t_A = 12 minutes
  - t_B = 15 minutes
  - t_C = 18 minutes
  Step 2: Time to meet again at the starting point = LCM(t_A, t_B, t_C):
  - 12 = 2² × 3
  - 15 = 3 × 5
  - 18 = 2 × 3²
  - LCM = 2² × 3² × 5 = 4 × 9 × 5 = 180 minutes.
  Step 3: Convert to hours: 180 ÷ 60 = 3 hours.
- **⚡ Exam Shortcut:** Notice 12 and 18 give LCM = 36. Now take LCM(36, 15): 36 × 5 = 180 minutes (= 3 hours). (Since 15 = 3 × 5 and 3 already divides 36, just multiply 36 × 5.)
- **✅ Answer:** **180 minutes (or 3 hours)**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** A, B, and C run around a circular track of length 1200 m starting from the same point simultaneously. A and B run clockwise at 4 m/s and 6 m/s respectively, while C runs anti-clockwise at 8 m/s. After how many minutes will they all meet at the starting point for the first time, and how many rounds will B have completed by then?

- **Basic Method:** Step 1: Compute each runner's lap time around the 1200 m track:
  - t_A = 1200 / 4 = 300 seconds
  - t_B = 1200 / 6 = 200 seconds
  - t_C = 1200 / 8 = 150 seconds
  Step 2: Since we want the first meeting AT THE STARTING POINT, direction (clockwise vs anti-clockwise) does not affect when each runner returns to the start:
  - T_start = LCM(300, 200, 150) = 600 seconds.
  Step 3: Convert to minutes:
  - 600 ÷ 60 = 10 minutes.
  Step 4: Find rounds completed by B:
  - Rounds by B = T_start / t_B = 600 / 200 = 3 rounds.
- **⚡ Exam Shortcut:** Use T_start = D / HCF(v₁, v₂, v₃) directly! HCF(4, 6, 8) = 2 m/s. So T_start = 1200 / 2 = 600 seconds = 10 minutes. Ignore clockwise/anti-clockwise completely for starting-point meetings! Distance covered by B = 6 × 600 = 3600 m ⇒ 3600 / 1200 = 3 rounds.
- **✅ Answer:** **10 minutes; 3 rounds**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Two cyclists start together from the same point on a 6 km circular track at speeds of 18 km/h and 27 km/h in opposite directions, while a third cyclist starts from the same point at 13.5 km/h in the same direction as the first. After how many minutes will all three meet at the starting point for the second time (excluding the start)?

- **Basic Method:** Step 1: Find each cyclist's lap time in hours (D = 6 km):
  - t₁ = 6 / 18 = 1/3 hour
  - t₂ = 6 / 27 = 2/9 hour
  - t₃ = 6 / 13.5 = 12 / 27 = 4/9 hour
  Step 2: Find the time of the FIRST meeting at the starting point using LCM of fractions:
  - T₁ = LCM(1/3, 2/9, 4/9) = LCM(1, 2, 4) / HCF(3, 9, 9) = 4 / 3 hours.
  - Convert to minutes: (4 / 3) × 60 = 80 minutes.
  Step 3: Find the time for the SECOND meeting at the starting point (excluding the start):
  - T₂ = 2 × T₁ = 2 × 80 = 160 minutes (= 2 hours 40 minutes).
  Verification: In 160 min (8/3 hr), cyclist 1 completes (8/3)/(1/3) = 8 rounds, cyclist 2 completes (8/3)/(2/9) = 12 rounds, and cyclist 3 completes (8/3)/(4/9) = 6 rounds. Notice HCF(8, 12, 6) = 2, confirming this is their 2nd simultaneous meeting at the starting point!
- **⚡ Exam Shortcut:** Use D / HCF(speeds)! To handle the decimal 13.5, double all speeds: (36, 54, 27) → HCF(36, 54, 27) = 9, so HCF(18, 27, 13.5) = 9 / 2 = 4.5 km/h. First meeting = 6 / 4.5 = 4/3 hr = 80 min. Second meeting = 2 × 80 = 160 minutes!
- **✅ Answer:** **160 minutes (or 2 hours 40 minutes)**

---

## Concept 18: Real-Life HCF Applications (Least Number of Square Tiles, Maximum Equal Length Cuts, Fruit Packing)

### 📖 Theory & Core Formulas

### Core Concept

Whenever a real-world problem asks you to **tile a floor, cut rods/ribbons, or pack different items** into **identical units** of the **largest possible size** (so that the *number* of tiles/pieces/containers is **minimum**, with zero wastage and no mixing):

> **Fundamental Principle:**
> Minimize Count ⇔ Maximize Unit Size ⇔ **Take HCF** of all quantities!

---

### Three Major SSC Application Types

#### 1. Least Number of Square Tiles to Pave a Rectangular Floor (`L × B`)
First convert `L` and `B` into the same smallest unit (e.g., `cm`).
- Side of the largest square tile: `s = HCF(L, B)`
> **Formula:**
> `Least Number of Square Tiles = (L × B) / s² = (L / s) × (B / s)`

*(3D Extension — Least identical cubes to fill a cuboid `L × B × H`: `s = HCF(L, B, H)`, Count `= (L / s) × (B / s) × (H / s)`.)*

---

#### 2. Maximum Equal-Length Cuts (Rods / Planks / Ribbons)
Given lengths `l₁, l₂, l₃, ...` (in the same unit):
- Maximum possible equal length of each piece: `s = HCF(l₁, l₂, l₃, ...)`
- **Minimum number of pieces:** `(l₁ / s) + (l₂ / s) + (l₃ / s) = (l₁ + l₂ + l₃) / s`
- **Minimum number of cuts:** Remember that splitting 1 rod into `k` pieces takes **`(k − 1)` cuts**!
  > **Formula:** `Total Cuts = (Total Pieces) − (Number of Rods)`

---

#### 3. Minimum Identical Boxes / Containers (Fruit, Book, or Liquid Packing — No Mixing)
Given quantities `q₁, q₂, q₃` of distinct items (each box holds only one variety):
- Maximum equal capacity/count per box: `s = HCF(q₁, q₂, q₃)`
> **Formula:**
> `Minimum Total Boxes = (q₁ / s) + (q₂ / s) + (q₃ / s) = (q₁ + q₂ + q₃) / s`

### ⚡ Exam Shortcut & Common Traps

### ⚡ 10-Second Exam Shortcuts

1. **Always Use Reduced Ratios (`L/s` and `B/s`), Never `(L × B) / s²`:**
   Finding `37 × 22 = 814` takes 3 seconds; multiplying `1517 × 902 = 1,368,334` and dividing by `41² = 1681` takes 45 seconds!

2. **Euclidean Subtraction for Big 4-Digit Room Sizes:**
   When `L` and `B` have ugly prime factors (like `41` or `37` in `1517` and `902`), do NOT try prime factorization! Repeatedly subtract the smaller from the larger (`1517 − 902 = 615`, `902 − 615 = 287`, `615 − 574 = 41`) to uncover `HCF` in seconds.

3. **Pieces vs Cuts Shortcut Formula:**
   `Total Cuts = Total Pieces − Number of Planks` (saves computing `− 1` separately for every rod!).

---

### ⚠️ Common Student Traps & SSC Twists

| Trap / SSC Twist | Why It Happens | How to Avoid It |
| :--- | :--- | :--- |
| **Dividing Area by `s` instead of `s²`** | Writing `(L × B) / HCF(L, B)` for square tiles. | A tile is a **2D square** of area `s × s`, so divide by `s²`, or multiply `(L / s) × (B / s)`. |
| **Counting Pieces instead of Cuts** | Multiplying `12 pieces × ₹15 = ₹180` instead of `9 cuts × ₹15 = ₹135`. | To cut a plank into `k` pieces requires only **`k − 1` cuts**! |
| **Decimal / Mixed-Unit Mistakes** | Taking `HCF(15.17, 9.02)` or `HCF(4.2, 5.6)` directly without converting. | Convert all measurements to the smallest integer unit (`cm`, `mm`, or `ml`) first. |
| **Confusing "Least Tiles" with "Least Size"** | Seeing the word `"least"` and taking LCM! | To get the **least number** of tiles/boxes, each tile/box must have the **maximum** size ⇒ **HCF**. |

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy · Tier-I Direct)*

> **Question:** Find the least number of square tiles required to pave the ceiling of a room 15 m 17 cm long and 9 m 2 cm broad.

- **Basic Method:** Step 1: Convert both room dimensions into centimetres:
  - Length L = 15 m 17 cm = 1517 cm
  - Breadth B = 9 m 2 cm = 902 cm
  Step 2: Find the side s of the largest possible square tile = HCF(1517, 902) using Euclidean algorithm:
  - 1517 ÷ 902 = 1 (remainder 615)
  - 902 ÷ 615 = 1 (remainder 287)
  - 615 ÷ 287 = 2 (remainder 41, since 287 × 2 = 574)
  - 287 ÷ 41 = 7 (remainder 0)
  - Thus, s = HCF(1517, 902) = 41 cm.
  Step 3: Compute the least number of square tiles:
  - Tiles along length = 1517 / 41 = 37
  - Tiles along breadth = 902 / 41 = 22
  - Total tiles = 37 × 22 = 814.
- **⚡ Exam Shortcut:** Convert to cm: 1517 and 902. Subtract: 1517 − 902 = 615; 902 − 615 = 287; 615 − 2(287) = 41! So tile side = 41 cm. Ratios: 1517/41 = 37 and 902/41 = 22. Multiply 37 × 22 = 814 (unit digit 7 × 2 = 4!).
- **✅ Answer:** **814 tiles**

#### 🔹 Example 2 *(Moderate · SSC CHSL-CGL Standard)*

> **Question:** A fruit seller has 336 apples, 504 oranges, and 728 mangoes. He wants to pack them into boxes such that each box contains the same number of fruits and only one variety of fruit. What is the minimum number of boxes required?

- **Basic Method:** Step 1: To minimize the number of identical boxes without mixing varieties, maximize the number of fruits per box:
  - Fruits per box s = HCF(336, 504, 728).
  Step 2: Find HCF(336, 504, 728):
  - 504 − 336 = 168
  - 728 − 504 = 224
  - HCF(168, 224) = 56 (since 168 = 56 × 3 and 224 = 56 × 4).
  - Verify: 336 = 56 × 6, 504 = 56 × 9, 728 = 56 × 13 (and HCF(6, 9, 13) = 1).
  - Thus s = 56 fruits per box.
  Step 3: Count boxes for each variety and add:
  - Apple boxes = 336 / 56 = 6
  - Orange boxes = 504 / 56 = 9
  - Mango boxes = 728 / 56 = 13
  - Minimum total boxes = 6 + 9 + 13 = 28.
- **⚡ Exam Shortcut:** Take differences: 504 − 336 = 168 and 728 − 504 = 224. Their difference is 224 − 168 = 56! Check 56: divides 168 (×3) and 224 (×4), and 336 = 56×6. So total boxes = (336 + 504 + 728) / 56 = 1568 / 56 = 28 boxes.
- **✅ Answer:** **28 boxes**

#### 🔹 Example 3 *(Tricky · SSC Variation / Tier-II)*

> **Question:** Three wooden planks of lengths 4.2 m, 5.6 m, and 7.0 m are to be cut into equal pieces of the maximum possible length without any wastage. If each cut costs ₹15, what is the minimum total cost of cutting all three planks?

- **Basic Method:** Step 1: Convert lengths to centimetres (to eliminate decimals):
  - 4.2 m = 420 cm
  - 5.6 m = 560 cm
  - 7.0 m = 700 cm
  Step 2: Find the maximum equal length of each piece = HCF(420, 560, 700):
  - 420 = 140 × 3
  - 560 = 140 × 4
  - 700 = 140 × 5
  - Since HCF(3, 4, 5) = 1, maximum piece length s = 140 cm (= 1.4 m).
  Step 3: Calculate the number of pieces and cuts for each plank:
  - Plank 1 (420 cm): 420 / 140 = 3 pieces ⇒ 3 − 1 = 2 cuts
  - Plank 2 (560 cm): 560 / 140 = 4 pieces ⇒ 4 − 1 = 3 cuts
  - Plank 3 (700 cm): 700 / 140 = 5 pieces ⇒ 5 − 1 = 4 cuts
  Step 4: Find total minimum cuts and total cost:
  - Total cuts = 2 + 3 + 4 = 9 cuts.
  - Total cost = 9 × ₹15 = ₹135.
- **⚡ Exam Shortcut:** Scale by 10 to get 42, 56, 70 (in dm). Instantly HCF = 14 (since 14 × 3, 14 × 4, 14 × 5). Total pieces = 3 + 4 + 5 = 12. Total cuts = (Total pieces − Number of planks) = 12 − 3 = 9 cuts. Cost = 9 × ₹15 = ₹135!
- **✅ Answer:** **₹135**

---

## 🎯 Chapter Master Cheat Sheet & Key Takeaways

- **Prime-Power & Difference Rules**: HCF = product of *common* primes to *lowest* powers; LCM = product of *all* primes to *highest* powers. For speed, HCF always divides the smallest gap |a - b| between numbers.
- **Reverse Long Division**: Given top-to-bottom quotients q₁, ..., qₙ and last divisor d, run N_new = N_curr × q + N_prev from right to left starting from 0, 1, then multiply the final ratio (x, y) by d.
- **Fractions & Decimals**: Always **simplify fractions to lowest terms** first; then HCF = (HCF(N))/(LCM(D)) and LCM = (LCM(N))/(HCF(D)). For decimals, equalize decimal places by multiplying by 10ᵏ, solve integers, and divide back by 10ᵏ.
- **Exponentials**: For negative exponents (a > 1), the larger negative magnitude gives HCF and the smaller gives LCM. Always remember HCF(aᵐ - 1, aⁿ - 1) = a^(HCF(m,n)) - 1, while +1 gives a^g + 1 only when both m/g and n/g are odd.
- **2-Number vs 3-Number Product Rule**: LCM × HCF = A × B holds **strictly for 2 numbers**—never for 3 numbers unless pairwise co-prime.
- **Counting Co-Prime Pairs**: Given Sum S and HCF H, set k = S/H; unordered pairs = (φ(k))/2 (k > 2). Given Product P or LCM L with HCF H, set M = P/(H²) or M = L/H; unordered pairs = 2ʳ⁻¹ where r is the count of distinct prime factors of M.
- **Ratios & Perfect Powers**: For 3 numbers in reduced ratio a:b:c, LCM = HCF × LCM(a, b, c) (not a b c). To find the smallest square or cube divisible by a, b, c, prime-factorize LCM(a, b, c) and supply only the minimal prime powers needed to make every exponent a multiple of 2 (square) or 3 (cube).

- **Same Remainder `r` (Concept 10):** Least number `N = LCM(a, b, c) + r` (general form `k × L + r`). Always subtract `r` when testing options.
- **Constant Difference `d = a − r₁ = b − r₂ = c − r₃` (Concept 11):** Least number `N = LCM(a, b, c) − d` (general form `k × L − d`). Add `d` when testing options.
- **Remainder `r` with `a, b, c` AND Divisible by `k` (Concept 12):** Form `N = L × m + r` (or `L × m − d`), reduce `L` modulo `k` to `L₀`, and solve `L₀ × m + r ≡ 0 (mod k)` for the smallest integer `m ≥ 1`.
- **Largest & Smallest `n`-Digit Numbers (Concept 13):** For exact divisibility: `Largest = Max_n − (Max_n mod L)` and `Smallest = Min_n + (L − R)` (or `Min_n` if `R = 0`). With remainder `r`, adjust boundaries `(Max_n − r)` and `(Min_n − r)` first to avoid overflow or missed smaller candidates!
- **Greatest Divisor Leaving Same Remainder (Concept 14):** If `r` is **known**, `D = HCF(a − r, b − r, c − r)`. If `r` is **unknown**, use the Difference Method: `D = HCF(b − a, c − b)` (where `a < b < c`), then divide `a` by `D` to recover `r`.
- **Greatest Divisor Leaving Different Remainders `r₁, r₂, r₃` (Concept 15):** `D = HCF(a − r₁, b − r₂, c − r₃)`, strictly satisfying `D > max(r₁, r₂, r₃)`.
- **Bells, Traffic Lights & Clocks (Concept 16):** Simultaneous interval `L = LCM(T₁, T₂, ...)` in uniform units. Count in `T_total` is `⌊T_total / L⌋ + 1` (including `t = 0`), or `⌊T_total / L⌋` when asked *"again"*.
- **Circular Track — Meeting at Starting Point (Concept 17):** `T_start = LCM(t₁, t₂, ...) = D / HCF(v₁, v₂, ...)`. Direction (same vs opposite) does NOT affect meetings at the starting point.
- **Real-Life HCF Applications (Concept 18):** Least square tiles `= (L / s) × (B / s)` where `s = HCF(L, B)`; minimum packing boxes `= (q₁ + q₂ + q₃) / HCF`; total cuts `= (total pieces − number of rods)`.

---
*📌 Next step: Practice 65–70 chapter MCQs on **LCM & HCF (Highest Common Factor & Least Common Multiple)** inside [questionbank.md](./questionbank.md) and revise [shortcut.md](./shortcut.md)!*