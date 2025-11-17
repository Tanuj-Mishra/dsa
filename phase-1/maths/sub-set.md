

## General Properties of Subsets

### Q1: What is a subset of a set?

**A1:** A subset is a set containing zero or more elements from the original set, where order does **not** matter and no duplicates are introduced.

### Q2: Does a subset have to be contiguous?

**A2:** No, subsets do not have any concept of contiguity since sets are unordered collections.

### Q3: Can a set be a subset of itself?

**A3:** Yes, the original set is always a subset of itself.

### Q4: Can subsets contain repeated elements?

**A4:** No, subsets cannot contain duplicates beyond what is in the original set (and sets by definition have unique elements).

### Q5: What is the size of the smallest subset?

**A5:** The smallest subset is the empty set, which has zero elements.

### Q6: How many subsets does a set have in total?

**A6:** A set with `n` elements has $2^n$ subsets, including the empty set.

### Q7: How are subsets different from subsequences or subsets of sequences?

**A7:** Subsets are unordered collections without duplicates, while subsequences preserve order and may allow duplicates from the original sequence.

---

## For the set: `{2, 1, 3}`, tell whether below are subsets or not?

#### Q1: Is `{1, 3}` a subset of the set?

**A1:** Yes.
Explanation: Both `1` and `3` are elements of the original set.

#### Q2: Is `{2, 4}` a subset?

**A2:** No.
Explanation: `4` is not an element of the original set.

#### Q3: Is `{2, 1, 3}` a subset?

**A3:** Yes.
Explanation: It’s the original set itself.

#### Q4: Is `{}` (empty set) a subset?

**A4:** Yes.
Explanation: The empty set is a subset of every set.

#### Q5: Is `{1, 1, 3}` a subset?

**A5:** No (in strict set terms).
Explanation: Sets do not have duplicates; `{1, 1, 3}` is equivalent to `{1, 3}`, so if interpreted as a multiset, it’s invalid. As a subset, duplicates are ignored.

### Q6: Are `{1, 2, 3}` and `{3, 2, 1}` the same subset?

**A6:** Yes.
Explanation: They contain the same elements, order does not matter.
Since sets and subsets are unordered, order is irrelevant when checking subset membership.


---

## How to calculate the total number of subsets? Explain with examples.

**A:** For a set of size $n$, the total number of subsets is:

$$
2^n
$$

This includes the empty set.

### Explanation:

* Each element can either be included or excluded from a subset.
* Since these choices are independent, total subsets = $2 \times 2 \times \dots \times 2 = 2^n$.

### Example:

For the set $\{A, B, C\}$, the subsets are:

| Size | Subsets                        |
| ---- | ------------------------------ |
| 0    | $\emptyset$ (empty set)        |
| 1    | $\{A\}, \{B\}, \{C\}$          |
| 2    | $\{A, B\}, \{A, C\}, \{B, C\}$ |
| 3    | $\{A, B, C\}$                  |

Total subsets = $2^3 = 8$.

---

## Summary Table:

| Aspect                     | Explanation                                                     |
| -------------------------- | --------------------------------------------------------------- |
| Definition                 | Set formed by selecting zero or more elements from original set |
| Order preserved?           | No                                                              |
| Includes original set?     | Yes                                                             |
| Includes empty set?        | Yes                                                             |
| Total subsets for size $n$ | $2^n$                                                           |

---

