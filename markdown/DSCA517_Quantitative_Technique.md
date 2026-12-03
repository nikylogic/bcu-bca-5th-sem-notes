# BCU BCA 5th Sem — Quantitative Technique (DSCA517) Solved Question Bank
*Solved Question Bank by Nikhil P*

## PART I: SECTION A — 2 MARKS QUESTIONS (Papers 1 to 5)

### Model Question Paper – 1

#### Q1. Define Highest Common Factor (HCF) with an example.

**Highest Common Factor (HCF)** (also known as the **Greatest Common Divisor, GCD**) of two or more positive integers is the largest positive integer that divides each of the given numbers completely without leaving any remainder.

**Rule (Prime Factorization Method):** Express each number as a product of its prime factors; the HCF is the product of the **smallest powers of all common prime factors**.

**Example:** Find the HCF of \(24\) and \(36\).

- \(24 = 2^3 \times 3^1\)
- \(36 = 2^2 \times 3^2\)
- Common prime factors with lowest powers: \(2^2\) and \(3^1\)

\[\text{HCF}(24, 36) = 2^2 \times 3^1 = 4 \times 3 = 12\]

Therefore, the HCF of \(24\) and \(36\) is \(12\).

---

#### Q2. Find the smallest digit that can replace * in 45*62 so that the number is exactly divisible by 9.

**Divisibility Rule for 9:** A number is exactly divisible by \(9\) if and only if the **sum of its digits** is divisible by \(9\).

**Step-by-Step Solution:**

Let the missing digit replacing \(*\) in \(45*62\) be \(x\), where \(x \in \{0, 1, 2, \dots, 9\}\).

\[\text{Sum of digits} = 4 + 5 + x + 6 + 2 = 17 + x\]

For \(45x62\) to be divisible by \(9\), \(17 + x\) must be a multiple of \(9\). The smallest multiple of \(9\) greater than or equal to \(17\) is \(18\):

\[17 + x = 18 \implies x = 18 - 17 = 1\]

*(The next multiple is \(27\), which gives \(x = 10\), not a single digit. Check: \(45162 \div 9 = 5018\).)*

**Final Answer:** \(1\)

---

#### Q3. An article is purchased for ₹1,200, marked at ₹1,500 and sold at a discount of 10%. Find the profit percentage.

**Given:**

- Cost Price (\(\text{CP}\)) \(= \text{₹}1,200\)
- Marked Price (\(\text{MP}\)) \(= \text{₹}1,500\)
- Discount \(= 10\%\) on \(\text{MP}\)

**Formulas:**

\[\text{SP} = \text{MP} - \text{Discount}, \qquad \text{Profit} = \text{SP} - \text{CP}, \qquad \text{Profit}\% = \left(\frac{\text{Profit}}{\text{CP}}\right) \times 100\%\]

**Step-by-Step Solution:**

1. **Discount Amount:**
   \[\text{Discount} = 10\% \text{ of } 1500 = \frac{10}{100} \times 1500 = \text{₹}150\]
2. **Selling Price (\(\text{SP}\)):**
   \[\text{SP} = 1500 - 150 = \text{₹}1,350\]
3. **Profit:**
   \[\text{Profit} = 1350 - 1200 = \text{₹}150\]
4. **Profit Percentage:**
   \[\text{Profit}\% = \left(\frac{150}{1200}\right) \times 100\% = \frac{1}{8} \times 100\% = 12.5\%\]

**Final Answer:** \(12.5\%\)

---

#### Q4. Define Permutation with an example.

**Permutation** is an **ordered arrangement** of all or part of a set of distinct objects, where the **order of selection matters**.

**Formula:** The number of permutations of \(n\) distinct objects taken \(r\) at a time (\(0 \le r \le n\)) is denoted by \({}^nP_r\) or \(P(n, r)\) and is given by:

\[{}^nP_r = \frac{n!}{(n - r)!}\]

**Example:** Find the number of \(2\)-letter arrangements that can be formed from the \(3\) distinct letters \(\{A, B, C\}\) without repetition (\(n = 3, r = 2\)):

\[{}^3P_2 = \frac{3!}{(3 - 2)!} = \frac{3!}{1!} = \frac{6}{1} = 6\]

The \(6\) possible ordered arrangements are \(AB, BA, AC, CA, BC,\) and \(CB\).

---

#### Q5. Evaluate: 6! ÷ 4!

**Rule (Factorial Definition):** For any positive integer \(n\), \(n! = n \times (n - 1) \times \dots \times 2 \times 1 = n \times (n - 1)!\).

**Step-by-Step Solution:**

\[\frac{6!}{4!} = \frac{6 \times 5 \times 4!}{4!} = 6 \times 5 = 30\]

*(Verification: \(6! = 720\) and \(4! = 24\), so \(720 \div 24 = 30\).)*

**Final Answer:** \(30\)

---

#### Q6. A fair die is rolled once. Find the probability of getting a multiple of 3.

**Formula:** For equally likely outcomes, the probability of an event \(E\) is:

\[P(E) = \frac{n(E)}{n(S)}\]

where \(n(E)\) is the number of favorable outcomes and \(n(S)\) is the total number of outcomes in the sample space \(S\).

**Step-by-Step Solution:**

- **Sample Space (\(S\)):** Rolling a fair \(6\)-sided die once gives:
  \[S = \{1, 2, 3, 4, 5, 6\} \implies n(S) = 6\]
- **Favorable Event (\(E\)):** Outcomes that are multiples of \(3\):
  \[E = \{3, 6\} \implies n(E) = 2\]
- **Probability:**
  \[P(E) = \frac{n(E)}{n(S)} = \frac{2}{6} = \frac{1}{3}\]

**Final Answer:** \(\frac{1}{3}\)

---

### Model Question Paper – 2

#### Q1. When a number is divided by 17, the quotient is 22 and the remainder is 6. Find the number.

**Given:** Divisor ($d$) $= 17$, Quotient ($q$) $= 22$, Remainder ($r$) $= 6$.

**Formula (Division Algorithm):**

$$\text{Dividend (Number)} = (\text{Divisor} \times \text{Quotient}) + \text{Remainder}$$

**Step-by-step Calculation:**

$$\begin{aligned}
\text{Number} &= (17 \times 22) + 6 \\
&= 374 + 6 \\
&= 380
\end{aligned}$$

**Final Answer:** $380$

---

#### Q2. Express the ratio 2.5 kg : 750 g in its simplest form.

**Rule:** Both quantities in a ratio must be converted to the same unit before simplifying by dividing by their Highest Common Factor (HCF).

- **Step 1 (Unit Conversion):** Since $1\text{ kg} = 1000\text{ g}$,
  $$2.5\text{ kg} = 2.5 \times 1000\text{ g} = 2500\text{ g}$$
- **Step 2 (Form Ratio & Simplify):** Divide both terms of $2500 : 750$ by their HCF ($250$):
  $$2500 : 750 = \frac{2500}{250} : \frac{750}{250} = 10 : 3$$

**Final Answer:** $10 : 3$

---

#### Q3. The average marks of 8 students are 65. If another student who scored 74 marks joins the group, find the new average.

**Formula:**

$$\text{Average} = \frac{\text{Sum of observations}}{\text{Number of observations}} \implies \text{Sum} = \text{Average} \times \text{Number of observations}$$

**Step-by-step Calculation:**

- **Original Total Marks (8 students):** $8 \times 65 = 520$
- **New Total Marks (9 students):** $520 + 74 = 594$
- **New Average:**
  $$\text{New Average} = \frac{594}{9} = 66$$

**Final Answer:** $66\text{ marks}$

---

#### Q4. Find the value of ${}^7P_2$.

**Formula (Permutation):**

$${}^nP_r = \frac{n!}{(n - r)!}$$

**Step-by-step Substitution ($n = 7, r = 2$):**

$${}^7P_2 = \frac{7!}{(7 - 2)!} = \frac{7!}{5!} = \frac{7 \times 6 \times 5!}{5!} = 7 \times 6 = 42$$

**Final Answer:** $42$

---

#### Q5. Find 12.5% of 720 using a time-saving shortcut.

**Shortcut Rule (Fraction Equivalent):** Memorize the standard percentage-to-fraction conversion $12.5\% = \frac{12.5}{100} = \frac{1}{8}$. Simply divide the given number by $8$ instead of multiplying by $12.5$ and dividing by $100$.

**Step-by-step Calculation:**

$$12.5\% \text{ of } 720 = \frac{1}{8} \times 720 = \frac{720}{8} = 90$$

**Final Answer:** $90$

---

#### Q6. Find the volume of a sphere whose radius is 3 cm. Express the answer in terms of $\pi$.

**Formula:** The volume $V$ of a sphere with radius $r$ is given by:

$$V = \frac{4}{3}\pi r^3$$

**Step-by-step Substitution ($r = 3\text{ cm}$):**

$$\begin{aligned}
V &= \frac{4}{3} \times \pi \times (3)^3 \\
&= \frac{4}{3} \times \pi \times 27 \\
&= 4 \times 9 \times \pi \\
&= 36\pi\text{ cm}^3
\end{aligned}$$

**Final Answer:** $36\pi\text{ cm}^3$

---

### Model Question Paper – 3

#### Q1. Define Least Common Multiple (LCM) with an example.

**Least Common Multiple (LCM)** of two or more positive integers is the **smallest positive integer** that is completely divisible by each of the given numbers without leaving any remainder.

**Rule (Prime Factorization Method):** Express each number as a product of its prime factors; the LCM is the product of the **highest powers of all prime factors** occurring in any of the numbers.

**Example:** Find the LCM of \(12\) and \(18\).

- \(12 = 2^2 \times 3^1\)
- \(18 = 2^1 \times 3^2\)
- Highest powers of all prime factors present: \(2^2\) and \(3^2\)

\[\text{LCM}(12, 18) = 2^2 \times 3^2 = 4 \times 9 = 36\]

*(Verification: \(36 \div 12 = 3\) and \(36 \div 18 = 2\), and no smaller positive integer is divisible by both \(12\) and \(18\).)*

**Final Answer:** Therefore, the LCM of \(12\) and \(18\) is \(36\).

---

#### Q2. A student obtains 320 marks out of 400 marks in an examination. Find the percentage of marks obtained.

**Given:**

- Marks Obtained \(= 320\)
- Total Marks \(= 400\)

**Formula:**

\[\text{Percentage} = \left(\frac{\text{Marks Obtained}}{\text{Total Marks}}\right) \times 100\%\]

**Step-by-Step Solution:**

\[\begin{aligned}
\text{Percentage} &= \left(\frac{320}{400}\right) \times 100\% \\
&= \frac{320}{4}\% \\
&= 80\%
\end{aligned}\]

**Final Answer:** \(80\%\)

---

#### Q3. A worker completes a job in 20 days. If the worker's efficiency increases by 25%, find the new time required.

**Rule (Inverse Proportion):** For a fixed amount of work (\(\text{Work} = \text{Efficiency} \times \text{Time}\)), time required is **inversely proportional** to efficiency:

\[E_1 \times T_1 = E_2 \times T_2 \implies T_2 = \left(\frac{E_1}{E_2}\right) \times T_1\]

**Given:**

- Original time (\(T_1\)) \(= 20\text{ days}\)
- Let original efficiency (\(E_1\)) \(= 100\%\)
- New efficiency (\(E_2\)) after a \(25\%\) increase \(= 100\% + 25\% = 125\%\)

**Step-by-Step Solution:**

\[\begin{aligned}
T_2 &= \left(\frac{100}{125}\right) \times 20 \\
&= \frac{4}{5} \times 20 \\
&= 4 \times 4 = 16\text{ days}
\end{aligned}\]

*(Verification: Total work \(= 100 \times 20 = 2000\text{ units}\); at \(125\text{ units/day}\), time \(= 2000 \div 125 = 16\text{ days}\).)*

**Final Answer:** \(16\text{ days}\)

---

#### Q4. Find the value of \({}^9C_2\).

**Formula (Combination):** The number of combinations of \(n\) distinct objects taken \(r\) at a time (\(0 \le r \le n\)) is given by:

\[{}^nC_r = \frac{n!}{r!\,(n - r)!}\]

**Step-by-Step Substitution (\(n = 9,\, r = 2\)):**

\[\begin{aligned}
{}^9C_2 &= \frac{9!}{2!\,(9 - 2)!} \\
&= \frac{9!}{2!\,7!} \\
&= \frac{9 \times 8 \times 7!}{(2 \times 1) \times 7!} \\
&= \frac{9 \times 8}{2} = \frac{72}{2} = 36
\end{aligned}\]

**Final Answer:** \(36\)

---

#### Q5. Evaluate: \(\log_3 81 + \log_2 32\).

**Rule (Logarithm Identities):** For any base \(b > 0,\, b \neq 1\):

\[\log_b(a^k) = k \log_b a \qquad \text{and} \qquad \log_b b = 1 \quad \left(\text{hence } \log_b(b^k) = k\right)\]

**Step-by-Step Solution:**

1. Express \(81\) as a power of \(3\) and \(32\) as a power of \(2\):
   \[81 = 3^4, \qquad 32 = 2^5\]
2. Evaluate each logarithm separately:
   \[\log_3 81 = \log_3(3^4) = 4 \log_3 3 = 4 \times 1 = 4\]
   \[\log_2 32 = \log_2(2^5) = 5 \log_2 2 = 5 \times 1 = 5\]
3. Add the two values:
   \[\log_3 81 + \log_2 32 = 4 + 5 = 9\]

**Final Answer:** \(9\)

---

#### Q6. Find the value of \(95 \times 105\) using the Difference of Squares Method.

**Formula (Difference of Squares Identity):**

\[(a - b)(a + b) = a^2 - b^2\]

**Step-by-Step Solution:**

Rewrite \(95\) and \(105\) symmetrically around their midpoint \(a = 100\) with \(b = 5\):

- \(95 = 100 - 5\)
- \(105 = 100 + 5\)

Apply the identity \((a - b)(a + b) = a^2 - b^2\):

\[\begin{aligned}
95 \times 105 &= (100 - 5)(100 + 5) \\
&= 100^2 - 5^2 \\
&= 10000 - 25 \\
&= 9975
\end{aligned}\]

**Final Answer:** \(9975\)

---

### Model Question Paper – 4

#### Q1. Find the largest four-digit number that is exactly divisible by 72.

**Method (Division Algorithm / Remainder Subtraction):** To find the largest $4$-digit multiple of $72$, divide the largest $4$-digit number ($9999$) by $72$ and subtract the remainder.

$$\text{Dividend} = \text{Divisor} \times \text{Quotient} + \text{Remainder}$$

**Step-by-Step Calculation:**

- Largest four-digit number $= 9999$.
- Divide $9999$ by $72$:
  $$9999 = 72 \times 138 + 63 \quad (\text{Quotient } = 138,\; \text{Remainder } = 63)$$
- Subtract the remainder $63$ from $9999$:
  $$\text{Required Number} = 9999 - 63 = 9936$$
- *Verification:* $9936 \div 72 = 138$ (exact, remainder $0$), and $9936 + 72 = 10008$ (a $5$-digit number).

**Final Answer:** $9936$

---

#### Q2. An article is purchased for ₹4,800 and sold for ₹5,400. Find the profit percentage.

**Given:** Cost Price ($\text{CP}$) $= \text{₹}4,800$, Selling Price ($\text{SP}$) $= \text{₹}5,400$.

**Formulas:**

$$\text{Profit} = \text{SP} - \text{CP}, \qquad \text{Profit Percentage} = \left(\frac{\text{Profit}}{\text{CP}}\right) \times 100$$

**Step-by-Step Calculation:**

- Calculate Profit:
  $$\text{Profit} = 5400 - 4800 = \text{₹}600$$
- Calculate Profit Percentage:
  $$\text{Profit}\% = \left(\frac{600}{4800}\right) \times 100 = \frac{1}{8} \times 100 = 12.5\%$$

**Final Answer:** $12.5\%$

---

#### Q3. If 8 workers complete a job in 15 days, how many days will 10 equally efficient workers take to complete the same job?

**Method (Inverse Proportion / Constant Work Principle):** Since all workers are equally efficient, the number of workers ($W$) and the number of days ($D$) are inversely proportional, meaning total man-days remain constant:

$$W_1 \times D_1 = W_2 \times D_2$$

**Given:** $W_1 = 8\text{ workers}$, $D_1 = 15\text{ days}$, $W_2 = 10\text{ workers}$. Let $D_2$ be the required number of days.

**Step-by-Step Substitution:**

$$8 \times 15 = 10 \times D_2$$

$$120 = 10 D_2 \implies D_2 = \frac{120}{10} = 12\text{ days}$$

**Final Answer:** $12\text{ days}$

---

#### Q4. Define Probability with an example.

**Definition:** **Probability** is a numerical measure of the likelihood or chance of occurrence of a specific event $E$ in a random experiment. Its value always lies between $0$ (impossible event) and $1$ (certain event), i.e., $0 \le P(E) \le 1$.

**Classical Formula:** When all outcomes in the sample space $S$ are equally likely:

