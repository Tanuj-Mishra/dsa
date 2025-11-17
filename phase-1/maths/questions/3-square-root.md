
question [link](https://maang.in/problems/Primes-from-1-to-n).

## approach
- any number n, let it's square root is m.
- now nothing bigger then m, can completely divide n, therefore in `isPrime()` loop, instead of number itself, the loop must be iterated till the square root of number only.

## code
```cpp
#include<bits/stdc++.h>
using   namespace std;

bool isPrime(int num)
{

    for(int i = 2; i <= sqrt(num); i++) {
        if(num%i == 0) {
            return false;
        }
    }

    return true;
}

void solution()
{
    int n;
    cin>>n;
    for(int i = 2; i <= n; i++) {
        if(isPrime(i)){
            cout << i << " ";
        }
    }
    cout << "\n";
}

int main()
{
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    solution();
    return 0;
}

```
