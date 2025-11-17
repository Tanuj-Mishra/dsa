
- [link](https://maang.in/problems/Two-Intervals-1183).

## code
```cpp
// try without this s1,s2..

#include<bits/stdc++.h>
using namespace std;

void solution()
{
    int l1,r1,l2,r2;
    cin>>l1>>r1>>l2>>r2;

    // check if interval are invalid
    if(l1>r1 || l2>r2) {
        cout << -1 << "\n";
        return;
    }

    // check if they overlap or not
    if(r2<l1 || r1<l2) {
        cout << -1 << "\n";
        return;
    }

    int start = max(l1,l2);
    int end = min(r1,r2);

    cout << start << " " << end << "\n";

}

int main()
{
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    int t;
    cin>>t;
    while(t--){
        solution();
    }
    return 0;
}
```