$$P(E) = \frac{n(E)}{n(S)} = \frac{\text{Number of favourable outcomes}}{\text{Total number of possible outcomes}}$$

**Worked Example:** Consider tossing a fair six-sided die once.

- Sample space $S = \{1, 2, 3, 4, 5, 6\}$, so $n(S) = 6$.
- Let $E$ be the event of getting an even number: $E = \{2, 4, 6\}$, so $n(E) = 3$.
- Probability: $P(E) = \frac{3}{6} = \frac{1}{2} = 0.5$ (or $50\%$).

---

#### Q5. Find the 6th term of the geometric progression 3, 9, 27, 81, ...

**Given Geometric Progression (GP):** $3, 9, 27, 81, \dots$

- First term ($a$) $= 3$
- Common ratio ($r$) $= \frac{9}{3} = \frac{27}{9} = 3$
- Term position ($n$) $= 6$

**Formula:** The $n^{\text{th}}$ term of a GP is given by:

$$T_n = a \cdot r^{n - 1}$$

**Step-by-Step Substitution:**

$$T_6 = 3 \times 3^{6 - 1} = 3 \times 3^5 = 3 \times 243 = 729$$

**Final Answer:** $729$

---

#### Q6. Estimate 19.8% of 603 using a suitable approximation technique.

**Technique (Percentage Decomposition & Compatible Number Rounding):** Express $19.8\%$ as $(20\% - 0.2\%)$ and round $603$ to the nearest compatible hundred, $600$.

**Step-by-Step Estimation:**

- Decompose the percentage and approximate the base:
  $$19.8\% \text{ of } 603 \approx (20\% - 0.2\%) \text{ of } 600$$
- Compute $20\%$ of $600$:
  $$20\% \text{ of } 600 = \frac{20}{100} \times 600 = 120$$
- Compute $0.2\%$ of $600$ (which is $\frac{1}{100}$ of $20\%$):
  $$0.2\% \text{ of } 600 = \frac{0.2}{100} \times 600 = 1.2$$
- Subtract to find the estimated value:
  $$19.8\% \text{ of } 603 \approx 120 - 1.2 = 118.8 \approx 119$$
- *Refined Check:* Adding $20\%$ of the remaining $3$ ($0.20 \times 3 = 0.6$) gives $118.8 + 0.6 = 119.4$, matching the exact value $119.394$ to one decimal place.

**Final Answer:** $118.8$ (or $\approx 119$)

---

### Model Question Paper – 5

#### Q1. Find the HCF of 96, 144 and 168 using the Prime Factorisation Method.

**Method:** Prime Factorisation Method (HCF is the product of the lowest powers of all common prime factors).

**Step 1 – Prime Factorisation of Each Number:**
- \(96 = 2 \times 2 \times 2 \times 2 \times 2 \times 3 = 2^5 \times 3^1\)
- \(144 = 2 \times 2 \times 2 \times 2 \times 3 \times 3 = 2^4 \times 3^2\)
- \(168 = 2 \times 2 \times 2 \times 3 \times 7 = 2^3 \times 3^1 \times 7^1\)

**Step 2 – Identify Common Prime Factors with Lowest Powers:**
- Common prime factors across \(96\), \(144\), and \(168\) are \(2\) and \(3\) (since \(7\) is not a factor of \(96\) or \(144\)).
- Lowest power of \(2\): \(2^{\min(5,\,4,\,3)} = 2^3 = 8\)
- Lowest power of \(3\): \(3^{\min(1,\,2,\,1)} = 3^1 = 3\)

**Step 3 – Compute HCF:**
\[\text{HCF}(96, 144, 168) = 2^3 \times 3^1 = 8 \times 3 = 24\]

**Final Answer:** The HCF of \(96\), \(144\), and \(168\) is **\(24\)**.

---

#### Q2. When 3,399 is divided by a certain number, the quotient is 72 and the remainder is 15. Find the divisor.

**Method:** Division Algorithm.

**Given:**
- \(\text{Dividend} = 3,399\)
- \(\text{Quotient} = 72\)
- \(\text{Remainder} = 15\)

**Formula:**
\[\text{Dividend} = (\text{Divisor} \times \text{Quotient}) + \text{Remainder}\]

**Step-by-Step Substitution:** Let the required divisor be \(d\).
\[3,399 = (d \times 72) + 15\]
\[72d = 3,399 - 15\]
\[72d = 3,384\]
\[d = \frac{3,384}{72} = 47\]

*(Verification: \(47 \times 72 + 15 = 3,384 + 15 = 3,399\).)*

**Final Answer:** The divisor is **\(47\)**.

---

#### Q3. A person spends 35% of the monthly salary on food and 12% on house rent. If the monthly salary is ₹28,000, find the amount saved.

**Method:** Percentage Expenditure and Savings Method.

**Given:**
- Monthly Salary \(= \text{₹}28,000\)
- Spending on food \(= 35\%\)
- Spending on house rent \(= 12\%\)

**Step 1 – Total Percentage Spent:**
\[\text{Total Spent Percentage} = 35\% + 12\% = 47\%\]

**Step 2 – Percentage of Salary Saved:**
\[\text{Saved Percentage} = 100\% - 47\% = 53\%\]

**Step 3 – Calculate Amount Saved:**
\[\text{Amount Saved} = 53\% \text{ of } \text{₹}28,000 = \frac{53}{100} \times 28,000 = 53 \times 280 = \text{₹}14,840\]

*(Verification: Food \(= \text{₹}9,800\), House rent \(= \text{₹}3,360\), Total spent \(= \text{₹}13,160\), Saved \(= 28,000 - 13,160 = \text{₹}14,840\).)*

**Final Answer:** The amount saved is **\(\text{₹}14,840\)**.

---

#### Q4. A card is drawn at random from a well-shuffled pack of 52 playing cards. Find the probability of getting a black king.

**Method:** Classical Probability Formula.

**Given:**
- Total number of possible outcomes in a standard pack of cards: \(n(S) = 52\).
- In a standard deck, there are \(4\) kings in total (\(2\) red kings: Hearts and Diamonds; \(2\) black kings: Spades and Clubs).
- Number of favourable outcomes (getting a black king): \(n(E) = 2\).

**Formula & Substitution:**
\[P(\text{Black King}) = \frac{n(E)}{n(S)} = \frac{2}{52} = \frac{1}{26}\]

**Final Answer:** The probability of getting a black king is **\(\frac{1}{26}\)**.

---

#### Q5. Find the value of \(^{10}C_8\).

**Method:** Combination Formula and Complementary Combination Property (\(^{n}C_r = \,^{n}C_{n-r}\)).

**Formula:**
\[^{n}C_r = \frac{n!}{r!(n - r)!}\]

**Step 1 – Apply Complementary Property:** Since \(^{10}C_8 = \,^{10}C_{10 - 8}\), we simplify using \(^{10}C_2\):
\[^{10}C_8 = \,^{10}C_2\]

**Step 2 – Step-by-Step Substitution:**
\[^{10}C_2 = \frac{10!}{2!(10 - 2)!} = \frac{10!}{2! \times 8!} = \frac{10 \times 9 \times 8!}{2 \times 1 \times 8!} = \frac{10 \times 9}{2} = \frac{90}{2} = 45\]

**Final Answer:** The value of \(^{10}C_8\) is **\(45\)**.

---

#### Q6. Estimate the square root of 3,580 using the nearest perfect square method.

**Method:** Nearest Perfect Square Approximation Method.

**Step 1 – Locate the Nearest Perfect Square:**
- Bounding perfect squares around \(3,580\): \(59^2 = 3,481\) and \(60^2 = 3,600\).
- Distances from \(3,580\): \(3,580 - 3,481 = 99\) and \(3,600 - 3,580 = 20\).
- Hence, the nearest perfect square is \(3,600 = 60^2\) (with \(x = 60\) and difference \(d = 20\)).

**Step 2 – Apply the Nearest Perfect Square Approximation Formula:**
\[\sqrt{x^2 - d} \approx x - \frac{d}{2x}\]

**Step 3 – Step-by-Step Substitution:**
\[\sqrt{3,580} = \sqrt{60^2 - 20} \approx 60 - \frac{20}{2 \times 60} = 60 - \frac{20}{120} = 60 - \frac{1}{6} \approx 60 - 0.1667 = 59.8333\]

Rounding to two decimal places gives \(59.83\) (and to the nearest integer, \(\sqrt{3,580} \approx 60\)).

**Final Answer:** The estimated square root of \(3,580\) is **\(59.83\)** (approx. \(59.8333\), or \(60\) to the nearest whole number).

---

## PART II: SECTION B — 5 MARKS QUESTIONS (Papers 1 to 5)

### Model Question Paper – 1

#### Q7. Find the greatest number that divides 134, 183 and 244, leaving remainders of 2, 3 and 4 respectively.

**Given Data:**

- Dividends: \(134\), \(183\), and \(244\)
- Respective remainders: \(2\), \(3\), and \(4\)

**Rule / Formula:**

If a number \(d\) divides \(a, b, c\) leaving remainders \(r_1, r_2, r_3\) respectively, then \(d\) divides \((a - r_1)\), \((b - r_2)\), and \((c - r_3)\) exactly. Hence, the greatest such number is:

\[\text{Required Greatest Number} = \text{HCF}(a - r_1,\; b - r_2,\; c - r_3)\]

**Step-by-Step Solution:**

1. **Subtract the respective remainders from the given numbers:**
   - \(134 - 2 = 132\)
   - \(183 - 3 = 180\)
   - \(244 - 4 = 240\)
2. **Prime factorization of \(132\), \(180\), and \(240\):**
   - \(132 = 2 \times 66 = 2 \times 2 \times 33 = 2^2 \times 3^1 \times 11^1\)
   - \(180 = 2 \times 90 = 2 \times 2 \times 45 = 2^2 \times 3^2 \times 5^1\)
   - \(240 = 2 \times 120 = 2^4 \times 15 = 2^4 \times 3^1 \times 5^1\)
3. **Find the HCF (product of smallest powers of common prime factors):**
   The common prime factors are \(2\) and \(3\), with lowest powers \(2^2\) and \(3^1\).

\[\text{HCF}(132, 180, 240) = 2^2 \times 3^1 = 4 \times 3 = 12\]

4. **Verification:** \(134 = 12 \times 11 + 2\), \(183 = 12 \times 15 + 3\), and \(244 = 12 \times 20 + 4\).

**Final Answer:** \(12\)

---

#### Q8. A person spends 30% of the monthly income on house rent and 20% of the remaining income on food and other expenses. If the monthly savings are ₹11,200, find the monthly income.

**Given Data:**

- House rent expenditure \(= 30\%\) of monthly income
- Food and other expenses \(= 20\%\) of the **remaining** income
- Monthly savings \(= \text{₹}11,200\)

**Formula / Rule:**

\[\text{Remaining Income} = \text{Income} - \text{Rent}, \qquad \text{Savings} = \text{Remaining Income} - \text{Food & Other Expenses}\]

**Step-by-Step Solution:**

Let the person's monthly income be \(x\) (in \(\text{₹}\)).

1. **House Rent (\(30\%\) of \(x\)):**
   \[\text{House Rent} = \frac{30}{100}x = 0.30x\]
2. **Remaining Income after House Rent:**
   \[\text{Remaining Income} = x - 0.30x = 0.70x\]
3. **Food and Other Expenses (\(20\%\) of remaining income):**
   \[\text{Food & Other Expenses} = \frac{20}{100} \times 0.70x = 0.20 \times 0.70x = 0.14x\]
4. **Monthly Savings in terms of \(x\):**
   \[\text{Savings} = 0.70x - 0.14x = 0.56x\]
5. **Equate to given savings (\(\text{₹}11,200\)) and solve for \(x\):**
   \[0.56x = 11,200 \implies \frac{56}{100}x = 11,200\]
   \[x = \frac{11,200 \times 100}{56} = 200 \times 100 = 20,000\]
6. **Verification:** Rent \(= 30\%\) of \(\text{₹}20,000 = \text{₹}6,000\); Remaining \(= \text{₹}14,000\); Food & others \(= 20\%\) of \(\text{₹}14,000 = \text{₹}2,800\); Savings \(= 14,000 - 2,800 = \text{₹}11,200\).

**Final Answer:** \(\text{₹}20,000\)

---

#### Q9. A can complete a job in 12 days, while B can complete the same job in 18 days. A works alone for the first 4 days, after which B joins. Find the total time required to complete the job.

**Given Data:**

- Time taken by \(A\) alone \(= 12\text{ days}\)
- Time taken by \(B\) alone \(= 18\text{ days}\)
- Time for which \(A\) works alone \(= 4\text{ days}\)

**Formulas:**

\[\text{1 day's work} = \frac{1}{\text{Total days alone}}, \qquad \text{Work Done} = \text{Rate} \times \text{Time}, \qquad \text{Time} = \frac{\text{Remaining Work}}{\text{Combined 1 day's work}}\]

**Step-by-Step Solution:**

1. **Individual \(1\) day's work:**
   - \(A\)'s \(1\) day's work \(= \frac{1}{12}\)
   - \(B\)'s \(1\) day's work \(= \frac{1}{18}\)
2. **Work completed by \(A\) alone in the first \(4\) days:**
   \[\text{Work done in } 4 \text{ days} = 4 \times \frac{1}{12} = \frac{4}{12} = \frac{1}{3}\]
3. **Remaining work to be done:**
   \[\text{Remaining work} = 1 - \frac{1}{3} = \frac{2}{3}\]
4. **Combined \(1\) day's work of \(A\) and \(B\) together:**
   \[(A + B)\text{'s } 1 \text{ day's work} = \frac{1}{12} + \frac{1}{18} = \frac{3 + 2}{36} = \frac{5}{36}\]
5. **Time taken by \(A\) and \(B\) together to finish the remaining \(\frac{2}{3}\) work:**
   \[\text{Time together} = \frac{2/3}{5/36} = \frac{2}{3} \times \frac{36}{5} = \frac{24}{5} = 4.8\text{ days} \left(= 4\frac{4}{5}\text{ days}\right)\]
6. **Total time required to complete the job:**
   \[\text{Total Time} = 4 + 4.8 = 8.8\text{ days} = \frac{44}{5}\text{ days} = 8\frac{4}{5}\text{ days}\]

**Final Answer:** \(8.8\text{ days}\) (or \(8\frac{4}{5}\text{ days}\))

---

#### Q10. Study the following table showing the number of notebooks sold by a stationery shop during four months.

**Given Data Table:**

| Month | Ruled | Unruled | Practical |
| :--- | :--- | :--- | :--- |
| January | 120 | 100 | 80 |
| February | 150 | 120 | 90 |
| March | 180 | 150 | 120 |
| April | 200 | 170 | 130 |

**Sub-Questions & Step-by-Step Solutions:**

**(i) Find the total number of notebooks sold during April.**

- **Given (April):** Ruled \(= 200\), Unruled \(= 170\), Practical \(= 130\)
- **Formula:** \(\text{Total Sales in April} = \text{Ruled} + \text{Unruled} + \text{Practical}\)
- **Calculation:**
  \[\text{Total} = 200 + 170 + 130 = 500\text{ notebooks}\]

**(ii) Calculate the average monthly sales of ruled notebooks.**

- **Given (Ruled):** January \(= 120\), February \(= 150\), March \(= 180\), April \(= 200\); Number of months \(n = 4\)
- **Formula:** \(\text{Average} = \frac{\text{Sum of monthly sales of ruled notebooks}}{\text{Number of months}}\)
- **Calculation:**
  \[\text{Sum} = 120 + 150 + 180 + 200 = 650\]
  \[\text{Average} = \frac{650}{4} = 162.5\text{ notebooks}\]

**(iii) Find the percentage increase in unruled notebook sales from January to April.**

- **Given (Unruled):** January sales \(= 100\), April sales \(= 170\)
- **Formula:**
  \[\text{Percentage Increase} = \left(\frac{\text{April Sales} - \text{January Sales}}{\text{January Sales}}\right) \times 100\%\]
- **Calculation:**
  \[\text{Increase} = 170 - 100 = 70\]
  \[\text{Percentage Increase} = \left(\frac{70}{100}\right) \times 100\% = 70\%\]

**Final Answer:** (i) \(500\) notebooks | (ii) \(162.5\) notebooks | (iii) \(70\%\)

---

#### Q11. A committee consisting of 3 men and 2 women is to be selected from 5 men and 4 women. Find the number of ways in which the committee can be formed.

**Given Data:**

- Total available men \(= 5\); number of men to be selected \(= 3\)
- Total available women \(= 4\); number of women to be selected \(= 2\)

**Formula / Rule:**

Since the order of selection in a committee does not matter, we use **Combinations** and the **Fundamental Principle of Counting (Multiplication Rule)**:

\[{}^nC_r = \frac{n!}{r!(n - r)!}, \qquad \text{Total Ways} = {}^5C_3 \times {}^4C_2\]

**Step-by-Step Solution:**

1. **Number of ways to select \(3\) men from \(5\) men:**
   \[{}^5C_3 = \frac{5!}{3!(5 - 3)!} = \frac{5!}{3!\,2!} = \frac{5 \times 4 \times 3!}{3! \times 2 \times 1} = \frac{20}{2} = 10\]
