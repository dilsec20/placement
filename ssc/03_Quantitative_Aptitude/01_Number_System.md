# 📘 Chapter 01: Number System & Simplification — Complete Concept Book for SSC CHSL / CGL

> **SSC Exam Weightage:** 2–4 direct questions + foundational across Arithmetic & Algebra  
> **Coverage:** **22 Exhaustive SSC Concepts** · **66 Fully Solved Examples** *(Basic Method + 10-Second Exam Shortcut for every question)*  
> **Format:** Clean GitHub-friendly Unicode math — zero broken LaTeX, ready for desktop & mobile revision.

---

## 📑 Concept Index

| # | Topic |
| :---: | :--- |
| **01** | [Concept 1: Classification of Numbers](#concept-1-classification-of-numbers) |
| **02** | [Concept 2: Place Value, Face Value & Repeating Decimals](#concept-2-place-value-face-value--repeating-decimals) |
| **03** | [Concept 3: Basic Divisibility Rules](#concept-3-basic-divisibility-rules) |
| **04** | [Concept 4: Composite & Advanced Divisibility Rules](#concept-4-composite--advanced-divisibility-rules) |
| **05** | [Concept 5: Unit Digit & Cyclicity Rules](#concept-5-unit-digit--cyclicity-rules) |
| **06** | [Concept 6: Last Two Digits of Large Powers](#concept-6-last-two-digits-of-large-powers) |
| **07** | [Concept 7: Number of Factors & Special Factor Counts](#concept-7-number-of-factors--special-factor-counts) |
| **08** | [Concept 8: Sum, Product & Reciprocal Sum of Factors](#concept-8-sum-product--reciprocal-sum-of-factors) |
| **09** | [Concept 9: Trailing Zeros & Highest Power in n!](#concept-9-trailing-zeros--highest-power-in-n) |
| **10** | [Concept 10: Remainder Theorem Basics & Negative Remainder Method](#concept-10-remainder-theorem-basics--negative-remainder-method) |
| **11** | [Concept 11: Remainders of Powers, Binomial Trick & Euler's Totient](#concept-11-remainders-of-powers-binomial-trick--eulers-totient) |
| **12** | [Concept 12: Successive Division & Divisor-Quotient-Remainder Chain Problems](#concept-12-successive-division--divisor-quotient-remainder-chain-problems) |
| **13** | [Concept 13: Two-Digit & Three-Digit Number Formation / Digit Reversal Word Problems](#concept-13-two-digit--three-digit-number-formation--digit-reversal-word-problems) |
| **14** | [Concept 14: Arithmetic Progression (AP — nth term, Sum, Middle Term, Inserting AMs, Word Problems)](#concept-14-arithmetic-progression-ap--nth-term-sum-middle-term-inserting-ams-word-problems) |
| **15** | [Concept 15: Geometric Progression (GP — nth term, Finite & Infinite GP Sum, Repeating Patterns)](#concept-15-geometric-progression-gp--nth-term-finite--infinite-gp-sum-repeating-patterns) |
| **16** | [Concept 16: Special Series Sums (Sum of n, n², n³, Odd/Even Sums & Telescoping Fraction Series)](#concept-16-special-series-sums-sum-of-n-n-n-oddeven-sums--telescoping-fraction-series) |
| **17** | [Concept 17: Surds & Indices Laws and Comparing Surds/Powers (Largest/Smallest)](#concept-17-surds--indices-laws-and-comparing-surdspowers-largestsmallest) |
| **18** | [Concept 18: Rationalization & Nested/Double Square Roots (√(a ± 2√b))](#concept-18-rationalization--nesteddouble-square-roots-a--2b) |
| **19** | [Concept 19: BODMAS, Vinculum (Bar Bracket) & Continued Fraction Ladders](#concept-19-bodmas-vinculum-bar-bracket--continued-fraction-ladders) |
| **20** | [Concept 20: Squares, Square Roots, Cubes, Cube Roots & Nearest Perfect Square/Cube Adjustments](#concept-20-squares-square-roots-cubes-cube-roots--nearest-perfect-squarecube-adjustments) |
| **21** | [Concept 21: Number of Digits Used in Book Page Numbering & Base Conversions (Binary <-> Decimal)](#concept-21-number-of-digits-used-in-book-page-numbering--base-conversions-binary---decimal) |
| **22** | [Concept 22: Classic SSC Number Puzzles (Handshakes, Matches, Heads & Legs, Monkey-Pole, Fractions Word Problems)](#concept-22-classic-ssc-number-puzzles-handshakes-matches-heads--legs-monkey-pole-fractions-word-problems) |

---

## Concept 1: Classification of Numbers

### 📖 Theory & Core Formulas

Every number in Quantitative Aptitude belongs to a strict hierarchy under **Real Numbers (R)**:

1. **Natural Numbers (N):** Counting numbers starting from 1: {1, 2, 3, 4, ...}. Smallest natural number = 1.
2. **Whole Numbers (W):** Natural numbers including 0: {0, 1, 2, 3, ...}. Every natural number is a whole number, but 0 ∉ N.
3. **Integers (Z):** All whole numbers and their negatives: {..., -3, -2, -1, 0, 1, 2, 3, ...}.
   - 0 is an **even** integer (since 0 = 2 × 0), neither positive nor negative.
   - **Even** integers: 2k; **Odd** integers: 2k ± 1.
4. **Rational Numbers (Q):** Numbers expressible as p/q where p, q ∈ Z and q ≠ 0 (with HCF(p,q) = 1). Their decimal expansions are either **terminating** (e.g. 3/8 = 0.375) or **non-terminating repeating** (e.g. 1/3 = 0.3̄).
5. **Irrational Numbers (Q'):** Real numbers that cannot be written as p/q (p, q ∈ Z). Their decimal expansions are **non-terminating and non-repeating** (e.g. √2, √3, π, e).
   - *Key property:* Rational ± Irrational = Irrational; Non-zero Rational × Irrational = Irrational.

**Prime & Composite Classification (for Natural Numbers > 1):**
- **Prime Number:** A natural number > 1 with **exactly two distinct positive factors**: 1 and itself.
  - 2 is the **smallest** and the **only even prime** number.
  - 1 is **neither prime nor composite** (it has only 1 factor).
  - Every prime > 3 is of the form 6k ± 1 (necessary, not sufficient).
  - **Primality Test for n:** Check divisibility by all primes p ≤ √n. If none divides n, then n is prime.
  - **Standard SSC Prime Counts:** 1–25: 9 | 1–50: 15 | 51–100: 10 | 1–100: 25 | 1–200: 46 | 1–1000: 168.
- **Composite Number:** A natural number > 1 having **more than two** positive factors.
  - Smallest composite = 4; smallest odd composite = 9.
- **Co-Prime (Relatively Prime) Numbers:** Two numbers a and b such that HCF(a, b) = 1. They do **not** need to be prime individually (e.g. 8 and 9, or 14 and 15). Any two consecutive integers are always co-prime.
- **Twin Primes:** A pair of prime numbers whose difference is 2. Below 100, there are **8 pairs**: (3,5), (5,7), (11,13), (17,19), (29,31), (41,43), (59,61), (71,73).
- **Perfect Numbers:** A positive integer equal to the sum of its **proper divisors** (all factors except the number itself); equivalently, sum of all factors = 2N.
  - First four perfect numbers: 6 (1+2+3=6), 28 (1+2+4+7+14=28), 496, 8128. (Generated by 2^(p-1)(2^p - 1) when 2^p - 1 is prime.)

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Prime Parity Trigger:** Whenever an SSC question states that the sum or difference of two primes is **odd** (or sum of three primes is **even**), one of those primes MUST be 2.
  - **Memorize Prime Counts:** 1–50 → 15, 51–100 → 10, 1–100 → 25, 1–200 → 46, 1–1000 → 168. Twin primes below 100 → 8 pairs.
  - **6k ± 1 Screen:** To count primes in a range quickly, write only multiples of 6 ± 1 and strike off numbers ending in 5 or divisible by 7, 11, ...
- **Common Student Traps:**
  - Treating 1 as a prime number (1 is **neither** prime nor composite).
  - Confusing **smallest composite** (4) with **smallest odd composite** (9).
  - Assuming **co-prime** numbers must themselves be prime — (8, 15) are co-prime even though both are composite.
  - Thinking 22/7 is irrational — 22/7 is **rational**, whereas π is **irrational**.
  - Thinking 6k ± 1 guarantees primality — 25 = 6(4)+1 and 35 = 6(6)-1 are composite!

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the sum of the smallest prime number, the smallest odd composite number, and the smallest perfect number.

- **Basic Method:** 1. Identify each required number by definition:
   - Smallest prime number: 1 is neither prime nor composite. 2 has exactly two factors (1 and 2), so the smallest prime number =
  2. - Smallest odd composite number: Checking odd numbers greater than 1: 3 (prime), 5 (prime), 7 (prime), 9 = 3 × 3 (has factors 1, 3, 9). So the smallest odd composite number =
  9. - Smallest perfect number: Checking proper divisors: for 6, proper divisors are 1, 2, 3 and 1 + 2 + 3 =
  6. So the smallest perfect number =
  6. 2. Add the three values: 2 + 9 + 6 = 17.
- **⚡ Exam Shortcut:** Recall the three anchor values directly from memory: smallest prime = 2, smallest odd composite = 9 (not 1, not 4 which is even), smallest perfect number = 6. Add mentally: 2 + 9 + 6 = 17 in under 5 seconds.
- **✅ Answer:** **17**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Let a be the number of prime numbers between 50 and 100, b be the number of twin prime pairs below 100, and c be the smallest composite number that is co-prime to 30. Find the value of a + b + c.

- **Basic Method:** 1. Find a (primes between 50 and 100):
   List candidates of form 6k ± 1 between 50 and 100 and eliminate multiples of 5, 7:
   53, 59, 61, 67, 71, 73, 79, 83, 89,
  97. Count = 10, so a =
  10. 2. Find b (twin prime pairs below 100):
   (3, 5), (5, 7), (11, 13), (17, 19), (29, 31), (41, 43), (59, 61), (71, 73).
   Count = 8, so b =
  8. 3. Find c (smallest composite number co-prime to 30):
   Factorize 30 = 2 × 3 ×
  5. Any number co-prime to 30 cannot have 2, 3, or 5 as a factor.
   Therefore, its prime factors must be at least
  7. Since c must be composite (at least two prime factors, not necessarily distinct), the smallest possible value is 7 × 7 =
  49. Verify: HCF(49, 30) = 1, and 49 is composite. Thus c =
  49. 4. Compute a + b + c = 10 + 8 + 49 = 67.
- **⚡ Exam Shortcut:** Use standard SSC memorized counts: primes from 51–100 = 10; twin prime pairs below 100 = 8. For a number co-prime to 30 = 2 × 3 × 5, pick the next prime (7) and square it to get the smallest composite: c = 7² = 49. Sum = 10 + 8 + 49 = 67.
- **✅ Answer:** **67**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If p, q, r are three distinct prime numbers such that p + q + r = 68 and p - q = 17, find the value of p × q × r.

- **Basic Method:** 1. Analyze parity of p - q = 17:
   Since 17 is odd, one of p and q must be even and the other must be odd.
  2. The only even prime number is
  2. Since p - q = 17 > 0, p > q, which forces q =
  2. 3. Substitute q = 2 into p - q = 17:
   p = 17 + 2 = 19 (which is prime).
  4. Substitute p = 19 and q = 2 into p + q + r = 68:
   19 + 2 + r = 68 ⇒ r = 68 - 21 =
  47. Check: 47 is prime, and 2, 19, 47 are distinct.
  5. Product p × q × r = 19 × 2 × 47 = 38 × 47 = 38 × (50 - 3) = 1900 - 114 = 1786.
- **⚡ Exam Shortcut:** Odd difference of two primes (p - q = 17) immediately locks the smaller prime to 2! So q = 2 ⇒ p = 19 ⇒ r = 68 - 21 = 47. Multiply 38 × 47 = 1786 (last digit 8 × 7 → 6 helps eliminate wrong MCQ options instantly).
- **✅ Answer:** **1786**

---

## Concept 2: Place Value, Face Value & Repeating Decimals

### 📖 Theory & Core Formulas

**1. Place Value vs. Face Value:**
- **Face Value** of a digit in a numeral is the value of the digit itself, regardless of its position (e.g. face value of 6 in 4682 is 6).
- **Place Value (Local Value)** of a digit is (Face Value) × (Positional Weight).
  - For 4682.35: Place value of 6 is 6 × 10² = 600; place value of 5 is 5 × 10⁻² = 5/100 = 0.05.

**2. Terminating vs. Non-Terminating Repeating Decimals:**
- Let p/q be a rational number in **simplest (lowest) form** (HCF(p,q) = 1):
  - If q = 2ᵐ × 5ⁿ (m, n ≥ 0), p/q produces a **terminating decimal** with max(m, n) decimal places.
  - If q has any prime factor other than 2 or 5, p/q produces a **non-terminating repeating (recurring) decimal**.

**3. Conversion of Recurring Decimals to p/q Form:**
- **Case A — Pure Recurring Decimal** (all digits after decimal repeat):
  
> **0.bar(a₁ a₂ ... aₖ) = (a₁ a₂ ... aₖ)/(99\dots9 (k nines))**

  *Why it works:* Let x = 0.āb̄. Then 100x = ab.āb̄. Subtracting gives 99x = ab ⇒ x = ab/99.
- **Case B — Mixed Recurring Decimal** (m non-repeating digits, then k repeating digits):
  
> **0.b₁... bₘbar(a₁... aₖ) = ((All digits after decimal) - (Non-repeating digits))/(99\dots9 (k nines)00\dots0 (m zeros))**

  *Example:* 0.12̄7̄ = (127 - 1)/990 = 126/990 = 7/55.
- **Case C — Integer Part Present:**
  Split integer part and decimal part: I.b₁... bₘbar(a₁... aₖ) = I + 0.b₁... bₘbar(a₁... aₖ).
  *(Note: If a bar appears **over the integer digit** before the decimal, like 3̄.45, it represents -3 + 0.45 = -2.55.)*

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **9s & 0s Rule:** Count digits under the bar (k) → write k nines; count digits between decimal point and bar (m) → append m zeros. Numerator = (entire decimal number) - (non-bar part).
  - **Symmetry Identities (Huge Time-Saver):**
    - 0.āb̄ + 0.b̄ā = (11(a+b))/99 = (a+b)/9
    - 0.ab̄ + 0.bā = (10(a+b))/90 = (a+b)/9
  - **Direct Column Addition:** When adding/subtracting recurring decimals, instead of converting to big fractions, just write 4–5 decimal places and carry/borrow cleanly.
- **Common Student Traps:**
- Including digits **before** the decimal point in the 99\dots00 denominator! For 2.34̄5̄, handle the integer part separately: 2 + 0.34̄5̄ = 2 + (345-3)/990, OR keep only decimal-place counts for the denominator ((2345 - 23)/990). Never put a 0 in the denominator for digits left of the decimal point.
  - Confusing **bar after decimal** (0.3̄5̄ = +0.3535...) with **bar before decimal** (2̄.35 = -2 + 0.35 = -1.65, NOT -2.35).
  - Forgetting to check whether q simplifies to 2ᵐ · 5ⁿ before declaring a fraction non-terminating (e.g., 21/150 = 7/50 terminates because the factor 3 cancels out!).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the difference between the place value and the face value of the digit 7 in the number 547823.

- **Basic Method:** 1. In 547823, the digit 7 occupies the thousands position (10³).
  2. Place Value of 7 = 7 × 1000 =
  7000. 3. Face Value of 7 =
  7. 4. Required difference = 7000 - 7 = 6993.
- **⚡ Exam Shortcut:** Place value is 7000, subtract 7 directly: 7000 - 7 = 6993 (or remember 7 × 999 = 6993). Takes 2 seconds.
- **✅ Answer:** **6993**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Express 0.23̄6̄ + 0.32̄1̄ as a simplified fraction p/q.

- **Basic Method:** 1. Convert each mixed recurring decimal using (All digits - Non-repeating digits)/(99\dots9 00\dots0):
   - 0.23̄6̄ = (236 - 2)/990 = 234/990.
   - 0.32̄1̄ = (321 - 3)/990 = 318/990.
  2. Add the two fractions (common denominator 990):
   
> **234/990 + 318/990 = 552/990**
  3. Simplify by dividing numerator and denominator by HCF(552, 990) = 6:
   
> **(552 ÷ 6)/(990 ÷ 6) = 92/165**

   Since 92 = 4 × 23 and 165 = 3 × 5 × 11 share no common factor, 92/165 is in lowest terms.
- **⚡ Exam Shortcut:** Both decimals have 1 non-repeating and 2 repeating digits, so both share denominator 990. Simply add (236 - 2) + (321 - 3) = 234 + 318 = 552, put over 990, and divide by 6: 92/165. Alternatively, align decimals: 0.23636... + 0.32121... = 0.55757... = 0.55̄7̄ = (557-5)/990 = 552/990 = 92/165.
- **✅ Answer:** **92/165**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If 0.ab̄ + 0.bā = 1.4̄, where a and b are distinct single-digit natural numbers, find the maximum possible value of a × b.

- **Basic Method:** 1. Convert each mixed recurring decimal to p/q form:
   - 0.ab̄ = ((10a + b) - a)/90 = (9a + b)/90
   - 0.bā = ((10b + a) - b)/90 = (9b + a)/90
  2. Add the two expressions:
   
> **0.ab̄ + 0.bā = ((9a + b) + (9b + a))/90 = (10a + 10b)/90 = (10(a + b))/90 = (a + b)/9**
  3. Convert the right-hand side:
   
> **1.4̄ = 1 + 4/9 = 13/9**
  4. Equate the two sides:
   
> **(a + b)/9 = 13/9 ⇒ a + b = 13**
  5. List distinct single-digit natural numbers (1 ≤ a, b ≤ 9, a ≠ b) summing to 13:
   (4, 9), (5, 8), (6, 7) (and their reverses).
  6. Products a × b: 4 × 9 = 36, 5 × 8 = 40, 6 × 7 =
  42. Maximum possible value of a × b = 42.
- **⚡ Exam Shortcut:** Memorize the symmetry identity: 0.āb̄ + 0.b̄ā = (a+b)/9 AND 0.ab̄ + 0.bā = (a+b)/9! Since 1.4̄ = 13/9, we get a + b = 13 directly. To maximize a × b for fixed sum 13, pick the closest distinct integers: 6 and 7 ⇒ 6 × 7 = 42.
- **✅ Answer:** **42**

---

## Concept 3: Basic Divisibility Rules

### 📖 Theory & Core Formulas

Divisibility rules allow instant testing without long division, built directly on base-10 place value (10 ≡ 0 (mod 2), 5; 10 ≡ 1 (mod 3), 9; 10 ≡ -1 (mod 11)):

| Divisor | Rule | Why It Works / Extension |
|---|---|---|
| **2, 4, 8, 16** | Last 1, 2, 3, 4 digits divisible by 2, 4, 8, 16 respectively. | 10ᵏ is divisible by 2ᵏ, so all higher place values vanish mod 2ᵏ. |
| **5, 25, 125** | Last 1, 2, 3 digits divisible by 5, 25, 125 respectively. | 10ᵏ is divisible by 5ᵏ. (Ends in 0/5 for 5; 00, 25, 50, 75 for 25.) |
| **3 & 9** | Sum of all digits is divisible by 3 (or 9). | Since 10ᵏ ≡ 1ᵏ = 1 (mod 9), a number and its digit sum always leave the same remainder mod 3 and mod 9. |
| **6** | Divisible by **both 2 and 3** (last digit even AND digit sum divisible by 3). | 6 = 2 × 3 and HCF(2,3) = 1. |
| **10** | Last digit is 0. | 10 = 2 × 5. |
| **11** | |(Sum of digits at odd places) - (Sum of digits at even places)| is 0 or a multiple of 11. | Since 10 ≡ -1 (mod 11), alternating powers give +1, -1, +1, -1, ... from right to left. |

**Order of Solving Missing-Digit Problems (x, y):**
1. Always apply the **tail-digit rule first** (2, 4, 5, 8, 10) because it restricts the last digit(s) to only 1–5 candidates.
2. Then apply **3, 9, or 11** to solve for the middle missing digit(s).
3. If asked for **maximum / minimum** of an expression like (ax + by), test **all** valid (x, y) pairs — do not stop at the first match!

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Cast Out 9s & 3s:** Cross out digits summing to 9 (or 3) immediately; never waste time adding all 9 digits!
  - **Paired-Block Trick for 11:** Pair digits from right to left and subtract (units - tens) in each pair, then add the small remainders (e.g. 7x|54|23|y6 ⇒ (x-7) + (-1) + (1) + (6-y) = x-y-1).
  - **Hundreds-Digit Trick for 8:** If the 3rd-last digit is **even**, just check if the last 2 digits are divisible by 8. If **odd**, add 4 to the last 2 digits and check divisibility by 8! (Because 100 ≡ 4 (mod 8), while 200 ≡ 0 (mod 8).)
- **Common Student Traps:**
  - Assuming (S_odd - S_even) for 11 can only be 0 — it can also be ± 11 or ± 22! Always check the full range of the expression (e.g. -10 to +8 excludes ± 11, whereas -12 to +12 includes both 0 and ± 11).
  - Confusing **least value of x** with **least non-zero value** when x is the **leading** digit (x ≠ 0 if it is the first digit!).
  - Testing 6 by only checking the last digit even without checking digit sum by 3.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** If the 7-digit number 54x29y7 is divisible by 9 and y = 2x (where x > 0), find the value of x + y.

- **Basic Method:** 1. For divisibility by 9, the sum of all digits of 54x29y7 must be a multiple of
  9. 2. Sum of digits = 5 + 4 + x + 2 + 9 + y + 7 = 27 + x + y.
  3. Given y = 2x, substitute into the sum:
   Sum = 27 + x + 2x = 27 + 3x.
  4. Since y = 2x is a single digit (0 ≤ y ≤ 9) and x > 0, we have x ∈ {1, 2, 3, 4}.
  5. Test 27 + 3x for divisibility by 9: since 27 is already divisible by 9, 3x must be divisible by 9, meaning x must be a multiple of
  3. 6. The only valid value in {1, 2, 3, 4} is x = 3, giving y = 2(3) =
  6. 7. Thus, x + y = 3 + 6 = 9.
- **⚡ Exam Shortcut:** Cast out 9s instantly: 5+4=9 (cancel), 2+7=9 (cancel), 9 (cancel). Only x + y = 3x remains! Since 3x must be divisible by 9 and 2x ≤ 9, x = 3 and y = 6, so x + y = 9.
- **✅ Answer:** **9**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** If the 9-digit number 89563x87y is divisible by 36, find the largest possible value of (x + 2y).

- **Basic Method:** 1. Since 36 = 4 × 9 and HCF(4, 9) = 1, the number 89563x87y must be divisible by both 4 and
  9. 2. Apply divisibility by 4 to the last two digits 7y:
   Multiples of 4 in the 70s are 72 and
  76. So y ∈ {2, 6}.
  3. Apply divisibility by 9 to the digit sum:
   Sum = 8 + 9 + 5 + 6 + 3 + x + 8 + 7 + y = 46 + x + y.
   The multiples of 9 near 46 are 54 and 63, requiring x + y = 8 or x + y =
  17. 4. Check each case for y:
   - Case 1 (y = 2): x + 2 = 8 ⇒ x = 6 (since x + 2 = 17 ⇒ x = 15, invalid). Here x + 2y = 6 + 2(2) =
  10. - Case 2 (y = 6): x + 6 = 8 ⇒ x = 2 (since x + 6 = 17 ⇒ x = 11, invalid). Here x + 2y = 2 + 2(6) =
  14. 5. Comparing 10 and 14, the largest possible value of x + 2y is 14.
- **⚡ Exam Shortcut:** Check 4 first on 7y ⇒ y = 2 or 6. Cast out 9s from the remaining digits: 9 (out), 6+3=9 (out), 8+5+8+7 = 28 ≡ 1 (mod 9). So 1 + x + y = 9 ⇒ x + y = 8 (since 17 makes x ≥ 11). Maximize x + 2y = (x + y) + y = 8 + y by picking y = 6 ⇒ 8 + 6 = 14!
- **✅ Answer:** **14**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If the 8-digit number 7x5423y6 is divisible by 33, find the difference between the largest and smallest possible values of (x + y).

- **Basic Method:** 1. Since 33 = 3 × 11 and HCF(3, 11) = 1, 7x5423y6 must be divisible by both 11 and
  3. 2. Apply divisibility by 11 (grouping positions from right to left):
   - Sum of odd-positioned digits = 6 + 3 + 4 + x = 13 + x.
   - Sum of even-positioned digits = y + 2 + 5 + 7 = 14 + y.
   - Difference = (13 + x) - (14 + y) = x - y -
  1. Since -9 ≤ x - y ≤ 9, we have -10 ≤ x - y - 1 ≤
  8. The only multiple of 11 in this range is 0:
   
> **x - y - 1 = 0 ⇒ x = y + 1**
  3. Apply divisibility by 3:
   Sum of digits = 7 + x + 5 + 4 + 2 + 3 + y + 6 = 27 + x + y.
   Substitute x = y + 1:
   Sum = 27 + (y + 1) + y = 28 + 2y.
   For 28 + 2y to be divisible by 3, 1 + 2y ≡ 0 (mod 3) ⇒ 2y ≡ 2 (mod 3) ⇒ y ≡ 1 (mod 3).
  4. Thus y ∈ {1, 4, 7}, giving corresponding x = y + 1 ∈ {2, 5, 8} (all valid digits 0–9).
  5. Possible values of x + y:
   - Minimum: 2 + 1 = 3
   - Maximum: 8 + 7 = 15
  6. Difference = 15 - 3 = 12.
- **⚡ Exam Shortcut:** Pair digits from right in blocks of 2 for mod 11: (y6) → (6-y), (23) → 1, (54) → -1, (7x) → (x-7). Total = x - y - 1 = 0 ⇒ x = y + 1. Cast out 3s from known digits (7+5+4+2+3+6 = 27 ≡ 0 (mod 3)), so x + y = 2y + 1 must be divisible by 3. Smallest y=1 (x+y=3), largest y=7 (x+y=15). Difference = 15 - 3 = 12.
- **✅ Answer:** **12**

---

## Concept 4: Composite & Advanced Divisibility Rules

### 📖 Theory & Core Formulas

**1. Co-Prime Factorization Rule (Composite Divisors):**
A number N is divisible by a composite number D = A × B if and only if N is divisible by both A and B **provided HCF(A, B) = 1 (co-prime)**.
- **72 → 8 × 9** (last 3 digits divisible by 8; digit sum divisible by 9).
- **88 → 8 × 11** (last 3 digits divisible by 8; alternating digit sum divisible by 11).
- **99 → 9 × 11** (digit sum divisible by 9; alternating digit sum divisible by 11).
- **36 → 4 × 9** | **44 → 4 × 11** | **45 → 5 × 9** | **132 → 4 × 3 × 11**.

**2. Osculator (Seed) Rules for Prime Divisors (7, 13, 17, 19):**
Take the last digit u, multiply by the osculator, and add/subtract from the truncated number T (where N = 10T + u):
- **Divisibility by 7:** Compute T - 2u. Repeat until small enough to check by 7. *(Because 10T + u ≡ 0 (mod 7) ⇔ 20T + 2u ≡ -T + 2u ≡ 0 (mod 7).)*
- **Divisibility by 13:** Compute T + 4u. *(Because 10 × 4 = 40 ≡ 1 (mod 13), so 4(10T + u) ≡ T + 4u (mod 13).)*
- **Divisibility by 17:** Compute T - 5u. *(Because 10(-5) = -50 ≡ 1 (mod 17).)*
- **Divisibility by 19:** Compute T + 2u. *(Because 10 × 2 = 20 ≡ 1 (mod 19).)*

**3. The 1001 Block-of-3 Rule & Repeating Digit Patterns:**
Since 1001 = 7 × 11 × 13 and 1000 ≡ -1 (mod 1001):
- Split any large number into **3-digit blocks from right to left**: B₁, B₂, B₃, ...
- Compute the alternating sum: S = B₁ - B₂ + B₃ - B₄ + ...
- The original number is divisible by 7, 11, or 13 if and only if S is divisible by 7, 11, or 13 respectively!
- **Golden Repeating Patterns:**
  - abcabc = abc × 1001 ⇒ always divisible by **7, 11, 13, and 1001**.
  - ababab = ab × 10101 ⇒ always divisible by **3, 7, 13, 37, and 10101**.
  - abab = ab × 101 ⇒ always divisible by **101**.
  - Any single digit repeated 6 times (aaaaaa) is divisible by **3, 7, 11, 13, 37**.

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **99-Replacement Trick:** For 5-digit XYZab divisible by a 3-digit divisor D (such as 231 or 259 or 7 × 11 × 13), replace ab with 99, divide XYZ99 by D to find remainder r, and subtract r: the number is XYZ99 - r! (Check if XYZ99 - r - D also starts with XYZ when multiple answers exist.)
  - **1001 Pattern:** 7 × 11 × 13 = 1001. Any 6-digit abcabc is ALWAYS divisible by 7, 11, 13, and 1001; any ababab is ALWAYS divisible by 3, 7, 13, 37 (10101 = 3 × 7 × 13 × 37).
  - **7, 11, 13 Combined Check:** Subtract the last 3 digits from the remaining digits (or alternate 3-digit blocks from right to left) and test that much smaller difference against 7, 11, or 13.
- **Common Student Traps:**
  - Splitting a composite divisor into **non-coprime** factors! For example, checking 24 using 4 and 6 is **wrong** (12 is divisible by both 4 and 6, yet not by 24); you MUST use 3 × 8. Similarly, 72 must be 8 × 9 (not 6 × 12).
  - Applying the 88 = 8 × 11 rule in the wrong order (11 first, 8 second) creates unnecessary algebra — always eliminate q using 8 first, then solve p using 11.
  - Mixing up the sign in osculators (-2 for 7, +4 for 13, -5 for 17, +2 for 19).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** If the 6-digit number 479xyz is completely divisible by 7, 11, and 13, find the value of (y + z)/x.

- **Basic Method:** 1. A number divisible by 7, 11, and 13 must be divisible by LCM(7, 11, 13) = 7 × 11 × 13 =
  1001. 2. Any 6-digit number divisible by 1001 is of the form abc × 1001 = abcabc.
  3. Comparing 479xyz with abcabc:
   a = 4, b = 7, c = 9 ⇒ x = 4, y = 7, z =
  9. 4. Substitute into (y + z)/x:
   
> **(7 + 9)/4 = 16/4 = 4**
- **⚡ Exam Shortcut:** 7 × 11 × 13 = 1001, which creates the abcabc repeat! Immediately read x = 4, y = 7, z = 9. Compute (7+9)/4 = 4 in 3 seconds.
- **✅ Answer:** **4**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** If the 9-digit number 7p5964q28 is divisible by 88, what is the value of (p² - q) for the largest possible value of q?

- **Basic Method:** 1. Since 88 = 8 × 11 with HCF(8, 11) = 1, the number 7p5964q28 must be divisible by both 8 and
  11. 2. Divisibility by 8 (last 3 digits q28):
   Using the odd-hundreds trick: since q28 ends in 28 (not divisible by 8), q must be **odd** (q ∈ {1, 3, 5, 7, 9}).
   Check largest: 928 ÷ 8 = 116 (exact). So largest possible q =
  9. 3. Substitute q = 9 into 7p5964q28 → 7p5964928 and apply divisibility by 11:
   - Sum of odd places (from right): 8 + 9 + 6 + 5 + 7 =
  35. - Sum of even places (from right): 2 + 4 + 9 + p = 15 + p.
   - Difference = 35 - (15 + p) = 20 - p.
   For divisibility by 11 (with 0 ≤ p ≤ 9, so 11 ≤ 20 - p ≤ 20):
   20 - p = 11 ⇒ p =
  9. 4. Evaluate p² - q = 9² - 9 = 81 - 9 = 72.
- **⚡ Exam Shortcut:** Split 88 = 8 × 11. For q28 divisible by 8 and 28 ≢ 0 (mod 8), q must be odd ⇒ q_max = 9. Now cast out 11s from 7p5964928: odd sum = 35, even sum = 15 + p. Difference 20 - p = 11 ⇒ p = 9. Thus 9² - 9 = 72.
- **✅ Answer:** **72**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If the 5-digit number 535ab is divisible by 3, 7, and 11, find the value of (a² - b² + ab).

- **Basic Method:** 1. Since 3, 7, and 11 are primes, the number 535ab must be divisible by LCM(3, 7, 11) =
  231. 2. Take the largest possible 5-digit number starting with 535, which is 53599, and divide by 231:
   - 231 × 200 = 46200 ⇒ 53599 - 46200 = 7399
   - 231 × 30 = 6930 ⇒ 7399 - 6930 = 469
   - 231 × 2 = 462 ⇒ 469 - 462 = 7 (remainder).
  3. Subtract the remainder 7 from 53599:
   53599 - 7 =
  53592. (Note: 53592 - 231 = 53361 does not start with 535, so 53592 is the unique solution.)
  4. Verify 53592:
   - Digit sum = 5+3+5+9+2 = 24 (divisible by 3).
   - Alternating sum = (2+5+5) - (9+3) = 0 (divisible by 11).
   - Block-of-3 difference = 592 - 53 = 539 = 7 × 77 (divisible by 7).
  5. Hence a = 9, b =
  2. 6. Compute a² - b² + ab = 9² - 2² + 9(2) = 81 - 4 + 18 = 95.
- **⚡ Exam Shortcut:** When two digits at the end are unknown and the divisor is a large product like 3 × 7 × 11 = 231, NEVER guess a and b one by one! Simply set ab = 99 → 53599, divide by 231 to get remainder 7, and subtract 7: 53599 - 7 = 53592 ⇒ a = 9, b = 2. Then 81 - 4 + 18 = 95.
- **✅ Answer:** **95**

---

## Concept 5: Unit Digit & Cyclicity Rules

### 📖 Theory & Core Formulas

The unit digit of a product, sum, difference, or power depends **exclusively on the unit digits** of the numbers involved.

**Cyclicity Table of Unit Digits (n ≥ 1):**

| Unit Digit of Base | Power 1 | Power 2 | Power 3 | Power 4 | Cycle Length | Quick Rule |
|---|---|---|---|---|---|---|
| **0, 1, 5, 6** | 0,1,5,6 | 0,1,5,6 | 0,1,5,6 | 0,1,5,6 | **1** | Always remains the same digit (n ≥ 1). |
| **4** | 4 | 6 | 4 | 6 | **2** | 4^(odd) → 4; 4^(even) → 6. |
| **9** | 9 | 1 | 9 | 1 | **2** | 9^(odd) → 9; 9^(even) → 1. |
| **2** | 2 | 4 | 8 | 6 | **4** | Divide exponent n by 4 to get remainder r. |
| **3** | 3 | 9 | 7 | 1 | **4** | If r ∈ {1, 2, 3}, use u^r. |
| **7** | 7 | 9 | 3 | 1 | **4** | If **r = 0** (i.e. 4 | n), use **u⁴** (NOT u⁰!). |
| **8** | 8 | 4 | 2 | 6 | **4** | Even bases give 6 at r=0; odd bases give 1 at r=0. |

**Special Cases:**
1. **Tower Powers (a^(b^c)):** Reduce the base exponent b^c modulo 4 (for cycle-4 bases) or check parity (for 4, 9).
2. **Factorial Exponents (a^(k!)):** For k ≥ 4, k! is always divisible by 4 (and even for k ≥ 2).
3. **Subtraction Borrow:** If the expression is positive (X > Y) and the unit digit of X is smaller than that of Y, add 10 to the unit digit of X before subtracting (e.g., 21 - 19 = 2 ⇒ (1+10)-9 = 2). If the overall value is negative (X < Y), compute unit digit of (Y - X)!

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Last-2-Digits Exponent Rule:** To divide a huge exponent by 4, only divide its **last 2 digits** by 4!
  - **Factorial Exponents (n! ≥ 4!):** For any n ≥ 4, n! is divisible by 4. Instantly replace (3, 7, 9)^(n!) → 1 and (2, 4, 6, 8)^(n!) → 6!
  - **Borrow-10 Rule:** In A - B (when A > B), if unit digit of A < unit digit of B, add 10 before subtracting (e.g. 2 - 6 → 12 - 6 = 6).
- **Common Student Traps:**
  - Replacing remainder 0 with power 0 (7⁰ = 1, which fails for even digits like 2⁴ = 16 → 6, NOT 2⁰ = 1!). Always use power **4** when 4 divides the exponent!
  - Ignoring the **sign** of A - B when A < B: the unit digit of 13 - 29 = -16 is 6, NOT 13 - 9 = 4! Always group positive terms first and check which side is larger.
  - Forgetting that 0ⁿ is 0 only for n ≥ 1, and x⁰ = 1 for x ≠ 0.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the unit digit of the product (247)¹⁵³ × (341)⁷² × (564)²⁹.

- **Basic Method:** 1. Replace each base by its unit digit:
   - (247)¹⁵³ → 7¹⁵³
   - (341)⁷² → 1⁷²
   - (564)²⁹ → 4²⁹
  2. Find the unit digit of each factor:
   - For 7¹⁵³: divide 153 by 4 ⇒ 153 = 4 × 38 + 1 (remainder 1). So 7¹⁵³ ≡ 7¹ = 7 (mod 10).
   - For 1⁷²: unit digit of 1ⁿ is always
  1. - For 4²⁹: 29 is odd, and 4^(odd) always ends in
  4. 3. Multiply the unit digits: 7 × 1 × 4 = 28 → unit digit is 8.
- **⚡ Exam Shortcut:** Use last 2 digits of the exponent for cycle 4: 53 mod 4 = 1 ⇒ 7¹ = 7. 1 stays 1. 4^(odd) → 4. Multiply: 7 × 1 × 4 = 28 → 8.
- **✅ Answer:** **8**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the unit digit of (433)⁵⁶ - (377)³⁸ + (166)⁵⁴.

- **Basic Method:** 1. Determine the unit digit of each term separately:
   - (433)⁵⁶ → 3⁵⁶. Divide 56 by 4: remainder is 0, so use power 4: 3⁴ = 81 → unit digit =
  1. - (377)³⁸ → 7³⁸. Divide 38 by 4: 38 = 4 × 9 + 2, remainder = 2: 7² = 49 → unit digit =
  9. - (166)⁵⁴ → 6⁵⁴. Since 6 has cyclicity 1, unit digit =
  6. 2. Notice (433)⁵⁶ > (377)³⁸, so the overall expression is positive.
  3. Combine the unit digits:
   
> **1 - 9 + 6 = 7 - 9**

   Since 7 < 9 in a positive overall value, borrow 10 from the tens place:
   
> **17 - 9 = 8**

   Hence, the unit digit is 8.
- **⚡ Exam Shortcut:** 3⁴ᵏ → 1; 7³⁸ → 7² → 9; 6⁵⁴ → 6. Combine positives first: 1 + 6 = 7, then subtract 9: 7 - 9 →(+10) 17 - 9 = 8.
- **✅ Answer:** **8**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the unit digit of (177)^(45!) - (248)^(37!) + (523)^(29!).

- **Basic Method:** 1. Recall that for any integer k ≥ 4, k! = 1 × 2 × 3 × 4 × ... × k is divisible by 4 (since 4 is a factor).
  2. Therefore, 45!, 37!, and 29! are all exact multiples of
  4. 3. Evaluate each term's unit digit using power 4:
   - (177)^(45!) → 7⁴ᵐ → 7⁴ = 2401 → unit digit =
  1. - (248)^(37!) → 8⁴ⁿ → 8⁴ = 4096 → unit digit =
  6. - (523)^(29!) → 3^(4p) → 3⁴ = 81 → unit digit =
  1. 4. Check overall sign: (177)^(45!) vastly exceeds (248)^(37!), so the result is positive.
  5. Combine unit digits:
   
> **1 - 6 + 1 = 2 - 6**

   Borrow 10 from the tens place: 12 - 6 =
  6. Hence, the unit digit is 6.
- **⚡ Exam Shortcut:** Any factorial ≥ 4! is a multiple of 4, so apply the **4th-power shortcut**: odd base (3, 7, 9)⁴ᵏ → 1 and even base (2, 4, 6, 8)⁴ᵏ → 6. Instantly write 1 - 6 + 1 = -4 →(+10) 6!
- **✅ Answer:** **6**

---

## Concept 6: Last Two Digits of Large Powers

### 📖 Theory & Core Formulas

Finding the last two digits of Nⁿ is equivalent to computing Nⁿ (mod 100), which depends only on the last two digits of N.

**Case 1: Base Ends in 1 — Form (... A1)ⁿ**
By Binomial expansion of (10A + 1)ⁿ = 1 + n(10A) + C(n, 2)(10A)² + ...:
All terms from (10A)² onward are multiples of 100 and contribute 00 to the last two digits. Thus:

> **Last two digits of (... A1)ⁿ = ((A × unit digit of n) mod 10) 1**


**Case 2: Base Ends in 3, 7, or 9**
Convert the base to end in 1:
- If ending in 9: raise to power 2 (since 9² = 81).
- If ending in 3 or 7: raise to power 4 (since 3⁴ = 81, 7⁴ = 2401).
  - Quickest way to find (... x)⁴ mod 100: square the last two digits twice using (50 ± d)² ≡ d² (mod 100) or (100 - d)² ≡ d² (mod 100).
- Write n = 4q + r, apply Case 1 to (x⁴)^q, and multiply by x^r (mod 100).

**Case 3: Base Ends in 2, 4, 6, or 8 (Even Numbers)**
1. **Powers of 2:** Anchored on 2¹⁰ = 1024 ≡ 24 (mod 100):
   - 24^(odd) ≡ 24 (mod 100)
   - 24^(even) ≡ 76 (mod 100)
   - **Golden Identity:** 76ᵐ ≡ 76 (mod 100) (m ≥ 1), and 76 × 2ᵏ ≡ 2ᵏ (mod 100) for any k ≥ 2.
2. **Other Even Bases (4, 6, 8):**
   - Rewrite 4ⁿ = 2²ⁿ and 8ⁿ = 2³ⁿ.
   - For bases like 12, 14, 16, 26, ..., factor out the maximum power of 2 (e.g. 12ⁿ = 2²ⁿ × 3ⁿ, 26ⁿ = 2ⁿ × 13ⁿ), compute the power of 2 and the odd power separately mod 100, and multiply them!

**Case 4: Base Ends in 5 (n ≥ 2)**
- Ends in **75** ONLY when **both** the tens digit of the base AND the exponent n are **odd**.
- In all other cases (n ≥ 2), it ends in **25**.

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Ending in 1 (... A1ⁿ):** Tens digit = (A × unit digit of n) mod 10, unit digit = 1.
  - **Ending in 3, 7, 9:** Raise to power 4 (for 3, 7) or power 2 (for 9) to land on ... 1, then apply the rule above! *(Special gem: 7⁴ = 2401 → 01, so 7⁴ᵏ ALWAYS ends in 01!)*
  - **Powers of 2:** 2¹⁰ → 24. 24^(odd) → 24, 24^(even) → 76. And **76 × 2ᵏ ends in the exact same last 2 digits as 2ᵏ** (for k ≥ 2)!
  - **Ending in 5:** If tens digit of base is **odd** and exponent is **odd**, ends in 75; in all other cases (n ≥ 2), ends in 25!
  - **Universal Square Trick mod 100:** Compare (50 ± d)² ≡ d² (mod 100) and (100 - d)² ≡ d² (mod 100) to compute squares like 63² ≡ 13² = 169 → 69 in 1 second!
- **Common Student Traps:**
  - Applying the A × unit(n) formula directly to bases ending in 3, 7, or 9 — it ONLY works when the base ends in **1**!
  - Multiplying 76 × 2¹ = 152 → 52 ≠ 02: the 76 × 2ᵏ ≡ 2ᵏ (mod 100) identity holds only for **k ≥ 2** (multiples of 4).
  - Thinking 24^(odd) → 76 and 24^(even) → 24 (it's the reverse: 24¹ = 24, 24² = 576 → 76).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the last two digits of (471)⁸⁶.

- **Basic Method:** 1. The last two digits of (471)⁸⁶ depend only on the last two digits of the base, so it matches (71)⁸⁶ (mod 100).
  2. Expand (70 + 1)⁸⁶ using the Binomial Theorem:
   
> **(70 + 1)⁸⁶ = 1 + C(86, 1)(70)¹ + C(86, 2)(70)² + ...**
  3. Every term from (70)² onward contains 100 and leaves remainder 0 (mod 100).
  4. Only the first two terms matter:
   
> **1 + 86 × 70 = 1 + 6020 = 6021**
  5. The last two digits of 6021 are 21.
- **⚡ Exam Shortcut:** For a base ending in 1 (... A1ⁿ): unit digit = 1, tens digit = (A × unit digit of n) mod 10. Here A = 7, unit digit of 86 is 6: 7 × 6 = 42 → 2. Answer: 21 in 3 seconds!
- **✅ Answer:** **21**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the last two digits of (63)⁴⁷.

- **Basic Method:** 1. Convert the base ending in 3 to a power ending in 1 by taking the 4th power:
   - 63² = (50 + 13)² = 2500 + 1300 + 169 = 3969 ≡ 69 (mod 100).
   - 63⁴ ≡ 69² = (70 - 1)² = 4900 - 140 + 1 = 4761 ≡ 61 (mod 100).
  2. Rewrite 63⁴⁷ using 47 = 4 × 11 + 3:
   
> **63⁴⁷ = (63⁴)¹¹ × 63³ ≡ (61)¹¹ × 63³ (mod 100)**
  3. Evaluate (61)¹¹ (mod 100):
   - Tens digit = (6 × 1) mod 10 = 6, unit digit = 1 ⇒
  61. 4. Evaluate 63³ (mod 100):
   
> **63³ = 63² × 63 ≡ 69 × 63 = 69(60 + 3) = 4140 + 207 = 4347 ≡ 47 (mod 100)**
  5. Multiply the two parts mod 100:
   
> **61 × 47 = (60 + 1) × 47 = 2820 + 47 = 2867 ≡ 67 (mod 100)**

   So the last two digits are 67.
- **⚡ Exam Shortcut:** (63²) → 69; (69²) → 61. So 63⁴⁷ = (63⁴)¹¹ · 63³ ≡ (61)¹¹ · (69 × 63). (61)¹¹ → 61 (since 6 × 1 = 6); 69 × 63 → 47. Multiply 61 × 47 ≡ 2867 → 67.
- **✅ Answer:** **67**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the last two digits of (12)⁶⁴.

- **Basic Method:** 1. Factorize the base 12 into powers of 2 and an odd number:
   
> **12⁶⁴ = (2² × 3)⁶⁴ = 2¹²⁸ × 3⁶⁴**
  2. Find the last two digits of 2¹²⁸ using 2¹⁰ = 1024 ≡ 24 (mod 100):
   
> **2¹²⁸ = (2¹⁰)¹² × 2⁸ ≡ 24¹² × 256 (mod 100)**

   - Since 12 is even, 24¹² ≡ 76 (mod 100).
   - Recall the golden rule: 76 × 2ᵏ ≡ 2ᵏ (mod 100) for any k ≥
  2. Here 2⁸ = 256 ≡ 56 (mod 100), so 76 × 56 = 4256 ≡ 56 (mod 100).
  3. Find the last two digits of 3⁶⁴ using 3⁴ = 81:
   
> **3⁶⁴ = (3⁴)¹⁶ = (81)¹⁶**

   - Tens digit = (8 × 6) mod 10 = 48 mod 10 = 8; unit digit = 1 ⇒ 81 (mod 100).
  4. Multiply the two results mod 100:
   
> **56 × 81 = 56 × (80 + 1) = 4480 + 56 = 4536 ≡ 36 (mod 100)**

   Hence, the last two digits are 36.
- **⚡ Exam Shortcut:** Split 12⁶⁴ = 2¹²⁸ × 3⁶⁴. For 2¹²⁸: 128 = 10(12) + 8 ⇒ 24^(even) × 2⁸ ≡ 76 × 56 ≡ 56 (since 76 × 2ᵏ = 2ᵏ (mod 100)). For 3⁶⁴ = 81¹⁶ → (8 × 6 → 8)1 = 81. Multiply 56 × 81 → 56 × 80 + 56 → 80 + 56 = 136 → 36.
- **✅ Answer:** **36**

---

## Concept 7: Number of Factors & Special Factor Counts

### 📖 Theory & Core Formulas

Let the prime factorization of a natural number N > 1 be:

> **N = 2^(a₁) · p₂^(a₂) · p₃^(a₃) ... pₖ^(aₖ)**

where p₂, p₃, ..., pₖ are distinct odd primes and a₁ ≥ 0, aᵢ ≥ 1.

Every positive factor d of N has the form 2^(x₁) p₂^(x₂) ... pₖ^(xₖ) with 0 ≤ xᵢ ≤ aᵢ, giving (aᵢ + 1) choices for each prime's exponent.

1. **Total Number of Factors (\tau(N)):**
   
> **\tau(N) = (a₁ + 1)(a₂ + 1)(a₃ + 1)...(aₖ + 1)**

2. **Number of Odd Factors:** (Must have x₁ = 0, only 1 choice for 2)
   
> **Odd Factors = (a₂ + 1)(a₃ + 1)...(aₖ + 1)**

3. **Number of Even Factors:** (Must have x₁ ∈ {1, 2, ..., a₁}, so a₁ choices)
   
> **Even Factors = a₁ (a₂ + 1)(a₃ + 1)...(aₖ + 1) = \tau(N) - Odd Factors**

4. **Factors Divisible by k:**
If k | N, write N = k × M. Then the number of factors of N divisible by k equals **\tau(M)**. (If k \nmid N, the count is 0.)
5. **Perfect Square Factors:**
   Every exponent xᵢ must be even (0, 2, 4, ... ≤ aᵢ), giving ⌊ aᵢ/2 ⌋ + 1 choices:
   
> **Perfect Square Factors = \prodᵢ₌₁ᵏ (⌊ aᵢ/2 ⌋ + 1)**

6. **Perfect Cube Factors:**
   Every exponent xᵢ must be a multiple of 3 (0, 3, 6, ... ≤ aᵢ):
   
> **Perfect Cube Factors = \prodᵢ₌₁ᵏ (⌊ aᵢ/3 ⌋ + 1)**

7. **Special Property:** \tau(N) is **odd** ⇔ all aᵢ are even ⇔ N is a **perfect square**.
- Number of ways to express N as a product of two factors (unordered): (\tau(N))/2 if N is not a square; (\tau(N) + 1)/2 if N is a square.

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Even - Odd Factors:** If N = 2^(a₁) · odd, then Even - Odd = (a₁ - 1) × (Odd Factors) directly!
  - **Multiple-of-k Factors:** Just divide N by k mentally (subtract exponents of k from N) and find total factors of N/k.
  - **Perfect m-th Power Factors:** Replace every exponent aᵢ with ⌊ aᵢ / m ⌋ and apply the normal (+1) product formula!
  - **Odd Factor Count Test:** A number has an **odd** total number of factors if and only if it is a **perfect square** (e.g. "number of factors is 9" ⇒ N is a perfect square like p⁸ or p² q²).
- **Common Student Traps:**
  - Forgetting to include 1 and N itself when asked for total factors (the formula ∏(aᵢ+1) already includes both 1 and N; if asked for **proper** factors, subtract 1, or subtract 2 if excluding both 1 and N).
  - Double-counting 1 (and 2⁶, 3⁶, etc.) in "perfect square **or** perfect cube" problems — always subtract the 6th-power overlap!
  - Multiplying a₁ + 1 for even factors instead of a₁ (a factor is even only when the exponent of 2 is ≥ 1, giving a₁ choices: 1, 2, ..., a₁).
  - Factorizing into non-primes (e.g. 360 = 6² × 10) before applying the exponent formula — bases MUST be **distinct prime numbers**.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the difference between the number of even factors and the number of odd factors of 360.

- **Basic Method:** 1. Prime factorize 360:
   
> **360 = 36 × 10 = (2² × 3²) × (2 × 5) = 2³ × 3² × 5¹**
  2. Total number of factors:
   
> **\tau(360) = (3 + 1)(2 + 1)(1 + 1) = 4 × 3 × 2 = 24**
  3. Number of odd factors (exclude 2³, use exponents of odd primes 3 and 5):
   
> **Odd factors = (2 + 1)(1 + 1) = 3 × 2 = 6**
  4. Number of even factors (power of 2 must be 1, 2, or 3 — i.e., 3 choices instead of 4):
   
> **Even factors = 3 × (2 + 1)(1 + 1) = 3 × 3 × 2 = 18**

   (Check: 18 + 6 = 24.)
  5. Difference between even and odd factors = 18 - 6 = 12.
- **⚡ Exam Shortcut:** 360 = 2³ · 3² · 5¹. Odd factors = (2+1)(1+1) = 6. Since 2 has exponent a₁ = 3, even factors = 3 × odd = 3 × 6 = 18. Difference = (a₁ - 1) × odd = (3 - 1) × 6 = 12!
- **✅ Answer:** **12**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** How many factors of N = 2⁷ × 3⁵ × 5⁴ × 7² are divisible by 60?

- **Basic Method:** 1. Prime factorize the required divisor 60:
   
> **60 = 2² × 3¹ × 5¹**
  2. Any factor of N = 2⁷ × 3⁵ × 5⁴ × 7² that is divisible by 60 must contain at least 2², 3¹, and 5¹.
  3. Factor out 60 from N:
   
> **N = (2² × 3¹ × 5¹) × (2⁵ × 3⁴ × 5³ × 7²) = 60 × M**

   where M = 2⁵ × 3⁴ × 5³ × 7².
  4. Multiplying 60 by any factor of M gives a unique factor of N that is a multiple of
  60. 5. Count the total factors of M:
   
> **\tau(M) = (5 + 1)(4 + 1)(3 + 1)(2 + 1) = 6 × 5 × 4 × 3 = 360**
- **⚡ Exam Shortcut:** Subtract the prime powers of 60 (2² · 3¹ · 5¹) from the exponents of N: remaining exponents are (7-2, 5-1, 4-1, 2) = (5, 4, 3, 2). Add 1 to each and multiply: 6 × 5 × 4 × 3 = 360.
- **✅ Answer:** **360**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** How many factors of N = 2⁶ × 3⁸ × 5⁵ are either perfect squares or perfect cubes?

- **Basic Method:** 1. Let a factor of N = 2⁶ × 3⁸ × 5⁵ be d = 2ˣ × 3ʸ × 5^z, where 0 ≤ x ≤ 6, 0 ≤ y ≤ 8, 0 ≤ z ≤
  5. 2. **Count Perfect Square Factors** (exponents x, y, z must be multiples of 2):
   - x ∈ {0, 2, 4, 6} → ⌊ 6/2 ⌋ + 1 = 4 choices.
   - y ∈ {0, 2, 4, 6, 8} → ⌊ 8/2 ⌋ + 1 = 5 choices.
   - z ∈ {0, 2, 4} → ⌊ 5/2 ⌋ + 1 = 3 choices.
   - Total perfect squares = 4 × 5 × 3 =
  60. 3. **Count Perfect Cube Factors** (exponents x, y, z must be multiples of 3):
   - x ∈ {0, 3, 6} → ⌊ 6/3 ⌋ + 1 = 3 choices.
   - y ∈ {0, 3, 6} → ⌊ 8/3 ⌋ + 1 = 3 choices.
   - z ∈ {0, 3} → ⌊ 5/3 ⌋ + 1 = 2 choices.
   - Total perfect cubes = 3 × 3 × 2 =
  18. 4. **Count Factors that are BOTH Perfect Squares and Cubes** (i.e. perfect 6th powers, exponents divisible by LCM(2,3) = 6):
   - x ∈ {0, 6} → ⌊ 6/6 ⌋ + 1 = 2 choices.
   - y ∈ {0, 6} → ⌊ 8/6 ⌋ + 1 = 2 choices.
   - z ∈ {0} → ⌊ 5/6 ⌋ + 1 = 1 choice.
   - Both = 2 × 2 × 1 =
  4. 5. Apply Inclusion–Exclusion Principle:
   
> **Squares or Cubes = 60 + 18 - 4 = 74**
- **⚡ Exam Shortcut:** Use the floor-plus-1 formula ∏ (⌊ aᵢ/m ⌋ + 1):
- Squares (m=2): (3+1)(4+1)(2+1) = 60
- Cubes (m=3): (2+1)(2+1)(1+1) = 18
- 6th powers (m=6): (1+1)(1+1)(0+1) = 4
Union = 60 + 18 - 4 = 74!
- **✅ Answer:** **74**

---

## Concept 8: Sum, Product & Reciprocal Sum of Factors

### 📖 Theory & Core Formulas

For a positive integer N = 2^(a₁) · p₂^(a₂) ... pₖ^(aₖ) with total factor count T = \tau(N):

**1. Sum of All Factors (\sigma(N)):**
Multiplying out (1 + 2 + ... + 2^(a₁))(1 + p₂ + ... + p₂^(a₂))...(1 + pₖ + ... + pₖ^(aₖ)) generates every single factor of N once and adds them together:

> **\sigma(N) = \prodᵢ₌₁ᵏ (1 + pᵢ + pᵢ² + ... + pᵢ^(aᵢ)) = \prodᵢ₌₁ᵏ (pᵢ^(aᵢ + 1) - 1)/(pᵢ - 1)**

- **Sum of Odd Factors:** Remove the 2-bracket completely:
  
> **\sigma_odd(N) = \prodᵢ₌₂ᵏ (1 + pᵢ + ... + pᵢ^(aᵢ))**

- **Sum of Even Factors:** Force at least 2¹ by dropping 2⁰ = 1 from the first bracket:
  
> **\sigma_even(N) = (2¹ + 2² + ... + 2^(a₁)) × \sigma_odd(N) = \sigma(N) - \sigma_odd(N)**


**2. Product of All Factors:**
Arrange all T factors in increasing order: d₁, d₂, ..., d_T. Since d₁ · d_T = N, d₂ · d_T-1 = N, etc., pairing from both ends yields:

> **Product of all factors = N^(T / 2)**

*(Note: This holds even when N is a perfect square and T is odd, because the middle unpaired factor is √N = N^(1/2), giving N^((T-1)/2) · N^(1/2) = N^(T/2).)*

**3. Sum of Reciprocals of All Factors:**

> **\sum_d | N 1/d = 1/N\sum_d | N N/d = (\sigma(N))/N**

- *Quick fact:* For any **perfect number** N (like 6, 28, 496), \sigma(N) = 2N, so the sum of reciprocals of all its factors is always **2**!

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Power-of-2 Sum:** 1 + 2 + 4 + ... + 2ᵃ = 2ᵃ⁺¹ - 1 (no geometric progression formula needed!).
- **Reciprocal Sum:** Never convert 1/1 + 1/2 + ...; always compute (\sigma(N))/N!
- **Sum of Exponents in Factor-Product:** If product of factors of N is ∏ pᵢ^(cᵢ), then ∑ cᵢ = (\tau(N))/2 × ∑ aᵢ.
  - **Even vs Odd Factor Sums:** Sum of odd factors = exclude the 2-bracket; Sum of even factors = subtract 1 from the 2-bracket (i.e. 2¹ + 2² + ... + 2^(a₁)) and multiply by the odd sum!
- **Common Student Traps:**
  - Writing N^T instead of N^(T/2) for the product of factors (each factor d pairs with N/d to make N, so there are T/2 pairs, NOT T).
- Forgetting p⁰ = 1 at the start of every bracket in \sigma(N)!
- In **sum of even factors**, subtracting the *count* of odd factors instead of the *sum* of odd factors, or omitting 1 only when computing total sum. Remember: \sigma_even(N) = \sigma(N) - \sigma_odd(N).
- In **sum of proper divisors** (used for abundant/deficient/perfect checks), forgetting to subtract N from \sigma(N).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the sum of all positive factors of 120.

- **Basic Method:** 1. Prime factorize 120:
   
> **120 = 8 × 15 = 2³ × 3¹ × 5¹**
  2. Apply the sum of factors formula \sigma(N) = ∏ (1 + pᵢ + ... + pᵢ^(aᵢ)):
   
> **\sigma(120) = (2⁰ + 2¹ + 2² + 2³)(3⁰ + 3¹)(5⁰ + 5¹)**
  3. Evaluate each bracket:
   - 1 + 2 + 4 + 8 = 15
   - 1 + 3 = 4
   - 1 + 5 = 6
  4. Multiply: 15 × 4 × 6 = 60 × 6 = 360.
- **⚡ Exam Shortcut:** 120 = 2³ · 3 · 5. Powers of 2 up to 2³ sum to 2⁴ - 1 = 15. For single primes (p¹), sum is just (p + 1): (3+1)=4, (5+1)=6. Multiply 15 × 4 × 6 = 360.
- **✅ Answer:** **360**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the sum of the reciprocals of all positive factors of 144.

- **Basic Method:** 1. Recall the identity for the sum of reciprocals of all factors of N:
   
> **\sum_d | N 1/d = (\sigma(N))/N**

   *(Proof: Writing every fraction with common denominator N gives ∑ (N/d)/N; as d ranges over all factors of N, N/d also ranges over all factors of N.)*
  2. Prime factorize 144:
   
> **144 = 16 × 9 = 2⁴ × 3²**
  3. Compute \sigma(144):
   
> **\sigma(144) = (1 + 2 + 4 + 8 + 16)(1 + 3 + 9) = 31 × 13 = 403**
  4. Divide by 144:
   
> **Sum of reciprocals = 403/144**

   Since 403 = 13 × 31 and 144 = 2⁴ × 3², HCF(403, 144) = 1, so 403/144 is in simplest form.
- **⚡ Exam Shortcut:** Never list and add reciprocals! Use (\sigma(N))/N directly: 144 = 2⁴ · 3² ⇒ \sigma(144) = (2⁵ - 1)(1+3+9) = 31 × 13 = 403. Answer = 403/144 in 8 seconds.
- **✅ Answer:** **403/144**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If the product of all positive factors of 180 is expressed in prime-factored form as 2ᵃ · 3ᵇ · 5^c, find the value of (a + b + c).

- **Basic Method:** 1. Prime factorize 180:
   
> **180 = 4 × 9 × 5 = 2² × 3² × 5¹**
  2. Find the total number of factors T = \tau(180):
   
> **T = (2 + 1)(2 + 1)(1 + 1) = 3 × 3 × 2 = 18**
  3. Apply the product of all factors formula:
   
> **Product = N^(T / 2) = 180^(18 / 2) = 180⁹**
  4. Substitute 180 = 2² · 3² · 5¹:
   
> **180⁹ = (2² · 3² · 5¹)⁹ = 2¹⁸ · 3¹⁸ · 5⁹**
  5. Comparing with 2ᵃ · 3ᵇ · 5^c, we get a = 18, b = 18, c =
  9. 6. Therefore, a + b + c = 18 + 18 + 9 = 45.
- **⚡ Exam Shortcut:** 180 = 2² · 3² · 5¹ has sum of exponents = 2 + 2 + 1 = 5, and total factors T = 3 · 3 · 2 = 18. Product is 180^(T/2) = 180⁹, so every exponent simply multiplies by T/2 = 9! Thus a + b + c = 5 × 9 = 45 without even finding a, b, c individually!
- **✅ Answer:** **45**

---

## Concept 9: Trailing Zeros & Highest Power in n!

### 📖 Theory & Core Formulas

**1. Legendre's Formula (Highest Power of Prime p in n!):**
For any prime number p and positive integer n, the highest exponent E_p(n!) such that p^(E_p) divides n! is:

> **E_p(n!) = ⌊ n/p ⌋ + ⌊ n/(p²) ⌋ + ⌊ n/(p³) ⌋ + ...**

(Stop when pᵏ > n.)
*Why it works:* ⌊ n/p ⌋ counts multiples of p (each gives at least one p); ⌊ n/p² ⌋ counts multiples of p² (each gives a second p), and so on.

**2. Highest Power of a Composite Number D in n!:**
Factorize D = p₁^(a₁) p₂^(a₂) ... pₖ^(aₖ) into primes. Find E_p_i(n!) for each prime pᵢ. Since each copy of D consumes aᵢ copies of pᵢ:

> **E_D(n!) = min( ⌊ (E_p_1(n!))/a₁ ⌋, ⌊ (E_p_2(n!))/a₂ ⌋, ..., ⌊ (E_p_k(n!))/aₖ ⌋ )**


**3. Trailing Zeros:**
Every trailing zero comes from a factor of 10 = 2 × 5.
- In any product P: Trailing zeros = min(E₂(P), E₅(P)).
- In n!: Since E₂(n!) ≥ E₅(n!) always, **Trailing zeros in n! = E₅(n!)**.
- In a! × b!: Trailing zeros = E₅(a!) + E₅(b!).
- In a! + b! (a < b): Trailing zeros = E₅(a!). *(Caution: if a = b, e.g. 25! + 25! = 2 × 25!, the count stays E₅(a!), whereas 5 × 24! could add a zero if E₂ > E₅.)*

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Successive Quotient Chain:** Never compute 5², 5³, 5⁴ separately; just divide the *previous quotient* by p repeatedly and sum the quotients!
  - **Composite Divisor Shortcut:** For D = p₁^(a₁) p₂^(a₂), don't compute every prime! Usually the prime with the largest (aᵢ · pᵢ) ratio (like 2³ in 24, or 5¹ in 10, or 3² in 18) is the bottleneck.
  - **Trailing Zeros in Sums (A! + B!):** If A < B, then A! + B! = A!(1 + huge multiple of 10), so trailing zeros equal the trailing zeros of the **smaller** factorial A! (e.g. 25! + 100! → 6 zeros).
- **Common Student Traps:**
  - In 24 = 2³ × 3, blindly assuming the **largest prime** (3) is always the bottleneck — here ⌊ 97/3 ⌋ = 32 < 48, so **2³** is the actual bottleneck! Always check ⌊ E_p_i / aᵢ ⌋ for all prime factors with high powers.
  - Including the original number n in the Legendre sum (only sum the *quotients*, NOT n itself!).
  - Assuming trailing zeros of A × B is always E₅ — if A has lots of 5s and few 2s (e.g. 5¹⁰ × 15⁸ × 4²), 2s become the bottleneck! Always take min(E₂, E₅) in non-factorial products.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the number of trailing zeros at the end of 275!.

- **Basic Method:** 1. A trailing zero is produced by every pair of (2 × 5). In 275!, powers of 2 vastly outnumber powers of 5, so the number of trailing zeros equals E₅(275!).
  2. Apply Legendre's Formula for p = 5:
   
> **E₅(275!) = ⌊ 275/5 ⌋ + ⌊ 275/25 ⌋ + ⌊ 275/125 ⌋ + ⌊ 275/625 ⌋**
  3. Compute each floor term:
   - ⌊ 275 / 5 ⌋ = 55
   - ⌊ 275 / 25 ⌋ = 11
   - ⌊ 275 / 125 ⌋ = 2
   - ⌊ 275 / 625 ⌋ = 0
  4. Sum = 55 + 11 + 2 =
  68. So 275! ends in 68 trailing zeros.
- **⚡ Exam Shortcut:** Divide successively by 5 (dropping remainders) until the quotient is < 5, then add all quotients:
275 ÷ 5 = 55 → 55 ÷ 5 = 11 → 11 ÷ 5 = 2.
Sum = 55 + 11 + 2 = 68!
- **✅ Answer:** **68**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the highest power of 24 that completely divides 100!.

- **Basic Method:** 1. Prime factorize the composite divisor 24:
   
> **24 = 2³ × 3¹**
  2. Each factor of 24 requires three 2s and one
  3. Find the highest powers of 2 and 3 in 100!:
   - For p = 2:
     
> **E₂(100!) = 50 + 25 + 12 + 6 + 3 + 1 = 97**

     Number of 2³ blocks available = ⌊ 97/3 ⌋ =
  32. - For p = 3:
     
> **E₃(100!) = 33 + 11 + 3 + 1 = 48**

     Number of 3¹ blocks available = ⌊ 48/1 ⌋ =
  48. 3. Since both 2³ and 3¹ are needed simultaneously, the limiting factor is the minimum:
   
> **min(32, 48) = 32**

   Hence, the highest power of 24 dividing 100! is 32.
- **⚡ Exam Shortcut:** Factor 24 = 2³ · 3. Notice 2³ needs 3 copies of 2, whereas 3 needs only 1. Compute E₂(100!) = 50+25+12+6+3+1 = 97 ⇒ ⌊ 97/3 ⌋ = 32. Even without computing E₃, E₃(100!) > 33 > 32, so the bottleneck is 32!
- **✅ Answer:** **32**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the number of trailing zeros in the product 1¹ × 2² × 3³ × ... × 50⁵⁰.

- **Basic Method:** 1. In the product P = 1¹ × 2² × 3³ × ... × 50⁵⁰, powers of 2 are far more abundant than powers of 5, so trailing zeros equal the total power of 5 in P.
  2. Only multiples of 5 contribute factors of 5:
   
> **5⁵, 10¹⁰, 15¹⁵, 20²⁰, 25²⁵, 30³⁰, 35³⁵, 40⁴⁰, 45⁴⁵, 50⁵⁰**
  3. Count one power of 5 per multiple of 5 (first layer):
   
> **5 + 10 + 15 + 20 + 25 + 30 + 35 + 40 + 45 + 50 = 5(1 + 2 + ... + 10) = 5 × 55 = 275**
  4. Multiples of 25 = 5² (25²⁵ and 50⁵⁰) each contain a **second** factor of 5 per base, adding an extra layer:
   
> **25 + 50 = 75**
  5. Total power of 5 (trailing zeros) = 275 + 75 = 350.
- **⚡ Exam Shortcut:** Sum exponents at multiples of 5 using AP: 10/2(5 + 50) = 275. Add exponents at multiples of 25: 25 + 50 = 75. Total = 275 + 75 = 350 in 10 seconds!
- **✅ Answer:** **350**

---

## Concept 10: Remainder Theorem Basics & Negative Remainder Method

### 📖 Theory & Core Formulas

**1. Euclid's Division Lemma:**
For any integer dividend N and positive divisor d, there exist unique integers q (quotient) and r (remainder) such that:

> **N = d · q + r, 0 ≤ r < d**


**2. Properties of Modular Remainders:**
If A ≡ r₁ (mod d) and B ≡ r₂ (mod d), then:
- (A + B) ≡ (r₁ + r₂) (mod d)
- (A - B) ≡ (r₁ - r₂) (mod d)
- (A × B) ≡ (r₁ × r₂) (mod d)
- Aⁿ ≡ r₁ⁿ (mod d)

**3. The Negative Remainder Method:**
Every division has both a **positive remainder** r (0 ≤ r < d) and an equivalent **negative remainder** (r - d).
- *Example:* 15 ÷ 17 has positive remainder +15 and negative remainder -2 (since 15 = 17(1) - 2).
- Using whichever has the smaller absolute value shrinks large multiplications (e.g. 15 × 16 mod 17 ≡ (-2)(-1) = +2 instead of 240 ÷ 17).
- If the final result is negative (say -k), convert it back to a valid positive remainder by adding d: **d - k**.

**4. Cancellation (Scaling) Property:**
To simplify Rem(A, B) when A and B share a common factor k:

> **Rem(A, B) = k × Rem(A/k, B/k)**


**5. Divisor-Factor Rule:**
If N ≡ R (mod D) and d is a factor of D (d | D), then Rem(N, d) = Rem(R, d). *(Because N = Dq + R = d(mq) + R.)*

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Negative Remainder Choice:** Whenever r > d/2, immediately convert to negative remainder r - d so all multipliers stay tiny (-1, -2, -3).
  - **Remainder-on-Remainder Rule:** If N divided by D leaves R, and the new divisor d divides D, just replace N directly with R! (If d does **not** divide D, the remainder cannot be uniquely determined — watch for "Cannot be determined" options!)
  - **Cancellation Rule:** Divide numerator and divisor by HCF = k, compute remainder r' mod (d/k), then multiply r' by k: Rem(A, B) = k · Rem(A/k, B/k).
- **Common Student Traps:**
  - Leaving a **negative number** as the final remainder (remainders must ALWAYS lie in [0, d-1]; add d to -k to get d - k).
  - Cancelling a common factor k (e.g. 5 or 4 or 3) between numerator and divisor and **forgetting to multiply the final remainder back by k**!
- Applying the "divide the old remainder R by d" shortcut when **d does NOT divide D** (e.g. D = 20, d = 6 fails because 6 \nmid 20).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the remainder when 1753 × 1749 × 83 × 171 is divided by 17.

- **Basic Method:** 1. Find the remainder of each factor individually when divided by 17:
   - 1753 = 17 × 103 + 2 ⇒ R₁ = +2
   - 1749 = 17 × 102 + 15 ⇒ R₂ = +15 ≡ -2 (mod 17)
   - 83 = 17 × 4 + 15 ⇒ R₃ = +15 ≡ -2 (mod 17)
   - 171 = 17 × 10 + 1 ⇒ R₄ = +1
  2. Multiply the modular remainders:
   
> **Product ≡ (+2) × (-2) × (-2) × (+1) = +8 (mod 17)**
  3. Since 0 ≤ 8 < 17, the final remainder is 8.
- **⚡ Exam Shortcut:** Strip multiples of 17 mentally (1700, 51, 85, 170):
1753 → +2, 1749 → -2, 83 → -2, 171 → +1.
Multiply: (2)(-2)(-2)(1) = +8 in 5 seconds!
- **✅ Answer:** **8**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** When a positive integer N is divided by 221, it leaves a remainder of 64. What remainder will (N² + 3N) leave when divided by 17?

- **Basic Method:** 1. By the Division Algorithm, N = 221k + 64 for some integer k ≥
  0. 2. Notice that 221 = 17 × 13, so 17 divides
  221. 3. Rewrite N in terms of 17:
   
> **N = 17(13k) + 64 = 17(13k) + 17(3) + 13 = 17(13k + 3) + 13**

   Thus, N leaves a remainder of 13 (or negative remainder 13 - 17 = -4) when divided by
  17. 4. Substitute N ≡ -4 (mod 17) into (N² + 3N):
   
> **N² + 3N ≡ (-4)² + 3(-4) = 16 - 12 = 4 (mod 17)**
  5. Since 0 ≤ 4 < 17, the required remainder is 4.
- **⚡ Exam Shortcut:** Check 17 | 221 (17 × 13 = 221 — yes!). Directly divide the old remainder 64 by 17: 64 = 68 - 4 ≡ -4. Plug N = -4 into N² + 3N: (-4)² + 3(-4) = 16 - 12 = 4!
- **✅ Answer:** **4**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the remainder when 1421 × 1423 × 1425 × 1427 is divided by 12.

- **Basic Method:** 1. We need (1421 × 1423 × 1425 × 1427) mod
  12. 2. Notice 1425 is divisible by 3 (1+4+2+5 = 12): 1425 = 3 ×
  475. 3. Cancel the common factor k = 3 from both numerator and denominator:
   
> **(1421 × 1423 × 1425 × 1427)/12 = (1421 × 1423 × 475 × 1427)/4**
  4. Find the remainder of the reduced expression modulo 4 (check only last 2 digits):
   - 1421 → 21 ≡ +1 (mod 4)
   - 1423 → 23 ≡ -1 (mod 4)
   - 475 → 75 ≡ -1 (mod 4)
   - 1427 → 27 ≡ -1 (mod 4)
  5. Multiply reduced remainders:
   
> **(+1) × (-1) × (-1) × (-1) = -1 ≡ 3 (mod 4)**
  6. **Restore the cancelled factor k = 3:**
   
> **Actual Remainder = 3 × 3 = 9**
- **⚡ Exam Shortcut:** Cancel 3 from 1425 (475) and 12 (4), saving **× 3** in your head! Check last 2 digits mod 4: 21(+1), 23(-1), 75(-1), 27(-1) ⇒ -1 ≡ 3 (mod 4). Multiply back by the saved 3: 3 × 3 = 9!
- **✅ Answer:** **9**

---

## Concept 11: Remainders of Powers, Binomial Trick & Euler's Totient

### 📖 Theory & Core Formulas

**1. Divisibility Identities for aⁿ ± bⁿ:**
- **aⁿ - bⁿ** is ALWAYS divisible by **(a - b)** for **every** natural number n ≥ 1.
- **aⁿ - bⁿ** is divisible by **(a + b)** when **n is EVEN**. *(It is also divisible by a² - b² when n is even.)*
- **aⁿ + bⁿ** is divisible by **(a + b)** when **n is ODD**. *(Never divisible by a + b in general when n is even.)*

**2. The Binomial Remainder Trick:**
Write a = (k · d ± 1) (or bring aᵐ to k · d ± 1). By the Binomial Theorem:

> **(k · d ± 1)ⁿ = (multiple of d) + (± 1)ⁿ ≡ (± 1)ⁿ (mod d)**

- (k d + 1)ⁿ ≡ +1 (mod d) for all n.
- (k d - 1)ⁿ ≡ +1 (mod d) if n is **even**, and -1 ≡ (d - 1) (mod d) if n is **odd**.

**3. Fermat's Little Theorem (Prime Divisor p):**
If p is a **prime** and HCF(a, p) = 1 (i.e. p \nmid a):

> **a^(p - 1) ≡ 1 (mod p)**

Therefore, to find aⁿ mod p, reduce the exponent n modulo (p - 1)!

**4. Euler's Totient Theorem (Any Divisor d):**
If HCF(a, d) = 1, then:

> **a^(φ(d)) ≡ 1 (mod d)**

where **Euler's Totient Function φ(d)** counts integers in {1, 2, ..., d} co-prime to d. If d = p₁^(e₁) p₂^(e₂) ... pₖ^(eₖ):

> **φ(d) = d (1 - 1/p₁)(1 - 1/p₂)...(1 - 1/pₖ)**

- For prime p: φ(p) = p - 1 (reduces to Fermat's Little Theorem).
- For prime power pᵏ: φ(pᵏ) = pᵏ⁻¹(p - 1).

**5. Wilson's Theorem (Bonus Tier-II Identity):**
For any prime p: (p - 1)! ≡ -1 ≡ (p - 1) (mod p).

### ⚡ Exam Shortcut & Common Traps

- **10-Second Exam Shortcuts:**
  - **Binomial ± 1 Hunt:** Always look for a small power aᵏ that lands at md ± 1 (e.g. 2³=8 near 7 or 9; 3³=27 near 26 or 28; 5³=125 near 126; 7²=49 near 48 or 50). Once you hit ± 1, the rest is instant!
  - **Euler's Totient for Prime Products:** If d = p × q (distinct primes), φ(d) = (p-1)(q-1) directly!
  - **(aⁿ + bⁿ) vs (aⁿ - bⁿ):** Whenever exponents match (aⁿ ± bⁿ) and divisor is (a+b) or (a-b) or a factor of it, check the aⁿ ± bⁿ table before doing any powers!
- **Common Student Traps:**
  - Using Fermat's or Euler's Theorem when **HCF(a, d) ≠ 1**! (For example, 6¹⁰ mod 12 is 0, NOT 1! If a and d share a factor, cancel it first using Concept 10's scaling rule, then apply Euler's Totient.)
  - Thinking aⁿ + bⁿ is divisible by (a + b) for **even** n — check 1² + 1² = 2 (not divisible by 1+1=2? Wait 2 is, check 2² + 3² = 13, NOT divisible by 2+3=5!). Only **odd** n works for aⁿ + bⁿ!
  - Thinking aⁿ + bⁿ is divisible by (a - b) — NEVER in general! For aⁿ + bⁿ divided by (a-b), since a ≡ b (mod a-b), remainder is 2bⁿ mod (a-b).
  - Forgetting that Euler's Totient φ(d) gives *a* cycle length, not always the smallest (though a^(φ(d)) ≡ 1 is always true when HCF(a,d)=1).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the remainder when (67⁶⁷ + 67) is divided by 68.

- **Basic Method:** 1. Reduce the base 67 modulo 68:
   
> **67 = 68 - 1 ≡ -1 (mod 68)**
  2. Substitute into the expression (67⁶⁷ + 67):
   
> **67⁶⁷ + 67 ≡ (-1)⁶⁷ + (-1) (mod 68)**
  3. Since 67 is odd, (-1)⁶⁷ = -1:
   
> **(-1) + (-1) = -2 (mod 68)**
  4. Convert the negative remainder to a positive remainder by adding 68:
   
> **68 - 2 = 66**
- **⚡ Exam Shortcut:** 67 ≡ -1 (mod 68). Instantly evaluate (-1)^(odd) + (-1) = -1 - 1 = -2 ⇒ 68 - 2 = 66 in 3 seconds!
- **✅ Answer:** **66**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the remainder when 5⁷³ is divided by 126.

- **Basic Method:** 1. Look for a power of 5 close to a multiple of 126:
   
> **5³ = 125 = 126 - 1 ≡ -1 (mod 126)**
  2. Divide the exponent 73 by 3:
   
> **73 = 3 × 24 + 1**
  3. Rewrite 5⁷³ in terms of 5³:
   
> **5⁷³ = (5³)²⁴ × 5¹ = (125)²⁴ × 5**
  4. Apply the Binomial / Modular Trick (125 ≡ -1 (mod 126)):
   
> **(125)²⁴ × 5 ≡ (-1)²⁴ × 5 = (+1) × 5 = 5 (mod 126)**
  5. Since 0 ≤ 5 < 126, the remainder is 5.
- **⚡ Exam Shortcut:** Spot 5³ = 125 ≡ -1 (mod 126). Since 73 = 3(24) + 1, 5⁷³ ≡ (-1)²⁴ × 5 = 5!
- **✅ Answer:** **5**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the remainder when 2²⁰²⁴ is divided by 35.

- **Basic Method:** 1. Check HCF(2, 35) = 1, so Euler's Totient Theorem applies: 2^(φ(35)) ≡ 1 (mod 35).
  2. Compute Euler's Totient φ(35) using 35 = 5 × 7:
   
> **φ(35) = 35(1 - 1/5)(1 - 1/7) = 35 × 4/5 × 6/7 = 4 × 6 = 24**
  3. Therefore, 2²⁴ ≡ 1 (mod 35).
  4. Divide the exponent 2024 by 24:
   
> **2024 = 24 × 84 + 8 (since 24 × 84 = 2016)**
  5. Reduce 2²⁰²⁴ modulo 35:
   
> **2²⁰²⁴ = (2²⁴)⁸⁴ × 2⁸ ≡ 1⁸⁴ × 2⁸ = 256 (mod 35)**
  6. Divide 256 by 35:
   
> **256 = 35 × 7 + 11 = 245 + 11 ≡ 11 (mod 35)**

   Hence, the required remainder is 11.
- **⚡ Exam Shortcut:** φ(35) = (5-1)(7-1) = 24, so 2²⁴ ≡ 1 (mod 35). Divide 2024 by 24: 24 × 84 = 2016 ⇒ remainder 8. Thus 2²⁰²⁴ ≡ 2⁸ = 256 = 245 + 11 ≡ 11 (mod 35)!
- **✅ Answer:** **11**

---

## Concept 12: Successive Division & Divisor-Quotient-Remainder Chain Problems

### 📖 Theory & Core Formulas

**Successive division** (also called chain division) occurs when a number N is divided by a first divisor d₁ to obtain a quotient q₁ and remainder r₁; then the **quotient** q₁ (not the original number N) is divided by a second divisor d₂ to obtain a new quotient q₂ and remainder r₂; and this chain continues for d₃, d₄, ...

### 1. Mathematical Structure (Euclid's Chain)
For three successive divisors d₁, d₂, d₃ yielding remainders r₁, r₂, r₃:

> **N = d₁ q₁ + r₁**


> **q₁ = d₂ q₂ + r₂**


> **q₂ = d₃ q₃ + r₃**

Substituting bottom-up gives the general representation of N:

> **N = d₁[d₂(d₃ q₃ + r₃) + r₂] + r₁**


> **N = (d₁ d₂ d₃) q₃ + (r₁ + d₁ r₂ + d₁ d₂ r₃)**


### 2. Key Consequences & Why It Works
- **Complete Divisor Formula:** When N is divided directly by the product D = d₁ d₂ d₃, the remainder is always:
  
> **R = r₁ + d₁ r₂ + d₁ d₂ r₃**

  Notice that 0 ≤ R < d₁ d₂ d₃ is guaranteed because r₁ ≤ d₁ - 1, r₂ ≤ d₂ - 1, and r₃ ≤ d₃ - 1, so the maximum value of r₁ + d₁ r₂ + d₁ d₂ r₃ is (d₁ - 1) + d₁(d₂ - 1) + d₁ d₂(d₃ - 1) = d₁ d₂ d₃ - 1.
- **Choice of Final Quotient (qₖ):** Since N = D qₖ + R, setting qₖ = 0 gives the **smallest non-negative number** Nₘᵢₙ = R. Any other valid number is N = D qₖ + Nₘᵢₙ for qₖ = 1, 2, 3, ...
- **Reversing the Order of Divisors:** Because D = d₁ d₂ d₃ is a multiple of every permutation of (d₁, d₂, d₃), adding any multiple of D does not alter any remainder when dividing successively by the reversed divisors. Hence, you can always set qₖ = 0 to find Nₘᵢₙ and divide Nₘᵢₙ successively in the new order!

### 3. Divisor–Quotient–Remainder Chain Problems
These problems relate the four components of Euclid's Division Lemma:

> **Dividend = (Divisor × Quotient) + Remainder, 0 ≤ Remainder < Divisor**

When given two ratios (e.g., "Divisor is m times Quotient and n times Remainder") plus one absolute value, convert all quantities into multiples of the given value and plug into the division identity.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Least Number / Ladder Shortcut:** To find the smallest number N in successive division by d₁, d₂, d₃ leaving remainders r₁, r₂, r₃, assume the final quotient q₃ = 0 (or 1 if a non-zero quotient is required) and build upwards:
   
> **q₂ = r₃, q₁ = d₂ q₂ + r₂, Nₘᵢₙ = d₁ q₁ + r₁**

2. **2-Divisor Direct Formula:** If a number is successively divided by d₁ and d₂ leaving r₁, r₂, the remainder on dividing by d₁ d₂ is d₁ r₂ + r₁.
3. **3-Divisor Direct Formula:** Remainder on dividing by d₁ d₂ d₃ is r₁ + d₁ r₂ + d₁ d₂ r₃.
4. **Divisor-Quotient-Remainder Chain:** Always anchor on the quantity whose numerical value is given, express the other two as multiples/fractions of it, and apply Dividend = D × Q + R.

**Common Student Traps & SSC Twists:**
- **Successive vs. Simultaneous Division:** Dividing a number by 4 and 5 *separately* is NOT the same as dividing *successively* by 4 and 5. In successive division, the second divisor divides the **quotient** of the first division, not the original number.
- **Reversing Divisors Trap:** When divisors are reversed (6, 5, 4 instead of 4, 5, 6), students often blindly reverse the remainders (4, 3, 2)—which is **wrong**! Always reconstruct Nₘᵢₙ first and then divide in the new order.
- **Zero-Quotient Confusion:** Choosing final quotient = 0 vs. 1 changes N, **but never changes** the remainders on reversing divisors or dividing by d₁ d₂ ... dₖ. Choosing 0 gives the fastest arithmetic unless the question specifies a multi-digit or positive final quotient.
- **Division Identity Validity:** Always ensure 0 ≤ R < D. If a problem says "divisor is 3 times quotient and 2 times remainder", verify R < D before finalizing.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** A number when successively divided by 5 and 7 leaves remainders 3 and 4 respectively. Find the remainder when the same number is divided by 35.

- **Basic Method:** Let the number be N and the successive quotients be q₁ and q₂.
1. On dividing N by 5, quotient is q₁ and remainder is 3:
   
> **N = 5q₁ + 3**

2. On dividing q₁ by 7, quotient is q₂ and remainder is 4:
   
> **q₁ = 7q₂ + 4**

3. Substitute q₁ into the equation for N:
   
> **N = 5(7q₂ + 4) + 3 = 35q₂ + 20 + 3 = 35q₂ + 23**

4. Since 35q₂ is completely divisible by 35 and 23 < 35, the remainder when N is divided by 35 is 23.
- **⚡ Exam Shortcut:** For two successive divisors d₁, d₂ with remainders r₁, r₂, the remainder on dividing by d₁ × d₂ is simply:

> **Remainder = d₁ r₂ + r₁**

Here, d₁ = 5, r₁ = 3, d₂ = 7, r₂ = 4:

> **Remainder = 5 × 4 + 3 = 20 + 3 = 23**
- **✅ Answer:** **23**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** A number when divided successively by 4, 5, and 6 leaves remainders 2, 3, and 4 respectively. What will be the remainders when the same number is successively divided by 6, 5, and 4?

- **Basic Method:** Let the number be N and successive quotients be q₁, q₂, q₃.
1. q₂ = 6q₃ + 4
2. q₁ = 5q₂ + 3 = 5(6q₃ + 4) + 3 = 30q₃ + 23
3. N = 4q₁ + 2 = 4(30q₃ + 23) + 2 = 120q₃ + 94
Since the final remainders do not depend on the choice of q₃, take the smallest non-negative integer q₃ = 0, giving N = 94.
Now divide 94 successively by 6, 5, and 4:
- 94 ÷ 6 ⇒ Quotient = 15, Remainder = 4
- 15 ÷ 5 ⇒ Quotient = 3, Remainder = 0
- 3 ÷ 4 ⇒ Quotient = 0, Remainder = 3
Thus, the remainders are 4, 0, 3.
- **⚡ Exam Shortcut:** Use the **Bottom-Up Ladder Method** starting with final quotient = 0:

> **{c|c} 4 & 94 ; \hline 5 & 23 → r₁ = 2 ; \hline 6 & 4 → r₂ = 3 ; \hline & 0 → r₃ = 4**

Steps upward: 6(0)+4 = 4 → 5(4)+3 = 23 → 4(23)+2 = 94.
Now perform Top-Down division on 94 by 6, 5, 4:
- 94 ÷ 6 → Q=15, R=4
- 15 ÷ 5 → Q=3, R=0
- 3 ÷ 4 → Q=0, R=3
Answer: 4, 0, 3 in under 12 seconds.
- **✅ Answer:** **4, 0, 3**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** In a division sum, the divisor is 10 times the quotient and 5 times the remainder. If the remainder is 46, what is the dividend?

- **Basic Method:** Let Divisor = D, Quotient = Q, Remainder = R.
Given:
- R = 46
- D = 5R = 5 × 46 = 230
- D = 10Q ⇒ 230 = 10Q ⇒ Q = 23
Check validity: R = 46 < D = 230 (valid).
By Euclid's Division Lemma:

> **Dividend = D × Q + R = 230 × 23 + 46**


> **= 5290 + 46 = 5336**
- **⚡ Exam Shortcut:** Express D and Q directly in terms of R = 46:
- D = 5R = 230, and Q = D/10 = 5R/10 = R/2 = 23.
- Factor R out of D × Q + R:
  
> **Dividend = 46(5 × 23 + 1) = 46 × 116**

- Mental multiplication: 46 × 100 + 46 × 16 = 4600 + 736 = 5336.
(Quick unit-digit sanity check: 230 × 23 + 46 ends in 0 + 6 = 6.)
- **✅ Answer:** **5336**

---

## Concept 13: Two-Digit & Three-Digit Number Formation / Digit Reversal Word Problems

### 📖 Theory & Core Formulas

In positional base-10 arithmetic, a multi-digit number is defined by the **place values** of its digits rather than their mere concatenation.

### 1. Place-Value Representation
- **Two-digit number** with tens digit x ∈ {1, 2, ..., 9} and units digit y ∈ {0, 1, ..., 9}:
  
> **N = 10x + y**

  Number formed by reversing (interchanging) its digits:
  
> **N_rev = 10y + x**

- **Three-digit number** with hundreds digit a ∈ {1, ..., 9}, tens digit b ∈ {0, ..., 9}, and units digit c ∈ {0, ..., 9}:
  
> **N = 100a + 10b + c**

  Reversed number:
  
> **N_rev = 100c + 10b + a**


### 2. Fundamental Identities of Digit Reversal
Adding or subtracting a number and its reverse eliminates complex variables immediately:

| Number Type | Sum (N + N_rev) | Difference (|N - N_rev|) | Key Property |
| :--- | :--- | :--- | :--- |
| **2-Digit** (10x + y) | 11(x + y) | 9|x - y| | Sum is always divisible by 11; Difference by 9 |
| **3-Digit** (100a + 10b + c) | 101(a + c) + 20b | 99|a - c| | Difference depends **only** on extreme digits and is always divisible by 99 (9 and 11) |

### 3. Why This Works
In a two-digit number, swapping x and y increases the units place by (x - y) and decreases the tens place by 10(x - y), causing a net change of 9(x - y). In a three-digit number, the tens digit b stays in the middle (10b - 10b = 0), so reversing digits leaves b untouched in the difference and changes the value strictly by 99(c - a).

### 4. Fraction-Style Digit Problems
When digits form a fraction N/D, remember that adding/subtracting k to the numerator or denominator follows standard algebraic translation: (x+k)/(y+m), whereas reversing a two-digit numerator changes it from 10x + y to 10y + x.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Two-Digit Sum/Difference Rules:**
   - Sum of digits = (N + N_rev)/11
   - Difference of digits = (|N - N_rev|)/9
2. **Three-Digit Reversal Rule:** The middle digit cancels out! |N - N_rev| = 99|a - c|, so |a - c| = Difference/99. (Note: 99 divides 198, 297, 396, 495, 594, 693, 792, 891.)
3. **Option Elimination:** For two-digit word problems, checking the 4 options against the digit conditions almost always takes under 5 seconds.

**Common Student Traps & SSC Twists:**
- **Writing xy instead of 10x + y:** Never represent a two-digit number as xy (which means x × y). Always use place value 10x + y.
- **Sign Error in Difference:** "When digits are reversed, the number *increases* by 396" means N_rev - N = 396 (so units digit > hundreds digit). If it *decreases*, then N - N_rev = 396.
- **"Difference between digits" Ambiguity:** If a question only states the difference is 54 without saying which number is larger, |x - y| = 6 is still unique, **but** the number itself is not unique (e.g., 71, 82, 93 or 17, 28, 39).
- **Zero Leading Digit:** After reversing, if the original units digit is 0 (say 40 → 04), the algebraic identity 9(x-y) still holds, though 04 is not a valid two-digit number if the problem says "a new two-digit number is formed".

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** The difference between a two-digit number and the number obtained by interchanging its digits is 54. What is the difference between the two digits of the number?

- **Basic Method:** Let the tens digit be x and the units digit be y.
- Original two-digit number = 10x + y.
- Number obtained by interchanging digits = 10y + x.
Given their difference is 54:

> **|(10x + y) - (10y + x)| = 54**


> **|9x - 9y| = 54 ⇒ 9|x - y| = 54 ⇒ |x - y| = 54/9 = 6**

Hence, the difference between the two digits is 6.
- **⚡ Exam Shortcut:** The difference between a two-digit number and its reverse is always 9 × |x - y|.

> **Difference of digits = (Difference of numbers)/9 = 54/9 = 6**
- **✅ Answer:** **6**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** A two-digit number is 4 times the sum of its digits and 2 times the product of its digits. Find the number.

- **Basic Method:** Let the two-digit number be 10x + y, where x ∈ {1,...,9} and y ∈ {0,...,9}.
1. Condition 1: Number is 4 times the sum of its digits:
   
> **10x + y = 4(x + y) ⇒ 10x + y = 4x + 4y ⇒ 6x = 3y ⇒ y = 2x**

2. Condition 2: Number is 2 times the product of its digits:
   
> **10x + y = 2xy**

   Substitute y = 2x:
   
> **10x + 2x = 2x(2x) ⇒ 12x = 4x²**

   Since x ≠ 0, divide by 4x:
   
> **x = 3 ⇒ y = 2(3) = 6**

Therefore, the number is 10(3) + 6 = 36.
Check: 4(3+6) = 36 and 2(3 × 6) = 36.
- **⚡ Exam Shortcut:** From 10x + y = 4(x + y), mentally get 6x = 3y ⇒ y = 2x.
Only four two-digit numbers satisfy y = 2x: **12, 24, 36, 48**.
Test Condition 2 (N = 2xy):
- 12: 2(1)(2) = 4 ≠ 12
- 24: 2(2)(4) = 16 ≠ 24
- 36: 2(3)(6) = 36 (Match!)
Answer: 36.
- **✅ Answer:** **36**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** The sum of the digits of a three-digit number is 15. When the digits of the number are reversed, the new number is 396 more than the original number. If the tens digit is 2 more than the hundreds digit, find the original number.

- **Basic Method:** Let the three-digit number be 100a + 10b + c, where a, c ≥ 1.
1. Reversed number is 100c + 10b + a. Given it is 396 more than the original:
   
> **(100c + 10b + a) - (100a + 10b + c) = 396**

   
> **99(c - a) = 396 ⇒ c - a = 4 ⇒ c = a + 4**

2. Given the tens digit b is 2 more than the hundreds digit a:
   
> **b = a + 2**

3. Given the sum of the three digits is 15:
   
> **a + b + c = 15**

   Substitute b = a + 2 and c = a + 4:
   
> **a + (a + 2) + (a + 4) = 15 ⇒ 3a + 6 = 15 ⇒ 3a = 9 ⇒ a = 3**

4. Thus b = 3 + 2 = 5 and c = 3 + 4 = 7.
The original number is 357.
Check: 753 - 357 = 396, and 3 + 5 + 7 = 15.
- **⚡ Exam Shortcut:** 1. Reversal difference of a 3-digit number is 99|c - a|, so c - a = 396/99 = 4.
2. Notice the three digits are a, a + 2, and a + 4 — an AP of 3 terms!
3. Middle digit = Average of the 3 digits = 15/3 = 5.
4. Thus the digits are 5 - 2 = 3, 5, and 5 + 2 = 7. Since reversed > original, c > a, so the number is 357.
- **✅ Answer:** **357**

---

## Concept 14: Arithmetic Progression (AP — nth term, Sum, Middle Term, Inserting AMs, Word Problems)

### 📖 Theory & Core Formulas

An **Arithmetic Progression (AP)** is a sequence of numbers in which the difference between any two consecutive terms is constant. This constant is called the **common difference (d)**.

> **AP: a, a + d, a + 2d, a + 3d, ...**

where a = T₁ is the first term and d = Tₙ - Tₙ₋₁ (which can be positive, negative, or zero).

### 1. Core Formulas
- **nth Term (General Term):**
  
> **Tₙ = a + (n - 1)d**

  - **nth term from the end** (when last term l is known): l - (n - 1)d.
- **Number of Terms (n):**
  
> **n = (l - a)/d + 1**

- **Sum of First n Terms (Sₙ):**
  
> **Sₙ = n/2[2a + (n - 1)d] = n/2(a + l)**

  Intuition (Gauss's pairing): Pair first + last, second + second-last, etc. Every pair has the identical sum (a + l), and there are n/2 such pairs.

### 2. Middle Term & Equidistant Property
In any finite AP of n terms:
- **Equidistant Sum Property:** T₁ + Tₙ = T₂ + Tₙ₋₁ = T₃ + Tₙ₋₂ = ... = a + l.
- **Middle Term(s):**
  - If n is **odd**, there is one middle term at position ((n + 1)/2), and its value equals the average of the entire AP:
    
> **T_mid = (a + l)/2 ⇒ Sₙ = n × T_mid**

  - If n is **even**, there are two middle terms at positions n/2 and (n/2 + 1), and their average equals (a + l)/2.

### 3. Arithmetic Mean (AM) & Inserting k AMs
- Single AM between a and b: A = (a + b)/2.
- If three numbers x, y, z are in AP, then 2y = x + z.
- **Inserting k Arithmetic Means** A₁, A₂, ..., Aₖ between a and b:
  The sequence a, A₁, A₂, ..., Aₖ, b forms an AP of (k + 2) terms, where b = Tₖ₊₂ = a + (k+1)d. Thus:
  
> **d = (b - a)/(k + 1), Aₘ = a + md (1 ≤ m ≤ k)**

  And the sum of all k inserted AMs is k × ((a + b)/2).

### 4. Smart Assumptions for Word Problems
To eliminate d when the sum of terms is given, choose symmetric terms:
- **3 terms in AP:** (a - d), a, (a + d) → Sum = 3a.
- **4 terms in AP:** (a - 3d), (a - d), (a + d), (a + 3d) → Common diff = 2d, Sum = 4a.
- **5 terms in AP:** (a - 2d), (a - d), a, (a + d), (a + 2d) → Sum = 5a.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Count of Terms:** n = (l - a)/d + 1. Never forget the +1!
2. **Sum via Average:** Sₙ = n × Average = n × ((First + Last)/2).
   - If n is **odd**, Average = Middle term T_(n+1)/2, so Sₙ = n × T_mid.
   - Conversely, if the sum of 5 consecutive AP terms is 150, the middle (3rd) term is instantly 150/5 = 30.
3. **Ratio of Sₙ → Ratio of Tₖ:** Put n = 2k - 1 directly into the sum ratio. (Reverse: to get ratio of Sₙ from ratio of Tₖ, put k = (n+1)/2.)
4. **Difference of Any Two Terms:** T_p - T_q = (p - q)d ⇒ d = (T_p - T_q)/(p - q).

**Common Student Traps & SSC Twists:**
- **Forgetting +1 in Counting Terms:** In "how many terms from 12 to 96", (96 - 12)/d gives the *gaps*, not the terms; you must add 1.
- **"Between A and B" vs. "From A to B":** "From 200 to 600" includes both endpoints; strictly "between 200 and 600" excludes 200 and 600 (unless "inclusive" is stated). Read phrasing carefully!
- **Negative Common Difference (d < 0):** In decreasing APs (e.g., 50, 46, 42, ...), when asked for the "maximum sum", add terms only until Tₙ ≥ 0; adding negative terms reduces the sum.
- **Even Number of AMs:** If k Arithmetic Means are inserted between a and b, there are k + 2 total terms in the AP, so d = (b - a)/(k + 1) (NOT (b-a)/k).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the 25th term and the sum of the first 25 terms of the arithmetic progression: 7, 11, 15, 19, ...

- **Basic Method:** Given AP: 7, 11, 15, 19, ...
Here, first term a = 7, common difference d = 11 - 7 = 4, and number of terms n = 25.
1. **25th term (T₂₅):**
   
> **T₂₅ = a + (n - 1)d = 7 + (25 - 1) × 4 = 7 + 24 × 4 = 7 + 96 = 103**

2. **Sum of first 25 terms (S₂₅):**
   
> **S₂₅ = n/2(a + l) = 25/2(7 + 103) = 25/2 × 110 = 25 × 55 = 1375**
- **⚡ Exam Shortcut:** 1. T₂₅ = 7 + 24 × 4 = 103.
2. For an **odd** number of terms (n = 25), Sum = n × Middle Term.
   The middle term is the ((25+1)/2)th = 13th term:
   
> **T₁₃ = 7 + 12 × 4 = 55**

   
> **S₂₅ = 25 × 55 = 1375**
- **✅ Answer:** **T_{25} = 103, S_{25} = 1375**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** How many numbers between 200 and 600 (both inclusive) are divisible by both 4 and 6? Also find their sum.

- **Basic Method:** A number divisible by both 4 and 6 must be divisible by LCM(4, 6) = 12.
1. Find the first multiple of 12 ≥ 200:
   200 ÷ 12 = 16 with remainder 8. Next multiple = 12 × 17 = 204.
2. Find the last multiple of 12 ≤ 600:
   600 ÷ 12 = 50 exactly, so l = 600.
3. The sequence is an AP: 204, 216, 228, ..., 600 with a = 204, d = 12, l = 600.
   Number of terms:
   
> **n = (l - a)/d + 1 = (600 - 204)/12 + 1 = 396/12 + 1 = 33 + 1 = 34**

4. Sum of these 34 terms:
   
> **S₃₄ = n/2(a + l) = 34/2(204 + 600) = 17 × 804 = 13668**
- **⚡ Exam Shortcut:** 1. LCM(4, 6) = 12.
2. Count of multiples from 200 to 600:
   
> **n = ⌊ 600/12 ⌋ - ⌊ 199/12 ⌋ = 50 - 16 = 34**

3. Average of AP = (First + Last)/2 = (204 + 600)/2 = 402.
4. Sum = n × Average = 34 × 402 = 13668.
- **✅ Answer:** **34 numbers; Sum = 13668**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** The ratio of the sums of the first n terms of two arithmetic progressions is (7n + 1) : (4n + 27). Find the ratio of their 9th terms.

- **Basic Method:** Let the two APs have first terms a₁, a₂ and common differences d₁, d₂.
Given the ratio of their sums of n terms:

> **Sₙ/(S'ₙ) = (n/2[2a₁ + (n - 1)d₁])/(n/2[2a₂ + (n - 1)d₂]) = (a₁ + ((n - 1)/2)d₁)/(a₂ + ((n - 1)/2)d₂) = (7n + 1)/(4n + 27)**

We need the ratio of their 9th terms:

> **T₉/(T'₉) = (a₁ + 8d₁)/(a₂ + 8d₂)**

Comparing the coefficients of d₁, d₂:

> **(n - 1)/2 = 8 ⇒ n - 1 = 16 ⇒ n = 17**

Substitute n = 17 into the given ratio:

> **T₉/(T'₉) = (7(17) + 1)/(4(17) + 27) = (119 + 1)/(68 + 27) = 120/95 = 24/19**

Hence, the required ratio is 24 : 19.
- **⚡ Exam Shortcut:** **SSC Golden Rule:** If Sₙ/(S'ₙ) = (An + B)/(Cn + D), then to find the ratio of their kth terms Tₖ/(T'ₖ), simply substitute **n = 2k - 1**.
Here k = 9 ⇒ n = 2(9) - 1 = 17.

> **T₉/(T'₉) = (7(17) + 1)/(4(17) + 27) = 120/95 = 24 : 19**

Solves a Tier-II algebra problem in 5 seconds!
- **✅ Answer:** **24 : 19**

---

## Concept 15: Geometric Progression (GP — nth term, Finite & Infinite GP Sum, Repeating Patterns)

### 📖 Theory & Core Formulas

A **Geometric Progression (GP)** is a sequence of non-zero numbers in which the ratio of any term to its preceding term is constant. This constant is called the **common ratio (r)**:

> **GP: a, ar, ar², ar³, ... (a ≠ 0, r ≠ 0)**


### 1. Core Formulas
- **nth Term:**
  
> **Tₙ = a rⁿ⁻¹**

- **Sum of First n Terms (Sₙ):**
  
> **Sₙ = (a(rⁿ - 1))/(r - 1), & if r > 1 ; [8pt] (a(1 - rⁿ))/(1 - r), & if r < 1, r ≠ 1 ; [6pt] n · a, & if r = 1**

- **Sum of an Infinite GP (S_∞):**
  When |r| < 1 (i.e., -1 < r < 1), rⁿ → 0 as n → ∞, giving:
  
> **S_∞ = a/(1 - r)**


### 2. Geometric Mean (GM) & Properties
- Single GM between two positive numbers a and b: G = √ab.
- If x, y, z are in GP, then y² = xz.
- **Equidistant Product Property:** In a finite GP, T₁ · Tₙ = T₂ · Tₙ₋₁ = ... = a · l.
- **Smart Assumptions (to cancel r when product is given):**
  - **3 terms in GP:** a/r, a, ar ⇒ Product = a³.
  - **4 terms in GP:** a/(r³), a/r, ar, ar³ ⇒ Product = a⁴.

### 3. Repeating Patterns & Infinite Geometry Applications
- **Repeating-Digit Series:** Sums like d + dd + ddd + ... or 0.d + 0.dd + 0.ddd + ... are solved by factoring d/9, turning 9, 99, 999, ... into (10¹ - 1), (10² - 1), (10³ - 1), ..., which splits into a clean GP plus a constant sum.
- **Infinite Bouncing Ball / Nested Polygons:** Each bounce or inscribed shape scales down by a constant factor r < 1, forming an infinite GP. Notice that for a ball dropped from height H rebounding to rH, the first drop is one-way (H), while all subsequent rebounds go both up and down (2rH + 2r²H + ...).

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Bouncing Ball / Repeated Decay:** Total distance = H((q+p)/(q-p)) when rebound ratio is p/q.
2. **Repeated-Digit Pattern (d + dd + ddd + ...):** Direct formula d/81(10ⁿ⁺¹ - 9n - 10), or in MCQs plug n = 1 and n = 2 to eliminate wrong options in 5 seconds.
3. **Recurring Decimals as Infinite GP:** 0.āb̄ = ab/99 directly comes from ab/100 + ab/10000 + ... = (ab/100)/(1 - 1/100) = ab/99.
4. **Infinite Exponential Product:** x^(1/a) · x^(1/a^2) · x^(1/a^3) ... ∞ = x^((1/a)/(1 - 1/a)) = x^(1/(a - 1)). (Example: 5^(1/2) · 5^(1/4) · 5^(1/8) ... ∞ = 5^(1/(2-1)) = 5.)

**Common Student Traps & SSC Twists:**
- **Checking |r| < 1 for S_∞:** The infinite sum formula a/(1 - r) works **only** when -1 < r < 1. Never apply it if |r| ≥ 1.
- **First Rebound Trap in Ball Problems:** The initial drop H occurs **once** (downward only), whereas every subsequent rebound height occurs **twice** (once going up, once coming down). Do not multiply H by 2!
- **Sign Alternation in Negative r:** If GP is 16, -8, 4, -2, ..., then r = -1/2, so 1 - r = 1 - (-1/2) = 3/2, NOT 1/2.
- **Number of Terms in a, ar, ..., arᵏ:** There are k + 1 terms, not k terms.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the 8th term and the sum of the first 6 terms of the geometric progression: 3, 6, 12, 24, ...

- **Basic Method:** Given GP: 3, 6, 12, 24, ...
Here, first term a = 3, common ratio r = 6/3 = 2.
1. **8th term (T₈):**
   
> **T₈ = a rⁿ⁻¹ = 3 × 2⁸⁻¹ = 3 × 2⁷ = 3 × 128 = 384**

2. **Sum of first 6 terms (S₆):**
   Since r > 1:
   
> **S₆ = a((rⁿ - 1)/(r - 1)) = 3((2⁶ - 1)/(2 - 1)) = 3 × (64 - 1) = 3 × 63 = 189**
- **⚡ Exam Shortcut:** For r = 2:
- Memorized power 2⁷ = 128 ⇒ T₈ = 3 × 128 = 384.
- For r = 2, Sₙ = a(2ⁿ - 1) = 3(64 - 1) = 189 (or note T₇ - T₁ = 192 - 3 = 189).
- **✅ Answer:** **T_8 = 384, S_6 = 189**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** A ball is dropped from a height of 120 m. After each bounce, it rebounds to 3/5 of its previous height. Find the total vertical distance travelled by the ball before coming to rest.

- **Basic Method:** The ball falls 120 m initially, rebounds to 120 × 3/5 = 72 m, falls 72 m, rebounds to 72 × 3/5 = 43.2 m, and so on indefinitely.
1. **Total downward distance:**
   
> **D_down = 120 + 120(3/5) + 120(3/5)² + ... = 120/(1 - 3/5) = 120/(2/5) = 300 m**

2. **Total upward (rebound) distance:**
   
> **D_up = 72 + 72(3/5) + 72(3/5)² + ... = 72/(1 - 3/5) = 72/(2/5) = 180 m**

3. **Total vertical distance:**
   
> **D_total = 300 + 180 = 480 m**
- **⚡ Exam Shortcut:** For a ball dropped from height H rebounding to fraction r = p/q of previous height:

> **Total Distance = H ((1 + r)/(1 - r)) = H ((q + p)/(q - p))**

Here H = 120 and p/q = 3/5:

> **D = 120 × ((5 + 3)/(5 - 3)) = 120 × 8/2 = 120 × 4 = 480 m**
- **✅ Answer:** **480 m**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the sum to n terms of the repeating-digit series: 7 + 77 + 777 + 7777 + ...

- **Basic Method:** Let Sₙ = 7 + 77 + 777 + ... (to n terms).
1. Factor out 7, then multiply and divide by 9 to convert digits into powers of 10:
   
> **Sₙ = 7/9(9 + 99 + 999 + ... to n terms)**

2. Rewrite each term as (10ᵏ - 1):
   
> **Sₙ = 7/9[(10 - 1) + (10² - 1) + (10³ - 1) + ... + (10ⁿ - 1)]**

3. Group the GP and the -1 terms separately:
   
> **Sₙ = 7/9[(10 + 10² + ... + 10ⁿ) - n]**

4. Sum the finite GP with a = 10, r = 10:
   
> **Sₙ = 7/9[(10(10ⁿ - 1))/(10 - 1) - n] = 7/9[(10ⁿ⁺¹ - 10 - 9n)/9] = 7/81(10ⁿ⁺¹ - 9n - 10)**
- **⚡ Exam Shortcut:** Memorize the base sum for d + dd + ddd + ... (n terms):

> **Sₙ = d/81(10ⁿ⁺¹ - 9n - 10)**

For d = 7: Sₙ = 7/81(10ⁿ⁺¹ - 9n - 10).
**Quick option check in MCQ:** Plug n = 1 (must give 7) and n = 2 (must give 7 + 77 = 84):
At n = 2: 7/81(1000 - 18 - 10) = 7/81(972) = 7 × 12 = 84. Verified!
- **✅ Answer:** **7/81(10ⁿ⁺¹ - 9n - 10)**

---

## Concept 16: Special Series Sums (Sum of n, n², n³, Odd/Even Sums & Telescoping Fraction Series)

### 📖 Theory & Core Formulas

Special series appear in almost every SSC Tier-I and Tier-II paper. Mastering the six core identities and the telescoping principle turns lengthy summations into mental math.

### 1. Power Sums of First n Natural Numbers
| Series | Formula | Quick Intuition / Note |
| :--- | :--- | :--- |
| 1 + 2 + 3 + ... + n | \displaystyle (n(n+1))/2 | AP with a=1, d=1, l=n |
| 1² + 2² + 3² + ... + n² | \displaystyle (n(n+1)(2n+1))/6 | Note: \sum₁¹⁰ k² = 385, \sum₁²⁰ k² = 2870 |
| 1³ + 2³ + 3³ + ... + n³ | \displaystyle [(n(n+1))/2]² | Always equals (∑ k)² |

### 2. Sums of First n Odd & Even Natural Numbers
- **First n odd numbers** (1 + 3 + 5 + ... + (2n-1)):
  
> **Sum = n² (where n = (Last odd number + 1)/2)**

  *Why:* Pairing from 1 upward adds consecutive L-shaped gnomons to build 1× 1, 2× 2, 3× 3, ... squares.
- **First n even numbers** (2 + 4 + 6 + ... + 2n):
  
> **Sum = n(n + 1) (where n = (Last even number)/2)**

  *Why:* Factor out 2: 2(1 + 2 + ... + n) = 2 · (n(n+1))/2 = n(n+1).

### 3. Alternating Sum of Squares & 1² + 3² + ...
- Sum of squares of **first n even** numbers: 2² + 4² + ... + (2n)² = 4∑ k² = (2n(n+1)(2n+1))/3.
- Sum of squares of odd numbers up to m (odd): compute \sum₁ᵐ k² - \sum_even < m k², or use (n(4n² - 1))/3 for the first n odd squares.

### 4. Telescoping Fraction Series (Cancellation Series)
When denominators are products of terms in an AP with common difference d:

> **1/(a₁ a₂) + 1/(a₂ a₃) + 1/(a₃ a₄) + ... + 1/(aₙ aₙ₊₁)**

where aₖ₊₁ - aₖ = d. Rewrite each term as:

> **1/(aₖ aₖ₊₁) = 1/d(1/aₖ - 1/(aₖ₊₁))**

Summing collapses every adjacent pair, leaving only the extreme boundary terms:

> **Sum = 1/d(1/a₁ - 1/(aₙ₊₁)) = n/(a₁ · aₙ₊₁)**

Similarly, for **3 factors** with step d:

> **1/(a₁ a₂ a₃) + ... + 1/(aₙ aₙ₊₁ aₙ₊₂) = 1/2d(1/(a₁ a₂) - 1/(aₙ₊₁ aₙ₊₂))**

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Telescoping 2-Factor Shortcut:** Sum = (Number of terms)/(First factor × Last factor) (works whenever consecutive terms share a factor and have constant gap d).
2. **Cube vs. Linear Sum Link:** Remember ∑ n³ = (∑ n)². If \sum₁ⁿ k = 55, then \sum₁ⁿ k³ = 55² = 3025 instantly!
3. **Odd Sum = Perfect Square:** Sum of first n odd numbers is n². If the last odd number is L, then n = (L + 1)/2, so sum = ((L+1)/2)².
4. **Alternating Squares:** (1² - 2²) + (3² - 4²) + ... + (19² - 20²) = -(1 + 2 + 3 + ... + 20) = -210 using a² - b² = (a-b)(a+b)!

**Common Student Traps & SSC Twists:**
- **Odd/Even Sum Confusion (n vs. Last Number):** In 1 + 3 + 5 + ... + 49, n is **NOT** 49; there are (49+1)/2 = 25 terms, so the sum is 25² = 625, not 49².
- **Series Not Starting from 1:** Never apply (n(n+1)(2n+1))/6 directly to 11² + ... + 20². Always compute \sum₁²⁰ - \sum₁¹⁰.
- **Missing First Term in Telescoping:** Sometimes SSC inserts a standalone term like 1/9 + 1/6 + 1/12 + 1/20 + .... Notice 1/9 does NOT fit 2× 3, 3× 4, 4× 5; keep 1/9 separate and telescope the rest (it often cancels with -1/9 at the end!).
- **Forgetting 1/d Outside:** In 1/(1× 4) + 1/(4× 7) + ..., the gap is 3, so you MUST multiply (1/first - 1/last) by 1/3.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the value of 11² + 12² + 13² + ... + 20².

- **Basic Method:** Rewrite the partial sum as the difference of two sums starting from 1:

> **S = (1² + 2² + ... + 20²) - (1² + 2² + ... + 10²)**

Using \sumₖ₌₁ⁿ k² = (n(n+1)(2n+1))/6:
1. For n = 20:
   
> **(20 × 21 × 41)/6 = 10 × 7 × 41 = 2870**

2. For n = 10:
   
> **(10 × 11 × 21)/6 = 5 × 11 × 7 = 385**

Subtract:

> **S = 2870 - 385 = 2485**
- **⚡ Exam Shortcut:** Keep standard benchmark values memorized for SSC:
- \sum₁¹⁰ k² = 385
- \sum₁²⁰ k² = 2870
Instantly subtract: 2870 - 385 = 2485.
- **✅ Answer:** **2485**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Evaluate: 1/(3 × 5) + 1/(5 × 7) + 1/(7 × 9) + ... + 1/(19 × 21).

- **Basic Method:** Notice the common difference between the two factors in every denominator is 5 - 3 = 2.
Multiply and divide each term by 2:

> **1/(3× 5) = 1/2(1/3 - 1/5), 1/(5× 7) = 1/2(1/5 - 1/7), ..., 1/(19× 21) = 1/2(1/19 - 1/21)**

Adding all terms, intermediate fractions cancel out (telescope):

> **S = 1/2[(1/3 - 1/5) + (1/5 - 1/7) + ... + (1/19 - 1/21)]**


> **S = 1/2(1/3 - 1/21) = 1/2 × (7 - 1)/21 = 1/2 × 6/21 = 1/7**
- **⚡ Exam Shortcut:** Two 3-second formulas (when factors chain continuously):
- **Method 1:** 1/Diff(1/(First Factor) - 1/(Last Factor)) = 1/2(1/3 - 1/21) = 1/7.
- **Method 2:** (Number of Terms)/(First Factor × Last Factor).
  Terms = (19 - 3)/2 + 1 = 9.
  
> **Sum = 9/(3 × 21) = 9/63 = 1/7**
- **✅ Answer:** **1/7**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the sum of the series: 1/(1× 2× 3) + 1/(2× 3× 4) + 1/(3× 4× 5) + ... + 1/(10× 11× 12).

- **Basic Method:** Split each 3-factor term using the difference between the largest and smallest factor (2):

> **1/(k(k+1)(k+2)) = 1/2[1/(k(k+1)) - 1/((k+1)(k+2))]**

Verify: ((k+2) - k)/(2k(k+1)(k+2)) = 1/(k(k+1)(k+2)).
Apply from k = 1 to k = 10:

> **S = 1/2[(1/(1× 2) - 1/(2× 3)) + (1/(2× 3) - 1/(3× 4)) + ... + (1/(10× 11) - 1/(11× 12))]**

All middle pairs cancel, leaving only the first and last blocks:

> **S = 1/2(1/(1 × 2) - 1/(11 × 12)) = 1/2(1/2 - 1/132) = 1/2 × (66 - 1)/132 = 65/264**
- **⚡ Exam Shortcut:** **Universal r-Factor Telescoping Formula:**
For r consecutive factors in the denominator, divide by (r - 1) × step and drop the last factor for the first term and the first factor for the last term:

> **Sum = 1/((3 - 1) × 1)(1/(First 2 factors) - 1/(Last 2 factors)) = 1/2(1/(1× 2) - 1/(11× 12)) = 1/2 × 65/132 = 65/264**
- **✅ Answer:** **65/264**

---

## Concept 17: Surds & Indices Laws and Comparing Surds/Powers (Largest/Smallest)

### 📖 Theory & Core Formulas

An **index** (exponent) counts repeated multiplication (aⁿ), whereas a **surd** is an irrational root of a positive rational number, written n√a = a^(1/n), where n is the **order** and a is the **radicand**.

### 1. Laws of Indices (a, b > 0)
1. **Product Law:** aᵐ × aⁿ = aᵐ⁺ⁿ
2. **Quotient Law:** (aᵐ)/(aⁿ) = aᵐ⁻ⁿ
3. **Power of a Power:** (aᵐ)ⁿ = aᵐⁿ = (aⁿ)ᵐ *(Note: without brackets, a^(m^n) = a^((m^n)))*
4. **Distributive over Product/Quotient:** (ab)ⁿ = aⁿ bⁿ and (a/b)ⁿ = (aⁿ)/(bⁿ)
5. **Zero & Negative Exponents:** a⁰ = 1 (a ≠ 0), a⁻ⁿ = 1/(aⁿ), (a/b)⁻ⁿ = (b/a)ⁿ
6. **Fractional Exponent:** a^(p/q) = q√(a^p) = (q√a)^p
7. **Equation Rule:** If aˣ = aʸ (with a > 0, a ≠ 1), then x = y. If aˣ = bˣ (with x ≠ 0 and a, b > 0), then a = b.

### 2. Laws of Surds
- n√a = a^(1/n) and (n√a)ⁿ = a
- n√ab = n√a · n√b and n√(a/b) = (n√a)/(n√b)
- m√(n√a) = mn√a = n√(m√a)
- **Like surds** have the exact same irrational factor (e.g., 3√5 and 7√5) and can be added/subtracted; **unlike surds** (√2 + √3) cannot be merged.

### 3. Comparing Surds & Powers (Why LCM/HCF Works)
- **Different root orders** (n√a, m√b): Since x \mapsto x^L (L > 0) is strictly increasing for positive numbers, raising all terms to L = LCM(n, m, ...) removes all fractional exponents without changing order.
- **Large integer powers** (a^P, b^Q): Taking the Hth root, where H = HCF(P, Q, ...), preserves inequality order and reduces exponents to small mental powers.
- **Sum/Difference of two square roots** (√a ± √b): Square both expressions (when positive) or rationalize the difference √a - √b = (a - b)/(√a + √b) to see immediately whether numerator or denominator governs size.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Comparing Surds (n√a):** Raise every term to power L = LCM of root orders, then compare integers.
2. **Comparing Huge Powers (2⁶⁰, 3⁴⁸, 4³⁶, 5²⁴):** Divide all exponents by their HCF! Here HCF(60, 48, 36, 24) = 12 ⇒ 2⁵, 3⁴, 4³, 5² = 32, 81, 64, 25.
3. **Comparing √a ± √b:**
   - **Same sum (a+b=k):** For √a + √b, **closer** numbers (larger ab) → **larger** value. For √a - √b, **wider** numbers (smaller ab) → **larger** value.
   - **Same difference (a-b=k):** √a - √b = k/(√a+√b), so **smaller** a, b → **larger** value! (E.g., √7-√5 > √13-√11.)
   - **Same product (ab=k):** For √a+√b, **wider** numbers (larger a+b) → **larger** value.

**Common Student Traps & SSC Twists:**
- **Power-Tower Parentheses Trap:** (2³)² = 2^(3× 2) = 2⁶ = 64, whereas 2^(3^2) = 2^((3^2)) = 2⁹ = 512 (evaluate top-down when there are no brackets!).
- **Negative Base & Even/Odd Power:** (-2)⁴ = +16, whereas -2⁴ = -(2⁴) = -16.
- **√(x²) = |x|, NOT x:** When x can be negative, √((-5)²) = +5, not -5. Also, √a · √b = √ab holds only when at least one of a, b ≥ 0.
- **Comparing Difference Surds Backward:** Many students think √101-√99 > √5-√3 because 101 > 5. Remember the gap shrinks as numbers grow: √5-√3 ≈ 0.504 while √101-√99 ≈ 0.100.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** If 2ˣ⁻¹ + 2ˣ⁺¹ = 320, find the value of x.

- **Basic Method:** Given: 2ˣ⁻¹ + 2ˣ⁺¹ = 320.
Using aᵐ⁺ⁿ = aᵐ · aⁿ, rewrite in terms of 2ˣ:

> **(2ˣ)/2 + 2 · 2ˣ = 320**

Factor out 2ˣ:

> **2ˣ(1/2 + 2) = 320 ⇒ 2ˣ · 5/2 = 320**


> **2ˣ = (320 × 2)/5 = 64 × 2 = 128**

Since 128 = 2⁷, we get 2ˣ = 2⁷ ⇒ x = 7.
Check: 2⁷⁻¹ + 2⁷⁺¹ = 2⁶ + 2⁸ = 64 + 256 = 320.
- **⚡ Exam Shortcut:** Factor out the **smallest** power 2ˣ⁻¹:

> **2ˣ⁻¹(1 + 2²) = 320 ⇒ 2ˣ⁻¹ × 5 = 320 ⇒ 2ˣ⁻¹ = 64 = 2⁶**


> **⇒ x - 1 = 6 ⇒ x = 7**
- **✅ Answer:** **x = 7**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Arrange the following surds in ascending order: 3√4, √3, 4√6, 6√15.

- **Basic Method:** Express each surd in exponential form:
- 3√4 = 4^(1/3)
- √3 = 3^(1/2)
- 4√6 = 6^(1/4)
- 6√15 = 15^(1/6)
Find the LCM of the root orders (denominators 3, 2, 4, 6): LCM(3, 2, 4, 6) = 12.
Convert every index to denominator 12:
- 4^(1/3) = 4^(4/12) = (4⁴)^(1/12) = 256^(1/12)
- 3^(1/2) = 3^(6/12) = (3⁶)^(1/12) = 729^(1/12)
- 6^(1/4) = 6^(3/12) = (6³)^(1/12) = 216^(1/12)
- 15^(1/6) = 15^(2/12) = (15²)^(1/12) = 225^(1/12)
Comparing the bases inside the 12th root:

> **216 < 225 < 256 < 729**

Therefore:

> **4√6 < 6√15 < 3√4 < √3**
- **⚡ Exam Shortcut:** Raise all four numbers directly to power LCM(3,2,4,6) = 12:
- (3√4)¹² = 4⁴ = 256
- (√3)¹² = 3⁶ = 729
- (4√6)¹² = 6³ = 216
- (6√15)¹² = 15² = 225
Order of 12th powers: 216 < 225 < 256 < 729 ⇒ 4√6 < 6√15 < 3√4 < √3.
- **✅ Answer:** **4√6 < 6√15 < 3√4 < √3**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Which is the largest among √11 + √5, √14 + √2, √8 + √8, and √10 + √6?

- **Basic Method:** Since all four expressions are positive, comparing them is equivalent to comparing their squares.
Using (√a + √b)² = a + b + 2√ab:
1. (√11 + √5)² = 11 + 5 + 2√55 = 16 + 2√55
2. (√14 + √2)² = 14 + 2 + 2√28 = 16 + 2√28
3. (√8 + √8)² = 8 + 8 + 2√64 = 16 + 2√64
4. (√10 + √6)² = 10 + 6 + 2√60 = 16 + 2√60
All four have the same constant part 16, so the largest is the one with the largest product ab:

> **28 < 55 < 60 < 64**

Hence, √8 + √8 (i.e., 4√2) is the largest.
- **⚡ Exam Shortcut:** **Constant-Sum Rule (a + b = const):**
- For √a + √b: **Larger product ab ⇒ Larger sum** (closest pair wins!).
Products: 11× 5 = 55, 14× 2 = 28, 8× 8 = 64, 10× 6 = 60.
Max product = 64 ⇒ √8 + √8 is largest in 3 seconds!
*(Note: For √a - √b with a - b = const, **smaller** numbers give a **larger** difference!)*
- **✅ Answer:** **√8 + √8**

---

## Concept 18: Rationalization & Nested/Double Square Roots (√(a ± 2√b))

### 📖 Theory & Core Formulas

### 1. Rationalization of Surds
**Rationalization** eliminates irrational radicals from the denominator by multiplying numerator and denominator by a **rationalizing factor (conjugate)**.
- For 1/(√a), multiply by (√a)/(√a) ⇒ (√a)/a.
- For 1/(√a ± √b), the conjugate is √a ∓ √b, using (A+B)(A-B) = A² - B²:
  
> **1/(√a + √b) = (√a - √b)/(a - b), 1/(√a - √b) = (√a + √b)/(a - b)**

- **Golden SSC Case (a - b = 1):** Whenever the squares of the two terms differ by 1 (e.g., 3 and 2√2, since 9 - 8 = 1; or 7 and 4√3, since 49 - 48 = 1), the reciprocal is simply the conjugate:
  
> **1/(3 + 2√2) = 3 - 2√2**


### 2. Nested / Double Square Roots: √(a ± 2√b)
Look at the algebraic expansion of (√x ± √y)² for x > y > 0:

> **(√x ± √y)² = (x + y) ± 2√xy**

Taking the positive square root of both sides:

> **√((x + y) ± 2√xy) = √x ± √y (x > y)**

**Step-by-step rule to simplify √(a ± c√d):**
1. Force the coefficient of the inner radical to be **2**:
   - If c = 2k (even): push k inside as 2√(k² d).
   - If c = 1 (e.g., √(4 + √15)): multiply inside by 2/2 to get (√(2a ± 2√d))/(√2).
   - If c is odd > 1 (e.g., 3√5): push c inside as √45 and then multiply/divide by 2.
2. Find two positive numbers x > y such that **x + y = a** and **x · y = b** (where b is inside √b).
3. Write the answer directly as √x + √y (for +) or √x - √y (for -), ensuring the larger root comes first.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Conjugate Flip when a - b = 1:** 1/(√a ± √b) = √a ∓ √b immediately! For example, 1/(7 + 4√3) = 7 - 4√3 because 7² - (4√3)² = 49 - 48 = 1.
2. **Missing `2` in √(a ± √b):** Multiply and divide inside the root by 2:
   
> **√(a ± √b) = (√(2a ± 2√b))/(√2)**

3. **Excess Factor in √(a ± 2k√c):** Push k inside the radical as k², i.e., 2k√c = 2√(k² c), or test (k + √c)² directly!
4. **Sum/Difference of Reciprocal Conjugates:** If x = √a + √b with a - b = 1, then 1/x = √a - √b, so x + 1/x = 2√a and x - 1/x = 2√b.

**Common Student Traps & SSC Twists:**
- **Negative Square Root Trap (√(a - 2√b)):** Always put the **larger** root first! √(12 - 2√35) = √7 - √5 (positive), NEVER √5 - √7 (negative), because the principal square root √(·) is always ≥ 0.
- **Forgetting Coefficient `2`:** In √(7 + 4√3), students try to find x+y=7, xy=3—wrong! You must rewrite 4√3 = 2√12 so the factor outside the inner root is strictly 2.
- **Sign Flip in Telescoping Rationalization:** In -1/(√8-√7), the minus sign applies to the *entire* rationalized result -(√8+√7) = -√8-√7, not -√8+√7. Always keep brackets until signs are distributed.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Evaluate √(12 + 2√35).

- **Basic Method:** We want to write 12 + 2√35 in the form (√x + √y)² = (x + y) + 2√xy.
Comparing terms:
- x + y = 12
- xy = 35
By inspection (or solving t² - 12t + 35 = 0), the two numbers are 7 and 5 (since 7 + 5 = 12 and 7 × 5 = 35).
Therefore:

> **√(12 + 2√35) = √((√7 + √5)²) = √7 + √5**
- **⚡ Exam Shortcut:** Spot the standard √(a + 2√b) form!
Split 35 into two factors adding to 12: 7 × 5 = 35 and 7 + 5 = 12.
Write directly: √7 + √5. (Takes 2 seconds!)
- **✅ Answer:** **√7 + √5**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the value of 1/(√9 - √8) - 1/(√8 - √7) + 1/(√7 - √6) - 1/(√6 - √5) + 1/(√5 - √4).

- **Basic Method:** Rationalize each fraction by multiplying numerator and denominator by its conjugate (√n + √(n-1)):
- 1/(√9 - √8) = (√9 + √8)/(9 - 8) = √9 + √8
- 1/(√8 - √7) = √8 + √7
- 1/(√7 - √6) = √7 + √6
- 1/(√6 - √5) = √6 + √5
- 1/(√5 - √4) = √5 + √4
Substitute back with the alternating signs:

> **(√9 + √8) - (√8 + √7) + (√7 + √6) - (√6 + √5) + (√5 + √4)**

All middle radicals cancel:

> **= √9 + √4 = 3 + 2 = 5**
- **⚡ Exam Shortcut:** Whenever consecutive denominators have difference 1 and signs alternate (+ - + - +):
Every fraction flips sign in denominator to + and middle terms cancel.
Result is simply Largest term + Smallest term:

> **√9 + √4 = 3 + 2 = 5**
- **✅ Answer:** **5**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Simplify: √(-√3 + √(3 + 8√(7 + 4√3))).

- **Basic Method:** Evaluate from the **innermost** nested radical outward:
1. Innermost root: √(7 + 4√3).
   Rewrite 4√3 as 2√(4 × 3) = 2√12:
   
> **√(7 + 2√12) = √4 + √3 = 2 + √3 (since 4+3=7, 4× 3=12)**

2. Substitute into the middle root:
   
> **√(3 + 8(2 + √3)) = √(3 + 16 + 8√3) = √(19 + 8√3)**

   Rewrite 8√3 = 2 × 4√3 = 2√(16 × 3) = 2√48:
   
> **√(19 + 2√48) = √16 + √3 = 4 + √3 (since 16+3=19, 16× 3=48)**

3. Substitute into the outermost root:
   
> **√(-√3 + (4 + √3)) = √4 = 2**
- **⚡ Exam Shortcut:** Work inside-out using (p + q√r)² mental splitting:
1. 7 + 4√3: split 4 as 2× 2 → 2² + (√3)² = 4 + 3 = 7 ⇒ 2 + √3.
2. 3 + 8(2 + √3) = 19 + 8√3: split 8 as 2× 4 → 4² + (√3)² = 16 + 3 = 19 ⇒ 4 + √3.
3. -√3 + 4 + √3 = 4 ⇒ √4 = 2.
Total time: under 15 seconds!
- **✅ Answer:** **2**

---

## Concept 19: BODMAS, Vinculum (Bar Bracket) & Continued Fraction Ladders

### 📖 Theory & Core Formulas

### 1. The VBODMAS Priority Hierarchy
Mathematical expressions must be simplified in strict operator-precedence order:
1. **V — Vinculum (Bar Bracket):** bar(a - b) acts exactly like (a - b). Any sign immediately before the bar lies *outside* the group.
2. **B — Brackets:** Innermost to outermost: Round `( )` → Curly `{ }` → Square `[ ]`.
3. **O — Of (and Orders/Exponents):** `a of b` means a × b, **evaluated before division** (÷).
4. **D & M — Division & Multiplication:** Equal priority; evaluate strictly **left to right**. (In chained division a ÷ b ÷ c, compute (a ÷ b) ÷ c = a/bc.)
5. **A & S — Addition & Subtraction:** Equal priority; evaluate **left to right**.

### 2. Continued Fraction Ladders (Langda Bhinn)
A continued fraction has the nested form:

> **x = a₀ + n₁/(a₁ + n₂/(a₂ + n₃/a₃))**

Two classic SSC formats exist:
1. **Forward Evaluation (Find the value):** Always simplify from the **deepest (bottom) fraction upward**, taking LCM at each step and flipping when dividing by a fraction: 1/(p/q) = q/p.
   - **Tabular/Chain Shortcut (when all numerators = 1):** Write the deepest fraction 1/a₃ as [1, a₃] and move upward along integers a₂, a₁, a₀ using New = (Current × aᵢ) + Previous.
2. **Reverse Extraction (Find a, b, c, d from p/q):** Invert if p < q, then repeatedly apply Euclid's division (qₖ and remainder) just like finding the HCF. Every integer quotient reveals one variable a, b, c, d in exact top-to-bottom order.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Block Splitting at + and -:** Top-level `+` and `-` (outside brackets/vinculum) split a huge simplification expression into independent mini-problems you can compute in parallel.
2. **Continued Fraction Ladder (Evaluating Bottom-Up):** For 1 + 1/(1 + 1/(1 + 2/3)), write the last fraction's numerator and denominator [2, 3] and step leftwards: 3 × 1 + 2 = 5, 5 × 1 + 3 = 8, 8 × 1 + 5 = 13 ⇒ 13/8.
3. **Unknowns a, b, c, d in Continued Fraction:** Use HCF-style successive division on the fraction; the quotients *are* a, b, c, d in order!

**Common Student Traps & SSC Twists:**
- **Vinculum Minus-Sign Trap:** In 8 - bar(6 - 3), the minus sign is **outside** the vinculum! Treat bar(6 - 3) as (6 - 3) = 3, giving 8 - 3 = 5. Never read it as 8 - 6 - 3 = -1!
- **"`of`" vs. "`÷`" Trap:** In `72 ÷ 9 of 2`, `of` has **strictly higher priority** than `÷` (unlike ordinary `×`). So `72 ÷ 9 of 2` = 72 ÷ 18 = 4, whereas `72 ÷ 9 × 2` = 8 × 2 = 16!
- **Chained Division Trap:** `48 ÷ 6 ÷ 2` is evaluated **left-to-right** as (48 ÷ 6) ÷ 2 = 4, NOT 48 ÷ (6 ÷ 2) = 16. Equivalently, 48/(6 × 2) = 4.
- **Reciprocal Direction in Continued Fractions:** Notice whether the ladder starts with 1/(a + ...) (fraction < 1, so invert first!) or a + 1/(b + ...) (fraction > 1). If the numerator is smaller than the denominator and there is no outer `1 / (...)`, then a = 0.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Simplify: 18 - [6 - {4 - (8 - bar(6 - 3))}]

- **Basic Method:** Evaluate strictly from the innermost grouping symbol outward, starting with the vinculum (bar bracket):
1. Vinculum: bar(6 - 3) = 3
2. Round brackets: (8 - 3) = 5
3. Curly braces: {4 - 5} = -1
4. Square brackets: [6 - (-1)] = 6 + 1 = 7
5. Final subtraction: 18 - 7 = 11.
- **⚡ Exam Shortcut:** Notice the sign before 6̄-̄3̄ is -: treat 6̄-̄3̄ as (6-3)=3, NOT -6-3.
Read inside-out mentally: 3 → 8-3=5 → 4-5=-1 → 6-(-1)=7 → 18-7=11.
- **✅ Answer:** **11**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Simplify: 72 ÷ 9 of 2 + [15 - (12 - bar(7 - 4))] × 3.

- **Basic Method:** Follow **VBODMAS** priority (`Vinculum` → `Brackets` → `Of` → `Division/Multiplication` → `Addition/Subtraction`):
1. Vinculum: bar(7 - 4) = 3
2. Round bracket: 12 - 3 = 9
3. Square bracket: 15 - 9 = 6
   Expression becomes: 72 ÷ 9 of 2 + 6 × 3
4. **Of** (must be done *before* ÷): 9 of 2 = 9 × 2 = 18
   Expression becomes: 72 ÷ 18 + 6 × 3
5. Division and Multiplication (left-to-right):
   72 ÷ 18 = 4 and 6 × 3 = 18
6. Addition: 4 + 18 = 22.
- **⚡ Exam Shortcut:** Split into two independent blocks at the `+` sign:
- Left block: `of` binds tighter than `÷` ⇒ 72 ÷ (9 × 2) = 72 ÷ 18 = 4.
- Right block: 7̄-̄4̄=3 → 12-3=9 → 15-9=6 → 6× 3 = 18.
Total = 4 + 18 = 22.
- **✅ Answer:** **22**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** If 1/(a + 1/(b + 1/(c + 1/d))) = 17/60, where a, b, c, d are positive integers, find the value of a × b × c × d.

- **Basic Method:** Take the reciprocal of both sides to isolate a:

> **a + 1/(b + 1/(c + 1/d)) = 60/17**

Perform step-by-step integer division (Euclidean algorithm):
1. 60 ÷ 17 = 3 with remainder 9:
   
> **60/17 = 3 + 9/17 = 3 + 1/(17/9) ⇒ a = 3**

2. 17 ÷ 9 = 1 with remainder 8:
   
> **17/9 = 1 + 8/9 = 1 + 1/(9/8) ⇒ b = 1**

3. 9 ÷ 8 = 1 with remainder 1:
   
> **9/8 = 1 + 1/8 ⇒ c = 1, d = 8**

Check: 3 + 1/(1 + 1/(1 + 1/8)) = 3 + 1/(1 + 8/9) = 3 + 9/17 = 60/17 (reciprocal = 17/60).
Therefore:

> **a × b × c × d = 3 × 1 × 1 × 8 = 24**
- **⚡ Exam Shortcut:** Run **Successive HCF-style Division** on the larger number (60) by the smaller (17):
- 60 ÷ 17 → Q₁ = 3, R = 9
- 17 ÷ 9 → Q₂ = 1, R = 8
- 9 ÷ 8 → Q₃ = 1, R = 1
- 8 ÷ 1 → Q₄ = 8, R = 0
The quotients give a, b, c, d = 3, 1, 1, 8 directly!
Product = 3 × 1 × 1 × 8 = 24.
- **✅ Answer:** **24**

---

## Concept 20: Squares, Square Roots, Cubes, Cube Roots & Nearest Perfect Square/Cube Adjustments

### 📖 Theory & Core Formulas

### 1. Properties of Perfect Squares (n²)
- **Unit Digit Table:**
  | Unit digit of n | 0 | 1, 9 | 2, 8 | 3, 7 | 4, 6 | 5 |
  | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
  | Unit digit of n² | 0 | 1 | 4 | 9 | 6 | 5 |
- **Disqualification Tests:** A number **cannot** be a perfect square if:
  1. It ends in 2, 3, 7, or 8.
  2. It ends in an odd number of trailing zeros.
  3. Its digital root is 2, 3, 5, 6, or 8 (valid digital roots are only 1, 4, 7, 9).
  4. Its tens digit is odd, EXCEPT when the units digit is 6 (in which case the tens digit *must* be odd, e.g., 16, 36, 196, 256).
  5. It ends in 5 without ending in 25.

### 2. Properties of Perfect Cubes (n³)
- Every unit digit 0–9 produces a **unique** cube unit digit:
  0→ 0, 1→ 1, 2→ 8, 3→ 7, 4→ 4, 5→ 5, 6→ 6, 7→ 3, 8→ 2, 9→ 9.
- Trailing zeros in a perfect cube are always a multiple of 3.

### 3. Making a Number a Perfect Square or Cube
- **By Multiplication or Division:** Prime factorize N = p₁^(e₁) p₂^(e₂) ....
  - For a **perfect square**, every exponent eᵢ must be **even** (multiple of 2). Multiply or divide by the missing/excess odd-power primes.
  - For a **perfect cube**, every exponent eᵢ must be a **multiple of 3**. Multiply by pᵢ^((3 - eᵢ mod 3)) or divide by pᵢ^((eᵢ mod 3)).
- **By Addition or Subtraction:**
  - Estimate or use long division to bracket N between k² < N < (k+1)² (or k³ < N < (k+1)³).
  - Least to subtract = N - k²; Least to add = (k+1)² - N.

### 4. Decimal Roots Rule
If x has d decimal places, then:
- √x has d/2 decimal places (d must be even).
- 3√x has d/3 decimal places (d must be a multiple of 3).

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Last-Digit Elimination for Perfect Squares:** A perfect square NEVER ends in **2, 3, 7, 8** or an **odd number of zeros**. Also, its **digital root** (sum of digits reduced to 1 digit) can ONLY be **1, 4, 7, or 9**!
2. **Estimation of Cube Root (up to 6 digits):** Pair the last 3 digits. The last digit uniquely determines the units digit of the cube root (0→ 0, 1→ 1, 4→ 4, 5→ 5, 6→ 6, 9→ 9; and **2 rightarrow 8, 3 rightarrow 7**). The remaining leading digits give the tens digit directly from 1³ to 9³.
3. **Nearest Perfect Square:** If N lies between k² and (k+1)²:
   - Least to **subtract** = N - k² (the long-division remainder).
   - Least to **add** = (k+1)² - N.
4. **Consecutive Product + 1:** n(n+1)(n+2)(n+3) + 1 = (n² + 3n + 1)², and a · (a + 2) + 1 = (a + 1)²!

**Common Student Traps & SSC Twists:**
- **Cube Root Unit-Digit Swap:** Unlike squares (which can have two possible unit digits, e.g., 4 or 6 for ending in 6), cube roots have a **unique** unit digit—never forget that 2 rightarrow 8 and 3 rightarrow 7 swap!
- **Add vs. Subtract vs. Multiply/Divide:**
  - "Multiply/Divide to make a square/cube" ⇒ use **Prime Factorization** (make exponents multiples of 2 or 3).
  - "Add/Subtract to make a square/cube" ⇒ use **Long Division / Nearest Benchmark** (prime factorization does NOT work for addition/subtraction!).
- **Decimal Alignment:** In 3√(0.000729), 6 decimal places become **2** decimal places (0.09), NOT 3 decimal places (0.009). Always divide the decimal-place count by 2 for √( ) and by 3 for 3√( ).
- **Minimum of 4-Digit / Maximum of 5-Digit Squares:** Memorize 31² = 961, 32² = 1024 (smallest 4-digit square), 99² = 9801 (largest 4-digit), 100² = 10000 (smallest 5-digit), 316² = 99856 (largest 5-digit).

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Find the smallest positive integer that must be multiplied by 540 to make it a perfect cube, and also find the cube root of the resulting number.

- **Basic Method:** Factorize 540 into primes:

> **540 = 54 × 10 = (2 × 27) × (2 × 5) = 2² × 3³ × 5¹**

For a number to be a perfect cube, the exponent of every prime factor must be a multiple of 3:
- Exponent of 2 is 2 ⇒ needs 2¹ more.
- Exponent of 3 is 3 ⇒ already a multiple of 3.
- Exponent of 5 is 1 ⇒ needs 5² more.
1. Smallest multiplier = 2¹ × 5² = 2 × 25 = 50.
2. Resulting perfect cube = 540 × 50 = 27000 = 2³ × 3³ × 5³.
3. Cube root = 2 × 3 × 5 = 30.
- **⚡ Exam Shortcut:** Spot 540 = 27 × 20 = 3³ × (2² × 5) mentally.
- 3³ is already a cube; (2² × 5) needs (2 × 5²) = 50 to reach 2³ × 5³ = 10³.
- Multiplier = 50; Cube root = 3 × 10 = 30.
- **✅ Answer:** **Multiplier = 50; Cube root = 30**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** Find the least positive integer that must be added to 6412 to make it a perfect square. Also find the square root of the resulting perfect square.

- **Basic Method:** Perform the long-division square root on 6412 (pair digits from right: `64 | 12`):
1. Largest square ≤ 64 is 8² = 64, remainder = 0. Bring down `12`.
2. Double the quotient: 2 × 8 = 16. Now 16\_ × \_ ≤ 12: only 0 fits (160 × 0 = 0), leaving quotient 80 and remainder 12.
3. Thus 80² = 6400 < 6412. The very next perfect square is 81²:
   
> **81² = 6561**

4. Least number to be added = 6561 - 6412 = 149.
5. Square root of the resulting square = 81.
- **⚡ Exam Shortcut:** Anchor on the nearest round square: 80² = 6400.
Since 6412 > 6400, the next square is 81².
Use (n+1)² = n² + 2n + 1:

> **81² = 6400 + 2(80) + 1 = 6561**

Number to add = 6561 - 6412 = 149; Square root = 81.
- **✅ Answer:** **149; Square root = 81**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** Find the value of √(0.000441) + 3√(0.000729) - √(0.000009).

- **Basic Method:** Convert each decimal into integer × 10⁻ᵏ:
1. 0.000441 = 441 × 10⁻⁶ (6 decimal places):
   
> **√(0.000441) = √441 × 10^(-6/2) = 21 × 10⁻³ = 0.021**

2. 0.000729 = 729 × 10⁻⁶ (6 decimal places):
   
> **3√(0.000729) = 3√729 × 10^(-6/3) = 9 × 10⁻² = 0.09**

3. 0.000009 = 9 × 10⁻⁶ (6 decimal places):
   
> **√(0.000009) = √9 × 10^(-6/2) = 3 × 10⁻³ = 0.003**

Combine carefully aligning decimal points:

> **0.021 + 0.090 - 0.003 = 0.111 - 0.003 = 0.108**
- **⚡ Exam Shortcut:** **Decimal-Place Halving/Thirding Rule:**
- Square root halves decimal places: 6 places → 3 places: 21 → 0.021, and 3 → 0.003.
- Cube root divides decimal places by 3: 6 places → 2 places: 9 → 0.09.
Compute: 0.021 + 0.090 - 0.003 = 0.108.
- **✅ Answer:** **0.108**

---

## Concept 21: Number of Digits Used in Book Page Numbering & Base Conversions (Binary <-> Decimal)

### 📖 Theory & Core Formulas

### 1. Book Page Numbering (Counting Digits)
To count the total digits printed from page 1 to page N, partition the pages by their digit length:
- **1-digit pages (1 to 9):** 9 pages × 1 = 9 digits.
- **2-digit pages (10 to 99):** 90 pages × 2 = 180 digits. (Cumulative up to 99: **189 digits**.)
- **3-digit pages (100 to 999):** 900 pages × 3 = 2700 digits. (Cumulative up to 999: **2889 digits**.)
- **4-digit pages (1000 to 9999):** 9000 pages × 4 = 36000 digits. (Cumulative up to 9999: **38889 digits**.)

**Why the Shortcut Formulas (kN - ...) Work:**
Suppose N has 3 digits. If every page 1... N used 3 digits, we would print 3N digits. However, the 9 single-digit pages saved 2 digits each (18 saved) and the 90 two-digit pages saved 1 digit each (90 saved). Subtracting the saved digits gives 3N - (18 + 90) = 3N - 108. Similarly, for k digits:

> **Total Digits = kN - 11... 1 (k-1)0 + wait? Let's write cleanly: kN - (9 + 99 + ... + 99... 9 (k-1))**

Check: k=2 ⇒ 2N - 9; k=3 ⇒ 3N - (9 + 99) = 3N - 108; k=4 ⇒ 4N - (9 + 99 + 999) = 4N - 1107.

### 2. Number Base Systems (Binary rightarrow Decimal)
- **Decimal (Base 10):** Uses digits {0,1,...,9} with place values 10⁰, 10¹, 10², ...
- **Binary (Base 2):** Uses bits {0,1} with place values 2⁰, 2¹, 2², 2³, ... (1, 2, 4, 8, 16, 32, 64, ...).
- **Decimal → Binary:** Repeatedly divide the integer by 2, recording each remainder (0 or 1), until the quotient reaches 0. Read the remainders **from bottom to top**.
- **Binary → Decimal:** Multiply each bit bᵢ by 2^i (counting i = 0 from the rightmost bit) and sum:
  
> **(bₖ ... b₁ b₀)₂ = \sumᵢ₌₀ᵏ bᵢ 2^i**

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Book Page Numbering Direct Formulas (Pages 1 to N):**
   - 1-digit (1 ≤ N ≤ 9): N
   - 2-digit (10 ≤ N ≤ 99): **2N - 9**
   - 3-digit (100 ≤ N ≤ 999): **3N - 108**
   - 4-digit (1000 ≤ N ≤ 9999): **4N - 1107**
   *(Memorize milestones: 99 → 189, 999 → 2889, 9999 → 38889.)*
2. **Binary rightarrow Decimal without Division:** Use powers of 2 (`1, 2, 4, 8, 16, 32, 64, 128, 256`) and decompose greedily from the largest power ≤ N.
3. **All-1s Binary Trick:** 111... 1 (k ones)₂ = 2ᵏ - 1. (E.g., 11111₂ = 2⁵ - 1 = 31.)

**Common Student Traps & SSC Twists:**
- **Forgetting +1 in Page Ranges:** The number of pages from 100 to 365 is 365 - 100 + 1 = 266, NOT 265.
- **Specific Digit Frequency vs. Total Digits:** Don't confuse "total digits used" with "how many times the digit 5 is printed". (Each non-zero digit 1–9 appears 20 times in 1–100, and 300 times in 1–999.)
- **Reading Binary Remainders Backward:** In decimal-to-binary division by 2, the *first* remainder is the **units bit** (rightmost), and the *last* remainder is the **leftmost** bit. Reading top-to-bottom reverses the number!
- **Fractional Binary Conversion:** For (0.625)₁₀ to binary, **multiply** by 2 repeatedly and take integer parts top-to-bottom: 0.625× 2 = 1.25 → 0.25× 2 = 0.5 → 0.5× 2 = 1.0 ⇒ (0.101)₂.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** Convert the decimal number (75)₁₀ into binary, and convert the binary number (101101)₂ into decimal.

- **Basic Method:** **Part 1: Decimal (75)₁₀ to Binary**
Divide repeatedly by 2 and record remainders:
- 75 ÷ 2 = 37, Remainder = 1
- 37 ÷ 2 = 18, Remainder = 1
- 18 ÷ 2 = 9, Remainder = 0
- 9 ÷ 2 = 4, Remainder = 1
- 4 ÷ 2 = 2, Remainder = 0
- 2 ÷ 2 = 1, Remainder = 0
- 1 ÷ 2 = 0, Remainder = 1
Read remainders **bottom-to-top**: (1001011)₂.

**Part 2: Binary (101101)₂ to Decimal**
Multiply each bit by its positional power of 2 (from 2⁰ on the right to 2⁵ on the left):

> **1· 2⁵ + 0· 2⁴ + 1· 2³ + 1· 2² + 0· 2¹ + 1· 2⁰**


> **= 32 + 0 + 8 + 4 + 0 + 1 = (45)₁₀**
- **⚡ Exam Shortcut:** Use the **8-4-2-1 Power-of-2 Strip** (`64 32 16 8 4 2 1`):
- For 75: 75 = 64 + 8 + 2 + 1 ⇒ turn ON bits `64, 8, 2, 1` ⇒ **`1 0 0 1 0 1 1`**.
- For `101101` (6 bits from `32` down to `1`): sum the ON weights = 32 + 8 + 4 + 1 = 45.
- **✅ Answer:** **(75)_{10} = (1001011)_2; (101101)_2 = (45)_{10}**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** How many total digits (keystrokes) are required to number the pages of a book containing 365 pages from 1 to 365?

- **Basic Method:** Count the pages grouped by number of digits:
1. **1-digit pages (1 to 9):**
   Count = 9 pages ⇒ 9 × 1 = 9 digits.
2. **2-digit pages (10 to 99):**
   Count = 99 - 10 + 1 = 90 pages ⇒ 90 × 2 = 180 digits.
3. **3-digit pages (100 to 365):**
   Count = 365 - 100 + 1 = 266 pages ⇒ 266 × 3 = 798 digits.
Total digits required:

> **9 + 180 + 798 = 987 digits**
- **⚡ Exam Shortcut:** Use the **Direct Book-Page Digit Formula** for any 3-digit page count N (100 ≤ N ≤ 999):

> **Total Digits = 3N - 108**

Here N = 365:

> **Total Digits = 3(365) - 108 = 1095 - 108 = 987**
- **✅ Answer:** **987 digits**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** A printer used 1392 digits in total to number all the pages of a book starting from page 1. How many pages does the book have?

- **Basic Method:** Compare 1392 against the cumulative digit milestones:
- Pages 1 to 99 use 9(1) + 90(2) = 189 digits.
- Pages 1 to 999 use 189 + 900(3) = 2889 digits.
Since 189 < 1392 < 2889, the book ends on a 3-digit page number.
1. Digits used on 3-digit pages (100 onward):
   
> **1392 - 189 = 1203 digits**

2. Number of 3-digit pages:
   
> **1203/3 = 401 pages**

3. Total pages in the book:
   
> **99 + 401 = 500 pages**
- **⚡ Exam Shortcut:** Since 189 < 1392 < 2889, N is a 3-digit number, so apply 3N - 108 = Total Digits:

> **3N - 108 = 1392 ⇒ 3N = 1500 ⇒ N = 500**

Solved in 4 seconds!
- **✅ Answer:** **500 pages**

---

## Concept 22: Classic SSC Number Puzzles (Handshakes, Matches, Heads & Legs, Monkey-Pole, Fractions Word Problems)

### 📖 Theory & Core Formulas

SSC exams regularly test five classic logical-arithmetic puzzle archetypes under the Number System:

### 1. Handshakes & Tournament Matches
- **Handshakes / Single Round-Robin Matches:** Every pair of distinct participants interacts **once** (order does not matter):
  
> **Total = C(n, 2) = (n(n - 1))/2**

- **Gifts / Cards / Home-and-Away Matches:** A giving to B and B giving to A are **two** separate events (order matters):
  
> **Total = n(n - 1)**

- **Knockout Tournament:** To crown 1 champion from n players (with no draws), exactly **(n - 1) matches** are required, because every match eliminates exactly 1 player!

### 2. Heads & Legs (Two-Species Counting)
Suppose there are H heads (each animal has 1 head) and L legs, split between 2-legged birds and 4-legged beasts:

> **x + y = H and 2x + 4y = L**

Eliminating x gives the universal 4-legged count:

> **4-legged count = L/2 - H, 2-legged count = H - (L/2 - H)**

*(Generalizes to any two species with a and b legs per head via Alligation or (L - aH)/(b - a).)*

### 3. Monkey-Climbing-a-Greased-Pole
If a pole has height H, the monkey climbs C meters in 1 minute and slips S meters in the next minute (C > S):
- Net climb per 2-minute cycle = (C - S).
- Once the monkey reaches or crosses H during an upward climb, it stops and **does not slip back**.
- Therefore, compute k = ⌈ (H - C)/(C - S) ⌉ (smallest integer ≥ (H-C)/(C-S)). After k full cycles (2k minutes), the monkey sits at k(C - S), and finishes the remaining height R = H - k(C - S) ≤ C in R/C minutes.
*(Note: If climb and slip both happen within the **same** 1-minute interval, each cycle is 1 minute instead of 2 minutes.)*

### 4. Fraction Word Problems
- **Sequential Remainder Spending:** If a person repeatedly spends fractions f₁, f₂, f₃ *of the remaining amount*, the final leftover fraction is the product (1 - f₁)(1 - f₂)(1 - f₃).
- **Post / Pole Submerged Parts:** Assume the total length is LCM of all fraction denominators to keep all intermediate lengths whole numbers.
- **Wrong-Operation Errors:** Assume the original number is the LCM of the denominators of the true and wrong multipliers to compare results cleanly without fractions.

### ⚡ Exam Shortcut & Common Traps

**10-Second Exam Shortcuts:**
1. **Handshakes / Single-Round Matches:** (n(n-1))/2. (If m matches are given, double m to 2m and find two consecutive integers whose product is 2m!)
2. **Gifts / Double-Round Matches:** n(n-1) (order matters, e.g., A → B and B → A are distinct!).
3. **Heads & Legs:** 4-legged = L/2 - H; 2-legged = H - 4-legged.
4. **Monkey-Pole:** k = ⌈ (H - C)/(C - S) ⌉, then Time = 2k + (H - k(C-S))/C minutes (when climb and slip take 1 minute each).
5. **Wrong-Operation Fraction Error:** If a student multiplied by a/b instead of dividing by a/b, percentage error is easy via assuming the original number = LCM of denominators!

**Common Student Traps & SSC Twists:**
- **Handshakes vs. Exchanging Gifts:** Handshakes and single-round league matches count pairs ((n(n-1))/2), whereas exchanging cards/gifts or home-and-away matches count directed pairs (n(n-1)).
- **Monkey-Pole Division Trap:** Dividing 21/3 = 7 cycles = 14 minutes is **always wrong** because the monkey does NOT slip down once it touches the top! Also, if (H-C)/(C-S) is a decimal (like 5.33), **never round down** to 5—round **up** to 6 cycles, because after 5 cycles + 1 climb it is still short of H.
- **Heads & Legs Variant (3-wheeled vs. 4-wheeled, or "Legs are 14 more than twice the heads"):** Write L = 2H + 14 ⇒ L/2 - H = (2H + 14)/2 - H = 7 four-legged animals directly!
- **"Of the Remaining" vs. "Of Total" in Fraction Word Problems:** Spending 1/3 and then 1/4 *of total* leaves 1 - (1/3 + 1/4) = 5/12, whereas spending 1/3 and then 1/4 *of the remaining* leaves (1 - 1/3)(1 - 1/4) = 2/3 × 3/4 = 1/2.

### ✍️ Solved Examples

#### 🔹 Example 1 *(Easy / Tier-I Direct)*

> **Question:** In a corporate meeting, 18 executives shake hands with every other executive exactly once. How many total handshakes take place?

- **Basic Method:** Each handshake involves selecting a pair of 2 distinct people from 18 executives.
The first executive shakes hands with 17 others; the second shakes hands with 16 remaining others (excluding the first, already counted), and so on:

> **Total Handshakes = 17 + 16 + 15 + ... + 1 = (17 × 18)/2 = 17 × 9 = 153**

Alternatively, C(18, 2) = (18 × 17)/2 = 153.
- **⚡ Exam Shortcut:** Direct formula for n people shaking hands once with everyone else:

> **Handshakes = (n(n - 1))/2 = (18 × 17)/2 = 9 × 17 = 153**
- **✅ Answer:** **153 handshakes**

#### 🔹 Example 2 *(Moderate / SSC CHSL-CGL Standard)*

> **Question:** In a zoo enclosure containing only deer and peacocks, there are 60 heads and 168 legs in total. Find the number of deer and peacocks.

- **Basic Method:** Let the number of deer (4 legs each) be D and the number of peacocks (2 legs each) be P.
1. Total heads = 60:
   
> **D + P = 60 ⇒ P = 60 - D**

2. Total legs = 168:
   
> **4D + 2P = 168**

Divide the legs equation by 2:

> **2D + P = 84**

Subtract (D + P = 60) from (2D + P = 84):

> **D = 84 - 60 = 24**

Then P = 60 - 24 = 36.
Check: 24(4) + 36(2) = 96 + 72 = 168 legs.
- **⚡ Exam Shortcut:** **4-Legged Animal Direct Formula:**

> **4-Legged Animals = (Total Legs)/2 - Total Heads**


> **Deer = 168/2 - 60 = 84 - 60 = 24**


> **Peacocks = 60 - 24 = 36**

*(Intuition: Give every head 2 legs first = 120 legs. The extra 168 - 120 = 48 legs belong 2 each to the deer ⇒ 48/2 = 24 deer!)*
- **✅ Answer:** **24 deer and 36 peacocks**

#### 🔹 Example 3 *(Tricky / SSC Variation or Tier-II)*

> **Question:** A monkey climbs a 21 m tall greased pole. It climbs 5 m in the first minute and slips down 2 m in the second minute, repeating this alternating pattern. In how much time will the monkey reach the top of the pole?

- **Basic Method:** Given: Pole height H = 21 m, upward climb in 1st minute C = 5 m, downward slip in 2nd minute S = 2 m.
1. **Net progress per 2-minute cycle:** 5 - 2 = 3 m.
2. Because the monkey stops as soon as it touches the top (without slipping back), isolate the height before the final upward climb: H - C = 21 - 5 = 16 m.
3. Determine full 2-minute cycles needed to reach **at least** 16 m:
   - After 5 cycles (10 min): height = 5 × 3 = 15 m (in the 11th min it reaches 15+5=20 m < 21 m, then slips to 18 m in the 12th min).
   - So 6 full cycles (12 min) place the monkey at 6 × 3 = 18 m.
4. In the 13th minute, the monkey is at 18 m and needs only 21 - 18 = 3 m to reach the top, climbing at 5 m/min:
   
> **Final climb time = 3/5 minute = 3/5 × 60 = 36 seconds**

5. Total time = 12 minutes 36 seconds.
- **⚡ Exam Shortcut:** **Universal Monkey-Pole Formula:**
1. Cycles k = ⌈ (H - C)/(C - S) ⌉ = ⌈ (21 - 5)/(5 - 2) ⌉ = ⌈ 16/3 ⌉ = 6 cycles = 6 × 2 = 12 min.
2. Height reached = 6 × 3 = 18 m; remaining = 21 - 18 = 3 m.
3. Final fractional climb = 3/5 min = 36 sec.
Total = 12 min 36 sec. (Always round k **UP** using ceiling!)
- **✅ Answer:** **12 minutes 36 seconds**

---

## 🎯 Chapter Master Cheat Sheet & Key Takeaways

- **Number Classification & Decimals (Concepts 1–2):** 2 is the only even prime (1 is neither prime nor composite; 25 primes in 1–100, 8 twin-prime pairs below 100); mixed recurring decimal 0.b₁... bₘbar(a₁... aₖ) = (All digits - Non-repeating)/(99\dots9 00\dots0) (k nines, m zeros).
- **Divisibility Rules (Concepts 3–4):** Always split composite divisors into **co-prime** factors (72 = 8 × 9, 88 = 8 × 11, 99 = 9 × 11); check tail-digit rules (4, 8) before digit-sum/alternating rules (3, 9, 11); remember 7 × 11 × 13 = 1001 generates abcabc and tests alternating 3-digit blocks.
- **Unit Digit & Last Two Digits (Concepts 5–6):** Unit-digit cycles: {0,1,5,6} → 1, {4,9} → 2, {2,3,7,8} → 4 (use power 4 when 4 | n, including k! for k ≥ 4). For last two digits: (... A1)ⁿ → ((A × unit(n))mod 10)1; convert 3, 7, 9 to ... 1 via 4th/2nd power; for 2ⁿ, use 2¹⁰ → 24, 24^(odd) → 24, 24^(even) → 76, and 76 × 2ᵏ ≡ 2ᵏ (mod 100) (k ≥ 2).
- **Factors — Count, Sum, Product & Reciprocals (Concepts 7–8):** For N = 2^(a₁) p₂^(a₂) ... pₖ^(aₖ), total factors T = ∏(aᵢ+1), odd factors = \prodᵢ≥ 2(aᵢ+1), perfect m-th power factors = ∏(⌊ aᵢ/m ⌋ + 1), sum \sigma(N) = ∏(1+pᵢ+...+pᵢ^(aᵢ)), product = N^(T/2), and sum of reciprocals = \sigma(N)/N.
- **Powers in n! & Trailing Zeros (Concept 9):** Legendre's Formula E_p(n!) = \sumₖ≥ 1 ⌊ n/pᵏ ⌋; trailing zeros in n! = E₅(n!); for composite divisor D = ∏ pᵢ^(aᵢ), take \minᵢ ⌊ E_pᵢ(n!)/aᵢ ⌋.
- **Remainders & Power Modular Arithmetic (Concepts 10–11):** Use negative remainders (r - d) to shrink arithmetic; if cancelling HCF=k, multiply the final remainder back by k. For powers: apply aⁿ ± bⁿ divisibility (aⁿ - bⁿ by a-b always, by a+b for even n; aⁿ + bⁿ by a+b for odd n), Binomial (kd ± 1)ⁿ ≡ (± 1)ⁿ (mod d), and Euler's Totient a^(φ(d)) ≡ 1 (mod d) whenever HCF(a, d) = 1.

- **Successive Division & Digit Reversal:** Build smallest numbers bottom-up setting final quotient = 0 (Nₘᵢₙ = r₁ + d₁ r₂ + d₁ d₂ r₃). For a 2-digit number 10x+y, |N - N_rev| = 9|x-y| and N + N_rev = 11(x+y); for a 3-digit number, |N - N_rev| = 99|a-c|.
- **AP & GP Essentials:** In an AP, Tₙ = a + (n-1)d, Sₙ = n/2(a+l) = n × T_mid (for odd n), and to get Tₖ/T'ₖ from Sₙ/S'ₙ, substitute n = 2k - 1. In a GP, Tₙ = arⁿ⁻¹, S_∞ = a/(1-r) (|r|<1), and bouncing ball total distance = H((1+r)/(1-r)).
- **Special & Telescoping Series:** ∑ k = (n(n+1))/2, ∑ k² = (n(n+1)(2n+1))/6, ∑ k³ = (∑ k)²; first n odd sum = n², even sum = n(n+1). Any telescoping 2-factor series sums to 1/d(1/first - 1/last) = terms/(first\timeslast).
- **Surds, Indices & Nested Roots:** Compare mixed roots by raising to the LCM of root orders; compare huge powers by dividing exponents by their HCF. Simplify √((x+y) ± 2√xy) = √x ± √y (x > y), forcing the inner coefficient to 2 first; flip 1/(√a ± √b) = √a ∓ √b immediately when a - b = 1.
- **VBODMAS & Continued Fractions:** Always evaluate Vinculum → Brackets → `of` → `÷`/`×` (left-to-right) → `+`/`-`. For unknown integers a, b, c, d in a continued fraction, run successive HCF division on the target fraction and read the quotients top-down.
- **Squares, Cubes & Decimal Roots:** Perfect squares never end in 2, 3, 7, 8 or odd zeros, and have digital roots in {1, 4, 7, 9}. Multiply/divide via prime exponents; add/subtract via nearest k², (k+1)². Halve decimal places for √( ) and divide by 3 for 3√( ).
- **Page Digits, Binary & Classic Puzzles:** Total digits for N pages: 2N - 9 (2-digit), 3N - 108 (3-digit), 4N - 1107 (4-digit). Convert binary via `... 32 16 8 4 2 1` weights. Memorize Handshakes = (n(n-1))/2, 4-legged animals = L/2 - H, and Monkey-Pole cycles k = ⌈ (H-C)/(C-S) ⌉.

---
*📌 Next step: Practice 65–70 chapter MCQs on **Number System & Simplification** inside [questionbank.md](./questionbank.md) and revise [shortcut.md](./shortcut.md)!*