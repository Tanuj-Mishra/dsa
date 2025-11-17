
- https://maang.in/problems/Max-Subarray-1150



# in case above link doesn't work, find description here.

### **Description**

A **sub-array** of an array is a sequence formed by a contiguous block of the original array's elements.

In other words, a sub-array `A[i..j]` (where `1 ≤ i ≤ j ≤ N`) is a sequence:
`A[i], A[i+1], ..., A[j]`.

#### Example:

If the array is `[1, 6, 3, 7]`, then the sub-arrays are:

* `[1]`, `[6]`, `[3]`, `[7]`
* `[1, 6]`, `[6, 3]`, `[3, 7]`
* `[1, 6, 3]`, `[6, 3, 7]`
* `[1, 6, 3, 7]`

Note: Something like `[1, 3]` would **not** be a sub-array since the elements are not contiguous.

---

### **Problem Statement**

Given a number `N` and an array `A` of `N` integers, for every possible sub-array, find the **maximum element**, and print all these maximums in **ascending order**, separated by spaces.

---

### **Input Format**

* The first line contains a single integer `T` — the number of test cases.
  For each test case:

  * The first line contains an integer `N` — the number of elements in the array.
  * The second line contains `N` space-separated integers — the elements of the array `A`.

---

### **Output Format**

For each test case, print a single line containing the maximum elements of all sub-arrays, sorted in ascending order and separated by spaces.

---

### **Constraints**

* `1 ≤ T ≤ 5`
* `1 ≤ N ≤ 100`
* `-10^5 ≤ A[i] ≤ 10^5`

---

### **Sample Input 1**

```
1
4
1 6 3 7
```

---

### **Sample Output 1**

```
1 3 6 6 6 6 7 7 7 7
```

---

### **Explanation**

All sub-arrays of `[1, 6, 3, 7]`:

* `[1]` → max = 1
* `[6]` → max = 6
* `[3]` → max = 3
* `[7]` → max = 7
* `[1, 6]` → max = 6
* `[6, 3]` → max = 6
* `[3, 7]` → max = 7
* `[1, 6, 3]` → max = 6
* `[6, 3, 7]` → max = 7
* `[1, 6, 3, 7]` → max = 7

Final list of maximums:
`[1, 6, 3, 7, 6, 6, 7, 6, 7, 7]` → sorted →
**`[1, 3, 6, 6, 6, 6, 7, 7, 7, 7]`**

---




# approach-1

