
## general properties of permutations


### ✅ General Properties of Permutations:
### Q1: Does a permutation change the number of elements in a sequence?
A1: No, a permutation always has the same number of elements as the original sequence.
### Q2: Is a sequence a valid permutation of itself?
A2: Yes, every list is trivially a valid permutation of itself.
### Q3: What elements must a valid permutation contain?
A3: A permutation must contain all the same elements with the same frequency as the original — no more, no less.
### Q4: What changes in a permutation?
A4: Only the positions of elements change in a permutation; the values remain the same.
### Q5: Can permutations repeat when there are duplicate elements?
A5: Yes, if the original list contains repeated elements, some permutations will look the same unless filtered for uniqueness.
### Q6: How do you calculate the total number of permutations? Explain using an example
A6:
* **Without duplicates:** The total number is `n!`, where `n` is the number of elements.
  *Example:* For the list `[A, B, C]`, the total permutations = `3! = 6`.
* **With duplicates:**
  $$
  \text{Total} = \frac{n!}{k_1! \cdot k_2! \cdot \dots}
  $$
  where $k_1, k_2, \dots$ are the counts of repeated elements.
  *Example:* For the list `[A, A, B]`,
  * Total elements `n = 3`
  * `A` appears twice, so:
    $$
    \text{Total} = \frac{3!}{2!} = \frac{6}{2} = 3
    $$
  The three unique permutations are: `[A, A, B]`, `[A, B, A]`, `[B, A, A]`.

### Q7: Can a permutation be reversed to get the original list?
A7: Yes, any permutation can be rearranged back into the original sequence.


## For set: `[2, 1, 2, 3]`, tell whether below are permutations or not?
#### Q1: Is `[2, 2, 1, 3]` a correct permutation of the array?
**A1:** Yes.
Explanation: It contains the same elements (two 2’s, one 1, one 3) just reordered.
#### Q2: Is `[1, 2, 3, 2]` a correct permutation of the array?
**A2:** Yes.
Explanation: All elements appear exactly once or twice as in the original array.
#### Q3: Is `[2, 3, 2, 2]` a correct permutation of the array?
**A3:** No.
Explanation: There are three 2’s here, but original array only has two 2’s.
#### Q4: Is `[3, 1, 2, 2]` a correct permutation of the array?
**A4:** Yes.
#### Q5: Is `[2, 1, 3]` a correct permutation of the array?
**A5:** No.
Explanation: This permutation is missing one element (a 2).
#### Q6: Is `[2, 1, 1, 3]` a correct permutation of the array?
**A6:** No.
Explanation: There are two 1’s here, but the original array only has one.


## How do you calculate the total number of permutations? Explain with examples, including their order of appearance.
**A6:**
#### 1. **Without duplicates**
* **Calculation:**
  If you have `n` distinct elements, the total number of permutations is:

  $$
  n! = n \times (n-1) \times \dots \times 2 \times 1
  $$

* **Example:**

  For the list `[A, B, C]`, there are `3! = 6` permutations.

* **Permutations and order:**

  These permutations are typically listed in **lexicographical order** (like dictionary order), starting from the sorted list `[A, B, C]`:

  1. `[A, B, C]`
  2. `[A, C, B]`
  3. `[B, A, C]`
  4. `[B, C, A]`
  5. `[C, A, B]`
  6. `[C, B, A]`

---

#### 2. **With duplicates (elements repeated in the list, no replacement)**

* **Calculation:**

  If the list contains duplicates, divide by the factorial of the counts of each repeated element to avoid overcounting:

  $$
  \text{Total} = \frac{n!}{k_1! \times k_2! \times \dots}
  $$

  where each \$k\_i\$ is the frequency of a repeated element.

* **Example:**

  For the list `[A, A, B]`, we have `n = 3`, and `A` appears twice.

  Total permutations:

  $$
  \frac{3!}{2!} = \frac{6}{2} = 3
  $$

* **Permutations and order:**

  The unique permutations in lexicographical order are:

  1. `[A, A, B]`
  2. `[A, B, A]`
  3. `[B, A, A]`

---

#### 3. **With duplicates allowed, and repetition allowed (permutations with repetition)**

* **Calculation:**

  If you have `n` distinct elements and you want to form permutations of length `r` **where elements can be repeated**, the total number of permutations is:

  $$
  n^r
  $$

  Because each of the `r` positions can be any of the `n` elements independently.

* **Example:**

  For the set `[A, B]` and length `r = 3`, total permutations with repetition are:

  $$
  2^3 = 8
  $$

* **Permutations and order:**

  The permutations listed in lexicographical order:

  1. `[A, A, A]`
  2. `[A, A, B]`
  3. `[A, B, A]`
  4. `[A, B, B]`
  5. `[B, A, A]`
  6. `[B, A, B]`
  7. `[B, B, A]`
  8. `[B, B, B]`

---

### **Summary:**

| Scenario                                     | Formula                                         | Explanation                                  |
| -------------------------------------------- | ----------------------------------------------- | -------------------------------------------- |
| Without duplicates                           | \$n!\$                                          | Permute all distinct elements                |
| With duplicates (no repetition)              | \$\frac{n!}{k\_1! \times k\_2! \times \cdots}\$ | Account for repeated elements                |
| With duplicates allowed (repetition allowed) | \$n^r\$                                         | Permutations of length \$r\$ with repetition |

*Permutations are generally listed in lexicographical order, from smallest to largest.*

---



## question
- [[permutations-with-array]]
- 