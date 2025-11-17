
- https://maang.in/problems/Lucky-Array-1151


## check below if above link doesn't work

### Problem Description

You are given a number `N` and an array `A` of `N` integers. Your task is to determine if the array is lucky or not.

Definition: An array is considered **lucky** if the frequency (number of occurrences) of its minimum element is odd.

### Input Format

* The first line contains an integer `T` — the number of test cases.
* For each test case:

  * The first line contains an integer `N` — the number of elements in the array.
  * The second line contains `N` space-separated integers — the elements of the array.

### Output Format

* For each test case, print `"Lucky"` if the frequency of the minimum element is odd, otherwise print `"Unlucky"`.

### Constraints

* $1 \leq T \leq 10^3$
* $1 \leq N \leq 3 \times 10^5$
* $-10^5 \leq A_i \leq 10^5$

*Note: The total number of array elements across all test cases will not exceed $3 \times 10^5$.*

### Sample Input 1

```
1
5
8 8 9 5 9
```

### Sample Output 1

```
Lucky
```

### Sample Input 2

```
2
5
8 8 9 5 9
5
3 3 3 5 3
```

### Sample Output 2

```
Lucky
Unlucky
```

### Explanation

* Sample Input 1:
  Minimum element = `5`
  Frequency = `1` (odd)
  → Output: `Lucky`

* Sample Input 2:

  * First Test Case:
    Minimum = `5`, Frequency = `1` → `Lucky`
  * Second Test Case:
    Minimum = `3`, Frequency = `4` → `Unlucky`



## code-1
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{

    int n;
    cin>>n;

    int arr[n];
    for(int i = 0; i < n; i++) cin>>arr[i];

    int minElement = arr[0];

    for(int i = 1; i < n; i++) {
        int crntElement = arr[i];
        if(arr[i]<minElement)  minElement = arr[i];
    }

    int count = 0;
    for(int i = 0; i < n; i++) {
        if(arr[i] == minElement)  count++;
    }

    if(count%2 == 1) cout << "Lucky" << endl;
    else cout << "Unlucky" << endl;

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

## code-2

### hint
- Use a variable to store the minimum element by comparing its value with every element in the array. Take another variable to count the occurrences of this element. Loop through the array and increment this counter if element value matches the minimum element.

- last loop will be removed.

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{

    int n;
    cin>>n;

    int arr[n];
    for(int i = 0; i < n; i++) cin>>arr[i];

    int minElement = arr[0];
    int count = 1;

    for(int i = 1; i < n; i++) {
        if(arr[i] <= minElement) {
            if(arr[i] < minElement) {
                count = 1;
                minElement = arr[i];
            }
            else {
                minElement = arr[i];
                count++;
            }
        }
    }

    if(count%2 == 1) cout << "Lucky" << endl;
    else cout << "Unlucky" << endl;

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