2. **Number of ways to select \(2\) women from \(4\) women:**
   \[{}^4C_2 = \frac{4!}{2!(4 - 2)!} = \frac{4!}{2!\,2!} = \frac{4 \times 3 \times 2!}{2 \times 1 \times 2!} = \frac{12}{2} = 6\]
3. **Total number of ways to form the committee:**
   \[\text{Total Ways} = {}^5C_3 \times {}^4C_2 = 10 \times 6 = 60\]

**Final Answer:** \(60\) ways

---

#### Q12. Solve the following logarithmic equation: \(\log_2 x + \log_2(x - 2) = 3\)

**Given Equation:**

\[\log_2 x + \log_2(x - 2) = 3\]

**Domain Condition:** Logarithms are defined only for positive real arguments, so \(x > 0\) and \(x - 2 > 0\), which requires \(x > 2\).

**Rules / Formulas:**

- **Product Rule:** \(\log_b(M) + \log_b(N) = \log_b(M \cdot N)\)
- **Exponential Definition:** \(\log_b(A) = C \iff A = b^C\)

**Step-by-Step Solution:**

1. **Combine the logarithmic terms using the product rule:**
   \[\log_2\big[x(x - 2)\big] = 3\]
2. **Convert from logarithmic form to exponential form:**
   \[x(x - 2) = 2^3 \implies x^2 - 2x = 8\]
3. **Rewrite as a standard quadratic equation:**
   \[x^2 - 2x - 8 = 0\]
4. **Factorize the quadratic equation:**
   \[x^2 - 4x + 2x - 8 = 0\]
   \[x(x - 4) + 2(x - 4) = 0\]
   \[(x - 4)(x + 2) = 0\]
   \[\implies x = 4 \quad \text{or} \quad x = -2\]
5. **Verify roots against the domain (\(x > 2\)):**
   - \(x = -2\) does not satisfy \(x > 2\) (makes \(\log_2(-2)\) and \(\log_2(-4)\) undefined), so \(x = -2\) is **discarded**.
   - \(x = 4\) satisfies \(x > 2\). Check: \(\log_2(4) + \log_2(4 - 2) = \log_2(4) + \log_2(2) = 2 + 1 = 3\) (LHS \(=\) RHS).

**Final Answer:** \(x = 4\)

---

### Model Question Paper – 2

#### Q7. The HCF and LCM of two numbers are 15 and 420 respectively. If one number is 60, find the other number. Verify the relationship between HCF, LCM and the two numbers.

**Given Data:**

- \(\text{HCF} = 15\)
- \(\text{LCM} = 420\)
- First number (\(a\)) \(= 60\)
- Let the other (second) number be \(b\).

**Formula / Rule:**

For any two positive integers \(a\) and \(b\), the product of the two numbers equals the product of their HCF and LCM:

\[a \times b = \text{HCF}(a, b) \times \text{LCM}(a, b)\]

**Step-by-Step Solution:**

1. **Find the Other Number (\(b\)):**
   \[\begin{aligned}
   60 \times b &= 15 \times 420 \\
   b &= \frac{15 \times 420}{60} \\
   b &= 15 \times 7 \quad (\text{since } 420 \div 60 = 7) \\
   b &= 105
   \end{aligned}\]
   Thus, the other number is \(105\).
2. **Verify the Relationship (\(a \times b = \text{HCF} \times \text{LCM}\)):**
   - \(\text{LHS (Product of the two numbers)} = a \times b = 60 \times 105 = 6300\)
   - \(\text{RHS (Product of HCF and LCM)} = 15 \times 420 = 6300\)
   - Since \(\text{LHS} = \text{RHS} = 6300\), the relationship \(a \times b = \text{HCF} \times \text{LCM}\) is verified.
3. **Cross-Check via Prime Factorization:**
   - \(60 = 2^2 \times 3^1 \times 5^1\)
   - \(105 = 3^1 \times 5^1 \times 7^1\)
   - \(\text{HCF}(60, 105) = 3^1 \times 5^1 = 15\) (matches given HCF)
   - \(\text{LCM}(60, 105) = 2^2 \times 3^1 \times 5^1 \times 7^1 = 4 \times 3 \times 5 \times 7 = 420\) (matches given LCM)

**Final Answer:** The other number is \(105\), and the relationship \(a \times b = \text{HCF} \times \text{LCM}\) is verified (\(60 \times 105 = 15 \times 420 = 6300\)).

---

#### Q8. By selling an article for ₹3,720, a shopkeeper incurs a loss of 7%. Find its cost price. At what price should the shopkeeper sell the same article to earn a profit of 15%?

**Given Data:**

- First Selling Price (\(\text{SP}_1\)) \(= \text{₹}3,720\)
- Loss percentage (\(L\%\)) \(= 7\%\)
- Desired Profit percentage (\(P\%\)) \(= 15\%\)

**Formulas:**

\[\text{CP} = \frac{\text{SP}_1 \times 100}{100 - L}, \qquad \text{SP}_2 = \text{CP} \times \left(\frac{100 + P}{100}\right)\]

**Step-by-Step Solution:**

1. **Find the Cost Price (\(\text{CP}\)):**
   \[\begin{aligned}
   \text{CP} &= \frac{3720 \times 100}{100 - 7} \\
   &= \frac{3720 \times 100}{93} \\
   &= 40 \times 100 \quad (\text{since } 3720 \div 93 = 40) \\
   &= \text{₹}4,000
   \end{aligned}\]
2. **Find the New Selling Price (\(\text{SP}_2\)) for a \(15\%\) Profit:**
   \[\begin{aligned}
   \text{SP}_2 &= 4000 \times \left(\frac{100 + 15}{100}\right) \\
   &= 4000 \times \frac{115}{100} \\
   &= 40 \times 115 \\
   &= \text{₹}4,600
   \end{aligned}\]

*(Verification: At \(\text{CP} = \text{₹}4,000\), a \(7\%\) loss is \(0.07 \times 4000 = \text{₹}280 \implies \text{SP}_1 = 4000 - 280 = \text{₹}3,720\); a \(15\%\) profit is \(0.15 \times 4000 = \text{₹}600 \implies \text{SP}_2 = 4000 + 600 = \text{₹}4,600\).)*

**Final Answer:** Cost Price \(= \text{₹}4,000\); New Selling Price for \(15\%\) profit \(= \text{₹}4,600\).

---

#### Q9. The monthly incomes of A and B are in the ratio 5 : 6, while their monthly expenditures are in the ratio 3 : 4. If both save ₹8,000 every month, find their respective monthly incomes and expenditures.

**Given Data:**

- Ratio of monthly incomes of A and B \(= 5 : 6\)
- Ratio of monthly expenditures of A and B \(= 3 : 4\)
- Monthly savings of A \(= \text{₹}8,000\) and Monthly savings of B \(= \text{₹}8,000\)

**Formula / Rule:**

\[\text{Monthly Income} - \text{Monthly Expenditure} = \text{Monthly Savings}\]

**Step-by-Step Solution:**

1. **Define Variables & Form Equations:**
   Let the monthly incomes of A and B be \(5x\) and \(6x\) respectively, and their monthly expenditures be \(3y\) and \(4y\) respectively (in \(\text{₹}\)).
   \[\begin{aligned}
   5x - 3y &= 8000 \qquad &\text{--- (1)} \\
   6x - 4y &= 8000 \qquad &\text{--- (2)}
   \end{aligned}\]
2. **Solve the Linear System (Elimination Method):**
   Multiply Equation (1) by \(4\) and Equation (2) by \(3\) to equalize the coefficients of \(y\):
   \[\begin{aligned}
   20x - 12y &= 32000 \qquad &\text{--- (3)} \\
   18x - 12y &= 24000 \qquad &\text{--- (4)}
   \end{aligned}\]
   Subtract Equation (4) from Equation (3):
   \[\begin{aligned}
   (20x - 12y) - (18x - 12y) &= 32000 - 24000 \\
   2x &= 8000 \\
   x &= 4000
   \end{aligned}\]
   Substitute \(x = 4000\) into Equation (1):
   \[\begin{aligned}
   5(4000) - 3y &= 8000 \\
   20000 - 3y &= 8000 \\
   3y &= 20000 - 8000 = 12000 \\
   y &= \frac{12000}{3} = 4000
   \end{aligned}\]
3. **Calculate Respective Incomes and Expenditures:**
   - Monthly Income of A \(= 5x = 5 \times 4000 = \text{₹}20,000\)
   - Monthly Income of B \(= 6x = 6 \times 4000 = \text{₹}24,000\)
   - Monthly Expenditure of A \(= 3y = 3 \times 4000 = \text{₹}12,000\)
   - Monthly Expenditure of B \(= 4y = 4 \times 4000 = \text{₹}16,000\)

*(Verification: Income ratio \(= 20000 : 24000 = 5 : 6\); Expenditure ratio \(= 12000 : 16000 = 3 : 4\); Savings of A \(= 20000 - 12000 = \text{₹}8,000\); Savings of B \(= 24000 - 16000 = \text{₹}8,000\).)*

**Final Answer:** Monthly incomes are \(\text{₹}20,000\) (A) and \(\text{₹}24,000\) (B); monthly expenditures are \(\text{₹}12,000\) (A) and \(\text{₹}16,000\) (B).

---

#### Q10. How many four-digit numbers can be formed using the digits 0, 1, 2, 3, 4 and 6 without repetition? How many of these numbers will end with 0?

**Given Data:**

- Available digits: \(\{0, 1, 2, 3, 4, 6\}\) (total \(6\) distinct digits)
- Number of places to fill: \(4\) (Thousands, Hundreds, Tens, Units)
- Condition: Repetition of digits is **not allowed** (and a 4-digit number cannot start with \(0\)).

**Rule (Fundamental Principle of Counting / Permutations):**

If a sequence of \(k\) choices can be made in \(n_1, n_2, \dots, n_k\) ways respectively, the total number of arrangements is \(n_1 \times n_2 \times \dots \times n_k\).

**Step-by-Step Solution:**

1. **Total 4-Digit Numbers Without Repetition:**
   - **Thousands place:** Cannot be \(0\), so it can be filled by any of the \(5\) non-zero digits \(\{1, 2, 3, 4, 6\}\) \(\implies 5\text{ ways}\).
   - **Hundreds place:** After using \(1\) non-zero digit, \(5\) digits remain (including \(0\)) \(\implies 5\text{ ways}\).
   - **Tens place:** After using \(2\) digits, \(4\) digits remain \(\implies 4\text{ ways}\).
   - **Units place:** After using \(3\) digits, \(3\) digits remain \(\implies 3\text{ ways}\).
   \[\text{Total 4-digit numbers} = 5 \times 5 \times 4 \times 3 = 300\]
   *(Check using permutations: \(5 \times {}^5P_3 = 5 \times \frac{5!}{(5 - 3)!} = 5 \times 60 = 300\), or \({}^6P_4 - {}^5P_3 = 360 - 60 = 300\).)*
2. **4-Digit Numbers Ending with \(0\) (Without Repetition):**
   Fix the **Units place** as \(0\):
   - **Units place:** Fixed as \(0\) \(\implies 1\text{ way}\).
   - **Thousands place:** Any of the \(5\) remaining non-zero digits \(\{1, 2, 3, 4, 6\}\) \(\implies 5\text{ ways}\).
   - **Hundreds place:** Any of the \(4\) remaining digits \(\implies 4\text{ ways}\).
   - **Tens place:** Any of the \(3\) remaining digits \(\implies 3\text{ ways}\).
   \[\text{4-digit numbers ending with } 0 = 5 \times 4 \times 3 \times 1 = 60\]
   *(Check using permutations: \({}^5P_3 = \frac{5!}{(5 - 3)!} = 5 \times 4 \times 3 = 60\).)*

**Final Answer:** Total four-digit numbers \(= 300\); Four-digit numbers ending with \(0\) \(= 60\).

---

#### Q11. Three unbiased coins are tossed simultaneously. Find the probability of getting: (i) Exactly two heads. (ii) At least one tail.

**Given Data:**

Three unbiased (fair) coins are tossed simultaneously. Each coin has \(2\) equally likely outcomes: Head (\(\text{H}\)) or Tail (\(\text{T}\)).

**Formula:**

\[P(E) = \frac{n(E)}{n(S)}\]

where \(n(E)\) is the number of favorable outcomes and \(n(S)\) is the total number of outcomes in the sample space \(S\).

**Step-by-Step Solution:**

1. **Sample Space (\(S\)):**
   Total number of outcomes \(= 2^3 = 8\). The explicit sample space is:
   \[S = \{\text{HHH},\, \text{HHT},\, \text{HTH},\, \text{THH},\, \text{HTT},\, \text{THT},\, \text{TTH},\, \text{TTT}\}\]
   Hence, \(n(S) = 8\).
2. **(i) Probability of Getting Exactly Two Heads:**
   Let \(A\) be the event of getting exactly two heads:
   \[A = \{\text{HHT},\, \text{HTH},\, \text{THH}\} \implies n(A) = 3\]
   \[P(A) = \frac{n(A)}{n(S)} = \frac{3}{8}\]
