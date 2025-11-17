
- link: https://maang.in/problems/Permutation-With-Arrays-1146


## use this if link is not working
### Problem Description

Given a number **N** and two arrays **A** and **B** each containing **N** numbers, determine if **B** is a permutation of **A**.

> **Note:**
> A permutation is an arrangement of all or part of a set of objects.

For example, the arrays `[2, 1, 3]`, `[3, 2, 1]`, and `[2, 3, 1]` are all permutations of the array `[1, 2, 3]`.

---

### Input Format

* The first line contains an integer **T**, the number of test cases.

For each test case:

* The first line contains an integer **N**, the number of elements in arrays **A** and **B**.
* The second line contains **N** space-separated integers denoting the elements of array **A**.
* The third line contains **N** space-separated integers denoting the elements of array **B**.

---

### Output Format

For each test case, print **"yes"** if **B** is a permutation of **A**, otherwise print **"no"** (without quotes).

---

### Constraints

* 1 ≤ T ≤ 10
* 1 ≤ N ≤ 3 × 10^5
* 1 ≤ A\[i], B\[i] ≤ 10^7

It is guaranteed that the sum of **N** over all test cases does not exceed 3 × 10^5.

---

### Sample Input 1

```
1
4
4 2 3 7
2 3 4 9
```

### Sample Output 1

```
no
```

---

### Sample Input 2

```
2
4
4 2 3 7
2 3 4 9
5
5 1 1 9 3
1 9 1 5 3
```

### Sample Output 2

```
no
yes
```

---


## solution
- check how permutations are there, [[permutations#How do you calculate the total number of permutations? Explain with examples, including their order of appearance.]]

- `O(nlogn)`

### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{
    int n;
    cin>>n;
    int* arr1 = new int[n];
    int* arr2 = new int[n];

    for(int i = 0; i < n; i++) cin>>arr1[i];
    for(int i = 0; i < n; i++) cin>>arr2[i];

    // sort them
    sort(arr1, arr1 + n);
    sort(arr2, arr2 + n);


    // compare them
    for(int i = 0; i < n; i++) {
        if(arr1[i] != arr2[i]) {
            cout << "no" << endl;
            return;
        }
    }
    cout << "yes" << endl;

}

signed main()
{
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    int t = 1;
    cin>>t;
    while(t--) {
        solve();
    }
    return 0;
}
```


### What the code does (overview)

1. **Reads the size** of the arrays `n`.
2. **Reads two arrays** `arr1` and `arr2`.
3. **Sorts** both arrays.
4. **Compares** them element-by-element.
5. If all elements match, prints `"yes"`, otherwise prints `"no"`.

---

### Why does this work?

Two arrays are permutations of each other **if and only if** they contain the exact same elements with the same frequency. Sorting both arrays brings all equal elements into the same positions. So if the sorted arrays match element-wise, the arrays are permutations of each other.

---

### Dry run on **Sample Input 1**:

```
1           <- Number of test cases T
4           <- n = 4
4 2 3 7     <- arr1
2 3 4 9     <- arr2
```

**Step-by-step:**

* Read `n = 4`.
* Read `arr1 = [4, 2, 3, 7]`.
* Read `arr2 = [2, 3, 4, 9]`.

**Sort both arrays:**

* Sorted `arr1`: `[2, 3, 4, 7]`
* Sorted `arr2`: `[2, 3, 4, 9]`

**Compare element by element:**

* Index 0: `2 == 2` → continue
* Index 1: `3 == 3` → continue
* Index 2: `4 == 4` → continue
* Index 3: `7 != 9` → mismatch found!

Since there's a mismatch, print `"no"` and return.

---

### Why is it efficient?

* Sorting takes **O(n log n)**.
* Comparison takes **O(n)**.
* The total is efficient enough for constraints up to `3×10^5` elements.

---

### Summary

* Sorting puts arrays in a canonical order.
* Equal sorted arrays mean arrays are permutations.
* Early mismatch detection helps terminate early.
* The code handles multiple test cases.

---
