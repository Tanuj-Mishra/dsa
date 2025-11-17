- https://maang.in/problems/Frequency-Array

## use below if above link doesn't work
### **Problem Description**
You are given two numbers, `N` and `M`, and an array `A` of `N` numbers. For each number from `1` to `M`, you need to print how many times that number appears in the array `A`.
### **Input Format**
* The first line contains an integer `T` — the number of test cases.
* For each test case:
  * The first line contains two space-separated integers `N` and `M`.
  * The second line contains `N` space-separated integers — the elements of the array `A`.
### **Output Format**
For each test case, output `M` lines.
Each line `i` (where `1 ≤ i ≤ M`) should contain the number of times the integer `i` appears in the array `A`.
### **Constraints**
* `1 ≤ T ≤ 10`
* `1 ≤ N, M ≤ 10^5`
* `1 ≤ A[i] ≤ M`
### **Sample Input**
```
1
10 5
1 2 3 4 5 3 2 1 5 3
```
### **Sample Output**
```
2
2
3
1
2
```
### **Explanation**
For the array `A = [1, 2, 3, 4, 5, 3, 2, 1, 5, 3]`:
* `1` appears 2 times
* `2` appears 2 times
* `3` appears 3 times
* `4` appears 1 time
* `5` appears 2 times


## solution
- nothing much, but it's important to read question properly.
- mistake: print occurrence of each character, even those which are not present.

### Approach
To solve this problem efficiently, we use a frequency array of size `M + 1` (since the numbers range from `1` to `M`). Initialize this array with zeros.
#### Steps:
1. Initialize a frequency array `count` of size `M + 1` with all elements set to `0`.
2. Traverse the input array `A`. For each element `A[i]`, increment `count[A[i]]` by `1`.
3. Output the count for each number from `1` to `M` by printing `count[i]` for `i = 1` to `M`.
This method ensures that we only go through the array once to compute the frequencies and once more to print the results.
### Complexity Analysis
* Time Complexity (per test case): `O(N)`
  Where `N` is the number of elements in array `A`. We traverse the array once to build the frequency array and once to print the result.
* Space Complexity (per test case): `O(M)`
  We use a frequency array of size `M + 1` to store counts of numbers from `1` to `M`.


### code
```cpp
// space required must be less then 1 mb
// O(n) time, O(n) space complexity.

#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{

    int n,m;
    cin>>n>>m;
    int arr[n];
    int freq[m+1] = {0};         // index specifies the number itself.

    for(int i = 0; i < n; i++) {
        cin>>arr[i];
        freq[arr[i]]++;
    }

    for(int i = 1; i <= m; i++) cout<<freq[i]<<endl;

}

signed main()
{

    ios_base::sync_with_stdio();
    cin.tie(0); cout.tie(0);
    int t=1;
    cin>>t;
    while(t--) solve();
    return 0;
}
```