
- https://maang.in/problems/Is-B-a-subsequence-of-A-1143



## ✅ Problem: Check if One Array is a Subsequence of Another

### 📄 Description

You are given two integer arrays `A` and `B`. Your task is to determine whether `B` is a **subsequence** of `A`.

> A **subsequence** of an array appears in the same **relative order**, but **not necessarily contiguously**.

---

### 🔢 Input

* The first line contains an integer `T` — the number of test cases.
* For each test case:

  * Line 1: Two integers `n1` and `n2` — the sizes of arrays `A` and `B`.
  * Line 2: `n1` integers — elements of array `A`.
  * Line 3: `n2` integers — elements of array `B`.

---

### 📤 Output

For each test case, print `"yes"` if `B` is a subsequence of `A`, otherwise print `"no"`.

---

### 📌 Constraints

* 1 ≤ T ≤ 10⁵
* 1 ≤ n1, n2 ≤ 10⁵
* 1 ≤ A\[i], B\[i] ≤ 10⁹
* Total input size across all test cases ≤ 3 × 10⁵

---

### 🧠 Approach

Use the **two-pointer technique**:

* Traverse `A` and attempt to match elements of `B` in order.
* If all elements in `B` are found (in order) within `A`, then `B` is a subsequence.

> **Time Complexity:** `O(n1 + n2)` per test case
> **Space Complexity:** `O(1)` (besides input storage)

---

### 💻 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void checkSubsequence() {
    int n1, n2;
    cin >> n1 >> n2;

    vector<int> A(n1), B(n2);
    for (int &x : A) cin >> x;
    for (int &x : B) cin >> x;

    int i = 0, j = 0;
    while (i < n1 && j < n2) {
        if (A[i] == B[j]) ++j;
        ++i;
    }

    cout << (j == n2 ? "yes" : "no") << endl;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while (T--) {
        checkSubsequence();
    }

    return 0;
}
```

---

### 🧪 Sample Input

```
2
5 3
4 1 3 5 2
1 5 3
5 3
4 1 3 2 5
3 3 5
```

### ✅ Sample Output

```
no
no
```

---

### 🔍 Explanation

#### Test Case 1:

* A = \[4, 1, 3, 5, 2], B = \[1, 5, 3]
* Fails because `3` appears before `5` in `A`.

#### Test Case 2:

* A = \[4, 1, 3, 2, 5], B = \[3, 3, 5]
* Fails because there’s only **one** `3` in `A`.


### Dry run on **Sample Input**:

```
2
5 3
4 1 3 5 2
1 5 3
5 3
4 1 3 2 5
3 3 5
```

#### First Test Case:

```
arr1 = [4, 1, 3, 5, 2]
arr2 = [1, 5, 3]

pt1 = 0, pt2 = 0 → 4 ≠ 1 → pt1++
pt1 = 1, pt2 = 0 → 1 == 1 → pt1++, pt2++
pt1 = 2, pt2 = 1 → 3 ≠ 5 → pt1++
pt1 = 3, pt2 = 1 → 5 == 5 → pt1++, pt2++
pt1 = 4, pt2 = 2 → 2 ≠ 3 → pt1++
pt1 = 5 (end), pt2 = 2

Result: `pt2 != n2`, so **print "no"**
```

#### Second Test Case:

```
arr1 = [4, 1, 3, 2, 5]
arr2 = [3, 3, 5]

pt1 = 0, pt2 = 0 → 4 ≠ 3 → pt1++
pt1 = 1, pt2 = 0 → 1 ≠ 3 → pt1++
pt1 = 2, pt2 = 0 → 3 == 3 → pt1++, pt2++
pt1 = 3, pt2 = 1 → 2 ≠ 3 → pt1++
pt1 = 4, pt2 = 1 → 5 ≠ 3 → pt1++
pt1 = 5 (end), pt2 = 1

```
Result: `pt2 != n2`, so **print "no"**

---

### ✅ Summary

* Subsequence checking is efficiently handled with two pointers.
* Works well for large inputs due to linear time complexity.
* Clear and concise implementation without unnecessary memory overhead.

