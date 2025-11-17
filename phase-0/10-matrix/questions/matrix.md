
- https://maang.in/problems/Matrix-1144

## use below if above link doesn't work
### Problem Description
Given a number `N` and a 2D square matrix `A` of size `N × N`, calculate the absolute difference between the sum of its two diagonals:
* The primary diagonal (from top-left to bottom-right)
* The secondary diagonal (from top-right to bottom-left)
### Input Format
* The first line contains an integer `T` — the number of test cases.
* For each test case:
  * The first line contains an integer `N` — the size of the matrix.
  * The next `N` lines each contain `N` space-separated integers, representing the elements of the matrix `A`.
---
### Output Format
For each test case, print the absolute difference between the sums of the two diagonals.
---
### Constraints
* `1 ≤ T ≤ 10`
* `1 ≤ N ≤ 100`
* `-100 ≤ A[i][j] ≤ 100`
---
### Sample Input
```
1
4
1 5 12 1
2 -4 6 7
3 8 5 9
3 5 23 -6
```

### Sample Output
```
22
```

### Explanation
For the matrix:
```
1   5  12   1
2  -4   6   7
3   8   5   9
3   5  23  -6
```
* Primary diagonal elements: (1,1), (2,2), (3,3), (4,4)
  → `1 + (-4) + 5 + (-6) = -4`
* Secondary diagonal elements: (1,4), (2,3), (3,2), (4,1)
  → `1 + 6 + 8 + 3 = 18`
* Absolute difference:
  `| -4 - 18 | = | -22 | = 22`
---



## solution
* main thing, question wants to teach is, that,
    * calculation of sum of both diagonal, while taking input.

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve(){

    int n;
    cin>>n;

    int mtrx[n][n];
    int d1=0, d2 = 0;
    for(int i = 0; i < n; i++) {
        for(int j = 0; j < n; j++) {
            cin>>mtrx[i][j];
            if(i == j) d1 += mtrx[i][j];
            if(i+j == n-1) d2 += mtrx[i][j];
        }
    }

    cout<<abs(d1-d2)<<endl;

}

signed main(){
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    int t=1;
    cin>>t;
    while(t--) solve();
    return 0;
}
```