3. **(ii) Probability of Getting At Least One Tail:**
   Let \(B\) be the event of getting at least one tail (\(1\), \(2\), or \(3\) tails):
   \[B = \{\text{HHT},\, \text{HTH},\, \text{THH},\, \text{HTT},\, \text{THT},\, \text{TTH},\, \text{TTT}\} \implies n(B) = 7\]
   \[P(B) = \frac{n(B)}{n(S)} = \frac{7}{8}\]
   *(Verification via Complement Rule: The only outcome without a tail is \(B' = \{\text{HHH}\}\) with \(P(B') = \frac{1}{8}\), so \(P(B) = 1 - P(B') = 1 - \frac{1}{8} = \frac{7}{8}\)).*

**Final Answer:** (i) \(\frac{3}{8}\) (or \(0.375\)); (ii) \(\frac{7}{8}\) (or \(0.875\)).

---

#### Q12. The 6th term of an Arithmetic Progression is 23, and its 13th term is 51. Find the first term and common difference of the progression.

**Given Data:**

- \(6\text{th}\) term (\(T_6\)) \(= 23\)
- \(13\text{th}\) term (\(T_{13}\)) \(= 51\)

**Formula (\(n\text{th}\) Term of an Arithmetic Progression):**

Let \(a\) be the first term and \(d\) be the common difference. Then:

\[T_n = a + (n - 1)d\]

**Step-by-Step Solution:**

1. **Form the System of Linear Equations:**
   - For \(n = 6\): \(T_6 = a + (6 - 1)d \implies a + 5d = 23 \quad \text{--- (1)}\)
   - For \(n = 13\): \(T_{13} = a + (13 - 1)d \implies a + 12d = 51 \quad \text{--- (2)}\)
2. **Find the Common Difference (\(d\)):**
   Subtract Equation (1) from Equation (2):
   \[\begin{aligned}
   (a + 12d) - (a + 5d) &= 51 - 23 \\
   7d &= 28 \\
   d &= \frac{28}{7} = 4
   \end{aligned}\]
3. **Find the First Term (\(a\)):**
   Substitute \(d = 4\) into Equation (1):
   \[\begin{aligned}
   a + 5(4) &= 23 \\
   a + 20 &= 23 \\
   a &= 23 - 20 = 3
   \end{aligned}\]

*(Verification: With \(a = 3\) and \(d = 4\), \(T_6 = 3 + 5(4) = 23\) and \(T_{13} = 3 + 12(4) = 3 + 48 = 51\). Both match the given data.)*

**Final Answer:** First term (\(a\)) \(= 3\); Common difference (\(d\)) \(= 4\).

---

### Model Question Paper – 3

#### Q7. An article marked at ₹5,000 is sold after allowing two successive discounts of 20% and 10%. Find the final selling price and the equivalent single discount percentage.

**Given Data:**

- Marked Price (\(\text{MP}\)) \(= \text{₹}5,000\)
- First Discount (\(d_1\)) \(= 20\%\)
- Second Discount (\(d_2\)) \(= 10\%\)

**Formulas:**

\[\text{SP} = \text{MP} \times \left(1 - \frac{d_1}{100}\right) \times \left(1 - \frac{d_2}{100}\right)\]

\[\text{Equivalent Single Discount Percentage } (D) = \left(\frac{\text{MP} - \text{SP}}{\text{MP}}\right) \times 100\% = \left(d_1 + d_2 - \frac{d_1 \times d_2}{100}\right)\%\]

**Step-by-Step Solution:**

1. **Price after the first discount (\(20\%\) on \(\text{₹}5,000\)):**

\[\text{First Discount} = 20\% \text{ of } 5000 = \frac{20}{100} \times 5000 = \text{₹}1,000\]

\[\text{Price after first discount} = 5000 - 1000 = \text{₹}4,000\]

2. **Final Selling Price after the second discount (\(10\%\) on \(\text{₹}4,000\)):**

\[\text{Second Discount} = 10\% \text{ of } 4000 = \frac{10}{100} \times 4000 = \text{₹}400\]

\[\text{Final Selling Price } (\text{SP}) = 4000 - 400 = \text{₹}3,600\]

*(Check via direct formula: \(\text{SP} = 5000 \times \frac{80}{100} \times \frac{90}{100} = 5000 \times 0.8 \times 0.9 = \text{₹}3,600\).)*

3. **Equivalent Single Discount Percentage:**

\[\text{Total Discount Amount} = \text{MP} - \text{SP} = 5000 - 3600 = \text{₹}1,400\]

\[\text{Equivalent Single Discount Percentage} = \left(\frac{1400}{5000}\right) \times 100\% = 28\%\]

*(Check via formula: \(D = 20 + 10 - \frac{20 \times 10}{100} = 30 - 2 = 28\%\).)*

**Final Answer:** Final Selling Price \(= \text{₹}3,600\) and Equivalent Single Discount Percentage \(= 28\%\).

---

#### Q8. A car travels from one city to another at 40 km/hr and returns along the same route at 60 km/hr. Find the average speed of the car for the entire journey.

**Given Data:**

- Speed during onward journey (\(v_1\)) \(= 40\text{ km/hr}\)
- Speed during return journey (\(v_2\)) \(= 60\text{ km/hr}\)
- The return journey is along the same route, so both one-way distances are equal (let each be \(d\text{ km}\)).

**Formula / Rule:**

\[\text{Average Speed} = \frac{\text{Total Distance}}{\text{Total Time}}\]

For two equal distances covered at speeds \(v_1\) and \(v_2\), the average speed is the harmonic mean of \(v_1\) and \(v_2\):

\[\text{Average Speed} = \frac{2 v_1 v_2}{v_1 + v_2}\]

**Step-by-Step Solution:**

1. **Total Distance and Total Time (First-Principles Method):**

- Time taken for onward journey: \(t_1 = \frac{d}{40}\text{ hours}\)
- Time taken for return journey: \(t_2 = \frac{d}{60}\text{ hours}\)

\[\text{Total Distance} = d + d = 2d\text{ km}\]

\[\text{Total Time} = t_1 + t_2 = \frac{d}{40} + \frac{d}{60} = d\left(\frac{3 + 2}{120}\right) = \frac{5d}{120} = \frac{d}{24}\text{ hours}\]

2. **Compute Average Speed:**

\[\begin{aligned}
\text{Average Speed} &= \frac{2d}{d / 24} \\
&= 2d \times \frac{24}{d} \\
&= 48\text{ km/hr}
\end{aligned}\]

*(Verification using harmonic mean formula: \(\text{Average Speed} = \frac{2 \times 40 \times 60}{40 + 60} = \frac{4800}{100} = 48\text{ km/hr}\).)*

**Final Answer:** \(48\text{ km/hr}\)

---

#### Q9. Two inlet pipes A and B can fill a tank in 10 hours and 15 hours respectively. An outlet pipe C can empty the full tank in 30 hours. Find the time required to fill the empty tank when all three pipes are opened together.

**Given Data:**

- Time taken by inlet pipe \(A\) to fill the tank \(= 10\text{ hours}\)
- Time taken by inlet pipe \(B\) to fill the tank \(= 15\text{ hours}\)
- Time taken by outlet pipe \(C\) to empty the full tank \(= 30\text{ hours}\)

**Formula / Rule (Pipes and Cisterns – Unitary Method):**

- If an inlet pipe fills a tank in \(n\text{ hours}\), part filled in \(1\text{ hour} = +\frac{1}{n}\).
- If an outlet pipe empties a tank in \(m\text{ hours}\), part emptied in \(1\text{ hour} = -\frac{1}{m}\).

\[\text{Net part filled in } 1\text{ hour} = \frac{1}{A} + \frac{1}{B} - \frac{1}{C}, \qquad \text{Time to fill} = \frac{1}{\text{Net part filled in } 1\text{ hour}}\]

**Step-by-Step Solution:**

1. **Work done by each pipe in \(1\text{ hour}\):**

- Part of the tank filled by pipe \(A\) in \(1\text{ hour} = \frac{1}{10}\)
- Part of the tank filled by pipe \(B\) in \(1\text{ hour} = \frac{1}{15}\)
- Part of the tank emptied by pipe \(C\) in \(1\text{ hour} = \frac{1}{30}\)

2. **Net part of the tank filled in \(1\text{ hour}\) when all three pipes are open together:**

\[\begin{aligned}
\text{Net work in } 1\text{ hour} &= \frac{1}{10} + \frac{1}{15} - \frac{1}{30} \\
&= \frac{3 + 2 - 1}{30} \qquad \left(\text{since }\text{LCM}(10, 15, 30) = 30\right) \\
&= \frac{4}{30} = \frac{2}{15}
\end{aligned}\]

3. **Time required to fill the empty tank completely:**

\[\text{Time Required} = \frac{1}{2 / 15} = \frac{15}{2} = 7.5\text{ hours} = 7\text{ hours } 30\text{ minutes}\]

*(LCM Method Check: Let tank capacity \(= \text{LCM}(10, 15, 30) = 30\text{ units}\). Pipe \(A = +3\text{ units/hr}\), Pipe \(B = +2\text{ units/hr}\), Pipe \(C = -1\text{ unit/hr}\). Net rate \(= 3 + 2 - 1 = 4\text{ units/hr}\). Time \(= \frac{30}{4} = 7.5\text{ hours}\).)*

**Final Answer:** \(7.5\text{ hours}\) (or \(7\text{ hours } 30\text{ minutes}\))

---

#### Q10. Study the following table showing the number of candidates who appeared and qualified in a competitive examination.

| State | Appeared | Qualified |
| :--- | :--- | :--- |
| A | 4,000 | 800 |
| B | 5,000 | 750 |
| C | 6,000 | 1,200 |
| D | 5,000 | 1,000 |

**Formulas:**

\[\text{Qualification Percentage of a State} = \left(\frac{\text{Qualified}}{\text{Appeared}}\right) \times 100\%, \qquad \text{Overall Qualification Percentage} = \left(\frac{\text{Total Qualified}}{\text{Total Appeared}}\right) \times 100\%\]

**Step-by-Step Solution:**

1. **(i) Total number of candidates who appeared from all four states:**

\[\text{Total Appeared} = 4000 + 5000 + 6000 + 5000 = 20,000\]

2. **(ii) Qualification percentage of State B:**

\[\text{Qualification Percentage (State B)} = \left(\frac{750}{5000}\right) \times 100\% = \frac{750}{50}\% = 15\%\]

3. **(iii) State that recorded the highest qualification percentage:**

Calculate the qualification percentage for each state:

- **State A:** \(\left(\frac{800}{4000}\right) \times 100\% = \frac{800}{40}\% = 20\%\)
- **State B:** \(\left(\frac{750}{5000}\right) \times 100\% = \frac{750}{50}\% = 15\%\)
- **State C:** \(\left(\frac{1200}{6000}\right) \times 100\% = \frac{1200}{60}\% = 20\%\)
- **State D:** \(\left(\frac{1000}{5000}\right) \times 100\% = \frac{1000}{50}\% = 20\%\)

Comparing all four states, **States A, C, and D** all tied for the highest qualification percentage at \(20\%\) (while State B recorded \(15\%\)).

4. **(iv) Overall qualification percentage for all four states combined:**

\[\text{Total Qualified} = 800 + 750 + 1200 + 1000 = 3,750\]

\[\text{Overall Qualification Percentage} = \left(\frac{3750}{20000}\right) \times 100\% = \frac{3750}{200}\% = \frac{75}{4}\% = 18.75\%\]

**Final Answer:**

- **(i)** \(20,000\) candidates
- **(ii)** \(15\%\)
- **(iii)** States A, C, and D (all tied at the highest rate of \(20\%\))
- **(iv)** \(18.75\%\)

---

#### Q11. A committee of 5 members is to be selected from 8 boys and 4 girls. Find the number of ways in which the committee can be formed so that it contains at least 3 girls.

**Given Data:**

- Number of boys \(= 8\)
- Number of girls \(= 4\)
- Committee size to be selected \(= 5\) members
- Condition: The committee must contain **at least \(3\) girls** (i.e., \(3\) or \(4\) girls, since only \(4\) girls are available).

**Formula / Rule (Combinations & Counting Principles):**

\[{}^nC_r = \frac{n!}{r!\,(n - r)!}\]

Since selection order does not matter, use combinations. The mutually exclusive cases are combined using the Addition Principle, and selections within each case use the Multiplication Principle.

**Step-by-Step Solution:**

1. **Case 1: Committee has \(3\) girls and \(2\) boys**

\[\text{Ways for Case 1} = {}^4C_3 \times {}^8C_2\]

- \({}^4C_3 = \frac{4!}{3!\,1!} = 4\)
- \({}^8C_2 = \frac{8 \times 7}{2 \times 1} = 28\)

\[\text{Ways for Case 1} = 4 \times 28 = 112\]

2. **Case 2: Committee has \(4\) girls and \(1\) boy**

\[\text{Ways for Case 2} = {}^4C_4 \times {}^8C_1\]

- \({}^4C_4 = \frac{4!}{4!\,0!} = 1\)
- \({}^8C_1 = 8\)

\[\text{Ways for Case 2} = 1 \times 8 = 8\]

3. **Total Number of Ways:**

\[\text{Total Ways} = \text{Case 1} + \text{Case 2} = 112 + 8 = 120\]

**Final Answer:** \(120\text{ ways}\)

---

#### Q12. Using the laws of logarithms, simplify the following expression and find its value: \(\log_2 32 + \log_3 81 - \log_5 25\)

**Given Expression:**

\[\log_2 32 + \log_3 81 - \log_5 25\]

**Laws of Logarithms Used:**

- **Power Law:** \(\log_a(x^k) = k \log_a x\)
- **Identity Law:** \(\log_a a = 1\) (for \(a > 0,\, a \neq 1\))

**Step-by-Step Solution:**

1. **Express each number as a power of its corresponding base:**

- \(32 = 2 \times 2 \times 2 \times 2 \times 2 = 2^5\)
- \(81 = 3 \times 3 \times 3 \times 3 = 3^4\)
- \(25 = 5 \times 5 = 5^2\)

2. **Substitute the exponential forms into the expression:**

\[\log_2 32 + \log_3 81 - \log_5 25 = \log_2(2^5) + \log_3(3^4) - \log_5(5^2)\]

3. **Apply the Power Law (\(\log_a(x^k) = k\log_a x\)):**

\[= 5\log_2 2 + 4\log_3 3 - 2\log_5 5\]

4. **Apply the Identity Law (\(\log_a a = 1\)) and simplify:**

\[\begin{aligned}
&= 5(1) + 4(1) - 2(1) \\
&= 5 + 4 - 2 \\
&= 7
\end{aligned}\]

**Final Answer:** \(7\)

---

### Model Question Paper – 4

#### Q7. Find the least positive number greater than 10 that leaves a remainder of 4 when divided by each of 6, 8 and 10.

**Given Data:**

- Divisors: \(6\), \(8\), and \(10\)
- Common Remainder (\(r\)) \(= 4\)
- Condition: Required positive integer \(N > 10\)

**Formula / Rule:**

Any positive integer leaving the same remainder \(r\) when divided by \(a, b, c\) is of the form:

\[N = k \times \text{LCM}(a, b, c) + r \qquad (k = 0, 1, 2, \dots)\]

**Step-by-Step Working:**

1. **Prime Factorization of the Divisors:**
   - \(6 = 2^1 \times 3^1\)
   - \(8 = 2^3\)
   - \(10 = 2^1 \times 5^1\)
2. **Find \(\text{LCM}(6, 8, 10)\):** Take the product of the highest powers of all prime factors:
   \[\text{LCM}(6, 8, 10) = 2^3 \times 3^1 \times 5^1 = 8 \times 3 \times 5 = 120\]
3. **Determine the Least Valid Number (\(N > 10\)):**
   - For \(k = 0\): \(N = 0 \times 120 + 4 = 4\) (rejected because \(4 \ngtr 10\)).
   - For \(k = 1\): \(N = 1 \times 120 + 4 = 124\) (valid because \(124 > 10\)).
4. **Verification:**
   - \(124 = 6 \times 20 + 4\) (Remainder \(= 4\))
   - \(124 = 8 \times 15 + 4\) (Remainder \(= 4\))
   - \(124 = 10 \times 12 + 4\) (Remainder \(= 4\))

**Final Answer:** \(124\)

---

#### Q8. The average of 17 numbers is 28. The average of the first 9 numbers is 25, and the average of the last 9 numbers is 32. Find the ninth number.

**Given Data:**

- Total count of numbers \(= 17\), Average of all \(17\) numbers \(= 28\)
- Count of first \(9\) numbers \(= 9\), Average of first \(9\) numbers \(= 25\)
- Count of last \(9\) numbers \(= 9\), Average of last \(9\) numbers \(= 32\)

**Formula / Rule:**

\[\text{Sum of observations} = \text{Average} \times \text{Number of observations}\]

Since the \(9^{\text{th}}\) number belongs to both the first \(9\) numbers and the last \(9\) numbers, it is counted twice when their sums are added:

\[\text{9th Number} = (\text{Sum of first } 9 \text{ numbers} + \text{Sum of last } 9 \text{ numbers}) - \text{Sum of all } 17 \text{ numbers}\]

**Step-by-Step Working:**

1. **Sum of all \(17\) numbers (\(S_{17}\)):**
   \[S_{17} = 17 \times 28 = 476\]
2. **Sum of the first \(9\) numbers (\(S_{\text{first } 9}\)):**
   \[S_{\text{first } 9} = 9 \times 25 = 225\]
3. **Sum of the last \(9\) numbers (\(S_{\text{last } 9}\)):**
   \[S_{\text{last } 9} = 9 \times 32 = 288\]
4. **Combined sum of first \(9\) and last \(9\) numbers:**
   \[S_{\text{first } 9} + S_{\text{last } 9} = 225 + 288 = 513\]
5. **Find the \(9^{\text{th}}\) number:**
   \[\text{9th Number} = 513 - 476 = 37\]

*Verification:* Sum of first \(8\) numbers \(= 225 - 37 = 188\); sum of last \(8\) numbers \(= 288 - 37 = 251\); total sum \(= 188 + 37 + 251 = 476\).

**Final Answer:** \(37\)

---

#### Q9. A and B start a business by investing ₹40,000 and ₹50,000 respectively. After 4 months, A withdraws half of the capital, while B continues with the original investment. If the total profit at the end of one year is ₹46,000, find the profit share of each partner.

**Given Data:**

- Total business duration \(= 1\text{ year} = 12\text{ months}\)
- Partner A: Invests \(\text{₹}40,000\) for the first \(4\text{ months}\); then withdraws half (\(\frac{1}{2} \times \text{₹}40,000 = \text{₹}20,000\)), leaving \(\text{₹}20,000\) invested for the remaining \(12 - 4 = 8\text{ months}\).
- Partner B: Invests \(\text{₹}50,000\) for the full \(12\text{ months}\).
- Total Profit \(= \text{₹}46,000\)

**Formula / Rule (Compound Partnership):**

Profit is distributed in the ratio of each partner's equivalent capital-months (\(\text{Investment} \times \text{Time}\)):

\[\text{Profit Ratio } (A : B) = \sum (\text{Capital}_A \times \text{Months}_A) : \sum (\text{Capital}_B \times \text{Months}_B)\]

\[\text{Partner's Share} = \left(\frac{\text{Partner's Ratio Part}}{\text{Total Ratio Parts}}\right) \times \text{Total Profit}\]

**Step-by-Step Working:**

