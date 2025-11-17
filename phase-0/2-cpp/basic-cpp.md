
## <mark style="background: #FF5582A6;">Boiler plate code in cpp?</mark>

```cpp
#include<bits/stdc++.h>
using namespace std;

#define endl '\n'
#define int long long

void solve(){
	int a;
	return a;
}

signed main() {
	// Fast IO
	ios_base::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);

	// processing test cases
	// int t = 1; cin>>t; while(t--) // un comment it, if there are multiple test cases in test suite
	solve();
}
```
*  `#define int long long`
	* it will return all the `int` with `long long`
	* but here's a catch we don't want, `main`'s return type to change, therefore keep it `signed`
### <mark style="background: #FF5582A6;">what is `signed` doing?</mark>
* it is basically making the return type of `main` to be as: `signed long long`, which is generally accepted by all compilers.
* earlier it was, `long long main()`, which was not accepted. 
### <mark style="background: #FF5582A6;">what is `#define` statement?</mark>
* it is k/a **preprocessor macro**.
### <mark style="background: #FF5582A6;">what `ios_base::sync_with_stdio(0);` does?</mark>
- This disables synchronization between C++'s I/O streams (`cin`, `cout`, etc.) and C's standard I/O (`stdio.h`, like `scanf` and `printf`).
- By default, C++ I/O is synchronized with C's I/O to ensure compatibility (e.g., `printf` and `cout` outputs appear in the correct order).
- Setting it to `false` (0) removes this synchronization, which can significantly speed up I/O operations, especially for large inputs/outputs, as it avoids the overhead of coordinating with C's I/O.
- **Caution**: After disabling synchronization, you should avoid mixing C++ streams (`cin`, `cout`) with C functions (`scanf`, `printf`), as their outputs may interleave unpredictably.
### <mark style="background: #FF5582A6;">what `cin.tie(0);` does?</mark>
- This unties the input stream (`cin`) from the output stream (`cout`).
- By default, `cin` is tied to `cout`, meaning `cout` is flushed (its buffer is written to the output) before every `cin` operation to ensure prompts are visible before input is read.
- Setting `cin.tie(0)` breaks this tie, so `cout` won't automatically flush before `cin`, reducing unnecessary flushes and improving performance.
- **Caution**: If you need to display a prompt (e.g., `cout << "Enter value: "`) before reading input, you may need to manually flush `cout` using `cout.flush()` or `cout << endl`.
### <mark style="background: #FF5582A6;">what `cout.tie(0);` does?</mark>
   - This unties the output stream (`cout`) from itself or other streams.
   - By default, `cout` is not tied to itself, but this line ensures no other stream is tied to `cout`, preventing automatic flushes triggered by other streams.
   - In practice, this line is less critical since `cout` is rarely tied to another stream, but it’s included for completeness to avoid any unexpected tying behavior.


## basic
### <mark style="background: #BBFABBA6;">1. How to get full-line Input</mark>
* `getline(cin, names[i]);` allows reading full names (including spaces).
### <mark style="background: #FF5582A6;">2. Problem with Using `cin` and `getline()` Together in the Same Program – and Its Solution?</mark>
* The expression `cin >> n;` reads input until the first whitespace (e.g., space, tab, or newline).
* However, it **leaves the newline character (`\n`)** in the input buffer after reading.
* When `getline()` is used immediately after `cin >>`, it reads this leftover newline and **returns an empty string**.
* **Solution:** Use `cin.ignore();` to discard the leftover newline character before calling `getline()`.
**Example:**
```cpp
int n;
cin >> n;
cin.ignore();  // Discard the newline left by cin
string line;
getline(cin, line);  // Now works as expected
```
### <mark style="background: #BBFABBA6;">3. How to use `pi`?</mark>
- using cos inverse, cos inverse of -1 is pie.
`long double pi2 = acos(-1.0);`

|Expression|Value (approx)|Notes|
|---|---|---|
|cos⁻¹(−1)|3.14159|Exactly π|
|22 / 7|3.142857|Approximation of π (overestimate)|

### <mark style="background: #FF5582A6;">Q. Given four numbers `a`, `b`, `c`, and `d` such that `1 ≤ a, c ≤ 10^7` and `1 ≤ b, d ≤ 10^12`, check whether $a^b > c^d$.</mark>
> check basic logs here, [[logarithm]]
* Directly computing $a^b$ and $c^d$ is not feasible due to the potential size of the numbers (they can be extremely large). Instead, we can use logarithmic properties to compare them without overflow.
* We know that:
$$
a^b > c^d \iff \log(a^b) > \log(c^d)
$$
* Using logarithmic identities:
$$
\log(a^b) = b \cdot \log(a), \quad \log(c^d) = d \cdot \log(c)
$$
* So the comparison becomes:
$$
b \cdot \log(a) > d \cdot \log(c)
$$
* This approach is efficient and avoids overflow.

### <mark style="background: #BBFABBA6;">if there are many `long double`, how to save time?</mark>
* use
```cpp
using ld = long double;
int main()
{
	ld a = 1.2;
}
```

## pending