## code

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{
    int n;
    cin>>n;
    int* arr = new int[n];

    int subArraySize = (n*(n+1))/2;
    int* result = new int[subArraySize];
    int idx = 0;

    for(int i = 0; i<n; i++) cin>>arr[i];

    for(int start = 0; start < n; start++) {
        int currentMax = INT_MIN;
        for(int end = start; end < n; end++) {
            for(int index = start; index <= end; index++) {
                currentMax = max(currentMax, arr[index]);
            }
            result[idx++] = currentMax;
        }
    }

    // sort it
    sort(result, result + subArraySize);

    for(int i = 0; i<subArraySize; i++) {
        cout << result[i] << " ";
    }
    cout<<endl;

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

Let's dry run the given C++ code for the input:

```
1
4
1 6 3 7
```

### input explained:

* t = 1 (1 test case)
* n = 4 (array has 4 elements)
* arr = \[1, 6, 3, 7]

---

### step-by-step execution of `solve()`:

step 1:
Input array: `arr = [1, 6, 3, 7]`
Total number of subarrays of a size-n array = `n(n+1)/2 = 4*5/2 = 10`
So `result[]` will store 10 elements (1 per subarray).

We need to generate all subarrays, and for each subarray, store its maximum value in `result[]`.

---
### step 2: subarray max extraction

Looping over all possible subarrays with nested loops:
#### start = 0

* end = 0: subarray = \[1] → max = 1
* end = 1: subarray = \[1,6] → max = 6
* end = 2: subarray = \[1,6,3] → max = 6
* end = 3: subarray = \[1,6,3,7] → max = 7
#### start = 1

* end = 1: subarray = \[6] → max = 6
* end = 2: subarray = \[6,3] → max = 6
* end = 3: subarray = \[6,3,7] → max = 7
#### start = 2

* end = 2: subarray = \[3] → max = 3
* end = 3: subarray = \[3,7] → max = 7
#### start = 3

* end = 3: subarray = \[7] → max = 7

---
### step 3: collect `result[]` before sorting

```
result = [1, 6, 6, 7, 6, 6, 7, 3, 7, 7]
```

---
### step 4: sort the result array

```
[1, 3, 6, 6, 6, 6, 7, 7, 7, 7]
```
---
### final output

```
1 3 6 6 6 6 7 7 7 7
```

---
### summary

This code prints the sorted list of maximum values of all subarrays of the input array.
For `arr = [1,6,3,7]`, the sorted max-values of all subarrays are:

```
1 3 6 6 6 6 7 7 7 7
```

# approach-2

## code

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{
    int n;
    cin>>n;
    int* arr = new int[n];

    int subArraySize = (n*(n+1))/2;
    int* result = new int[subArraySize];
    int idx = 0;

    for(int i = 0; i<n; i++) cin>>arr[i];

    for(int start = 0; start < n; start++) {
        int currentMax = INT_MIN;
        for(int end = start; end < n; end++) {
            currentMax = max(currentMax, arr[end]);
            result[idx++] = currentMax;
        }
    }

    // sort it
    sort(result, result + subArraySize);

    for(int i = 0; i<subArraySize; i++) {
        cout << result[i] << " ";
    }
    cout<<endl;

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

### given array:

```
arr = [1, 6, 3, 7]
n = 4
```

Total subarrays = `n(n+1)/2 = 10`

---

## dry run — old vs new (side-by-side)

We'll trace how each version computes the maximum for each subarray:

| Subarray Index | Subarray   | Old Version (re-scan) | New Version (incremental max) |
| -------------- | ---------- | --------------------- | ----------------------------- |
| (0,0)          | \[1]       | max(\[1]) = 1         | currentMax = max(-∞, 1) = 1   |
| (0,1)          | \[1,6]     | max(\[1,6]) = 6       | currentMax = max(1, 6) = 6    |
| (0,2)          | \[1,6,3]   | max(\[1,6,3]) = 6     | currentMax = max(6, 3) = 6    |
| (0,3)          | \[1,6,3,7] | max(\[1,6,3,7]) = 7   | currentMax = max(6, 7) = 7    |
| (1,1)          | \[6]       | max(\[6]) = 6         | currentMax = max(-∞, 6) = 6   |
| (1,2)          | \[6,3]     | max(\[6,3]) = 6       | currentMax = max(6, 3) = 6    |
| (1,3)          | \[6,3,7]   | max(\[6,3,7]) = 7     | currentMax = max(6, 7) = 7    |
| (2,2)          | \[3]       | max(\[3]) = 3         | currentMax = max(-∞, 3) = 3   |
| (2,3)          | \[3,7]     | max(\[3,7]) = 7       | currentMax = max(3, 7) = 7    |
| (3,3)          | \[7]       | max(\[7]) = 7         | currentMax = max(-∞, 7) = 7   |

---

### observation

* Old version scans each subarray fully (e.g. `max([1,6,3])` loops over 3 elements).
* New version uses the fact that `max([1,6,3]) = max(max([1,6]), 3)` — no need to rescan.

---

## intuition behind optimization

### avoiding redundant computation

In the old version, you repeatedly scan subarrays:
`[1] → [1,6] → [1,6,3] → [1,6,3,7]`
Each one is recomputed from scratch.

In the new version, just update `currentMax` by comparing with `arr[end]`.

### incremental maximum is possible because:

Each `arr[start...end]` is just an extension of `arr[start...end-1]`, so we only need to update the max incrementally.

---

## operation count proof

For `n = 4`:

* Old version:

  * 1 + 2 + 3 + 4 + 1 + 2 + 3 + 1 + 2 + 1 = **20** comparisons

* New version:

  * 1 comparison per subarray → **10** comparisons

That’s 2x fewer operations for small `n`. For larger `n`, the gap widens.

---