1. **Equivalent \(1\)-month capital of A:**
   \[\text{A's Capital-Months} = (40,000 \times 4) + (20,000 \times 8) = 1,60,000 + 1,60,000 = \text{₹}3,20,000\]
2. **Equivalent \(1\)-month capital of B:**
   \[\text{B's Capital-Months} = 50,000 \times 12 = \text{₹}6,00,000\]
3. **Profit-sharing ratio \(A : B\):**
   \[A : B = 3,20,000 : 6,00,000 = 32 : 60 = 8 : 15\]
   *(Dividing both terms by \(\text{HCF}(32, 60) = 4\); sum of ratio parts \(= 8 + 15 = 23\).)*
4. **A's Profit Share:**
   \[\text{A's Share} = \left(\frac{8}{23}\right) \times 46,000 = 8 \times 2,000 = \text{₹}16,000\]
5. **B's Profit Share:**
   \[\text{B's Share} = \left(\frac{15}{23}\right) \times 46,000 = 15 \times 2,000 = \text{₹}30,000\]

*Verification:* \(\text{₹}16,000 + \text{₹}30,000 = \text{₹}46,000\).

**Final Answer:** A's profit share \(= \text{₹}16,000\); B's profit share \(= \text{₹}30,000\)

---

#### Q10. Four married couples are to be seated in a row of eight seats. Find the number of ways in which they can be seated so that each husband and wife sit together.

**Given Data:**

- Number of married couples \(= 4\) (total \(8\) persons)
- Number of seats in a row \(= 8\)
- Condition: Each husband and wife \((H_i, W_i)\) must sit adjacent to each other.

**Method / Rule (Block / String Method & Multiplication Principle):**

Treat each married couple as one tied block/unit. There are \(n = 4\) distinct couple-blocks to arrange in a row, and within each block the \(2\) spouses can interchange their positions.

\[\text{Total Ways} = n! \times (2!)^n = 4! \times 2^4\]

**Step-by-Step Working:**

1. **Arrange the \(4\) couple-blocks in a row:**
   The \(4\) units \(\{(H_1 W_1), (H_2 W_2), (H_3 W_3), (H_4 W_4)\}\) can be arranged among themselves in \(4!\) ways:
   \[4! = 4 \times 3 \times 2 \times 1 = 24\text{ ways}\]
2. **Internal arrangements within each couple:**
   Each couple can sit in \(2! = 2\) orders (\(H_i W_i\) or \(W_i H_i\)). Across all \(4\) couples independently:
   \[2! \times 2! \times 2! \times 2! = 2^4 = 16\text{ ways}\]
3. **Total number of valid seating arrangements:**
   \[\text{Total Ways} = 4! \times 2^4 = 24 \times 16 = 384\]

**Final Answer:** \(384\text{ ways}\)

---

#### Q11. The following table shows the profit earned by a company during four years. (i) Construct a simple line graph representing the annual profit. (ii) Calculate the average annual profit. (iii) Find the percentage increase in profit from 2024 to 2025.

**Given Data:**

| Year | Profit (₹ in Lakhs) |
| :--- | :--- |
| 2022 | 28 |
| 2023 | 32 |
| 2024 | 24 |
| 2025 | 40 |

**(i) Simple Line Graph Representing the Annual Profit:**

```text
Profit (₹ in Lakhs)
50 |
40 |                                                   * (40)
   |                                                 /
32 |                       * (32)                  /
   |                     /   \                   /
28 |         * (28) ----/      \               /
   |                             \           /
24 |                               \       /
   |                                 * (24)
20 |
10 |
 0 +---------+-------------+-------------+-------------+-----> Year
           2022          2023          2024          2025

Scale: X-axis = 1 Year/tick | Y-axis = ₹10 Lakhs/div
Plotted Coordinates: (2022, 28), (2023, 32), (2024, 24), (2025, 40)
```

**(ii) Average Annual Profit:**

\[\text{Average Annual Profit} = \frac{\text{Sum of Annual Profits}}{\text{Number of Years}} = \frac{28 + 32 + 24 + 40}{4} = \frac{124}{4} = \text{₹}31\text{ Lakhs}\]

**(iii) Percentage Increase in Profit from 2024 to 2025:**

- Profit in \(2024 = \text{₹}24\text{ Lakhs}\); Profit in \(2025 = \text{₹}40\text{ Lakhs}\).
- Increase in Profit \(= 40 - 24 = \text{₹}16\text{ Lakhs}\).
- Percentage Increase:
  \[\text{Percentage Increase} = \left(\frac{\text{Increase}}{\text{Profit in 2024}}\right) \times 100\% = \left(\frac{16}{24}\right) \times 100\% = \frac{2}{3} \times 100\% = 66\frac{2}{3}\% \approx 66.67\%\]

**Final Answer:** (i) Line graph constructed above; (ii) Average annual profit \(= \text{₹}31\text{ Lakhs}\); (iii) Percentage increase from 2024 to 2025 \(= 66\frac{2}{3}\%\) (or \(66.67\%\))

---

#### Q12. A cylindrical water tank has a radius of 7 m and a height of 10 m. Find its curved surface area and total surface area. Take π = 22/7.

**Given Data:**

- Radius of the cylindrical tank (\(r\)) \(= 7\text{ m}\)
- Height of the cylindrical tank (\(h\)) \(= 10\text{ m}\)
- \(\pi = \frac{22}{7}\)

**Formulas (Right Circular Cylinder):**

\[\text{Curved Surface Area (CSA)} = 2\pi r h\]

\[\text{Total Surface Area (TSA)} = \text{CSA} + 2\pi r^2 = 2\pi r (r + h)\]

**Step-by-Step Working:**

1. **Curved Surface Area (\(\text{CSA}\)):**
   \[\text{CSA} = 2 \times \frac{22}{7} \times 7 \times 10 = 2 \times 22 \times 10 = 440\text{ m}^2\]
2. **Total Surface Area (\(\text{TSA}\)):**
   \[\text{TSA} = 2\pi r (r + h) = 2 \times \frac{22}{7} \times 7 \times (7 + 10) = 44 \times 17 = 748\text{ m}^2\]
   *(Check via area of two circular ends: \(2\pi r^2 = 2 \times \frac{22}{7} \times 49 = 308\text{ m}^2\), and \(\text{CSA} + 2\pi r^2 = 440 + 308 = 748\text{ m}^2\).)*

**Final Answer:** Curved Surface Area \(= 440\text{ m}^2\); Total Surface Area \(= 748\text{ m}^2\)

---

### Model Question Paper – 5

#### Q7. A trader purchases two articles for ₹2,000 and ₹3,000 respectively. The first article is sold at a profit of 20%, while the second article is sold at a loss of 10%. Find the overall profit or loss and its percentage.

**Given Data:**
- Cost Price of Article 1 (\(\text{CP}_1\)) \(= \text{₹}2,000\), sold at a profit of \(20\%\)
- Cost Price of Article 2 (\(\text{CP}_2\)) \(= \text{₹}3,000\), sold at a loss of \(10\%\)

**Formulas:**
\[\text{SP} = \text{CP} \times \left(1 + \frac{\text{Profit}\%}{100}\right), \qquad \text{SP} = \text{CP} \times \left(1 - \frac{\text{Loss}\%}{100}\right)\]
\[\text{Overall Profit} = \text{Total SP} - \text{Total CP} \quad (\text{if Total SP} > \text{Total CP}), \qquad \text{Overall Profit}\% = \left(\frac{\text{Overall Profit}}{\text{Total CP}}\right) \times 100\%\]

**Step-by-Step Solution:**
1. **Total Cost Price (\(\text{Total CP}\)):**
   \[\text{Total CP} = \text{CP}_1 + \text{CP}_2 = 2,000 + 3,000 = \text{₹}5,000\]
2. **Selling Price of Article 1 (\(\text{SP}_1\)) at \(20\%\) Profit:**
   \[\text{Profit}_1 = 20\% \text{ of } \text{₹}2,000 = \frac{20}{100} \times 2,000 = \text{₹}400\]
   \[\text{SP}_1 = \text{CP}_1 + \text{Profit}_1 = 2,000 + 400 = \text{₹}2,400\]
3. **Selling Price of Article 2 (\(\text{SP}_2\)) at \(10\%\) Loss:**
   \[\text{Loss}_2 = 10\% \text{ of } \text{₹}3,000 = \frac{10}{100} \times 3,000 = \text{₹}300\]
   \[\text{SP}_2 = \text{CP}_2 - \text{Loss}_2 = 3,000 - 300 = \text{₹}2,700\]
4. **Total Selling Price (\(\text{Total SP}\)):**
   \[\text{Total SP} = \text{SP}_1 + \text{SP}_2 = 2,400 + 2,700 = \text{₹}5,100\]
5. **Overall Profit or Loss:** Since \(\text{Total SP} \, (\text{₹}5,100) > \text{Total CP} \, (\text{₹}5,000)\), there is an **overall profit**:
   \[\text{Overall Profit} = 5,100 - 5,000 = \text{₹}100\]
   *(Check via net gain/loss: \(\text{Profit}_1 - \text{Loss}_2 = 400 - 300 = \text{₹}100\).)*
6. **Overall Profit Percentage:**
   \[\text{Overall Profit}\% = \left(\frac{100}{5,000}\right) \times 100\% = \frac{1}{50} \times 100\% = 2\%\]

**Final Answer:** There is an **overall profit of \(\text{₹}100\)**, and the **overall profit percentage is \(2\%\)**.

---

#### Q8. A, B and C can complete a job individually in 12, 18 and 36 days respectively. A and B work together for the first 3 days, after which C also joins. Find the total time required to complete the job.

**Given Data:**
- Time taken by A alone \(= 12\text{ days} \implies\) A's \(1\)-day work \(= \frac{1}{12}\)
- Time taken by B alone \(= 18\text{ days} \implies\) B's \(1\)-day work \(= \frac{1}{18}\)
- Time taken by C alone \(= 36\text{ days} \implies\) C's \(1\)-day work \(= \frac{1}{36}\)
- A and B work together for the first \(3\text{ days}\); thereafter A, B, and C work together until completion.

**Formula / Rule (Unitary Time & Work Method):**
\[\text{Work Done} = \text{Combined 1-Day Rate} \times \text{Days Worked}, \qquad \text{Time Remaining} = \frac{1 - \text{Work Done}}{\text{New Combined 1-Day Rate}}\]

**Step-by-Step Solution:**
1. **Combined \(1\)-Day Work of A and B:**
   \[\text{(A + B)'s 1-day work} = \frac{1}{12} + \frac{1}{18} = \frac{3 + 2}{36} = \frac{5}{36}\]
2. **Work Completed in the First \(3\) Days (by A and B):**
   \[\text{Work done in 3 days} = 3 \times \frac{5}{36} = \frac{15}{36} = \frac{5}{12}\]
3. **Remaining Work after \(3\) Days:**
   \[\text{Remaining work} = 1 - \frac{5}{12} = \frac{12 - 5}{12} = \frac{7}{12}\]
4. **Combined \(1\)-Day Work of A, B, and C Together:**
   \[\text{(A + B + C)'s 1-day work} = \frac{1}{12} + \frac{1}{18} + \frac{1}{36} = \frac{3 + 2 + 1}{36} = \frac{6}{36} = \frac{1}{6}\]
5. **Time Required to Complete the Remaining Work:**
   \[\text{Remaining time} = \frac{7/12}{1/6} = \frac{7}{12} \times 6 = \frac{7}{2} = 3.5\text{ days} \text{ (or } 3\tfrac{1}{2}\text{ days)}\]
6. **Total Time Required to Complete the Job:**
   \[\text{Total Time} = 3 + 3.5 = 6.5\text{ days} = \frac{13}{2}\text{ days}\]

*(Verification via LCM Unit Method: Let total work \(= \text{LCM}(12, 18, 36) = 36\text{ units}\). Daily rates: \(A = 3\), \(B = 2\), \(C = 1\). In \(3\text{ days}\), \(A + B\) complete \(3 \times (3 + 2) = 15\text{ units}\). Remaining \(= 36 - 15 = 21\text{ units}\). Together \(A + B + C\) do \(3 + 2 + 1 = 6\text{ units/day}\), taking \(\frac{21}{6} = 3.5\text{ days}\). Total \(= 3 + 3.5 = 6.5\text{ days}\).)*

**Final Answer:** The total time required to complete the job is **\(6.5\text{ days}\)** (or **\(6\frac{1}{2}\text{ days}\)** / **\(6\text{ days } 12\text{ hours}\)**).

---

#### Q9. A father's present age is three times his son's present age. After 12 years, the father's age will be twice his son's age. Find their present ages by forming and solving a linear equation.

**Given Data:**
- Father's present age \(= 3 \times (\text{Son's present age})\)
- After \(12\text{ years}\), Father's age \(= 2 \times (\text{Son's age after } 12\text{ years})\)

**Rule (Linear Equation in One Variable):** Assign a single variable \(x\) to the son's present age, express all ages in terms of \(x\) at both time instants, equate the future condition, and solve for \(x\).

**Step-by-Step Solution:**
1. **Define Variables:**
   - Let the son's present age be \(x\text{ years}\).
   - Then the father's present age \(= 3x\text{ years}\).
2. **Ages After \(12\text{ Years}\):**
   - Son's age after \(12\text{ years} = (x + 12)\text{ years}\).
   - Father's age after \(12\text{ years} = (3x + 12)\text{ years}\).
3. **Form the Linear Equation:** Since the father's age after \(12\text{ years}\) will be twice the son's age then:
   \[3x + 12 = 2(x + 12)\]
4. **Solve the Linear Equation:**
   \[3x + 12 = 2x + 24\]
   \[3x - 2x = 24 - 12\]
   \[x = 12\]
5. **Calculate Present Ages:**
   - Son's present age \(= x = 12\text{ years}\)
   - Father's present age \(= 3x = 3 \times 12 = 36\text{ years}\)

*(Verification: At present, \(36 = 3 \times 12\). After \(12\text{ years}\), father is \(36 + 12 = 48\text{ years}\) and son is \(12 + 12 = 24\text{ years}\), where \(48 = 2 \times 24\).)*

**Final Answer:** The **son's present age is \(12\text{ years}\)** and the **father's present age is \(36\text{ years}\)**.

---

#### Q10. A bag contains 5 red balls and 3 blue balls. Two balls are drawn at random without replacement. Find the probability that: (i) Both balls are red. (ii) The two balls are of different colours.

**Given Data:**
- Number of red balls \(= 5\)
- Number of blue balls \(= 3\)
- Total number of balls \(= 5 + 3 = 8\)
- Number of balls drawn \(= 2\) (without replacement)

**Formulas:**
\[P(E) = \frac{n(E)}{n(S)}, \qquad {}^nC_r = \frac{n!}{r!(n - r)!}\]

**Step-by-Step Solution:**

**Total Number of Possible Outcomes \(n(S)\):** Choosing any \(2\) balls out of \(8\):
\[n(S) = {}^8C_2 = \frac{8 \times 7}{2 \times 1} = 28\]

1. **(i) Probability that both balls are red:**
   - Number of ways to draw \(2\) red balls out of \(5\) red balls:
     \[n(E_1) = {}^5C_2 = \frac{5 \times 4}{2 \times 1} = 10\]
   - Required probability:
     \[P(\text{Both red}) = \frac{n(E_1)}{n(S)} = \frac{10}{28} = \frac{5}{14}\]
   - *(Alternative sequential check: \(P(\text{1st Red and 2nd Red}) = \frac{5}{8} \times \frac{4}{7} = \frac{20}{56} = \frac{5}{14}\).)*
2. **(ii) Probability that the two balls are of different colours:**
   - Two balls of different colours means selecting \(1\) red ball from \(5\) and \(1\) blue ball from \(3\):
     \[n(E_2) = {}^5C_1 \times {}^3C_1 = 5 \times 3 = 15\]
   - Required probability:
     \[P(\text{Different colours}) = \frac{n(E_2)}{n(S)} = \frac{15}{28}\]
   - *(Alternative sequential check: \(P(\text{RB}) + P(\text{BR}) = \left(\frac{5}{8} \times \frac{3}{7}\right) + \left(\frac{3}{8} \times \frac{5}{7}\right) = \frac{15}{56} + \frac{15}{56} = \frac{30}{56} = \frac{15}{28}\).)*

*(Total probability check: \(P(\text{Both blue}) = \frac{ {}^3C_2}{28} = \frac{3}{28}\); sum \(= \frac{10}{28} + \frac{15}{28} + \frac{3}{28} = \frac{28}{28} = 1\).)*

**Final Answer:**
- **(i)** Probability that both balls are red \(= \mathbf{\frac{5}{14}}\) (approx. \(0.3571\)).
- **(ii)** Probability that the two balls are of different colours \(= \mathbf{\frac{15}{28}}\) (approx. \(0.5357\)).

---

#### Q11. Solve the following problems on Geometric Progression: (i) Find the sum to infinity of the geometric progression 24, 8, 8/3, ... (ii) Insert one positive Geometric Mean between 9 and 81.

**Part (i): Sum to Infinity of the G.P. \(24, \, 8, \, \frac{8}{3}, \, \dots\)**

**Given Data:** First term \(a = 24\), second term \(T_2 = 8\), third term \(T_3 = \frac{8}{3}\).

**Formula:** For an infinite Geometric Progression with \(|r| < 1\):
\[r = \frac{T_2}{T_1}, \qquad S_\infty = \frac{a}{1 - r} \quad (|r| < 1)\]

**Step-by-Step Solution (i):**
1. **Find the Common Ratio (\(r\)):**
   \[r = \frac{8}{24} = \frac{1}{3} \qquad \left(\text{Check: } \frac{T_3}{T_2} = \frac{8/3}{8} = \frac{1}{3}\right)\]
2. **Verify Convergence Condition:** Since \(|r| = \left|\frac{1}{3}\right| = \frac{1}{3} < 1\), the sum to infinity exists.
3. **Substitute into \(S_\infty\) Formula:**
   \[S_\infty = \frac{24}{1 - \frac{1}{3}} = \frac{24}{\frac{2}{3}} = 24 \times \frac{3}{2} = 12 \times 3 = 36\]

**Part (ii): Insert One Positive Geometric Mean between \(9\) and \(81\)**

**Given Data:** \(a = 9\), \(b = 81\). Let \(G > 0\) be the positive Geometric Mean such that \(9, \, G, \, 81\) are in G.P.

**Formula:** If \(a, G, b\) are in G.P., then \(\frac{G}{a} = \frac{b}{G} \implies G^2 = ab\), so the positive Geometric Mean is:
\[G = \sqrt{a \times b}\]

**Step-by-Step Solution (ii):**
\[G = \sqrt{9 \times 81} = \sqrt{729} = \sqrt{9} \times \sqrt{81} = 3 \times 9 = 27\]

*(Verification: The sequence \(9, \, 27, \, 81\) has a constant common ratio \(r = \frac{27}{9} = 3\) and \(\frac{81}{27} = 3\).)*

**Final Answer:**
- **(i)** Sum to infinity \(S_\infty = \mathbf{36}\).
- **(ii)** Positive Geometric Mean \(G = \mathbf{27}\) (forming the G.P. \(9, \, 27, \, 81\)).

---

#### Q12. Solve the following using suitable Approximation and Time-Saving Techniques: (i) Estimate the value of 49.9 × 31.2 using appropriate rounding. (ii) Find the exact value of 98 × 102 using the Difference of Squares Method.

**Part (i): Estimate the value of \(49.9 \times 31.2\) using appropriate rounding**

**Given Data:** Expression to estimate \(= 49.9 \times 31.2\).

**Rule (Rounding to Friendly / Nearest Tens for Rapid Mental Estimation):** Round each factor to its nearest multiple of \(10\) (one significant digit) to simplify mental multiplication while balancing opposite rounding directions.

**Step-by-Step Solution (i):**
1. **Round Each Factor to the Nearest Ten:**
   - \(49.9 \approx 50\) (rounded up by \(0.1\))
   - \(31.2 \approx 30\) (rounded down by \(1.2\))
2. **Multiply the Rounded Numbers:**
   \[49.9 \times 31.2 \approx 50 \times 30 = 1,500\]
3. **Refined Nearest-Integer Rounding (Alternative Check):** Rounding to the nearest whole numbers gives \(49.9 \approx 50\) and \(31.2 \approx 31\):
   \[50 \times 31 = 1,550 \qquad (\text{Exact value: } 49.9 \times 31.2 = 1,556.88)\]

**Part (ii): Find the exact value of \(98 \times 102\) using the Difference of Squares Method**

**Given Data:** Two factors \(98\) and \(102\), symmetric about \(100\).

**Formula (Difference of Squares Identity):**
\[(a - b)(a + b) = a^2 - b^2\]

**Step-by-Step Solution (ii):**
1. **Identify \(a\) (Midpoint) and \(b\) (Offset):**
   \[a = \frac{98 + 102}{2} = \frac{200}{2} = 100, \qquad b = 102 - 100 = 2\]
2. **Rewrite the Product in \((a - b)(a + b)\) Form:**
   \[98 \times 102 = (100 - 2)(100 + 2)\]
3. **Apply the Difference of Squares Formula:**
   \[98 \times 102 = 100^2 - 2^2 = 10,000 - 4 = 9,996\]

*(Verification: \(98 \times 102 = 98 \times (100 + 2) = 9,800 + 196 = 9,996\).)*

**Final Answer:**
- **(i)** Estimated value of \(49.9 \times 31.2\) is **\(1,500\)** (nearest-ten rounding: \(50 \times 30\)), or **\(1,550\)** (nearest-integer rounding: \(50 \times 31\)).
- **(ii)** Exact value of \(98 \times 102\) is **\(9,996\)**.

---

## PART III: SECTION C — 10 MARKS QUESTIONS (Papers 1 to 5)

### Model Question Paper – 1

#### Q13. Answer both parts (a) and (b). (5 + 5 = 10 Marks)

##### (a) Three bells ring at intervals of 16, 24 and 36 minutes respectively. If they ring together at 9:00 AM, find the time at which they will ring together again. (5 Marks)

**Given Data:**

- Ringing interval of Bell 1 \(= 16\text{ minutes}\)
- Ringing interval of Bell 2 \(= 24\text{ minutes}\)
- Ringing interval of Bell 3 \(= 36\text{ minutes}\)
- Time when all three bells ring together \(= 9{:}00\text{ AM}\)

**Rule / Formula:**

The three bells will ring together again after a duration equal to the **Least Common Multiple (LCM)** of their individual ringing intervals:

\[\text{Required Time Interval} = \text{LCM}(16, 24, 36)\]

**Step-by-Step Solution:**

1. **Prime factorization of the given intervals (\(16\), \(24\), and \(36\)):**
   - \(16 = 2 \times 2 \times 2 \times 2 = 2^4\)
   - \(24 = 2 \times 2 \times 2 \times 3 = 2^3 \times 3^1\)
   - \(36 = 2 \times 2 \times 3 \times 3 = 2^2 \times 3^2\)
2. **Calculate the LCM (product of highest powers of all prime factors):**
   Highest power of \(2\) is \(2^4\), and highest power of \(3\) is \(3^2\).

\[\text{LCM}(16, 24, 36) = 2^4 \times 3^2 = 16 \times 9 = 144\text{ minutes}\]

3. **Convert \(144\text{ minutes}\) into hours and minutes:**

\[144\text{ minutes} = (2 \times 60 + 24)\text{ minutes} = 2\text{ hours } 24\text{ minutes}\]

4. **Find the next time when all three bells ring together:**

\[\text{Next Ringing Time} = 9{:}00\text{ AM} + 2\text{ hours } 24\text{ minutes} = 11{:}24\text{ AM}\]

5. **Verification:** \(144 \div 16 = 9\) rings, \(144 \div 24 = 6\) rings, and \(144 \div 36 = 4\) rings (all exact whole-number cycles).

**Final Answer:** \(11{:}24\text{ AM}\) (after \(144\text{ minutes}\), i.e., \(2\text{ hours } 24\text{ minutes}\))

##### (b) Find the number of distinct arrangements of all the letters of the word LEVEL. In how many of these arrangements will the two E's occur together? (5 Marks)

**Given Data:**

- Given word: **LEVEL**
- Total number of letters: \(n = 5\)
- Frequency of repeated letters: \(\text{L}\) occurs \(2\) times, \(\text{E}\) occurs \(2\) times, and \(\text{V}\) occurs \(1\) time

**Formula / Rule (Permutations of Indistinguishable Objects & Block Method):**

The number of distinct arrangements of \(n\) letters where \(p_1, p_2, \dots, p_k\) letters are alike is:

\[\text{Distinct Arrangements} = \frac{n!}{p_1!\, p_2!\, \dots\, p_k!}\]

When the two E's must occur together, treat \(\text{(EE)}\) as a single combined block/unit.

**Step-by-Step Solution:**

1. **Total number of distinct arrangements of all the letters of LEVEL:**
   Here \(n = 5\), with \(p_1 = 2\) (for \(\text{L}\)), \(p_2 = 2\) (for \(\text{E}\)), and \(p_3 = 1\) (for \(\text{V}\)):

\[\text{Total Arrangements} = \frac{5!}{2! \times 2! \times 1!} = \frac{120}{2 \times 2 \times 1} = \frac{120}{4} = 30\]

2. **Number of arrangements in which the two E's occur together:**
   - Bind the two E's together into one unit \(\text{(EE)}\).
   - Now we have \(4\) units to arrange: \(\{\text{L},\; \text{L},\; \text{V},\; \text{(EE)}\}\).
   - Among these \(4\) units, \(\text{L}\) is repeated \(2\) times, while \(\text{V}\) and \(\text{(EE)}\) appear once each.
   - Within the block \(\text{(EE)}\), both E's are identical, so internal arrangement \(= \frac{2!}{2!} = 1\).

\[\text{Arrangements with two E's together} = \frac{4!}{2!} \times 1 = \frac{24}{2} = 12\]

**Final Answer:** Total distinct arrangements \(= 30\); Arrangements with the two E's together \(= 12\)

---

#### Q14. Answer both parts (a) and (b). (5 + 5 = 10 Marks)

##### (a) The average marks of 30 students were calculated as 52. Later, it was found that the marks of one student had been recorded as 45 instead of 75. Find the correct average marks. (5 Marks)

**Given Data:**

- Number of students \((n) = 30\)
- Calculated (incorrect) average marks \(= 52\)
- Wrongly recorded mark \(= 45\)
- Actual (correct) mark \(= 75\)

**Formula / Rule:**

\[\text{Sum of Marks} = \text{Average} \times n\]

\[\text{Correct Sum} = \text{Incorrect Sum} - \text{Wrong Value} + \text{Correct Value}, \qquad \text{Correct Average} = \frac{\text{Correct Sum}}{n}\]

**Step-by-Step Solution:**

1. **Find the incorrect total marks of all \(30\) students:**

\[\text{Incorrect Sum} = 30 \times 52 = 1,560\]

2. **Replace the wrong mark (\(45\)) with the correct mark (\(75\)) to find the correct total:**

\[\text{Correct Sum} = 1,560 - 45 + 75 = 1,560 + 30 = 1,590\]

3. **Compute the correct average marks:**

\[\text{Correct Average} = \frac{1,590}{30} = 53\]

4. **Verification (Shortcut Check):** Net increase in total marks \(= 75 - 45 = 30\); increase in average \(= \frac{30}{30} = 1\); hence, Correct Average \(= 52 + 1 = 53\).

**Final Answer:** \(53\text{ marks}\)

##### (b) The following table shows the annual expenditure of a college. Calculate the central angle for each category and construct a pie chart. (5 Marks)

**Given Data:**

| Expenditure | Percentage |
| :--- | :--- |
| Staff Salaries | 40% |
| Maintenance | 30% |
| Library | 20% |
| Sports | 10% |

**Formula / Rule:**

Since a full circle contains \(360^\circ\) representing \(100\%\) of the total expenditure, the central angle for each category is:

\[\text{Central Angle} = \left(\frac{\text{Category Percentage}}{100}\right) \times 360^\circ = \text{Percentage} \times 3.6^\circ\]

**Step-by-Step Calculation of Central Angles:**

| Expenditure Category | Percentage | Central Angle Calculation | Central Angle |
| :--- | :--- | :--- | :--- |
| Staff Salaries | 40% | \(\frac{40}{100} \times 360^\circ = 0.40 \times 360^\circ\) | \(144^\circ\) |
| Maintenance | 30% | \(\frac{30}{100} \times 360^\circ = 0.30 \times 360^\circ\) | \(108^\circ\) |
| Library | 20% | \(\frac{20}{100} \times 360^\circ = 0.20 \times 360^\circ\) | \(72^\circ\) |
| Sports | 10% | \(\frac{10}{100} \times 360^\circ = 0.10 \times 360^\circ\) | \(36^\circ\) |
| **Total** | **100%** | \(144^\circ + 108^\circ + 72^\circ + 36^\circ\) | **\(360^\circ\)** |

**Pie Chart Breakdown (360° Circle Sectors):**

```text
               Annual Expenditure of a College (Total = 100% = 360°)
                            0° (Top)
                           .-''''''-.
              Sports     .'  \ 36°   '.
               10%      /     \        \    Staff Salaries
            (324°–360°)/       \  40%   \     40% (144°)
                      ; Library \ (144°) ;   (0°–144°)
             Library  |  20%     *-------;
               20%    | (72°)   /       /
            (252°–324°)\       / 30%   /
                        '.    / (108°)'
                          '-./......-'
                            Maintenance
                           30% (144°–252°)

Sector Breakdown:
  [####] Staff Salaries : 40% -> 144° (Cumulative:   0° to 144°)
  [=== ] Maintenance    : 30% -> 108° (Cumulative: 144° to 252°)
  [::  ] Library        : 20% ->  72° (Cumulative: 252° to 324°)
  [.   ] Sports         : 10% ->  36° (Cumulative: 324° to 360°)
```

**Final Answer:** Staff Salaries \(= 144^\circ\), Maintenance \(= 108^\circ\), Library \(= 72^\circ\), Sports \(= 36^\circ\) (Total \(= 360^\circ\)), as tabulated and broken down in the pie chart above.

---

### Model Question Paper – 2

#### Q13. Answer both parts (a) and (b). (5 + 5 = 10 Marks)

##### (a) A, B and C invest ₹30,000, ₹45,000 and ₹75,000 respectively in a business for the same period. If the total annual profit is ₹60,000, find the share of each partner. (5 Marks)

**Given Data:**

- Investment of Partner \(A\) (\(I_A\)) \(= \text{₹}30,000\)
- Investment of Partner \(B\) (\(I_B\)) \(= \text{₹}45,000\)
- Investment of Partner \(C\) (\(I_C\)) \(= \text{₹}75,000\)
- Investment period: Same for all three partners (\(1\text{ year}\), i.e., \(t_A : t_B : t_C = 1 : 1 : 1\))
- Total annual profit \(= \text{₹}60,000\)

**Formula / Rule (Partnership Profit Sharing):**

When partners invest capitals for the **same time period**, the profit is divided in the direct ratio of their investments:

\[\text{Profit Ratio } (A : B : C) = I_A : I_B : I_C\]

\[\text{Partner's Share} = \left(\frac{\text{Partner's Ratio Part}}{\text{Sum of Ratio Parts}}\right) \times \text{Total Profit}\]

**Step-by-Step Solution:**

1. **Find the Simplified Ratio of Investments:**
   \[\begin{aligned}
   A : B : C &= 30,000 : 45,000 : 75,000 \\
   &= 30 : 45 : 75 \qquad (\text{dividing each by } 1,000) \\
   &= 2 : 3 : 5 \qquad\quad (\text{dividing each by } \text{HCF}(30, 45, 75) = 15)
   \end{aligned}\]
2. **Find the Sum of Ratio Parts:**
   \[\text{Total Parts} = 2 + 3 + 5 = 10\]
3. **Calculate Each Partner's Share of the ₹60,000 Profit:**
   - **Share of \(A\):**
     \[\text{Share of } A = \frac{2}{10} \times 60,000 = 2 \times 6,000 = \text{₹}12,000\]
   - **Share of \(B\):**
     \[\text{Share of } B = \frac{3}{10} \times 60,000 = 3 \times 6,000 = \text{₹}18,000\]
   - **Share of \(C\):**
     \[\text{Share of } C = \frac{5}{10} \times 60,000 = 5 \times 6,000 = \text{₹}30,000\]
4. **Verification:** \(\text{₹}12,000 + \text{₹}18,000 + \text{₹}30,000 = \text{₹}60,000\) (equals the total annual profit), and \(12,000 : 18,000 : 30,000 = 2 : 3 : 5\).

**Final Answer:** Partner \(A\)'s share \(= \text{₹}12,000\); Partner \(B\)'s share \(= \text{₹}18,000\); Partner \(C\)'s share \(= \text{₹}30,000\).

##### (b) The following table shows the number of mobile phones sold by a company over five years. Construct a vertical bar graph using a suitable scale. Also find the average annual sales. (5 Marks)

**Given Data:**

| Year | Mobile Phones Sold |
| :--- | :--- |
| 2021 | 20,000 |
| 2022 | 35,000 |
| 2023 | 25,000 |
| 2024 | 40,000 |
| 2025 | 30,000 |

**Formula / Rule:**

In a vertical bar graph, categories (Years) are marked along the horizontal \(X\)-axis at equal intervals, and frequencies (Mobile Phones Sold) are plotted along the vertical \(Y\)-axis using a uniform scale. The arithmetic mean (average) is:

\[\text{Average Annual Sales} = \frac{\text{Sum of Mobile Phones Sold over All Years}}{\text{Number of Years}}\]

**Part 1: Vertical Bar Graph (Suitable Scale: \(Y\)-axis = \(10,000\text{ phones per major division}\)):**

```text
Mobile Phones Sold
50,000 |
45,000 |                                          40,000
40,000 |                   35,000                 +----+
35,000 |                   +----+                 |    |    30,000
30,000 |                   |    |     25,000      |    |    +----+
25,000 |     20,000        |    |     +----+      |    |    |    |
20,000 |     +----+        |    |     |    |      |    |    |    |
15,000 |     |    |        |    |     |    |      |    |    |    |
10,000 |     |    |        |    |     |    |      |    |    |    |
 5,000 |     |    |        |    |     |    |      |    |    |    |
     0 +-----+----+--------+----+-----+----+------+----+----+----+-----> Year
              2021          2022       2023        2024      2025

Scale: X-axis = 1 Year/bar | Y-axis = 10,000 phones/major division (5,000 per step)
```

**Part 2: Calculation of Average Annual Sales:**

1. **Find Total Sales over the 5 Years:**
   \[\text{Total Sales} = 20,000 + 35,000 + 25,000 + 40,000 + 30,000 = 1,50,000\text{ mobile phones}\]
2. **Divide by the Number of Years (\(n = 5\)):**
   \[\text{Average Annual Sales} = \frac{1,50,000}{5} = 30,000\text{ mobile phones}\]
3. **Verification:** \(30,000 \times 5 = 1,50,000\), which equals the sum of annual sales.

**Final Answer:** Vertical bar graph constructed above using the scale \(1\text{ unit division} = 10,000\text{ mobile phones}\); Average annual sales \(= 30,000\text{ mobile phones}\).

---

#### Q14. Answer both parts (a) and (b). (5 + 5 = 10 Marks)

##### (a) A train 180 metres long travels at a speed of 63 km/hr. Find the time required for the train to completely cross a platform 240 metres long. (5 Marks)

**Given Data:**

- Length of the train (\(L_t\)) \(= 180\text{ m}\)
- Length of the platform (\(L_p\)) \(= 240\text{ m}\)
- Speed of the train (\(v\)) \(= 63\text{ km/hr}\)

**Formulas / Rules:**

1. **Unit Conversion (\(\text{km/hr}\) to \(\text{m/s}\)):**
   \[1\text{ km/hr} = \frac{1000\text{ m}}{3600\text{ s}} = \frac{5}{18}\text{ m/s}\]
2. **Total Distance Covered to Cross a Platform:** To completely cross a platform, the train must travel a distance equal to the sum of its own length and the platform's length:
   \[D = L_t + L_p, \qquad \text{Time } (t) = \frac{\text{Total Distance } (D)}{\text{Speed } (v)}\]

**Step-by-Step Solution:**

1. **Convert the Speed from \(\text{km/hr}\) to \(\text{m/s}\):**
   \[\begin{aligned}
   v &= 63 \times \frac{5}{18}\text{ m/s} \\
   &= \frac{7 \times 5}{2}\text{ m/s} \qquad (\text{dividing } 63 \text{ and } 18 \text{ by } 9) \\
   &= \frac{35}{2}\text{ m/s} = 17.5\text{ m/s}
   \end{aligned}\]
2. **Calculate the Total Distance to be Covered:**
   \[D = L_t + L_p = 180\text{ m} + 240\text{ m} = 420\text{ m}\]
3. **Find the Time Required (\(t\)):**
   \[\begin{aligned}
   t &= \frac{D}{v} = \frac{420}{17.5} = \frac{420}{\frac{35}{2}} \\
   &= \frac{420 \times 2}{35} = 12 \times 2 = 24\text{ seconds}
   \end{aligned}\]
4. **Verification:** Distance covered in \(24\text{ seconds}\) at \(17.5\text{ m/s} = 17.5 \times 24 = 420\text{ m} = 180\text{ m} + 240\text{ m}\).

**Final Answer:** \(24\text{ seconds}\)

##### (b) The second term of a Geometric Progression is 15, and the fifth term is 405. Find the first term and common ratio of the progression. (5 Marks)

**Given Data:**

- Second term of the Geometric Progression (\(T_2\)) \(= 15\)
- Fifth term of the Geometric Progression (\(T_5\)) \(= 405\)

**Formula (\(n\text{th}\) Term of a Geometric Progression):**

Let \(a\) be the first term and \(r\) be the common ratio (\(a \neq 0,\; r \neq 0\)). Then the \(n\text{th}\) term is given by:

\[T_n = a r^{n - 1}\]

**Step-by-Step Solution:**

1. **Form Equations from the Given Terms:**
   - For \(n = 2\):
     \[T_2 = a r^{2 - 1} = a r = 15 \quad \text{--- (1)}\]
   - For \(n = 5\):
     \[T_5 = a r^{5 - 1} = a r^4 = 405 \quad \text{--- (2)}\]
2. **Find the Common Ratio (\(r\)):**
   Divide Equation (2) by Equation (1):
   \[\begin{aligned}
   \frac{a r^4}{a r} &= \frac{405}{15} \\
   r^3 &= 27 \\
   r^3 &= 3^3 \\
   r &= 3 \qquad (\text{real common ratio})
   \end{aligned}\]
3. **Find the First Term (\(a\)):**
   Substitute \(r = 3\) into Equation (1):
   \[\begin{aligned}
   a \times 3 &= 15 \\
   a &= \frac{15}{3} = 5
   \end{aligned}\]
4. **Verification:** With \(a = 5\) and \(r = 3\), the GP is \(5,\; 15,\; 45,\; 135,\; 405,\; \dots\), giving \(T_2 = 5 \times 3^1 = 15\) and \(T_5 = 5 \times 3^4 = 5 \times 81 = 405\). Both match the given data.

**Final Answer:** First term (\(a\)) \(= 5\); Common ratio (\(r\)) \(= 3\).

---

### Model Question Paper – 3

#### Q13. Election Votes & Probability with Two Unbiased Dice (5 + 5 = 10 Marks)

##### (a) In an election between two candidates, the winning candidate secured 54% of the valid votes and won by a majority of 6,400 votes. Find the total number of valid votes and the votes secured by each candidate. (5 Marks)

**Given Data:**

- Total number of candidates \(= 2\) (all votes are valid, so total valid votes \(= 100\%\))
- Percentage of valid votes secured by the winning candidate \(= 54\%\)
- Winning majority (difference between winner's and loser's votes) \(= 6,400\text{ votes}\)

**Formula / Rule:**

\[\text{Losing Candidate's Vote } \% = 100\% - \text{Winning Candidate's Vote } \%\]

\[\text{Majority } \% = \text{Winner's } \% - \text{Loser's } \%, \qquad \text{Total Valid Votes } (V) = \frac{\text{Majority Votes}}{\text{Majority } \%} \times 100\]

**Step-by-Step Solution:**

1. **Find the percentage of valid votes secured by the losing candidate:**

\[\text{Losing Candidate's Vote } \% = 100\% - 54\% = 46\%\]

2. **Find the percentage margin (majority) of the winning candidate:**

\[\text{Majority } \% = 54\% - 46\% = 8\%\]

3. **Find the total number of valid votes (\(V\)):**

Since \(8\%\) of the total valid votes equals the majority of \(6,400\text{ votes}\):

\[\frac{8}{100} \times V = 6,400\]

\[V = \frac{6,400 \times 100}{8} = 800 \times 100 = 80,000\]

4. **Calculate the votes secured by each candidate:**
   - **Winning Candidate's Votes (\(54\%\) of \(80,000\)):**

\[\text{Winner's Votes} = \frac{54}{100} \times 80,000 = 54 \times 800 = 43,200\]

   - **Losing Candidate's Votes (\(46\%\) of \(80,000\)):**

\[\text{Loser's Votes} = \frac{46}{100} \times 80,000 = 46 \times 800 = 36,800\]

5. **Verification:** Total valid votes \(= 43,200 + 36,800 = 80,000\); Majority \(= 43,200 - 36,800 = 6,400\text{ votes}\).

**Final Answer:**

- Total number of valid votes \(= 80,000\text{ votes}\)
- Votes secured by the winning candidate \(= 43,200\text{ votes}\)
- Votes secured by the losing candidate \(= 36,800\text{ votes}\)

##### (b) Two unbiased dice are thrown simultaneously. Find the probability of getting: (i) A sum of 8 on the two dice. (ii) The same number on both dice. (5 Marks)

**Given Data:**

- Two unbiased six-faced dice are thrown simultaneously, each having faces \(\{1, 2, 3, 4, 5, 6\}\).
- Sample space \(S = \{(x, y) : x \in \{1, 2, 3, 4, 5, 6\},\; y \in \{1, 2, 3, 4, 5, 6\}\}\).
- Total number of equally likely outcomes, \(n(S) = 6 \times 6 = 36\).

**Formula / Rule:**

\[P(E) = \frac{\text{Number of favourable outcomes}}{\text{Total number of possible outcomes}} = \frac{n(E)}{n(S)}\]

**Step-by-Step Solution:**

1. **(i) Probability of getting a sum of \(8\) on the two dice:**

Let \(E_1\) be the event of getting a sum of \(8\) (i.e., \(x + y = 8\)). Listing all favourable outcomes in \(S\):

\[E_1 = \{(2, 6),\; (3, 5),\; (4, 4),\; (5, 3),\; (6, 2)\}\]

Number of favourable outcomes, \(n(E_1) = 5\).

\[P(E_1) = \frac{n(E_1)}{n(S)} = \frac{5}{36}\]

2. **(ii) Probability of getting the same number on both dice:**

Let \(E_2\) be the event of getting the same number on both dice (a doublet, i.e., \(x = y\)). Listing all favourable outcomes in \(S\):

\[E_2 = \{(1, 1),\; (2, 2),\; (3, 3),\; (4, 4),\; (5, 5),\; (6, 6)\}\]

Number of favourable outcomes, \(n(E_2) = 6\).

\[P(E_2) = \frac{n(E_2)}{n(S)} = \frac{6}{36} = \frac{1}{6}\]

**Final Answer:**

- **(i)** Probability of getting a sum of \(8\) \(= \dfrac{5}{36}\)
- **(ii)** Probability of getting the same number on both dice \(= \dfrac{1}{6}\)

---

#### Q14. Partnership Profit Sharing & Area of Perpendicular Roads (5 + 5 = 10 Marks)

##### (a) Three partners A, B and C invest ₹30,000 for 12 months, ₹50,000 for 8 months and ₹40,000 for 6 months respectively. If the total profit is ₹75,000, find the share of each partner. (5 Marks)

**Given Data:**

- Partner \(A\): Investment \(C_A = \text{₹}30,000\), Time \(T_A = 12\text{ months}\)
- Partner \(B\): Investment \(C_B = \text{₹}50,000\), Time \(T_B = 8\text{ months}\)
- Partner \(C\): Investment \(C_C = \text{₹}40,000\), Time \(T_C = 6\text{ months}\)
- Total Profit \(= \text{₹}75,000\)

**Formula / Rule (Compound Partnership):**

When investments are made for different time durations, profit is divided in the ratio of the products of capital and time period:

\[\text{Profit Ratio } (A : B : C) = (C_A \times T_A) : (C_B \times T_B) : (C_C \times T_C)\]

\[\text{Partner's Share} = \left(\frac{\text{Partner's Ratio Part}}{\text{Sum of Ratio Parts}}\right) \times \text{Total Profit}\]

**Step-by-Step Solution:**

1. **Calculate the effective investment (Capital \(\times\) Time) for each partner:**
   - \(A\)'s effective investment \(= 30,000 \times 12 = 360,000\)
   - \(B\)'s effective investment \(= 50,000 \times 8 = 400,000\)
   - \(C\)'s effective investment \(= 40,000 \times 6 = 240,000\)
2. **Simplify the profit-sharing ratio \(A : B : C\):**

\[A : B : C = 360,000 : 400,000 : 240,000\]

Dividing each term by \(10,000\):

\[= 36 : 40 : 24\]

Dividing each term by \(\text{HCF}(36, 40, 24) = 4\):

\[= 9 : 10 : 6\]

3. **Find the sum of the ratio parts:**

\[\text{Total Parts} = 9 + 10 + 6 = 25\]

4. **Compute each partner's share of the total profit (\(\text{₹}75,000\)):**
   - **\(A\)'s Share:**

\[\text{Share of } A = \frac{9}{25} \times 75,000 = 9 \times 3,000 = \text{₹}27,000\]

   - **\(B\)'s Share:**

\[\text{Share of } B = \frac{10}{25} \times 75,000 = 10 \times 3,000 = \text{₹}30,000\]

   - **\(C\)'s Share:**

\[\text{Share of } C = \frac{6}{25} \times 75,000 = 6 \times 3,000 = \text{₹}18,000\]

5. **Verification:** \(\text{₹}27,000 + \text{₹}30,000 + \text{₹}18,000 = \text{₹}75,000\) (matches the total profit).

**Final Answer:**

- Share of Partner \(A = \text{₹}27,000\)
- Share of Partner \(B = \text{₹}30,000\)
- Share of Partner \(C = \text{₹}18,000\)

##### (b) Two perpendicular roads of equal width pass through the middle of a rectangular field measuring 90 m in length and 60 m in breadth. If the total area occupied by the roads is 725 m², find the width of each road. (5 Marks)

**Given Data:**

- Length of the rectangular field (\(l\)) \(= 90\text{ m}\)
- Breadth of the rectangular field (\(b\)) \(= 60\text{ m}\)
- Total area occupied by the two perpendicular roads (\(A\)) \(= 725\text{ m}^2\)
- Let the uniform width of each road be \(w\text{ m}\) (with \(0 < w < 60\)).

**Formula / Rule:**

The central square intersection of area \(w^2\) is included in both roads, so it must be subtracted once:

\[\text{Total Area of Two Perpendicular Roads } (A) = l w + b w - w^2\]

**Step-by-Step Solution:**

1. **Substitute the given dimensions and road area into the formula:**

\[90w + 60w - w^2 = 725\]

\[150w - w^2 = 725\]

2. **Rearrange into standard quadratic form:**

\[w^2 - 150w + 725 = 0\]

3. **Solve the quadratic equation by factorization:**

Splitting the middle term using \((-5) + (-145) = -150\) and \((-5) \times (-145) = 725\):

\[w^2 - 5w - 145w + 725 = 0\]

\[w(w - 5) - 145(w - 5) = 0\]

\[(w - 5)(w - 145) = 0\]

Thus, \(w = 5\) or \(w = 145\).

4. **Select the physically valid width:**

Since the width of a road passing through the field cannot exceed the breadth of the field (\(60\text{ m}\)), we discard \(w = 145\text{ m}\) (as \(145 > 60\)). Therefore, \(w = 5\text{ m}\).

5. **Verification:** \(\text{Area} = (90 \times 5) + (60 \times 5) - 5^2 = 450 + 300 - 25 = 725\text{ m}^2\).

**Final Answer:** \(5\text{ m}\)

---

### Model Question Paper – 4

#### Q13. (a) A container contains 90 litres of milk and water in the ratio 5 : 4. How much water must be added so that the ratio of milk to water becomes 5 : 7? (b) Insert four Arithmetic Means between 5 and 35. Also find the common difference of the resulting Arithmetic Progression.

##### (a) A container contains 90 litres of milk and water in the ratio 5 : 4. How much water must be added so that the ratio of milk to water becomes 5 : 7? (5 Marks)

**Given Data:**

- Total volume of the initial mixture \(= 90\text{ litres}\)
- Initial ratio of Milk to Water \(= 5 : 4\)
- Desired new ratio of Milk to Water \(= 5 : 7\) (only water is added; the quantity of milk remains unchanged)

**Formula / Rule:**

If a total quantity \(Q\) is divided in the ratio \(a : b\), the individual parts are:

\[\text{First Part} = \left(\frac{a}{a + b}\right) \times Q, \qquad \text{Second Part} = \left(\frac{b}{a + b}\right) \times Q\]

When \(x\) litres of water are added, the new ratio equation is:

\[\frac{\text{Quantity of Milk}}{\text{Initial Water} + x} = \frac{\text{New Milk Ratio}}{\text{New Water Ratio}}\]

**Step-by-Step Working:**

1. **Find the initial quantities of milk and water:**
   Sum of the initial ratio parts \(= 5 + 4 = 9\).
   \[\text{Initial Quantity of Milk} = \left(\frac{5}{9}\right) \times 90 = 5 \times 10 = 50\text{ litres}\]
   \[\text{Initial Quantity of Water} = \left(\frac{4}{9}\right) \times 90 = 4 \times 10 = 40\text{ litres}\]
2. **Set up the equation after adding \(x\) litres of water:**
   Let \(x\text{ litres}\) of water be added to the container. The quantity of milk remains \(50\text{ litres}\), while the new quantity of water becomes \((40 + x)\text{ litres}\). Since the new ratio of milk to water is \(5 : 7\):
   \[\frac{50}{40 + x} = \frac{5}{7}\]
3. **Solve for \(x\) by cross-multiplication:**
   \[50 \times 7 = 5 \times (40 + x)\]
   \[350 = 200 + 5x\]
   \[5x = 350 - 200 = 150 \implies x = \frac{150}{5} = 30\text{ litres}\]
4. **Verification:** New volume of water \(= 40 + 30 = 70\text{ litres}\); new ratio \(= 50 : 70 = 5 : 7\). *(Ratio-parts check: Milk stays at \(5\text{ parts} = 50\text{ litres}\), so \(1\text{ part} = 10\text{ litres}\); water rises from \(4\) to \(7\text{ parts}\), an increase of \(3\text{ parts} = 3 \times 10 = 30\text{ litres}\).)*

**Final Answer:** \(30\text{ litres}\) of water must be added.

##### (b) Insert four Arithmetic Means between 5 and 35. Also find the common difference of the resulting Arithmetic Progression. (5 Marks)

**Given Data:**

- First term (\(a\)) \(= 5\)
- Last term (\(b\)) \(= 35\)
- Number of Arithmetic Means to insert (\(n\)) \(= 4\)

**Formula / Rule:**

Inserting \(n\) Arithmetic Means \(A_1, A_2, \dots, A_n\) between \(a\) and \(b\) forms an Arithmetic Progression (A.P.) of \(N = n + 2\) total terms: \(a, A_1, A_2, \dots, A_n, b\). Using the \(N^{\text{th}}\) term formula \(T_N = a + (N - 1)d = b\):

\[d = \frac{b - a}{n + 1}, \qquad A_k = a + kd \quad (k = 1, 2, \dots, n)\]

**Step-by-Step Working:**

1. **Find the total number of terms and the common difference (\(d\)):**
   With \(4\) Arithmetic Means inserted between \(5\) and \(35\), the resulting A.P. is \(5, A_1, A_2, A_3, A_4, 35\), which has \(N = 4 + 2 = 6\) terms, with \(T_1 = a = 5\) and \(T_6 = 35\).
   Substituting into \(T_6 = a + (6 - 1)d\):
   \[35 = 5 + 5d \implies 5d = 35 - 5 = 30 \implies d = \frac{30}{5} = 6\]
   *(Check via direct formula: \(d = \frac{35 - 5}{4 + 1} = \frac{30}{5} = 6\).)*
2. **Calculate the four Arithmetic Means (\(A_1, A_2, A_3, A_4\)):**
   - \(A_1 = a + d = 5 + 6 = 11\)
   - \(A_2 = a + 2d = 5 + 2(6) = 5 + 12 = 17\)
   - \(A_3 = a + 3d = 5 + 3(6) = 5 + 18 = 23\)
   - \(A_4 = a + 4d = 5 + 4(6) = 5 + 24 = 29\)
3. **Write and verify the resulting Arithmetic Progression:**
   The resulting A.P. is \(5, 11, 17, 23, 29, 35\), where each successive difference is constant: \(11 - 5 = 17 - 11 = 23 - 17 = 29 - 23 = 35 - 29 = 6\).

**Final Answer:** The four Arithmetic Means are \(11, 17, 23, 29\); the common difference is \(d = 6\); and the resulting Arithmetic Progression is \(5, 11, 17, 23, 29, 35\).

---

#### Q14. (a) A can complete a job in 12 days, while B can complete the same job in 18 days. If they work on alternate days, starting with A, find the total time required to complete the job. (b) A team of 5 members is to be selected from 9 persons. Find the number of ways in which the team can be selected if two particular persons cannot be included together in the same team.

##### (a) A can complete a job in 12 days, while B can complete the same job in 18 days. If they work on alternate days, starting with A, find the total time required to complete the job. (5 Marks)

**Given Data:**

- Time taken by A alone \(= 12\text{ days} \implies\) A's \(1\)-day work \(= \frac{1}{12}\)
- Time taken by B alone \(= 18\text{ days} \implies\) B's \(1\)-day work \(= \frac{1}{18}\)
- Work schedule: A and B work on **alternate days**, starting with **A** on Day \(1\) (A works on odd days \(1, 3, 5, \dots\); B works on even days \(2, 4, 6, \dots\)).

**Formula / Rule (Unitary Alternate-Day Cycle Method):**

\[\text{Work done in 1 cycle (2 days)} = \text{A's 1-day work} + \text{B's 1-day work} = \frac{1}{T_A} + \frac{1}{T_B}\]

Complete the largest integer number of \(2\)-day cycles without exceeding \(1\) full job, then assign the remaining work to the worker whose turn comes next.

**Step-by-Step Working:**

1. **Work completed in one \(2\)-day cycle (Day 1: A, Day 2: B):**
   \[\text{Work in 2 days} = \frac{1}{12} + \frac{1}{18} = \frac{3 + 2}{36} = \frac{5}{36}\]
2. **Determine the number of complete \(2\)-day cycles:**
   Since each \(2\)-day cycle completes \(\frac{5}{36}\) of the job, we take \(7\) complete cycles (because \(7 \times 5 = 35 \le 36\), while \(8 \times 5 = 40 > 36\)):
   - Time elapsed in \(7\) cycles \(= 7 \times 2 = 14\text{ days}\).
   - Work completed in \(14\text{ days}\):
     \[\text{Work done in 14 days} = 7 \times \frac{5}{36} = \frac{35}{36}\]
3. **Remaining work after \(14\text{ days}\):**
   \[\text{Remaining Work} = 1 - \frac{35}{36} = \frac{36 - 35}{36} = \frac{1}{36}\]
4. **Time taken by A on Day \(15\) to finish the remaining work:**
   After \(7\) full cycles (\(14\) days), Day \(15\) is an odd day, so it is **A's turn**. Since A's \(1\)-day work is \(\frac{1}{12}\):
   \[\text{Time for remaining work} = \frac{\text{Remaining Work}}{\text{A's 1-day work}} = \frac{1/36}{1/12} = \frac{1}{36} \times 12 = \frac{1}{3}\text{ day}\]
   In hours, \(\frac{1}{3}\text{ day} = \frac{1}{3} \times 24 = 8\text{ hours}\).
5. **Total time required to complete the job:**
   \[\text{Total Time} = 14 + \frac{1}{3} = 14\frac{1}{3}\text{ days} \quad \left(\text{or } \frac{43}{3}\text{ days} = 14\text{ days } 8\text{ hours}\right)\]
6. **Verification (LCM Unit Method):** Let total work \(= \text{LCM}(12, 18) = 36\text{ units}\). Then A does \(3\text{ units/day}\) and B does \(2\text{ units/day}\), giving \(3 + 2 = 5\text{ units}\) per \(2\)-day cycle. In \(7\) cycles (\(14\text{ days}\)), \(35\text{ units}\) are completed. The remaining \(1\text{ unit}\) is done by A in \(\frac{1}{3}\text{ day}\). Total time \(= 14\frac{1}{3}\text{ days}\).

**Final Answer:** The total time required to complete the job is \(14\frac{1}{3}\text{ days}\) (i.e., \(14\text{ days } 8\text{ hours}\) or \(\frac{43}{3}\text{ days}\)).

##### (b) A team of 5 members is to be selected from 9 persons. Find the number of ways in which the team can be selected if two particular persons cannot be included together in the same team. (5 Marks)

**Given Data:**

- Total number of persons available (\(n\)) \(= 9\)
- Number of members to be selected (\(r\)) \(= 5\)
- Condition: Two particular persons (say \(P_1\) and \(P_2\)) **cannot** be included together in the same team (i.e., at most one of \(P_1, P_2\) may be chosen).

**Formula / Rule (Combinations & Complementary Counting):**

\[{}^nC_r = \binom{n}{r} = \frac{n!}{r!\,(n - r)!}\]

\[\text{Valid Selections} = (\text{Total Unconstrained Selections}) - (\text{Selections Including Both } P_1 \text{ and } P_2)\]

**Step-by-Step Working:**

1. **Total number of unconstrained ways to select \(5\) members from \(9\) persons:**
   \[{}^9C_5 = \frac{9!}{5!\,4!} = \frac{9 \times 8 \times 7 \times 6}{4 \times 3 \times 2 \times 1} = \frac{3,024}{24} = 126\text{ ways}\]
2. **Number of invalid selections where both \(P_1\) and \(P_2\) are included together:**
   If both \(P_1\) and \(P_2\) are compulsorily included, \(2\) team spots are already occupied, leaving \(5 - 2 = 3\) members to be selected from the remaining \(9 - 2 = 7\) persons:
   \[{}^7C_3 = \frac{7!}{3!\,4!} = \frac{7 \times 6 \times 5}{3 \times 2 \times 1} = 35\text{ ways}\]
3. **Number of valid ways (two particular persons not together):**
   \[\text{Valid Ways} = {}^9C_5 - {}^7C_3 = 126 - 35 = 91\text{ ways}\]
4. **Verification (Direct Case-by-Case Method):**
   - **Case 1 (Neither \(P_1\) nor \(P_2\) selected):** Choose \(5\) from the remaining \(7\) persons \(\implies {}^7C_5 = \frac{7 \times 6}{2 \times 1} = 21\text{ ways}\).
   - **Case 2 (Only \(P_1\) selected, \(P_2\) excluded):** Choose \(4\) from the remaining \(7\) persons \(\implies {}^7C_4 = {}^7C_3 = 35\text{ ways}\).
   - **Case 3 (Only \(P_2\) selected, \(P_1\) excluded):** Choose \(4\) from the remaining \(7\) persons \(\implies {}^7C_4 = {}^7C_3 = 35\text{ ways}\).
   - **Total:** \({}^7C_5 + 2 \times {}^7C_4 = 21 + 2(35) = 21 + 70 = 91\text{ ways}\).

**Final Answer:** The team can be selected in \(91\text{ ways}\).

---

### Model Question Paper – 5

#### Q13. Answer the following (10 Marks: 5 + 5):

##### (a) An inlet pipe can fill an empty tank in 6 hours, while an outlet pipe can empty the full tank in 10 hours. Find the time required to fill the empty tank when both pipes are opened together. (5 Marks)

**Given Data:**
- Time taken by the inlet pipe alone to fill the tank (\(T_{\text{in}}\)) \(= 6\text{ hours}\)
- Time taken by the outlet pipe alone to empty the full tank (\(T_{\text{out}}\)) \(= 10\text{ hours}\)

**Formula / Rule:**
\[\text{Part filled in } 1\text{ hour (Inlet)} = \frac{1}{T_{\text{in}}}, \qquad \text{Part emptied in } 1\text{ hour (Outlet)} = \frac{1}{T_{\text{out}}}\]
\[\text{Net part filled in } 1\text{ hour} = \frac{1}{T_{\text{in}}} - \frac{1}{T_{\text{out}}}, \qquad \text{Total time required} = \frac{1}{\text{Net part filled in } 1\text{ hour}}\]

**Step-by-Step Solution:**
1. **Find the \(1\)-hour work of each pipe:**
   - Part of the tank filled by the inlet pipe in \(1\text{ hour} = \frac{1}{6}\)
   - Part of the tank emptied by the outlet pipe in \(1\text{ hour} = \frac{1}{10}\)
2. **Find the net part filled in \(1\text{ hour}\) when both pipes are opened together:**
   \[\text{Net part filled in } 1\text{ hour} = \frac{1}{6} - \frac{1}{10}\]
   Taking the LCM of \(6\) and \(10\), which is \(30\):
   \[\text{Net part filled in } 1\text{ hour} = \frac{5 - 3}{30} = \frac{2}{30} = \frac{1}{15}\]
3. **Calculate the total time required to fill the empty tank:**
   Since \(\frac{1}{15}\) of the tank is filled in \(1\text{ hour}\), the time required to fill \(1\) complete tank is:
   \[\text{Time required} = \frac{1}{\frac{1}{15}} = 15\text{ hours}\]
4. **Verification:** In \(15\text{ hours}\), the inlet pipe fills \(\frac{15}{6} = 2.5\) tanks while the outlet pipe empties \(\frac{15}{10} = 1.5\) tanks; net tank filled \(= 2.5 - 1.5 = 1\) full tank.

**Final Answer:** \(15\text{ hours}\)

##### (b) Find the total surface area and volume of a sphere whose radius is 7 cm. Take \(\pi = \frac{22}{7}\). (5 Marks)

**Given Data:**
- Radius of the sphere (\(r\)) \(= 7\text{ cm}\)
- \(\pi = \frac{22}{7}\)

**Formulas:**
\[\text{Total Surface Area (TSA) of a sphere} = 4\pi r^2\]
\[\text{Volume (}V\text{) of a sphere} = \frac{4}{3}\pi r^3\]

**Step-by-Step Solution:**
1. **Calculate the Total Surface Area (TSA) of the sphere:**
   Substitute \(r = 7\text{ cm}\) and \(\pi = \frac{22}{7}\) into \(\text{TSA} = 4\pi r^2\):
   \[\text{TSA} = 4 \times \frac{22}{7} \times 7^2 = 4 \times \frac{22}{7} \times 7 \times 7\]
   Cancelling \(7\) in the denominator with one \(7\) in the numerator:
   \[\text{TSA} = 4 \times 22 \times 7 = 88 \times 7 = 616\text{ cm}^2\]
2. **Calculate the Volume (\(V\)) of the sphere:**
   Substitute \(r = 7\text{ cm}\) and \(\pi = \frac{22}{7}\) into \(V = \frac{4}{3}\pi r^3\):
   \[V = \frac{4}{3} \times \frac{22}{7} \times 7^3 = \frac{4}{3} \times \frac{22}{7} \times 7 \times 7 \times 7\]
   Cancelling \(7\) in the denominator with one \(7\) in the numerator:
   \[V = \frac{4 \times 22 \times 49}{3} = \frac{88 \times 49}{3} = \frac{4,312}{3}\text{ cm}^3\]
   Converting into mixed fraction and decimal form:
   \[V = 1,437\frac{1}{3}\text{ cm}^3 \approx 1,437.33\text{ cm}^3\]

**Final Answer:** Total Surface Area \(= 616\text{ cm}^2\); Volume \(= \frac{4,312}{3}\text{ cm}^3 = 1,437\frac{1}{3}\text{ cm}^3 \approx 1,437.33\text{ cm}^3\).

---

#### Q14. Answer the following (10 Marks: 5 + 5):

##### (a) The length of a rectangular garden is 5 metres more than its breadth. If the area of the garden is 84 square metres, find its length and breadth by forming and solving a quadratic equation. (5 Marks)

**Given Data:**
- Length of the rectangular garden (\(l\)) \(= \text{Breadth } (b) + 5\text{ m}\)
- Area of the rectangular garden (\(A\)) \(= 84\text{ m}^2\)

**Formula / Rule:**
\[\text{Area of a rectangle} = \text{Length} \times \text{Breadth} = l \times b\]

**Step-by-Step Solution:**
1. **Define the unknown dimensions:**
   Let the breadth of the rectangular garden be \(x\text{ m}\).
   Then, the length of the rectangular garden is \((x + 5)\text{ m}\).
2. **Form the quadratic equation from the given area:**
   \[\text{Length} \times \text{Breadth} = 84\]
   \[(x + 5) \cdot x = 84\]
   \[x^2 + 5x = 84\]
   \[x^2 + 5x - 84 = 0\]
3. **Solve the quadratic equation by factorization:**
   Find two integers whose product is \(-84\) and whose sum is \(+5\): these are \(+12\) and \(-7\) (since \(12 \times (-7) = -84\) and \(12 - 7 = 5\)).
   \[x^2 + 12x - 7x - 84 = 0\]
   \[x(x + 12) - 7(x + 12) = 0\]
   \[(x + 12)(x - 7) = 0\]
   Equating each factor to zero:
   \[x + 12 = 0 \implies x = -12 \qquad \text{or} \qquad x - 7 = 0 \implies x = 7\]
4. **Determine valid dimensions:**
   Since the breadth of a garden cannot be negative, reject \(x = -12\).
   \[\text{Breadth } (x) = 7\text{ m}\]
   \[\text{Length } (x + 5) = 7 + 5 = 12\text{ m}\]
5. **Verification:** \(\text{Area} = 12\text{ m} \times 7\text{ m} = 84\text{ m}^2\), and \(12 - 7 = 5\text{ m}\).

**Final Answer:** Breadth \(= 7\text{ m}\) and Length \(= 12\text{ m}\).

##### (b) Find the value of \(43 \times 27\) using the Elimination Method. Identify the correct answer from the following options by applying the last-digit rule and the divisibility rule for 9. (5 Marks)

**Options:** (i) \(1,158\) | (ii) \(1,161\) | (iii) \(1,163\) | (iv) \(1,181\)

**Given Data:**
- Product to evaluate: \(43 \times 27\)
- Given options: (i) \(1,158\), (ii) \(1,161\), (iii) \(1,163\), (iv) \(1,181\)

**Rules / Principles:**
- **Last-Digit (Unit-Digit) Rule:** The unit digit of a product equals the unit digit of the product of the unit digits of its factors.
- **Divisibility Rule for \(9\):** A number is divisible by \(9\) if and only if the sum of its digits is divisible by \(9\). If any factor of a product is a multiple of \(9\), the product itself must be divisible by \(9\).

**Step-by-Step Solution:**
1. **Step 1 — Apply the Last-Digit Rule:**
   Multiply the unit digits of \(43\) and \(27\):
   \[3 \times 7 = 21\]
   Since the unit digit of \(21\) is \(1\), the correct product \(43 \times 27\) must end with the unit digit \(1\).
   - (i) \(1,158 \rightarrow\) unit digit is \(8 \neq 1\) → **Eliminated**
   - (ii) \(1,161 \rightarrow\) unit digit is \(1\) → Retained
   - (iii) \(1,163 \rightarrow\) unit digit is \(3 \neq 1\) → **Eliminated**
   - (iv) \(1,181 \rightarrow\) unit digit is \(1\) → Retained
   Only options **(ii) \(1,161\)** and **(iv) \(1,181\)** remain.
2. **Step 2 — Apply the Divisibility Rule for \(9\):**
   Since \(27 = 9 \times 3\) is a multiple of \(9\), the product \(43 \times 27\) must be divisible by \(9\). Check the sum of digits of the remaining options:
   - (ii) \(1,161\): Sum of digits \(= 1 + 1 + 6 + 1 = 9\). Since \(9\) is divisible by \(9\) (\(9 \div 9 = 1\)), \(1,161\) is **divisible by \(9\)** → **Retained**
   - (iv) \(1,181\): Sum of digits \(= 1 + 1 + 8 + 1 = 11\). Since \(11\) is not divisible by \(9\), \(1,181\) is **not divisible by \(9\)** → **Eliminated**
3. **Verification:** Direct multiplication gives \(43 \times 27 = 43 \times (30 - 3) = 1,290 - 129 = 1,161\), confirming option (ii).

**Final Answer:** **(ii) \(1,161\)**
